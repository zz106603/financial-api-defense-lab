# v2 상세 설계 리뷰 처리 기록

2026-12-15 · High · 설계 보완본. Spring Security AS 우선 후보, JWT/Resource Server, PostgreSQL/MyBatis 동일 SQL, Nginx 단일 인스턴스 한도, PostgreSQL 필수 감사와 Loki/Alloy/Grafana, 기존 회귀와 Evals를 설계 기반으로 유지한다. 브리프와 기존 사용자 변경은 보존한다.

| 항목 | 판정과 근거 | 반영 위치 · 남은 위험 |
|---|---|---|
| REVIEW-01 OAuth 책임 | **반영.** RFC 6749의 인가 요청 검증과 token endpoint client 인증을 구분했다. v1에는 디코더와 서버측 주체 매핑만 있어 AS와 Client의 역할을 별도 정의했다. | [아키텍처](architecture.md), P1-01~03/V-01. confidential Client의 PKCE 설정과 세션 저장의 실제 동작 검증 필요. |
| REVIEW-02 동의 바인딩 | **반영.** Spring OAuth2AuthorizationConsent는 OAuth authorities 기록이다. 표시본·승인·code를 서버 측 immutable tuple에 연결하고 교환/갱신 시 동일 관계를 확인한다. | [아키텍처](architecture.md), [데이터](data-api-design.md), P1-04/05. Spring 7.1.2 확장점, 재시작 및 두 저장소 경합 정책을 실험으로 입증해야 한다. |
| REVIEW-03 epoch·인증정보 | **반영.** pending/code/access/refresh/기존 client 자격의 수명과 정지 이후 정책을 구체화했다. 구 tuple의 epoch 승격을 금지하고 재개 때 새 인가, 별도 승인, 검토한 동의 ID/버전만 허용한다. refresh는 P1-07 검증 전 비활성. | [아키텍처](architecture.md), [운영](operations.md), V-02/05/10. DB와 AS의 정지·회전 확인, 백업 복구 세대 검증 필요. |
| REVIEW-04 Scope와 세부 필드 | **반영.** 행동 Scope만 축소 승인하도록 MVP 계약을 확정 후보로 제시했다. 계좌·필드·기간은 고정 revision으로 제한한다. 인가 화면에서 별도 세부 범위 조합을 승인하는 기능은 보류하며 필요한 경우 더 좁은 업무 동의와 새 인가를 사용한다. | [데이터](data-api-design.md), V-03/04. 승인 UI가 실제 사용 범위를 오인시키지 않는지 확인 필요. |
| REVIEW-05 감사·탐지 | **반영.** 실제 제휴 행위자와 고객 sub를 분리하고, client·동의·객체·응답 예정 거래 건수와 R-01~04 집계 축을 정의했다. 실제 전송 완료 건수는 별도 근거가 필요하다. | [운영](operations.md), [데이터](data-api-design.md), V-08/09. 수집 누락·가명키 회전·시간창 품질을 측정해야 한다. |
| Loki 전송과 내구성 | **부분 반영.** 모든 2xx를 성공 처리하는 해석은 반려한다. 공식 문서의 260 및 200 무음 폐기와 WAL 한계를 근거로 정확한 응답 코드를 고정하는 실험 계약, 원본 보존·대사·재처리를 분리했다. | [운영](operations.md), V-08. 204는 후보이며 고정 버전과 실제 장애 시험 전 런타임 호환/내구성은 미검증이다. |
| DB 자격·요청 제한 | **반영.** 역할별 로그인 및 DataSource, 허용/금지 SQL, 우회·포화·두 계층 재시작/장애를 검증한다. | [아키텍처](architecture.md), V-06/07. 권한 부여 SQL, 정상 부하 영향, 수치·상한은 실험으로 결정한다. |
| ASVS 세부 ID | **부분 반영.** 5.0.0 공식 CSV에서 ID를 확인했다. bearer JWT 방식에서 V10.4.2의 재사용 관련 즉시 폐기는 부분 적용이며 sender constraint/PAR는 선택 범위다. | [검증](verification-plan.md). RFC 6749 §4.1.2는 code 재사용을 거부하고 가능한 경우 연결 토큰 폐기를 권고한다. ASVS는 선택한 항목에서 그 폐기를 더 엄격히 요구한다. 프로젝트에서 즉시 차단 범위를 최종 검토하고, 필요 시 승인 계열 차단을 설계한다. [RFC 6749 §4.1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.2) |
| 백업 복원 | **반영.** 정지·철회 대사, 외부 관리 복구 세대, 구 키/세션/자격 폐기, 불확실한 동의 기본 거부. | [운영](operations.md), V-07/10. 독립 보관 증거, 복원 절차와 복구 시간 목표는 미확정이다. |
| R-01 사유 호환성 | **반영.** 실제 v1 `DetectionMapper.xml`과 `AccountQueryService`를 대조했다. 기존 주체·액션·객체 거부 사유를 유지하고 v2 미존재· 기능/상태·입력 거부를 제외한다. | [현행 분석](current-state-analysis.md), [운영](operations.md), V-09. v2 직전/직후 호환 집계와 음성 대조 미실행. |
| 문서 이관 | **부분 반영.** 브리프의 mvp-status/grafana-monitoring 및 AGENTS.md의 v1 문서 참조 표에서 이전 위치를 확인했다. 요청된 보존 범위 때문에 외부 문서는 현재 위치 안내로 보완한다. | [설계 목차](README.md), [v1 현황](../v1/mvp-status.md), [v1 Grafana](../v1/grafana-monitoring.md). 원문 경로 정리는 별도 변경에서 추적한다. |
| Phase 1 세분화 | **반영.** 환경 기준선 → AS/Client/RS → stub 확장점 → 실제 금융 동의/SQL → 회수/경합 → 별도 refresh로 나누고 단위별 학습·정책·완료 증거를 정의했다. | [로드맵](roadmap.md). Docker 실제 기준선, 1A 호환성 실험과 1B 실제 검증은 각각 별도다. |

## 구현 전 결정 및 검증

- 독립 보완 설계 리뷰와 사용자 최종 승인이 구현 시작 조건이다. 구현 승인 후 첫 단위에서 기존 Docker·v1 기준선을 재검증한다. 다음 단위에서 Boot 4.1.2/Security 7.1.2의 실제 AS/JDBC·Client·RS 및 승인 저장/검증 확장점을 검증한다.
- 좁은 행동 Scope 지원, 실제 client 보관 방식, JWT 재사용/폐기 수준, refresh 발급 조건과 실제 도구 버전은 최종 설계 또는 실험에서 확정한다. 현재 설계는 코드 재사용을 거부하며 ASVS V10.4.2의 관련 JWT 즉시 폐기 충족을 주장하지 않는다.
- R-02~04와 호출량의 목표 임계치, 보존·복구 목표와 독립적인 복구 이력 보관, 미영향 동의 판정 기준, 게이트의 실제 저장소 강제 여부는 별도 증거가 필요하다.
- 보완본의 독립 설계 리뷰 후 복구 세대의 모든 토큰 적용, AS 승인과 code 저장 원자성, DB 권한 및 가명 참조, 재개 전 폐기·회전, refresh 대체 완료 기준을 반영했다. 2026-12-15 사용자 제공 최종 독립 리뷰 결과와 설계 방향·단계별 개발 계획 승인을 기록했다. 이번 실행 범위는 [P1-00](p1-00-baseline.md)에 한정된다. 호환성, AS 확장점, 코드 재사용 관련 JWT 폐기, refresh 안전성, Loki 내구성은 해당 단계의 실제 검증 항목으로 이어진다.
- 이번 설계 보완의 문서 검증과 향후 제품 검증은 별개다. 제품 구현이나 테스트 정책 변경은 승인 범위 밖이다.
