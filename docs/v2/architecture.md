# 목표 아키텍처

## 신뢰 경계와 책임

```mermaid
flowchart LR
  U["고객 · 운영자 브라우저"] --> G["TLS 진입점"]
  G --> C["서버 측 OAuth Client"]
  C -->|"TLS backchannel"| AS
  C -->|"Access Token"| API
  G --> AS["OAuth/OIDC 인증 서버"]
  G --> API["Spring 금융 Resource Server"]
  AS --> S["AS 전용 저장소"]
  AS -->|"내부 서비스 인증 · 동의 확인"| API
  API --> DB["PostgreSQL 금융·동의·감사"]
  DB --> W["수집·탐지 워커"]
  W --> L["중앙 로그 · 제한된 Grafana"]
  O["격리 운영 경로"] --> API
```

| 구성 요소 | 소유 책임 |
|---|---|
| AS | 로그인·세션, 등록 정보, 프런트채널 인가 요청 검증, 백채널 client 인증, 승인 결합, 코드·토큰·키 발급/폐기 |
| OAuth Client | 인가 시작과 callback, 세션별 state·nonce·PKCE 생성/저장, 토큰 교환 및 ID Token 검증, 서버 측 토큰 보관과 금융 API 호출 |
| Resource Server(RS) | Access Token 검증, 업무 신원 매핑, 현재 동의·운영 상태의 최종 판정, 동일 SQL 인가와 DTO·필수 감사 |

제휴사 업무 ID와 OAuth client ID는 별도이며 등록은 감사된 운영 절차로 수행한다. AS 내부 동의 조회와 운영 제어는 외부 공개 경로에서 분리하고 TLS·전용 인증·audience·내부 기능 권한을 적용한다. SYSTEM은 내부 검증을 호출할 수 있으며 금융 조회와 운영 조치 권한은 없다. 고객·제휴·운영 등록을 한 최소 Spring 서버 측 테스트 클라이언트의 분리된 세션/라우트·등록으로 시연할 수 있다.

## OAuth/OIDC 및 업무 동의

1. 고객용·운영자용·제휴사용 confidential 서버 측 클라이언트를 별도 등록한다. 고객 계정 및 운영 계정의 기능은 서버에서 매핑한다. 파트너 등록은 운영자가 승인하며 정확한 HTTPS redirect URI, 허용 scope, 상태, 유효한 client secret을 설정한다. API 매핑과 AS 등록이 모두 준비될 때까지 비활성 상태로 둔다. 공개 클라이언트, implicit, password grant, 금융용 client credentials는 이번 범위에서 제외한다.
2. **인가 시작.** Client가 난수 state, nonce, code_verifier를 생성하고 등록 ID, redirect URI, 요청 범위 및 브라우저 세션과 함께 서버 세션에 일회성·짧은 TTL로 저장한다. 브라우저로 보내는 것은 state·nonce·S256 challenge 및 공개 요청 매개변수다. AS는 `/authorize`에서 공개 client_id의 등록·활성 여부, 해당 client의 정확한 HTTPS redirect URI, 허용 code flow/scope 및 S256을 확인한다. 잘못된 redirect에는 리다이렉트하지 않는다. 브라우저 요청의 client_id는 등록 선택에만 사용한다.
3. **콜백과 교환.** Client는 같은 브라우저 세션의 state를 원자적으로 소비하고 고정 issuer/등록에 연결한 뒤 code·redirect URI·verifier를 백채널로 전송한다. AS의 token endpoint는 TLS 위 `client_secret_basic`으로 confidential client를 인증하고 code의 발급 client·redirect URI·만료·challenge·미사용 상태를 확인한다. AS는 nonce를 ID Token에 넣고 Client가 서명·issuer·audience·시각·nonce를 검증한 후 로그인 세션을 확정한다. 브라우저에는 불투명한 Secure·HttpOnly·SameSite 세션 쿠키만 부여한다. 검증용 단일 인스턴스에서는 토큰을 세션별 서버 메모리에 TTL로 보관하고 재시작 후 재인가한다. refresh가 활성화되어 내구 저장이 필요한 경우 접근제한·암호화·동시 갱신 보호를 별도 검증한다. 금융 API는 bearer 전용이며 로그인·승인 화면의 쿠키 세션은 CSRF 토큰과 프레이밍 제한을 적용한다.
### 고객 동의의 서버 측 바인딩

Spring `OAuth2AuthorizationConsent`는 고객이 client에 허용한 OAuth authorities 기록이다. 금융 API의 `consent_revision`은 목적·고객·제휴사·client·계좌·정보 필드·기간의 업무 동의 원장이다. Spring의 기존 scope 동의 기록이나 AS 로그인 세션으로 업무 승인 확인을 생략할 수 없다.

- 제휴용 인가 요청의 불투명 참조는 후보 선택에 사용한다. AS는 등록 검증 직후 고객 로그인으로 보내기 전에 신뢰 내부 API에서 현재 활성 partner/client의 epoch와 복구 세대를 얻어 pending에 고정한다. 로그인 후 계속할 때 그 값과 현재 값을 비교하고, 일치할 때만 승인 가능한 정확한 revision을 조회한다. 업무 DB가 아직 없는 실험에서는 동일 조건을 stub으로 검증한다. AS의 짧은 수명 pending 인가 트랜잭션에 issuer·등록 client·redirect·고객 세션·표시본의 consent ID/버전·epoch·요청 상한을 저장한다. pending에는 고정된 표시 데이터 또는 서버 계산 표시본 digest를 사용한다.
- AS는 해당 스냅샷의 제휴사·목적·계좌·필드·기간과 실제 요청 scope를 고객에게 표시한다. 승인 POST는 세션·CSRF·일회성 트랜잭션을 확인하고 표시한 동일 버전·epoch를 내부 API에서 재검증한다. 버전/상태 변경은 재조회·재표시와 새 승인으로 처리한다. AS 저장소의 단일 트랜잭션에서 pending을 소비하고, 승인 상태·표시본 digest·승인 시각·고객·범위와 일회성 code의 저장을 원자적으로 커밋한다. 저장 위치는 `OAuth2Authorization` 또는 동일 트랜잭션에 참여하는 연결 레코드다. 커밋 완료 전에는 code를 응답하지 않는다. 금융 DB 재확인은 별도 읽기이며 두 저장소 사이 분산 커밋은 요구하지 않는다.
- code 교환과 refresh는 저장된 승인 tuple의 고객·client·동의 버전·두 epoch·복구 세대와 범위를 확인한다. 내부 API가 현재 값과 **정확히 일치**하고 활성 상태라고 답해야 발급한다. token customizer는 승인값을 직렬화하며 현재 값으로 교체하지 않는다. 금융 DB 확인 직후 변경되는 경합은 RS의 동일 SQL이 최종 차단한다. 내부 확인 장애 시 새 금융 토큰을 발급하지 않는다.
- 1A 실험은 폐쇄 범위 stub으로 인가 요청/승인 저장, 코드 교환, 클레임 확장 및 오류 경계를 검증한다. 실제 금융 동의, 경합 보장, 업무 토큰 발급의 완료 판정은 1B 이후 실 DB 통합 검증에 따른다. 승인 확장점·트랜잭션의 정확한 구성은 실험으로 확정한다.

### 토큰 및 키
1. 금융 Access Token은 RFC 9068 형식의 JWT 제안이다. JOSE `typ=at+jwt`, 허용 RS256, 고정 `iss`, 용도별 `aud`(고객/제휴 금융 API 또는 별도 운영 API), `sub`, `client_id`, `iat`, `exp`, `jti`, `scope`, 용도 구분과 필수 위임 클레임을 검증한다. 고객·제휴·운영·내부 서비스용 v2 Access Token에는 모두 `recovery_generation`을 요구한다. RS 및 내부 수신자는 누락이나 불일치를 거부하고, AS는 모든 pending/code/refresh에도 해당 세대를 바인딩해 소비 전에 검사한다. 허용 수명·미래 iat 및 nbf(존재 시)도 검증한다. 제휴 토큰의 sub는 고객이며 `consent_id`, `consent_version`, `partner_epoch`, `client_epoch`, `recovery_generation`은 AS가 최초 서버 측 승인에서 복사한다. `scope`와 위임 상한의 관계는 [데이터와 API 계약](data-api-design.md)을 따른다. 단일 issuer에서는 안정적인 public subject를 사용하고, pairwise가 필요해지면 AS 내부 사용자 키 기반 매핑을 다시 검토한다. 고객·운영자 흐름에서 위임 토큰을 받아들이지 않는다. ID Token은 클라이언트 로그인에만 사용한다. 금융 API에서 토큰 헤더가 제시한 키 URL을 따라가지 않는다.
2. 초기에는 code와 access만 활성화한다. 제안 수명은 access 5분, code 60초, 시계 허용 오차 최대 15초이며 동의 종료는 DB 시계 기준 유예 없이 적용한다. refresh는 별도 구현 단위다. confidential client 전용, 절대 만료 최대 8시간 제안, 원래 승인 tuple과 Scope 상한 유지, 갱신당 단일 승자 및 이전 refresh 무효화, 재사용 감지 시 승인에 연결된 refresh 계열 폐기를 검증한다. 안전한 저장·회전·경합 제어를 증명할 때까지 새 Authorization Code로 갱신한다.
3. RFC 7009 폐기와 로그아웃은 관련 토큰/세션별 정책으로 처리한다. JWT가 서명 검증만으로 즉시 폐기되지는 않으므로 업무 차단에는 아래 상태 계약을 적용한다. 단일 JWT 즉시 폐기가 별도로 필요하면 JTI denylist 또는 opaque+introspection을 비교한다.
4. AS 개인키는 별도 시크릿 마운트와 권한으로 보호한다. JWKS의 새 키를 먼저 공개하고 캐시 전파 후 서명을 전환한다. 이전 키는 최대 유효 수명과 허용 오차가 지난 후 제거한다. 알려진 키는 검증된 캐시의 제한된 유효 기간 내에서만 사용한다. 초기 캐시 상한 제안은 5분이며 강제 폐기 시 보안 운영 경로에서 금지 kid/캐시 무효화를 한 뒤 재개한다. 미상 kid는 제한된 재조회 후 거부하고, 신뢰 캐시가 소진되고 검증 불가하면 보호 요청을 차단한다. AS 장애 동안에도 DB 인가·필수 감사가 가능한 기존 유효 토큰만 처리한다.

### 정지·재개와 복구 세대

| 인증정보 | 정지 이후와 재개 시 계약 |
|---|---|
| 진행 중 인가 요청·승인 | pending의 기존 epoch가 불일치하면 로그인 세션이 남아 있어도 중단한다. 재개 뒤 새 트랜잭션과 고객 재인증·승인을 요구한다. |
| Authorization Code | 최초 승인에 고정된 tuple만 사용한다. 교환 시 불일치·폐기·만료는 invalid_grant. 기존 code의 미사용 여부나 새 client secret 사용과 무관하게 재개 후에도 거부한다. |
| Access Token | 정지 커밋 이후 새 금융 SQL에서 active·epoch·복구 세대 불일치로 거부한다. 재개 때도 구 값은 유효해지지 않는다. |
| Refresh Token | 실험 완료 후 활성화하는 경우 최초 tuple과 계열 상태를 확인한다. 정지·재개 후 구 refresh는 invalid_grant. 최신 값으로 재발급하지 않는다. |
| 제휴 Client 자격 | 정지 후 AS에서 기존 자격을 비활성화·폐기하고 회전한다. 전달 및 AS 반영 확인 전 재개 금지. AS 반영 지연 중에도 현재 업무 상태 조회가 신규 승인·교환을 차단한다. 재개 이후에는 신자격만 인증된다. |

정지와 재개는 epoch를 전진시킨다. 재개 승인에는 다른 승인자와 재사용 가능한 **특정 동의 ID·버전**의 허용 목록을 바인딩한다. 미검토 동의는 조회·발급에서 기본 거부하고, 철회·만료된 동의는 목록 적용 대상에서 제외한다. 재사용 가능한 동의도 고객의 새 인가 절차를 거친다. 최신 상태를 입증할 수 없는 복원 DB는 격리하고 [복구 절차](operations.md)를 적용한다.

## 진입점·데이터 보호

- Compose에서 Nginx만 외부 포트를 공개한다. 고정 호스트·경로·메서드, TLS 1.2 이상 및 검증 가능한 인증서, 요청 크기/연결·헤더/읽기 시간 제한, 신뢰 proxy 헤더 재작성, 내부 직접 접근 차단을 검증한다. 서비스 간에는 관리된 CA로 인증서를 검증한다. OIDC discovery/JWKS 외 공개 URL은 허용 목록으로 관리한다. AS 브라우저 라우트와 bearer API 필터는 분리한다. bearer API는 쿠키 인증을 받지 않으며 CORS 기본 닫힘, 필요한 정확한 origin/method/header만 허용한다.
- Nginx는 신뢰 프록시에서만 주소를 수락하고 외부 전달 헤더를 재작성한다. IP/라우트 버킷과 연결 제한 뒤, 앱은 검증된 partner 전체·client 하위·endpoint 및 고객/운영 주체 버킷을 모두 통과해야 한다. client를 나눠도 partner 총량이 적용된다. 앱 포트 직접 접근과 별칭 경로를 막고, 버킷은 고정 메모리 상한과 활성 키의 보존 정책을 갖는다. 신규 키 포화는 429, 버킷/상태 초기화 또는 예기치 않은 장애는 금융 경로 503. 재시작은 빈 토큰 버킷으로 시작해 점진 충전하고 한꺼번에 최대량을 재부여하지 않는다. Nginx 자체 재시작 시에도 앱 한도가 적용된다. 동시성·페이지/기간·시간·풀 상한을 독립으로 유지한다. V-06에서 주소 위조, 다수 client/키, 재시작/포화/고장, 정상 사용자 영향과 Retry-After 의미를 검증한다.
- 각 프로세스에 전용 로그인과 자격을 발급한다. `migration_owner`는 NOLOGIN 객체 소유 역할이며 배포 실행 자격만 일시적으로 사용한다. `api_runtime`은 금융 읽기·특정 동의/상태 DML 및 감사 INSERT, `detector`는 정제된 감사 뷰 SELECT와 탐지·알림 DML, `exporter`는 전송 뷰 SELECT와 자신의 전달 상태 DML, `grafana_reader`는 대시보드 뷰 SELECT만 갖는다. AS는 별도 DB와 전용 실행/이관 로그인, 백업·복원은 격리 유지보수 계정을 사용한다. 워커가 앱 프로세스에 있더라도 역할별 DataSource를 분리하며 하나의 상위 권한으로 폴백하지 않는다. PostgreSQL PUBLIC CONNECT/CREATE/TEMP와 기본 GRANT·역할 상속·SET ROLE·시퀀스 권한을 점검한다. 런타임에 데이터베이스/객체 소유, 관리자·BYPASSRLS·복제 권한, 계좌·거래 원장 DML이나 감사 UPDATE/DELETE/TRUNCATE를 부여하지 않는다. 실제 로그인 및 권한 행렬은 V-07에서 검증한다.
- 시크릿은 저장소·이미지·CI 로그에서 제외하고 접근이 제한된 런타임 마운트로 전달한다. 응답과 브라우저 토큰 관련 페이지에는 no-store 적용. 감사·운영 로그에서 헤더·쿼리·본문·금융 데이터를 제외한다. 저장 데이터는 합성 데이터라도 키·인증 저장소 및 백업에 암호화와 복구 절차가 필요하다. 필드 암호화는 검색/복구 영향과 잔여 노출을 검토한 뒤 별도 결정한다.

공식 근거 [Spring AS 모델](https://docs.spring.io/spring-security/reference/7.1/servlet/oauth2/authorization-server/core-model-components.html), [Spring Client 인증](https://docs.spring.io/spring-security/reference/7.1/servlet/oauth2/client/client-authentication.html), [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749.html), [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636.html), [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html), [RFC 7009](https://www.rfc-editor.org/rfc/rfc7009.html), [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068.html), [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html), [Spring JWT](https://docs.spring.io/spring-security/reference/7.1/servlet/oauth2/resource-server/jwt.html), [Nginx 요청 제한](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html).
