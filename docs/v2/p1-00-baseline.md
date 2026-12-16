# P1-00 v1 기준선 검증

2026-12-15 KST · [설계 승인 기록](design-review.md) · **P1-00 부분 검증, 완료 기준 미충족**. 현재 원본의 전체 Java 테스트·실제 PostgreSQL·정상 대조는 통과했다. EVAL-01~04의 현재 결함 주입 판정은 미실행이다. P1-01 구현은 시작하지 않았다.

## 대상과 실행 환경

- 브랜치 `docs/v2-design`, HEAD `7317845af8595a2f3603ee5479b8bbd05207036c`. 기존 staged 문서 이관과 README·AGENTS.md 수정, v2 브리프 및 설계 문서가 있는 작업 트리였다. 제품 코드·테스트·빌드 설정·Compose·CI는 이 HEAD와 동일했다.
- Windows 11 x64, Java 21.0.7, Gradle Wrapper 8.14.3, Python 3.11.9, Docker CLI/엔진 29.9.2, Linux x86_64 엔진, Docker Compose v5.6.1. Testcontainers에서 실제 PostgreSQL 18.1을 시작하고 Flyway V1/V2 적용을 확인했다.
- 기본 샌드박스에서 Docker Desktop Linux named pipe 접근이 거부됐다. 호스트 권한의 읽기 확인 및 테스트 실행으로 해소했다. 기존 v1 Windows 검증과 같은 JVM IPv4 옵션을 이번 프로세스에서만 설정했다.
- 기존 `build`의 과거 검증 자료는 clean 전에 Git 제외 경로 `.gradle/p1-00-prior-build-20261215/`로 보존했다. Docker 볼륨이나 기존 DB 데이터를 삭제하지 않았다.

## 실행 및 증거

```powershell
docker version --format '{{.Client.Version}} {{.Server.Version}}'
docker info --format '{{.OSType}} {{.Architecture}}'
docker compose version
java -version
.\gradlew.bat --version
$env:JAVA_TOOL_OPTIONS='-Djava.net.preferIPv4Stack=true'
.\gradlew.bat clean test --no-daemon '-Dorg.gradle.jvmargs=-Xmx512m -Djava.net.preferIPv4Stack=true'
python --version
$env:PYTHONDONTWRITEBYTECODE='1'
python -m unittest discover -s scripts/tests -p test_security_evals.py
```

| 검증 | 실행·통과·실패·오류·skip | 증거 |
|---|---|---|
| Gradle 전체 clean test | 17개 suite, 194 / 194 / 0 / 0 / 0, 종료 0 | `build/p1-00/gradle-clean-test.log`, `build/p1-00/junit-summary.json`, `build/test-results/test/TEST-*.xml`, `build/reports/tests/test/index.html` |
| 실제 PostgreSQL 통합 | 14개 suite, 179 / 179 / 0 / 0 / 0. 전체 194개에 포함 | ApplicationIntegrationTest XML에 PostgreSQL 18.1 및 Flyway 적용. 스키마·실서명 JWT·객체 인가 SQL·회수 경합·필수 감사·탐지 및 Grafana DB 읽기 권한 테스트 포함 |
| Evals 정상 대조의 동일 테스트 | 12 / 12 / 0 / 0 / 0. 전체 194개에 포함 | 현재 AccountQueryApiIntegrationTest XML과 과거 BASELINE XML에서 실행 이름 12개 정확히 대조. `build/p1-00/normal-control-summary.json`. 별도 Evals 하네스 실행 결과는 아님 |
| Evals Python 도구 단위 테스트 | 12 / 12 / 0 / 0 / 0, 종료 0 | 위 unittest 실행 출력. 판정 도구 테스트이며 PostgreSQL 변형 검증과 별개 |
| Compose/Grafana 서비스 시연 | 선택 항목, 미실행 | DB 기반 Grafana 통합 테스트 5개는 통과했다. 컨테이너 UI·데이터소스·패널의 실제 서비스 시연은 이전 기록을 참조. |

## EVAL-01~04 판정과 기존 결과 비교

| ID | 현재 HEAD | 과거 원격 JSON 확인 |
|---|---|---|
| EVAL-01 | 미실행 | DETECTED, 예상 assertion 2건 |
| EVAL-02 | 미실행 | DETECTED, 예상 assertion 1건 |
| EVAL-03 | 미실행 | DETECTED, 예상 assertion 1건 |
| EVAL-04 | 미실행 | DETECTED, 예상 assertion 1건 |

과거 [v1 원격 검증](../v1/mvp-status.md)은 `fb0b05548150703e6e6ad30ae4bb2939b923006b`에서 189개 회귀 및 정상 대조 12개, 결함 4/4 탐지를 기록했다. 당시 JSON은 `.gradle/p1-00-prior-build-20261215/remote-verification/45324567917/20261124T041107429316Z/report.json`에서 대조했다. 과거 로컬 [Grafana 검증](../v1/grafana-monitoring.md)은 모니터링 테스트 5개를 더한 194개를 기록했다. 현재 194개는 그 테스트 개수와 일치하고, 현재의 원본 SQL·감사·탐지 회귀에서 실패는 관찰되지 않았다.

이번에는 취약 변형 생성·실행을 진행하지 않았다. 현행 결과에서 **미실행 4건**이며 DETECTED/SURVIVED/INVALID/timeout 판정은 없다. 과거 4/4 결과나 현재 정상 대조 12/12를 현재 변형 검증 통과로 대체하지 않는다. 후보 AS 호환성·확장점, code 재사용 관련 JWT 폐기, refresh 안전성 및 Loki 내구성은 기존 계획의 해당 단위에서 검증할 항목이다.

## 판정

전체 회귀·실 DB·정상 대조의 증거는 확보했다. 현재 HEAD의 EVAL-01~04 탐지 증거가 없어 P1-00 전체 완료 기준은 충족하지 못했다. 승인 범위는 P1-00이며 후속 구현은 진행하지 않았다.
