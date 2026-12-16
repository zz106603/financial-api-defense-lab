# 현행 시스템과 전환 범위

기준은 `docs/v2-design`의 HEAD `7317845`(Grafana PR #12 병합)와 작업 트리다. 기존 AGENTS.md·README 변경, v1 문서 이동 및 테스트 안내 수정, 신규 브리프가 있었다. 제품 코드·빌드·CI의 작업 트리와 HEAD 차이는 없었다. [README](../../README.md), [v1 설계](../v1/architecture.md), [데이터](../v1/data-model.md), [API](../v1/api-spec.md), [위협](../v1/threat-model.md), [검증](../v1/testing-ci.md)을 아래 구현과 대조했다.

| 영역 | 코드 및 설정에서 확인한 현황 | v2 처리 |
|---|---|---|
| 인증 | `SecurityConfiguration`은 RSA 2048비트 이상 고정 공개키, RS256, issuer, 시간 유예 0으로 검증한다. `RequiredJwtClaimsValidator`는 exp·aud·sub·principal_type을 검사한다. `JwtPrincipalConverter`가 DB auth_subject와 유형으로 UUID·역할을 매핑한다. Scope, OAuth client, JWKS, 실제 AS 연동은 없다. | Resource Server와 서버 매핑 유지. v2 디코더와 주체 모델 교체. `DevTokens.java`는 기존 격리 회귀에만 사용. |
| 금융 조회 | `FinancialReadAuthorizationService`의 READ COMMITTED·REQUIRES_NEW와 `AccountMapper.xml`의 소유권/활성 grant 조건 및 lateral projection이 실제 읽기와 판정을 결합한다. `AccountQueryService`가 404 동형 응답과 DTO를 제어한다. 거래는 size≤100, size+1, long OFFSET이며 큰 오프셋 작업량을 제한하지 않는다. | 조회 스냅샷과 DTO allowlist 유지. 동의·기간·클라이언트·제휴사·위임 바인딩을 동일 문에 추가. v2 거래는 커서와 기간 제한 적용. |
| 부여·회수 | `AccessGrantTransactionService`와 `AccessGrantMapper.xml`의 소유자 조건 및 조건부 UPDATE, 미회수 grant 부분 유니크가 핵심이다. 동의 목적·만료·버전·OAuth client 상태는 없다. | 커밋 경계와 중복 차단 유지. v2 동의 모델 도입. 구 grant는 v2 동의로 승격하지 않는다. |
| 감사 | `ReadAuditService`와 `GrantDeniedAuditService`는 독립 커밋, 성공 변경은 `GrantAuditService`와 같은 트랜잭션. 읽기 감사 저장/커밋 실패 시 503. `RequestFailureAuditService`의 실패는 기존 401/400을 바꾸지 않는다. `ResourceReferenceGenerator`의 HMAC으로 계좌 참조를 가명 처리한다. | 필수 경계 유지. 감사 계정 권한, 중앙 전달, 스키마 버전 및 운영 감사 추가. |
| 탐지·모니터링 | `DetectionMapper.xml`, `DetectionService`, `DetectionScheduler`는 최근 5분 객체 권한 위반 5회·계좌 3개, 기본 폴링 30초, 억제 5분, DB 경합 방지로 R-01을 실행한다. dev는 30초 창/억제·2초 폴링. Grafana는 전용 읽기 계정으로 감사·알림·억제 세 테이블을 조회하며 Compose에서 통합 알림을 끈다. | R-01 유지, 중앙 수집·후속 규칙·알림과 사고 대응 추가. 늦은 커밋·장기 중단 재처리 별도 검증. |
| DB·환경 | Flyway V1 업무 테이블 7개, V2 detection_state로 합계 8개. Postgres 18.1, Grafana 13.3.1 선택 프로필, loopback 포트. dev/local 앱 계정과 Compose 초기 DB 계정이 같은 기본값이며 Flyway 전용 계정이 없다. 앱 loopback 및 고정키·외부 HMAC 시크릿 사용. | PostgreSQL/Flyway/MyBatis/Compose 유지. 스키마·역할/네트워크/비밀 관리 경계 보강. |
| 테스트·CI | Java 21·Gradle 8.14.3·Boot 4.1.2·MyBatis Starter 4.1.0. 로컬 캐시의 정확한 BOM은 Security 7.1.2, Flyway 12.4.0, JDBC 42.7.14, Testcontainers 2.0.5를 관리한다. `PostgresIntegrationSupport` 기반 실제 DB와 서명 JWT·모의 JWT 테스트가 공존한다. Ubuntu 24.04 CI는 PR/main push/수동 빌드, 별도 Evals는 수동 실행. 아티팩트 7일. | 기존 워크플로·테스트·EVAL-01~04 유지. 새 issuer 계약, 검사, 장애·부하 및 병합 차단 검증 추가. |

현재 탐지의 정확한 호환 키는 `DetectionMapper.xml`의 `principal_type/principal_id`, `DENIED/OBJECT_ACCESS_DENIED`, 네 기존 액션이다. `AccountQueryService`는 미존재를 `RESOURCE_NOT_FOUND`로 분리한다. v2에서는 제휴사 토큰의 고객 sub를 탐지 행위자로 사용하면 기존 집계 의미가 바뀐다. [운영 설계](operations.md)에 행위자와 고객을 분리하고 v1 입력과 겹치는 v2 객체 거부만 R-01에 연결하는 계약을 기록했다.

## 검증 증거의 범위

- 역사적 원격 증거는 [v1 MVP 기록](../v1/mvp-status.md)의 `fb0b055` 기준 CI 189개 성공과 Evals 4/4 탐지다. 현 HEAD의 새 실행으로 간주하지 않는다. 과거 아티팩트 원본은 이번에 재다운로드하지 않았다.
- 후속 [Grafana 검증 기록](../v1/grafana-monitoring.md)은 로컬 194개 통과, 실제 Grafana 헬스·쿼리, 익명 401과 R-01 재알림을 보고한다. 화면 렌더링과 운영 부하는 미검증이었다.
- 이번에는 `python -m unittest discover -s scripts/tests -p test_security_evals.py` 12개 통과. Python 하네스 단위 테스트 범위다. Java 21.0.7과 Python 3.11.9를 확인했다. Docker CLI 29.9.2에서 Linux 엔진 named pipe 연결 실패로 제품 통합·Compose 및 Evals 전체는 재실행하지 않았다. 브랜치 보호, 운영 스캐너 결과, 제품 호환성 실험은 미확인이다.
- v1 Agent 작업 효율 및 하네스 개선 효과의 미측정 항목은 [기존 기록](../v1/mvp-status.md)에서 계속 추적한다.
