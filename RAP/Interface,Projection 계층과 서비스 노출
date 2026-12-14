# Interface/Projection 계층과 서비스 노출

RAP에서 Interface 계층은 Business Object(BO)의 기본 데이터 구조와 동작을 정의하고, Projection 계층은 그중 특정 서비스에서 제공할 데이터와 동작을 선택한다.
하나의 BO를 바탕으로 여러 Projection을 만들 수 있으므로, 공통 업무 로직을 유지하면서 서비스마다 제공 범위를 다르게 구성할 수 있다.

| 구성 요소 | 무엇을 정하나? |
|---|---|
| Interface CDS View Entity | BO를 구성하는 Root/Child 엔티티, 필드, Composition과 Association을 정의 |
| Base Behavior Definition | BO가 지원하는 생성/수정/삭제, Action 등 기본 동작을 선언 |
| Projection View | 기반 CDS 엔티티에서 서비스에 제공할 필드와 관계를 선택 |
| Projection Behavior Definition | 기반 BO의 동작 중 서비스에서 사용할 동작을 use로 선택 |
| Service Definition | 어떤 CDS 엔티티를 서비스에 공개할지 expose로 지정 |
| Service Binding | Service Definition을 OData 프로토콜과 서비스 유형(UI, Web API)에 연결 |

## 서비스 노출 흐름

Interface → Projection → Service Definition → Service Binding

Interface에서 BO가 무엇을 가지고 무엇을 할 수 있는지 정의한다. Projection에서 이 서비스가 어떤 필드와 동작을 제공할지 선택.
그다음 Service Definition에서 어떤 엔티티를 공개할지, Service Binding에서 어떤 방식으로 접근하게 할지 정함.
기반 BO에 필드나 동작을 추가해도 Projection에 포함하기 전에는 해당 서비스에 자동으로 노출되지 않음.
서비스에 동작을 노출하는 것과 사용자에게 그 동작의 실행 권한을 부여하는 것은 별개, Projection은 서비스가 제공하는 범위를 정하고, 실제 실행 권한은 BO의 권한 제어에서 판단.
