# RAP 전체 구성과 Managed/Unmanaged의 차이

RAP(ABAP RESTful Application Programming Model)은 ABAP에서 업무 객체의 데이터 구조와 동작을 정의하고, 이를 서비스로 제공하는 개발 모델이다.
Business Object(BO)는 업무 데이터와 그 데이터에 적용되는 동작을 묶은 단위다. 

## RAP의 전체 구성

| 구성 요소 | 역할 |
|---|---|
| Database Table | 업무 데이터를 저장 |
| Interface CDS View Entity | BO를 구성하는 엔티티, 필드, 엔티티 간 관계를 정의 |
| Behavior Definition (BDEF) | BO가 제공하는 동작과 그 동작에 적용할 규칙을 선언 |
| Behavior Implementation | 선언된 동작 중 개발자가 맡는 업무 로직을 ABAP으로 구현 |
| Projection View / Projection Behavior | 소비자에게 제공할 데이터와 동작을 선택 |
| Service Definition | 서비스에 공개할 엔티티를 지정 |
| Service Binding | 서비스 정의를 통신 프로토콜과 서비스 유형에 연결 |

Projection은 BO의 어떤 데이터와 동작을 제공할지 정하고, Service Definition은 어떤 엔티티를 서비스에 포함할지 정한다. Service Binding은 그 서비스를 어떤 방식으로 제공할지 정한다.
BAP 코드에서 BO에 접근할 때는 EML(Entity Manipulation Language)을 사용한다.

## Managed와 Unmanaged의 차이

두 방식 모두 CDS로 데이터 모델을 정의하고, Behavior Definition으로 BO의 동작을 선언한다. 차이는 표준 동작, 트랜잭션 버퍼, 저장 로직을 누가 구현하고 관리하는지에 있다. 
트랜잭션 버퍼는 저장이 완료되기 전까지 BO의 변경 상태를 유지한다.

트랜잭션 버퍼 : RAP Business Object의 변경사항을 DB에 확정하기 전까지 임시로 보관하는 메모리 영역

| 표준 생성·수정·삭제 | BDEF에 선언한 표준 동작을 프레임워크가 처리 | 개발자가 필요한 동작을 구현 |
| 트랜잭션 버퍼 | 프레임워크가 관리 | 개발자가 구현하고 관리 |
| DB 저장 | 기본적으로 프레임워크가 저장 시퀀스에서 DB에 반영 | 개발자가 RAP 저장 시퀀스에 맞춰 저장 로직을 구현 |
| 업무별 로직 | 개발자가 필요한 업무 규칙을 구현 | 개발자가 표준 동작과 함께 필요한 업무 규칙을 구현 |

Managed with Unmanaged Save에서는 표준 동작과 트랜잭션 버퍼를 프레임워크가 관리하고, 기본 저장 로직을 개발자가 작성한 로직으로 대체한다.
따라서 BO의 구현 방식과 저장 방식은 따로 구분해서 봐야 한다.
