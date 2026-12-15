# Managed Numbering과 수동 채번

RAP에서 채번을 설계할 때는 어떤 필드에 값을 넣는지, 번호를 어디서 얻는지, 언제 부여하는지를 구분한다.

SAP 문서에서 RAP의 Numbering은 BO의 기본키에 값을 부여하는 기능을 뜻한다. 비키 필드에 업무번호를 넣는 것도 업무상 채번이지만, RAP의 키 채번 기능과는 구분한다.

## Managed Numbering과 수동 채번의 차이

Managed Numbering은 RAP 프레임워크가 CREATE 요청을 처리할 때 UUID 기술키를 자동으로 부여하는 방식이다.

Managed BO의 RAW(16) UUID 키에 BDEF에서 readonly와 numbering : managed를 지정한다. 별도로 둔 업무번호는 이 설정으로 채워지지 않는다.

이 글에서 수동 채번은 개발자가 번호 부여 로직을 직접 구현하는 방식을 말한다. 실행 시에는 프로그램이 번호를 자동으로 부여한다.

사용자가 입력하거나 다른 시스템이 이미 정한 값을 CREATE 요청의 키로 전달하는 방식은 External Numbering(외부 채번)이라고 한다.

## 번호를 얻는 방식과 도구

| 방식 | 값을 어떻게 얻나? | 선택 기준 |
|---|---|---|
| Managed Numbering | RAP가 UUID를 생성 | 업무용 순번이 필요 없는 기술키에 적합 |
| Number Range Object | SAP가 관리하는 번호 구간에서 다음 번호를 발급 | 시스템이 업무용 순번을 발급할 때 적합. 구간과 버퍼 설정을 관리해야 하며, 설정에 따라 번호가 건너뛸 수 있음 |
| MAX + 1 | 업무 테이블의 현재 최대 번호에 1을 더함 | 구현은 간단하지만, 두 요청이 같은 최대값을 읽으면 같은 번호를 계산할 수 있음. 동시 채번을 제어해야 함 |
| 커스텀 카운터 | 별도 테이블에 마지막 발급 번호를 저장하고 갱신 | 표준 번호 구간으로 처리하기 어려운 규칙이 있을 때 고려. 잠금, 갱신, 실패 처리를 직접 설계해야 함 |
| 외부에서 값 전달 | 사용자나 연동 시스템이 정한 값을 받음 | 이미 정해진 식별자를 그대로 사용해야 할 때 적합. 필요한 범위에서 유일성을 확인해야 함 |

Number Range Object를 사용할 때 ABAP Cloud에서는 CL_NUMBERRANGE_RUNTIME=>NUMBER_GET으로 번호를 가져온다.

```
cl_numberrange_runtime=>number_get(
  EXPORTING
    object      = 'ZNR_DOC'
    nr_range_nr = '01'
  IMPORTING
    number      = DATA(lv_number) ).
```

번호 구간은 SAP가 관리하고, 발급받은 숫자를 어떤 형식으로 만들어 어느 필드에 넣을지는 개발자가 정한다. 중복되지 않는 번호를 발급하는 것과 빈 번호 없이 연속으로 발급하는 것은 별개의 요구사항이다.

| 대상과 시점 | RAP에서의 처리 방식 |
|---|---|
| 기본키를 생성할 때 부여 | Early Numbering을 사용. Managed BO에서 개발자가 키 값을 정하려면 early numbering을 선언하고 Handler의 FOR NUMBERING에서 구현. Managed Numbering도 생성 시점에 UUID를 부여하는 방식 |
| 기본키를 저장 단계에서 부여 | Late Numbering을 사용. late numbering을 선언하고 Saver의 ADJUST_NUMBERS에서 최종 키를 부여한 |
| 비키 업무번호를 생성할 때 채움 | CREATE를 트리거로 하는 Determination에서 번호를 구한 뒤, 같은 트랜잭션의 버퍼에 UPDATE로 값을 채울 수 있음 |

Early Numbering : CREATE 요청 → FOR NUMBERING에서 100001 발급 → 버퍼에서 100001로 식별 → 나중에 DB 저장

Late Numbering : CREATE 요청 → 버퍼에서 임시 식별자로 관리 → 저장 전 검증 통과 → ADJUST_NUMBERS에서 100001 발급 → DB 저장

Early vs Late : "저장 전에도 최종 키가 필요한가"가 선택 기준. create 직후부터 기본키로 데이터를 조회한다면 Early, 저장 전 검증을 통과한 건에만 최종 번호를 부여하고 싶다면 Late

Number Range Object는 번호를 발급하는 도구이고, Early/Late Numbering은 BO의 키를 언제 부여할지 정하는 방식이다.

Number Range Object에서 받은 값을 키 채번에 사용할 수도 있고, Determination에서 비키 업무번호에 넣을 수도 있다. 따라서 Managed BO에서도 UUID 기술키는 프레임워크에 맡기고, 업무번호는 별도 로직으로 채울 수 있다.
