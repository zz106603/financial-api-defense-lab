# 위협·보안 요구사항·검증 근거

## 시나리오와 위협 추적

보호 자산은 금융 응답, 업무 동의 원장, 발급 키/세션/등록 자격, 필수 감사, 사고 조치 상태와 서비스 가용성이다. 각 요구사항의 신규 증거 상태는 **설계됨·미실행**이다. 구현 후 테스트 ID별 실행 기록을 [로드맵](roadmap.md)의 증거 규칙으로 연결한다.

| 위협 / 시나리오 | 공격자·경계·자산 | 위험·통제 ID | 잔여 위험 |
|---|---|---|---|
| T-01 UC-01/02/04 | 외부인/탈취자, 브라우저↔AS↔API, code·JWT·키 | High AUTH-01/02 | bearer 유출은 유효 시간 동안 재사용 가능. |
| T-02 UC-01/03/04 | 인증된 타 고객·제휴사, API↔DB, 계좌·필드·동의 | High Z-01/02 | 신규 projection/조인 누락, 허용된 데이터 수신 후 목적 외 사용. |
| T-03 UC-02/05/07 | 등록/정지된 제휴사 및 경합, AS↔API↔primary DB, 동의·epoch | High Z-02/03 IR-01 | 판정 시점 이전 진행 조회의 응답이 뒤늦게 도착 가능. |
| T-04 UC-03/07 | 내부자·권한 없는 운영자, 운영 경로↔DB, 제어 상태와 감사 | High Z-01 DATA-01 AUD-01 IR-01 | 승인자 계정 탈취와 고권한 DB 담당자 위협. |
| T-05 UC-04/06 | 익명 또는 정상 권한 남용자, 진입점↔API, 가용성·조회 범위 | High EDGE-01 DET-01 | 여러 진입점/IP의 집계 한계, 정상 배치 오탐. |
| T-06 UC-06/07 | 구성 오류·수집 장애·내부자, 감사 DB↔수집↔Grafana, 감사 원본·증거 | High AUD-01 DET-01 DATA-01 | 장기 장애 디스크 한계, 중앙 중복, DB 소유자의 변경 위험. |
| T-07 전 UC | 공급망·구성 오류·보안 정책 회귀, 빌드↔배포, 제품과 CI 자격 | High VER-01 EDGE-01 DATA-01 | 스캐너 사각지대, 저장소 설정과 지원 버전 변화. |

## 테스트 계약과 구현 위치

V-BASE는 Phase 1 선행 기준선이다. Docker 엔진과 실제 PostgreSQL에서 기존 Gradle 전체 회귀 및 Security Evals 기준선·격리 결함 탐지를 기록한다. 아래 V-01~12의 v2 검증과 별개의 실행 증거다.

| 요구사항 · 브리프 불변 조건 | 구현 경계 | 대표 테스트 ID와 판정 |
|---|---|---|
| AUTH-01 실제 OAuth/OIDC, 역할/클라이언트 매핑 · 1, 3, 4 | AS, SecurityConfiguration, identity | V-01 실제 AS 로그인·PKCE·code 교환 정상 및 잘못된 redirect/state/nonce/code 재사용/잘못된 client 거부. 고객·제휴·운영 주체·aud 분리, 고객·제휴 클라이언트 사이 동일 승인 고객 매핑, 등록 중복/부분 실패 시 활성화 차단. 인가 요청의 등록/redirect 검증과 token endpoint의 client 인증을 따로 검사한다. 세션 간 callback 혼용 및 브라우저 토큰·자격 노출을 검증한다. SYSTEM 자격의 금융 조회 거부. |
| AUTH-02 토큰·키 수명과 갱신/폐기 · 1, 3, 5, 11, 12 | AS 등록/세션, v2 JwtDecoder 및 validator | V-02 위조·잘못된 iss/aud/typ/alg/sub/scope·만료·미상 키 거부, ID Token 거부. 새/구 키 중첩, 장애의 캐시 허용과 상한, refresh 기본 비활성 확인 및 별도 P1-07에서 경쟁 교환·절대 만료·재사용 계열 폐기·로그아웃 정책 확인. code 재사용에 연결된 JWT 폐기 한계는 ASVS 판정에 별도 기록한다. |
| Z-01 기능·객체·필드 · 1, 2, 8, 10 | 필터/메서드 보안, AccountMapper, DTO | V-03 정상 및 반대 주체 BOLA/BFLA, 없거나 무권한 계좌 동일 오류, 거래 기간·빈 페이지·키셋, 금지 필드 키와 감사/오류 비노출. |
| Z-02 위임과 현재 동의 · 3, 4, 5, 6, 7 | authorize 승인 바인딩, SQL projection, consent revision | V-04 고객/제휴/client/동의/버전/계좌 교차 조합, scope 교집합, 만료 경계, 확대/재동의와 기존 토큰 거부. 표시 버전 변경 시 재승인, 원 승인 tuple 승격 금지, 좁은 행동 Scope로 발급 후 교환/갱신에서 복원 불가, 세부 범위는 고정 revision 및 SQL로 제한. |
| Z-03 변경·경합 · 6, 7, 9, 12 | primary READ COMMITTED, consent·partner/client 상태 갱신 | V-05 제어된 PostgreSQL 경합(읽기 선행/커밋 선행 및 동일 토큰 새 요청), 타 고객 수정, 중복 갱신, 권한 변경과 감사 커밋 실패 원자성, 거부 감사 보존. |
| EDGE-01 API 보호 · 1, 8, 11 | 진입점·앱 제한기·브라우저 보안 | V-06 직접 접근/TLS 검증·허용 경로·CSRF/CORS·입력/자원 상한, 정상 한도·429, 앱 직접 접근/별칭 경로·위조 전달 헤더, 다수 client와 신규 키 포화, 앱/Nginx 재시작 및 런타임 장애 각각의 429/503·초기 버스트와 정상 영향. |
| DATA-01 최소 권한·시크릿 · 8, 10, 11 | DB 역할, 내부 네트워크·secret | V-07 각 역할 실제 로그인으로 허용·금지 SQL, AS/운영 네트워크 격리, 인증서·전용 자격, 역할 상속·SET ROLE·시퀀스·금융/감사 금지 DML. 백업에서 동일 epoch가 복원돼도 고객·제휴·운영·내부 서비스의 구 세대 거부 및 정지/철회 대사, 민감정보 비노출 확인. |
| AUD-01 필수 기록과 전달 · 8, 9, 10, 11 | 감사 서비스·outbox·중앙 로그 | V-08 SQL INSERT 및 commit 실패에서 금융 응답 차단, 400/401 유지, 변경 롤백, source 간 연계와 비노출, 중앙 장애·204 후보·260·합성 200·WAL 장애·ACK 경합·재처리, DB 원본 유실 0과 중앙 대사/중복 집계. 수락 후 검색 가시성과 재시작 뒤 복구 여부를 각각 확인한다. |
| DET-01 탐지/알림 · 8, 11 | R-01, 신규 규칙·Grafana | V-09 사건 라벨 대조와 지연·재시작·중복·알림 장애, R-01 v1 액션/사유/주체 호환성과 v2 제외 사유의 음성 대조, 서로 다른 고객 sub에 대한 동일 제휴사 집계, R-04의 0·size·size+1·중복 대조, 오탐·미탐과 정상 배치 분리. |
| IR-01 대응/복구 · 6, 9, 10, 11, 12 | 운영 권한·사건/조치·AS 폐기 | V-10 탐지→조사→정지·철회→기존 토큰 차단→승인된 복구. 권한 없는 조치·자기 승인·오래된 승인 재사용 차단, 응답 재생의 부작용 없음, AS 폐기/회전 미확인 중 재개 차단, 기존 pending·code·access·refresh·client 자격 각각 거부, 재개 허용 목록 밖 동의 및 철회/만료 미복원. 복원 세대 변경 시 모든 토큰 클래스와 AS의 구 pending/code/refresh 재활성화 금지. |
| VER-01 회귀와 품질 게이트 | Gradle/JUnit, Evals, Actions, 스캐너 | V-11 기존 전체+신규 회귀 및 Evals, 검사 도구 동작·병합 강제 각각 증거. V-12 장애·부하 증거와 승인된 기준 확인. |

## v1 기준선 매핑

| v1 정책 | 그대로 유지할 증거 | v2 검증 |
|---|---|---|
| INV-01/05, SEC-01/10 | JwtAuthenticationIntegrationTest, JwtConfigurationTest, AccountQueryApiIntegrationTest | V-01~04 |
| INV-02, SEC-02/03 | AccountQueryApiIntegrationTest, FinancialReadProjectionIntegrationTest, EVAL-01 | V-03 |
| INV-03, SEC-04/05/06 | AccountQueryApiIntegrationTest, PersistenceIntegrationTest, EVAL-02 | V-03/04 |
| INV-04, SEC-07 | ConcurrencyIntegrationTest, AccessGrantConcurrencyIntegrationTest, EVAL-03 | V-04/05/10 |
| INV-07, SEC-08 | AccessGrantApiIntegrationTest, AccessGrantConcurrencyIntegrationTest, 독립 감사 검증 | V-05/08 |
| INV-06, SEC-09 | DTO 응답 계약 AccountQueryApiIntegrationTest, EVAL-04 | V-03 |
| SEC-11 | DetectionIntegrationTest, DetectionApiIntegrationTest, DetectionTimingIntegrationTest | V-09 |
| INV-07, SEC-12 | AccountQueryApiIntegrationTest, AccessGrantApiIntegrationTest, RequestFailureAuditIntegrationTest, ResourceReferenceGeneratorTest | V-08 및 각 오류 계약 |

실제 AS 토큰 왕복, 서명 키 기반 인증 테스트, MockMvc 모의 인증은 근거를 구분한다. SQL 상태, 감사 원자성, 경합은 실제 PostgreSQL로 실행한다. 기존 테스트와 EVAL-01~04는 유지하고, 후일 구조 변경으로 테스트 위치를 이관해야 하면 기존 및 대체 단언과 정상이 통과하는 증거를 매핑한다. Evals는 제품 원본을 바꾸지 않는 격리 하네스를 유지하며 정상 대조와 정의된 결함 테스트의 탐지력을 평가한다.

## ASVS 5.0.0 세부 검증 매핑

공식 고정 릴리스 ID를 사용한다. 표는 프로젝트가 선택한 검증 범위이며 모든 행의 실행은 미완료다. [OWASP ASVS 5.0.0 공식 CSV](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/docs_en/OWASP_Application_Security_Verification_Standard_5.0.0_en.csv).

| 요구사항 ID | 적용 계약 | 검증 |
|---|---|---|
| V2.2.1 · V2.3.1 | 입력 allowlist·기간/크기와 동일 고객의 순차 승인 | V-03/04/06 |
| V3.3.1 · V3.3.2 | 브라우저 쿠키 Secure·이름 접두사(`__Host-` 우선) 및 SameSite | V-01/06 |
| V8.2.1 · V8.2.2 · V8.3.1 · V15.3.1 · V15.4.2 | 명시적 기능·객체·필드 권한, 신뢰 서비스층, 동일 SQL 판정 | V-03~05 |
| V9.2.1 · V9.2.2 · V10.3.1 · V10.3.3 | Access Token 시각·유형·대상·안정된 주체 | V-01/02/04 |
| V10.2.1 · V10.5.1 · V10.5.2 · V10.5.3 · V10.5.4 | 로그인 CSRF 방어, nonce, 주체·issuer metadata·ID Token audience | V-01 |
| V10.4.1 · V10.4.3 · V10.4.4 · V10.4.6 · V10.4.10 · V10.4.11 | 정확한 redirect, 코드 수명, 필요한 grant 및 scope만, S256, 백채널 client 인증 | V-01/02 |
| V10.4.2 | 코드 2회 사용 거부와 연결된 발급 토큰의 폐기. 전자는 설계에 적용. 관련 JWT의 즉시 폐기는 현 구조로 증명되지 않아 부분 적용이다. 후자를 충족하려면 승인 계열 차단이나 JTI denylist 설계 결정이 필요하다. | V-01/02, 즉시 폐기 요구 충족 여부 별도 판정 |
| V10.4.5 · V10.4.8 | 공개 client는 제외한다. 회전 방식을 사용하면 기존 refresh 무효화 및 재사용 시 계열 폐기, 절대 만료를 검증한다. | P1-07의 V-02/05 |
| V12.2.1 · V12.3.1 · V13.3.1 | 외부·내부 TLS 및 비밀 관리. 격리 CA로 평가하며 런타임 마운트는 완전한 vault 생명주기 통제의 일부만 평가한다. | V-06/07 |
| V16.2.1 · V16.2.4 · V16.2.5 · V16.3.1 · V16.3.2 · V16.4.2 · V16.4.3 · V16.5.1 · V16.5.3 | 이벤트 상관, 민감정보 최소화, 성공·실패 인증/인가 기록, 로그 보호 및 독립 수집, 오류 비노출·안전한 실패 | V-01/03/07~09 |

sender constraint·PAR·강한 비대칭 client 인증(V10.3.5, V10.4.13/14/16)은 심화로 보류한다. 여러 AS를 지원하는 V10.2.2 및 동적 등록 V10.4.7은 이 범위에 적용하지 않는다.

## 표준 선정, 게이트 및 지표

- OWASP API 2023은 API1 BOLA(T-02), API2 인증(T-01), API3 속성/T-02, API4 자원/T-05, API5 기능/T-04, API8 구성/T-06/07, API9 인벤토리/T-07의 분류에 쓴다. API6은 과다 조회·동의 생성 남용 한도로 부분 적용한다. 임의 외부 URL/외부 데이터 연계가 없는 MVP는 API7/10 전용 기능을 추가하지 않으며 고정 JWKS·proxy 경계를 확인한다.
- ASVS 5.0의 V2 입력·업무 논리(V-03/06), V3 웹 프런트엔드(V-01/06), V6 인증·V7 세션·V9 토큰·V10 OAuth/OIDC(V-01/02), V8 인가(V-03~05), V12 통신 및 V13/14 구성·데이터(V-06/07), V16 로그·오류(V-08)를 선정한다. 브라우저 기능은 승인·로그인 최소 화면으로 제한하고 전체 수준 인증을 주장하지 않는다.
- RFC 9700 §2/§4 및 OIDC Core code flow는 PKCE, 리디렉션, 세션, 토큰 보호의 기준이다. FAPI 2.0 참고 범위는 강한 TLS·클라이언트 분리·OAuth 방어다. PAR/DPoP/mTLS/Private Key JWT는 선택 범위로 남기며 FAPI 준수를 주장하지 않는다.
- PR은 기존 build/test와 SAST·SCA·secret·image 결과를 보존한다. 격리 v2 스택의 DAST 및 Evals는 보호된 실행 흐름에서 High 보안 변경 승인 전 증거를 생성한다. 미실행·검사 오류를 녹색으로 처리하지 않는다. 승인된 예외에만 사유·책임자·보완·만료를 기록한다. Critical/High 미승인 0건이 게이트다. Actions는 최소 권한, 외부 PR에 영구 자격 미제공, 도구/이미지 digest 고정, 검사 게이트와 ruleset required checks를 각기 확인한다. 워크플로 실행 성공과 실제 병합 차단 증거는 별도다.
- 탐지는 rule+subject+고정 사건 시간창을 평가 단위로 사용한다. 고정 seed와 정상 배치·오탐 대조를 포함한 라벨 데이터에서 튜닝/평가 분리, TP/FP/FN/TN, Recall·Precision·FPR(분모 0은 N/A), 관측~탐지·알림 P95와 중복수를 남긴다.
- 같은 호스트/Compose/데이터·워밍업·읽기/거부 시나리오 비율로 TPS, P50/P95/P99, 정상 실패율, CPU·메모리·DB 풀 사용률, 회수 반영 시간, 필수 이벤트 유실 및 장애 복구 시간을 수집한다. 비교 불가 구간을 명시하고 목표치와 데이터는 본 평가 전에 승인·동결한다.
- 최종 판정은 MUST 요구사항 검증률 100%, 필수 회귀 전부 통과, 정의된 무단 접근 차단 100%, 유효 결함 탐지 100% 목표, INVALID/timeout/미실행 별도 보고와 승인되지 않은 Critical/High 0건이다. Agent 효과 측정은 제품 판정과 별도다.

공식 기준 [OWASP API Security](https://owasp.org/API-Security/), [ASVS 5.0](https://asvs.owasp.org/), [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html), [FAPI 2.0](https://openid.net/specs/fapi-security-profile-2_0-final.html).
