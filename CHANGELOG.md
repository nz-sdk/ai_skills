# Changelog

이 repo 의 변경 이력은 **사람이 갱신한다**(release-please 를 쓰지 않는다).

- PR 마다 아래 「Unreleased」의 맞는 섹션에 한 줄을 더한다 — `**<스킬명>:** 무엇 (#PR)`.
- Release 를 만들 때 「Unreleased」를 그 버전 · 날짜 제목으로 바꾸고 빈 「Unreleased」를 새로 둔다.
- 스킬별 버전은 각 `SKILL.md` 의 `version` 이다. 이 파일의 버전은 repo 전체의 Release 다.
- 섹션 이름은 bridge-web · bridge-api · bridge-auth 의 CHANGELOG 와 같다(기능 · 버그 수정 · 문서 · 빌드 · 설정 …).

## [Unreleased]

### ⚠ BREAKING CHANGES

* **nz-amoeba-make:** 스킬 이름을 `nz_amoeba_make` 에서 `nz-amoeba-make` 로 바꾼다 — Agent Skills 규격(소문자 · 숫자 · 하이픈)을 따라 이름을 검사하는 곳(API 업로드 등)에서도 쓸 수 있게. 호출명이 `/nz-amoeba-make` 로 바뀌고 옛 이름으로는 호출되지 않는다 ([#66](https://github.com/nz-sdk/ai_skills/issues/66))


### 기능

* **issue-sync-install:** 동기화 쓰기를 바꾼 사람 본인 이름으로 — 등록 · 제목 · 본문 · 레이블 · 유형 · 담당 · 상태 · 댓글 · 멘션을 그 사람 토큰으로 양쪽에 반영(Jira 계정만 있는 사람은 GitHub 봇 + 본문 「○○ 님」 줄). 실행마다 쓰기 전에 `/user`·`/myself` 로 토큰 주인을 확인해 안 맞으면 공용으로(사칭 · 오입력 방지). GitHub 닫기 종류(완료 · 계획 안 함 · 중복)를 Jira 상태 · 해결 · 중복 링크로. 실행 결과를 「이슈 동기화 결과」 요약 표 + 결과 한 줄로(워크플로 · 단계 한국어) ([#75](https://github.com/nz-sdk/ai_skills/pull/75))
* **issue-sync-install:** 이 저장소의 GitHub ↔ Jira 동기화를 v2 로 올린다 — 워크플로가 Jira REST 로 직접 읽고 쓴다(서식 · 그림 · 첨부 · 댓글 수정 양방향 · GitHub 이슈 필드). v1 이 맞춰 둔 짝은 처음 만날 때 짝 기록만 남기고 이어받는다(옛 댓글을 다시 옮기지 않음). 수동 실행 `mode: preview`(쓰지 않는 미리보기) · `adopt`, 전환 시각 `SYNC_CREATE_SINCE`. Jira 규칙은 「동기화 요청」 3개로 바뀐다 ([#70](https://github.com/nz-sdk/ai_skills/pull/70))
* **issue-sync-install:** 자체 러너(컨테이너 포함)에서도 돈다 — 저장소 변수 `ISSUE_SYNC_RUNS_ON`(러너 라벨 JSON, 비면 `ubuntu-latest`)로 러너를 고르고, pandoc · yq 를 sudo 없이 판 고정 + sha256 확인으로 도구 캐시에 받는다 · 빠진 도구는 「Runner check」 가 먼저 알린다 · `LANG` · `LC_ALL` = `C.UTF-8` ([#54](https://github.com/nz-sdk/ai_skills/pull/54))
* **issue-sync-install:** Jira 작업 목록(체크박스)이 GitHub 에 보통 목록 · 취소선으로 오던 것을 본문 「할 일」 칸 안에서 `- [ ]` · `- [x]` 로 되살린다. 시험 스위치 변수 `SYNC_ADF_TASKLIST=1` 이면 GitHub → Jira 설명의 체크박스 묶음을 `{adf}` 작업 목록으로 보낸다(기본 꺼짐) ([#46](https://github.com/nz-sdk/ai_skills/pull/46))
* **issue-sync-install:** 상위 에픽 칸을 「[키 · 에픽 이름](링크)」 하나로(사본 출처의 상위 줄과 겹치지 않게), Jira 상태를 GitHub 라벨 `jira:<상태>` 로 · 정한 해결이면 「계획 안 함」 으로 닫기(대조표 `notPlannedResolutions`), 담당은 한 명 안내(실행 요약 · 양식 · 스킬). 옛 규칙 본문이면 옛 동작 ([#38](https://github.com/nz-sdk/ai_skills/pull/38))
* **issue-sync-install:** 동기화 1단계 — 같은 이슈에 몰린 변경을 취소 없이 차례로(`queue: max`), Jira 설명이 바뀐 때만 GitHub 원본 본문을 고침, 한 줄 줄바꿈 유지, Jira 화면의 담당 지정 · 전환도 반영, 사본 맨 위 등록자 줄, 레이블 양방향, 상위 변경을 Jira 설명 칸에도, 닫을 때 할 일 체크, Jira 댓글 수정 → GitHub. 규칙 6개(새 「댓글 수정」) · 입력 10개 그대로(옛 규칙 호환) ([#33](https://github.com/nz-sdk/ai_skills/pull/33))
* **issue-sync-install:** 새 스킬 — GitHub ↔ Jira 양방향 동기화(+이슈 등록 스킬 · Slack 알림)를 새 상품 저장소에 설치한다. 설치 키트(전달서 · 설치 안내 · Jira 규칙 템플릿 · 설치/검증 스크립트)가 함께 있다. 기준 상품 한 쌍(저장소 1 ↔ 스페이스 1)에서 시험한 판이고 범용 스킬로 바꿀 예정이다 ([#19](https://github.com/nz-sdk/ai_skills/pull/19))
* **dev-pc-setup:** 새 스킬 — AX 개발자 Windows PC 를 읽기 전용 스크립트(`scripts/check.ps1`)로 점검하고 빠진 것만 채운다(도구 · gh 로그인 · DS 패키지 classic PAT · 저장소 · 작성자 · 커넥터 · 첫 세션 · Jira 대조표). 토큰 값은 보지도 출력하지도 않는다 ([#15](https://github.com/nz-sdk/ai_skills/pull/15))
* **nz_amoeba_make:** 생성되는 리소스 서버가 액세스 토큰의 `aud` 를 검증한다 ([#5](https://github.com/nz-sdk/ai_skills/pull/5))
* **nz_amoeba_make:** capability `db_metadata_tools` — 스키마 · 테이블 조회 MCP 도구 ([#7](https://github.com/nz-sdk/ai_skills/pull/7))
* **nz_amoeba_make:** `db_metadata_tools` 에 `database` 인자 — 계정이 보는 다른 DB 조회 ([#8](https://github.com/nz-sdk/ai_skills/pull/8))
* **nz_amoeba_make:** `interface_spec_validator` 에 deprecation 표시(오퍼레이션 · 파라미터 · 필드)와 호환성 게이트 `amoeba.compat-gate.enabled` — 같은 major 안에서는 추가만, `Deprecation` · `Sunset` · `Link` 응답 헤더, OpenAPI `x-sunset`, 웹훅 `{{deprecations}}` ([#10](https://github.com/nz-sdk/ai_skills/pull/10))
* **create-frontend:** API 호환 장치 — 새 버전 안내(`version.json`), 청크 실패 1회 새로고침, 개발 빌드 Deprecation 경고, (조건부) OpenAPI → TS 타입 생성과 CI 타입 동기화 · oasdiff ([#10](https://github.com/nz-sdk/ai_skills/pull/10))
* **nz_amoeba_make:** capability `db_query_tools` — 쿼리 계획 · read-only 조회 MCP 도구 `amoeba.explain_query` · `select_query`(mcp.write, vendor 범용, 조회는 언제나 행 제한을 SQL 에 넣어 보냄), 그리고 `db_metadata_tools` 의 Oracle · SQL Server 지원 ([#13](https://github.com/nz-sdk/ai_skills/pull/13))
* **nz_amoeba_make:** 생성 시점에 템플릿 코드의 테스트를 함께 만들고 돌린다 — 단일 fragment 7종의 동반 테스트(`companion_test`, fragment 와 함께 rename)와 항상 나가는 `SupportWiringTest`, 그리고 10 단계가 `./gradlew test` 를 실행해 결과를 보고한다(실패는 생성 실수와 템플릿 결함으로 갈라 보고, 고치고 다시 돌리기 최대 2회). 버전 0.4.0 ([#68](https://github.com/nz-sdk/ai_skills/pull/68))


### 버그 수정

* **scaffold-shadcn-app:** 점검 결과(#58) — `.claude` 등이 있는 폴더에서 create-vite 가 종료 코드 0 으로 조용히 취소되던 것을 폴더 판정 + 임시 폴더 생성 · 복사로 고치고 `--overwrite` 를 막는다. `package.json` 이 있으면 add-shadcn-existing 으로 보낸다. init 에 반영되지 않던 baseColor 질문을 빼고(색 · style 은 create-frontend §3), `-b` 에 `aria` · `ui-sdk` 를 더한다. `typescript` 는 `@latest` 로 올리지 않는다(typescript-eslint 가 TS 7 미지원). `npm view` 를 패키지별로 조회하고, description 에 배제 문구를 넣는다. 버전 0.1.1 ([#83](https://github.com/nz-sdk/ai_skills/pull/83))
* **nz-amoeba-make:** 점검 결과(#67) — auto-provision 의 DB 를 고르는 서브플로우(vendor · docker/기존 서버 · `admin-url`)를 7단계에 넣고, 8단계 검증에 금지 scope 이름 · JDBC 드라이버 · container 격리의 DB 네트워크를 더한다. 프로비저닝 관리자 권한을 실측 최소치로 줄인다(MySQL: DB 수준 권한 + `CREATE USER`, PostgreSQL: `CREATEROLE` + database `CREATE` — 이전 PostgreSQL 템플릿은 첫 scope 가 「permission denied for database」로 실패했다). 업무 DB 와 같은 MySQL 인스턴스를 쓸 때의 `partial_revokes` 절차와 한계를 적는다. `secured_mcp` 가 `authorization-servers` 를 쓰고(없으면 디스커버리 문서에 `authorization_servers` 가 빠져 생성 CI 스모크가 실패), 배포 러너 이름은 host id 에서 도출하고, 로컬 MySQL healthcheck 는 TCP 로 본다. jdbc module-store 의 DataSource 를 정하는 서브플로우를 7단계에 넣고(`module_store_dialect` 도 여기서 켠다), 컨테이너로 띄운 앱에 프로비저닝 관리자 연결(`WORKER_DB_ADMIN_URL` · `WORKER_DB_ADMIN_PASSWORD`)과 `secret: true` env 를 넘긴다 — docker 프로비저닝 DB 면 앱이 그 compose 네트워크에 붙는다. container 격리는 생성 이미지 안에서 돌지 않는다고 경고하고, `docs/secrets.md` 는 `container` 수준부터 낸다. 기존 서버의 DB 비밀번호는 묻지 않는다. README 템플릿에 auto-provision 절을 두고, 생성물에 `GENERATOR` 주석 · 표식 · CRLF 와 그 프로젝트에 없는 기능 설명이 남지 않게 가지치기 규칙을 채운다. `Dockerfile` 은 bootJar 를 이름 대신 찾아 쓴다. docker 프로비저닝 DB 가 배포 호스트에 없으면 `deploy.yml` 이 빌드 전에 멈추고, 그 DB 를 띄우는 절차를 `docs/ci-cd.md` 에 둔다. MCP OAuth 샘플의 README 명령에 Bearer 토큰을 붙이고, `authorizer` 없이 생성하면 README 와 8단계 검증이 `mcp.read` 토큰으로도 MCP 배포가 된다고 알린다. Spring Security 가 있는 샘플을 worker/container 격리로 돌리면 워커가 `SecurityConfig` 없이 기본 보안으로 떠 모든 모듈 배포가 `worker health timeout` 으로 실패하던 것을, `application-worker.yml`(worker 프로필에서 security 자동설정 끄기)과 `protean.worker.admin-auth.enabled` 로 고친다. scope · config · shared-lib 의 REST 쓰기가 `mcp.write` 로 통과해 MCP(`CUSTOM` → `mcp.admin`)보다 낮던 것을, `SecurityConfig` 가 모든 REST 쓰기에 `mcp.admin` 을 요구하도록 맞춘다. 생성물 주석이 선택하지 않은 기능(배포 job · 보안 스모크 · interface 저작 · Spring Security)이나 스킬 용어를 말하던 잔여 문구를 어느 구성에서나 맞는 문장으로 고친다. 기존 DB 서버의 port 가 `.env` 에서 빠지면 vendor 기본 포트로 조용히 붙던 것을, host 처럼 필수(compose `:?` · `deploy.yml` 필수 · `setup.sh` 경고)로 바꾼다. OAuth 없이 `authorizer` 만 고르면 security starter 가 앱 전체를 Boot 기본 보안(Basic · CSRF)으로 막던 것을 `spring-security-core` 로 바꾸고, 그 구성의 README 에 「MCP 는 거부 · REST 는 열림」 경고와 REST 배포 예시를 둔다(`application-worker.yml` 은 MCP OAuth 일 때만 쓴다). `container` 격리는 bootJar 가 있어야 워커가 뜨므로 README · 10단계 실행 안내에 `./gradlew bootJar` 를 넣는다. 프로비저닝 DB 가 기존 서버면 docker 전용 문장을 빼고, 관리자 URL 의 host · port 를 DataSource 처럼 커밋하지 않으며(`localhost` fallback · `WORKER_DB_ADMIN_URL`), 관리자 계정 문장을 `db/provision-admin.sql` 로 남긴다(비밀번호 자리표시가 남아 있으면 멈추는 가드). 기존 PostgreSQL 서버는 TLS 를 묻고 `sslmode=require` 를 쓰며 CI 의 postgres 도 TLS 로 띄운다. host 실행 안내에는 fallback 없는 비밀 env 의 export 를 넣는다. jdbc module-store 만 쓰는 DB 는 「DDL 은 사람이 적용」 대신 protean 이 기동 때 테이블을 만든다고 쓴다. `HAS_DB_EXTERNAL` 의 정의를 프로비저닝 DB 를 뺀 한 가지로 맞추고, 생성 코드 주석이 고르지 않은 `authorizer` 를 전제하지 않게 하며, 생성 검증마다 되묻던 규칙을 명시한다. 버전 0.5.2 ([#88](https://github.com/nz-sdk/ai_skills/pull/88))
* **nz-amoeba-make:** 잔여 결함 감사(#89) 가운데 그대로 따라 하면 실패하는 6건 — docker 프로비저닝 DB 의 관리자 비밀번호는 init SQL 과 `WORKER_DB_ADMIN_PASSWORD` 를 함께, 첫 기동 전에 바꾼다고 쓴다(변수만 바꾸면 로그인이 실패했다). README · 10단계의 DB 기동에 `--wait` 를 붙인다(jdbc module-store 는 기동 때 연결한다). PostgreSQL 오버레이의 `.env.example` 은 `POSTGRES_HOST_PORT` 를 안내한다. vendor `other` 에서 `setup.sh` 가 읽지 않는 `DB_HOST` 로 경고하고 `localhost:3306` 을 검사하던 것을 뺀다. h2 file 모드의 `./data` 를 `.gitignore` 에 넣는다. PostgreSQL healthcheck 를 TCP 로 — 소켓 검사는 초기화 중인 임시 서버에도 healthy 가 돼 `up -d --wait` 가 init SQL 이 끝나기 전에 돌아왔다(postgres:16 실측). 버전 0.5.3 ([#91](https://github.com/nz-sdk/ai_skills/pull/91))
* **nz-amoeba-make:** 잔여 결함 감사(#89) 가운데 다른 항목과 엮이지 않은 문구 · 규칙 49건 — 한 구성에서만 거짓이 되던 문장을 원인별로 고친다. vendor `other` 는 `DB_USER` · `DB_PASSWORD` 만 안내하고, h2 · DataSource 없음에서 남던 `DB_*` 문구와 PostgreSQL 에 남던 MySQL 문구를 지운다. jdbc module-store 오버레이의 「Hikari is lazy」 · `down -v` 문구를 고치고, 어느 구성에서도 맞지 않던 「오버레이에 프로비저닝 admin 마운트를 풀라」는 지시를 뺀다. 보안 주석(`authorization-servers` 출처, 소비자 도구의 action, `jwk-set-uri`)과 interface 저작 규칙(probe 는 `GET` 만, `components` 는 pinned 여부와 상관없이 skeleton 에서)을 소스와 맞추고, container 격리의 증상 메시지를 모드별로 쓴다. 생성되지 않는 workflow · 파일 언급과 아무도 쓰지 않는 `run.log` 를 정리한다. 버전 0.5.4 ([#92](https://github.com/nz-sdk/ai_skills/pull/92))
* **nz-amoeba-make:** 생성되는 `ResourceServerOnlyTest` 의 누출 검사가 `java.version` 값을 따옴표 없이 찾아, 값이 `21` 이면 403 응답 timestamp(`.821` 등)에 걸려 `./gradlew build` 가 실행 시각에 따라 실패하던 것을 고친다 — 누출은 JSON 문자열로 오므로 따옴표 붙은 값을 찾는다. `SKILL.ko.md` 의 버전 표기를 맞춘다. 버전 0.5.5 ([#93](https://github.com/nz-sdk/ai_skills/pull/93))
* **nz-amoeba-make:** 잔여 결함 감사(#89) 가운데 README 배포 절 — §4 가 MCP 배포 하나만 보여 줘 MCP 끔 · 서명 gate · 관리 REST 끔 · 승인 gate · `interface_spec_validator` 구성에서 따라 하면 실패하던 것을, 구성마다 실제로 되는 배포 · 승인 · 상태 확인으로 바꾼다(서명은 REST 로만 — protean 0.0.2 의 MCP 배포에 서명 필드가 없다). 배포할 길이 없는 조합은 step 8 이 막고, OAuth 없는 `authorizer` 를 allow 로 완화하자는 제안을 지운다. isv 블록의 MCP 전용 · gate 2 설명에 조건을 달고 실측과 다른 문구를 고친다. 버전 0.5.6 ([#94](https://github.com/nz-sdk/ai_skills/pull/94))
* **nz-amoeba-make:** 잔여 결함 감사(#89) 가운데 step 8 차단 · 경고 — 만들어도 동작하지 않는 세 조합을 막는다: MCP OAuth + 워커 + `rpc-bridge`(워커의 bridge 호출이 403), mavenLocal 좌표 + 이미지 인프라(이미지 안에 `~/.m2` 가 없다), `worker.runtime=sidecar` + 이미지 인프라. sidecar 워커가 이 앱의 클래스를 보지 못하는 것을 경고하고 README 에 support jar 를 넣는 방법(프로세스 트랙은 `shared-api` 목록, 컨테이너 트랙은 파생 이미지)을 싣는다. `setup.sh` 가 `shared-api` 목록을 받는다. 옵션 문서의 틀린 설명(관리 REST 경로, 승인 · 서명 방법, sidecar jar 위치, 「이미지가 shared-api 를 담는다」)과 bridge 를 설명하는 주석 · 테스트 문구를 고친다. 버전 0.5.7 ([#95](https://github.com/nz-sdk/ai_skills/pull/95))
* **nz-amoeba-make:** 잔여 결함 감사(#89) 가운데 infra · 스크립트 — 생성 `deploy.yml` 이 비밀값을 따옴표 없는 heredoc 으로 `.env` 에 써 셸이 `$` 를 전개하고 backtick 을 실행하던 것을, 비밀값은 job `env:` 로만 compose 에 넘기도록 바꾼다(까다로운 값 15종이 그대로 도착함을 실측). MCP OAuth 없는 샘플은 compose 포트를 `127.0.0.1` 에만 공개한다. `setup.sh` 의 JDK 검사를 실측에 맞추고(java 없음 · JRE 는 오류, 21 미만은 toolchain 이 받으므로 경고, `JAVA_TOOL_OPTIONS` 가 있어도 판을 읽는다), `--check` 는 bootJar 를 빌드하지 않는다. h2 file DB 에 볼륨을 주고, `schema.sql` 이 있는 h2 file 구성에는 `spring.sql.init.mode: always` 를 써 그 스키마가 실제로 만들어지게 하며(Boot 기본값은 mem 모드에서만 돌린다 — 실측), teardown 문구를 저장소별로 쓴다. deploy webhook 헤더 토큰을 compose 로 넘길 자리(`<<callback-envs>>`)와 `docs/docker.md` 의 secret env 행을 더한다. 버전 0.5.8 ([#96](https://github.com/nz-sdk/ai_skills/pull/96))
* **nz-amoeba-make:** 잔여 결함 감사(#89) 가운데 DB — 공유 MySQL 인스턴스의 `db/provision-admin.sql` 이 admin 을 잠근 채 만들고 마지막 문장에서 풀어, 자리표시를 남긴 채 돌려 중간에 멈춰도 업무 스키마를 읽는 admin 이 남지 않는다(4단계 자리표시도 검사, mysql:8.4 실측). custom dialect 프로비저닝에 주석 처리한 REQUIRED 드라이버 줄과 README 갈래(scope URL 의 TLS 는 `scopedUrl` 몫, 드라이버는 사용자가 채움)를 두고, PostgreSQL 프로비저닝 README 의 schema · role 바꿔 쓰기 대상과 공유 MySQL 의 deny-list 문구를 고친다. 생성 custom dialect 의 `scopedUrl` 이 파라미터가 붙은 admin URL 에서 쓸 수 없는 scope URL 을 만들어 worker 의 DB 연결이 모두 실패하던 것을 고쳐 파라미터(TLS 설정)를 scope 뒤에 남기고(실측), 공유 인스턴스 파일 머리말에 전용 인스턴스용 경고 대신 limits 를 쓴다. 버전 0.5.9 ([#97](https://github.com/nz-sdk/ai_skills/pull/97))
* **nz-amoeba-make:** 잔여 결함 감사(#89) 가운데 debug 정책 — 생성 `authorizer` 의 DEBUG 분기가 「protean.mcp.debug.enabled=false」라며 모든 debug 도구를 거부했는데, protean 0.0.2 는 플래그가 꺼져 있으면 authorizer 에 묻기 전에 `DEBUG_DISABLED` 로 거부하므로(실측) 그 분기는 플래그를 켠 구성에서만 닿았다. 플래그를 켠 구성은 DEBUG 를 `mcp.admin` 에 열고, 끈 구성은 플래그를 말하지 않는 거부 메시지를 쓰며 두 경우 모두 companion test 가 고정한다. `tools/list` 가 플래그와 상관없이 debug 도구 12개를 내는 것(41개)을 옵션 문서에 적는다. 버전 0.5.10 ([#98](https://github.com/nz-sdk/ai_skills/pull/98))
* **nz-amoeba-make:** `metadata.version` 을 0.5.1 로 올린다 — 아래 보안 수정(#73)이 들어간 판을 버전으로 가른다. 0.5.0 은 수정 전(#72)과 후(#73) 모두를 가리켰다 (GHSA-cmhf-8ffv-x4pq)
* **nz-amoeba-make:** 생성물 보안 기본값 — `protean.bridge.auth-enabled: true` 를 선택과 무관하게 쓰고(8단계 검증 추가), 생성되는 deploy 워크플로는 이 저장소에 push 로 시작된 CI 성공에서만 배포한다, 제어면이 보호되지 않으면 `full` 을 내지 않는다 (GHSA-cmhf-8ffv-x4pq)
* **add-shadcn-existing:** 점검 결과(#59) — 패키지 매니저를 lockfile 로 탐지해(위로 올라가며 가장 가까운 것) Tailwind 설치 · `build` 를 그 매니저 명령으로 한다. pnpm · yarn · bun 프로젝트에서 `npm install` 을 돌리지 않는다(`workspace:*` 면 `EUNSUPPORTEDPROTOCOL`, 아니면 `package-lock.json` 이 하나 더 생겼다). shadcn `init` · `add` 뒤에 종류가 다른 lockfile 이 생겼는지 확인한다. npm · TS 프로젝트는 `npm ls typescript` 로 peer 충돌(TS 7 + typescript-eslint)을 먼저 보고, 있으면 묻는다 — 묻지 않고 플래그를 붙이거나 `typescript` 판을 바꾸지 않는다. 부록의 브랜치 이름 예시를 일반 설명으로 바꾸고, `-b` 에 `aria` · `ui-sdk` 를 더한다. 버전 0.1.1 ([#84](https://github.com/nz-sdk/ai_skills/pull/84))
* **dev-pc-setup:** 점검 결과(#62) — 점검 스크립트가 origin URL 의 자격을 가리고, `git ls-remote` 가 인증 창을 기다리지 않는다. `NODE_AUTH_TOKEN` 은 영구 변수의 gh 토큰 · 시스템 변수를 warn, 창에만 있는 gh 토큰을 info 로 내고, `~/.claude.json` 을 못 읽으면 `unknown`(?). Git Bash 는 PATH 의 git 옆에서도, people 키는 들여쓰기와 무관하게 찾는다. 문서: 셸 규칙(PowerShell 도구 · `powershell -Command` 감싸기), 전역 예외 둘과 위험, 승인 대상, 부트스트랩 경로, `MCP_TIMEOUT` 은 `settings.local.json` ([#69](https://github.com/nz-sdk/ai_skills/pull/69))
* **nz_amoeba_make:** 점검 결과(#57) — 생성 infra(CI · deploy · HEALTHCHECK · compose · setup.sh)가 OAuth · DB vendor 선택을 따른다(`{{OAUTH}}` · `{{DB_VENDOR}}` · `{{DB_PORT_DEFAULT}}` · `{{DB_COMPOSE_FILE}}`), 시크릿 성격의 `protean.*` 값은 `${ENV}` 로만 쓴다, 기존 MySQL 은 `sslMode=REQUIRED`, 로컬 DB 는 `127.0.0.1` 바인드 · root 비밀번호 고정 제거, 러너 이미지 판 고정, 치환 목록에 `{{ADMIN_USER}}` · `{{ADMIN_PW}}` 와 잔여 자리표시 검색, 고아 isolation 템플릿 삭제, `docs/api-compatibility.md` 복사, SecurityConfig 오류 문구 · `mavenLocal` 범위 ([#65](https://github.com/nz-sdk/ai_skills/pull/65))
* **create-frontend:** 점검 결과(#60) 가운데 사실 오류 — `.gitignore` 예시의 줄 끝 주석을 따로 한 줄로(그대로면 `public/vendor/` · `apps/` · `catalog/` 가 무시되지 않았다). esbuild alias 값을 `./src` 로, `build:apps` 진입 파일에 `index.tsx` 를 더하고 진입 파일이 없으면 멈춘다. vendor shim 을 CJS · ESM 판정(esbuild 기준)에 따라 한 형태씩 쓰게 한다 — `export *` 형태는 react 에서 named 를 전부 잃었다. §14 vendor 점검을 엔트리별로(`createRoot` 는 `react-dom/client`). §3 은 `shadcn init -f` 대신 `shadcn apply`(`--only theme` 은 컴포넌트를 건드리지 않는다). §8 · §11-7 은 설치 전에 TS 판을 대조한다 — typescript-eslint 범위 밖이면 묻고, TS 7 에는 openapi-typescript `overrides` 를 넣지 않는다. Next 16 의 `proxy.ts` · `next lint` 삭제 반영, 커밋 규칙 문서는 있는지 확인한 뒤에만 가리킨다, `.mcp.json` 등록을 scaffold-shadcn-app 과 같게. CSP 설계 · 문서 분리 · TS 표준은 남긴다. 버전 0.1.1 ([#85](https://github.com/nz-sdk/ai_skills/pull/85))
* **create-frontend:** 점검 결과(#60) 남은 결정 — CSP 를 셸 전용으로 확정한다. 「앱」 · 게이트 OFF 빌드에도 CSP 가 있다고 전제하던 GA4 · API 문장을 셸 한정으로 고치고, 쓰기만 하고 정의가 없던 `prodHtmlPlugin` 레시피를 §10-1 에 둔다 — importmap · 인라인 GA4 로더의 sha256 hash(정적 meta 라 nonce 는 쓸 수 없다) · `blob:` · `ws:`/`wss:` 를 넣고 `default-src` 는 넣지 않는다(Vite 8.4.2 · Chromium 에서 하나씩 빼면 각각 막혔다). §8 은 typescript-eslint 범위 밖일 때 「TS 를 범위 안으로 낮추고 ESLint」를 추천한다(표준 ESLint 10 · TS 6 유지). #87 후속으로 §9-b 카탈로그에 `integrity`, §10-1 `vite.config.ts` 예시에 `noAppsInShellBundle` 을 넣는다. 버전 0.1.2 ([#90](https://github.com/nz-sdk/ai_skills/pull/90))
* **issue-sync-install:** 에픽 이름에 대괄호가 있으면 Jira 설명의 상위 에픽 키 칸이 깨지던 문제 — 링크 글자 안 대괄호를 전각으로 ([#43](https://github.com/nz-sdk/ai_skills/pull/43))
* **issue-sync-install:** 등록자 줄 「등록: 이름(Jira)」 을 GitHub 계정이 없는 보고자일 때만 쓴다 ([#41](https://github.com/nz-sdk/ai_skills/pull/41))
* **issue-sync-install:** 등록자 줄을 Jira 원본의 GitHub 사본에만 「등록: 이름(Jira)」 로 쓰고, GitHub 원본의 Jira 사본에는 넣지 않는다(보고자 칸으로 충분) ([#39](https://github.com/nz-sdk/ai_skills/pull/39))
* **issue-sync-install:** Jira 의 한 줄 코드 블록이 GitHub 본문을 잘라 덮어쓰던 문제 · GitHub 사본 본문만 고쳐도 Jira 원본 요약에 앞말(task: 등)이 붙던 문제 · 상위 칸을 맞출 때 생기던 끝 빈 줄 ([#37](https://github.com/nz-sdk/ai_skills/pull/37))
* **issue-sync-install:** 동기화 실패 문구가 경로 안의 숫자(Jira 키 `TEST1-129` 의 129 · 이슈 번호 `/issues/404`)를 HTTP 상태로 읽어, 실제 오류 대신 「처리하지 못했습니다」나 엉뚱한 이유를 보이던 문제 ([#86](https://github.com/nz-sdk/ai_skills/pull/86))
* **report-issue:** Atlassian MCP v2 도구 이름 · 인자로 바꾼다 — v2 만 붙으면 등록 · 댓글 · 사람 찾기가 실패하고 담당이 조용히 비던 문제. 담당은 `{"accountId": …}` 로 쓰고 다시 읽어 대조, 사본은 짝 표시로 먼저 찾고, 진행 중 전환은 범주로 고른다 ([#32](https://github.com/nz-sdk/ai_skills/pull/32))
* **dev-pc-setup:** Atlassian 커넥터 안내를 MCP v2(사용자 지정 커넥터 「Atlassian MCP」 · `https://mcp.atlassian.com/v2/mcp`)로 바꾸고, 옛 v1 커넥터만 붙어 있으면 다시 연결 · 삭제하라고 알린다 — v1 은 2027-03-01 제거 ([#20](https://github.com/nz-sdk/ai_skills/pull/20))
* **appcontext-architecture:** 점검 결과(#61) — 경계 grep 이 작은따옴표 import 만 찾아 큰따옴표(shadcn 생성 코드) · 동적 `import()` 위반을 0건으로 통과시켰다 → 두 따옴표와 `import()` 를 함께 보고 `import type` 줄만 뺀다. i18n grep 이 `i18next.init(` · `.use(…).init(` 을 놓쳤다. ESLint 를 쓰는 프로젝트에는 같은 경계를 lint 규칙으로도 건다. `user` 를 §1-2 는 주입, §4-1 · §4-2 는 고정값(deps 제외), §4-3 은 거울형으로 달리 적어 로그인 · 로그아웃 뒤 옛 사용자로 렌더될 수 있었다 → 셸 훅 값(`useUser`)으로 받아 deps 에 넣는다. SRI 는 검증하지 못하면 로드하지 않는다(기본 거부) — `crypto.subtle` 이 없으면 검증 없이 로드하던 「폴백 필수」를 지우고, CLAUDE.md 에 이유를 적은 프로젝트만 `VITE_ALLOW_UNVERIFIED_APPS=1` 로 푼다. 지문을 만드는 곳 · 싣는 곳 · 검증하는 곳을 §2-2 레시피로 적는다. §5 `dist/assets/*.js == 1` 은 create-frontend 의 지연 청크와 함께 통과할 수 없었다 → 셸 번들에 `src/apps` 소스가 들어가면 빌드가 실패하는 플러그인(§2-1)으로 바꾼다. 본문 · description 의 내부 시스템 이름을 지운다. 버전 0.1.1 ([#87](https://github.com/nz-sdk/ai_skills/pull/87))
* **dev-pc-setup:** 폐기된 사람별 Jira 이슈 토큰(`ISSUE_TOKEN_<아이디>`)과 TEST1 안내를 지운다(bridge-web #116 이후 쓰지 않음). 점검 스크립트가 저장소마다 origin/main 포함 여부(`up to date`)를 본다 ([#16](https://github.com/nz-sdk/ai_skills/pull/16))
* **nz_amoeba_make:** 생성되는 서버에 VS Code MCP 클라이언트가 붙지 못하던 문제 — path-appended protected resource metadata 와 401 의 `resource_metadata`(RFC 9728) ([#10](https://github.com/nz-sdk/ai_skills/pull/10))
* **nz_amoeba_make:** 생성 CI 가 bootjar(~35 MB)를 커밋마다 artifact 로 올려(14일 보관) 무료 플랜 조직 Actions 저장 한도(500 MB)를 채우던 문제 — 업로드를 뺀다 ([#11](https://github.com/nz-sdk/ai_skills/pull/11))
* **nz_amoeba_make:** 생성되는 서버의 기본 protean 을 0.0.2 로 — MCP 보안 권고 2건(GHSA-3wwm-m437-9pmp · GHSA-82hq-333x-wffq)과 `list_runtimes` · `trustTier` 필터 버그가 고쳐진 버전 ([#12](https://github.com/nz-sdk/ai_skills/pull/12))
* **nz_amoeba_make:** 🔴 생성되는 서버가 protean 의 `POST /__bridge/invoke`(host bean 리플렉션 호출)를 인증 없이 열어 두던 문제 — `SecurityConfig` 가 `/__bridge/**` 를 막고 `ResourceServerOnlyTest` 가 고정한다. rpc-bridge 를 켤 때는 bridge 인증과 함께 바꾼다 ([#14](https://github.com/nz-sdk/ai_skills/pull/14))
* **nz_amoeba_make:** 일부 선택 조합에서 생성물의 빌드 · 테스트가 깨지던 문제 5건 — `db_dialect` 의 spring-jdbc, `db_query_tools` 의 networknt · `strict-schema` 강제, `interface_spec_validator` 의 MyBatis(테스트 범위), 비 MySQL 호스트의 MySQL 테스트 드라이버 ([#17](https://github.com/nz-sdk/ai_skills/pull/17))


### 문서

* **create-frontend:** 「향후 SharedWorker」 절로 가는 깨진 링크를 고친다 ([#64](https://github.com/nz-sdk/ai_skills/pull/64))
* **nz_amoeba_make:** 생성 README 에 MCP 클라이언트 연결 절 ([#6](https://github.com/nz-sdk/ai_skills/pull/6))
* 공용 문서 `reference/api-compatibility.md` — FE · BE API 호환 정책(create-frontend · nz_amoeba_make 가 가리킨다) ([#10](https://github.com/nz-sdk/ai_skills/pull/10))

### 빌드 · 설정

* CI 가 모든 PR 에서 스킬(머리말 · README 스킬 목록 · 상대 링크 · 문법 · CHANGELOG 줄 · 번역본)과 설치 키트(자체 시험 · 운영본 ↔ 키트 사본 — 지금은 경고 · verify-install)를 검사한다 ([#64](https://github.com/nz-sdk/ai_skills/pull/64))
* CI 의 스킬 `name` 검사를 Agent Skills 규격으로 좁힌다 — 밑줄과 하이픈으로 시작 · 끝 · 연속을 거부한다. 밑줄 이름은 Claude Code 에서는 동작하지만 이름을 검사하는 곳에서 거부된다 ([#66](https://github.com/nz-sdk/ai_skills/issues/66))

## [1.0.0](https://github.com/nz-sdk/ai_skills/releases/tag/v1.0.0) (2026-09-14) — 최초 등록

Release 노트는 「최초 등록」 한 줄이다. 아래는 그때까지의 `main` 이력을 이 파일을 만들며 옮긴 것이다.

### ⚠ BREAKING CHANGES

* **nz_amoeba_make:** `embedded_auth` 를 걷어냈다 — 생성 서버는 리소스 서버 전용이고, 그것을 테스트로 못박는다 ([#3](https://github.com/nz-sdk/ai_skills/pull/3))


### 기능

* **nz_amoeba_make:** 스킬 추가 — Protean 설정을 안내에 따라 고르면 실행 가능한 샘플 서버를 생성한다 (2026-08-28)
* **nz_amoeba_make:** `InterfaceSpecValidator` 가 컬럼 설명의 내용 기준을 지키게 한다 (2026-08-28)
* **nz_amoeba_make:** 선언한 상태코드를 실제로 내고, 파괴적 probe 를 멈추고, 스켈레톤 표준을 고정한다 (2026-08-29)
* **scaffold-shadcn-app · create-frontend · appcontext-architecture · add-shadcn-existing:** 프론트엔드 스킬 4종 추가 (2026-09-03)
* **nz_amoeba_make:** HTTP 포트를 생성 시점에 입력받는다 ([#3](https://github.com/nz-sdk/ai_skills/pull/3))
* **nz_amoeba_make:** 배포 인프라를 템플릿화하고 6 단계로 고른다 ([#3](https://github.com/nz-sdk/ai_skills/pull/3))
* **nz_amoeba_make:** 배포 완료 웹훅 ([#4](https://github.com/nz-sdk/ai_skills/pull/4))


### 버그 수정

* **nz_amoeba_make:** 생성 모듈 결함 2건 — mapper ClassLoader · 파라미터 format (2026-08-28)
* **nz_amoeba_make:** 생성되는 배포 래퍼가 검증계획 경로를 거른다 ([#2](https://github.com/nz-sdk/ai_skills/pull/2))
* **nz_amoeba_make:** nz_dinos 생성에서 드러난 결함 10건 ([#3](https://github.com/nz-sdk/ai_skills/pull/3))
* **nz_amoeba_make:** 아티팩트 갱신 중 확인된 문서 결함 2건 ([#3](https://github.com/nz-sdk/ai_skills/pull/3))


### 문서

* **readme:** 스킬 목록 · 아티팩트 표, repo 를 스킬 디렉토리로 링크하는 방법 (2026-08-28 ~ 08-31)
* **nz_amoeba_make:** 비밀번호 결함의 실제 영향 범위 · 이미지 크기 주석 실측값 ([#3](https://github.com/nz-sdk/ai_skills/pull/3))


### 빌드 · 설정

* **nz_amoeba_make:** `version` · `license` · `compatibility` 메타데이터 — `version` 을 metadata 로 옮기고 0.2.0 ([#2](https://github.com/nz-sdk/ai_skills/pull/2), [#3](https://github.com/nz-sdk/ai_skills/pull/3))
