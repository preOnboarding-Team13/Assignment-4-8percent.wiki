### typeorm에 Seed 추가

 거래내역이 1억건 이상일 때, 거래내역 조회 성능을 테스트해보기 위해서 seed를 추가해보려고 했습니다. 

`typeorm-seeding` 패키지를 이용해 각 엔티티별로 factory 코드를 작성했습니다.

factory 코드에서 가짜 값을 만들기 위해 `faker` 패키지를 이용하려고 했는데, 

faker.datatype.xxx() 코드에서 datatype이 undefined이다 라는 오류가 발생해서 faker를 이용하지 않고 생성했습니다.



seed 생성 코드는 처음에 엔티티별로 각각 작성했다가, 각 엔티티들이 참조관계를 고려하여 하나로 합쳤습니다.

seed로 유저 1명당 계좌 n개, 계좌 1개당 거래내역 m개를 만들고 싶었는데, 잘 되지 않았습니다. 

history에는 account정보가 들어가는데, account에는 user정보가 들어가지 않았습니다. 

그래서 디버깅 툴을 이용해 값을 확인해보았는데, account안에 user정보가 존재하는 것을 알 수 있었습니다. 하지만, 디버깅이 너무 오래걸리고 복잡해서, 어디에서 account의 user정보가 누락되는지 찾을 수 없었습니다. 

![image](https://user-images.githubusercontent.com/43634786/141528066-0deeb064-897c-4f0c-81a2-f3db9a82d65c.png)



user - account - history가 모두 연결된 온전한 seed를 만드는데는 실패했지만, 

history조회 성능 테스트를 위해 아래 코드를 이용해 account-history만 연결된 seed를 생성했습니다.

백만개 생성이 목표였으나 시간이 부족했기에, 20분 정도 실행해서 약 **35000개의 history를 생성**했습니다.

~~이 속도로 1억개를 만들면...?~~

```typescript
import { Account } from "../../domain/entities/account.entity";
import { History } from "../../domain/entities/history.entity";
import { Connection } from "typeorm";
import { Seeder, Factory } from "typeorm-seeding";

export default class CreateData implements Seeder {
	public async run(factory: Factory, connection: Connection): Promise<any> {
		const account = await factory(Account)().create();
		const historys = await factory(History)()
			.map(async (history: History) => {
				history.account = account;
				return history;
			})
			.createMany(1000000);
	}
}
```

**seeding관련 코드는 `typeorm-seeding` 브랜치에 있습니다.**

### 참고 링크
[https://github.com/w3tecch/typeorm-seeding](https://github.com/w3tecch/typeorm-seeding)

[https://velog.io/@vagabondms/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-typeORM%EC%97%90-Seed-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0](https://velog.io/@vagabondms/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-typeORM%EC%97%90-Seed-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0)

[https://kirca322.tistory.com/37](https://kirca322.tistory.com/37)