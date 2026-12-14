# RAP Behavior Pool의 Handler와 Saver

RAP에서는 Behavior Definition(BDEF)에 BO의 동작을 선언하고, Behavior Implementation에 개발자가 맡는 로직을 작성한다. 이 구현이 들어가는 ABAP 클래스가 Behavior Pool이다.
그 안에서 Handler는 개별 BO 동작을, Saver는 저장 시퀀스의 각 단계에 필요한 처리를 구현한다.

## Handler 메서드는 어떻게 호출되나?

BDEF에 Action을 선언하고, Behavior Pool에서 FOR ACTION으로 해당 Action에 Handler 메서드를 연결한다.
소비자가 EML이나 OData를 통해 Action 실행을 요청하면 RAP 런타임이 연결된 Handler 메서드를 호출한다. 개발자는 메서드 안에 실제 업무 로직을 작성한다.

Action 실행 요청 → RAP가 연결된 Handler 메서드 호출 → 메서드 안의 업무 로직 실행

같은 BDEF에 선언된 동작도 각자의 실행 조건을 따른다. FOR VALIDATE ON SAVE는 BDEF의 Validation에 연결되는 Handler 메서드다.
Action의 실행으로 데이터가 바뀌었더라도, 이 Validation은 저장 시점에 선언된 트리거 조건이 충족될 때 호출된다.

## Saver 메서드는 언제 호출되나?

저장이 요청되면 RAP가 저장 시퀀스(Save Sequence)를 시작한다. Saver에서는 check_before_save 같은 메서드를 REDEFINITION으로 재정의해 특정 저장 단계에 필요한 로직을 작성할 수 있다.
재정의한 메서드는 RAP가 해당 저장 단계에서 호출한다.

일반 Managed RAP에서는 Saver 메서드를 직접 작성하지 않아도 프레임워크가 기본 DB 저장을 처리한다.
Managed with Unmanaged Save처럼 기본 저장을 직접 맡는 경우에는 save_modified를 구현한다.

| 구분 | 무엇에 연결하나? | 언제 호출되나? |
|---|---|---|
| Action Handler | BDEF에 선언한 Action | 해당 Action이 요청될 때 |
| Validation Handler | BDEF에 선언한 Validation | 저장 시점에 선언된 트리거 조건이 충족될 때 |
| Saver | 저장 시퀀스의 정해진 단계 | 저장 시퀀스가 해당 단계에 도달할 때 |

### Managed RAP에서 Saver를 직접 구현하는 경우

기본 Managed RAP에서는 프레임워크가 BO 데이터를 DB에 저장하므로, 기본 저장만으로 충분하면 Saver를 직접 구현할 필요가 없다.

- Additional Save (with additional save)는 기본 저장을 유지하면서 같은 저장 과정에서 별도 처리도 실행해야 할 때 사용한다. BO 데이터와 함께 애플리케이션 로그를 남겨야 한다면, 추가 로직을 save_modified에 작성한다. RAP는 이 메서드를 최종 커밋 전에 호출한다.
- Unmanaged Save (with unmanaged save)는 기본 저장 로직 자체를 대체해야 할 때 사용한다. 이 경우 save_modified에서 저장 로직을 직접 구현한다.

ON SAVE Validation은 BDEF에 선언한 검증을 Handler에서 구현하는 것이므로, 저장 시점에 검증만 필요하다면 Saver를 추가할 필요는 없다.

