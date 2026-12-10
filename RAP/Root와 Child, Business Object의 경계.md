# Root와 Child, Business Object의 경계

RAP에서 Business Object(BO)는 하나의 Root와 그 아래 composition으로 연결된 엔티티들로 구성된다.
Root는 BO 전체를 대표하고, Child는 부모 엔티티에 속하는 구성 요소다. Root만으로 BO를 만들 수도 있다.

## Root와 Child의 차이

| 구분 | Root Entity | Child Entity |
|---|---|---|
| 역할 | BO 전체를 대표하는 최상위 엔티티 | 부모에 속하는 구성 요소 |
| 부모 관계 | 부모가 없다. | 직접 부모가 있음. 부모는 Root일 수도, 다른 Child일 수도 있음 |
| CDS에서 정의 | define root view entity로 선언 | association to parent로 직접 부모를 가리킴 |
| 하위 엔티티 연결 | composition으로 직접 자식을 연결 가능 | 자신도 composition으로 직접 자식을 연결 가능 |

부모에서 자식으로는 composition, 자식에서 직접 부모로는 association to parent를 정의한다. 이 관계를 따라 Root 아래에 연결된 전체 구조를 Composition Tree라고 함.

## Business Object의 경계는 어디까지인가?

같은 Root 아래 Composition Tree에 속하는 엔티티까지가 하나의 BO다. 다른 엔티티를 일반 association으로 참조할 수 있지만, 참조 관계만으로 그 엔티티가 BO의 구성 요소가 되지는 않는다.
DB 테이블이 여러 개여도 하나의 BO를 구성할 수 있다. 경계를 설계할 때는 생명주기, 즉 데이터가 언제 만들어지고 변경되고 삭제되는지를 먼저 본다.

- 부모가 있어야 업무상 의미가 있고, 부모의 생명주기에 종속된다면 Child로 모델링하는 편이 자연스러움
- 독립적으로 생성/관리되고 여러 곳에서 참조된다면 별도 엔티티나 BO로 두고 association으로 참조하는 편이 자연스러움
