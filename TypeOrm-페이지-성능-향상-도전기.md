# 📓 TypeOrm 페이지 성능 향상 도전기

요번 과제에서는 거래내역이 1억건을 넘어갈 때에 대해 고려하라는 조건이 있었습니다. 그래서 언젠가 꼭 해보고 싶었던 TypeOrm 페이징 성능향상에 도전해보기로 했습니다. 과제에서 사용한 데이터베이스는 `mysql`과 `sqlite`입니다. 아무래도 은행 데이터다 보니까 데이터의 무결성을 보장하는 관계형 데이터베이스를 사용하는 것이 좋다고 판단하였습니다. 

<br>  



## 📒 limit offset pagination

<br> 

관계형 데이터베이스에서 페이징의 성능 향상을 시키는 방법은 다양하지만 그 중에서도 가장 많이 사용하는 방법인 `cursor pagination` 방법을 사용하였습니다. 이 방법을 보기 전에 TypeOrm에서 주로 사용하는 페이징 기법인 `limit offset pagination`을 보도록하겠습니다.


다음의 코드는 `limit`와 `offset`을 사용한 TypeOrm createQueryBuilder 코드 입니다.

<br> 


```javascript
		const page = pageNum * 10 || 0;
		const historyQuery = await this.createQueryBuilder("h")
			.select("h.type", "거래종류")
			.addSelect("h.amount", "사용 금액")
			.addSelect("h.historyBalance", "거래후 잔액")
			.addSelect("h.brief", "적요")
			.addSelect("h.createdAt", "거래일시")
			.innerJoin(Account, "a", "a.accountNum = h.accountNum");

		if (type === typeOptions.deposit) historyQuery.where("h.type = TRUE");
		if (type === typeOptions.withdraw) historyQuery.where("h.type = FALSE");
		if (type === typeOptions.all)
			historyQuery.where("h.type = TRUE OR h.type = FALSE");

		historyQuery.andWhere("h.accountNum = :accountNum", {
			accountNum: accountNum
		});

		if (startDate != undefined && endDate != undefined)
			historyQuery.andWhere(
				"h.createdAt BETWEEN :startDate AND :endDate",
				{
					startDate: startDate,
					endDate: endDate
				}
			);

		if (brief != undefined)
			historyQuery.andWhere("h.brief = :brief", { brief: brief });

		if (minAmount != 0 && maxAmount != 0)
			historyQuery.andWhere(
				"h.createdAt BETWEEN :minAmount AND :maxAmount",
				{
					minAmount: minAmount,
					maxAmount: maxAmount
				}
			);

		historyQuery.offset(page);
		historyQuery.limit(10);

		return historyQuery.getRawMany();
```

<br> 
<br> 
<br> 


위의 코드에서 자잘자잘한 조건을 제외하고 관계형 데이터베이스로 옮기면 다음의 쿼리가 완성됩니다. 

<br> 

```mysql
SELECT 
	h.historyId as 'ID',
	h.type as '거래종류',
	h.amount as '사용 금액',
	h.historyBalance as '거래후 잔액',
	h.briefs as '적요',
	h.createdAt as '거래일시'
FROM
	history h,
	account a
where
	a.accountNum = h.accountNum
order by h.historyId DESC
limit 10
offset 0;
```

<br> 
<br> 
<br> 

TypeOrm Seeding을 사용하여 데이터베이스에는 미리 34650건의 입/출금 내역 데이터를 넣어두었습니다. 보통 내역 데이터는 가장 밑에 있는 내역이 최신 데이터이기 때문에 `DESC` 정렬을 한 후, 몇 ms가 걸리는지 확인해보았습니다. 확인 결과 상위 10행 (34650 ~ 34640)의 데이터를 가지고 오는데 18ms의 시간이 걸렸습니다.

<br> 

<p align="center"><img src="https://user-images.githubusercontent.com/52685665/141531215-2f89bd78-1725-4b5e-8bf0-9294a7d5897f.png"></p>

<br> 
<br> 
<br> 

그럼 가장 밑에 있는 데이터를 조회하면 몇 ms가 걸리게 될까요? 확인 결과 최하위 10행 (10 ~ 0)의 데이터를 가지고 오는데 37ms의 시간이 걸렸습니다. 

<br> 

<p align="center"><img src="https://user-images.githubusercontent.com/52685665/141531855-1e3f91cb-c98c-4b13-8909-184da0a91afe.png"></p>

<br> 
<br> 
<br> 

그 다음 하위 10행의 데이터를 가지고 오는데 36ms의 시간이 걸렸습니다. 보시다시피 최상위 데이터와 최하위 데이터를 가지고 오는 시간은 약 20ms 정도의 차이가 발생합니다. `limit offset pagination` 기법을 사용했을 때 상위 데이터와 하위 데이터를 가지고 오는데 이러한 시간 차이가 나는 이유는 **모든 행을 읽어가다가 limit 만큼의 행만 읽고 버리기 때문입니다.**   
즉, `limit 10 offset 34640`의 경우에는 내가 필요한건 최하위 10건이지만 실제로는 34650건을 모두 읽고 그중 10행을 제외한 나머지를 버리게 되는 것이죠. 

<p align="center"><img src="https://user-images.githubusercontent.com/52685665/141531744-83bd886b-4dbe-4705-82a2-9897b8c0f98e.png"></p>  


<br> 
<br> 
<br> 


## 👨‍🚀 cursor pagination

<br> 

저희 팀이 사용한 `cursor pagination` 기법은 `cursor` 라는 기준값을 사용해서 페이징을 하는 방식입니다. 라이브러리를 사용하지 않아도 구현할 수 있지만, 찾아보니 `typeorm-cursor-pagination`이라는 라이브러리가 있어서 사용해보기로 하였습니다. 다음의 코드는 `typeorm-cursor-pagination` 라이브러리를 사용해서 `cursor pagination` 기법을 사용한 TypeOrm createQueryBuilder 코드 입니다.

<br> 

```javascript
		const historyQuery = await this.createQueryBuilder("h").innerJoin(
			Account,
			"a",
			"a.accountNum = h.accountNum"
		);

		if (query.type === typeOptions.deposit)
			historyQuery.where("h.type = TRUE");
		if (query.type === typeOptions.withdraw)
			historyQuery.where("h.type = FALSE");
		if (query.type === typeOptions.all)
			historyQuery.where("h.type = TRUE OR h.type = FALSE");

		if (query.after != undefined) {
			historyQuery.andWhere("h.historyId < :historyId", {
				historyId: this.cursorDecode(query.after)
			});
		}

		if (query.before != undefined) {
			historyQuery.andWhere("h.historyId > :historyId", {
				historyId: this.cursorDecode(query.before)
			});
		}

		historyQuery.andWhere("h.accountNum = :accountNum", {
			accountNum: query.accountNum
		});

		if (query.startDate != undefined && query.endDate != undefined)
			historyQuery.andWhere(
				"h.createdAt BETWEEN :startDate AND :endDate",
				{
					startDate: query.startDate,
					endDate: query.endDate
				}
			);

		if (query.briefs != undefined)
			historyQuery.andWhere("h.briefs = :briefs", {
				briefs: query.briefs
			});

		if (query.minAmount != 0 && query.maxAmount != 0)
			historyQuery.andWhere(
				"h.createdAt BETWEEN :minAmount AND :maxAmount",
				{
					minAmount: query.minAmount,
					maxAmount: query.maxAmount
				}
			);

		historyQuery.orderBy("h.historyId", "DESC");
		historyQuery.limit(query.limit);

		if (query.after === undefined && query.before === undefined) {
			const paginator = buildPaginator({
				entity: History,
				alias: "h",
				paginationKeys: ["historyId"],
				query: {
					limit: query.limit,
					order: "DESC"
				}
			});

			const { data, cursor } = await paginator.paginate(historyQuery);
			return { data, cursor };
```

<br> 
<br> 
<br> 

코드를 보시면 알 수 있듯이... 코드가 좀 그렇습니다. 저희 팀이 사용한 `typeorm-cursor-pagination`의 라이브러리 `util` 파일을 보니 `cursor`를 `base64` 방식을 사용하여 암호화 하고, 그것을 복호화 하면서 페이징을 수행하고 있었습니다. 그런데 해당 라이브러리가 암호화된 `cursor`를 복호화 하는 메소드를 제공해주지 않다보니 암호화 해서 얻은 `cursor`를 복호화 하기위해 많은 시간을 투자해야 했습니다. 그리고 직접 사용해보니 그렇게 편한 라이브러리도 아니었습니다...  요번에는 한번 사용해보고 싶어서 적용해보았지만 다음부터는 직접 구현하는 방법을 선택할 것 같습니다.
  
<br> 

위의 코드에서 똑같이 자잘자잘한 조건을 제외하고 관계형 데이터베이스로 옮기면 다음의 쿼리가 완성됩니다.

<br> 

```mysql
SELECT 
	h.historyId as 'ID',
	h.type as '거래종류',
	h.amount as '사용 금액',
	h.historyBalance as '거래후 잔액',
	h.briefs as '적요',
	h.createdAt as '거래일시'
FROM
	history h,
	account a
where
	a.accountNum = h.accountNum
AND h.historyId < cursor
order by h.historyId DESC
limit 10;
```

<br> 
<br> 
<br> 

`limit offset pagination`을 한것과 마찬가지로 상위 10행과 하위 10행의 데이터를 가져와서 몇 ms가 걸리는지 비교해보도록 하겠습니다. 먼저 상위 10의 데이터를 가져와 보겠습니다. `cursor`에는 해당 id값이 담겨있습니다. (다만, 실제로 적용할 때는 맨 처음 pagination을 했을 때 기준이 되는 cursor값은 백엔드에서 알려주기 전까지 클라이언트는 알 수가 없습니다.)

<br> 

확인 결과 최상위 10행을 가져오는데에 13ms 정도의 시간이 걸렸습니다.

<br> 

<p align="center"><img src="https://user-images.githubusercontent.com/52685665/141534142-fd5c498c-8fa0-42ac-8b33-c2030a5d04ac.png"></p>

<br> 
<br> 
<br> 

이번에는 최하위 10행을 가져와보도록 하겠습니다. 최하위 10행을 가져오는데에는 놀랍게도 15ms의 시간이 걸렸습니다.

<br> 

<p align="center"><img src="https://user-images.githubusercontent.com/52685665/141534306-d559c794-3c31-4a52-bad6-8eddb907450f.png"></p>


<br> 
<br> 
<br> 

다른 위치의 10행을 가져오는데도 비슷하게 14ms 정도의 시간이 걸렸습니다.

<br> 

<p align="center"><img src="https://user-images.githubusercontent.com/52685665/141534412-a5e94440-8cde-446b-ade7-9fc0d839c1e0.png"></p>

<br> 
<br> 
<br> 

`cursor pagination`기법이 `limit offset pagination`보다 빠른 이유는 where 조건절에 **고유한 값**을 전달함으로서 다른 행들을 건너 뛸 수가 있기 때문입니다. 보통 관계형 데이터베이스의 PK에는 기본적으로 index가 걸려있기 때문에 이러한 작업이 가능합니다. 물론 PK가 아니어도 `cursor`로 사용할 수 있으나 반드시 고유한 값을 전달해줘야 사용할 수 있습니다. 그리고 `limit offset pagination`기법은 클라이언트에서 `pageNum`을 전달해주면 페이징을 해줄 수 있게 작업할 수 있으나 `cursor pagination`기법은 클라이언트에서 `cursor`값을 전달해줘야 페이징을 할 수 있습니다. 그래서 `limit offset pagination` 방법에 비해 query param url이 조금 복잡합니다.

<br> 
<br> 
<br> 


## 😭 아쉬웠던 점

<br> 

저희 팀은 TypeOrm을 사용하여 페이지의 성능 향상에 성공.... 한 듯 보이지만 `typeorm-cursor-pagination`의 라이브러리를 잘못 사용하는 바람에 조금 아쉬운 성능의 결과를 보여주게 되었습니다. 코드도 가독성이 별로 좋지는 않았고요. 하지만 요번 기회로 TypeOrm Seeding을 사용해 3만 여건의 데이터를 넣어 직접 pagination 성능 향상을 해볼 수 있어서 좋았고, 새로운 지식을 얻을 수 있었던 뜻깊은 프로젝트로 남았습니다. 다음번에는 라이브러리를 사용하지 않고 직접 구현하는 것을 목표로 pagination을 해보도록 하겠습니다.














