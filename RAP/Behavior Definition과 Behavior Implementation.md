# Behavior Definition과 Behavior Implementation

RAP에서 Behavior Definition(BDEF)은 Business Object가 어떤 동작을 제공하고, 어떤 규칙과 시점에 동작하는지 선언한다. Behavior Implementation은 그중 개발자가 맡는 동작을 ABAP 메서드로 구현한다.

| 구분 | Behavior Definition | Behavior Implementation |
|---|---|---|
| 역할 | 어떤 동작을 제공하고 어떤 조건에서 실행할지 선언 | 동작이 호출됐을 때 어떤 업무 로직을 수행할지 작성 |
| 작성 위치 | Behavior Definition 소스 | ABAP Behavior Pool의 메서드 |
| 주요 내용 | 생성/수정/삭제, Action, Determination, Validation, 필드 속성, 잠금/권한 제어 방식 | Action 실행, 값 계산, 유효성 검증, 권한 판단, 필요한 저장 로직 |

## 선언과 구현은 어떻게 연결되나?

BDEF에서 Validation의 실행 시점과 트리거를 지정하면, RAP는 해당 조건이 충족될 때 Behavior Pool의 메서드를 호출한다. 무엇을 검사하고 어떤 경우에 실패로 처리할지는 그 메서드에 작성한다.
Action과 Determination도 BDEF에서 선언하고, 실제로 수행할 업무 로직은 대응하는 메서드에 작성한다.

표준 동작 : CRUD
| 동작 | 의미 | BDEF에서의 선언 |
|---|---|---|
| Create | 새 데이터 생성 | create; |
| Read | 데이터 조회 | 별도의 read; 선언 없이 제공 |
| Update | 기존 데이터 수정 | update; |
| Delete | 기존 데이터 삭제 | delete; |

| 구현 방식 | 표준 생성·수정·삭제를 처리하는 주체 |
|---|---|
| Managed | BDEF에 선언한 표준 동작은 RAP 프레임워크가 처리. 개발자는 Action이나 Validation 같은 업무별 로직을 구현 |
| Unmanaged | 개발자가 BDEF에 선언한 표준 동작도 직접 구현하거나 기존 업무 로직에 연결 |
