---
name: nz-amoeba-make
description: 'Scaffold a runnable Protean-consuming sample server from scratch under prototype/<name>. Walks the user through the FULL Protean option surface (every protean.* setting + every consumer extension point + a database sub-flow) and generates the matching build, config, code, infra, and README. Built for users who do not know Protean — any setting can be configured through the skill, with defaults and plain explanations. Use when someone wants to create a new Protean sample/example server, try a capability, or bootstrap a downstream Protean integration. Triggers: "make a protean sample", "scaffold a protean server", "new protean example", "protean sample 만들어".'
license: AGPL-3.0-only
compatibility:
  agents:
    - claude
metadata:
  version: 0.5.10
---

# Amoeba Maker

<!-- The switcher must stay BELOW this heading: the skill loader takes the first body line after the frontmatter
     as the display name, so a line above the heading would replace "Amoeba Maker" in the skill list. -->
**English** | [한국어](SKILL.ko.md) — a translation for people to read. **This file is what runs**; you do not need
to open the Korean one, and it is not authoritative.

Generate a self-contained Protean-consuming server (Spring Boot app depending on the published
`org.htcom:protean` jar) under `prototype/<name>/`, configured with the capabilities and settings the user selects.

The user may not know Protean, so **every** `protean.*` setting and **every** consumer extension point must be
reachable through this skill — each with a sensible default and a one-line explanation. Do not expose only a
handful of choices. The full catalog is data-driven:

- **`reference/protean-options.yaml`** — every `protean.*` key: type, default, allowed values, description,
  `requires` (forced companions), `requires_when` (conditional requirement the user must supply — blocks when
  unmet), `build_deps`, `fragment`. **Walk this to drive the questions and generation.**
- **`reference/db-vendors.yaml`** — the database sub-flow (vendor + existing-server/docker/embedded).
- **`reference/protean-capabilities.md`** — human narrative + the 8 registration mechanisms (background).
- **`templates/`** — file templates + per-capability code fragments + per-vendor DB templates.

Rules: generate everything from templates (assume no existing sample). All generated artifacts are in **English**
(see ## Language). Do not run or deploy anything unless asked — with ONE exception: step 10 runs the generated
project's offline test suite (`./gradlew test`) and reports the result. Everything else (`setup.sh`, `docker
compose`, `./gradlew run`) is printed, not run.

## Language

**Talk to the user in Korean; write the generated project in English.** Two different audiences — the person
choosing options now, and whoever reads the repository later.

**Korean** — everything you say during the session: question wording, option labels and their descriptions, group
and step headings, progress lines ("적용 가능한 확장 기능 7개 중 1/2"), the validation report (OK / 경고 / 차단),
the final resolved-configuration echo, the test-run report (step 10), and the prose around the run commands.

**Never translated, quoted exactly as written** — `protean.*` property keys, their values / enum members /
defaults, class · file · directory names, Maven coordinates, environment variable names (`OAUTH_ISSUER_URI`,
`SERVER_PORT`, …), shell commands, URLs, and capability `id`s. A user who is told `격리 모드` still has to find
`protean.isolation.mode` in the yaml — translate the explanation, never the identifier.

**The reference data stays English.** `protean-options.yaml` and `db-vendors.yaml` hold `desc` / `note` / `title`
text derived from `ProteanProperties.java` and `docs/guide/03-configuration.md`; it must stay diffable against
protean when the library changes. Read it and *render* it in Korean at question time — do not edit those files
into Korean.

**Generated artifacts stay English** — Java sources and their comments, `application.yml`, `README.md`,
`setup.sh`. This language rule governs the conversation only and does not override that; the sample is shared with
people who read protean's own English docs.

If the user writes to you in another language, follow theirs. Korean is the default, not a constraint on them.

## Input style (important)

- **Free-text (typed) inputs** — the user *types* the value; never a multiple-choice list. These are: folder
  name, **Java package**, coordinate/version, any **names/paths/identifiers** (custom tool name, class names, DB
  host/db/user, driver coordinate/URL for a custom vendor). Offer a default they can accept; the answer
  is their text.
- **Selections** — a fixed set of choices, presented as options (isolation mode, enable/disable a setting, DB
  vendor, connection mode, enum values).

When in doubt (a value that is a name/path/identifier) → treat it as free-text.

Both kinds are **asked in Korean** — the prompt and the default's explanation. What the user types back is their
own text and is taken verbatim; never translate or normalise an entered name, path, or password.

## Flow

### 1. Target folder + Java package + HTTP port (typed)
Three typed inputs — ask **all three** here (the user types each; a default suggestion is allowed, but never offer
a name list).

1. **Folder name** — validate `[a-z0-9_-]+`; generate under `prototype/<name>/`; refuse if it exists.
2. **Java package** — default `prototype.<name>` (replace `-`→`_`). The user may type any package
   (e.g. `kr.newzen.amoeba.api`). Validate: dot-separated segments, each matching `[a-z_][a-z0-9_]*`, and no
   segment may be a Java reserved word. This becomes `{{PKG}}`; `{{PKG_PATH}}` = `{{PKG}}` with `.`→`/`.
3. **HTTP port** — default `8080`; validate 1024–65535. This becomes `{{PORT}}`.
   **Ask it rather than assuming**, because samples are generated into the same `prototype/` tree and run on the
   same machine: a fixed default means the second one cannot start next to the first, and the collision surfaces
   as a `BindException` at run time rather than a question at generation time. Tell the user which ports their
   other samples already use if you can see them.
   It only ever appears as the DEFAULT in `${SERVER_PORT:{{PORT}}}` — never as a bare literal — so an operator can
   still override it per deployment without touching the generated files. That is the ONE port concept: the same
   variable drives the bind port and the advertised discovery address, so the two cannot drift.

### 2. Coordinate / version (typed) + maven-central check
Ask them to **type** the coordinate/version (default `org.htcom:protean:0.0.2` — the latest released version, live on
Maven Central since 2026-10-31; `0.0.1` (2026-08-09) lacks the fixes for two MCP security advisories, so do not
default to it). Then determine the dependency source:
- `-SNAPSHOT` → Central never hosts snapshots → **mavenLocal path**; tell them to `./gradlew publishToMavenLocal`
  in the protean repo first.
- else probe: `curl -sfI https://repo1.maven.org/maven2/org/htcom/protean/<ver>/protean-<ver>.pom` → 2xx =
  **Central path**; failure = mavenLocal path.
The generated `build.gradle` lists both repos regardless; the check only drives the guidance you print.

### 3. Core decisions (selections)
Ask the few decisions that shape everything else:
- **Isolation mode** — `protean.isolation.mode`: in-process / worker / container.
- **MCP surface** — `protean.mcp.enabled` on/off.
- **MCP OAuth** — protect `/platform/**` with an OAuth2 Resource Server? (only ask when MCP is on). Yes ⇒ same as
  selecting the `secured_mcp` capability: it asks for `mcp.authorization.resource`, which chains to the JWT issuer
  prompt in step 8 and pulls in the security starters. No ⇒ the MCP surface is open — a local demo only, and the
  README must say so.
- **Data access** — does a module need a database? (yes → the DB sub-flow in step 4; forces in-process).
- **Gate profile** — strict (`tests`+`review` on, default) / relaxed (`review` off) / custom (set each gate).

### 4. Database sub-flow (only if data access = yes)
Drive from `reference/db-vendors.yaml`:
1. **Vendor** (selection, with a typed "other"): `mysql` / `postgresql` / `h2` / other.
2. **Connection**:
   - server-backed (mysql/postgresql): **existing** (user *types* host/port/db/user → datasource only,
     no compose) or **docker** (generate `docker-compose.yml` + `init/01-schema.sql` from the vendor templates).
     For **mysql or postgresql + existing**, also ask whether the server accepts TLS (default yes) and take the
     URL from `url_existing` or `url_existing_no_tls` accordingly — the docker URL must not be pointed at a remote
     server: MySQL's turns TLS off, and PostgreSQL's leaves it to the driver's `prefer`, which falls back to
     plaintext without a word (measured). Say what the TLS parameter does not do: `sslMode=REQUIRED` /
     `sslmode=require` encrypts but does not verify the server's certificate, so with a CA available the operator
     should move to `VERIFY_CA` / `VERIFY_IDENTITY` (MySQL) or `verify-full` plus `sslrootcert` (PostgreSQL). With
     `url_existing_no_tls` the README says the connection is unencrypted (PostgreSQL: unless the server offers TLS).
   - `h2` (embedded): ask `mem` or `file` — no server, no docker; write `src/main/resources/schema.sql`, and in
     `file` mode `spring.sql.init.mode: always` too — Boot runs the script by itself only for an in-memory
     database, so a file database starts without its table and says nothing (measured; `db-vendors.yaml` h2).
   - other: user *types* driver Maven coordinate, driver-class-name, JDBC URL, user — datasource + driver
     dep only, no compose.

   **On `existing` / `other`, only the database name (for `other`: the typed URL and driver) is written.** Host,
   port and user go into no committed file — `application.yml` keeps the publish-safe fallbacks
   `${DB_HOST:localhost}`, `${DB_PORT:<vendor port>}` and `${DB_USER:{{DB}}}` — so hand them back in step 10 as
   the `export DB_HOST=… DB_PORT=… DB_USER=…` lines of the run commands (at infra ≥ `container`: as the values
   to put in `.env`). **Do not ask for the password.** It is written nowhere (`${DB_PASSWORD}`, no fallback),
   so a typed one would only sit in the conversation; name the variable instead.
   The port is therefore **required like the host**: `.env.example` leaves `DB_PORT` empty, compose guards it
   with `:?` (those two and the docs through the templates' `[existing server]` notes), while `deploy.yml`
   requires `vars.DB_PORT` and `setup.sh` warns while it is unset (both at run time, from `{{HAS_DB_EXTERNAL}}`)
   — otherwise a server on a non-default port silently gets the vendor's.
Data access forces `protean.isolation.mode=in-process` (warn if they picked worker/container: those cannot inject
host beans).

This step is about the **data-access DataSource only**. The database that `protean.worker.db.auto-provision`
creates scopes in is a different one with its own questions — the provisioning-DB sub-flow in step 7.
Auto-provision is worker/container-only, so the two never run for the same project.
A third consumer is the **jdbc module-store** (`protean.module-store.backend=jdbc`, chosen in step 7): with data
access it reuses this DataSource, and without it the store-DB sub-flow there asks these same two questions.

### 5. Extension capabilities (opt-in selections)
Offer **every** entry in `protean-options.yaml` `capabilities:` whose `requires` this configuration can satisfy —
custom MCP tool (type a name), override a built-in tool, custom `CodeRule`, `ModuleActionAuthorizer`,
`ModuleUnloadCallback`, custom `DbDialect`, custom `ModuleStoreDialect`, **secured MCP control plane**,
**interface spec validator**. Apply each one's `requires` (e.g. custom tool → force `mcp.enabled`).

Most drop a `fragment`, but **not all do — do not filter the list to fragment-bearing entries.** A capability with
no `fragment` is a *gate*: `secured_mcp` exists so the user can choose "protect the MCP surface" here instead of
having to find the `advanced` key `mcp.authorization.resource` in step 7, and its `requires` bare key means you
must ask for that value (which in turn forces the JWT issuer prompt in step 8). `scope_admin` is documentation-only.
An entry may instead carry a **`fragment_bundle`** (several files into a sub-package) — offer those exactly like
the rest. Never re-emit a fragment a capability points at indirectly — `secured_mcp` pulls `SecurityConfig` in
through the option, so emitting it once is correct.

**Two are already decided in step 3 — do not ask them again here:** `data_access` (step 3's "Data access") and
`secured_mcp` (step 3's "MCP OAuth"). Carry each step 3 answer straight through — a yes on MCP OAuth still asks for
`mcp.authorization.resource` and chains to the issuer prompt in step 8, exactly as if it had been picked here.

**A selected capability that carries `options:` is not finished until you have walked them.** A capability owning a
whole configuration namespace declares it as an `options:` list in the same record shape a group uses, and those
keys are asked HERE — step 7 walks `groups:`, and these are not in a group, so skipping them here means they are
never asked at all. Same rules as step 7: show each option's **full property key + default**, translate only the
`desc`, split into ≤4-option questions, and honour `advanced`/`requires`/`requires_when`. Run it after any
`subflow:` the capability also declares, so the sub-flow's answer is already known.
**Two capabilities carry `options:` today.** Recount in the yaml rather than trusting this list — it goes
stale the moment another is added, which is the same failure mode rule 4 below exists to prevent.
- `db_query_tools` — six `options:` under `amoeba.db-query.*` (rows, bytes, cell length, timeout, concurrency; three
  are `advanced`), plus its `emit`: the dedicated-account keys are always written as `${DB_QUERY_URL:}` /
  `${DB_QUERY_USER:}` / `${DB_QUERY_PASSWORD:}` and never asked as literals.
- `interface_spec_validator` — twelve `options:` under `amoeba.skeleton.*`, `amoeba.interface.*`,
  `amoeba.compat-gate.*` and `amoeba.deploy-callback.*`. Four decide the generated shape: the service-layer shape,
  the skeleton's data access, whether a spec may override either, and the L3 rule's kill switch.
  `amoeba.skeleton.service-interface` is the project's service-layer standard, and its note says to write it out
  **even when the answer is the default** — so it is not one you may quietly leave unset.
  One is the **compatibility gate** `amoeba.compat-gate.enabled` (a deployed module may only add within a major
  version). It is an emergency switch: write it out as `true` and assert it, but do not offer `false`. With MCP
  off neither it nor the webhook below is asked or written — both `require` `protean.mcp.enabled=true`, because
  they run in the deploy wrapper, which is an MCP tool.
  The policy behind it (versioning, breaking-change checklist, expand → migrate → contract, deprecation and
  removal rules) is the repo-level [reference/api-compatibility.md](../reference/api-compatibility.md), shared with
  `create-frontend`; the generated README's "Changing a deployed module" section is its server-side summary.
  The other seven are the **deploy-time webhook**: ask `amoeba.deploy-callback.enabled` first and ask the remaining
  six ONLY on a yes — they are meaningless while it is off, and its default is off. The class ships either way
  (SpecBearingDeployTool takes it as a constructor argument), so "no" costs one disabled bean, not a code branch.

**A capability may require another step-5 capability** (`db_query_tools` requires `db_metadata_tools` and
`authorizer`). Such a `requires` entry does **not** filter it out of the offering — offer it whenever everything
else it requires is satisfiable, and when it is selected, **turn the other one on and say so** in the same turn
("`db_query_tools` needs `authorizer` — added"). Ask the other one's own questions (a `name_input`, its
`options`) as if it had been picked — `authorizer` has none: its class is named at generation (step 9, fragments). A `protean.*` key in the same list is forced the same way and said the same way:
`db_query_tools` also sets `protean.mcp.strict-schema=true` — the tools rely on dispatch-time argument checks, and
their end-to-end test asserts the rejection.

AskUserQuestion caps 4 options per question, so make the offering **deterministic** rather than improvising a
split — that is what keeps an entry from silently vanishing:

1. Walk `capabilities:` **in file order** and keep those whose `requires` this configuration satisfies.
2. Drop `data_access` and `secured_mcp` (decided in step 3).
3. Ask the remainder in **chunks of 4, in that order**.
4. **State the total and the position up front** — "Extension capabilities that apply here — 6 of them, 1/2".
   Without the count the user cannot tell whether anything is still coming, which is the only real guard against
   dropping one.

Worked example, in-process + MCP enabled + data access (the common case): nine survive — `custom_mcp_tool`,
`builtin_tool_override`, `module_source_tools`, `db_metadata_tools`, `db_query_tools`, `code_rule`, `authorizer`,
`interface_spec_validator`, `unload_callback` → three questions, 4 + 4 + 1. (`db_metadata_tools` and
`db_query_tools` need `data_access`, so without data access both drop out → 4 + 3. `db_dialect`/`scope_admin` need `worker.db.auto-provision`,
`module_store_dialect` needs the jdbc module-store backend, so all three are filtered out.)
`worker.db.auto-provision` is not decided until step 7, so `db_dialect` and `scope_admin` are **never** offered in
this step. The provisioning-DB sub-flow there turns `db_dialect` on when the user picks a custom vendor, and
`scope_admin` is documentation that follows auto-provision (step 9).
`module_store_dialect` is in the same position — `module-store.backend` is a step 7 key — so it is never offered
here either: the store-DB sub-flow of step 7 turns it on.

Recount this list against the yaml rather than trusting the number written here — the count moves whenever a
capability is added, and a stale total is exactly the failure mode rule 4 exists to prevent.

### 6. Deployment infrastructure (one selection)
Ask **how far the generated project should carry its own deployment**. One question, four levels, each a
superset of the one before. Default **`container`** — it assumes nothing about the user's organisation or
hardware, and an image plus a compose file is useful anywhere.

| Level | Emits (all from `templates/infra/`) |
|---|---|
| `none` | nothing. `setup.sh` on a host is the whole story |
| `container` | `Dockerfile` · `docker-compose.yml` · `.env.example` · `.dockerignore` · `.gitattributes` · `docs/docker.md` · `docs/secrets.md` |
| `container + CI` | the above + `.github/workflows/ci.yml` · `docs/ci-cd.md` |
| `full` | the above + `.github/workflows/deploy.yml` · `.github/runner/{docker-compose.yml,.env.example}` |

`docs/secrets.md` comes with the first level that has a `.env`, because the compose file and `.gitignore` point
at it; its GitHub Actions half is pruned below `full`. Say one thing when the user picks `container + CI`: the
generated `ci.yml` sends `push: main` and manual runs to a **self-hosted** runner labelled `docker`, and the
runner kit is a `full` artifact — so at this level they register a runner themselves or switch `runs-on` to
`ubuntu-latest` (pull requests always run hosted). `docs/ci-cd.md` carries the same sentence.

**Say what the last level commits them to before they pick it.** `full` is not merely "more files": it deploys
to a **self-hosted runner's own host Docker**, and on a free-plan private repository there is **no approval
gate available** (branch protection, rulesets and Environment protection rules all return
`403 Upgrade to GitHub Pro`), so a green CI reaches production with no human confirmation. Offer the
`workflow_dispatch`-only variant — delete the `workflow_run:` block — to anyone who does not want that.

`full` needs two more typed inputs, asked only at that level:
- **repository URL** → `{{REPO_URL}}` (e.g. `https://github.com/<owner>/<repo>`). The runner registers against it.
- **deploy host id** → a short id for the one machine that deploys (lowercase letters, digits, `-`; e.g.
  `prod-1`). The runner name is **derived**, never typed: `{{NAME_KEBAB}}-<id>`. `runner/docker-compose.yml`
  registers every runner as `{{NAME_KEBAB}}-${RUNNER_HOST_ID}`, so a free-form name can never match and
  `deploy.yml` would refuse every deploy. Tell the operator both halves: put the id in that machine's runner
  `.env` as `RUNNER_HOST_ID`, and store the derived name as the `DEPLOY_RUNNER_NAME` Actions variable.
  Explain that `deploy.yml` compares that variable to `$RUNNER_NAME` and refuses to deploy on a mismatch, and
  that it is set in the GitHub UI, not in a generated file.

Two things this step CHANGES elsewhere, both easy to miss:

1. **`docker-compose.yml` means the APP once this level is ≥ `container`.** At `none`, a docker DB keeps
   today's behaviour and writes the vendor compose from `templates/db/` as `docker-compose.yml`. At
   `container` or above that name belongs to the app, so the same vendor compose is written as
   `docker-compose.db.yml` (what `setup.sh` starts on the host-run path), and the container path gets
   `docker-compose.local-db.yml` from `templates/infra/docker-compose.local-db.<vendor>.yml.template` — an
   OVERLAY that patches `depends_on` and `DB_HOST` onto the app service. Never emit the app and a database
   under the same name. Step 9 "DB infra" has the details, and the one case with no overlay (a provisioning DB).
2. **`.gitignore` gains `.env`/`.env.local`** (already marked `[OPTIONAL infra]` in `templates/gitignore.template`).

**Offer `full` only when the control plane is secured** (MCP OAuth = yes, so `SecurityConfig` is emitted). Without
it the app has no authentication at all — `/platform/**` answers anyone, with MCP on or off — and `full`
exists to put the app on a server. Stop at `container + CI` and say why; the README already calls that
configuration a local demo.

Skip the question entirely when it cannot apply: `h2` in-memory with no MCP surface has nothing to deploy.
Emitting infra is also independent of `protean.isolation.mode` — `worker`/`container` isolation describes where
MODULES run, not how the app itself is shipped. One combination does not work and step 8 warns about it:
`container` isolation needs the `docker` CLI and daemon, which the generated image does not carry.

### 7. Advanced options — WALK the surface, one functional GROUP at a time (interactive)
This step walks **`groups:` only**. A capability's own `options:` (e.g. `interface_spec_validator`'s
`amoeba.skeleton.*`) were
asked in step 5 with the capability that owns them — do not re-ask them here, the same way `data_access` and
`secured_mcp` are not re-offered in step 5.

Do not offer a single "accept all defaults" shortcut that skips the surface, and do not sample only a few groups.
**Walk EVERY applicable group** in `protean-options.yaml`, one group at a time, each headed by its own name — the
groups are the functional units (`ProteanProperties` nested classes). Keep each group's options within that group
(trace options under a "trace" question, mcp under "mcp", etc.); never mix groups into one question set.

Applicable groups, in order — cover all of them:
`admin` → `mcp` (sub-options + `debug`/`session`/`authorization`) → `bridge` → `gate` (details: approval,
signature) → `module` (+ `executor`) → `reconcile` → `module-store` → `trace` (+ `metrics`) → `worker`
(+ `container`/`db`/`sidecar`/`admin-auth`) **only if isolation is worker/container** (skip entirely otherwise)
→ **`module_classpath`** (always).
(`isolation` and the gate on/off + `mcp.enabled` + MCP OAuth were set in step 3; do not re-ask.)
The `mcp.authorization.*` keys are part of that decision: present them only when MCP OAuth = yes — without a
`resource` nothing publishes them — and the three `secured_mcp` writes anyway (`emit`) are shown as already set.

**`module_classpath` is not a `protean.*` group.** It is the file's third top-level section: host jars that exist
for the DEPLOYED MODULES, because a module deploys as source and `RuntimeCompiler` inherits `java.class.path`.
Its entries are keyed by `id`, carry only `build_deps`, and **never write an `application.yml` key** — do not
inject them under `protean:`. Present it last, headed as "what your deployed modules may import", so the user
sees it is a different question from configuring the library.

Per group: present its options (each showing its full property key + default + desc, split into ≤4-option
questions as needed), collect values, then move to the next group. The user may skip a group wholesale, but you
must offer every applicable group — do not stop after a few.

**Every option shown to the user MUST display its full property key**, formatted:
`protean.<group>.<key> — <desc> (default: <default>)`. The key is the record key in `protean-options.yaml`.
**Only the `<desc>` half is Korean** — the key and the default are quoted exactly as the yaml has them, because
that is the string the user will search for when they open `application.yml`. Respect `advanced: true` (only
surfaced here) and each option's `requires`. (AskUserQuestion caps 4 options per question — split a group across
multiple questions/calls when it has more than 4 keys.)

**Boolean options — the checkbox IS the value (checked = ON/true), not "change from default".** AskUserQuestion
cannot pre-check options, so present booleans in two buckets so each checkbox has an unambiguous direction. The
on-screen wording is Korean; **the semantics below are the rule and do not change with the wording**:
- **default-OFF booleans** → a "체크하면 켜집니다 (ON)" question — checked = true.
- **default-ON booleans** → a "체크하면 꺼집니다 (OFF)" question — checked = false; unchecked keeps the ON
  default. (This is the on-screen equivalent of a pre-checked box the user un-checks to turn off.)
Non-booleans (int/long/duration/string): a "check which to set" multi-select, then ask each chosen one's value
(typed) — checking only means "I want to override this default", then you collect the value. Enums: a selection
of the allowed values (default preselected in wording).

**★ A key marked `secret: true` in the yaml is NEVER collected or written as a literal.** Today that is
`protean.worker.db.admin-password`, `protean.bridge.secret` and `protean.worker.admin-auth.secret`. Ask only
whether to set it; the value itself goes in an environment variable named by the key's `env:` field, and
`application.yml` carries the placeholder (step 9). Typing it here would put a credential into `application.yml`
and into `ConfigMatchesSelectionTest.java` — two committed files. For the two shared secrets, recommend leaving
them unset: blank + enabled means protean generates one per JVM and injects it into the workers.
(`protean.gate.signature.keys` is the opposite case — trusted PUBLIC keys, meant to be committed and reviewed.)

**★ Choosing `protean.module-store.backend=jdbc` starts the STORE-DB SUB-FLOW — right there, before the next
key.** The store needs a `spring.datasource`, and nothing else asks for one unless data access was selected:
1. **Data access = yes** → the store uses the step 4 DataSource. Ask nothing; say so. If that vendor is a typed
   `other`, protean has no built-in store dialect for it: turn the `module_store_dialect` capability on (ask its
   class name; write `protean.module-store.dialect` = the id the fragment returns) and say so in the same turn.
2. **No data access** → ask step 4's two questions for the store's own DataSource — vendor (`mysql` /
   `postgresql` / `h2` / other) and connection (existing / docker; `h2`: mem / file) — and generate exactly what
   step 4 would: the `spring.datasource` block and the vendor's `driver_dep` (nothing else is needed — protean
   brings the jdbc starter at runtime scope). `other` turns `module_store_dialect` on as in 1.
   This DataSource is **not** data access. It does not force `in-process`, it does not satisfy a capability's
   `requires: data_access`, and it gets no `items` init — protean creates the store tables itself.
3. Offer `module_store_dialect` once more as a plain yes/no for a built-in vendor ("override the built-in DDL?",
   default no) — it is the only place the capability can be picked.
Two things to say when the sub-flow ends: the store's pool connects **at startup**, so this database has to be up
before the app (data access alone connects lazily); and `h2` + `mem` keeps nothing across a restart, which defeats
the store.
The `module-store` group is walked before `worker`, so auto-provision is not known yet. If it is turned on later
in this step with a **docker** provisioning DB while the store's DataSource is also **docker**, they are one
instance: the store uses the compose database `{{DB}}` of the provisioning DB's compose file, and no second
compose file is written. That needs the same vendor on both — step 8 blocks the mix.

**★ Turning on `protean.worker.db.auto-provision` starts the PROVISIONING-DB SUB-FLOW — right there, before the
next key.** Step 4 never ran for this project (data access forces in-process, auto-provision needs
worker/container), so nothing else asks which database the scopes are created in. Do NOT present
`protean.worker.db.dialect`, `admin-url` and `admin-username` as three typed keys: this sub-flow sets them.
Drive it from `provision_admin` in `reference/db-vendors.yaml`:
1. **Vendor** (selection) — `mysql` / `postgresql` (the built-in dialects; the answer is
   `protean.worker.db.dialect`) / custom. Custom ⇒ the user types the dialect id, the `db_dialect` capability is
   turned on (its fragment and `build_deps` — say so in the same turn), and the connection is `existing` with the
   whole admin JDBC URL typed. For a built-in vendor do **not** emit the `DbDialect` fragment, its companion
   test or the dialect key's `build_deps` line (`spring-jdbc`): all three on the dialect key are for a custom id.
   (Step 8's enum check accepts a custom id for this key when `db_dialect` is on.)
2. **Connection** (selection) — **docker** or **existing**.
   - docker: nothing more is typed. `admin-url` is the vendor's `admin_url` with `localhost` and its
     `default_port` (PostgreSQL: database `{{DB}}`), `admin-username` is `default_admin_username`, and the admin
     password is a generated throwaway (`{{ADMIN_PW}}`): 24 random characters from `[A-Za-z0-9]` and nothing
     else — it lands in a single-quoted SQL literal, a `${ENV:fallback}` placeholder and a Java string, and a
     quote, backslash, `$`, `:` or brace breaks one of them silently. The database itself takes the same
     `{{DB}}` / `{{PW}}` defaults a docker DataSource would (`db-vendors.yaml` header); they are not asked.
   - existing: the user types host, port, (PostgreSQL) the database the scope schemas will live in, and the admin
     username. **Host and port go into no committed file, as in step 4:** `admin-url`'s fallback is the vendor's
     URL with `localhost` and its `default_port` (PostgreSQL: the typed database) — publish-safe like
     `${DB_HOST:localhost}` — and the typed host and port come back in step 10 as
     `export WORKER_DB_ADMIN_URL=<…>` (at infra ≥ `container`: the value to put in `.env`). The database name and
     the admin username are written: step 8 checks the seed scopes against the username, and the README lists it
     among the names a scope must never take. (A custom dialect's typed URL is written whole, like an `other`
     DataSource's.) For **mysql** also ask whether anything else lives on that instance (default: no, it is
     dedicated to provisioning) — the answer picks which statements step 9 writes to `db/provision-admin.sql`.
     Say now that the server has to accept TLS: protean builds each scope's URL without parameters, so a MySQL
     server without TLS cannot serve auto-provision (the `admin_url` comment has the measurement). There is no
     no-TLS variant to offer. For **postgresql** ask whether the server accepts TLS (default yes): yes →
     `admin_url_existing` (`?sslmode=require`), no → `admin_url`. Either way say what `sslmode=require` does not
     reach: the scope URLs drop it, so the workers connect with `prefer` and fall back to plaintext on a server
     without TLS (measured) — making TLS mandatory for them is the server's job (`hostnossl … reject`, the
     `admin_url_existing` comment).
3. `protean.worker.db.admin-password` stays under the `secret: true` rule above — never typed. Do not ask
   "whether to set it" either: auto-provision requires it, so it is set.

Then continue the `worker` group with the remaining `db` keys (`scopes`, `allow-destroy`). Ask those two only
**after** the sub-flow and only when auto-provision is on — `allow-destroy` is a default-OFF boolean, but it
does not go into the same checkbox question as `auto-provision`, and with auto-provision off all six `db` keys
are inert and none is asked. An empty `scopes` answer is written as `[default]`, the name protean would imply
anyway: a module has to name its scope explicitly, and a README cannot show a name that is not in the file.

### 8. Validation + dependency resolution
After all selections (steps 3–7), run a **validation pass** over the full resolved set before writing anything.
Check, and fix or stop on each:
- **requires satisfied** — every selected option/capability's `requires` is met; force the companion on, or prompt
  for a missing required value (e.g. `gate.signature.required` ⇒ `gate.signature.keys` must be provided;
  `worker.db.auto-provision` ⇒ the provisioning-DB sub-flow of step 7 has set dialect, admin-url and
  admin-username; custom tool ⇒ `mcp.enabled`).
- **requires_when satisfied** — for every option carrying `requires_when`, evaluate each rule: when all its `when`
  conditions hold, the `needs` key must be set to a non-empty value. It cannot be auto-filled (it is an
  environment-specific path/identifier) → **prompt for it (typed), and block generation if still empty.**
  Options declared on a **capability** count here too, not just those under `groups:`. Watch credential pairs in
  particular (`protean.worker.db.admin-username` / `admin-password`): half a pair is the one case here that can
  produce **no error at all** — the feature registers nothing, silently — so it has to be caught at generation
  rather than when CI first gets a 401.
- **enum in range** — every enum value is one of its `allowed` values.
- **sidecar worker runtime needs its artifact (per track)** — `protean.worker.runtime=sidecar` replaces the
  bootJar-exploding embed runtime with an external artifact, and the required key differs by isolation mode:
  `worker` (process track) ⇒ **`worker.sidecar.jar`** (a flat `-worker` uber-jar; a Boot fat jar will not work —
  Maven Central carries one as the `worker` classifier, `protean-<ver>-worker.jar`, so the user need not build it
  with shadow), `container` ⇒ **`worker.sidecar.image`** (`ghcr.io/htcom-code/protean-worker:<ver>`, e.g.
  `:0.0.2`). The other key is inert for that track. Protean resolves this at the **first worker spawn (first
  deploy)**, not at startup — a missing value throws
  `IllegalStateException` there, so validate it here and let `setup.sh` re-check it before anything is deployed.
  `worker.sidecar.shared-api` (process track only) is optional; if set, every jar in it must exist before the
  server starts, which `setup.sh` checks. At generation a missing one is a **warning**, not a block: the support
  jar is built from the generated project (README `[sidecar ONLY]`), so it cannot exist yet. With
  `runtime=sidecar` + `container`, do **not** scaffold the bootJar step — the workers run the image, not this app.
- **a sidecar worker does not see this app** — it compiles a module against its own classpath only. The process
  track's is `worker.sidecar.jar` plus `worker.sidecar.shared-api`, which protean appends verbatim after the
  platform path separator (so several jars are `:`-joined, `;`-joined on Windows); the container track's is the
  image's `/app/*`, and it reads no `shared-api` at all (measured on 0.0.2). So a module that extends
  `{{PKG}}.support.BaseService` fails to compile at its first deploy — `worker module deploy failed: <id>`, an
  `isError` result over MCP and a `409` over REST, with the cause in neither the answer nor the host log — and so
  does one carrying `@Operation` without the swagger jar, which `interface_spec_validator`'s gate-2 rule makes
  every endpoint module carry. **Warn**, and keep the README's `[sidecar ONLY]` parts: process track — a jar of
  the support package, plus `swagger-annotations` when the module classpath has it, listed in
  `worker.sidecar.shared-api`; container track — a derived image `FROM <sidecar.image>` that copies the same jars
  into `/app/` (measured: the stock image fails such a module, the derived one deploys it). **Block**
  `runtime=sidecar` with deployment infra ≥ `container`: the image this skill builds carries neither the sidecar
  jar nor the support jar, so no worker of it can start a module.
- **no conflicts** — e.g. data access / shared beans / library modules with `isolation.mode` = worker/container
  (host beans can't be injected there); a `worker.*`/`bridge.*` value set while isolation is in-process (inert — warn).
  **`protean.bridge.auth-enabled` is the exception — it is never inert.** See the next rule.
- **the bridge endpoint is never left open** — `protean.bridge.auth-enabled: true` is written for EVERY
  selection (it is in `application.yml.template`; do not ask it, and assert it in `ConfigMatchesSelectionTest`).
  Why: the key's `desc` and `emit` in `protean-options.yaml`. **Block** a configuration that sets it to `false`
  unless `SecurityConfig` is emitted and still carries its `/__bridge/**` deny. **Block** `protean.worker.rpc-bridge`
  `true` with MCP OAuth under `worker` isolation: `SecurityConfig`'s deny refuses every worker→host call with 403,
  and opening that rule needs a credential the workers present to this app's filter chain — a design this skill
  does not have. Without MCP OAuth there is no `SecurityConfig`, and the bridge's own auth guards it. Under
  `container` isolation the key does nothing — protean 0.0.2's `ContainerWorkerIsolation` has no RPC bridge — so
  **warn** that it is inert there.
- **the image cannot resolve a local-only protean** — a coordinate on the mavenLocal path (step 2: a `-SNAPSHOT`
  one, or one the Central probe did not find) with deployment infra ≥ `container`: **block**. The Dockerfile
  resolves dependencies inside the build stage, which has no `~/.m2`, so the image build fails — and with it
  `docker compose up --build` and the CI image job. Offer infra `none`, or a coordinate Maven Central serves.
- **container isolation does not run inside the generated image** — `isolation.mode=container` with deployment
  infra ≥ `container`: **warn**. protean starts each worker with the `docker` CLI, and the image carries neither
  the CLI nor the daemon socket (mounting the socket would make the app equivalent to host root). The image
  still builds and the app still starts; module deploys fail. That combination runs on the host path
  (`./setup.sh`) only — say so here and in the README. `worker` isolation is fine in the image: its workers
  are JVMs inside the same container (measured) — with MCP OAuth, only together with `application-worker.yml`
  (next rule).
- **workers do not inherit `SecurityConfig`** — under `worker` or `container` isolation with
  `worker.runtime=embed` (the default) protean starts each worker from its own launcher
  (`ProteanWorkerLauncher` → `@EnableAutoConfiguration`, no component scan) with profile `worker` — under
  `worker` on this app's classpath, under `container` on the exploded bootJar. With MCP OAuth the security
  starters come along and `SecurityConfig` does not, so Boot's default chain answers protean's readiness probe
  (`GET /__admin/health`) with 401 and **every module deploy fails** — `worker health timeout: port N` under
  `worker`, `container worker spawn failed` under `container` — while the app starts and passes every smoke
  (both measured on 0.0.2). The `authorizer` capability alone does not count: it brings only
  `spring-security-core`, which has no filter chain (measured: its workers deploy without the file). For MCP
  OAuth write
  `src/main/resources/application-worker.yml` from `templates/application-worker.yml.template` — it switches the
  security auto-configuration off for the `worker` profile only — and keep its test in
  `ConfigMatchesSelectionTest`. Never asked. (Measured with the file, under both modes: the deploy reaches
  `ACTIVE`, the worker serves no `/platform/**`, and the module comes back after a restart.)
- **worker control calls are signed** — `protean.worker.admin-auth.enabled: true` is written whenever
  `isolation.mode` is worker or container (the block in `application.yml.template`; never asked; asserted). A
  worker listens on every interface — another container on the same network reaches it — and its
  `/__admin/deploy` compiles what it is sent. With the key on, protean signs its own calls and a worker answers
  every unsigned `/__admin` call except the health probe with 401 (measured). It is what guards a worker once
  `application-worker.yml` has taken Spring Security out of it. **Block** `false` with worker/container
  isolation; do not write it for in-process (no worker exists).
- **auto-provision = the SCOPE model (worker/container-only)** — `protean.worker.db.auto-provision=true` requires
  `isolation.mode` ∈ {worker, container}; **block** it for in-process. It requires `worker.db.dialect` ∈
  {mysql, postgresql, <custom id>} + admin creds (CREATE DATABASE/USER + GRANT for MySQL, CREATE SCHEMA/ROLE for
  Postgres). Under auto-provision, **each deployed module MUST declare a `scope`** that names a known, ACTIVE
  scope — seed one via `worker.db.scopes` (empty ⇒ implicit `default`) or the scope admin API. A scope-less
  module, an unknown/closed scope, or a scoped module routed to **in-process** is rejected at deploy/reconcile.
  Do NOT scaffold the "auto-provision forces capacity=1" behavior — packing is by scope up to
  `worker.modules-per-worker` (default 128). Scope teardown is operator-driven (detach/destroy) — there is no
  deprovision-on-undeploy flag; undeploy never tears down a scope.
  Four checks belong to the provisioning DB (the step 7 sub-flow):
  - **seed scope names** — **block** a `worker.db.scopes` entry that, after protean's own normalisation
    (lower-case, every character outside `[a-z0-9_]` becomes `_`), equals a name in
    `provision_admin.forbidden_scope_names` — `all` plus the vendor's list, with `{{ADMIN_USER}}` filled in, and
    `{{DB}}` (the compose database) only for a docker provisioning DB — on an existing server "every name already
    there" covers it, and `{{DB}}` may name a database on another server altogether. protean uses the name unprefixed as the database/schema AND as the account, and resets that
    account's password: a scope named after the admin locks provisioning out, one named `mysql` hands its
    account the grant tables.
  - **the JDBC driver** — add the vendor's `driver_dep` to `build_deps`. protean declares both drivers
    `optional`, so it does not arrive transitively and the admin connection has no driver without it; the
    workers of the embed runtime take theirs from the same classpath. A custom dialect names no coordinate:
    write `build.gradle.template`'s commented REQUIRED line instead (its GENERATOR) and **warn** that the first
    deploy fails until the user fills it in — as `admin DB credentials failed validation`, which names no driver
    (measured; the log has no cause either). With `worker.runtime=sidecar` the driver has to be inside the
    sidecar artifact already, which this skill cannot check — **warn**.
  - **container isolation + docker DB** — **force** `protean.worker.container.network={{NAME_KEBAB}}-db_default`
    and `protean.worker.container.db-host=` the DB container's name (`protean-{{NAME}}-mysql` /
    `protean-{{NAME}}-postgres`), and say so. The DB compose file publishes its port on `127.0.0.1` only, and on
    Linux a worker container cannot reach a loopback-published port through the default
    `host.docker.internal` (measured on Docker Engine 29: refused, while a port published on 0.0.0.0 or on the
    bridge gateway answers; Docker Desktop hides the difference). Joining the worker containers to the DB's
    compose network reaches the DB container directly and keeps the port off the LAN. Nothing is forced for an
    existing server — protean rewrites only `localhost`.
  - **deployment infra ≥ `container`** — the containerised app needs the admin connection handed in: keep the
    `[OPTIONAL auto-provision]` blocks (step 9), which make `WORKER_DB_ADMIN_URL` and
    `WORKER_DB_ADMIN_PASSWORD` required in `.env`. Say why: `application.yml`'s fallback URL is a `localhost`
    one — for the docker provisioning DB because that is where it listens, for an existing server on purpose
    (step 7: its host and port are in no committed file) — and inside a container that is the container
    itself. With a docker provisioning DB the app also joins
    that database's compose network (`[OPTIONAL provision-db network]`). Measured with `worker` isolation:
    modules deployed, and came back after a restart.
  - **an open control plane** — auto-provision with MCP OAuth = no: **warn**, beyond the generic open-surface
    warning. `/platform/scopes` and the `protean.scope_*` tools answer anyone who reaches the port, and with
    `worker.db.allow-destroy=true` that includes dropping a scope's database. Recommend leaving `allow-destroy`
    off in that configuration.
- **jdbc module-store is vendor-adaptive** — `protean.module-store.backend=jdbc` needs a DataSource; the store DDL
  is now vendor-adaptive via the `ModuleStoreDialect` SPI (built-in **h2 / mysql / postgresql**, auto-detected by
  DB product name or forced with `protean.module-store.dialect`). So H2/MySQL/PostgreSQL all work out of the box;
  a startup self-check rejects a wrong (VARCHAR-truncating) dialect. For another vendor (e.g. Oracle) the user
  registers a `ModuleStoreDialect` bean. (No longer H2-only — the CLOB limitation was fixed in protean.)
  Four checks belong to the store's DataSource (the step 7 sub-flow):
  - **a DataSource exists** — **block** `backend=jdbc` with neither data access nor a store DataSource; send
    the user back through the sub-flow.
  - **a typed `other` vendor has a dialect** — `module_store_dialect` must be on, or the app refuses to start
    (protean's detection is strict: an unknown product name fails fast instead of guessing H2 DDL).
  - **two docker databases are one instance** — a docker store DataSource plus a docker provisioning DB:
    **block** unless both are the same vendor. Then write ONE compose file (the provisioning DB's), point
    `spring.datasource` at its compose database `{{DB}}` / `{{PW}}`, and say so. Measured on MySQL: the store
    tables and the scope databases live side by side on that instance.
  - **a typed `other` vendor at infra ≥ `container + CI`** — **warn**: `ci.yml`'s `image` job starts a database
    container for mysql / postgresql only, and with the jdbc store the app does not start without its
    database — so that job fails until the user adds a database step for their vendor.
- **types** — typed numeric/duration values parse; names match `[a-z0-9_.-]` as appropriate.
- **package valid** — `{{PKG}}` is a legal Java package: dot-separated `[a-z_][a-z0-9_]*` segments, no segment is
  a Java reserved word.
- **module-facing deps satisfied** — every selected `module_classpath` entry's `requires` is met. `mybatis` needs
  the `data_access` capability (MyBatis binds to the host DataSource) — **block** without it. Also warn when a
  module-facing dep would be written as anything but `implementation`: `compileOnly` never reaches
  `java.class.path`, so the module fails to compile at its first deploy rather than at startup.
  **`requires` also runs the other way**: a capability may name a `module_classpath` entry, and then that entry is
  **forced on, not offered**. `interface_spec_validator` requires `swagger_annotations` because its generator emits
  `@Schema`/`@Operation` into every DTO and controller it writes, and its promotion-gate-2 rule then rejects a field
  that carries none — so without the jar every module deployed through `amoeba.define_interface` fails to compile at
  its first deploy. Resolve these before step 7 asks about `module_classpath` (it is the LAST thing step 7's group
  walk presents, not a step 5 question), and say the entry was forced rather
  than presenting it as still open.
- **annotations and the rule that requires them** — two **warnings** (never blocking; only the author knows what
  their rule will check):
  - `code_rule` selected **without** `swagger_annotations` — if that rule ends up requiring `@Operation`/`@Schema`,
    it becomes a rule nothing can satisfy: a module source that carries those annotations cannot compile at all
    without the jar, so the deploy fails at the compile gate rather than at the rule. Say so, and offer the jar.
  - `swagger_annotations` selected **without** `code_rule` — the annotations are then decoration. Nothing requires
    them, because the only rule shipped by default is `ForbiddenApiRule` (four banned calls, nothing about
    documentation). If the point was to guarantee documented interfaces, a `CodeRule` has to come with it.
    **Not** with `interface_spec_validator` and review gate 2 on (`protean.gate.review-enabled`, the default): its
    `InterfaceContractRule` is such a rule — a request mapping without `@Operation` is refused at deploy, measured
    (`… is a request mapping without @io.swagger.v3.oas.annotations.Operation`) — so say nothing.

  Do not overstate what the pair buys even when both are on: a bytecode rule can require an annotation to be
  **present**, but it does not compare the description text against any document published elsewhere.
- **authorizer needs authentication** — if the `authorizer` capability is selected but nothing authenticates the
  caller (no `mcp.authorization.resource` ⇒ no `SecurityConfig`, no security starters, no `issuer-uri`, no
  audience check), **warn**:
  every caller arrives as `caller == null`, so the fragment's `DEPLOY`/`UPDATE`/`DELETE`/`APPROVE` branch denies
  them all and module deployment over MCP stops working — `[PERMISSION_DENIED] authentication with an mcp.*
  scope is required for DEPLOY` (measured), while the REST admin API under `/platform/**` checks nothing at all.
  The README says both (its fourth warning) and shows the REST deploy a local demo can use. Offer one way out —
  add authentication (set `mcp.authorization.resource`, which forces the issuer prompt). Do **not** offer to
  relax `authorize()` to `Decision.allow()`: the README's warning, the fragment's header and its companion test
  all describe the deny-everything policy, so a relaxed one leaves each of them saying the opposite of what the
  sample does — and the local demo already has the REST deploy. Warning, not blocking: "deny everything" is a
  legitimate safe default for a local sample.
- **a module can be deployed** — protean takes a module over MCP (`/platform/mcp`) or over the REST admin API
  (`POST /platform/modules`). `protean.admin.enabled=false` removes the second: `/platform/modules`,
  `/platform/config`, `/platform/traces`, `/platform/shared-libs` and `/platform/scopes` answer 404, while
  `/platform/mcp` and `/platform/runtimes` stay (measured). The first is unusable with `protean.mcp.enabled=false`,
  with the `authorizer` capability and no MCP OAuth (the previous rule), and with
  `protean.gate.signature.required=true` — protean 0.0.2's MCP deploy has no signature field, so every MCP deploy
  answers `[GATE_FAILED] promotion gate signature failed: signature missing (signerKeyId/signature required)`,
  while a REST body carrying top-level `signerKeyId` and `signature` reaches `ACTIVE` (measured). **Block** any of
  those three together with `protean.admin.enabled=false`: nothing could deploy a module. Otherwise **warn**, and
  say what the README does about it:
  - `protean.mcp.enabled=false` — the REST admin API is the only way in and nothing authenticates it (MCP OAuth
    needs MCP). The README writes its fifth warning and the REST deploy.
  - `protean.gate.signature.required=true` with MCP on — modules go in over REST only, signed. The README swaps
    the MCP deploy for the signing procedure; protean's missing MCP signature field is protean's to fix.
  - `protean.admin.enabled=false` — MCP is the only management surface (`protean.list_modules` /
    `protean.get_module` / `protean.uninstall_module`); the README's REST state and scope commands give way to
    MCP calls.
  - `protean.gate.approval.required=true` — a deploy that passes the gates lands `PENDING_APPROVAL` and serves
    nothing until approved, over MCP `protean.approve_module {"id","approver"}` or REST
    `POST /platform/modules/{id}/approve?approver=` (`approver` is required — 400 without it). A pending module
    is missing from `protean.list_modules` and `GET /platform/modules`; only `protean.get_module` and
    `GET /platform/modules/{id}` show it (measured). Only a first install waits: an update of an approved module
    (`PUT /platform/modules/{id}`) goes straight to `ACTIVE` (measured). The README adds the approve step.
- **authentication without an authorizer** — if MCP OAuth is on (`mcp.authorization.resource` set) but the
  `authorizer` capability is **not** selected, **warn**: `SecurityConfig` lets a token carrying any of
  `mcp.read` / `mcp.write` / `mcp.admin` through to `/platform/mcp`, and protean's default authorizer allows
  every action — so a read-only token can deploy, update and delete modules over MCP (measured: a token carrying
  only `mcp.read` deployed a module to `ACTIVE`). (Every admin REST write needs `mcp.admin` in `SecurityConfig`
  regardless; only the MCP transport rests on the authorizer.) Recommend adding `authorizer`.
  Warning, not blocking: a sample whose every token holder is trusted may go without. The README then says so —
  write its second warning and the Security paragraph for "no `ModuleActionAuthorizer` was generated".
- **query tools without a server-side read-only layer** — if `db_query_tools` is selected and the step 4 vendor is
  `h2` or `other` (SQL Server, Oracle, …), **warn**: SQL Server and H2 have no read-only transaction, and an Oracle
  `PRAGMA AUTONOMOUS_TRANSACTION` function commits on its own, so the database account is the only boundary. Point
  at `DB_QUERY_URL` / `DB_QUERY_USER` / `DB_QUERY_PASSWORD` (a SELECT-only account). On any vendor, say the same
  when the database also holds an authorization server's tables. Warning, not blocking.

Produce a short **validation report** (OK / 경고 / 차단) **in Korean** — but quote every offending key, value,
class name and file path exactly as written, so the user can act on it. On a blocking error, do not generate —
go back and prompt for the fix. Then collect `build_deps`, `fragment`s, resolve the DB sub-flow, and **echo the
final resolved configuration** (option set + forced companions + deps + files to be written) for confirmation —
Korean prose around a verbatim list of keys, values and paths.

### 9. Generate
Substitute `{{NAME}}`, `{{PKG}}` (the package typed in step 1), `{{PKG_PATH}}` (=`{{PKG}}` with `.`→`/`),
`{{PORT}}` (the port typed in step 1), `{{COORD}}`, `{{VERSION}}`, and DB tokens `{{DB}}`/`{{PW}}`. Under
`worker.db.auto-provision` with a docker DB also `{{ADMIN_USER}}` / `{{ADMIN_PW}}` (=
`protean.worker.db.admin-username` and the generated throwaway admin password) — the init SQL quotes them, so a
token left unfilled creates an account literally named `{{ADMIN_USER}}` without any error. That docker DB takes
`{{DB}}` / `{{PW}}` too: they fill its compose file exactly as they do for data access.
`{{COORD_GROUP}}` is the group half of `{{COORD}}` (`org.htcom`); `build.gradle` uses it to limit `mavenLocal`.

**★ `{{COORD}}` IS `group:artifact` — WITHOUT THE VERSION.** Step 2 asks the user for a *coordinate* that
includes it (`org.htcom:protean:0.0.2`), so the two are not the same string and you must split before
substituting: `{{COORD}}` = `org.htcom:protean`, `{{VERSION}}` = `0.0.2`. Templates combine them themselves —
`build.gradle.template` writes `'{{COORD}}:{{VERSION}}'`, and `setup.sh.template` re-splits `{{COORD}}` with
`${COORD%%:*}` / `${COORD##*:}` to locate the mavenLocal pom. Substituting the full three-part coordinate yields
`org.htcom:protean:0.0.2:0.0.2` in `build.gradle` and a broken mavenLocal path in `setup.sh`.

**★ Placeholders the generator must fill that are NOT typed by the user**, listed here because each is a boolean
the templates branch on and an unset one silently reads as "false": `{{NAME_KEBAB}}`, `{{IS_SNAPSHOT}}`,
`{{HAS_DB_DOCKER}}`, `{{HAS_DB_EXTERNAL}}` (data access, or a DataSource that only backs the jdbc module-store,
whose connection mode is `existing` or `other` — never the provisioning DB of step 7, see `{{DB_VENDOR}}` below; this is
what arms `setup.sh`'s external-DB preflight, `deploy.yml`'s `DB_EXTERNAL` and the `[existing server]` notes),
`{{PROVISION_DB_EXTERNAL}}` (the provisioning DB of step 7 on an existing server with a mysql / postgresql
dialect — not a custom one, whose typed URL is the fallback), `{{ISOLATION}}`, `{{WORKER_RUNTIME}}`, `{{SIDECAR_*}}`,
`{{OAUTH}}`, `{{REPO_URL}}`, and three that keep the generated infra in step with the selection:
- `{{DB_VENDOR}}` — `mysql` | `postgresql` | `h2` | `other` | `none`: the vendor of the app's
  `spring.datasource` — step 4's, or the store-DB sub-flow's when only the jdbc module-store has one; `none` =
  no `spring.datasource`. Wherever the templates say "data access" about `DB_*`, a store DataSource counts.
  `ci.yml` and `deploy.yml` branch on it at run time. The provisioning DB of step 7 does **not** count: the app
  has no `spring.datasource` for it, so on its own `{{DB_VENDOR}}` stays `none`, `{{DB_PORT_DEFAULT}}` stays
  empty and `{{HAS_DB_EXTERNAL}}` stays `false` (that preflight checks `DB_PASSWORD`, which this path does not
  have — the admin password is covered by `{{SECRET_ENVS}}`).
- `{{DB_PORT_DEFAULT}}` — the vendor's `default_port` from `db-vendors.yaml` (`3306` / `5432`); empty for `h2`,
  `other` and `none`. It is the `DB_PORT` fallback everywhere, so a PostgreSQL project is never handed 3306.
- `{{DB_COMPOSE_FILE}}` — the compose file that holds ONLY the database for the host-run path of `setup.sh`:
  `docker-compose.yml` at step 6 `none`, `docker-compose.db.yml` at `container` or above; empty without a docker DB.

Engine:
- **line endings** — write every generated text file with **LF**, whatever the template's checkout has. A
  Windows checkout with `core.autocrlf` hands you CRLF templates; copied byte for byte, `setup.sh` and `gradlew`
  then start with `#!/usr/bin/env bash\r` and fail on Linux as `bad interpreter`, and `.gitattributes` is only
  emitted from the `container` level up. The one exception is `gradlew.bat`: Gradle's `wrapper` task writes it
  with CRLF, `cmd.exe` wants it that way, and `.gitattributes` pins it to CRLF — leave it as Gradle wrote it.
- **`GENERATOR:` notes and markers never reach the project** — a template comment addressed to you
  (`GENERATOR: …`, `[OPTIONAL …]`, `[… ONLY]`, `<<…>>`) is an instruction: act on it, then delete the note, so
  the generated file does not name skill files or choices the user never saw.
  "Delete the note", case by case: a note that stands alone → the whole comment. A tag in front of a
  reader-facing comment, or of code that branches at run time (`setup.sh`, `ci.yml`, `.gitignore`) → the tag and
  the sentence addressed to you, nothing else (`ci.yml`'s "nothing in this file is pruned by hand" is about its
  steps, not about that note). The bracketed tag that opens a template's first comment (`[ALWAYS GENERATED]`,
  `[COMMON SUPPORT]`, `[CAPABILITY: …]`, `[worker.db.auto-provision + …]`) goes with any sentence about where
  or when the file is emitted. And a reader-facing comment that cites a skill file (`db-vendors.yaml`,
  `protean-options.yaml`, a `*.template` name) keeps its point and loses the citation: name the generated file
  that carries the value (`application.yml`, `docker-compose.yml`) instead. The skill's own name in a header
  (`setup.sh`'s "Generated by nz-amoeba-make") is provenance, not a citation — keep it.
- **`application.yml`** — start from `templates/application.yml.template` (minimal base) and **inject every set
  `protean.*` key** grouped under `protean:`, plus the `spring.datasource` block for the chosen vendor (data
  access or the jdbc module-store). A
  `requires_when` `needs` key that is **not** `protean.*` goes into its own top-level block, never under
  `protean:` — e.g. `spring.security.oauth2.resourceserver.jwt.issuer-uri` lands under `spring.security`.
  **The same rule governs a capability's `options:`**: `interface_spec_validator`'s keys are `amoeba.skeleton.*` /
  `amoeba.interface.*`, so they form a top-level `amoeba:` block. Putting them under `protean:` binds nothing —
  the `@Value`/`@ConfigurationProperties` lookups would silently see defaults and the app would start looking
  correct. Write the issuer
  as `${OAUTH_ISSUER_URI}` **with no fallback** (an unset value must abort startup) while every
  *advertised* placeholder keeps a fallback.
  **★ `spring.datasource.password` FOLLOWS THE CONNECTION MODE, and getting it wrong commits a live credential.**
  docker ⇒ `${DB_PASSWORD:{{PW}}}` (a value the skill generated and also wrote into the compose file — throwaway,
  and the two must agree). **existing / other ⇒ `${DB_PASSWORD}` with NO fallback**, because there the
  password belongs to a server that already exists (step 4 does not even ask for it). `prototype/nz_trilo` was generated with
  `password: "${DB_PASSWORD:<typed-password>}"` while `prototype/nz_ammon` — same skill, same `existing` path — got
  `${DB_PASSWORD}`. One spec, two results, which is what `db-vendors.yaml`'s note now closes. (Nothing leaked:
  nz_trilo is not a git repository and nz_ammon, which is tracked, carries the safe form. The point is that which
  form you get was left to judgment.)
  ⚠ And do NOT present no-fallback here as the OAUTH_ISSUER_URI guarantee: `spring.datasource.*` is bound by the
  `@ConfigurationProperties` Binder, which leaves an unresolved `${...}` as a literal string, and Hikari connects
  lazily — so an unset `DB_PASSWORD` starts the app cleanly and fails at the FIRST QUERY. Say that wherever you
  write the key — except with the jdbc module-store, whose pool opens at startup: there a wrong or missing `DB_*`
  stops the app with `Failed to obtain JDBC Connection` (measured). Never hardcode a host or port into an advertised value: write
  `mcp.authorization.resource` as `http://${SERVER_HOST:localhost}:${SERVER_PORT:{{PORT}}}/platform/mcp`, and keep
  the template's `server.port: ${SERVER_PORT:{{PORT}}}` so the bind port and the advertised port cannot drift
  (`SERVER_PORT` is the exact name Spring relaxed-binds to `server.port` — see the template's comment). Unset
  keys are omitted (library default) — optionally leave the most relevant as commented edit-points.
- **`build.gradle`** — from the template: always `org.htcom:protean:<ver>` + `spring-boot-starter-web`; add each
  collected `build_deps` (e.g. jdbc + vendor driver, networknt for strict-schema, security for OAuth). Keep the
  `module_classpath` deps in the template's **separate `[module-facing host classpath]` block**, not mixed into
  the host app's list — the reader must be able to tell "this app uses it" from "a deployed module imports it".
  When no entry beyond `rest_mvc` is selected, keep the block's header and end it with one line saying this
  selection adds nothing beyond `spring-boot-starter-web` above.
  Write every module-facing dep as `implementation` (never `compileOnly` — it would not reach `java.class.path`).
  For
  `isolation.mode=container` **with `worker.runtime=embed`**, uncomment `tasks.named('bootJar') { archiveClassifier
  = 'boot' }` (the container track auto-detects `build/libs/*-boot.jar` by that literal suffix). With
  `runtime=sidecar` the bootJar is not used — add the shadow plugin instead only if the user builds the flat
  `-worker` sidecar jar themselves.
- **common-support package (always)** — copy the five main `templates/support/*.template` into
  `src/main/java/{{PKG_PATH}}/support/`, keeping their class names. These are **not** capability-gated: every
  sample gets them, all four behaviours empty/pass-through, so that adding a cross-cutting concern later is a
  one-file edit instead of a wiring exercise. Their test, `SupportWiringTest.java.template`, goes to
  `src/test/java/{{PKG_PATH}}/support/` (name kept): the filter passes requests on unchanged and sits between
  protean's tracing and Spring Security, the interceptor reaches a route registered at runtime the way protean
  registers module routes, no `@EnableWebMvc`, and `BaseMapper`/`BaseService` stay free of abstract methods and
  mutable statics. When you later fill a hook, its test is where the new behaviour goes.
  - `BaseService` (abstract, empty) and `BaseMapper` (interface, empty) — supertypes a deployed module's service
    and Mapper extend. They must live in the HOST app: a module deploys as source and `RuntimeCompiler` inherits
    `java.class.path`, so a supertype it names has to resolve there. Tell the user to extend them from module
    sources — and under `worker.runtime=sidecar` say what step 8's "a sidecar worker does not see this app" says.
  - `CommonFilter` (`OncePerRequestFilter`, `@Order(HIGHEST_PRECEDENCE + 20)`) — sits after protean's
    `CorrelationIdFilter`/`RequestTraceFilter` and **before** Spring Security, so it sees every request including
    the ones security rejects, but has no Principal.
  - `CommonInterceptor` (`HandlerInterceptor`) + `WebSupportConfig` (`WebMvcConfigurer` that registers it) — the
    MVC-layer counterpart: runs after authentication, sees the Principal and the matched handler, and **reaches
    deployed module routes** because `DynamicEndpointRegistrar` registers them on the host's
    `RequestMappingHandlerMapping` bean. protean ships no `WebMvcConfigurer`, so there is nothing to conflict
    with — and never add `@EnableWebMvc`, which would switch off Boot's MVC autoconfiguration.
  - Add a `Class.forName("{{PKG}}.support.BaseService")` line to `<<fragment-checks>>`.
- **fragments** — copy each selected `templates/fragments/*.template` into `src/main/java/{{PKG_PATH}}/`, rename
  to a real class — the typed name when the capability has `name_input`, otherwise one you choose after what it
  does (`McpScopeAuthorizer`), never `Example*` — and substitute names. A key carrying **`test_fragment`** also emits that one into
  `src/test/java/{{PKG_PATH}}/` — **keep its class name** (unlike a main fragment): the test asserts a structural
  guarantee, not a project-specific policy, so there is nothing to rename it after. Today that is
  `protean.mcp.authorization.resource` → `ResourceServerOnlyTest`, which pins that this app **verifies tokens and
  never issues them** — a guarantee that lives in what the app does not carry, so no reading of the main sources
  can confirm it — and that every admin REST write takes `mcp.admin` (that path never reaches the authorizer). The
  latter needs `spring-security-test`, which is why the key's `build_deps` carry it.
- **companion tests** — every single fragment's record also carries **`companion_test`**: its unit test,
  `templates/fragments/<Fragment>Test.java.template`, emitted to `src/test/java/{{PKG_PATH}}/` and — the opposite
  of `test_fragment` — **renamed with the fragment**: when `ExampleAuthorizer` becomes `ScopePolicy`, the test
  becomes `ScopePolicyTest` (class and file) and every `ExampleAuthorizer` in it becomes `ScopePolicy`. Emit one
  test per emitted fragment (DbDialect is named by two records — still one test). The tests are vendor- and
  name-neutral on purpose, but **a behaviour change you make to a fragment is a change to its test**, in the same
  step — each template's header says which rows:
  - the user asked for a different `authorizer` policy (`Decision.allow()` for some actions — step 8 never offers
    it) → change those rows of the authorizer test's `callers()`, keeping the DEBUG and unauthenticated rows unless
    those were opened too, and reword every README sentence that says the policy refuses those actions;
  - `authorizer` with `protean.mcp.debug.enabled=true` → follow the `DEBUG` GENERATOR notes of the fragment and of
    its test: DEBUG opens to `mcp.admin`. protean refuses `debug.*` by itself while the flag is off, before the
    authorizer is asked (measured), so a refusing branch is reached only with the flag on — every debug tool
    refused, under a message about a flag that is not off;
  - `custom_mcp_tool` generated READ-only (its `GENERATOR:` note) → the test expects `READ` and a read-only hint;
    a different `call()` → rewrite the echo test, keep the contract tests;
  - `builtin_tool_override` wraps another tool → the test's `TARGET` is the same string;
  - `code_rule` / `db_dialect` / `module_store_dialect` adapted beyond the example → adjust the rows the header
    names, never delete the safety checks (detach keeps data, create drops nothing, unbounded descriptor text).
- **`emit` instructions** — a key or capability carrying `emit` names config that must be written even though its
  library default is empty. `secured_mcp` requires `authorization-servers: ["${OAUTH_ISSUER_URI}"]`,
  `scopes-supported: [mcp.read, mcp.write, mcp.admin]` and `bearer-methods-supported: [header]`.
  `SecurityConfig` gates on exactly those three scope names, so leaving them unadvertised ships a discovery
  document a client cannot act on; `ResourceServerOnlyTest` fails if you skip them. **No test catches a missing
  `authorization-servers`** — that test injects its own value — but without the line the discovery document
  has no `authorization_servers` at all (measured), a client cannot find where to get a token, and the generated
  CI/deploy smoke step that compares it to the issuer fails.
- **fragment bundles** — a capability carrying `fragment_bundle` emits a whole `templates/fragments/<dir>/` at
  once. Four rules, each the opposite of a single fragment's:
  - each member goes to `src/<main|test>/java/{{PKG_PATH}}/<sub-package>/` per its `to:`, **not** flat into
    `{{PKG_PATH}}/`;
  - **do NOT rename the classes.** Members reference each other by name and by import, so a rename breaks the
    bundle. `rename: false` says so explicitly;
  - substitute `{{PKG}}` in both the `package` line and the cross-member imports (`{{PKG}}.<sub>.X`);
  - a member whose `when:` is unmet is **skipped, and the rest still emit** — the bundle degrades to its
    dependency-free core rather than dropping wholesale.

  Add one `Class.forName` line per bundle to `<<fragment-checks>>` (the representative class, e.g.
  `{{PKG}}.interfacedef.InterfaceSpecValidator`), and remember the bundle's test members run under
  `./gradlew test` alongside `ConfigMatchesSelectionTest`.
- **DB infra** — DB docker path: `docker-compose.yml` from `templates/db/*`. Its `init/*.sql` depends on the
  DataSource's PURPOSE: a **data-access** DataSource gets `init/01-schema.sql` (the `items` table); a DataSource
  that only backs the **jdbc module-store** does NOT (Protean creates its own store tables) — omit the items init.
  H2 data-access: `schema.sql`. existing/other: none.
  The **provisioning DB** (step 7, docker) uses the same vendor compose template and the same file-name rule
  below, and its `init/` holds `00-provision-admin.sql` only. An existing provisioning server gets no compose and
  no `init/`, but `db/provision-admin.sql` (the provisioning-admin bullet below).
  ⚠ **That file NAME is only for step 6 `none`.** At `container` or above, `docker-compose.yml` is the APP's
  file, so write the same `templates/db/*` compose (and its `init/`) as **`docker-compose.db.yml`** — it is what
  `setup.sh` starts for the host-run path (`{{DB_COMPOSE_FILE}}`). The overlay cannot play that part: it patches
  the `app` service, the base file's `:?` guards fire when the two are read together, and its account comes from
  `.env` rather than from the docker fallback in `application.yml`. For the CONTAINER path also write
  `docker-compose.local-db.yml` from `templates/infra/docker-compose.local-db.<vendor>.yml.template`. That overlay
  carries no `init/` mount (see its comment on why a directory bind breaks the entrypoint) — put seed SQL in a
  single-file mount. Both publish the same host port: say in the README that one or the other runs, not both.
  **Do not write the overlay when there is a docker provisioning DB.** Write `docker-compose.db.yml` alone and
  prune the `[OPTIONAL local-db]` blocks as for any project without the overlay (each note says what a
  provisioning database gets instead). The app container reaches
  that instance over its compose network instead: keep `[OPTIONAL provision-db network]` in
  `docker-compose.app.yml.template` (both halves), and fill `.env.example`'s `WORKER_DB_ADMIN_URL` with the
  vendor's `admin_url` using the database **container's** name as host (`protean-{{NAME}}-mysql` /
  `protean-{{NAME}}-postgres`) and `WORKER_DB_ADMIN_PASSWORD` with `{{ADMIN_PW}}`. When the jdbc module-store
  shares that instance (step 8), `.env.example`'s `DB_HOST` is the same container name, `DB_USER` is `{{DB}}`
  and `DB_PASSWORD` is `{{PW}}` — throwaway values `docker-compose.db.yml` already carries; left empty, the
  `:?` guards stop `docker compose up` on a file the user only copied (measured). Tell the user the
  order: `docker compose -f docker-compose.db.yml up -d --wait`, then `docker compose up -d --build` — the
  network is external, and compose refuses to start without it.
- **deployment infra (step 6)** — copy from `templates/infra/` per the chosen level, mapping filenames:
  `Dockerfile.template` → `Dockerfile`, `dockerignore.template` → `.dockerignore`,
  `gitattributes.template` → `.gitattributes`, `env.example.template` → `.env.example`,
  `docker-compose.app.yml.template` → `docker-compose.yml`, `workflows/*.template` → `.github/workflows/*`,
  `runner/docker-compose.yml.template` → `.github/runner/docker-compose.yml`,
  `runner/env.example.template` → `.github/runner/.env.example`, `docs/*.md.template` → `docs/*.md`.
  Substitute `{{NAME}}`, `{{NAME_KEBAB}}` (= `{{NAME}}` with `_`→`-`; it names containers, volumes and the
  compose project), `{{PKG}}`, `{{PORT}}`, `{{DB}}`, and at the `full` level `{{REPO_URL}}`.
  Things to get right:
  - **★ THE INFRA FOLLOWS THE SELECTION — fill `{{OAUTH}}` / `{{DB_VENDOR}}` / `{{DB_PORT_DEFAULT}}` /
    `{{HAS_DB_EXTERNAL}}` in every infra file, and prune two markers.** `ci.yml`, `deploy.yml` and the Dockerfile `HEALTHCHECK` branch on the
    filled values at run time (readiness, the discovery smokes, the database container, which `.env` keys are
    required), so do not hand-edit those. Compose cannot branch, so there you prune:
    `[OPTIONAL secured MCP]` — without MCP OAuth delete the `OAUTH_ISSUER_URI` block;
    `[OPTIONAL server DB]` — keep the `DB_*` block for mysql / postgresql, keep only `DB_USER` / `DB_PASSWORD` for
    a typed `other` vendor, delete it for `h2` or no `spring.datasource`. The markers sit in
    `docker-compose.app.yml.template`, `env.example.template`, `docs/docker.md.template` and
    `docs/secrets.md.template`. A `:?` guard left on a value the app never reads makes the operator invent one;
    an unfilled `{{OAUTH}}` makes CI wait for a discovery document that is never published.
    The same four files (and `deploy.yml`) carry more, pruned the same way:
    `[OPTIONAL auto-provision]` — keep only with `worker.db.auto-provision`;
    `[OPTIONAL provision-db network]` — keep only with a **docker** provisioning DB (it also marks `deploy.yml`'s
    "Check the provisioning database is up" step and `docs/ci-cd.md`'s "Before the first deploy");
    `<<secret-envs>>` — one line per name in `{{SECRET_ENVS}}` other than `WORKER_DB_ADMIN_PASSWORD`, so a
    secret the host path checks in `setup.sh` is also required on the container path. In the compose file
    that is `NAME: ${NAME:?set NAME in .env}`; in `.env.example` an empty `NAME=`; in `deploy.yml` the job
    `env:` line `NAME: ${{ secrets.NAME }}` and `required_secrets="$required_secrets NAME"` — never a line in
    `.env`, which passes the value through the shell and compose's `.env` parser (`$`, backticks, quotes and
    surrounding spaces change; measured); a row in `docs/docker.md` and `docs/secrets.md`. `ci.yml` needs none of
    them: its smokes never deploy a module, and protean reads these values only then.
    `<<callback-envs>>` — one line per environment variable `amoeba.deploy-callback.headers` references
    (`PRIVATE-TOKEN: ${GITLAB_TOKEN:}` names `GITLAB_TOKEN`), with no `:?` anywhere: the webhook fails open, and a
    missing token must not stop the container. Unset, the header goes out empty (measured: the call arrives and
    `callbackStatus` reads `sent (HTTP 200)` when the endpoint takes it); an endpoint that refuses it shows up as
    `callbackStatus`. compose `NAME: ${NAME:-}`, `.env.example` an empty `NAME=`, `deploy.yml` the job `env:` line
    only (not required), a row in `docs/docker.md`, and at `full` one in `docs/secrets.md`'s Actions table.
    `[h2 file ONLY]` — with an h2 DataSource in `file` mode (data access, or the jdbc module-store's own) the
    file under `/app/data` gets a named volume: the mount and the volume in compose, `/app/data` in the
    Dockerfile's `mkdir` (a named volume takes its mount point's ownership from the image), a row in
    `docs/docker.md`'s "Volumes". Without it the database lives in the container's own layer, and every recreate
    — `down`, an `up --build` — loses it, jdbc-stored modules included.
    `[existing server]` — with `{{HAS_DB_EXTERNAL}}` true and a mysql / postgresql DataSource (a typed `other`
    vendor has no `DB_PORT` line to change) `DB_PORT` loses its fallback, like `DB_HOST`: empty in
    `.env.example`, `:?` in compose, `none` / required in `docs/docker.md` and a row in `docs/secrets.md`
    (`deploy.yml` reads `DB_EXTERNAL` at run time instead).
    `[existing provisioning server]` — with auto-provision on an existing server there is no
    `docker-compose.db.yml` and no admin-password fallback, while the admin URL's fallback is still a `localhost`
    one (step 7): `.env.example` leaves both `WORKER_DB_ADMIN_*` lines empty, and each note says what else goes.
    `[custom dialect]` — a custom dialect's fallback is the typed URL instead: `.env.example` carries that URL,
    and the notes say what to reword.
  - **`docs/*.md` are written for the top of their range — prune them to the level.** `docs/docker.md` and
    `docs/secrets.md` (from `container`) and `docs/ci-cd.md` (from `container + CI`) each open with a
    `GENERATOR` comment listing what to delete without MCP OAuth, without a `spring.datasource`, and below
    `full` (`[full ONLY]`: the deploy workflow, the runner kit, the GitHub Actions secrets). Follow it, then
    read the result once as the operator would: it must not mention a file this level did not write (a note
    that says one was NOT written — the "No local database" notes — is not such a mention).
  - **Two selections change sentences that carry no block marker**, in the infra files and the docs alike
    (`docker-compose.app.yml.template`, `env.example.template`, `Dockerfile.template`, `setup.sh.template`,
    `application.yml.template`, `gitattributes.template`, `ci.yml.template`, `docs/*.md`, the README):
    **jdbc module-store** — (a) "Hikari is lazy / the app starts without the database / it fails at the first
    query" is false: the store opens its pool at startup, and a wrong or missing `DB_*` stops the app with
    `Failed to obtain JDBC Connection` (measured). (b) "the module-store volume holds the deployed modules /
    `down -v` discards every deployed module" is false: they live in the database. Keep the volume, the
    image's `PROTEAN_MODULESTORE_DIR` and the mount (inert, and they let the store be switched back) and
    reword the sentences. `docs/docker.md`, `docs/secrets.md` and the `docker-compose.local-db.<vendor>.yml`
    overlays carry `[jdbc module-store]` notes with the wording; elsewhere write "the jdbc module-store connects
    at startup, so a wrong or missing value stops the app" and "unused with the jdbc module-store — modules are
    kept in the database". (c) When the store's
    DataSource is the only one (no data access), "its schema is applied by a human / no tool runs DDL / apply a
    module's schema yourself" is false for it: no module uses that database, and protean creates its store
    tables at startup. Write "protean creates its module-store tables at startup — nothing to apply by hand";
    `setup.sh`'s DDL reminder is one of these (its branch is the one this project takes).
    **no MCP OAuth** — nothing is advertised: there is no `protean.mcp.authorization.resource`, no discovery
    document and no `OAUTH_ISSUER_URI`. A comment that explains a value through them ("the advertised address",
    "discovery hands MCP clients…", "unlike `OAUTH_ISSUER_URI`…", "`SecurityConfig`…") is reworded to what is
    left — `SERVER_PORT` is the bind port and the published port — or loses that clause. A sentence that names
    them as the way to ADD protection stays — the `authorizer` fragment's header and PRECONDITION, the README's
    fourth warning: it tells the reader what to regenerate with, not how this sample works. `SERVER_HOST` stays
    in every file; where a comment calls it the advertised hostname, say that nothing in an unsecured sample
    reads it.
    **These rewordings stop at a run-time branch.** `setup.sh` and `ci.yml` serve both selections from one
    file, so the branch this project does not take stays as written, code and comments alike (the
    `OAUTH_ISSUER_URI` check in `setup.sh`, the secured smokes in `ci.yml`). Reword only comments and messages on values
    that are live in this project — and the `SERVER_HOST` sentence above wherever it sits outside such a branch.
    A comment ahead of the branch, on a step this project runs, is live: `ci.yml`'s "(the pool is lazy)" above
    its vendor `case` takes the jdbc module-store wording.
  - **Drop every `[db_query_tools ONLY]` block when that capability is not selected** — `env.example.template`,
    `docker-compose.app.yml.template` and `docs/docker.md.template` carry one each, like the README's.
  - **★ PRUNE EVERY `[OPTIONAL local-db]` BLOCK WHEN NO OVERLAY IS EMITTED.** `docker-compose.local-db.yml` is
    written only for a **docker-managed** database at infra ≥ `container`. For an existing server, `h2`, `other`,
    a docker provisioning database, or no data access at all, the overlay does not exist — but four templates reference it anyway, and they are
    marked `[OPTIONAL local-db]` so you can find them: `workflows/deploy.yml.template`,
    `docker-compose.app.yml.template`, `env.example.template`, `docs/docker.md.template` (each carries the
    replacement text in its own comment). **`deploy.yml` is the one that is not merely cosmetic**: the reference
    is a `type: choice` OPTION, so it is selectable, and an operator who picks it runs `docker compose -f
    docker-compose.yml -f docker-compose.local-db.yml` against a missing file — the deploy fails at the compose
    step, on the production host, after CI went green. Delete that option line.
  - **★ RENAMED FRAGMENTS MUST BE RENAMED EVERYWHERE, NOT JUST IN THEIR OWN FILE.** A single `fragment` is
    renamed to a real class (step 9), but other files refer to those classes in prose, in code and in
    `<<fragment-checks>>`. After emitting, grep the generated tree for the template placeholder names
    (`ExampleTool`, `ExampleToolOverride`, `ExampleAuthorizer`, `ExampleCodeRule`, `ExampleUnloadCallback`,
    `ExampleDialect`, `ExampleModuleStoreDialect` — a word-boundary match, so `ExampleTool` does not hit
    `ExampleToolOverride`) and replace each with the name you actually used. The references that compile: each
    fragment's **companion test** (class name and body), and the `db_query_tools` bundle's
    `QueryToolRegistrationTest`, which imports and instantiates `ExampleAuthorizer` (`QueryToolSupport` and
    `QueryToolsMcpEndToEndTest` name it in comments). A leftover placeholder name is a reference to a class that
    does not exist — and `./gradlew test` in step 10 fails on it. (`fragment_bundle` members are the opposite:
    `rename: false`, so never rename those classes.)
  - **`{{...}}` is not always a placeholder.** `ci.yml` contains `{{.State.Health.Status}}`, which is docker
    inspect's Go template. Skill placeholders are `{{UPPER_SNAKE_CASE}}` only — copy anything else verbatim.
  - **★ FINISH BY SEARCHING FOR WHAT YOU DID NOT FILL.** After the last file is written, grep the generated tree
    for `\{\{[A-Z][A-Z0-9_]*\}\}` and treat every hit as a generation error — fill it or stop, never hand over a
    tree that still has one. (The Go template above starts with a dot, so it does not match.) An unfilled token
    is rarely loud: it becomes a database account, a compose project name or a shell value of that literal text.
  - **Do not "simplify" the load-bearing parts.** Each is a comment explaining a failure that is otherwise
    silent: no `java -jar`, `jmods` removed in the build stage, no `services:`/`--network host` in CI,
    `overwrite: true` on the artifact uploads, the deploy-host label plus `$RUNNER_NAME` self-check, the
    `workflow_run.event == 'push'` and `head_repository` conditions on the deploy job, the smoke
    hitting `SERVER_HOST` rather than `localhost`, and identical numbers on both sides of `ports`.
  - **Tell the user what only a human can do**: `git update-index --chmod=+x gradlew setup.sh` (a mode bit
    `.gitattributes` cannot fix), and — at `full` — registering the Actions Secrets/Variables listed in
    `docs/secrets.md`, including `DEPLOY_RUNNER_NAME`.
- **provisioning admin (D5)** — when `worker.db.auto-provision=true`, write what the step 7 sub-flow decided:
  `protean.worker.db.dialect`, `admin-username`, **`admin-url` as `"${WORKER_DB_ADMIN_URL:<the url>}"`** (quoted —
  the URL carries `:` and `?`; `<the url>` is step 7's `localhost` one for docker and an existing server alike —
  for the latter so that its host and port stay out of the repository — and the typed one for a custom dialect;
  the fallback serves the docker host-run path, and every other run sets the variable), and the password as a
  placeholder —
  `${WORKER_DB_ADMIN_PASSWORD:{{ADMIN_PW}}}` on the docker path (a generated throwaway that must match the init
  SQL), `${WORKER_DB_ADMIN_PASSWORD}` with no fallback for an existing server (its env name then goes into
  `{{SECRET_ENVS}}`). The docker fallback is the one deliberate exception to step 7's `secret: true` rule: the
  value is generated here, never typed, and it only opens the throwaway docker database whose init SQL carries
  the same literal — the same standing as the docker DataSource's `{{PW}}`.
  docker ⇒ generate `init/00-provision-admin.sql` from the vendor's `init_template`, next to the DB compose
  file. The privileges it grants are the measured minimum (MySQL: the database-level privileges + CREATE USER;
  PostgreSQL: CREATEROLE + CREATE on the database) — do not widen them to `ALL`, and do not drop the PostgreSQL
  `GRANT CREATE ON DATABASE` line: without it the first scope fails with "permission denied for database".
  existing ⇒ write `db/provision-admin.sql` from `templates/db/provision-admin.existing.sql.template`: the
  vendor's `provision_admin.<vendor>.statements` **verbatim** with its `warning` as comments; for MySQL when the
  user said the instance is shared, `shared_instance.statements` with **all** of `limits` instead. Fill
  `<admin-username>` and (PostgreSQL) `<database>`, and leave `<admin-password>`: the password is never typed
  into the skill, and the file is committed. Keep the template's guard for the vendor — it stops the script while
  the placeholder is still there, so the file run as is cannot create an account with a password the repository
  shows. Do not compose a GRANT yourself and do not shorten the limits —
  they are what was measured, including the parts that do not hold. Step 10 points at the file and prints the
  warning (shared instance: the limits) in the session as well. A custom dialect gets no file (there are no
  statements for it). Never leave admin creds that don't exist on the target DB.
  A sidecar overlay never carries the provisioning admin: with a docker provisioning DB no overlay is written
  ("DB infra" above), and with an existing provisioning server the account is created there, by
  `db/provision-admin.sql` — an overlay next to it only serves the jdbc module-store.
- **scope seed + deploy guidance (auto-provision)** — set `protean.worker.db.scopes` in `application.yml` to at
  least one seed scope (e.g. `[default]`) so modules have an ACTIVE scope to bind to. In the README's deploy
  section, show that every module deploy MUST pass a **`scope`** (deploy-arg / `module.yaml` `scope:`) naming a
  seeded/ACTIVE scope, and document the scope admin surface (`protean.scope_*` MCP tools + `/platform/scopes` REST:
  create/open/close/detach/destroy; destroy needs `worker.db.allow-destroy` + `confirm=<name>`). The shapes, so
  the README's examples are not guesses (measured on 0.0.2): the deploy argument is a top-level `"scope":"<name>"`
  beside `id` / `version` / `controller`; REST is `GET /platform/scopes`, `POST /platform/scopes` with body
  `{"name":"<name>"}`, and `POST /platform/scopes/<name>/close|open|detach`,
  `POST /platform/scopes/<name>/destroy?confirm=<name>`. Creating a scope only registers it (ACTIVE) — see (1)
  below. Note packing:
  same-scope modules share a worker up to `modules-per-worker` (128); set 1 for strict isolation.
  The README template carries all of this as its `[auto-provision ONLY]` section — keep it, fill the seed
  scopes and the vendor's wording as its comment says, and add `"scope"` to the deploy example. `{{ADMIN_USER}}`
  there is `admin-username` for a docker DB and an existing server alike.
  Two more things the README has to say, because nothing at startup will: (1) provisioning is **lazy** — protean
  opens the admin connection at the first deploy into a scope, and again at every restart to bring the deployed
  modules back (measured: with a wrong password the app starts, logs `reconcile: recovered 0/1 modules`, and the
  module's route answers 404 while it is still listed `ACTIVE`). So a wrong admin URL, a missing
  `WORKER_DB_ADMIN_PASSWORD` or a missing grant shows up there, not in the startup log; (2) the names a scope
  must never take (`provision_admin.forbidden_scope_names` with the values filled in, plus on an existing server
  every database, schema, account and role already there) — the seed list was checked in step 8, scopes created
  later through the admin API are not.
- **wrapper** — provision with `gradle wrapper --gradle-version 8.14.5` in the new dir (or copy an existing one).
- **`settings.gradle`** (always) — from `templates/settings.gradle.template`. Easy to forget because nothing else
  references it, and the cost is not just `rootProject.name`: it carries the **foojay toolchain resolver**, which
  is what provisions JDK 21 on a machine that does not have one. `setup.sh` lets an older JDK through with a
  warning on the strength of it (measured: a JDK 17 machine builds, runs and deploys a module); omit it and that
  machine fails at the first `./gradlew` call instead.
- **README.md** (from template — list the selected capabilities), **`.gitignore`**, **`Application.java`**.
  The README template is written for the fullest selection; its comments mark what to drop or reword
  (`[OPTIONAL docker DB]`, the five RCE warnings, `[MCP ONLY]`, `[REST deploy]`, `[signature ONLY]`,
  `[approval ONLY]`, `[admin off ONLY]`, `[review ONLY]`, `[sidecar ONLY]`, `[auto-provision ONLY]`,
  `[data_access ONLY]`, the tests-gate sentence, `Layout`, and the per-capability blocks). Apply every one — a
  section about a database, a gate or a file this project does not have is the most common thing a generated
  README gets wrong. The "Deploy a module" section has to show a deploy that works in this configuration: step
  8's "a module can be deployed" names the path, and the README's markers follow it. Point at it by that title,
  not by number — the sections are renumbered when there is no docker DB.
- **`application-worker.yml`** (MCP OAuth + `worker`/`container` isolation with `worker.runtime=embed`) — from `templates/application-worker.yml.template` into `src/main/resources/`. Step 8,
  "workers do not inherit `SecurityConfig`". The README's Layout line and its Security paragraph
  (`[OPTIONAL worker security-off]`) go with it.
- **`docs/api-compatibility.md`** (when `interface_spec_validator` is selected) — copy the repo-level
  [reference/api-compatibility.md](../reference/api-compatibility.md) into the project as that file, as the policy
  document itself asks, and point the README's "Changing a deployed module" section at it. Leave its "정할 것"
  blanks for the team unless the user gives the values. The path resolves when the whole skills repository is
  installed (the README's method); if only this skill's folder was copied and the file is absent, say so and
  skip the copy rather than writing one from memory.
- **setup.sh** (always — the FINAL artifact) — from `templates/setup.sh.template`, `chmod +x`. A Linux/Ubuntu
  install-and-run script for this exact configuration: preflight (a JDK — none or a JRE stops it, one older than
  21 is a warning because the toolchain downloads 21; JRE 21 is refused because `run`'s launcher would pick it and
  modules then fail with `no system JavaCompiler`, measured — gradlew, protean jar in
  mavenLocal when SNAPSHOT, Docker daemon + compose when a docker DB, sidecar artifact when
  `worker.runtime=sidecar`, free port) → `docker compose -f {{DB_COMPOSE_FILE}} up -d --wait` (if docker DB) →
  `./gradlew run`. Fill `{{DB_COMPOSE_FILE}}` and `{{DB_PORT_DEFAULT}}` (above),
  `{{IS_SNAPSHOT}}` (version ends with `-SNAPSHOT`) and `{{HAS_DB_DOCKER}}` (data access, a jdbc-store DataSource
  OR the provisioning DB of step 7 selected AND connection = docker), **`{{HAS_DB_EXTERNAL}}`** (data access or a jdbc-store DataSource with connection = `existing`/`other` —
  NOT the provisioning DB, which `{{PROVISION_DB_EXTERNAL}}` covers and whose password is a `{{SECRET_ENVS}}`
  name; true there would demand a `DB_PASSWORD` nothing reads. It arms the external-DB preflight: `DB_PASSWORD` present, `DB_HOST` not silently falling back to `localhost`,
  `DB_PORT` not silently falling back to the vendor's port, a TCP probe, and the reminder that no tool runs DDL. That block is what
  `docker-compose.app.yml.template` means when it says "setup.sh's check", so the two must not drift),
  **`{{PROVISION_DB_EXTERNAL}}`** (above: it arms the warning about an unset `WORKER_DB_ADMIN_URL`, whose
  fallback is a `localhost` URL, and the reminder that a DBA runs `db/provision-admin.sql` once),
  `{{ISOLATION}}` (the isolation mode — the script checks Docker when it is
  `container`), `{{DB}}` (with no database at all it keeps its default, the sample name — `DB_NAME` is then read
  by nothing), and the sidecar trio `{{WORKER_RUNTIME}}` (`embed`|`sidecar`, `embed` when isolation is
  in-process), `{{SIDECAR_JAR}}`, `{{SIDECAR_IMAGE}}`, `{{SIDECAR_SHARED_API}}` (each empty when unset — the script
  then checks the artifact required for this track and skips the bootJar build under `runtime=sidecar`). Also fill
  `{{OAUTH}}` (`true` when `mcp.authorization.resource` is set) — that gates the issuer preflight block, which
  fails `--check` on an unset `OAUTH_ISSUER_URI` instead of letting the app die with a stack trace, and prints the
  advertised `RESOURCE_URL` built from `SERVER_HOST`/`SERVER_PORT`. Fill `{{SECRET_ENVS}}` with the
  space-separated `env:` names of the `secret: true` keys written WITHOUT a fallback (empty when there are
  none) — the preflight fails on an unset one, because the binder would otherwise pass the literal `${...}`
  string on as the secret. Supports `./setup.sh --check`.
- **self-check test** (always) — `src/test/java/{{PKG_PATH}}/ConfigMatchesSelectionTest.java` from
  `templates/fragments/ConfigMatchesSelectionTest.java.template`. Fill its `<<assertions>>` with one
  `assertEquals(<value>, cfg.get("<protean.key>"))` per selected `protean.*` key (for a `secret: true` key the
  expected value is the PLACEHOLDER string exactly as written in `application.yml`, e.g.
  `"${WORKER_DB_ADMIN_PASSWORD}"` — the test reads the raw yaml, so this pins the indirection and never holds
  a real secret; a docker fallback, `${WORKER_DB_ADMIN_PASSWORD:{{ADMIN_PW}}}`, is a generated throwaway and is
  asserted as written), `<<fragment-checks>>` with a
  `Class.forName` check per selected fragment, and `<<module-classpath-checks>>` with one `Class.forName` per
  selected `module_classpath` entry (the representative FQCN each entry documents; an entry left at its
  `default: true`, like `rest_mvc`, counts as selected). That last block is the only
  automated guard on module-facing deps — without it a missing jar surfaces at the FIRST DEPLOY as a module
  compile error. `build.gradle` already adds `testImplementation spring-boot-starter-test`. This test loads
  `application.yml` and asserts it matches the selection — it does not start the server.
  "Selected" means **written**: a key left at its library default is neither written nor asserted (a default
  gate profile writes no `protean.gate.*`; an unchecked `allow-destroy` is not written), while a key the
  templates or an `emit` force — `isolation.mode`, `bridge.auth-enabled`, with worker/container isolation
  `worker.admin-auth.enabled`, and with the file backend the template's `module-store.dir` — is both. A list value is asserted as a list (`java.util.List.of(…)`, see the
  template's example). Keep the template's `workerProfileSwitchesSpringSecurityOff` test exactly when
  `application-worker.yml` is written, delete it otherwise: it pins that every excluded name resolves, because
  Boot skips a misspelt one without a word and the 401 comes back (measured).

### 10. Run the tests, then print the run commands
**Run the generated test suite before you hand over — it is the one command this skill executes.** Everything
step 9 wrote carries tests: `ConfigMatchesSelectionTest`, `SupportWiringTest`, each fragment's companion test,
`ResourceServerOnlyTest` when the MCP surface is secured, and the bundles' tests. They run **offline** — no
Authorization Server, no reachable database, no Docker — so a failure is the generated project's, not the machine's.

1. **Preconditions — check, do not install.** `gradlew` exists (the step 9 wrapper); `javac -version` reports 21
   (if not, `settings.gradle`'s foojay resolver downloads one on the first run — say so); Maven Central is
   reachable. If one fails, go to 4.
2. **Run it in the generated folder**: `./gradlew test --console=plain` (Linux, macOS, Git Bash) or
   `.\gradlew.bat test --console=plain` (PowerShell). The first run downloads Spring Boot, protean and the test
   dependencies — allow up to 10 minutes; later runs take well under one.
3. **Read the result from `build/test-results/test/*.xml`**, not from the console: count tests, failures, errors
   and skipped. A build that fails before any test runs (`compileJava` / `compileTestJava` FAILED) writes no XML —
   then the compiler errors in the console output are the result; read them and treat them as red.
   - **Green** → report the counts in Korean. Say what "skipped" means here: the `Live*` vendor tests run only
     with their `DB_TOOLS_TEST_*` variables, and `ExportedTreeCompilesTest` / `RealDescriptorLayoutTest` only when
     their sample files exist.
   - **Red** → read each failing test's message and stack, then decide which of two it is:
     - **(a) a generation mistake** — a placeholder or `Example*` name left behind, a `build_deps` line not
       written, a rename that missed a file, a companion test not adapted to a fragment you changed, a key missing
       from `application.yml`. Fix the GENERATED file and run again.
     - **(b) a failure inside template code you did not change** — a template defect. Do not patch around it
       silently: report it as one (test name + the first line of its message) and tell the user to report it to
       the `ai_skills` repository. If the fix to the generated copy is obvious you may apply it, but say that you
       did and what.
     At most **two** fix-and-run rounds. Then stop and report what still fails, verbatim.
4. **Could not run** → say which precondition failed and print the command to run later. **Never report tests as
   passing that did not run.**

When reporting a green run, **do not describe it as "without the server"**. `ConfigMatchesSelectionTest` starts
nothing, but `ResourceServerOnlyTest` is `@SpringBootTest(webEnvironment = RANDOM_PORT)` and brings up a real Tomcat
— on a random port, so it cannot clash with a running instance, and against an `.invalid` issuer, so no
Authorization Server has to exist. Say what is actually true: the suite is **offline** and needs no AS and no
reachable database. And say why the database part is not a guarantee — the DataSource is fully wired and Hikari
merely connects lazily, so a green `./gradlew test` proves nothing about the DB. That is what `./setup.sh --check`
is for. (With the jdbc module-store the running app does connect at startup; the suite still needs no database,
because `ConfigMatchesSelectionTest` starts nothing and `ResourceServerOnlyTest` pins the filesystem store.)

Then print the run commands — **print, do not run** them (they start servers and containers). Lead with the
one-command install for a Linux/Ubuntu server, then the manual equivalents. **Explain each step in Korean; print
every command byte-for-byte** — a translated or "tidied" command is one the user cannot paste.
- **`./setup.sh`** — preflight-checks the environment and prerequisites, brings up the DB (if any), and runs the
  server. `./setup.sh --check` runs the checks only. (This is the final generated artifact.)
- (mavenLocal path) `cd <protean repo> && ./gradlew publishToMavenLocal`.
- (DB docker) `docker compose up -d --wait` — at step 6 `container` or above, `docker compose -f docker-compose.db.yml up -d --wait`
  (`--wait` returns once the healthcheck passes; a jdbc module-store connects at startup and fails on a database
  that is still initializing).
- `./gradlew run` (JDK 21). With `container` isolation (embed runtime) print `./gradlew bootJar` before it and
  say why: the workers start from `build/libs/*-boot.jar`, and without it the first deploy answers `bootJar
  lookup failed (build/libs). 'gradle bootJar' required` (measured) — rebuild it after changing `build.gradle`
  or resources.
- (MCP) `curl -s localhost:{{PORT}}/platform/mcp -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'`.
- Hit a deployed module endpoint; `curl localhost:{{PORT}}/platform/modules` for state — with the approval gate
  `/platform/modules/<id>` (the list hides a pending module), and with `protean.admin.enabled=false`, where that
  path answers 404, the README's `protean.get_module` call instead.
- (MCP off) say that the REST admin API is the way in and is open to anyone who reaches the port, and print the
  README's REST deploy. (`protean.gate.signature.required`) say that an MCP deploy answers `signature missing`
  and point at the README's signed REST deploy.
- (approval gate) say that a first install stops at `PENDING_APPROVAL`, and print the README's approve command.
- (MCP OAuth) print both commands above with `-H "Authorization: Bearer $TOKEN"` after the URL, and say where
  `TOKEN` comes from (an access token of the issuer, `aud` = the resource identifier) — without it each answers
  401, which reads as a broken server. Print `export OAUTH_ISSUER_URI=<the issuer typed in step 8>` before
  `./gradlew run`: the typed value is in no file (`application.yml` reads `${OAUTH_ISSUER_URI}`, no fallback).
- (`authorizer` without MCP OAuth) say that the MCP deploy is refused — `PERMISSION_DENIED`, the policy sees no
  token — and that `/platform/**` REST is open to anyone who reaches the port. Print the README's REST deploy
  (`curl -s -X POST localhost:{{PORT}}/platform/modules …`) as the way to watch a module run in this local demo;
  `tools/list` still answers — it is not an action the policy decides (measured).
- (existing / other server DataSource) the `export DB_HOST=… DB_PORT=… DB_USER=…` lines with the values typed
  in step 4 or 7 — for a typed "other" vendor `DB_USER` alone (its JDBC URL is written whole into
  `application.yml`, which reads no `DB_HOST` / `DB_PORT`) — and `export DB_PASSWORD=<…>` with the value left to
  the user. (`{{SECRET_ENVS}}` non-empty)
  one `export <NAME>=<…>` per name — unset, Spring passes the literal `${…}` on as the secret, and `./setup.sh`
  stops on it. The README's "Run the server" says the same.
- (auto-provision on an existing server) point at `db/provision-admin.sql` — a DBA runs it once before the first
  deploy (its header says how; the admin password goes into a copy outside the repository) — and print the
  vendor's `warning` (MySQL shared instance: all of `limits`); then `export WORKER_DB_ADMIN_URL=<the admin URL
  with the host and port typed in step 7>` (not for a custom dialect, whose typed URL is the fallback) and
  `export WORKER_DB_ADMIN_PASSWORD=<…>`. At infra ≥ `container` these are the `.env` values. A custom dialect
  gets no file; say instead that `build.gradle`'s commented `runtimeOnly '<your JDBC driver>'` has to be filled
  in before the first deploy.
- `./gradlew test` again after any change — the suite step 10 just ran (and its result, in one line).
- `git update-index --chmod=+x gradlew setup.sh` before the first commit, at every level — a mode bit
  `.gitattributes` cannot fix (step 9).
- **(step 6 ≥ `container`) the container path**, printed as its own short block:
  ```
  cp .env.example .env          # <the values this configuration requires, or: nothing is required here>
  docker compose up -d --build
  docker compose ps             # wait for STATUS to read (healthy)
  ```
  With the sidecar overlay:
  `docker compose -f docker-compose.yml -f docker-compose.local-db.yml up -d --build`.
  With a docker provisioning DB, first `docker compose -f docker-compose.db.yml up -d --wait` (the app joins
  its network).
  Name in the `cp` comment what `.env` must carry here (MCP OAuth: `OAUTH_ISSUER_URI`, which has no default;
  a server DB's password; the secret envs) — with none of them, say nothing is required. Say that `down` keeps
  the module-store volume and `down -v` discards every deployed module — except with the jdbc module-store,
  where the modules are in the database: `down -v` on the database's compose file loses them, with an H2 file
  the app's own `down -v` (its h2-data volume), with H2 mem every restart, and an existing server keeps them.
- **(step 6 = `full`) what a human must do before CI can work** — this is setup, not verification, so print it
  as a checklist rather than as commands to paste blindly: register the runner
  (`cd .github/runner && cp .env.example .env && docker compose up -d`); add the Actions
  Secrets/Variables from `docs/secrets.md`, `DEPLOY_RUNNER_NAME` included; and add the `deploy-host` label to
  exactly one runner **in the GitHub UI** — labels are fixed at registration time, so editing the compose file
  afterwards changes nothing. With a docker provisioning DB, also: on the deploy host, start it once from a
  checkout of the repository — not the runner's workspace — with
  `docker compose -f docker-compose.db.yml up -d --wait`. No deploy starts it; `deploy.yml` checks for it and
  stops (measured: without it the first deploy died after the build on the external network).

## Notes
- MCP is an RCE surface (compiles + hot-loads submitted sources) — off by default. Enabling it in a sample is a
  local demo; the README must warn and point at auth (Bearer/OAuth + `ModuleActionAuthorizer`).
- Modules compile at runtime with `javac` → the server runs on a **JDK 21, not a JRE**.
- `worker` is a reserved Spring profile → use `worker-demo` for any worker demo profile.
- Data access / shared beans / library modules are **in-process only**.
- The generated `application.yml` turns on `spring.mvc.problemdetails`, so a deployed module's
  `ResponseStatusException` message reaches the caller. Say what it costs: every error response app-wide becomes
  `application/problem+json` (RFC 9457) with the text under `detail`. A module cannot arrange this itself — its
  controller is generated, and a `@RestControllerAdvice` in a child context is never collected.

## Deploying modules into the generated server (put these in the generated README too)

Learned from five modules built against a generated server, where the same module was rewritten three times.
"In the README too" means **through the template**: `README.md.template` already carries this material inside
its `[interface_spec_validator ONLY]` block, so a project without that capability gets none of the
`amoeba.define_interface` text. Do not copy these sections in by hand. "DDL is executed by a human" holds without
that capability too — the template says it in its `[auto-provision ONLY]` section and in the line an
existing-server project gets (the `[OPTIONAL docker DB]` note).

### Ask the server before writing anything

The project standard lives in `application.yml` and **changes which files the author writes**. So the first step of
a new module is not reading documentation, it is two calls:

1. `tools/list` → read `amoeba.define_interface`'s `inputSchema.$defs.interfaceSpec`. Under a pinned skeleton
   (`spec-overrides-allowed: false`) `dataAccess` and `serviceInterface` are **absent**, and sending either is
   rejected.
2. `amoeba.define_interface` with a minimal spec → read `files[].serverOwned`. That, not any table and not the file
   headers, is what says which files are yours.

### Run the server's own checks locally before deploying

An install failure arrives without its cause (see the deploy tool's `installFailureHint`), so bisecting a failed
deploy is expensive. Everything the server rejects can be run locally first:

| Step | What it reproduces |
|---|---|
| Extract the running server's `-cp` into a file | the exact host classpath the module compiles against |
| Drop `files[]` into a javac tree by their `package` lines | the module compile |
| Run the contract test with the JUnit Platform Launcher | promotion gate 1 |
| Call `MapperConsistencyChecker` and `InterfaceContractRule` directly | L2 + promotion gate 2 |

**Use the generated sources, not hand-written stubs.** Stubs miss `@Schema` and bury the real violation under
dozens of false ones; with the real files "0 violations" is a clean signal.

### Keep only the inputs in the repository

The deployed module is the source of truth (`amoeba.export_module_source` reads it back). A module directory holds
what the deployment does *not* contain: the spec, the deploy script, a smoke script, the DDL, a README, and the
author-owned sources. Copies of generated files drift — if you keep them, re-deploy after every edit.

**Editing only the mapper XML still needs a redeploy**: `protean.reload_module_resources` is a no-op for it,
because the XML is parsed once at initialisation.

Put guards in the deploy script — a generator regression is silent otherwise: the generated MyBatis config must
contain `setContextClassLoader`, a list operation's Mapper must contain its `count<Op>`, `needsSharedBeans` must be
what you expect, and `replacedFiles`/`seededFiles` must be checked as *fields*, not eyeballed.

### DDL is executed by a human

There is no tool that runs DDL: `protean.scope_create` registers a scope for worker isolation (it needs
`worker.db.auto-provision`; the scope's empty database and account are created at the first deploy into it), and `debug.evaluate` requires a suspended breakpoint. Generate `<mod>-ddl.sql`
as an artifact and say in its header that **the unique key is the only thing enforcing duplicate detection**,
because the module catches `DuplicateKeyException` rather than pre-reading.

## Module authoring rules (put these in the generated README)

Conventions the generated project imposes on the modules deployed into it. State them in the README's module
section — the module author reads that, not this file.

### Layering — extend the common-support base types

A module written in the MVC shape is Controller → Service → Mapper, and **the Service and the Mapper extend the
base types the environment already provides**:

```java
public class OrdersService extends {{PKG}}.support.BaseService { ... }

@Mapper
public interface OrdersMapper extends {{PKG}}.support.BaseMapper { ... }
```

Both are empty today. Extending them costs nothing now and is what makes a cross-cutting concern added later
reach every module — without that, adding one means editing every module that was ever deployed. The Controller
extends nothing: its cross-cutting seam is `CommonInterceptor`, which already covers module routes.

### `@Transactional` — on the Service only, and only after the module enables it

**Placement: the Service. Never the Mapper, never the Controller.**
- Mapper — a MyBatis Mapper is a JDK proxy generated by `MapperFactoryBean`; `@Transactional` on that interface is
  not honoured. It reads as a transaction boundary and is not one.
- Controller — a boundary there wraps request parsing and serialisation in the transaction, holding the connection
  for the whole exchange.
- Service — the one place where a unit of work is a method.

**It does not work out of the box, and it fails SILENTLY.** Warn about this whenever data access is selected:
a module runs in a **child** `ApplicationContext` (`ModuleContainer.createChild` → `setParent` + ClassLoader +
`ProteanTaskExecutor`, nothing else), and transaction advisors come from `@EnableTransactionManagement` /
Boot's autoconfiguration, both of which ran in the **host** context. BeanPostProcessors are per-BeanFactory, so the
host's advisor never sees a module bean — `setParent` shares bean *resolution*, not post-processing. An
unannotated-looking `@Transactional` method therefore just runs without a transaction. protean declares no
`PlatformTransactionManager` of its own (zero occurrences in its source).

Two ways out, both the module's own doing:
1. **Declarative** — the module's `@Configuration` adds `@EnableTransactionManagement` and a
   `PlatformTransactionManager` (it may inject the host's, or build one over its own `DataSource`).
2. **Programmatic** — inject the host's `PlatformTransactionManager` and use a `TransactionTemplate`. No child-context
   infrastructure needed, so nothing can silently no-op.

**What the transaction covers** (guide `07-data-access.md`): in-process + the host's shared `DataSource` + the host
transaction manager → participates in the host transaction (same connection, same boundary). In-process + a
DataSource the module built itself → an independent transaction. worker/container → a separate process, so
**always** isolated; bind across it over the RPC bridge, not a shared transaction.
