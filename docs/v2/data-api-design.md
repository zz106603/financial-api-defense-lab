# 데이터와 API 계약

## 데이터 모델

기존 customer, partner, account, transaction_record를 재사용한다. 신규 업무 DB 모델의 시각은 timestamptz/UTC, 식별자는 내부 UUID를 기본으로 한다. AS의 사용자 세션, RegisteredClient, OAuth authorization/code/token 저장소는 AS 소유다.

| 모델 | 주요 데이터와 제약 |
|---|---|
| identity_binding | (issuer, subject) 유니크, CUSTOMER 또는 OPERATOR와 서버 UUID 매핑, 활성 상태. 한 issuer에서 동일 subject의 역할 충돌 금지. |
| partner / oauth_client | partner에 상태와 단조 증가 epoch 추가. client는 (issuer, client_id) 유니크, partner FK, 허용 scope, 상태와 단조 증가 epoch. client를 다른 partner에 재할당하지 않는다. 키 회전이나 재등록 시 구 ID 또는 epoch를 무효화한다. |
| consent | id, customer_id, partner_id, client FK, current_version, 상태, created_at/revoked_at. MVP에서는 한 동의가 승인 화면에 표시된 한 client에 한정된다. 동일 고객·client의 여러 동의는 명시적으로 선택하고 합치지 않는다. |
| consent_revision | (consent_id, version) PK, 목적 코드, 이용 시작·종료, 고객 승인 시각, 승인 정책 버전, 변경 사유 코드. revision은 추가 전용. valid_from < valid_until, 종료는 exclusive. 타깃 client나 partner 변경은 별도 동의로 발급한다. |
| consent_account | (consent_id, version, account_id) PK, 계좌 FK, 고객 소유 일치를 복합 FK 또는 쓰기 조건과 다중 행 원자성으로 보장. 계좌별 `profile`, `balance`, `transactions` 권한과 거래 날짜 범위 저장. profile은 별도 허용이며 balance·transactions에 암묵적으로 따라오지 않는다. |
| audit_event / delivery | audit에 이벤트 버전, source, event_id 및 사건 연계용 가명 client/consent 및 정책 버전 추가. PK event_id와 제한된 request_id, 원인 코드, 결과. 전달 상태는 별도 (destination,event_id) 키, lease, retry 및 ack 시간. 업무 감사와 같은 커밋으로 전달 후보 생성. |
| audit_access_detail | 금융 접근 감사에 필요한 schema version 및 구조화 필드. 기존 audit_event에 추가하거나 1:1로 동일 커밋한다. actor 유형/가명 ID, 고객·제휴사·client·동의(revision 포함)·계좌·인가 참조를 각각 분리해 가명화한다. 외부 전송은 정제 뷰로 제한하고 식별자 대사에 필요한 내부 매핑은 제한된 별도 권한으로 보호한다. 허용 거래에서만 returned_item_count를 0..size로 기록한다. |
| as_action_delivery | 금융 운영 감사와 함께 저장하는 AS 정지·폐기·자격 회전 명령 및 결과 상태. command_id 유니크, 대상 client/epoch, 조치 코드, 상태, 재시도/ACK 시각. 비밀이나 토큰을 포함하지 않는다. |
| security_incident / response_action | 사건 ID, 상태, 관련 알림/이벤트, 대상 가명 참조, 조치 종류·실행자·승인자·시각·사유 코드·결과. 이력 append-only. 요청 ID 및 idempotency key로 재시도 연결. |

조회 인덱스는 현재 동의 PK, 버전별 계좌 PK, (issuer,client_id), account의 거래 `(account_id, occurred_at DESC, id DESC)`, 감사 시간·규칙 집계 키와 전달 대기 인덱스를 우선한다. 오래된 revision은 감사·보존 계약과 맞춰 삭제 가능 여부를 결정한다. 기존 Flyway V1/V2는 그대로 두고 이후 migration만 추가한다. 기존 v1 접근 기록은 출처를 유지하며 grant에서 동의의 목적이나 사용자 승인을 합성하지 않는다.

## 승인 기록, 토큰 상한과 유효 권한

AS의 승인 레코드에는 `authorization_id`, 등록 client, issuer와 고객 subject, partner 참조, consent ID/버전, partner/client epoch, 복구 세대, 승인 Scope, 표시본 참조/digest, 승인 시각과 상태를 보존한다. 초기 pending의 만료·소비와 code의 일회성은 서로 다른 상태다. 업무 DB의 immutable revision이 세부 범위 상한의 원본이며 JWT에는 계좌 목록이나 거래 범위를 넣지 않는다. 재개 시 별도 승인 레코드의 동의 ID·버전 허용 목록을 현재 partner/client epoch에 묶어 기록한다. 누락된 동의는 비활성처럼 평가한다. 복구 세대는 복원된 DB가 자체 결정하지 않는다.

| 판정 층 | 허용 범위 |
|---|---|
| OAuth Scope | 요청 Scope ∩ 등록된 최소 Scope ∩ 업무 revision이 허용하는 행동. 빈 금융 행동 집합이면 제휴용 금융 발급을 거부한다. |
| 승인 당시 위임 상한 | 최초 승인 Scope 및 고정 consent ID/version이 지정한 immutable 계좌별 필드·거래 기간. code 교환에서 Scope 확대 금지. refresh 활성화 시에는 생략이면 직전 발급 상한, 명시하면 직전 상한 이하만 허용하며 한 번 줄인 Scope는 해당 계열에서 복원하지 않는다. |
| 현재 업무 정책 | 현재도 같은 버전·고객·제휴사·client·epoch·복구 세대이며 활성 상태여야 한다. 현재 등록 Scope와 요청 행동을 다시 교차 검사하고 계좌별 필드/거래 기간은 SQL에 적용한다. 동의 버전 변경은 이전 토큰 전체를 거부한다. |
| MVP의 축소 승인 | 더 좁은 **행동 Scope** 승인만 지원한다. 인가 화면에서 좁은 계좌·필드·거래 기간을 승인하는 기능은 보류한다. 필요하면 금융 동의를 좁은 범위로 새로 승인하고 새 인가를 수행한다. 별도 세부 범위 입력을 받는 인터페이스를 제공하지 않고, 내부 계약에 미지원 매개변수가 전달되더라도 금융 위임 설정에 사용하지 않는다. |

예를 들어 동의에 profile·balance·transactions가 모두 있어도 승인 Scope가 `accounts.read`뿐이면 거래는 거부한다. 잔액은 동일 계좌의 balance 범위가 있는 경우에만 반환한다. 거래가 승인됐더라도 요청 기간과 immutable revision의 계좌별 허용 기간의 교집합만 읽는다. 더 넓은 범위가 필요하면 새 인가를 수행한다.

## 인가 판정과 경합

- 기능 인가는 서버 매핑 역할, 등록 클라이언트·audience 및 scope 허용 목록을 교차 검사한다. CUSTOMER는 본인 조회·동의 관리, PARTNER는 위임 금융 GET, OPERATOR는 사건 조회·승인된 조치, SYSTEM은 지정된 내부 작업만 가능하다.
- SQL은 읽기 전용 REQUIRES_NEW/READ COMMITTED와 primary 사용을 유지한다. 고객은 검증된 소유권을, 제휴 조회는 요청 계좌 소유 고객·등록 client·partner·양쪽 활성 상태/epoch·복구 세대·현재 client 허용 Scope·재개 시 동의 허용 목록·정확한 consent ID/버전·현재 버전·동의 활성/기간·계좌 및 행동/필드 권한을 한 문에서 검사한다. 거래 날짜는 요청과 허용 범위의 교집합으로 좁히며 공집합은 허용된 계좌의 빈 페이지다. projection에서 비허용 필드를 읽기 결과에 싣지 않으며 직렬화 DTO에서 해당 키를 생략한다.
- 판정 시점은 **금융 조회 SQL 문 시작 시점**이다. 문 시작 스냅샷과 PostgreSQL `statement_timestamp()` 기준으로 [시작, 종료) 적용. 철회·정지 커밋 이후 시작한 SQL이나 만료 이후 시작한 SQL은 거부한다. 이전 스냅샷으로 읽기를 이미 시작한 요청은 당시 허용된 데이터를 필수 감사 커밋 후 응답할 수 있다. 리플리카·인가 결과 캐시·MyBatis 세션 캐시로 판정을 우회하지 않는다. 조회/정지 간 실제 PostgreSQL 경합 테스트로 이 계약을 고정한다.
- 동의 변경은 고객 소유와 expected version을 검사하고 새 immutable revision을 추가한 뒤 current_version을 조건부 증가시킨다. 확대·축소 모두 이전 버전의 새 조회를 차단한다. 중복 수정은 412, stale 동의 및 이미 만료·철회 상태와 충돌하는 업무 변경은 409. 재동의는 새 ID이다. 철회는 상태 변경과 감사 원자적 커밋, 동일 소유자의 반복 철회는 204 및 별도 요청 처리 기록. 운영 정지와 재개는 상태·epoch 및 감사의 단일 커밋. API의 조치 이후 AS 측 폐기가 실패해도 기존 epoch는 계속 거부된다.
- 권한 변경은 일관된 잠금 순서 `partner → client → consent`를 사용한다. 조건부 UPDATE와 제약으로 동시 정지·동의 승인을 직렬화하고, SQL 제한시간/교착 중 재시도 시 idempotency key로 중복 실행을 막는다. 승인 후 활성 상태가 중간에 바뀌는 경우 발급과 SQL에서 재검증한다. 운영 정지 시 영향 동의 회수는 사건 단위로 수행하며 전체 작업 완료 전 재개 금지.

## API 제안

API JSON은 새 v2 네임스페이스를 사용한다. OAuth/OIDC discovery를 기준으로 프로토콜 URI와 표준 오류를 사용한다. 모든 외부 API는 요청 ID, 고정 오류 코드 및 간단한 메시지를 사용하고 조회 응답은 no-store다.

| 메서드·경로 | 호출 주체와 범위 | 계약 |
|---|---|---|
| GET /api/v2/accounts/{accountId} | CUSTOMER 또는 위임 PARTNER, `accounts.read` | 200 {accountId, bankName, maskedAccountNumber, balance?}. profile 필요, balance는 별도 정보 허용 시만 포함. |
| GET /api/v2/accounts/{accountId}/transactions | CUSTOMER 또는 위임 PARTNER, `transactions.read` | `from`, `to` UTC 필수, 반개구간, `size` 기본 25/최대 100, `cursor` 선택. 최대 요청 기간 31일 제안. 200 {accountId, items:[{transactionId, occurredAt, amount, description?}], nextCursor?}. description은 MVP에서 고객만 사용. |
| POST /api/v2/consents | CUSTOMER, `consents.manage` | {partnerId, clientId, purposeCode, validUntil, accounts:[{accountId, fields, transactionFrom?, transactionUntil?}]}. validFrom은 승인 시각. 201 Location과 동의·버전·상태. 등록 client·활성 제휴사와 고객 소유 계좌를 검증. |
| GET /api/v2/consents/{consentId} | CUSTOMER 소유, `consents.manage` | 200 동의 상세, 강한 버전 ETag. 제휴사와 운영 API에는 금융 내용 미노출. |
| PUT /api/v2/consents/{consentId} | CUSTOMER 소유, `consents.manage` | If-Match 필수. 계좌/정보 범위, 목적, 종료 변경 전체 제출 후 명시 승인. 200 새 버전. partner/client는 고정. |
| DELETE /api/v2/consents/{consentId} | CUSTOMER 소유, `consents.manage` | 204 커밋 완료. 운영자가 철회할 때는 별도 사건 조치 사용. |
| GET /api/v2/ops/incidents/{incidentId} | OPERATOR 조사 권한, `incidents.read` | 200 사건, 제한된 참조·증거·조치 이력. |
| POST /api/v2/ops/incidents/{incidentId}/actions | OPERATOR 조치 또는 별도 승인 권한, `incidents.respond` | {action, targetRef, reasonCode, expectedState, approvalRef?}. 정지·선택 철회·복구 승인·재개, 201 조치 기록. 대상 실체는 사건에 연결된 서버 매핑으로 확인. |

계좌 기본 필드는 profile과 accounts.read를 요구한다. balance는 같은 계좌 revision에 명시된 balance 권한을 추가로 요구한다. 거래 공통 필드는 transactions와 transactions.read를 요구하며 description은 본인 CUSTOMER만 반환한다. 고객 본인 조회는 필요한 endpoint Scope와 소유권을 확인한다.

POST/PUT 변경과 운영 조치는 주체·행위별 `Idempotency-Key`를 사용한다. 동일 키의 본문 불일치는 409, 완료 응답을 재생할 때도 인증과 기능/객체 접근을 재검증한다. 재생은 처음 커밋된 조치의 역사적 영수증이며 현재 상태는 별도 GET으로 확인한다. 부작용과 승인 소비를 재실행하지 않는다. 재개 승인 참조는 사건·대상·정지 epoch·조치와 묶고 유효기간과 승인자 권한을 검증한다. 조치 요청자와 다른 승인자가 발급하고 상태 변경과 같은 트랜잭션에서 단회 소비한다. 거래 커서는 서버 보호 서명 또는 인증 암호화로 주체·client·동의 버전·계좌·기간·정렬 위치에 묶고, 매 페이지에서 현재 권한을 평가한다. 범위가 넓어지는 커서 재사용은 400. 입력 최대 길이·계좌 수(초안 10)·기간(동의 최대 90일 초안)은 승인 시 확정한다.

401은 누락/무효 토큰, 403은 인증된 주체의 기능 부족, 404는 객체 미존재·타인 객체·해당 위임 없음의 동형 응답이다. 인증된 client의 정지/구 epoch는 객체 조회 전후 모두 일관된 거부로 처리하며, 응답에서 대상 존재 여부를 구분하지 않는다. 400은 요청 형식, 428은 If-Match 누락, 412는 버전 불일치, 429는 제한, 503은 필수 정책이나 감사 처리 불가. v1의 API·테스트는 별도 격리 회귀 프로필에서 유지하고 v2 외부 진입점과 런타임에서 효력을 격리한다. 전환 롤백 시 v2 외부 경로를 닫고 진단하며 레거시 토큰을 신뢰하는 경로로 폴백하지 않는다.

스냅샷 기준 공식 근거 [PostgreSQL 18 READ COMMITTED](https://www.postgresql.org/docs/18/transaction-iso.html).
