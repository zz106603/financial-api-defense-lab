# 설계 결정 기록

모두 제안 상태이며 [승인 항목](roadmap.md)을 거친 뒤 확정한다.

## ADR-01 인증 서버와 토큰 · AUTH-01~02

| 대안 | 가치와 비용 | 판정 |
|---|---|---|
| Spring Security 7.1 Authorization Server 별도 프로세스 | Boot/Java 경험 재사용, 표준 엔드포인트·JDBC 저장·토큰 커스텀 확장점 활용. 업무 동의 코드 바인딩이 용이할 가능성. 사용자·세션·클라이언트·키 운영과 확장점 검증 책임이 커진다. | 우선 제안. Boot 4.1.2 BOM은 Security 7.1.2를 관리한다. 7.1 공식 기능군과 Boot 4.1 starter 좌표를 확인했다. 레거시 1.x를 임의로 섞지 않는다. |
| Keycloak 격리 서버 | 사용자/MFA/클라이언트 관리 운영이 필수로 커지면 구체적 가치가 있다. OIDC PKCE 및 회전 기능이 있으나 업무 동의 버전 바인딩, refresh 때 재검증을 mapper/SPI 없이 충족하는지 확인이 필요하다. Java 앱과 별도 릴리스/DB 운영이 필요하다. | Spring 선택 검증 실패 또는 계정 운영 확대 시 재검토. |
| 관리형 OIDC | 운영 부담 감소 가능. 합성 격리 실행, 외부 계정·비용과 클레임 확장/이관 제약이 생긴다. | 이번 로컬 재현 범위에서 보류. |
| 기존 dev JWT | 회귀 준비 간단. 실제 OAuth 위임·클라이언트 인증·키 회전 부재. | 격리 회귀에만 사용. |

정확한 버전 호환성은 현행 BOM 확인과 후보 동작 실험으로 구분한다. 4.1 공식 좌표 페이지는 4.1.3, Security 참조는 7.1.3이며 현재 4.1.2/7.1.2를 그대로 증명하지 않는다. 현행 MyBatis 4.1.0 명시는 빌드와 과거 테스트로 근거를 두고, 최신 공개 가이드로 정확한 조합이 확인되지 않은 부분은 변경 전 런타임 클래스패스와 회귀로 확정한다. 승인 후 첫 실험에서 JDBC 저장/마이그레이션, AS·RS 실제 표준 발급·검증, 서버측 동의 바인딩, type·aud, 키 회전 및 refresh 경합을 입증한다. 실패 시 버전 조정이나 후보 전환을 재승인한다.

초기 AS 실험은 Code/Access 중심으로 진행하고, 승인 바인딩은 합성 stub을 사용해 실제 동의 모델과 분리한다. Refresh 회전은 후속 검증 단위에서만 활성화한다. 선택한 ASVS V10.4.2의 관련 JWT 즉시 폐기는 현재 직접 검증 구조의 잔여 차이로 기록한다.

JWT+DB 현재 상태는 요청마다 원격 introspection을 강제하지 않으면서 동의·정지를 저장소에서 즉시 집행한다. opaque+introspection은 개별 폐기에 유리하나 별도 가용성과 API↔AS 지연이 증가한다. JWT 캐시 유효기간과 유출 잔여 위험을 제한하고, 폴백은 검증된 캐시 키로만 한다. 기존 issuer 신뢰는 v2에서 차단한다.

공식 근거 [Boot 4.1 BOM](https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html), [Spring AS 모델](https://docs.spring.io/spring-security/reference/7.1/servlet/oauth2/authorization-server/core-model-components.html), [MyBatis 가이드](https://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/), [Keycloak 관리 가이드](https://www.keycloak.org/docs/latest/server_admin/index.html).

## ADR-02 동의와 인가 · Z-01~03

현재 SQL projection에 역할과 관계(고객 소유·제휴 동의), 속성(범위·기간·epoch)을 결합한다. Spring Security는 기능 RBAC을 담당한다. 외부 OpenFGA는 서비스 여러 곳의 그래프 관계 질의가 필요할 때 재검토한다. 현재 모델은 단순 관계이며 원격 판정과 DB 데이터의 즉시 정합성이 추가 과제다. DB RLS는 내부 오용 방어에 유효할 수 있으나 연결풀 신원 전달·이관 검증이 필요해 심화로 보류한다. 잘못된 조인·동의 확대가 가장 큰 위험이다. 동일 SQL 스냅샷, 상태·버전·epoch 조건과 실제 PostgreSQL 경합 증거를 배포 조건으로 둔다.

## ADR-03 API 진입점·제한 · EDGE-01

Nginx와 앱 로컬 제한의 조합을 제안한다. Spring Cloud Gateway는 토큰 인식 라우팅과 다수 백엔드가 필요할 때 가치가 있지만 release train 호환성과 추가 JVM/네트워크 경로를 요구한다. Redis는 여러 인스턴스의 공유 한도에 필요해질 때 재평가한다. 현재 제안은 단일 인스턴스에 한정하며 경계 우회·제한기 실패·재시작·IP 헤더를 검증한다. 제한기가 실패하면 정책에 따라 429/503이다.

## ADR-04 DB 역할과 이관 · DATA-01

같은 PostgreSQL 인프라에 금융 DB와 AS 저장소를 역할과 논리 데이터베이스로 분리한다. 단일 소유 계정은 감사 보호에 부적합하며 별도 클러스터는 이 규모에서 비용이 크다. 역할 DDL과 권한을 마이그레이션으로 관리하고 사전 GRANT·PUBLIC을 실제 로그인으로 확인한다. Flyway 검증이나 신규 역할 구성 실패 시 새 앱 트래픽을 열지 않는다. 백업 복원 시 외부 관리 복구 세대와 키를 새로 부여하고 독립 증거로 정지·폐기·동의를 대사한다. 확인 불가 상태는 비활성 유지하고 구 자격을 제거한 뒤 새 인가를 요구한다.

## ADR-05 이벤트와 대응 · AUD-01, DET-01, IR-01

PostgreSQL 필수 이벤트와 전달 상태, Grafana/Alloy/Loki를 우선 제안한다. 파일 수집만으로 업무 커밋과 전달의 간격을 보증하기 어렵고 브로커는 추가 운영 부담이 있다. 정확한 Loki 수신 코드와 PostgreSQL 원본·중앙 대사를 분리하면서 수집 장애·재전송·디스크 고갈 및 지연 커밋을 시험한다. 단일 읽기 역할과 사건 승인 절차를 적용한다. 중앙 스택 버전·호환성, 인증 및 ACK 증거는 초기 실험에서 확인한다.

## ADR-06 보안 검사 · VER-01

최소 후보는 Semgrep(SAST), Trivy(빌드 결과 Java SCA·이미지), Gitleaks(Secret), ZAP(격리 API 동적 검사), k6(부하)다. CodeQL은 저장소 사용 가능 여부와 Java 분석/실행 시간을 비교하고, Trivy 결과에서 transitive 누락이 나오면 Gradle 해석 SBOM 또는 Dependency-Check로 보완을 검토한다. Java 및 OpenAPI 지원은 공식 문서에서 확인했으며 구체적인 버전, 규칙 커버리지, 동일 검출 기준은 검증 전이다. 고정 버전/해시와 업데이트 흐름, 결과 검증, fail-closed 게이트, 검증 환경 접근 제한을 합의한다.

공식 근거 [Semgrep Java](https://docs.semgrep.dev/languages/java), [Trivy Java](https://trivy.dev/docs/latest/coverage/language/java/), [Gitleaks](https://github.com/gitleaks/gitleaks), [ZAP API Scan](https://www.zaproxy.org/docs/docker/api-scan/), [k6 Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/).
