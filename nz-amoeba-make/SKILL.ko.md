[English](SKILL.md) | **한국어**

> 사람이 읽기 위한 번역본입니다. **스킬이 실제로 실행하는 파일은 [SKILL.md](SKILL.md)** 이며, 내용이 어긋나면
> 그쪽이 기준입니다. `SKILL.md` 를 고치면 이 파일도 함께 갱신해야 합니다.
> 이 파일에는 프론트매터가 없습니다 — 스킬로 중복 등록되지 않게 하기 위한 것입니다.
> 식별자에 해당하는 것(속성 키·값·클래스/파일명·좌표·환경변수명·명령어·capability id·플레이스홀더 토큰)은
> 번역하지 않고 원문 그대로 둡니다.

## 스킬 메타데이터

| 항목 | 값 |
|---|---|
| `name` | `nz-amoeba-make` |
| 표시 이름 | Amoeba Maker |
| `metadata.version` | `0.5.10` |
| `license` | `AGPL-3.0-only` |
| `description` | `prototype/<name>` 아래에 실행 가능한 Protean 소비 샘플 서버를 처음부터 스캐폴딩한다. **Protean 옵션 표면 전체**(모든 `protean.*` 설정 + 모든 소비자 확장 지점 + 데이터베이스 서브플로우)를 사용자와 함께 훑고, 그에 맞는 build·config·code·infra·README 를 생성한다. Protean 을 모르는 사용자를 위해 만들어졌다 — 어떤 설정이든 기본값과 평이한 설명을 곁들여 스킬을 통해 구성할 수 있다. 새 Protean 샘플/예제 서버를 만들거나, capability 를 시험해 보거나, 다운스트림 Protean 통합을 부트스트랩할 때 사용한다. 트리거: "make a protean sample", "scaffold a protean server", "new protean example", "protean sample 만들어" |

# Amoeba Maker

게시된 `org.htcom:protean` jar 에 의존하는 자립형 Protean 소비 서버(Spring Boot 앱)를 `prototype/<name>/` 아래에
생성한다. 사용자가 선택한 capability 와 설정이 그대로 반영된다.

사용자는 Protean 을 모를 수 있으므로, **모든** `protean.*` 설정과 **모든** 소비자 확장 지점이 이 스킬을 통해
도달 가능해야 한다 — 각각 합리적인 기본값과 한 줄 설명을 갖춰서. 몇 가지만 골라 노출하지 말 것. 전체 카탈로그는
데이터로 관리된다:

- **`reference/protean-options.yaml`** — 모든 `protean.*` 키: 타입, 기본값, 허용값, 설명, `requires`(강제되는
  동반 옵션), `requires_when`(사용자가 값을 제공해야 하는 조건부 요구 — 미충족 시 차단), `build_deps`,
  `fragment`. **이 파일을 훑어 질문과 생성을 구동한다.**
- **`reference/db-vendors.yaml`** — 데이터베이스 서브플로우(벤더 + 기존 서버/docker/임베디드).
- **`reference/protean-capabilities.md`** — 사람이 읽는 서술 + 8가지 등록 메커니즘(배경 지식).
- **`templates/`** — 파일 템플릿 + capability 별 코드 프래그먼트 + 벤더별 DB 템플릿.

규칙: 모든 것을 템플릿에서 생성한다(기존 샘플이 없다고 가정). 생성되는 모든 산출물은 **영어**다(## 언어 참조).
요청받지 않았다면 아무것도 실행·배포하지 않는다 — **예외는 하나**, 10 단계가 생성물의 오프라인 테스트 스위트
(`./gradlew test`)를 실행하고 결과를 보고한다. 그 밖의 것(`setup.sh`, `docker compose`, `./gradlew run`)은 실행하지
않고 출력만 한다.

## 언어

**사용자와는 한국어로 대화하고, 생성되는 프로젝트는 영어로 쓴다.** 독자가 둘이기 때문이다 — 지금 옵션을
고르는 사람과, 나중에 저장소를 읽는 사람.

**한국어** — 세션 중에 말하는 모든 것: 질문 문구, 선택지 라벨과 그 설명, 그룹·단계 제목, 진행 표시("적용 가능한
확장 기능 7개 중 1/2"), 검증 리포트(OK / 경고 / 차단), 최종 확정 구성 echo, 테스트 실행 보고(10 단계), 그리고
실행 명령을 둘러싼 서술.

**절대 번역하지 않고 원문 그대로 인용하는 것** — `protean.*` 속성 키, 그 값·enum 멤버·기본값, 클래스·파일·
디렉토리명, Maven 좌표, 환경변수명(`OAUTH_ISSUER_URI`, `SERVER_PORT`, …), 셸 명령, URL, 그리고 capability `id`.
`격리 모드` 라고 안내받은 사용자도 결국 yaml 에서 `protean.isolation.mode` 를 찾아야 한다 — 설명을 옮기되
식별자는 절대 옮기지 말 것.

**참조 데이터는 영어로 유지한다.** `protean-options.yaml` 과 `db-vendors.yaml` 의 `desc` / `note` / `title` 은
`ProteanProperties.java` 와 `docs/guide/03-configuration.md` 에서 파생된 것이라, 라이브러리가 바뀔 때 protean 과
대조 가능한 상태로 남아야 한다. 읽어서 질문 시점에 한국어로 *옮겨 제시*할 뿐, 그 파일들을 한국어로 고치지 말 것.

**생성 산출물은 영어로 유지한다** — Java 소스와 그 주석, `application.yml`, `README.md`, `setup.sh`. 이 언어
규칙은 대화만 규율하며 그것을 덮지 않는다. 샘플은 protean 자신의 영문 문서를 읽는 사람들과 공유된다.
(참고: 이 `SKILL.ko.md` 같은 스킬 문서의 번역본은 산출물이 아니라 스킬 문서이므로 이 규칙의 예외가 아니다.)

사용자가 다른 언어로 말을 걸면 그 언어를 따른다. 한국어는 기본값일 뿐, 사용자에게 강제하는 제약이 아니다.

## 입력 방식 (중요)

- **자유 입력(타이핑)** — 사용자가 값을 *직접 입력*한다. 절대 선택지 목록으로 만들지 말 것. 해당하는 것:
  폴더명, **Java 패키지**, 좌표/버전, 그리고 모든 **이름/경로/식별자**(커스텀 툴 이름, 클래스명, DB
  host/db/user, 커스텀 벤더의 드라이버 좌표/URL). 받아들일 수 있는 기본값을 제시하되, 답은 사용자의
  텍스트다.
- **선택** — 정해진 집합에서 고르는 것. 선택지로 제시한다(격리 모드, 설정 on/off, DB 벤더, 연결 방식, enum 값).

애매하면(이름/경로/식별자 성격의 값이면) → 자유 입력으로 취급한다.

두 방식 모두 **한국어로 묻는다** — 프롬프트와 기본값 설명 모두. 사용자가 입력한 텍스트는 그 자체로 받아들이며,
입력된 이름·경로·비밀번호를 번역하거나 정규화하지 말 것.

## 흐름 (Flow)

### 1. 대상 폴더 + Java 패키지 + HTTP 포트 (타이핑)

타이핑 입력 3개 — 여기서 **셋 다** 묻는다(각각 사용자가 입력한다. 기본값 제시는 허용하되, 이름 목록을 제시하지는
말 것).

1. **폴더명** — `[a-z0-9_-]+` 검증. `prototype/<name>/` 아래에 생성하고, 이미 존재하면 거부한다.
2. **Java 패키지** — 기본값 `prototype.<name>`(`-`→`_` 치환). 사용자는 어떤 패키지든 입력할 수 있다
   (예: `kr.newzen.amoeba.api`). 검증: 점으로 구분된 각 세그먼트가 `[a-z_][a-z0-9_]*` 를 만족하고, 어떤
   세그먼트도 Java 예약어가 아닐 것. 이 값이 `{{PKG}}` 가 되고, `{{PKG_PATH}}` 는 `{{PKG}}` 의 `.`→`/` 다.
3. **HTTP 포트** — 기본값 `8080`, 1024–65535 검증. 이 값이 `{{PORT}}` 가 된다.
   **가정하지 말고 묻는다.** 샘플들은 같은 `prototype/` 트리에 생성돼 같은 머신에서 돌기 때문에, 기본값을
   고정하면 두 번째 샘플이 첫 번째 옆에서 기동하지 못하고, 그 충돌이 생성 시점의 질문이 아니라 실행 시점의
   `BindException` 으로 드러난다. 다른 샘플이 쓰는 포트를 알 수 있으면 사용자에게 알려 준다.
   이 값은 `${SERVER_PORT:{{PORT}}}` 의 **기본값 자리에만** 들어가고 맨 리터럴로는 절대 쓰이지 않는다 —
   그래서 운영자는 생성된 파일을 고치지 않고 배포마다 덮어쓸 수 있다. 그것이 ONE port concept 이다:
   같은 변수가 바인드 포트와 광고되는 디스커버리 주소를 함께 몰기 때문에 둘이 어긋날 수 없다.

### 2. 좌표 / 버전 (타이핑) + maven-central 확인

좌표/버전을 **입력**하게 한다(기본값 `org.htcom:protean:0.0.2` — 2026-10-31 부터 Maven Central 에 올라간 최신 릴리스
버전. `0.0.1`(2026-08-09)은 MCP 보안 권고 2건의 수정이 없으니 기본값으로 쓰지 않는다). 그다음 의존성 출처를 판단한다:
- `-SNAPSHOT` → Central 은 스냅샷을 호스팅하지 않는다 → **mavenLocal 경로**. protean 저장소에서 먼저
  `./gradlew publishToMavenLocal` 하라고 안내한다.
- 그 외에는 probe: `curl -sfI https://repo1.maven.org/maven2/org/htcom/protean/<ver>/protean-<ver>.pom` → 2xx 면
  **Central 경로**, 실패면 mavenLocal 경로.

생성되는 `build.gradle` 은 어느 쪽이든 두 저장소를 모두 나열한다. 이 확인은 출력하는 안내 문구만 좌우한다.

### 3. 핵심 결정 (선택)

나머지 전부의 형태를 좌우하는 몇 가지를 묻는다:
- **격리 모드** — `protean.isolation.mode`: in-process / worker / container.
- **MCP 표면** — `protean.mcp.enabled` on/off.
- **MCP OAuth** — `/platform/**` 을 OAuth2 Resource Server 로 보호할지? (MCP 가 켜졌을 때만 묻는다.) 예 ⇒
  `secured_mcp` capability 를 선택한 것과 동일하다. `mcp.authorization.resource` 를 묻게 되고, 그것이 step 8 의
  JWT issuer 프롬프트로 연쇄되며 security starter 를 끌어온다. 아니오 ⇒ MCP 표면이 열려 있는 상태 — 로컬 데모
  전용이며, README 가 그 사실을 반드시 밝혀야 한다.
- **데이터 접근** — 모듈이 데이터베이스를 필요로 하는가? (예 → step 4 의 DB 서브플로우. in-process 로 강제됨.)
- **Gate 프로파일** — strict(`tests`+`review` on, 기본) / relaxed(`review` off) / custom(게이트를 각각 설정).

### 4. 데이터베이스 서브플로우 (데이터 접근 = 예 일 때만)

`reference/db-vendors.yaml` 을 따라 구동한다:

1. **벤더** (선택, 타이핑 "other" 포함): `mysql` / `postgresql` / `h2` / other.
2. **연결 방식**:
   - 서버 기반(mysql/postgresql): **existing**(사용자가 host/port/db/user 를 *입력* → datasource 만,
     compose 없음) 또는 **docker**(벤더 템플릿에서 `docker-compose.yml` + `init/01-schema.sql` 생성).
     **mysql 또는 postgresql + existing** 이면 서버가 TLS 를 받는지도 묻고(기본 예) 그에 따라 `url_existing` 또는
     `url_existing_no_tls` 의 URL 을 쓴다 — docker 용 URL 은 원격 서버에 쓰면 안 된다: MySQL 의 것은 TLS 를 끄고,
     PostgreSQL 의 것은 드라이버 기본값 `prefer` 에 맡기는데 이것은 아무 말 없이 평문으로 내려간다(실측). TLS
     파라미터가 하지 않는 일도 말한다: `sslMode=REQUIRED` / `sslmode=require` 는 암호화는 하지만 서버 인증서를
     검증하지 않는다. CA 가 있으면 운영자가 `VERIFY_CA` / `VERIFY_IDENTITY`(MySQL) 또는 `verify-full` 과
     `sslrootcert`(PostgreSQL)로 올려야 한다. `url_existing_no_tls` 면 README 가 연결이 암호화되지 않는다고
     말한다(PostgreSQL: 서버가 TLS 를 내주지 않는 한).
   - `h2`(임베디드): `mem` 또는 `file` 을 묻는다 — 서버도 docker 도 없음. `src/main/resources/schema.sql` 을 쓰고,
     `file` 모드면 `spring.sql.init.mode: always` 도 쓴다 — Boot 는 메모리 데이터베이스에서만 스크립트를 스스로
     돌리므로, 파일 데이터베이스는 테이블 없이 아무 말 없이 기동한다(실측. `db-vendors.yaml` h2).
   - other: 사용자가 드라이버 Maven 좌표, driver-class-name, JDBC URL, user 를 *입력* → datasource +
     드라이버 의존성만, compose 없음.

   **`existing` / `other` 에서 파일에 쓰이는 것은 데이터베이스 이름뿐이다(`other` 는 입력한 URL 과 드라이버).**
   host · port · user 는 커밋되는 어떤 파일에도 들어가지 않는다 — `application.yml` 은 공개해도 안전한 fallback
   `${DB_HOST:localhost}`, `${DB_PORT:<벤더 포트>}`, `${DB_USER:{{DB}}}` 를 유지한다 — 그래서 step 10 의 실행
   명령에서 `export DB_HOST=… DB_PORT=… DB_USER=…` 줄로 되돌려 준다(인프라 ≥ `container` 면 `.env` 에 넣을
   값으로). **비밀번호는 묻지 않는다.** 어디에도 쓰이지 않으므로(`${DB_PASSWORD}`, fallback 없음) 입력받아도
   대화에만 남는다. 변수 이름만 알려 준다.
   그래서 port 도 **host 처럼 필수**다: `.env.example` 은 `DB_PORT` 를 비워 두고, compose 는 `:?` 로 막고(이 둘과
   문서는 템플릿의 `[existing server]` 메모로), `deploy.yml` 은 `vars.DB_PORT` 를 요구하고, `setup.sh` 는 비어
   있으면 경고한다(둘 다 실행 시점에 `{{HAS_DB_EXTERNAL}}` 로). 그러지 않으면 기본값이 아닌 port 의 서버가 조용히
   vendor 포트로 붙는다.

데이터 접근은 `protean.isolation.mode=in-process` 를 강제한다(worker/container 를 골랐다면 경고할 것 — 그 모드는
호스트 빈을 주입할 수 없다).

이 단계는 **데이터 접근용 DataSource 만** 다룬다. `protean.worker.db.auto-provision` 이 scope 를 만드는 DB 는
별개이고 질문도 따로 있다 — step 7 의 프로비저닝 DB 서브플로우다. auto-provision 은 worker/container 전용이므로
두 흐름이 한 프로젝트에서 함께 도는 일은 없다.
세 번째 소비자는 **jdbc module-store** 다(`protean.module-store.backend=jdbc`, step 7 에서 고른다): 데이터 접근이
있으면 이 DataSource 를 그대로 쓰고, 없으면 거기의 store DB 서브플로우가 여기의 두 질문을 그대로 묻는다.

### 5. 확장 capability (opt-in 선택)

`protean-options.yaml` 의 `capabilities:` 중 이 구성이 `requires` 를 만족시킬 수 있는 **모든** 항목을 제시한다 —
커스텀 MCP 툴(이름 입력), 내장 툴 오버라이드, 커스텀 `CodeRule`, `ModuleActionAuthorizer`,
`ModuleUnloadCallback`, 커스텀 `DbDialect`, 커스텀 `ModuleStoreDialect`, **secured MCP control plane**,
**interface spec validator**. 각 항목의 `requires` 를 적용한다(예: 커스텀 툴 → `mcp.enabled` 강제).

대부분은 `fragment` 를 떨어뜨리지만, **전부가 그렇지는 않다 — 목록을 fragment 가 있는 항목으로 줄이지 말 것.**
`fragment` 가 없는 capability 는 *관문*이다. `secured_mcp` 는 사용자가 step 7 에서 `advanced` 키
`mcp.authorization.resource` 를 찾아내야 하는 대신 여기서 "MCP 표면을 보호한다"를 고를 수 있게 존재하며, 그
`requires` 의 bare key 는 그 값을 물어야 함을 뜻한다(그것이 다시 step 8 의 JWT issuer 프롬프트를 강제한다).
`scope_admin` 은 문서화 전용이다. 어떤 항목은 대신 **`fragment_bundle`**(여러 파일을 서브패키지로)을 가질 수
있는데, 나머지와 똑같이 제시한다. capability 가 간접적으로 가리키는 fragment 를 다시 내보내지 말 것 —
`secured_mcp` 는 옵션을 통해 `SecurityConfig` 를 끌어오므로 한 번만 내보내는 것이 맞다.

**둘은 step 3 에서 이미 결정됐다 — 여기서 다시 묻지 말 것:** `data_access`(step 3 의 "데이터 접근")와
`secured_mcp`(step 3 의 "MCP OAuth"). step 3 의 답을 그대로 관통시킨다 — MCP OAuth 에 예라고 했으면 여전히
`mcp.authorization.resource` 를 묻고 step 8 의 issuer 프롬프트로 연쇄된다. 여기서 골랐을 때와 똑같이.

**`options:` 를 가진 capability 는 그것까지 걸어야 끝난 것이다.** 설정 네임스페이스를 통째로 소유한 capability 는
그것을 group 과 **같은 레코드 형태**의 `options:` 목록으로 선언하며, 그 키들은 **여기서** 묻는다 — step 7 은
`groups:` 를 걷고 이것들은 group 이 아니므로, 여기서 건너뛰면 **영영 묻지 않게 된다**. 규칙은 step 7 과 같다:
옵션마다 **전체 프로퍼티 키 + 기본값**을 표시하고, `desc` 만 한국어로 옮기고, 질문당 4개 이하로 쪼개고,
`advanced`/`requires`/`requires_when` 을 지킨다. 같은 capability 가 `subflow:` 도 선언했다면 **그것을 먼저** 돌려
서브플로우의 답이 이미 정해진 뒤에 옵션을 묻는다.
**현재 `options:` 를 가진 capability 는 둘이다.** 이 목록을 믿지 말고 yaml 에서 다시 세라 — 또 하나가 추가되는
순간 낡은 정보가 되며, 그것이 아래 규칙 4가 막으려는 바로 그 실패다.
- `db_query_tools` — `amoeba.db-query.*` 아래 `options:` 6개(행 · 바이트 · 셀 길이 · 타임아웃 · 동시 실행. 셋은
  `advanced`). 그리고 `emit`: 전용 계정 키는 언제나 `${DB_QUERY_URL:}` · `${DB_QUERY_USER:}` ·
  `${DB_QUERY_PASSWORD:}` 로 쓰고, 값을 리터럴로 묻지 않는다.
- `interface_spec_validator` — `amoeba.skeleton.*`, `amoeba.interface.*`, `amoeba.compat-gate.*`,
  `amoeba.deploy-callback.*` 아래 `options:` 12개. 그중 4개가 생성물의 형태를 정한다: 서비스 계층 형태, 스켈레톤의
  데이터 접근, 스펙이 그 둘을 덮어쓸 수 있는지, 그리고 L3 규칙의 킬 스위치.
  `amoeba.skeleton.service-interface` 는 이 프로젝트의 서비스 계층 표준이고, 그 `note` 는 **답이 기본값이어도
  값을 명시해 쓰라**고 한다 — 조용히 미설정으로 남겨도 되는 항목이 아니다.
  하나는 **호환성 게이트** `amoeba.compat-gate.enabled` 다(배포된 module 은 같은 major 안에서 추가만 할 수 있다).
  비상 스위치이므로 `true` 로 명시하고 assert 하되, `false` 를 선택지로 내밀지 않는다. MCP 가 꺼져 있으면 이것도,
  아래 webhook 도 묻거나 쓰지 않는다 — 둘 다 `protean.mcp.enabled=true` 를 `requires` 로 갖는다. 배포 래퍼(MCP
  도구) 안에서 돌기 때문이다.
  배경 정책(버전 규칙 · 깨는 변경 체크리스트 · expand → migrate → contract · deprecation 과 제거 규칙)은 repo 공용
  [reference/api-compatibility.md](../reference/api-compatibility.md) 이고 `create-frontend` 와 함께 쓴다. 생성 README 의
  「Changing a deployed module」 절이 그 서버 쪽 요약이다.
  나머지 7개는 **배포 시점 웹훅**이다. `amoeba.deploy-callback.enabled` 를 먼저 묻고, **예일 때만** 나머지
  6개를 묻는다 — 꺼져 있으면 의미가 없고 기본값이 꺼짐이다. 클래스는 어느 쪽이든 생성된다
  (SpecBearingDeployTool 이 생성자 인자로 받는다). 그래서 "아니오" 의 비용은 비활성 빈 하나이지 코드 분기가 아니다.

AskUserQuestion 은 질문당 선택지 4개가 상한이므로, 나누기를 즉흥적으로 하지 말고 **결정적으로** 제시한다 —
그것이 항목이 조용히 사라지는 것을 막는 장치다:

1. `capabilities:` 를 **파일 등장 순서대로** 훑어, 이 구성이 `requires` 를 만족하는 것만 남긴다.
2. `data_access` 와 `secured_mcp` 를 뺀다(step 3 에서 결정됨).
3. 남은 것을 **4개씩 끊어 그 순서대로** 묻는다.
4. **총 개수와 현재 위치를 미리 밝힌다** — "여기 적용 가능한 확장 기능 — 7개 중 1/2". 개수를 밝히지 않으면
   사용자는 아직 남은 것이 있는지 알 수 없고, 그것이 누락을 막는 유일한 실질적 장치다.

**capability 가 다른 step-5 capability 를 requires 할 수 있다**(`db_query_tools` 는 `db_metadata_tools` 와
`authorizer` 를 requires 한다). 그런 `requires` 항목은 제시 목록에서 걸러내는 조건이 **아니다** — 그 밖의 requires 가
충족되면 제시하고, 선택되면 **그 다른 capability 를 켜고 같은 턴에 그렇게 말한다**("`db_query_tools` 에 `authorizer`
가 필요해 함께 켰다"). 켜진 쪽의 질문(`name_input`, `options`)은 직접 고른 것처럼 묻는다 — `authorizer` 에는 질문이 없다: 그 클래스
이름은 생성 때 정한다(9 단계 fragment). 같은 목록의 `protean.*` 키도
같은 식으로 켜고 같은 식으로 말한다 — `db_query_tools` 는 `protean.mcp.strict-schema=true` 도 켠다. 이 도구들은
디스패치 시점의 인자 검사에 기대고, end-to-end 테스트가 그 거부를 검사한다.

워크드 예시, in-process + MCP 활성 + 데이터 접근(흔한 경우): 9개가 남는다 — `custom_mcp_tool`,
`builtin_tool_override`, `module_source_tools`, `db_metadata_tools`, `db_query_tools`, `code_rule`, `authorizer`,
`interface_spec_validator`, `unload_callback` → 세 질문, 4 + 4 + 1. (`db_metadata_tools` 와 `db_query_tools` 는
`data_access` 가 필요하므로 데이터 접근이 없으면 둘 다 빠진다 → 4 + 3. `db_dialect`/`scope_admin` 은 `worker.db.auto-provision` 이
필요하고 `module_store_dialect` 는 jdbc module-store 백엔드가 필요하므로, 셋 다 걸러진다.)
`worker.db.auto-provision` 은 step 7 에서야 정해지므로 `db_dialect` 와 `scope_admin` 은 이 단계에서 **한 번도**
제시되지 않는다. `db_dialect` 는 step 7 의 프로비저닝 DB 서브플로우에서 사용자가 custom vendor 를 고를 때 켜지고,
`scope_admin` 은 auto-provision 을 따라가는 문서화 항목이다(step 9).
`module_store_dialect` 도 같은 처지다 — `module-store.backend` 가 step 7 의 키이므로 여기서는 역시 제시되지
않고, step 7 의 store DB 서브플로우가 켠다.

여기 적힌 숫자를 믿지 말고 yaml 을 세라 — capability 가 추가될 때마다 개수가 움직이고, 낡은 총계는 바로 규칙 4가
막으려는 그 실패다.

### 6. 배포 인프라 (선택 1개)

**생성된 프로젝트가 자기 배포를 어디까지 안고 갈지**를 묻는다. 질문 하나, 네 수준이며 각각이 앞 수준의
상위집합이다. 기본값은 **`container`** — 조직이나 하드웨어를 아무것도 가정하지 않고, 이미지와 compose 파일은
어디서나 쓸모가 있다.

| 수준 | 생성물 (전부 `templates/infra/` 에서) |
|---|---|
| `none` | 없음. 호스트에서 `setup.sh` 로 끝 |
| `container` | `Dockerfile` · `docker-compose.yml` · `.env.example` · `.dockerignore` · `.gitattributes` · `docs/docker.md` · `docs/secrets.md` |
| `container + CI` | 위 + `.github/workflows/ci.yml` · `docs/ci-cd.md` |
| `full` | 위 + `.github/workflows/deploy.yml` · `.github/runner/{docker-compose.yml,.env.example}` |

`docs/secrets.md` 는 `.env` 가 생기는 첫 수준부터 나간다 — compose 파일과 `.gitignore` 가 그 문서를 가리키기
때문이다. GitHub Actions 쪽 절반은 `full` 미만에서 가지치기한다. 사용자가 `container + CI` 를 고르면 한 가지를
말해 준다: 생성되는 `ci.yml` 은 `push: main` 과 수동 실행을 `docker` 라벨의 **self-hosted** 러너로 보내는데, 러너
키트는 `full` 의 생성물이다 — 그래서 이 수준에서는 러너를 직접 등록하거나 `runs-on` 을 `ubuntu-latest` 로 바꾼다
(pull request 는 항상 호스팅 러너에서 돈다). `docs/ci-cd.md` 에 같은 문장이 있다.

**마지막 수준이 무엇을 감수하는 것인지 고르기 전에 말해 줄 것.** `full` 은 "파일이 더 많은" 정도가 아니다 —
**self-hosted 러너 자신의 호스트 Docker** 로 배포하며, free plan private repo 에서는 **승인 게이트를 쓸 수 없다**
(브랜치 보호·룰셋·Environment 보호 규칙이 모두 `403 Upgrade to GitHub Pro`). 즉 CI 가 초록이면 사람 확인 없이
실배포된다. 그것을 원하지 않는 사용자에게는 `workflow_dispatch` 전용 변형(`workflow_run:` 블록 삭제)을 제시한다.

`full` 은 그 수준에서만 묻는 typed 입력이 둘 더 있다:
- **저장소 URL** → `{{REPO_URL}}`(예: `https://github.com/<owner>/<repo>`). 러너가 여기에 등록된다.
- **배포 호스트 id** → 배포를 맡는 머신 한 대의 짧은 id(소문자 · 숫자 · `-`. 예: `prod-1`). 러너 이름은
  입력받지 않고 **도출한다**: `{{NAME_KEBAB}}-<id>`. `runner/docker-compose.yml` 이 모든 러너를
  `{{NAME_KEBAB}}-${RUNNER_HOST_ID}` 로 등록하므로, 자유롭게 지은 이름은 절대 일치하지 않고 `deploy.yml` 이 모든
  배포를 거부한다. 운영자에게 두 가지를 모두 알린다: 그 머신의 러너 `.env` 에 id 를 `RUNNER_HOST_ID` 로 넣고,
  도출한 이름을 `DEPLOY_RUNNER_NAME` Actions 변수로 저장한다. `deploy.yml` 이 그 변수를 `$RUNNER_NAME` 과 비교해
  다르면 배포를 거부한다는 것과, 생성되는 파일이 아니라 GitHub UI 에서 설정한다는 것을 설명한다.

이 단계가 **다른 곳을 바꾸는 것 둘** — 놓치기 쉽다:

1. **수준이 `container` 이상이면 `docker-compose.yml` 은 앱의 것이다.** `none` 이면 docker DB 가 지금까지의
   동작대로 `templates/db/` 의 벤더 compose 를 `docker-compose.yml` 로 쓴다. `container` 이상에서는 그 이름이
   앱에 가므로, 같은 벤더 compose 를 `docker-compose.db.yml` 로 쓰고(호스트 실행 경로에서 `setup.sh` 가 띄우는
   파일), 컨테이너 경로용으로 `templates/infra/docker-compose.local-db.<vendor>.yml.template` 에서
   `docker-compose.local-db.yml` 을 낸다 — 앱 서비스에 `depends_on` 과 `DB_HOST` 를 덧붙이는 **오버레이**다.
   앱과 데이터베이스를 같은 이름으로 내보내면 안 된다. 자세한 것과 오버레이가 없는 한 가지 경우(프로비저닝
   DB)는 step 9 「DB infra」에 있다.
2. **`.gitignore` 에 `.env`/`.env.local` 이 붙는다**(`templates/gitignore.template` 에 `[OPTIONAL infra]` 로
   표시돼 있다).

**`full` 은 제어면이 보호될 때만 낸다**(MCP OAuth = 예, 즉 `SecurityConfig` 가 생성됨). 그렇지 않으면 앱에
인증이 전혀 없다 — MCP 를 켰든 껐든 `/platform/**` 이 누구에게나 응답한다 — 그런데 `full` 은 앱을 서버에
올리는 수준이다. `container + CI` 에서 멈추고 이유를 말한다. README 가 이미 그 구성을 로컬 데모라고 부른다.

적용될 수 없으면 질문 자체를 건너뛴다: `h2` 인메모리 + MCP 표면 없음이면 배포할 것이 없다. 인프라 생성은
`protean.isolation.mode` 와도 무관하다 — `worker`/`container` 격리는 **모듈**이 어디서 도는지에 관한 것이고,
앱 자체를 어떻게 실어 보내는지가 아니다. 동작하지 않는 조합이 하나 있고 step 8 이 경고한다: `container` 격리는
`docker` CLI 와 데몬이 필요한데 생성되는 이미지에는 둘 다 없다.

### 7. 고급 옵션 — 표면을 기능 GROUP 단위로 하나씩 훑는다 (대화형)

이 단계가 걷는 것은 **`groups:` 뿐이다.** capability 자신의 `options:`(예: `interface_spec_validator` 의
`amoeba.skeleton.*`)는
그 키를 소유한 capability 와 함께 step 5 에서 이미 물었다 — `data_access`·`secured_mcp` 를 step 5 에서 다시 묻지
않는 것과 같은 이유로, 여기서 다시 묻지 않는다.

표면을 건너뛰는 "기본값 전부 수용" 단축 경로를 제시하지 말고, 몇 개 그룹만 표본으로 다루지도 말 것.
`protean-options.yaml` 의 **적용 가능한 모든 그룹을 훑는다**. 한 번에 한 그룹씩, 각각 그룹 이름을 머리에 달아서 —
그룹이 기능 단위(`ProteanProperties` 중첩 클래스)이기 때문이다. 각 그룹의 옵션은 그 그룹 안에 유지한다(trace
옵션은 "trace" 질문에, mcp 는 "mcp" 에). 여러 그룹을 한 질문 세트에 섞지 말 것.

적용 가능한 그룹, 순서대로 — 전부 다룬다:
`admin` → `mcp`(하위 옵션 + `debug`/`session`/`authorization`) → `bridge` → `gate`(세부: approval, signature) →
`module`(+ `executor`) → `reconcile` → `module-store` → `trace`(+ `metrics`) → `worker`
(+ `container`/`db`/`sidecar`/`admin-auth`) **격리 모드가 worker/container 일 때만**(아니면 전체 생략)
→ **`module_classpath`**(항상).
(`isolation` 과 gate on/off + `mcp.enabled` + MCP OAuth 는 step 3 에서 정해졌다. 다시 묻지 말 것.)
`mcp.authorization.*` 키도 그 결정에 딸려 있다: MCP OAuth = 예일 때만 제시한다 — `resource` 가 없으면 아무것도
그 값을 게시하지 않는다 — 그리고 `secured_mcp` 가 어차피 쓰는 셋(`emit`)은 이미 설정된 것으로 보여 준다.

**`module_classpath` 는 `protean.*` 그룹이 아니다.** 파일의 세 번째 최상위 섹션이며, **배포된 모듈을 위해**
호스트에 존재해야 하는 jar 들이다 — 모듈은 소스로 배포되고 `RuntimeCompiler` 가 `java.class.path` 를 상속하기
때문이다. 엔트리는 `id` 로 키잉되고 `build_deps` 만 가지며, **`application.yml` 키를 절대 쓰지 않는다** —
`protean:` 아래에 주입하지 말 것. 마지막에 "배포할 모듈이 import 할 수 있는 것" 이라는 머리를 달아 제시해,
라이브러리를 설정하는 질문과 다른 성격임을 사용자가 알 수 있게 한다.

그룹별로: 옵션을 제시하고(각각 전체 속성 키 + 기본값 + 설명을 보여주며, 필요하면 4개 이하 질문으로 쪼갠다) 값을
수집한 뒤 다음 그룹으로 넘어간다. 사용자가 그룹을 통째로 건너뛸 수는 있지만, 적용 가능한 모든 그룹을 제시해야
한다 — 몇 개 하고 멈추지 말 것.

**사용자에게 보이는 모든 옵션은 전체 속성 키를 반드시 표시한다.** 형식:
`protean.<group>.<key> — <desc> (default: <default>)`. 키는 `protean-options.yaml` 의 레코드 키다.
**`<desc>` 부분만 한국어다** — 키와 기본값은 yaml 에 있는 그대로 인용한다. 사용자가 `application.yml` 을 열어
검색할 문자열이 바로 그것이기 때문이다. `advanced: true`(여기서만 노출)와 각 옵션의 `requires` 를 존중한다.
(AskUserQuestion 은 질문당 4개가 상한 — 키가 4개를 넘는 그룹은 여러 질문/호출로 쪼갠다.)

**boolean 옵션 — 체크박스가 곧 값이다(체크 = ON/true). "기본값에서 바꾼다"가 아니다.** AskUserQuestion 은
선택지를 미리 체크해 둘 수 없으므로, boolean 을 두 버킷으로 나눠 각 체크박스의 방향이 분명해지게 한다. 화면
문구는 한국어이며, **아래의 의미 규칙이 규칙이고 문구에 따라 바뀌지 않는다**:
- **기본값 OFF 인 boolean** → "체크하면 켜집니다 (ON)" 질문 — 체크 = true.
- **기본값 ON 인 boolean** → "체크하면 꺼집니다 (OFF)" 질문 — 체크 = false. 체크하지 않으면 ON 기본값이
  유지된다. (미리 체크된 박스를 사용자가 해제해 끄는 것과 화면상 동등하다.)

boolean 이 아닌 것(int/long/duration/string): "어떤 것을 설정할지" 다중 선택 후, 고른 것마다 값을 묻는다(타이핑) —
체크는 "이 기본값을 덮어쓰고 싶다"는 뜻일 뿐이고, 그다음 값을 수집한다. enum: 허용값 중에서 고르는 선택
(기본값을 문구에서 미리 표시).

**★ yaml 에 `secret: true` 로 표시된 키는 값을 받지도, 리터럴로 쓰지도 않는다.** 지금은
`protean.worker.db.admin-password`, `protean.bridge.secret`, `protean.worker.admin-auth.secret` 이다. 설정할지
여부만 묻는다. 값은 그 키의 `env:` 가 이름 붙인 환경변수에 두고 `application.yml` 에는 자리표시만 쓴다(step 9).
여기서 값을 입력받으면 자격증명이 `application.yml` 과 `ConfigMatchesSelectionTest.java` — 커밋되는 두 파일 —
에 들어간다. 두 shared secret 은 비워 두기를 권한다: 비어 있고 켜져 있으면 protean 이 JVM 마다 하나를 만들어
워커에 주입한다. (`protean.gate.signature.keys` 는 반대다 — 신뢰할 **공개키**이고 커밋해 검토받는 값이다.)

**★ `protean.module-store.backend=jdbc` 를 고르면 그 자리에서, 다음 키로 넘어가기 전에 STORE DB 서브플로우를
돌린다.** store 는 `spring.datasource` 가 필요한데, 데이터 접근을 고르지 않았다면 그것을 묻는 곳이 달리 없다:
1. **데이터 접근 = 예** → store 는 step 4 의 DataSource 를 쓴다. 묻지 않고 그렇게 말한다. 그 벤더가 직접 입력한
   `other` 면 protean 에 내장 store dialect 가 없다: `module_store_dialect` capability 를 켜고(클래스 이름을 묻고,
   `protean.module-store.dialect` = fragment 가 돌려주는 id 로 쓴다) 같은 턴에 그렇게 말한다.
2. **데이터 접근 없음** → store 자신의 DataSource 를 위해 step 4 의 두 질문을 묻는다 — 벤더(`mysql` /
   `postgresql` / `h2` / other)와 연결 방식(existing / docker. `h2`: mem / file) — 그리고 step 4 가 만들었을 것과
   똑같이 생성한다: `spring.datasource` 블록과 벤더의 `driver_dep`(그 밖에 필요한 것은 없다 — protean 이 jdbc
   starter 를 runtime scope 로 가져온다). `other` 면 1 과 같이 `module_store_dialect` 를 켠다.
   이 DataSource 는 데이터 접근이 **아니다.** `in-process` 를 강제하지 않고, capability 의
   `requires: data_access` 를 만족시키지 않으며, `items` init 도 받지 않는다 — store 테이블은 protean 이 직접 만든다.
3. 내장 벤더라면 `module_store_dialect` 를 단순 예/아니오로 한 번 더 제시한다("내장 DDL 을 덮어쓸까요?",
   기본 아니오) — 이 capability 를 고를 수 있는 곳은 여기뿐이다.
서브플로우가 끝날 때 두 가지를 말한다: store 의 풀은 **기동 시** 연결하므로 이 데이터베이스가 앱보다 먼저 떠
있어야 한다(데이터 접근만 있을 때는 게으르게 연결한다). 그리고 `h2` + `mem` 은 재기동을 넘겨 아무것도 남기지
않으므로 store 를 쓰는 의미가 없다.
`module-store` 그룹은 `worker` 보다 먼저 걷기 때문에 그 시점에는 auto-provision 여부를 아직 모른다. 이 단계의
뒤에서 **docker** 프로비저닝 DB 로 auto-provision 을 켰는데 store 의 DataSource 도 **docker** 라면 둘은 한
인스턴스다: store 는 프로비저닝 DB compose 파일의 compose 데이터베이스 `{{DB}}` 를 쓰고, 두 번째 compose 파일은
쓰지 않는다. 그러려면 양쪽 벤더가 같아야 한다 — 섞인 구성은 step 8 이 차단한다.

**★ `protean.worker.db.auto-provision` 을 켜면 그 자리에서, 다음 키로 넘어가기 전에 프로비저닝 DB 서브플로우를
돌린다.** 이 프로젝트에서는 step 4 가 돌지 않았으므로(데이터 접근은 in-process 를 강제하고 auto-provision 은
worker/container 가 필요하다) scope 를 어느 DB 에 만드는지 묻는 곳이 달리 없다. `protean.worker.db.dialect`,
`admin-url`, `admin-username` 을 타이핑 키 셋으로 내밀지 말 것 — 이 서브플로우가 정한다.
`reference/db-vendors.yaml` 의 `provision_admin` 을 따라 구동한다:
1. **벤더** (선택) — `mysql` / `postgresql`(내장 dialect. 답이 곧 `protean.worker.db.dialect`) / custom.
   custom ⇒ 사용자가 dialect id 를 입력하고, `db_dialect` capability 가 켜지며(그 fragment 와 `build_deps` — 같은
   턴에 그렇게 말한다), 연결 방식은 `existing` 이고 admin JDBC URL 전체를 입력받는다. 내장 벤더일 때는
   `DbDialect` fragment, 그 companion 테스트, dialect 키의 `build_deps` 줄(`spring-jdbc`)을 내보내지 **않는다**:
   dialect 키에 달린 이 셋은 모두 custom id 용이다. (step 8 의 enum 검사는 `db_dialect` 가 켜져 있으면 이 키의
   custom id 를 받아들인다.)
2. **연결 방식** (선택) — **docker** 또는 **existing**.
   - docker: 더 입력받는 것이 없다. `admin-url` 은 벤더의 `admin_url` 에 `localhost` 와 `default_port` 를 넣은
     것(PostgreSQL 은 database `{{DB}}`), `admin-username` 은 `default_admin_username`, admin 비밀번호는 생성한
     일회용 값(`{{ADMIN_PW}}`)이다: `[A-Za-z0-9]` 에서 뽑은 무작위 24자만 쓴다 — 이 값은 작은따옴표 SQL 리터럴,
     `${ENV:fallback}` 자리표시, Java 문자열에 들어가므로 따옴표 · 역슬래시 · `$` · `:` · 중괄호가 있으면 그중
     하나가 조용히 깨진다. 데이터베이스 자체는 docker DataSource 와 같은 `{{DB}}` / `{{PW}}` 기본값을
     쓴다(`db-vendors.yaml` 머리말). 이 값은 묻지 않는다.
   - existing: 사용자가 host, port, (PostgreSQL) scope 스키마가 들어갈 database, admin username 을 입력한다.
     **host 와 port 는 4 단계처럼 커밋되는 파일에 넣지 않는다:** `admin-url` 의 fallback 은 벤더의 URL 에
     `localhost` 와 `default_port`(PostgreSQL 은 입력한 database)를 넣은 것이고 — `${DB_HOST:localhost}` 처럼
     공개해도 안전한 값 —, 입력한 host 와 port 는 10 단계에서 `export WORKER_DB_ADMIN_URL=<…>` 로 되돌려
     준다(인프라 ≥ `container` 면 `.env` 에 넣을 값). database 이름과 admin username 은 쓴다: 8 단계가 seed
     scope 를 그 username 과 대조하고, README 가 scope 로 쓰면 안 되는 이름에 그것을 넣는다. (custom dialect 의
     입력 URL 은 `other` DataSource 의 것처럼 통째로 쓴다.) **mysql** 이면 그 인스턴스에 다른 것이 함께 있는지도
     묻는다(기본: 아니오, 프로비저닝 전용) — 답에 따라 step 9 가 `db/provision-admin.sql` 에 쓰는 문장이
     갈린다. 서버가 TLS 를 받아야 한다는 것도 이때 말한다: protean 은 scope 의 URL 을 파라미터 없이 만들기
     때문에 TLS 없는 MySQL 서버는 auto-provision 을 쓸 수 없다(실측은 `admin_url` 주석). TLS 없는 변형은
     제시하지 않는다. **postgresql** 이면 서버가 TLS 를 받는지 묻는다(기본 예): 예 → `admin_url_existing`
     (`?sslmode=require`), 아니오 → `admin_url`. 어느 쪽이든 `sslmode=require` 가 닿지 않는 곳을 말한다: scope
     URL 은 그것을 버리므로 worker 는 `prefer` 로 붙고, TLS 없는 서버에서는 평문으로 내려간다(실측) — worker 의
     TLS 를 강제하는 것은 서버 몫이다(`hostnossl … reject`, `admin_url_existing` 주석).
3. `protean.worker.db.admin-password` 는 위의 `secret: true` 규칙 그대로다 — 값을 입력받지 않는다. "설정할지"
   도 묻지 않는다: auto-provision 이 요구하는 값이므로 설정한다.

그다음 `worker` 그룹의 남은 `db` 키(`scopes`, `allow-destroy`)로 이어 간다. 이 둘은 서브플로우 **뒤에**,
그리고 auto-provision 이 켜져 있을 때만 묻는다 — `allow-destroy` 는 기본값 OFF 인 boolean 이지만
`auto-provision` 과 같은 체크박스 질문에 넣지 않으며, auto-provision 이 꺼져 있으면 `db` 키 여섯 개가 모두
inert 이므로 하나도 묻지 않는다. `scopes` 를 비워 답하면 `[default]` 로 쓴다. protean 이 어차피 암묵적으로 두는
이름이다: 모듈은 scope 를 명시해야 하고, README 는 파일에 없는 이름을 보여 줄 수 없다.

### 8. 검증 + 의존성 해소

모든 선택(step 3–7)이 끝나면, 아무것도 쓰기 전에 확정된 전체 집합에 대해 **검증 패스**를 돌린다. 각 항목을
확인하고, 고치거나 멈춘다:

- **requires 충족** — 선택된 모든 옵션/capability 의 `requires` 가 만족되는지. 동반 옵션을 강제로 켜거나,
  빠진 필수 값을 묻는다(예: `gate.signature.required` ⇒ `gate.signature.keys` 가 제공돼야 함,
  `worker.db.auto-provision` ⇒ step 7 의 프로비저닝 DB 서브플로우가 dialect · admin-url · admin-username 을 정했을 것,
  커스텀 툴 ⇒ `mcp.enabled`).
- **requires_when 충족** — `requires_when` 을 가진 모든 옵션에 대해 각 규칙을 평가한다. 그 `when` 조건이 모두
  성립하면 `needs` 키가 빈 값이 아니어야 한다. 자동으로 채울 수 없다(환경별 경로/식별자다) →
  **타이핑으로 묻고, 그래도 비어 있으면 생성을 차단한다.**
  **`groups:` 아래 옵션만이 아니라 capability 에 선언된 옵션도 여기 포함된다.** 특히 자격증명 쌍을 조심한다
  (`protean.worker.db.admin-username` / `admin-password`) — 쌍의 한쪽만 채워진 경우가 여기서 유일하게
  **에러가 전혀 나지 않는** 사례다. 기능이 아무 말 없이 등록되지 않으므로, CI 가 처음 401 을 받을 때가 아니라
  생성 시점에 잡아야 한다.
- **enum 범위** — 모든 enum 값이 그 `allowed` 안에 있는지.
- **sidecar worker runtime 은 트랙별 아티팩트가 필요하다** — `protean.worker.runtime=sidecar` 는 bootJar 를
  펼치는 embed 런타임을 외부 아티팩트로 대체하며, 필요한 키가 격리 모드에 따라 다르다:
  `worker`(프로세스 트랙) ⇒ **`worker.sidecar.jar`**(flat `-worker` uber-jar. Boot fat jar 는 동작하지 않는다 —
  Maven Central 에 `worker` classifier 로 `protean-<ver>-worker.jar` 가 있으므로 사용자가 shadow 로 직접 빌드할
  필요는 없다),
  `container` ⇒ **`worker.sidecar.image`**(`ghcr.io/htcom-code/protean-worker:<ver>`, 예: `:0.0.2`). 다른 쪽 키는
  해당 트랙에서 inert 다. Protean 은 이 값을 startup 이 아니라 **첫 worker spawn(첫 배포)** 시점에 해소하며,
  값이 없으면 그 자리에서 `IllegalStateException` 을 던진다. 그러니 여기서 검증하고, 배포 전에 `setup.sh` 가 다시
  확인하게 한다. `worker.sidecar.shared-api`(프로세스 트랙 전용)는 선택이지만, 설정했다면 그 안의 jar 가 모두
  서버를 띄우기 전에 있어야 하고 `setup.sh` 가 그것을 확인한다. 생성 시점에 없는 jar 는 차단이 아니라 **경고**다:
  support jar 는 생성된 프로젝트에서 빌드하므로(README `[sidecar ONLY]`) 아직 있을 수 없다. `runtime=sidecar` +
  `container` 조합에서는 bootJar 단계를 **스캐폴딩하지 말 것** — 워커는 이 앱이 아니라 이미지를 띄운다.
- **sidecar 워커는 이 앱을 보지 않는다** — 모듈을 자기 classpath 로만 컴파일한다. 프로세스 트랙은
  `worker.sidecar.jar` 에 `worker.sidecar.shared-api` 를 더한 것이고, protean 은 그 값을 플랫폼 경로 구분자 뒤에
  그대로 붙인다(그래서 jar 여럿은 `:` 로, Windows 에서는 `;` 로 잇는다). 컨테이너 트랙은 이미지의 `/app/*` 이고
  `shared-api` 를 아예 읽지 않는다(0.0.2 실측). 그래서 `{{PKG}}.support.BaseService` 를 상속하는 모듈은 첫 배포에서
  컴파일에 실패하고 — `worker module deploy failed: <id>`, MCP 로는 `isError` 결과이고 REST 로는 `409` 이며, 원인은
  응답에도 호스트 로그에도 없다 — swagger jar 없이 `@Operation` 을 단 모듈도 그렇다(`interface_spec_validator` 의
  gate 2 규칙이 모든 엔드포인트 모듈에 그것을 요구한다). **경고**하고 README 의 `[sidecar ONLY]` 부분들을 남긴다:
  프로세스 트랙 — support 패키지 jar 와(모듈 classpath 에 있으면)
  `swagger-annotations` 를 `worker.sidecar.shared-api` 에, 컨테이너 트랙 — 같은 jar 를 `/app/` 에 복사하는
  `FROM <sidecar.image>` 파생 이미지(실측: stock 이미지는 그런 모듈을 실패시키고, 파생 이미지는 배포한다).
  `runtime=sidecar` 를 배포 인프라 ≥ `container` 와 함께 고르면 **차단**한다: 이 스킬이 만드는 이미지에는 sidecar
  jar 도 support jar 도 없어서, 그 워커는 모듈을 띄울 수 없다.
- **충돌 없음** — 예: 데이터 접근 / 공유 빈 / 라이브러리 모듈을 `isolation.mode` = worker/container 와 함께
  (그 모드에서는 호스트 빈을 주입할 수 없다). 격리가 in-process 인데 `worker.*`/`bridge.*` 값이 설정된 경우
  (inert — 경고). **`protean.bridge.auth-enabled` 는 예외다 — inert 인 적이 없다.** 다음 규칙을 본다.
- **bridge 엔드포인트를 열어 두지 않는다** — `protean.bridge.auth-enabled: true` 는 **모든** 선택에서 쓴다
  (`application.yml.template` 에 들어 있다. 묻지 않고, `ConfigMatchesSelectionTest` 에서 단언한다). 이유는
  `protean-options.yaml` 의 그 키 `desc` · `emit` 에 있다. 이 키를 `false` 로 두는 구성은, `SecurityConfig` 가
  생성되고 `/__bridge/**` deny 가 그대로 있을 때가 아니면 **차단**한다. MCP OAuth 와 `worker` 격리에서
  `protean.worker.rpc-bridge` 를 `true` 로 두면 **차단**한다: `SecurityConfig` 의 deny 가 워커→호스트 호출을 모두
  403 으로 거부하고, 그 규칙을 열려면 워커가 이 앱의 필터 체인에 내밀 자격 증명이 필요한데 이 스킬에는 그 설계가
  없다. MCP OAuth 가 없으면 `SecurityConfig` 가 없고, bridge 자체 인증이 지킨다. `container` 격리에서는 이 키가
  아무 일도 하지 않으므로(protean 0.0.2 의 `ContainerWorkerIsolation` 에는 RPC bridge 가 없다) inert 라고
  **경고**한다.
- **이미지는 로컬에만 있는 protean 을 해소하지 못한다** — mavenLocal 경로 좌표(2 단계: `-SNAPSHOT` 이거나 Central
  확인에서 찾지 못한 것)를 배포 인프라 ≥ `container` 와 함께 고르면 **차단**한다. Dockerfile 은 빌드 단계 안에서
  의존성을 해소하는데 거기에는 `~/.m2` 가 없어 이미지 빌드가 실패하고 — 그와 함께 `docker compose up --build` 와
  CI 의 image job 도 실패한다. 인프라 `none` 이나 Maven Central 이 제공하는 좌표를 제시한다.
- **container 격리는 생성된 이미지 안에서 돌지 않는다** — `isolation.mode=container` 이면서 배포 인프라 ≥
  `container`: **경고**한다. protean 은 워커마다 `docker` CLI 로 컨테이너를 띄우는데, 이미지에는 CLI 도 데몬
  소켓도 없다(소켓을 마운트하면 앱이 호스트 root 와 같아진다). 이미지는 그대로 빌드되고 앱도 기동하지만 모듈
  배포가 실패한다. 이 조합은 호스트 경로(`./setup.sh`)에서만 동작한다 — 여기서도, README 에서도 그렇게 말한다.
  `worker` 격리는 이미지 안에서 문제없다: 워커가 같은 컨테이너 안의 JVM 이다(실측) — 단 MCP OAuth 면
  `application-worker.yml` 이 함께 있어야 한다(다음 규칙).
- **워커는 `SecurityConfig` 를 물려받지 않는다** — `worker` 나 `container` 격리에 `worker.runtime=embed`(기본값)
  이면 protean 은 워커를 자기 런처(`ProteanWorkerLauncher` → `@EnableAutoConfiguration`, 컴포넌트 스캔 없음)로
  `worker` 프로필로 띄운다 — `worker` 는 이 앱의 classpath 위에, `container` 는 펼친 bootJar 위에. MCP OAuth 면
  security starter 는 따라오고 `SecurityConfig` 는 따라오지 않아서, Boot 기본 체인이 protean 의 준비
  확인(`GET /__admin/health`)에 401 을 주고 **모든 모듈 배포가** 실패한다 — `worker` 는 `worker health timeout:
  port N`, `container` 는 `container worker spawn failed`. 앱은 기동하고 스모크도 모두 통과한다(둘 다 0.0.2 실측).
  `authorizer` capability 만으로는 해당하지 않는다: 그것이 가져오는 것은 필터 체인이 없는 `spring-security-core`
  뿐이다(실측: 그 파일 없이 워커 배포가 된다). MCP OAuth 면 `templates/application-worker.yml.template` 으로
  `src/main/resources/application-worker.yml` 을 쓴다 — `worker` 프로필에서만 security 자동설정을 끈다 — 그리고
  `ConfigMatchesSelectionTest` 의 그 테스트를 남긴다. 묻지 않는다. (그 파일로 두 모드 모두 실측: 배포가 `ACTIVE`
  까지 가고, 워커는 `/platform/**` 를 내지 않으며, 재기동 뒤 모듈이 돌아온다.)
- **워커 제어 호출은 서명한다** — `isolation.mode` 가 worker 나 container 이면 `protean.worker.admin-auth.enabled:
  true` 를 쓴다(`application.yml.template` 의 블록. 묻지 않고 단언한다). 워커는 모든 인터페이스에서 듣고 — 같은
  네트워크의 다른 컨테이너가 닿는다 — 그 `/__admin/deploy` 는 받은 것을 컴파일한다. 이 키를 켜면 protean 이 자기
  호출에 서명하고, 워커는 health 확인을 뺀 서명 없는 `/__admin` 호출에 모두 401 을 준다(실측).
  `application-worker.yml` 이 워커에서 Spring Security 를 뺀 뒤 워커를 지키는 것이 이것이다. worker/container
  격리에서 `false` 는 **차단**한다. in-process 에는 쓰지 않는다(워커가 없다).
- **auto-provision = SCOPE 모델 (worker/container 전용)** — `protean.worker.db.auto-provision=true` 는
  `isolation.mode` ∈ {worker, container} 를 요구한다. in-process 에서는 **차단**한다. `worker.db.dialect` ∈
  {mysql, postgresql, <custom id>} + admin 자격증명이 필요하다(MySQL 은 CREATE DATABASE/USER + GRANT, Postgres 는
  CREATE SCHEMA/ROLE). auto-provision 아래에서는 **배포되는 모든 모듈이 `scope` 를 선언해야** 하며, 그 scope 는
  알려진 ACTIVE scope 여야 한다 — `worker.db.scopes` 로 seed 하거나(비어 있으면 암묵적 `default`) scope admin
  API 로 만든다. scope 없는 모듈, 알 수 없거나 닫힌 scope, 또는 **in-process** 로 라우팅된 scoped 모듈은
  deploy/reconcile 단계에서 거부된다. "auto-provision 이 capacity=1 을 강제한다"는 동작을 스캐폴딩하지 말 것 —
  패킹은 scope 단위로 `worker.modules-per-worker`(기본 128)까지 이뤄진다. scope 정리는 운영자 주도다
  (detach/destroy). deprovision-on-undeploy 플래그는 없고, undeploy 는 절대 scope 를 tear down 하지 않는다.
  프로비저닝 DB(step 7 서브플로우)에 딸린 검사가 넷 있다:
  - **seed scope 이름** — `worker.db.scopes` 항목을 protean 방식으로 정규화했을 때(소문자화, `[a-z0-9_]` 밖의 문자는
    모두 `_`) `provision_admin.forbidden_scope_names` 의 이름(`all` + 벤더 목록. `{{ADMIN_USER}}` 를 채우고,
    `{{DB}}`(compose 데이터베이스)는 docker 프로비저닝 DB 일 때만 — 기존 서버에서는 "이미 있는 모든 이름"이 그것을
    덮고, `{{DB}}` 가 아예 다른 서버의 데이터베이스일 수도 있다)과 같으면 **차단**한다. protean 은 그 이름을 접두어 없이 DB/스키마 이름과 계정 이름으로 쓰고 그 계정의
    비밀번호를 재설정한다: admin 과 같은 이름의 scope 는 프로비저닝을 잠그고, `mysql` 이라는 scope 는 그 계정에
    grant 테이블을 내준다.
  - **JDBC 드라이버** — 벤더의 `driver_dep` 를 `build_deps` 에 더한다. protean 은 두 드라이버를 `optional` 로
    선언하므로 따라오지 않고, 없으면 admin 연결에 드라이버가 없다. embed 런타임의 워커도 같은 classpath 에서
    가져간다. custom dialect 는 좌표가 없다: 대신 `build.gradle.template` 의 주석 처리한 REQUIRED 줄을 쓰고(그
    GENERATOR), 사용자가 채우기 전에는 첫 배포가 실패한다고 **경고**한다 — 드라이버를 말하지 않는
    `admin DB credentials failed validation` 으로(실측, 로그에도 원인이 없다). `worker.runtime=sidecar` 면 드라이버가
    sidecar 아티팩트 안에 이미 있어야 하는데 이 스킬은 그것을 확인할 수 없다 — **경고**한다.
  - **container 격리 + docker DB** — `protean.worker.container.network={{NAME_KEBAB}}-db_default` 와
    `protean.worker.container.db-host=` DB 컨테이너 이름(`protean-{{NAME}}-mysql` / `protean-{{NAME}}-postgres`)을
    **강제**하고 그렇게 말한다. DB compose 파일은 포트를 `127.0.0.1` 에만 열고, Linux 에서 워커 컨테이너는 기본값
    `host.docker.internal` 로 루프백에 열린 포트에 닿지 못한다(Docker Engine 29 실측: 거부됨. 0.0.0.0 이나 브리지
    게이트웨이에 연 포트는 응답한다. Docker Desktop 에서는 이 차이가 보이지 않는다). 워커 컨테이너를 DB 의 compose
    네트워크에 넣으면 DB 컨테이너에 직접 닿고 포트를 LAN 에 열지 않아도 된다. 기존 서버에는 아무것도 강제하지
    않는다 — protean 은 `localhost` 만 바꿔 쓴다.
  - **배포 인프라 ≥ `container`** — 컨테이너로 띄운 앱에는 admin 연결을 넘겨 줘야 한다:
    `[OPTIONAL auto-provision]` 블록을 남긴다(step 9). 그러면 `.env` 에서 `WORKER_DB_ADMIN_URL` 과
    `WORKER_DB_ADMIN_PASSWORD` 가 필수가 된다. 이유를 말한다: `application.yml` 의 fallback URL 은 `localhost`
    다 — docker 프로비저닝 DB 는 거기서 듣기 때문이고, 기존 서버는 일부러다(7 단계: 그 host 와 port 는 커밋되는
    파일에 없다) — 그리고 컨테이너 안에서 그것은 컨테이너 자신이다. docker 프로비저닝 DB 라면 앱이 그 데이터베이스의 compose
    네트워크에도 붙는다(`[OPTIONAL provision-db network]`). `worker` 격리로 실측했다: 모듈이 배포됐고 재기동
    뒤에도 돌아왔다.
  - **열린 제어면** — auto-provision 인데 MCP OAuth = 아니오: 일반적인 열린 표면 경고에 더해 **경고**한다.
    `/platform/scopes` 와 `protean.scope_*` 툴은 포트에 닿는 누구에게나 응답하고,
    `worker.db.allow-destroy=true` 이면 거기에 scope 의 데이터베이스 삭제가 포함된다. 그 구성에서는
    `allow-destroy` 를 꺼 두기를 권한다.
- **jdbc module-store 는 벤더 적응형이다** — `protean.module-store.backend=jdbc` 는 DataSource 가 필요하다.
  store DDL 은 이제 `ModuleStoreDialect` SPI 로 벤더 적응형이다(내장 **h2 / mysql / postgresql**. DB product
  name 으로 자동 감지되거나 `protean.module-store.dialect` 로 강제). 따라서 H2/MySQL/PostgreSQL 은 그대로 동작하고,
  잘못된(VARCHAR 로 절단하는) dialect 는 startup self-check 가 거부한다. 다른 벤더(예: Oracle)라면 사용자가
  `ModuleStoreDialect` 빈을 등록한다. (더 이상 H2 전용이 아니다 — CLOB 제약은 protean 에서 수정됐다.)
  store 의 DataSource(step 7 서브플로우)에 딸린 검사가 넷 있다:
  - **DataSource 가 있을 것** — 데이터 접근도 store DataSource 도 없이 `backend=jdbc` 면 **차단**하고
    사용자를 서브플로우로 돌려보낸다.
  - **직접 입력한 `other` 벤더에는 dialect 가 있을 것** — `module_store_dialect` 가 켜져 있어야 한다. 아니면
    앱이 기동을 거부한다(protean 의 감지는 엄격하다: 모르는 product name 은 H2 DDL 로 추측하지 않고 즉시 실패한다).
  - **docker 데이터베이스 둘은 한 인스턴스다** — docker store DataSource + docker 프로비저닝 DB: 두 벤더가
    같지 않으면 **차단**한다. 같으면 compose 파일을 **하나만**(프로비저닝 DB 의 것) 쓰고 `spring.datasource` 를
    그 compose 데이터베이스 `{{DB}}` / `{{PW}}` 로 향하게 한 뒤 그렇게 말한다. MySQL 로 실측했다: store 테이블과
    scope 데이터베이스가 그 인스턴스에 나란히 있다.
  - **직접 입력한 `other` 벤더 + 인프라 ≥ `container + CI`** — **경고**한다: `ci.yml` 의 `image` job 은 mysql /
    postgresql 에만 데이터베이스 컨테이너를 띄우는데, jdbc store 에서는 데이터베이스 없이 앱이 기동하지
    않는다 — 사용자가 자기 벤더용 데이터베이스 단계를 넣기 전까지 그 job 은 실패한다.
- **타입** — 타이핑된 숫자/duration 값이 파싱되는지. 이름이 적절히 `[a-z0-9_.-]` 에 맞는지.
- **패키지 유효** — `{{PKG}}` 가 적법한 Java 패키지인지: 점으로 구분된 `[a-z_][a-z0-9_]*` 세그먼트이고, 어떤
  세그먼트도 Java 예약어가 아닐 것.
- **모듈 대면 의존성 충족** — 선택된 모든 `module_classpath` 엔트리의 `requires` 가 만족되는지. `mybatis` 는
  `data_access` capability 가 필요하다(MyBatis 는 호스트 DataSource 에 바인딩된다) — 없으면 **차단**. 또한
  모듈 대면 의존성이 `implementation` 이 아닌 다른 것으로 쓰이려 하면 경고한다: `compileOnly` 는
  `java.class.path` 에 오르지 않으므로, 모듈이 startup 이 아니라 첫 배포에서 컴파일에 실패한다.
  **`requires` 는 반대 방향으로도 흐른다**: capability 가 `module_classpath` 엔트리를 지목할 수 있고, 그러면 그
  엔트리는 **묻지 말고 강제**한다. `interface_spec_validator` 가 `swagger_annotations` 를 요구하는 이유는 생성기가
  자기가 쓰는 모든 DTO·컨트롤러에 `@Schema`/`@Operation` 을 무조건 넣고, 승진 게이트 ② 규칙이 그것이 없는 필드를
  거부하기 때문이다 — 그 jar 가 없으면 `amoeba.define_interface` 로 배포되는 모든 모듈이 첫 배포에서 컴파일에
  실패한다. 이 해소는 step 7 이 `module_classpath` 를 묻기 **전에** 끝내고(7 단계 group 순회의 맨 마지막이며 step 5 질문이 아니다), 해당 엔트리는 선택지가 아니라
  강제되었음을 알린다.
- **애노테이션과 그것을 요구하는 규칙** — **경고** 2건(절대 차단 아님. 규칙이 무엇을 검사할지는 작성자만 안다):
  - `code_rule` 을 선택하고 `swagger_annotations` 를 **선택하지 않은** 경우 — 그 규칙이 결국
    `@Operation`/`@Schema` 를 요구하게 되면, 아무것도 만족시킬 수 없는 규칙이 된다: 그 애노테이션을 담은 모듈
    소스는 jar 없이는 애초에 컴파일되지 않으므로, 배포가 규칙이 아니라 컴파일 게이트에서 실패한다. 그 사실을
    알리고 jar 를 제안한다.
  - `swagger_annotations` 를 선택하고 `code_rule` 을 **선택하지 않은** 경우 — 애노테이션이 장식으로 남는다.
    아무것도 그것을 요구하지 않는다. 기본으로 제공되는 규칙은 `ForbiddenApiRule`(금지 호출 4개, 문서화에 대해서는
    아무 말도 하지 않음)뿐이기 때문이다. 문서화된 인터페이스를 보장하는 것이 목적이었다면 `CodeRule` 이 함께
    와야 한다. **단** `interface_spec_validator` 를 고르고 승진 게이트 ② 가 켜져 있으면(`protean.gate.review-enabled`,
    기본값) 이 경고를 내지 않는다: 그 `InterfaceContractRule` 이 바로 그런 규칙이라 `@Operation` 없는 request
    mapping 을 배포에서 거부한다(실측 `… is a request mapping without @io.swagger.v3.oas.annotations.Operation`).

  둘 다 켰을 때도 그 조합이 사주는 것을 과장하지 말 것: 바이트코드 규칙은 애노테이션의 **존재**를 요구할 수
  있지만, 그 설명 텍스트가 다른 데 게시된 문서와 일치하는지는 대조하지 않는다.
- **authorizer 는 인증을 필요로 한다** — `authorizer` capability 를 선택했는데 호출자를 인증하는 것이 아무것도
  없으면(`mcp.authorization.resource` 없음 ⇒ `SecurityConfig` 없음, security starter 없음, `issuer-uri` 없음,
  `aud` 검증 없음)
  **경고**한다: 모든 호출자가 `caller == null` 로 도착하므로 프래그먼트의 `DEPLOY`/`UPDATE`/`DELETE`/`APPROVE`
  분기가 전부 거부하고, MCP 로는 모듈을 배포할 수 없다 — `[PERMISSION_DENIED] authentication with an mcp.* scope
  is required for DEPLOY`(실측). 반면 `/platform/**` 의 REST 관리 API 는 아무것도 검사하지 않는다. README 가 둘 다
  말하고(네 번째 경고문) 로컬 데모가 쓸 REST 배포 명령을 보여 준다. 탈출구는 하나만 제시한다 — 인증을 붙인다
  (`mcp.authorization.resource` 를 설정하면 issuer 프롬프트가 강제된다). `authorize()` 를 `Decision.allow()` 로
  완화하자고 제시하지 **않는다**: README 경고문, 프래그먼트 머리말, 동반 테스트가 모두 「전부 거부」 정책을
  설명하므로, 완화하면 그 셋이 샘플의 실제 동작과 반대로 말하게 된다 — 로컬 데모에는 이미 REST 배포가 있다.
  차단이 아니라 경고다: "전부 거부"는 로컬 샘플에서 정당한 안전 기본값이다.
- **모듈을 배포할 길이 있다** — protean 은 모듈을 MCP(`/platform/mcp`)나 REST 관리 API(`POST /platform/modules`)로
  받는다. `protean.admin.enabled=false` 는 두 번째를 없앤다: `/platform/modules`, `/platform/config`,
  `/platform/traces`, `/platform/shared-libs`, `/platform/scopes` 가 404 이고 `/platform/mcp` · `/platform/runtimes`
  는 남는다(실측). 첫 번째는 `protean.mcp.enabled=false` 일 때, MCP OAuth 없이 `authorizer` capability 를 골랐을
  때(앞 규칙), `protean.gate.signature.required=true` 일 때 쓸 수 없다 — protean 0.0.2 의 MCP 배포에는 서명 필드가
  없어 MCP 배포는 모두 `[GATE_FAILED] promotion gate signature failed: signature missing (signerKeyId/signature
  required)` 로 답하고, 최상위에 `signerKeyId` · `signature` 를 실은 REST 본문은 `ACTIVE` 에 이른다(실측). 그 셋 중
  하나가 `protean.admin.enabled=false` 와 함께면 **차단**한다: 모듈을 배포할 수단이 없다. 그 밖에는 **경고**하고,
  README 가 그에 맞춰 무엇을 하는지 말한다:
  - `protean.mcp.enabled=false` — REST 관리 API 가 유일한 입구이고 아무것도 인증하지 않는다(MCP OAuth 는 MCP 가
    있어야 한다). README 는 다섯 번째 경고문과 REST 배포를 쓴다.
  - MCP 를 켠 채 `protean.gate.signature.required=true` — 모듈은 REST 로만, 서명해서 들어간다. README 는 MCP 배포
    대신 서명 절차를 싣는다. MCP 에 서명 필드가 없는 것은 protean 이 고칠 일이다.
  - `protean.admin.enabled=false` — MCP 가 유일한 관리 수단이다(`protean.list_modules` / `protean.get_module` /
    `protean.uninstall_module`). README 의 REST 상태 · scope 명령은 MCP 호출로 바뀐다.
  - `protean.gate.approval.required=true` — gate 를 통과한 배포는 `PENDING_APPROVAL` 에 머물고 승인 전에는 아무것도
    서빙하지 않는다. 승인은 MCP `protean.approve_module {"id","approver"}` 또는 REST
    `POST /platform/modules/{id}/approve?approver=`(`approver` 는 필수 — 없으면 400). 대기 중인 모듈은
    `protean.list_modules` 와 `GET /platform/modules` 에 나오지 않고 `protean.get_module` 과
    `GET /platform/modules/{id}` 에만 보인다(실측). 첫 설치만 기다린다: 승인된 모듈의 갱신
    (`PUT /platform/modules/{id}`)은 곧바로 `ACTIVE` 다(실측). README 는 승인 단계를 더한다.
- **인증은 있는데 authorizer 가 없다** — MCP OAuth 를 켰는데(`mcp.authorization.resource` 설정) `authorizer`
  capability 를 **고르지 않았으면** **경고**한다: `SecurityConfig` 는 `mcp.read` / `mcp.write` / `mcp.admin` 중
  하나만 있는 토큰이면 `/platform/mcp` 로 들여보내고, protean 의 기본 authorizer 는 모든 동작을 허용한다 — 그래서
  읽기 전용 토큰이 MCP 로 모듈을 배포·변경·삭제할 수 있다(실측: `mcp.read` 만 가진 토큰으로 모듈이 `ACTIVE` 까지
  배포됐다). (관리 REST 쓰기는 authorizer 와 상관없이 `SecurityConfig` 가 `mcp.admin` 을 요구한다. MCP 전송만
  authorizer 에 기댄다.) `authorizer` 추가를 권한다. 차단이 아니라 경고다: 토큰을 가진 사람이 모두 믿을
  만한 샘플이라면 없이 갈 수 있다. 그때 README 는 그 사실을 적는다 — 두 번째 경고문과 Security 절의 「no
  `ModuleActionAuthorizer` was generated」 문단을 쓴다.
- **서버 쪽 read-only 층이 없는 쿼리 도구** — `db_query_tools` 를 골랐고 4 단계 vendor 가 `h2` 또는 `other`(SQL
  Server, Oracle …)이면 **경고**한다: SQL Server 와 H2 에는 read-only 트랜잭션이 없고, Oracle 의 `PRAGMA
  AUTONOMOUS_TRANSACTION` 함수는 스스로 커밋하므로 DB 계정이 유일한 경계다. `DB_QUERY_URL` · `DB_QUERY_USER` ·
  `DB_QUERY_PASSWORD`(SELECT 만 가진 계정)를 안내한다. vendor 와 무관하게 DB 에 인증 서버 테이블이 함께 있으면
  같은 말을 한다. 차단이 아니라 경고다.

짧은 **검증 리포트**(OK / 경고 / 차단)를 **한국어로** 낸다 — 단, 문제를 일으킨 키·값·클래스명·파일 경로는
원문 그대로 인용해 사용자가 조치할 수 있게 한다. 차단 오류가 있으면 생성하지 말고 돌아가 수정을 요청한다. 그다음
`build_deps` 와 `fragment` 를 수집하고, DB 서브플로우를 해소하고, **최종 확정 구성을 echo** 한다(옵션 집합 +
강제된 동반 옵션 + 의존성 + 쓰일 파일들) — 키·값·경로의 원문 목록을 한국어 서술이 감싸는 형태로.

### 9. 생성 (Generate)

`{{NAME}}`, `{{PKG}}`(step 1 에서 입력받은 패키지), `{{PKG_PATH}}`(=`{{PKG}}` 의 `.`→`/`),
`{{PORT}}`(step 1 에서 입력받은 포트), `{{COORD}}`, `{{VERSION}}`, 그리고 DB 토큰 `{{DB}}`/`{{PW}}` 를
치환한다. `worker.db.auto-provision` 이고 docker DB 면 `{{ADMIN_USER}}` / `{{ADMIN_PW}}`(=
`protean.worker.db.admin-username` 과 생성한 일회용 admin 비밀번호)도 치환한다 — init SQL 이 이 토큰을 따옴표로
감싸므로, 채우지 않으면 에러 없이 이름이 글자 그대로 `{{ADMIN_USER}}` 인 계정이 만들어진다. 그 docker DB 도
`{{DB}}` / `{{PW}}` 를 쓴다: 데이터 접근 때와 똑같이 compose 파일을 채운다.
`{{COORD_GROUP}}` 은 `{{COORD}}` 의 group 부분(`org.htcom`)이고 `build.gradle` 이 `mavenLocal` 을 좁히는 데 쓴다.

**★ `{{COORD}}` 는 버전을 뺀 `group:artifact` 다.** step 2 는 버전이 포함된 *좌표*(`org.htcom:protean:0.0.2`)를
물으므로 둘은 같은 문자열이 아니고, 치환 전에 쪼개야 한다 — `{{COORD}}` = `org.htcom:protean`,
`{{VERSION}}` = `0.0.2`. 합치는 것은 템플릿이 직접 한다: `build.gradle.template` 은 `'{{COORD}}:{{VERSION}}'` 을
쓰고, `setup.sh.template` 은 mavenLocal pom 을 찾기 위해 `${COORD%%:*}` / `${COORD##*:}` 로 다시 쪼갠다. 세 조각
좌표를 그대로 치환하면 `build.gradle` 에는 `org.htcom:protean:0.0.2:0.0.2` 이, `setup.sh` 에는 깨진 mavenLocal
경로가 남는다.

**★ 사용자가 입력하지 않지만 생성기가 채워야 하는 플레이스홀더** — 각각 템플릿이 분기하는 값이고, 안 채우면
조용히 "false" 로 읽힌다: `{{NAME_KEBAB}}`, `{{IS_SNAPSHOT}}`, `{{HAS_DB_DOCKER}}`,
`{{HAS_DB_EXTERNAL}}`(연결 방식이 `existing`/`other` 인 데이터 접근, 또는 jdbc module-store 만 받치는 DataSource —
step 7 의 프로비저닝 DB 는 아니다(아래 `{{DB_VENDOR}}`). `setup.sh` 의 외부 DB 프리플라이트,
`deploy.yml` 의 `DB_EXTERNAL`, `[existing server]` 메모를 켜는 값), `{{PROVISION_DB_EXTERNAL}}`(step 7 의 프로비저닝
DB 가 mysql / postgresql dialect 의 기존 서버인 경우 — custom 은 아니다, 그 fallback 은 입력한 URL 이다),
`{{ISOLATION}}`, `{{WORKER_RUNTIME}}`, `{{SIDECAR_*}}`, `{{OAUTH}}`, `{{REPO_URL}}`, 그리고 생성되는
infra 가 선택을 따르게 하는 셋:
- `{{DB_VENDOR}}` — `mysql` | `postgresql` | `h2` | `other` | `none`: 앱의 `spring.datasource` 의 vendor 다 —
  step 4 의 것이거나, jdbc module-store 만 DataSource 를 가질 때는 store DB 서브플로우의 것. `none` =
  `spring.datasource` 없음. 템플릿이 `DB_*` 를 두고 "데이터 접근"이라고 말하는 곳에서는 store DataSource 도 센다.
  `ci.yml` 과 `deploy.yml` 이 실행 시점에 이 값으로 분기한다. step 7 의 프로비저닝 DB 는 여기에 **들지 않는다**:
  앱에 그 DB 용 `spring.datasource` 가 없으므로 그것만으로는 `{{DB_VENDOR}}` 는 `none`, `{{DB_PORT_DEFAULT}}` 는
  공백, `{{HAS_DB_EXTERNAL}}` 는 `false` 그대로다(그 프리플라이트는 `DB_PASSWORD` 를 보는데 이 경로에는 없다 —
  admin 비밀번호는 `{{SECRET_ENVS}}` 가 맡는다).
- `{{DB_PORT_DEFAULT}}` — `db-vendors.yaml` 의 vendor `default_port`(`3306` / `5432`). `h2` · `other` · `none` 이면
  공백. 모든 곳의 `DB_PORT` fallback 이므로 PostgreSQL 프로젝트가 3306 을 넘겨받지 않는다.
- `{{DB_COMPOSE_FILE}}` — `setup.sh` 의 호스트 실행 경로에서 DB **만** 담은 compose 파일: 6 단계 `none` 이면
  `docker-compose.yml`, `container` 이상이면 `docker-compose.db.yml`. docker DB 가 없으면 공백.

엔진:

- **줄바꿈** — 생성하는 모든 텍스트 파일은 템플릿의 checkout 이 어떻든 **LF** 로 쓴다. `core.autocrlf` 가 켜진
  Windows checkout 은 템플릿을 CRLF 로 건네준다. 바이트 그대로 복사하면 `setup.sh` 와 `gradlew` 가
  `#!/usr/bin/env bash\r` 로 시작해 Linux 에서 `bad interpreter` 로 실패하고, `.gitattributes` 는 `container`
  수준부터만 나간다. 예외는 `gradlew.bat` 하나다: Gradle 의 `wrapper` 태스크가 CRLF 로 쓰고, `cmd.exe` 가 그것을
  원하며, `.gitattributes` 도 CRLF 로 고정한다 — Gradle 이 쓴 그대로 둔다.
- **`GENERATOR:` 주석과 표식은 프로젝트에 남기지 않는다** — 템플릿에서 생성기에게 하는 말(`GENERATOR: …`,
  `[OPTIONAL …]`, `[… ONLY]`, `<<…>>`)은 지시다: 따른 뒤 그 주석을 지운다. 그래야 생성된 파일이 스킬 파일이나
  사용자가 본 적 없는 선택지를 거론하지 않는다.
  "주석을 지운다"의 경우별 뜻: 혼자 서 있는 주석 → 주석 전체. 독자용 주석 앞이나 실행 시점에 분기하는 코드
  (`setup.sh`, `ci.yml`, `.gitignore`) 앞에 붙은 태그 → 태그와 생성기에게 하는 문장만 지우고 나머지는 둔다
  (`ci.yml` 의 "nothing in this file is pruned by hand" 는 그 파일의 step 얘기이지 그 주석 얘기가 아니다).
  템플릿 첫 주석을 여는 대괄호 태그(`[ALWAYS GENERATED]`, `[COMMON SUPPORT]`, `[CAPABILITY: …]`,
  `[worker.db.auto-provision + …]`)는 파일이 어디에 · 언제 나가는지 말하는 문장과 함께 지운다. 그리고 스킬
  파일(`db-vendors.yaml`, `protean-options.yaml`, `*.template` 이름)을 인용하는 독자용 주석은 요지는 남기고
  인용만 뺀다: 그 값을 실제로 담은 생성 파일(`application.yml`, `docker-compose.yml`)을 대신 가리킨다. 머리말의
  스킬 이름(`setup.sh` 의 "Generated by nz-amoeba-make")은 인용이 아니라 출처 표시다 — 남긴다.
- **`application.yml`** — `templates/application.yml.template`(최소 베이스)에서 시작해, **설정된 모든
  `protean.*` 키**를 `protean:` 아래에 묶어 주입하고, 선택한 벤더의 `spring.datasource` 블록을 더한다(데이터
  접근 또는 jdbc module-store).
  `protean.*` 가 **아닌** `requires_when` 의 `needs` 키는 자기 최상위 블록으로 들어가며 절대 `protean:` 아래로
  가지 않는다 — 예: `spring.security.oauth2.resourceserver.jwt.issuer-uri` 는 `spring.security` 아래에 놓인다.
  **capability 의 `options:` 도 같은 규칙을 따른다**: `interface_spec_validator` 의 키는 `amoeba.skeleton.*` /
  `amoeba.interface.*` 이므로 최상위 `amoeba:` 블록을 이룬다. `protean:` 아래에 넣으면 아무것도 바인딩되지
  않는다 — `@Value`/`@ConfigurationProperties` 조회가 조용히 기본값만 보게 되고, 앱은 멀쩡해 보이는 상태로
  기동한다.
  issuer 는 `${OAUTH_ISSUER_URI}` 로 **fallback 없이** 쓴다(값이 없으면 기동이 중단돼야 한다). 반면 *광고되는*
  placeholder 는 모두 fallback 을 유지한다.
  **★ `spring.datasource.password` 는 연결 방식에 따라 달라지며, 틀리면 살아 있는 자격증명을 커밋한다.**
  docker ⇒ `${DB_PASSWORD:{{PW}}}`(스킬이 생성해 compose 파일에도 쓴 값 — 구조상 일회용이고 둘이 일치해야
  한다). **existing / other ⇒ fallback 없는 `${DB_PASSWORD}`** — 이 경로의 비밀번호는 이미 존재하는 서버의
  것이다(step 4 는 그 값을 묻지도 않는다). `prototype/nz_trilo` 는 `password: "${DB_PASSWORD:<typed-password>}"` 로
  생성됐고 `prototype/nz_ammon` 은 — 같은 스킬, 같은 `existing` 갈래인데 — `${DB_PASSWORD}` 를 받았다. 한
  규정에서 두 결과가 나온 것이고, `db-vendors.yaml` 의 주석이 그 틈을 막는다. (실제로 유출된 것은 없다:
  nz_trilo 는 git 저장소가 아니고, 추적되는 nz_ammon 은 안전한 형태를 갖고 있다. 문제는 어느 형태가
  나오는지가 판단에 맡겨져 있었다는 점이다.)
  ⚠ 그리고 여기서의 fallback 없음을 OAUTH_ISSUER_URI 의 보장처럼 말하지 말 것: `spring.datasource.*` 는
  `@ConfigurationProperties` Binder 가 바인딩하는데 미해결 `${...}` 를 리터럴 문자열로 남기고 Hikari 는 게으르게
  접속하므로, `DB_PASSWORD` 가 없으면 앱은 멀쩡히 기동하고 **첫 쿼리에서** 실패한다. 이 키를 쓰는 자리마다
  그 사실을 함께 적는다 — jdbc module-store 는 예외다. 풀이 기동 시 열리므로 `DB_*` 가 틀리거나 없으면 앱이
  `Failed to obtain JDBC Connection` 으로 멈춘다(실측).
  광고되는 값에 host 나 port 를 하드코딩하지 말 것:
  `mcp.authorization.resource` 는 `http://${SERVER_HOST:localhost}:${SERVER_PORT:{{PORT}}}/platform/mcp` 로 쓰고,
  템플릿의 `server.port: ${SERVER_PORT:{{PORT}}}` 를 유지해 바인드 포트와 광고 포트가 어긋나지 않게 한다
  (`SERVER_PORT` 는 Spring 이 `server.port` 로 relaxed-binding 하는 정확한 이름이다 — 템플릿 주석 참조).
  설정되지 않은 키는 생략한다(라이브러리 기본값) — 가장 관련 있는 것들은 주석 처리된 편집 지점으로 남겨도 좋다.
- **`build.gradle`** — 템플릿에서: 항상 `org.htcom:protean:<ver>` + `spring-boot-starter-web`. 여기에 수집된
  `build_deps` 를 각각 더한다(예: jdbc + 벤더 드라이버, strict-schema 용 networknt, OAuth 용 security).
  `module_classpath` 의존성은 템플릿의 **별도 `[module-facing host classpath]` 블록**에 유지하고, 호스트 앱의
  목록에 섞지 말 것 — 읽는 사람이 "이 앱이 쓰는 것"과 "배포된 모듈이 import 하는 것"을 구별할 수 있어야 한다.
  `rest_mvc` 말고 고른 엔트리가 없으면 블록 머리말은 두고, 이 선택은 위의 `spring-boot-starter-web` 말고 더하는
  것이 없다는 한 줄로 끝낸다.
  모듈 대면 의존성은 전부 `implementation` 으로 쓴다(`compileOnly` 는 절대 안 된다 — `java.class.path` 에
  오르지 않는다).
  `isolation.mode=container` **이면서 `worker.runtime=embed`** 일 때는
  `tasks.named('bootJar') { archiveClassifier = 'boot' }` 의 주석을 해제한다(container 트랙이
  `build/libs/*-boot.jar` 를 그 리터럴 접미사로 자동 탐지한다). `runtime=sidecar` 면 bootJar 를 쓰지 않는다 —
  사용자가 flat `-worker` sidecar jar 를 직접 빌드하는 경우에만 shadow 플러그인을 대신 추가한다.
- **공통 지원 패키지 (항상)** — `templates/support/` 의 main 템플릿 5개를 클래스명을 유지한 채
  `src/main/java/{{PKG_PATH}}/support/` 로 복사한다. 이들은 capability 로 게이팅되지 **않는다**: 모든 샘플이
  받으며 네 동작 전부 비어 있거나 패스스루다. 나중에 공통 처리를 넣을 때 배선 작업이 아니라 한 파일 편집으로
  끝나게 하기 위한 것이다. 그 테스트 `SupportWiringTest.java.template` 은 `src/test/java/{{PKG_PATH}}/support/`
  로 이름 그대로 나간다 — 필터가 요청을 바꾸지 않고 넘기며 protean 의 추적 필터와 Spring Security 사이에 있는지,
  인터셉터가 protean 이 모듈 라우트를 등록하는 방식(런타임 `registerMapping`)으로 붙인 라우트에도 걸리는지,
  `@EnableWebMvc` 가 없는지, `BaseMapper`/`BaseService` 에 추상 메서드 · 가변 static 이 없는지를 본다. 나중에
  hook 을 채우면 새 동작의 테스트도 여기에 넣는다.
  - `BaseService`(abstract, 빈)와 `BaseMapper`(interface, 빈) — 배포된 모듈의 service 와 Mapper 가 상속하는
    상위 타입. 이들은 **호스트 앱**에 있어야 한다: 모듈은 소스로 배포되고 `RuntimeCompiler` 가
    `java.class.path` 를 상속하므로, 모듈이 이름을 부른 상위 타입은 거기서 해소돼야 한다. 모듈 소스에서 이들을
    상속하라고 사용자에게 알리고 — `worker.runtime=sidecar` 아래에서는 8 단계 「sidecar 워커는 이 앱을 보지
    않는다」가 말하는 것을 전한다.
  - `CommonFilter`(`OncePerRequestFilter`, `@Order(HIGHEST_PRECEDENCE + 20)`) — protean 의
    `CorrelationIdFilter`/`RequestTraceFilter` 뒤, Spring Security **앞**에 자리한다. 그래서 security 가 거절하는
    요청까지 포함해 모든 요청을 보지만 Principal 은 없다.
  - `CommonInterceptor`(`HandlerInterceptor`) + `WebSupportConfig`(그것을 등록하는 `WebMvcConfigurer`) — MVC
    계층의 상대편이다: 인증 후에 돌아 Principal 과 매칭된 핸들러를 보며, **배포된 모듈 라우트에 닿는다**.
    `DynamicEndpointRegistrar` 가 그것들을 호스트의 `RequestMappingHandlerMapping` 빈에 등록하기 때문이다.
    protean 은 `WebMvcConfigurer` 를 제공하지 않으므로 충돌할 것이 없다 — 그리고 `@EnableWebMvc` 는 절대 추가하지
    말 것. Boot 의 MVC 자동설정을 꺼버린다.
  - `<<fragment-checks>>` 에 `Class.forName("{{PKG}}.support.BaseService")` 한 줄을 추가한다.
- **fragment** — 선택된 `templates/fragments/*.template` 를 각각 `src/main/java/{{PKG_PATH}}/` 로 복사하고,
  실제 클래스명으로 이름을 바꾸고 — capability 에 `name_input` 이 있으면 입력받은 이름, 없으면 하는 일에 맞춰
  직접 정한 이름(`McpScopeAuthorizer`), `Example*` 은 안 된다 — 이름들을 치환한다. **`test_fragment`** 를 가진 키는 그 파일을
  `src/test/java/{{PKG_PATH}}/` 로도 내보낸다 — 단 **클래스명은 그대로 둔다**(main fragment 와 반대다).
  프로젝트별 정책이 아니라 구조적 보증을 단정하는 테스트라 이름을 바꿀 근거가 없다. 현재는
  `protean.mcp.authorization.resource` → `ResourceServerOnlyTest` 하나이며, 이 앱이 **토큰을 검증만 하고 발급하지
  않는다**는 것을 못박는다 — 앱이 *갖고 있지 않은 것*에 있는 보증이라 main 소스를 아무리 읽어도 확인할 수 없다.
  관리 REST 쓰기가 모두 `mcp.admin` 을 요구한다는 것(그 경로는 authorizer 를 거치지 않는다)도 못박는다. 이것에
  `spring-security-test` 가 필요해서 그 키의 `build_deps` 에 들어 있다.
- **동반 테스트(companion test)** — 단일 fragment 의 레코드는 모두 **`companion_test`** 도 가진다. 그 fragment 의
  단위 테스트 `templates/fragments/<Fragment>Test.java.template` 을 `src/test/java/{{PKG_PATH}}/` 로 내보내되,
  `test_fragment` 와 반대로 **fragment 와 함께 rename** 한다 — `ExampleAuthorizer` 가 `ScopePolicy` 가 되면 테스트는
  `ScopePolicyTest`(클래스 · 파일)가 되고 그 안의 `ExampleAuthorizer` 도 모두 `ScopePolicy` 가 된다. 내보낸
  fragment 마다 테스트 하나(DbDialect 는 레코드 둘이 가리켜도 하나). 테스트는 일부러 벤더 · 이름에 중립적으로
  썼지만, **fragment 의 동작을 바꾸면 같은 단계에서 그 테스트도 바꾼다** — 각 템플릿 머리말이 어느 행인지 적는다:
  - 사용자가 다른 `authorizer` 정책을 요청했다(일부 동작을 `Decision.allow()` — 8 단계는 이를 제시하지 않는다)
    → authorizer 테스트 `callers()` 의 그 행을 바꾸고(DEBUG · 미인증 행은 그것까지 열지 않았다면 그대로 둔다),
    정책이 그 동작을 거부한다고 말하는 README 문장을 모두 고쳐 쓴다.
  - `authorizer` 에 `protean.mcp.debug.enabled=true` → fragment 와 그 테스트의 `DEBUG` GENERATOR 메모를 따른다:
    DEBUG 가 `mcp.admin` 에 열린다. 플래그가 꺼져 있으면 protean 이 authorizer 에 묻기 전에 `debug.*` 를 스스로
    거부하므로(실측), 거부하는 분기는 플래그가 켜졌을 때만 닿는다 — 디버그 도구가 모두 거부되고, 메시지는 꺼지지
    않은 플래그를 말한다.
  - `custom_mcp_tool` 을 읽기 전용으로 만들었다(그 `GENERATOR:` 메모) → 테스트는 `READ` 와 read-only hint 를
    기대한다. `call()` 을 달리 만들었다면 echo 테스트를 고쳐 쓰고 계약 테스트는 남긴다.
  - `builtin_tool_override` 가 다른 도구를 감싼다 → 테스트의 `TARGET` 을 같은 문자열로.
  - `code_rule` / `db_dialect` / `module_store_dialect` 를 예시 이상으로 바꿨다 → 머리말이 가리키는 행을 고치고,
    안전 검사(detach 는 데이터를 남긴다, create 는 아무것도 지우지 않는다, descriptor 텍스트는 길이 제한 없음)는
    지우지 않는다.
- **`emit` 지시** — `emit` 을 가진 키·capability 는 라이브러리 기본값이 비어 있어도 반드시 써야 하는 설정을
  지정한다. `secured_mcp` 는 `authorization-servers: ["${OAUTH_ISSUER_URI}"]`,
  `scopes-supported: [mcp.read, mcp.write, mcp.admin]`, `bearer-methods-supported: [header]` 를 요구한다.
  `SecurityConfig` 가 정확히 그 세 스코프 이름으로 게이팅하므로, 광고하지 않으면 클라이언트가 무엇을 요청해야
  할지 알 수 없는 디스커버리 문서를 내보내게 된다. 이 둘을 빠뜨리면 `ResourceServerOnlyTest` 가 실패한다.
  **`authorization-servers` 가 빠진 것은 어떤 테스트도 잡지 못한다** — 그 테스트는 값을 직접 주입한다 — 하지만
  그 줄이 없으면 디스커버리 문서에 `authorization_servers` 자체가 없고(실측), 클라이언트가 토큰을 어디서 받는지
  찾지 못하며, 그 값을 issuer 와 비교하는 생성 CI/deploy 스모크 단계가 실패한다.
- **fragment bundle** — `fragment_bundle` 을 가진 capability 는 `templates/fragments/<dir>/` 전체를 한 번에
  내보낸다. 규칙 4개, 각각 단일 fragment 의 정반대다:
  - 각 멤버는 자기 `to:` 에 따라 `src/<main|test>/java/{{PKG_PATH}}/<sub-package>/` 로 간다.
    `{{PKG_PATH}}/` 에 **평평하게** 두지 않는다.
  - **클래스명을 바꾸지 말 것.** 멤버끼리 이름과 import 로 서로를 참조하므로, 이름을 바꾸면 번들이 깨진다.
    `rename: false` 가 그것을 명시한다.
  - `{{PKG}}` 를 `package` 줄과 멤버 간 import(`{{PKG}}.<sub>.X`) 양쪽에서 치환한다.
  - `when:` 이 충족되지 않은 멤버는 **건너뛰고, 나머지는 그대로 내보낸다** — 번들이 통째로 빠지는 대신
    의존성 없는 코어로 축소된다.

  번들마다 `<<fragment-checks>>` 에 `Class.forName` 한 줄을 추가하고(대표 클래스. 예:
  `{{PKG}}.interfacedef.InterfaceSpecValidator`), 번들의 테스트 멤버가 `ConfigMatchesSelectionTest` 와 함께
  `./gradlew test` 로 돌아간다는 점을 기억한다.
- **DB 인프라** — DB docker 경로: `templates/db/*` 에서 `docker-compose.yml`. 그 `init/*.sql` 은 DataSource 의
  **용도**에 따라 다르다: **데이터 접근**용 DataSource 는 `init/01-schema.sql`(`items` 테이블)을 받고,
  **jdbc module-store** 만 받치는 DataSource 는 받지 않는다(Protean 이 자체 store 테이블을 만든다) — items init 을
  생략한다. H2 데이터 접근: `schema.sql`. existing/other: 없음.
  **프로비저닝 DB**(step 7, docker)는 같은 벤더 compose 템플릿과 아래의 같은 파일 이름 규칙을 쓰고, 그 `init/` 에는
  `00-provision-admin.sql` 만 둔다. 기존 프로비저닝 서버는 compose 도 `init/` 도 없이 `db/provision-admin.sql`
  을 받는다(아래 프로비저닝 admin 항목).
  ⚠ **그 파일 이름은 6 단계가 `none` 일 때만이다.** `container` 이상에서는 `docker-compose.yml` 이 앱의
  파일이므로, 같은 `templates/db/*` compose(와 그 `init/`)를 **`docker-compose.db.yml`** 로 쓴다 — `setup.sh` 가
  호스트 실행 경로에서 띄우는 파일이다(`{{DB_COMPOSE_FILE}}`). 오버레이는 그 역할을 할 수 없다: `app` 서비스를
  덧씌우는 파일이고, 둘을 함께 읽으면 기본 파일의 `:?` 가드가 걸리며, 계정이 `application.yml` 의 docker
  fallback 이 아니라 `.env` 에서 온다. **컨테이너** 경로용으로는
  `templates/infra/docker-compose.local-db.<vendor>.yml.template` 로 `docker-compose.local-db.yml` 도 쓴다.
  그 오버레이는 `init/` 마운트를 갖지 않는다(디렉터리 바인드가 엔트리포인트를 깨뜨리는 이유는 그 파일의
  주석에 있다) — seed SQL 이 필요하면 파일 하나를 직접 마운트한다. 둘은 같은 호스트 포트를 쓰므로 README 에
  둘 중 하나만 띄운다고 적는다.
  **docker 프로비저닝 DB 가 있으면 오버레이를 쓰지 않는다.** `docker-compose.db.yml` 만 쓰고, 오버레이가 없는
  다른 프로젝트처럼 `[OPTIONAL local-db]` 블록을 가지치기한다(프로비저닝 데이터베이스에 무엇을 대신 쓰는지는
  각 주석에 있다). 앱 컨테이너는 그 인스턴스에 compose 네트워크로 닿는다:
  `docker-compose.app.yml.template` 의 `[OPTIONAL provision-db network]` 를 (두 곳 모두) 남기고,
  `.env.example` 의 `WORKER_DB_ADMIN_URL` 을 벤더의 `admin_url` 에 데이터베이스 **컨테이너** 이름
  (`protean-{{NAME}}-mysql` / `protean-{{NAME}}-postgres`)을 host 로 넣은 값으로, `WORKER_DB_ADMIN_PASSWORD` 를
  `{{ADMIN_PW}}` 로 채운다. jdbc module-store 가 그 인스턴스를 함께 쓰면(step 8) `.env.example` 의 `DB_HOST` 도
  같은 컨테이너 이름이고, `DB_USER` 는 `{{DB}}`, `DB_PASSWORD` 는 `{{PW}}` 다 — `docker-compose.db.yml` 이 이미
  담고 있는 일회용 값이다. 비워 두면 사용자가 복사만 한 파일에서 `:?` 가드가 `docker compose up` 을 막는다
  (실측). 사용자에게 순서를 알린다: `docker compose -f docker-compose.db.yml up -d --wait`
  다음에 `docker compose up -d --build` — 네트워크가 external 이라 없으면 compose 가 기동을 거부한다.
- **배포 인프라 (6 단계)** — 고른 수준에 따라 `templates/infra/` 에서 복사하며 파일명을 바꾼다:
  `Dockerfile.template` → `Dockerfile`, `dockerignore.template` → `.dockerignore`,
  `gitattributes.template` → `.gitattributes`, `env.example.template` → `.env.example`,
  `docker-compose.app.yml.template` → `docker-compose.yml`, `workflows/*.template` → `.github/workflows/*`,
  `runner/docker-compose.yml.template` → `.github/runner/docker-compose.yml`,
  `runner/env.example.template` → `.github/runner/.env.example`, `docs/*.md.template` → `docs/*.md`.
  `{{NAME}}`, `{{NAME_KEBAB}}`(= `{{NAME}}` 의 `_`→`-`. 컨테이너·볼륨·compose 프로젝트 이름을 만든다),
  `{{PKG}}`, `{{PORT}}`, `{{DB}}`, 그리고 `full` 수준에서는 `{{REPO_URL}}` 을 치환한다.
  틀리기 쉬운 것:
  - **★ infra 는 선택을 따른다 — 모든 infra 파일에서 `{{OAUTH}}` / `{{DB_VENDOR}}` / `{{DB_PORT_DEFAULT}}` /
    `{{HAS_DB_EXTERNAL}}` 를 채우고, 표시 두 가지를 가지치기한다.** `ci.yml` · `deploy.yml` · Dockerfile `HEALTHCHECK` 는 채워진 값으로
    실행 시점에 분기한다(준비 판정, discovery 스모크, DB 컨테이너, 필수 `.env` 키) — 손으로 고치지 않는다.
    compose 는 분기할 수 없으므로 거기서는 지운다:
    `[OPTIONAL secured MCP]` — MCP OAuth 가 없으면 `OAUTH_ISSUER_URI` 블록을 지운다.
    `[OPTIONAL server DB]` — mysql / postgresql 이면 `DB_*` 블록을 두고, 직접 입력한 `other` vendor 면
    `DB_USER` / `DB_PASSWORD` 만 두고, `h2` 나 `spring.datasource` 없음이면 지운다. 표시는
    `docker-compose.app.yml.template`, `env.example.template`, `docs/docker.md.template`,
    `docs/secrets.md.template` 에 있다. 앱이 읽지 않는 값에 `:?` 가드를 남기면 운영자가 값을 지어 넣어야 하고,
    `{{OAUTH}}` 를 안 채우면 CI 가 나오지 않는 discovery 문서를 끝까지 기다린다.
    같은 네 파일(과 `deploy.yml`)에 표식이 더 있고 같은 식으로 가지치기한다:
    `[OPTIONAL auto-provision]` — `worker.db.auto-provision` 일 때만 남긴다.
    `[OPTIONAL provision-db network]` — **docker** 프로비저닝 DB 일 때만 남긴다(`deploy.yml` 의 「Check the
    provisioning database is up」 단계와 `docs/ci-cd.md` 의 「Before the first deploy」 절에도 붙어 있다).
    `<<secret-envs>>` — `{{SECRET_ENVS}}` 의 이름 중 `WORKER_DB_ADMIN_PASSWORD` 를 뺀 것마다 한 줄씩. 호스트
    경로가 `setup.sh` 에서 검사하는 secret 을 컨테이너 경로에서도 필수로 만든다. compose 파일에서는
    `NAME: ${NAME:?set NAME in .env}`, `.env.example` 에서는 빈 `NAME=`, `deploy.yml` 에서는 job `env:` 줄
    `NAME: ${{ secrets.NAME }}` 과 `required_secrets="$required_secrets NAME"` 이다 — `.env` 에 줄로 쓰지 않는다.
    그러면 값이 셸과 compose 의 `.env` 파서를 지나며 `$` · backtick · 따옴표 · 앞뒤 공백이 바뀐다(실측).
    `docs/docker.md` 와 `docs/secrets.md` 에 행을 더한다. `ci.yml` 에는 필요 없다: 그 스모크는 모듈을 배포하지
    않고, protean 은 이 값들을 그때에만 읽는다.
    `<<callback-envs>>` — `amoeba.deploy-callback.headers` 가 참조하는 환경변수마다 한 줄씩
    (`PRIVATE-TOKEN: ${GITLAB_TOKEN:}` 이면 `GITLAB_TOKEN`), 어디에도 `:?` 를 붙이지 않는다: webhook 은 fail-open
    이고 토큰이 없다고 컨테이너가 멈춰서는 안 된다. 값이 없으면 헤더가 빈 값으로 나가고(실측: 요청이 도착하며
    엔드포인트가 받으면 `callbackStatus` 는 `sent (HTTP 200)`), 엔드포인트가 그것을 거절하면 `callbackStatus` 로
    드러난다. compose 는 `NAME: ${NAME:-}`, `.env.example` 은 빈 `NAME=`, `deploy.yml` 은 job `env:` 줄만(필수
    아님), `docs/docker.md` 에 행, `full` 이면 `docs/secrets.md` 의 Actions 표에도 행.
    `[h2 file ONLY]` — h2 DataSource 가 `file` 모드면(데이터 접근이든 jdbc module-store 의 것이든) `/app/data` 아래
    파일에 named volume 을 준다: compose 의 마운트와 volume, Dockerfile `mkdir` 의 `/app/data`(named volume 은
    마운트 지점의 소유권을 이미지에서 물려받는다), `docs/docker.md` 「Volumes」의 행. 없으면 DB 가 컨테이너 자체
    레이어에 있어 `down` · `up --build` 로 다시 만들 때마다 사라진다 — jdbc 에 저장한 모듈도 함께.
    `[existing server]` — `{{HAS_DB_EXTERNAL}}` 가 true 이고 DataSource 가 mysql / postgresql 이면(직접 입력한
    `other` 벤더에는 바꿀 `DB_PORT` 줄이 없다) `DB_PORT` 도 `DB_HOST` 처럼 fallback 이 없다:
    `.env.example` 에서 비우고, compose 에서 `:?`, `docs/docker.md` 에서 `none` / 필수, `docs/secrets.md` 에 행을
    더한다(`deploy.yml` 은 대신 실행 시점에 `DB_EXTERNAL` 을 읽는다).
    `[existing provisioning server]` — auto-provision 이 기존 서버면 `docker-compose.db.yml` 도 admin 비밀번호
    fallback 도 없고, admin URL 의 fallback 은 그대로 `localhost` 다(7 단계): `.env.example` 은
    `WORKER_DB_ADMIN_*` 두 줄을 모두 비워 두고, 그 밖에 뺄 것은 각 메모가 말한다.
    `[custom dialect]` — custom dialect 는 fallback 이 입력한 URL 이다: `.env.example` 이 그 URL 을 담고, 고쳐 쓸
    문장은 메모가 말한다.
  - **`docs/*.md` 는 자기 범위의 최상위 수준 기준으로 쓰여 있다 — 수준에 맞게 가지치기한다.** `docs/docker.md` 와
    `docs/secrets.md`(`container` 부터), `docs/ci-cd.md`(`container + CI` 부터)는 각각 MCP OAuth 가 없을 때,
    `spring.datasource` 가 없을 때, `full` 미만일 때(`[full ONLY]`: deploy 워크플로 · 러너 키트 · GitHub Actions
    secrets) 무엇을 지울지 나열한 `GENERATOR` 주석으로 시작한다. 그대로 따른 뒤, 결과를 운영자 입장에서 한 번
    읽는다: 이 수준이 쓰지 않은 파일을 언급해서는 안 된다(그 파일을 쓰지 않았다고 말하는 메모 — 「No local
    database」 메모 — 는 언급이 아니다).
  - **블록 표식이 없는 문장을 바꾸는 선택이 둘 있다.** infra 파일과 문서 모두에 해당한다
    (`docker-compose.app.yml.template`, `env.example.template`, `Dockerfile.template`, `setup.sh.template`,
    `application.yml.template`, `gitattributes.template`, `ci.yml.template`, `docs/*.md`, README):
    **jdbc module-store** — (a) "Hikari 는 게으르다 / 데이터베이스 없이도 기동한다 / 첫 쿼리에서 실패한다"는
    틀린 말이 된다: store 가 기동 시 풀을 열고, `DB_*` 가 틀리거나 없으면 앱이 `Failed to obtain JDBC
    Connection` 으로 멈춘다(실측). (b) "module-store 볼륨에 배포된 모듈이 있다 / `down -v` 는 배포된 모듈을
    전부 폐기한다"도 틀린 말이 된다: 모듈은 데이터베이스에 있다. 볼륨 · 이미지의 `PROTEAN_MODULESTORE_DIR` ·
    마운트는 그대로 두고(inert 이고, store 를 되돌릴 수 있게 해 준다) 문장만 고친다. `docs/docker.md` ·
    `docs/secrets.md` · `docker-compose.local-db.<vendor>.yml` 오버레이에는 문구를 담은 `[jdbc module-store]`
    주석이 있다. 그 밖의 파일에서는 "the jdbc
    module-store connects at startup, so a wrong or missing value stops the app" 와 "unused with the jdbc
    module-store — modules are kept in the database" 로 쓴다. (c) store 의 DataSource 가 유일한 DataSource 면(데이터
    접근 없음) "스키마는 사람이 적용한다 / DDL 을 실행하는 도구가 없다 / 모듈 스키마를 직접 적용하라"는 그 DB 에
    대해 틀린 말이다: 그 DB 를 쓰는 모듈이 없고, store 테이블은 protean 이 기동 시 만든다. "protean creates its
    module-store tables at startup — nothing to apply by hand" 로 쓴다. `setup.sh` 의 DDL 안내도 여기 든다(그
    분기는 이 프로젝트가 타는 쪽이다).
    **MCP OAuth 없음** — 광고되는 것이 없다: `protean.mcp.authorization.resource` 도, discovery 문서도,
    `OAUTH_ISSUER_URI` 도 없다. 그것들로 값을 설명하는 주석("the advertised address", "discovery hands MCP
    clients…", "unlike `OAUTH_ISSUER_URI`…", "`SecurityConfig`…")은 남는 사실 — `SERVER_PORT` 는 바인드 포트이자
    게시 포트다 — 로 고쳐 쓰거나 그 구절을 뺀다. 그것들을 보호를 **더하는** 방법으로 말하는 문장은 남긴다 —
    `authorizer` fragment 의 머리 주석과 PRECONDITION, README 의 네 번째 경고문: 이 샘플이 어떻게 도는지가 아니라
    무엇으로 다시 생성할지를 알려 준다. `SERVER_HOST` 는 모든 파일에 그대로 둔다. 주석이 그것을
    광고되는 hostname 이라고 부르는 곳에는, 보호되지 않은 샘플에서는 아무것도 그 값을 읽지 않는다고 적는다.
    **이 고쳐 쓰기는 실행 시점 분기 앞에서 멈춘다.** `setup.sh` 와 `ci.yml` 은 한 파일로 두 선택을 모두
    처리하므로, 이 프로젝트가 타지 않는 분기는 코드와 주석 모두 그대로 둔다(`setup.sh` 의 `OAUTH_ISSUER_URI`
    검사, `ci.yml` 의 보호된 구성용 스모크). 이 프로젝트에서 살아 있는 값의 주석과 메시지만 고친다
    — 위 `SERVER_HOST` 문장은 그런 분기 밖에 있으면 예외로 고친다. 분기 앞, 이 프로젝트가 돌리는 단계의 주석은
    살아 있다: `ci.yml` 의 vendor `case` 위 "(the pool is lazy)" 에는 jdbc module-store 문구를 쓴다.
  - **`db_query_tools` 를 고르지 않았다면 `[db_query_tools ONLY]` 블록을 모두 지운다** — README 처럼
    `env.example.template`, `docker-compose.app.yml.template`, `docs/docker.md.template` 에 하나씩 있다.
  - **★ 오버레이를 만들지 않았다면 `[OPTIONAL local-db]` 블록을 모두 지운다.** `docker-compose.local-db.yml` 은
    인프라 ≥ `container` 이면서 **docker 로 관리하는** DB 일 때만 나간다. 기존 서버·`h2`·`other`·docker 프로비저닝
    데이터베이스·데이터 접근 없음이면 그 파일은 존재하지 않는데, 네 템플릿이 그것을 참조하며 찾기 쉽도록 `[OPTIONAL local-db]` 로
    표시돼 있다: `workflows/deploy.yml.template`, `docker-compose.app.yml.template`, `env.example.template`,
    `docs/docker.md.template`(각자 자기 주석에 대체 문구를 담고 있다). **`deploy.yml` 만은 미관 문제가
    아니다**: 그 참조는 `type: choice` 의 **선택지**라서 고를 수 있고, 고른 운영자는 없는 파일을 상대로
    `docker compose -f docker-compose.yml -f docker-compose.local-db.yml` 를 실행한다 — CI 가 초록이 된 뒤
    운영 호스트에서 compose 단계가 실패한다. 그 선택지 줄을 지운다.
  - **★ rename 한 프래그먼트는 자기 파일만이 아니라 모든 곳에서 rename 해야 한다.** 단일 `fragment` 는 실제
    클래스명으로 바뀌는데(9 단계), 다른 파일이 그 클래스를 산문 · 코드 · `<<fragment-checks>>` 에서 언급한다.
    생성 후 생성물 트리에서 템플릿의 자리표시 이름(`ExampleTool`, `ExampleToolOverride`, `ExampleAuthorizer`,
    `ExampleCodeRule`, `ExampleUnloadCallback`, `ExampleDialect`, `ExampleModuleStoreDialect` — 단어 경계로
    찾는다. `ExampleTool` 이 `ExampleToolOverride` 에 걸리지 않게)을 grep 해서 실제 사용한 이름으로 바꾼다.
    컴파일에 걸리는 참조는 각 fragment 의 **동반 테스트**(클래스명과 본문)와, `ExampleAuthorizer` 를 import 해
    생성하는 `db_query_tools` 번들의 `QueryToolRegistrationTest` 다(`QueryToolSupport` ·
    `QueryToolsMcpEndToEndTest` 는 주석에서 언급한다). 남은 자리표시 이름은 존재하지 않는 클래스를 가리키는
    참조이고, 10 단계의 `./gradlew test` 가 거기서 실패한다. (`fragment_bundle` 멤버는 반대다: `rename: false`
    이므로 그 클래스들은 절대 rename 하지 않는다.)
  - **`{{...}}` 가 항상 플레이스홀더는 아니다.** `ci.yml` 에는 `{{.State.Health.Status}}` 가 있고 이것은
    docker inspect 의 Go 템플릿이다. 스킬 플레이스홀더는 `{{UPPER_SNAKE_CASE}}` 뿐이며, 그 밖의 것은 그대로 둔다.
  - **★ 채우지 않은 것을 찾는 것으로 끝낸다.** 마지막 파일을 쓴 뒤 생성된 트리에서
    `\{\{[A-Z][A-Z0-9_]*\}\}` 를 검색하고, 걸린 것은 모두 생성 오류로 본다 — 채우거나 멈춘다. 하나라도 남은
    트리를 넘기지 않는다. (위의 Go 템플릿은 점으로 시작해 걸리지 않는다.) 안 채운 토큰은 대개 조용하다:
    그 글자 그대로의 DB 계정, compose 프로젝트 이름, 셸 값이 된다.
  - **load-bearing 한 부분을 "정리"하지 말 것.** 각각이 조용히 나는 실패를 설명하는 주석이다: `java -jar` 금지,
    build 스테이지에서의 `jmods` 제거, CI 의 `services:`/`--network host` 금지, 아티팩트 업로드의
    `overwrite: true`, deploy-host 라벨 + `$RUNNER_NAME` 자기검증, deploy job 의
    `workflow_run.event == 'push'` · `head_repository` 조건, 스모크가 `localhost` 가 아니라
    `SERVER_HOST` 를 치는 것, `ports` 양쪽 숫자를 같게 하는 것.
  - **사람만 할 수 있는 일을 알려줄 것**: `git update-index --chmod=+x gradlew setup.sh`(`.gitattributes` 가
    고칠 수 없는 mode 비트), 그리고 `full` 에서는 `docs/secrets.md` 에 적힌 Actions Secrets/Variables 등록
    (`DEPLOY_RUNNER_NAME` 포함).
- **프로비저닝 admin (D5)** — `worker.db.auto-provision=true` 이면 step 7 서브플로우가 정한 것을 쓴다:
  `protean.worker.db.dialect`, `admin-username`, **`admin-url` 은 `"${WORKER_DB_ADMIN_URL:<그 url>}"` 로**(따옴표
  필수 — URL 에 `:` 와 `?` 가 들어 있다. `<그 url>` 은 docker 와 기존 서버 모두 7 단계의 `localhost` URL 이고 —
  기존 서버는 그 host 와 port 를 저장소 밖에 두기 위해서다 —, custom dialect 는 입력한 URL 이다. fallback 은
  docker 의 호스트 실행 경로용이고, 그 밖의 실행은 모두 이 변수를 설정한다), 그리고 비밀번호는 자리표시로 —
  docker 경로에서는
  `${WORKER_DB_ADMIN_PASSWORD:{{ADMIN_PW}}}`(init SQL 과 일치해야 하는 생성된 일회용 값), 기존 서버에서는 fallback
  없는 `${WORKER_DB_ADMIN_PASSWORD}`(그 env 이름은 `{{SECRET_ENVS}}` 에 들어간다). docker 의 fallback 은 step 7 의
  `secret: true` 규칙에 대한 단 하나의 의도된 예외다: 값을 입력받지 않고 여기서 생성하며, init SQL 이 같은
  리터럴을 갖는 일회용 docker 데이터베이스만 연다 — docker DataSource 의 `{{PW}}` 와 같은 위상이다.
  docker ⇒ 벤더의 `init_template` 으로 `init/00-provision-admin.sql` 을 DB compose 파일 옆에 생성한다. 거기서 주는
  권한은 실측한 최소치다(MySQL: DB 수준 권한 + CREATE USER, PostgreSQL: CREATEROLE + 그 database 의 CREATE) —
  `ALL` 로 넓히지 말고, PostgreSQL 의 `GRANT CREATE ON DATABASE` 줄을 빼지도 말 것: 없으면 첫 scope 가
  "permission denied for database" 로 실패한다.
  existing ⇒ `templates/db/provision-admin.existing.sql.template` 으로 `db/provision-admin.sql` 을 쓴다: 벤더의
  `provision_admin.<vendor>.statements` 를 **그대로**, 그 `warning` 은 주석으로. MySQL 이고 사용자가 인스턴스를
  함께 쓴다고 답했으면 대신 `shared_instance.statements` 와 `limits` **전부**. `<admin-username>` 과
  (PostgreSQL) `<database>` 는 채우고 `<admin-password>` 는 그대로 둔다: 비밀번호는 스킬에 입력받지 않고, 이
  파일은 커밋된다. 템플릿의 벤더 가드는 남긴다 — 자리표시가 그대로면 스크립트를 멈추므로, 파일을 그대로 실행해도
  저장소에 보이는 비밀번호로 계정이 만들어지지 않는다. GRANT 를 직접 지어내지 말고 limits 를 줄이지도 말 것 — 성립하지 않는 부분까지 포함해 실측한
  내용이다. 10 단계는 이 파일을 가리키고 warning(공유 인스턴스: limits)을 세션에도 출력한다. custom dialect 는
  파일을 받지 않는다(그것을 위한 문장이 없다). 대상 DB 에 존재하지 않는 admin 자격증명을 절대 남기지 말 것.
  sidecar 오버레이에는 프로비저닝 admin 이 없다: docker 프로비저닝 DB 가 있으면 오버레이를 쓰지 않고(위
  「DB infra」), 기존 프로비저닝 서버면 계정은 그 서버에 `db/provision-admin.sql` 로 만든다 — 그때 곁의
  오버레이는 jdbc module-store 만 맡는다.
- **scope seed + 배포 안내 (auto-provision)** — `application.yml` 의 `protean.worker.db.scopes` 에 최소 하나의
  seed scope(예: `[default]`)를 설정해, 모듈이 바인딩할 ACTIVE scope 가 있게 한다. README 의 배포 절에는
  모든 모듈 배포가 seed 된/ACTIVE scope 를 지목하는 **`scope`** 를 반드시 넘겨야 한다는 점(deploy-arg /
  `module.yaml` 의 `scope:`)을 보여주고, scope admin 표면을 문서화한다(`protean.scope_*` MCP 툴 +
  `/platform/scopes` REST: create/open/close/detach/destroy. destroy 는 `worker.db.allow-destroy` +
  `confirm=<name>` 필요). README 예시가 추측이 되지 않도록 형태를 적어 둔다(0.0.2 실측): 배포 인자는 `id` /
  `version` / `controller` 옆 최상위의 `"scope":"<name>"` 이고, REST 는 `GET /platform/scopes`, 본문
  `{"name":"<name>"}` 의 `POST /platform/scopes`, `POST /platform/scopes/<name>/close|open|detach`,
  `POST /platform/scopes/<name>/destroy?confirm=<name>` 이다. scope 생성은 등록(ACTIVE)만 한다 — 아래 (1) 참고.
  패킹도 적는다: 같은 scope 의 모듈은 `modules-per-worker`(128)까지 worker 를 공유하며,
  엄격한 격리를 원하면 1 로 설정한다.
  README 템플릿이 이 내용을 모두 `[auto-provision ONLY]` 절로 갖고 있다 — 그 절을 남기고, 주석이 말하는 대로
  seed scope 와 벤더별 문구를 채우고, 배포 예시에 `"scope"` 를 넣는다. 거기의 `{{ADMIN_USER}}` 는 docker DB 든
  기존 서버든 `admin-username` 이다.
  README 가 더 말해야 하는 것이 둘 있다. 기동 시점에는 아무것도 알려 주지 않기 때문이다. (1) 프로비저닝은
  **게으르다** — protean 은 scope 에 처음 배포할 때 admin 연결을 열고, 재기동할 때마다 배포된 모듈을 되살리려고
  다시 연다(실측: 비밀번호가 틀리면 앱은 기동하고 `reconcile: recovered 0/1 modules` 를 남기며, 모듈은 여전히
  `ACTIVE` 로 나오는데 그 라우트는 404 다). 그래서 틀린 admin URL · 빠진 `WORKER_DB_ADMIN_PASSWORD` · 빠진
  권한은 기동 로그가 아니라 그때 드러난다. (2) scope 가 가져서는 안 되는 이름
  (`provision_admin.forbidden_scope_names` 에 값을 채운 것, 기존 서버라면 이미 있는 모든 database · schema ·
  계정 · role 이름까지) — seed 목록은 step 8 에서 검사했지만, 나중에 admin API 로 만드는 scope 는 검사하지 않는다.
- **wrapper** — 새 디렉토리에서 `gradle wrapper --gradle-version 8.14.5` 로 준비한다(또는 기존 것을 복사).
- **`settings.gradle`**(항상) — `templates/settings.gradle.template` 에서. 아무것도 이 파일을 참조하지 않아
  빠뜨리기 쉬운데, 잃는 것은 `rootProject.name` 만이 아니다: **foojay toolchain resolver** 가 여기 들어 있고
  그것이 JDK 21 없는 머신에 JDK 21 을 프로비저닝한다. `setup.sh` 는 그것을 믿고 더 낮은 JDK 를 경고로만
  통과시킨다(실측: JDK 17 머신에서 build · run · 모듈 배포가 된다). 빠지면 그 머신은 첫 `./gradlew` 호출에서
  실패한다.
- **`README.md`**(템플릿에서 — 선택된 capability 를 나열), **`.gitignore`**, **`Application.java`**.
- **`application-worker.yml`**(MCP OAuth + `worker`/`container` 격리에 `worker.runtime=embed`)
  — `templates/application-worker.yml.template` 에서 `src/main/resources/` 로. 8 단계 「워커는 `SecurityConfig` 를
  물려받지 않는다」. README 의 Layout 줄과 Security 문단(`[OPTIONAL worker security-off]`)이 함께 간다.
  README 템플릿은 가장 많이 고른 구성을 기준으로 쓰여 있고, 무엇을 빼거나 고쳐 쓸지는 주석이 표시한다
  (`[OPTIONAL docker DB]`, RCE 경고 다섯 판, `[MCP ONLY]`, `[REST deploy]`, `[signature ONLY]`, `[approval ONLY]`,
  `[admin off ONLY]`, `[review ONLY]`, `[sidecar ONLY]`, `[auto-provision ONLY]`, `[data_access ONLY]`, tests gate
  문장, `Layout`, capability 별 블록). 전부 적용한다 — 이 프로젝트에 없는 데이터베이스 · 게이트 · 파일을 다루는
  절이 생성된 README 가 가장 흔하게 틀리는 지점이다. 「Deploy a module」 절은 이 구성에서 실제로 되는 배포를
  보여야 한다: 8 단계 「모듈을 배포할 길이 있다」가 그 길을 정하고, README 표식이 그것을 따른다. 그 절은 번호가
  아니라 제목으로 가리킨다 — docker DB 가 없으면 절 번호를 다시 매긴다.
- **`docs/api-compatibility.md`**(`interface_spec_validator` 를 골랐을 때) — repo 공용
  [reference/api-compatibility.md](../reference/api-compatibility.md) 를 프로젝트에 그 이름으로 복사한다(정책
  문서가 스스로 그렇게 요구한다). README 의 "Changing a deployed module" 절이 그 파일을 가리키게 한다. 사용자가
  값을 주지 않으면 「정할 것」 빈칸은 팀 몫으로 남긴다. 이 경로는 skills 저장소 전체를 설치했을 때(README 의
  방법) 풀린다. 이 스킬 폴더만 복사해 파일이 없으면, 기억으로 써내지 말고 그렇다고 알린 뒤 복사를 건너뛴다.
- **`setup.sh`**(항상 — **마지막** 산출물) — `templates/setup.sh.template` 에서 만들고 `chmod +x`. 이 구성
  그대로를 위한 Linux/Ubuntu 설치·실행 스크립트다: preflight(JDK — 없거나 JRE 면 멈추고, 21 보다 낮으면
  toolchain 이 21 을 받으므로 경고, JRE 21 은 `run` 의 launcher 가 그것을 골라 모듈이 `no system JavaCompiler` 로
  실패하므로 거부(실측) — gradlew, SNAPSHOT 이면
  mavenLocal 의 protean jar, docker DB 면 Docker 데몬 + compose, `worker.runtime=sidecar` 면 sidecar 아티팩트,
  포트 사용 가능 여부) → `docker compose -f {{DB_COMPOSE_FILE}} up -d --wait`(docker DB 인 경우) →
  `./gradlew run`. `{{DB_COMPOSE_FILE}}` 과 `{{DB_PORT_DEFAULT}}`(위)를 채운다.
  `{{IS_SNAPSHOT}}`(버전이 `-SNAPSHOT` 로 끝나는지), **`{{HAS_DB_EXTERNAL}}`**(데이터 접근 또는 jdbc-store DataSource 의
  연결 방식이 `existing`/`other` 인 경우. 프로비저닝 DB 는 아니다 — 그쪽은 `{{PROVISION_DB_EXTERNAL}}` 가 맡고
  비밀번호는 `{{SECRET_ENVS}}` 이름이라, true 로 두면 아무도 읽지 않는 `DB_PASSWORD` 를 요구하게 된다. 외부 DB 프리플라이트를 켠다: `DB_PASSWORD` 존재, `DB_HOST` 가 조용히
  `localhost` 로 떨어지지 않는지, `DB_PORT` 가 조용히 vendor 포트로 떨어지지 않는지, TCP 프로브, 그리고 DDL 을 실행하는 도구가 없다는 안내.
  `docker-compose.app.yml.template` 이 "setup.sh 의 검사"라고 말할 때 가리키는 것이 이 블록이므로 둘이
  어긋나면 안 된다), `{{HAS_DB_DOCKER}}`(데이터 접근, jdbc-store DataSource 또는 step 7 의
  프로비저닝 DB 가 선택되고 연결 방식이 docker), **`{{PROVISION_DB_EXTERNAL}}`**(위 — fallback 이 `localhost` URL
  인 `WORKER_DB_ADMIN_URL` 이 비어 있으면 경고하고, DBA 가 `db/provision-admin.sql` 을 한 번 실행한다고 알린다),
  `{{ISOLATION}}`(격리 모드 — `container` 일 때 스크립트가 Docker 를 확인한다), `{{DB}}`(데이터베이스가 아예
  없으면 기본값인 샘플 이름 그대로 — 그때 `DB_NAME` 은 아무도 읽지 않는다),
  그리고 sidecar 3종 `{{WORKER_RUNTIME}}`(`embed`|`sidecar`. in-process 면 `embed`), `{{SIDECAR_JAR}}`,
  `{{SIDECAR_IMAGE}}`, `{{SIDECAR_SHARED_API}}`(미설정 시 각각 공백 — 그러면 스크립트가 이 트랙에 필요한
  아티팩트를 확인하고, `runtime=sidecar` 아래에서는 bootJar 빌드를 건너뛴다)를 채운다. `{{OAUTH}}`
  (`mcp.authorization.resource` 가 설정됐으면 `true`)도 채운다 — 이것이 issuer preflight 블록을 게이팅하며,
  `OAUTH_ISSUER_URI` 가 설정되지 않았을 때 앱이 스택 트레이스로 죽게 두는 대신 `--check` 에서 실패하게 하고,
  `SERVER_HOST`/`SERVER_PORT` 로 조립한 광고 `RESOURCE_URL` 을 출력한다. `{{SECRET_ENVS}}` 에는 fallback **없이**
  쓴 `secret: true` 키들의 `env:` 이름을 공백으로 이어 채운다(없으면 공백) — 하나라도 설정되지 않았으면
  preflight 가 실패한다. 그러지 않으면 binder 가 `${...}` 리터럴 문자열을 secret 으로 넘긴다.
  `./setup.sh --check` 를 지원한다.
- **자기검증 테스트**(항상) — `templates/fragments/ConfigMatchesSelectionTest.java.template` 에서
  `src/test/java/{{PKG_PATH}}/ConfigMatchesSelectionTest.java` 를 만든다. `<<assertions>>` 에는 선택된
  `protean.*` 키마다 `assertEquals(<value>, cfg.get("<protean.key>"))` 한 줄(`secret: true` 키의 기대값은
  `application.yml` 에 쓴 **자리표시 문자열 그대로**다, 예: `"${WORKER_DB_ADMIN_PASSWORD}"` — 테스트는 yaml
  원문을 읽으므로 간접화를 못박을 뿐 실제 secret 을 담지 않는다. docker fallback
  `${WORKER_DB_ADMIN_PASSWORD:{{ADMIN_PW}}}` 은 생성된 일회용 값이며 쓴 그대로 단언한다), `<<fragment-checks>>` 에는 선택된
  fragment 마다 `Class.forName` 확인 한 줄, `<<module-classpath-checks>>` 에는 선택된 `module_classpath` 엔트리마다
  `Class.forName` 한 줄(각 엔트리가 문서화한 대표 FQCN. `rest_mvc` 처럼 `default: true` 로 둔 엔트리도 선택된
  것이다)을 채운다. 마지막 블록이 모듈 대면 의존성에 대한 유일한
  자동 방어선이다 — 없으면 jar 누락이 **첫 배포**에서 모듈 컴파일 에러로만 드러난다. `build.gradle` 은 이미
  `testImplementation spring-boot-starter-test` 를 추가한다. 이 테스트는 `application.yml` 을 로드해 선택과
  일치하는지 단언하며, 서버를 기동하지 않는다.
  "선택된"은 **파일에 쓴** 키라는 뜻이다: 라이브러리 기본값 그대로인 키는 쓰지도 단언하지도 않는다(기본 gate
  프로필은 `protean.gate.*` 를 쓰지 않고, 체크하지 않은 `allow-destroy` 도 쓰지 않는다). 반대로 템플릿이나
  `emit` 이 강제하는 키 — `isolation.mode`, `bridge.auth-enabled`, worker/container 격리면
  `worker.admin-auth.enabled`, file 백엔드면 템플릿의 `module-store.dir` — 는 둘 다 한다. 리스트 값은 리스트로 단언한다(`java.util.List.of(…)`, 템플릿의
  예시 참고). 템플릿의 `workerProfileSwitchesSpringSecurityOff` 테스트는 `application-worker.yml` 을 쓸 때만 남기고
  아니면 지운다: exclude 이름이 모두 해석되는지 못박는다. Boot 는 철자가 틀린 이름을 말없이 건너뛰고, 그러면
  401 이 돌아온다(실측).
  (MCP 표면을 보호하면 `ResourceServerOnlyTest` 도 함께 나간다 — 9 단계의 `test_fragment` 항목 참고.)

### 10. 테스트를 실행하고, 실행 명령을 출력한다

**넘겨주기 전에 생성물의 테스트 스위트를 실행한다 — 이 스킬이 실행하는 유일한 명령이다.** 9 단계가 쓴 것에는
모두 테스트가 있다: `ConfigMatchesSelectionTest`, `SupportWiringTest`, fragment 마다의 동반 테스트, MCP 표면을
보호했다면 `ResourceServerOnlyTest`, 그리고 번들의 테스트. 모두 **오프라인**으로 돈다 — 인가 서버도, 닿는 DB 도,
Docker 도 필요 없다. 그래서 실패는 기계 탓이 아니라 생성물 탓이다.

1. **전제 확인 — 확인만 하고 설치하지 않는다.** `gradlew` 가 있다(9 단계 wrapper). `javac -version` 이 21 이다
   (아니면 `settings.gradle` 의 foojay resolver 가 첫 실행에서 받는다 — 그렇다고 말한다). Maven Central 에 닿는다.
   하나라도 안 되면 4 로 간다.
2. **생성된 폴더에서 실행한다**: `./gradlew test --console=plain`(Linux · macOS · Git Bash) 또는
   `.\gradlew.bat test --console=plain`(PowerShell). 첫 실행은 Spring Boot · protean · 테스트 의존성을 내려받으므로
   10분까지 기다린다. 그다음부터는 1분도 안 걸린다.
3. **결과는 콘솔이 아니라 `build/test-results/test/*.xml` 에서 읽는다** — tests · failures · errors · skipped 를 센다.
   테스트가 돌기 전에 빌드가 실패하면(`compileJava` / `compileTestJava` FAILED) XML 이 생기지 않는다 — 그때는
   콘솔의 컴파일러 오류가 결과다. 그것을 읽고 빨강으로 다룬다.
   - **초록** → 수를 한국어로 보고한다. 여기서 skipped 의 뜻도 말한다: `Live*` 벤더 테스트는 `DB_TOOLS_TEST_*`
     변수가 있어야 돌고, `ExportedTreeCompilesTest` / `RealDescriptorLayoutTest` 는 그 샘플 파일이 있어야 돈다.
   - **빨강** → 실패한 테스트마다 메시지와 스택을 읽고 둘 중 무엇인지 가른다:
     - **(a) 생성 실수** — 남은 플레이스홀더나 `Example*` 이름, 쓰지 않은 `build_deps` 줄, 파일 하나를 빠뜨린
       rename, 바꾼 fragment 에 맞추지 않은 동반 테스트, `application.yml` 에 빠진 키. **생성물**을 고치고 다시 돈다.
     - **(b) 손대지 않은 템플릿 코드 안의 실패** — 템플릿 결함이다. 조용히 덮지 않는다: 그렇게 보고하고(테스트
       이름 + 메시지 첫 줄) `ai_skills` 저장소에 알리라고 말한다. 생성물 쪽 수정이 분명하면 고쳐도 되지만, 고쳤다는
       것과 무엇을 고쳤는지 말한다.
     고치고-다시-돌리기는 **최대 2회**. 그 뒤에는 멈추고 남은 실패를 그대로 보고한다.
4. **돌리지 못했다** → 어떤 전제가 안 됐는지 말하고 나중에 칠 명령을 출력한다. **돌지 않은 테스트를 통과했다고
   보고하지 않는다.**

초록을 보고할 때 **"서버 없이"라고 설명하지 말 것.** `ConfigMatchesSelectionTest` 는 아무것도 띄우지 않지만
`ResourceServerOnlyTest` 는 `@SpringBootTest(webEnvironment = RANDOM_PORT)` 라서 실제 Tomcat 을 띄운다 — 임의
포트라 실행 중인 인스턴스와 충돌하지 않고, `.invalid` issuer 를 쓰므로 인가 서버가 없어도 된다. 사실대로 적는다:
이 스위트는 **오프라인**이며 AS 도 닿는 DB 도 필요 없다. 그리고 DB 쪽이 보장이 아닌 이유도 적는다 — DataSource 는
완전히 배선돼 있고 Hikari 가 게으르게 접속할 뿐이라, `./gradlew test` 가 초록이어도 DB 에 대해 증명하는 것은 없다.
그것이 `./setup.sh --check` 의 역할이다. (jdbc module-store 면 실행 중인 앱은 기동 시 연결한다. 그래도 이
스위트에는 데이터베이스가 필요 없다 — `ConfigMatchesSelectionTest` 는 아무것도 띄우지 않고
`ResourceServerOnlyTest` 는 filesystem store 로 고정한다.)

그다음 실행 명령을 출력한다 — 서버와 컨테이너를 띄우는 명령이라 **실행하지 않고 출력만** 한다. Linux/Ubuntu
서버용 원커맨드 설치를 앞세우고, 그다음 수동 등가물을 보여준다. **각 단계를 한국어로 설명하고, 모든 명령은 한
바이트도 바꾸지 말고 출력한다** — 번역하거나 "정돈한" 명령은 사용자가 붙여넣을 수 없는 명령이다.

- **`./setup.sh`** — 환경과 전제조건을 preflight 하고, (있다면) DB 를 띄우고, 서버를 실행한다.
  `./setup.sh --check` 는 검사만 한다. (이것이 마지막으로 생성되는 산출물이다.)
- (mavenLocal 경로) `cd <protean repo> && ./gradlew publishToMavenLocal`.
- (DB docker) `docker compose up -d --wait` — 6 단계가 `container` 이상이면 `docker compose -f docker-compose.db.yml up -d --wait`
  (`--wait` 는 healthcheck 가 통과하면 돌아온다. jdbc module-store 는 기동 때 연결하므로 초기화 중인 DB 에서 실패한다).
- `./gradlew run` (JDK 21). `container` 격리(embed 런타임)면 그 앞에 `./gradlew bootJar` 를 출력하고 이유를
  말한다: 워커가 `build/libs/*-boot.jar` 로 뜨므로 그것이 없으면 첫 배포가 `bootJar lookup failed (build/libs).
  'gradle bootJar' required` 로 실패한다(실측) — `build.gradle` 이나 리소스를 바꾸면 다시 만든다.
- (MCP) `curl -s localhost:{{PORT}}/platform/mcp -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'`.
- 배포된 모듈 엔드포인트를 호출해 본다. 상태는 `curl localhost:{{PORT}}/platform/modules` — 승인 gate 면
  `/platform/modules/<id>`(목록은 대기 중인 모듈을 숨긴다), `protean.admin.enabled=false` 면 그 경로가 404 이므로
  README 의 `protean.get_module` 호출로.
- (MCP 끔) REST 관리 API 가 입구이고 포트에 닿는 누구에게나 열려 있다고 말하고, README 의 REST 배포를 출력한다.
  (`protean.gate.signature.required`) MCP 배포는 `signature missing` 으로 답한다고 말하고 README 의 서명 REST
  배포를 가리킨다.
- (승인 gate) 첫 설치가 `PENDING_APPROVAL` 에서 멈춘다고 말하고 README 의 승인 명령을 출력한다.
- (MCP OAuth) 위 두 명령은 URL 뒤에 `-H "Authorization: Bearer $TOKEN"` 을 붙여 출력하고, `TOKEN` 을 어디서
  얻는지(issuer 의 access token, `aud` = resource 식별자) 말한다 — 없으면 각각 401 이고, 서버가 고장 난 것처럼
  보인다. `./gradlew run` 앞에 `export OAUTH_ISSUER_URI=<8 단계에서 입력한 issuer>` 를 출력한다: 입력한 값은 어느
  파일에도 없다(`application.yml` 은 fallback 없는 `${OAUTH_ISSUER_URI}` 를 읽는다).
- (MCP OAuth 없는 `authorizer`) MCP 배포는 거부된다고 — `PERMISSION_DENIED`, 정책이 토큰을 보지 못한다 —, 그리고
  `/platform/**` REST 는 포트에 닿는 누구에게나 열려 있다고 말한다. README 의 REST 배포 명령(`curl -s -X POST
  localhost:{{PORT}}/platform/modules …`)을 이 로컬 데모에서 모듈이 도는 것을 보는 방법으로 출력한다.
  `tools/list` 는 정책이 판정하는 동작이 아니라 그대로 답한다(실측).
- (기존 서버 · other 의 DataSource) 4 · 7단계에서 입력한 값으로 `export DB_HOST=… DB_PORT=… DB_USER=…` 줄 — 직접
  입력한 "other" 벤더는 `DB_USER` 만(JDBC URL 을 통째로 `application.yml` 에 쓰므로 `DB_HOST` · `DB_PORT` 를 읽지
  않는다) — 과, 값은 사용자에게 맡긴 `export DB_PASSWORD=<…>`. (`{{SECRET_ENVS}}` 가 비지 않음) 이름마다
  `export <NAME>=<…>` 한 줄 —
  설정하지 않으면 Spring 이 `${…}` 문자열을 그대로 비밀값으로 넘기고, `./setup.sh` 는 그 자리에서 멈춘다.
  README 의 「Run the server」도 같은 말을 한다.
- (기존 서버의 auto-provision) `db/provision-admin.sql` 을 가리킨다 — 첫 배포 전에 DBA 가 한 번 실행한다(방법은
  그 머리말, admin 비밀번호는 저장소 밖 사본에만 넣는다) — 그리고 벤더의 `warning`(MySQL 공유 인스턴스:
  `limits` 전부)을 출력한다. 이어서 `export WORKER_DB_ADMIN_URL=<7 단계에서 입력한 host 와 port 를 넣은 admin
  URL>`(custom dialect 는 아니다, 입력한 URL 이 fallback 이다)과 `export WORKER_DB_ADMIN_PASSWORD=<…>`.
  인프라 ≥ `container` 면 이것이 `.env` 의 값이다. custom dialect 는 파일이 없다. 대신 `build.gradle` 의 주석
  처리한 `runtimeOnly '<your JDBC driver>'` 를 첫 배포 전에 채워야 한다고 말한다.
- 바꾼 뒤에는 `./gradlew test` 를 다시 — 10 단계가 방금 돌린 스위트다(그 결과를 한 줄로 함께).
- 첫 커밋 전에 `git update-index --chmod=+x gradlew setup.sh` — 모든 수준. `.gitattributes` 가 고칠 수 없는
  mode bit 다(9 단계).
- **(6 단계 ≥ `container`) 컨테이너 경로**를 별도의 짧은 블록으로 출력한다:
  ```
  cp .env.example .env          # <이 구성이 요구하는 값, 없으면: nothing is required here>
  docker compose up -d --build
  docker compose ps             # STATUS 가 (healthy) 가 될 때까지
  ```
  사이드카 오버레이:
  `docker compose -f docker-compose.yml -f docker-compose.local-db.yml up -d --build`.
  docker 프로비저닝 DB 가 있으면 먼저 `docker compose -f docker-compose.db.yml up -d --wait` 를 한다(앱이 그
  네트워크에 붙는다).
  `cp` 주석에는 이 구성에서 `.env` 가 담아야 할 것(MCP OAuth: 기본값이 없는 `OAUTH_ISSUER_URI`, 서버 DB 비밀번호,
  secret env)을 쓰고, 하나도 없으면 필요한 값이 없다고 쓴다. `down` 은 모듈 스토어 볼륨을 남기고 `down -v` 는
  배포된 모듈을 전부 폐기한다는 것을 말해 준다 — jdbc module-store 는 예외다. 모듈이 데이터베이스에 있으므로
  데이터베이스 compose 파일의 `down -v` 가, H2 file 이면 앱 자신의 `down -v`(h2-data 볼륨)가, H2 mem 이면 매
  재시작이 그것을 잃게 하고, 기존 서버는 그대로 둔다.
- **(6 단계 = `full`) CI 가 돌기 전에 사람이 해야 하는 일** — 검증이 아니라 설정이므로, 그대로 붙여넣는 명령이
  아니라 체크리스트로 출력한다: 러너 등록
  (`cd .github/runner && cp .env.example .env && docker compose up -d`); `docs/secrets.md` 의 Actions
  Secrets/Variables 등록(`DEPLOY_RUNNER_NAME` 포함); 그리고 **GitHub UI 에서** 러너 딱 1대에 `deploy-host`
  라벨 붙이기 — 라벨은 등록 시점 값이라 compose 파일을 나중에 고쳐도 바뀌지 않는다. docker 프로비저닝 DB 가
  있으면 하나 더: 배포 호스트에서, 러너 작업 폴더가 아니라 저장소 checkout 에서
  `docker compose -f docker-compose.db.yml up -d --wait` 로 한 번 띄운다. 어떤 배포도 그것을 띄우지 않고,
  `deploy.yml` 은 그것을 확인해 없으면 멈춘다(실측: 없이 돌린 첫 배포가 빌드 뒤 external 네트워크에서 죽었다).

## 참고 (Notes)

- MCP 는 RCE 표면이다(제출된 소스를 컴파일·핫로드한다) — 기본은 off. 샘플에서 켜는 것은 로컬 데모이며, README 가
  경고하고 인증(Bearer/OAuth + `ModuleActionAuthorizer`)을 가리켜야 한다.
- 모듈은 런타임에 `javac` 로 컴파일된다 → 서버는 **JRE 가 아니라 JDK 21** 에서 돌아야 한다.
- `worker` 는 예약된 Spring 프로파일이다 → worker 데모 프로파일이 필요하면 `worker-demo` 를 쓴다.
- 데이터 접근 / 공유 빈 / 라이브러리 모듈은 **in-process 전용**이다.
- 생성되는 `application.yml` 은 `spring.mvc.problemdetails` 를 켜서, 배포된 모듈의
  `ResponseStatusException` 메시지가 호출자에게 닿게 한다. 대가를 함께 말할 것: 앱 전체의 오류 응답이
  `application/problem+json`(RFC 9457) 이 되고 본문은 `detail` 아래로 들어간다. 모듈이 스스로 해결할 수
  없는 문제다 — 컨트롤러는 생성되고, 자식 컨텍스트의 `@RestControllerAdvice` 는 수집되지 않는다.

## 생성된 서버에 모듈을 배포하기 (생성되는 README 에도 넣을 것)

생성된 서버를 대상으로 모듈 5개를 만들면서 얻은 것이다. 그 중 같은 모듈을 세 번 다시 썼다.
"README 에도"는 **템플릿을 통해서**라는 뜻이다: `README.md.template` 이 이 내용을
`[interface_spec_validator ONLY]` 블록 안에 이미 갖고 있으므로, 그 capability 가 없는 프로젝트에는
`amoeba.define_interface` 관련 글이 하나도 들어가지 않는다. 이 절들을 손으로 복사해 넣지 말 것. 「DDL 은 사람이
실행한다」는 그 capability 가 없어도 해당한다 — 템플릿이 `[auto-provision ONLY]` 절과, 기존 서버 프로젝트가
받는 한 줄(`[OPTIONAL docker DB]` 주석)에서 말한다.

### 무엇이든 쓰기 전에 서버에 물어본다

프로젝트 표준은 `application.yml` 에 있고 **작성자가 어떤 파일을 쓰게 되는지를 바꾼다**. 그래서 새 모듈의 첫
단계는 문서를 읽는 것이 아니라 호출 두 번이다:

1. `tools/list` → `amoeba.define_interface` 의 `inputSchema.$defs.interfaceSpec` 를 읽는다. 스켈레톤이 고정된
   경우(`spec-overrides-allowed: false`) `dataAccess` 와 `serviceInterface` 는 **아예 없고**, 둘 중 무엇을
   보내든 거부된다.
2. 최소 스펙으로 `amoeba.define_interface` 를 호출 → `files[].serverOwned` 를 읽는다. 어떤 파일이 당신 것인지를
   말해주는 것은 어떤 표도, 파일 헤더도 아니고 이것이다.

### 배포 전에 서버가 하는 검사를 로컬에서 먼저 돌린다

설치 실패는 원인 없이 도착하므로(배포 도구의 `installFailureHint` 참조) 실패한 배포를 이분 탐색하는 비용이 크다.
서버가 거부하는 것은 전부 로컬에서 먼저 돌려볼 수 있다:

| 단계 | 무엇을 재현하는가 |
|---|---|
| 돌고 있는 서버의 `-cp` 를 파일로 뽑는다 | 모듈이 컴파일되는 대상인 호스트 classpath 그대로 |
| `files[]` 를 각자의 `package` 줄에 따라 javac 트리에 떨군다 | 모듈 컴파일 |
| JUnit Platform Launcher 로 contract test 를 돌린다 | promotion gate 1 |
| `MapperConsistencyChecker` 와 `InterfaceContractRule` 을 직접 호출한다 | L2 + promotion gate 2 |

**손으로 쓴 스텁이 아니라 생성된 소스를 쓴다.** 스텁은 `@Schema` 가 빠져 있어서 진짜 위반을 수십 개의 가짜 위반
밑에 묻어버린다. 진짜 파일로 돌리면 "0 violations" 가 깨끗한 신호가 된다.

### 저장소에는 입력만 남긴다

배포된 모듈이 진실의 원본이다(`amoeba.export_module_source` 가 그것을 다시 읽어온다). 모듈 디렉토리가 담는 것은
배포물에 *들어있지 않은* 것들이다: 스펙, 배포 스크립트, 스모크 스크립트, DDL, README, 그리고 작성자 소유 소스.
생성된 파일의 사본은 어긋난다 — 그래도 두겠다면 편집할 때마다 다시 배포한다.

**매퍼 XML 만 고쳤어도 재배포가 필요하다**: `protean.reload_module_resources` 는 그것에 대해 아무 일도 하지
않는다. XML 은 초기화 때 한 번만 파싱되기 때문이다.

배포 스크립트에 가드를 넣는다 — 그러지 않으면 생성기 회귀가 조용히 지나간다: 생성된 MyBatis 설정에
`setContextClassLoader` 가 있어야 하고, list 오퍼레이션의 Mapper 에는 그 `count<Op>` 가 있어야 하고,
`needsSharedBeans` 가 예상과 같아야 하고, `replacedFiles`/`seededFiles` 는 눈으로 훑을 게 아니라 *필드로*
검사해야 한다.

### DDL 은 사람이 실행한다

DDL 을 실행해 주는 도구는 없다: `protean.scope_create` 는 worker 격리를 위한 scope 를 등록하는 것이고
(`worker.db.auto-provision` 이 필요하다. 그 scope 의 빈 데이터베이스와 계정은 거기에 처음 배포할 때 만들어진다),
`debug.evaluate` 는 중단된 브레이크포인트를
요구한다. `<mod>-ddl.sql` 을 산출물로 생성하고, 그 헤더에 **중복 검출을 강제하는 것은 유니크 키뿐**이라고
적는다. 모듈이 미리 읽어보는 대신 `DuplicateKeyException` 을 잡기 때문이다.

## 모듈 작성 규칙 (생성되는 README 에 넣을 것)

생성된 프로젝트가 그 안에 배포되는 모듈에 부과하는 관례다. README 의 모듈 절에 적는다 — 모듈 작성자가 읽는 것은
이 파일이 아니라 그쪽이다.

### 계층 — 공통 지원 베이스 타입을 상속한다

MVC 형태로 작성된 모듈은 Controller → Service → Mapper 이고, **Service 와 Mapper 는 환경이 이미 제공하는 베이스
타입을 상속한다**:

```java
public class OrdersService extends {{PKG}}.support.BaseService { ... }

@Mapper
public interface OrdersMapper extends {{PKG}}.support.BaseMapper { ... }
```

둘은 현재 비어 있다. 상속하는 데 지금 드는 비용은 없고, 나중에 추가되는 공통 처리가 모든 모듈에 닿게 만드는 것이
바로 이것이다 — 그러지 않으면 공통 처리를 하나 넣을 때 그동안 배포된 모든 모듈을 고쳐야 한다. Controller 는
아무것도 상속하지 않는다: 그쪽의 공통 처리 지점은 `CommonInterceptor` 이고, 이미 모듈 라우트를 포함한다.

### `@Transactional` — Service 에만, 그리고 모듈이 활성화한 뒤에만

**배치: Service. Mapper 는 절대, Controller 도 절대 아니다.**
- Mapper — MyBatis Mapper 는 `MapperFactoryBean` 이 만든 JDK 프록시다. 그 인터페이스에 붙인 `@Transactional` 은
  반영되지 않는다. 트랜잭션 경계처럼 읽히지만 경계가 아니다.
- Controller — 여기에 경계를 두면 요청 파싱과 직렬화가 트랜잭션 안에 들어가, 교환 내내 커넥션을 붙잡는다.
- Service — 작업 단위가 메서드와 일치하는 유일한 자리.

**기본 상태로는 동작하지 않으며, 조용히 실패한다.** 데이터 접근이 선택될 때마다 이것을 경고한다:
모듈은 **자식** `ApplicationContext` 에서 돌고(`ModuleContainer.createChild` → `setParent` + ClassLoader +
`ProteanTaskExecutor`, 그 외에는 없다), 트랜잭션 어드바이저는 `@EnableTransactionManagement` / Boot 의
자동설정에서 오는데 둘 다 **호스트** 컨텍스트에서 실행됐다. BeanPostProcessor 는 BeanFactory 단위이므로 호스트의
어드바이저는 모듈 빈을 보지 못한다 — `setParent` 는 빈 *해소*를 공유하지, 후처리를 공유하지 않는다. 그래서
애노테이션이 없는 것처럼 `@Transactional` 메서드가 트랜잭션 없이 그냥 실행된다. protean 은 자체
`PlatformTransactionManager` 를 선언하지 않는다(소스에 0건).

탈출구 두 가지, 둘 다 모듈이 직접 해야 한다:

1. **선언적** — 모듈의 `@Configuration` 이 `@EnableTransactionManagement` 와 `PlatformTransactionManager` 를
   추가한다(호스트의 것을 주입해도 되고, 자기 `DataSource` 위에 하나를 만들어도 된다).
2. **프로그래밍적** — 호스트의 `PlatformTransactionManager` 를 주입해 `TransactionTemplate` 을 쓴다. 자식
   컨텍스트 인프라가 필요 없으므로 조용히 no-op 될 여지가 없다.

**트랜잭션이 덮는 범위**(guide `07-data-access.md`): in-process + 호스트의 공유 `DataSource` + 호스트 트랜잭션
매니저 → 호스트 트랜잭션에 참여한다(같은 커넥션, 같은 경계). in-process + 모듈이 직접 만든 DataSource →
독립된 트랜잭션. worker/container → 별도 프로세스이므로 **항상** 격리된다. 그 경계를 넘어 묶으려면 공유
트랜잭션이 아니라 RPC 브릿지를 쓴다.
