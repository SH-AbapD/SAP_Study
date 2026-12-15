# Header/Item 구조와 문서 간 참조

SAP 업무 문서는 보통 Header에 공통 정보를 두고, Item에 행별 내역을 둔다. Header와 Item을 합치면 문서 한 건이 된다. 문서 간 참조는 그 문서나 Item을 다른 문서나 Item과 연결하는 정보다.

## 회계전표로 보는 Header와 Item

회사코드 1000에서 소모품을 사고 현금 50,000원을 지급했다고 가정한다. 이 거래를 회계전표 001로 기록하면 다음과 같다.

회계전표 001
├─ Header: 회사코드 1000, 회계연도 2026, 전표번호 001, 전기일 12월 15일
├─ Item 001: 차변 소모품비 50,000원
└─ Item 002: 대변 현금     50,000원

Header에는 어느 회사가 언제 전기했는지 기록한다. Item에는 어느 계정에 얼마를 차변이나 대변으로 기록했는지 담는다. 이 전표는 Header 1건과 Item 2건으로 구성된다. 전표번호 001은 Header에 들어가는 필드 값 하나다.
## DB에서는 Header와 Item을 어떻게 연결하나?

FI 회계전표의 예에서는 BKPF에 Header를, BSEG에 Item을 저장한다. BSEG의 각 행에는 계정과 금액뿐 아니라 어느 Header에 속하는지 확인할 수 있는 전표 키도 들어 있다.

| 테이블 | 회사코드 | 회계연도 | 전표번호 | 행별 정보 |
|---|---|---|---|---|
| BKPF | 1000 | 2026 | 001 | 전기일 12월 15일 |
| BSEG | 1000 | 2026 | 001 | 라인 001, 차변 소모품비 50,000원 |
| BSEG | 1000 | 2026 | 001 | 라인 002, 대변 현금 50,000원 |

회사코드,회계연도,전표번호가 같으므로 두 Item은 같은 Header에 속한다. 그 전표 안에서 Item 한 줄을 찾으려면 라인 번호까지 사용한다.

## 이 구조를 RAP와 Fiori에서 어떻게 표현하나?

직접 전표 형태의 RAP BO를 설계한다면 Header와 Item을 각각 별도의 Interface View로 만들고, 둘을 하나의 BO로 묶는다.

1. Interface 계층: Header를 Root로 두고 composition으로 Item을 연결한다. Item에서는 association to parent로 자신이 속한 Header를 가리킨다. 이때 Item에 들어 있는 헤더 키가 연결 조건이 된다.
2. Projection 계층: Header와 Item의 Projection View를 각각 만든다. Header Projection의 Item 연결이 Item Projection을 가리키도록 redirected to composition child로 지정하고, Item 쪽 부모 관계도 redirected to parent로 이어준다.
3. 서비스와 화면: 두 Projection을 OData 서비스에 노출한다. Fiori elements에서는 Header 상세 화면에 Item을 가리키는 Facet을 설정해 하위 내역을 표로 표시할 수 있다. 

위 전표 001을 역분개한다면, 원전표 001과 별도의 역분개 전표가 연결된다. 원전표와 역분개 전표는 각자 Header와 Item을 가진 문서다. 이 연결을 따라가면 어떤 전표의 회계 효과가 취소됐는지 확인할 수 있다.

| 확인하려는 것 | 보는 관계 |
|---|---|
| 이 회계 라인은 어느 전표에 속하나? | Item → 자기 문서의 Header |
| 이 역분개 전표는 어느 원전표를 취소했나? | 역분개 전표 → 다른 문서인 원전표 |
