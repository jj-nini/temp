# 04a. OpenClaw CLI + TUI + Slash Command 전수 조사

> 목적: `openclaw <cmd>` 전부, TUI 키바인딩, 슬래시 커맨드를 한 파일에서 빠르게 찾기 위한 레퍼런스.
> 출처: `github.com/openclaw/docs` (cli/*, tools/slash-commands, tools/subagents, web/tui).
> 추측 금지. 불명확하면 "미명시"라고 적음.

---

## 0. 개관

- 설정 파일: `~/.openclaw/openclaw.json` (JSON5, strict validation).
- 게이트웨이 기본 포트: `18789` (WebSocket RPC).
- 상태 디렉토리: `~/.openclaw/` (state-dir). 에이전트·세션·플러그인·크레덴셜 저장.
- 공통 flag:
  - `--json`: 기계가 읽는 출력. 스피너·색상 꺼짐
  - `--no-color` 또는 `NO_COLOR=1`: ANSI 끄기
  - `--verbose` / `-v`: 상세 로그
  - `--url`, `--token`, `--password`, `--token-file`, `--password-file`, `--timeout <ms>`: 게이트웨이 RPC 클라이언트 공통
  - `--url`을 쓰면 config/env 크레덴셜 자동 적용 안 됨 — 명시 필수
- 많은 명령이 보안상 **인라인 secret 대신 `--*-file`** 쓰기를 권고.

---

## 1. CLI 전체

### 1.1 `openclaw agents` — 에이전트 관리

서브커맨드: `list | add | delete | bindings | bind | unbind | set-identity`. 인자 없이 `openclaw agents` 실행 시 `list`와 동일.

| subcmd | 시그니처 |
|---|---|
| `list` | `openclaw agents list [--json] [--bindings]` |
| `add` | `openclaw agents add [name] [--workspace <dir>] [--model <id>] [--agent-dir <dir>] [--bind <channel[:accountId]>]... [--non-interactive] [--json]` |
| `delete` | `openclaw agents delete <id> [--force] [--json]` |
| `bindings` | `openclaw agents bindings [--agent <id>] [--json]` |
| `bind` | `openclaw agents bind [--agent <id>] [--bind <channel[:accountId]>]... [--json]` |
| `unbind` | `openclaw agents unbind [--agent <id>] ([--bind <...>]... \| --all) [--json]` |
| `set-identity` | `openclaw agents set-identity ([--agent <id>] \| [--workspace <dir>]) [--identity-file <path>] [--from-identity] [--name <name>] [--theme <theme>] [--emoji <emoji>] [--avatar <value>] [--json]` |

- `list --bindings`: 요약 카운트 대신 라우팅 규칙 상세까지 포함.
- `add` 플래그를 하나라도 주면 non-interactive 경로로 스위치. non-interactive는 이름·`--workspace` 둘 다 필수.
- `main`은 예약어 — id로 못 씀, 삭제 못 함.
- `delete`는 기본 상호확인. `--force`로 건너뜀. **워크스페이스/세션/agentDir는 Trash로 이동**(하드 삭제 X).
- `bind` 시 `accountId` 생략하면 채널 기본 계정 + setup hook으로 해석. 기존 채널-only 바인딩은 명시 계정으로 **업그레이드 in-place** (중복 안 만듦).
- `unbind --all`과 `--bind <...>`는 **동시 사용 불가**.
- `set-identity`는 `agents.list[].identity` 필드 (`name/theme/emoji/avatar`) 기록. `avatar`는 workspace-relative path / http(s) URL / data URI.
- `set-identity --from-identity` → workspace 루트의 `IDENTITY.md` 또는 `--identity-file` 읽음. 명시 필드 없으면 자동으로 `IDENTITY.md` 사용.
- 여러 에이전트가 같은 workspace를 공유하면 `--workspace`만으로는 실패 → `--agent` 요구.

예시:
```bash
# 1) 새 에이전트 생성 + 채널 바인딩
openclaw agents add ops --workspace ~/.openclaw/workspace-ops --bind telegram:ops --non-interactive
# 2) 바인딩 승격(계정 범위)
openclaw agents bind --agent work --bind telegram:ops
```

출처: `/cli/agents`.

### 1.2 `openclaw agent` — 단일 에이전트 턴 실행

```bash
openclaw agent -m <text> [-t <dest> | --session-id <id> | --agent <id>]
                [--thinking <off|minimal|low|medium|high|xhigh>]
                [--verbose <on|off>]
                [--channel <channel>] [--reply-to <target>]
                [--reply-channel <channel>] [--reply-account <id>]
                [--local] [--deliver]
                [--timeout <seconds>] [--json]
```
- 세션 셀렉터 최소 하나 필수 (`--to`, `--session-id`, `--agent` 중).
- `--deliver`: reply를 채널로 전송.
- `--local`: 임베디드 에이전트 직접 실행(플러그인 레지스트리 preload 후).
- 기본 timeout 600s 또는 `agents.defaults.timeoutSeconds`.
- Gateway 모드는 RPC 실패 시 embedded로 fallback. `--local`이면 처음부터 embedded.
- 부작용: `models.json` 재생성 시 SecretRef 크레덴셜은 non-secret 마커(`secretref-env:...` 등)로 기록, plaintext 저장 안 함.

예시:
```bash
openclaw agent --agent ops --message "Summarize logs" --deliver
openclaw agent --to +15555550123 --message "status" --verbose on --json
```

출처: `/cli/agent`.

### 1.3 `openclaw sessions` — 저장된 세션 관리

```bash
openclaw sessions [--agent <id> | --all-agents | --store <path>] [--active <minutes>] [--verbose] [--json]
openclaw sessions cleanup [--dry-run] [--enforce] [--fix-missing]
                           [--active-key <key>]
                           [--agent <id> | --all-agents | --store <path>]
                           [--json]
```

- 스코프 3중 배타: `--agent`, `--all-agents`, `--store` 중 하나만.
- `--all-agents`는 **설정된** agent store만. 디스크 디스커버리는 Gateway/ACP가 따로 더 넓게 하지만 이 CLI는 아님.
- `cleanup`은 `session.maintenance` 설정을 따름. 범위: 세션 store + 트랜스크립트 **만** — cron `runs/<jobId>.jsonl`은 별도(`cron.runLog.*`)에서 관리.

`cleanup` 플래그:
- `--dry-run`: pruned/capped 개수 프리뷰. 텍스트 모드에서 per-session 표 출력 (`Action/Key/Age/Model/Flags`).
- `--enforce`: `session.maintenance.mode: "warn"`일 때도 적용.
- `--fix-missing`: 트랜스크립트 파일 유실된 엔트리는 나이/카운트에 안 걸려도 제거.
- `--active-key <key>`: 디스크 버짓 eviction에서 특정 키 보호.
- `--json`: `--all-agents`와 함께 쓰면 store별 요약.

JSON 필드 예시(`cleanup --all-agents --dry-run --json`): `allAgents, mode, dryRun, stores[].{agentId,storePath,beforeCount,afterCount,pruned,capped}`.

예시:
```bash
openclaw sessions --all-agents --active 120 --json
openclaw sessions cleanup --enforce --active-key "agent:main:telegram:direct:123"
```

출처: `/cli/sessions`, `/gateway/configuration-reference#session`.

### 1.4 `openclaw gateway` — 게이트웨이 서버 + 서비스 + 탐색

포그라운드 실행: `openclaw gateway` 또는 `openclaw gateway run`. **기본은 `gateway.mode=local` 없으면 거부**. ad-hoc은 `--allow-unconfigured`.

#### 1.4.1 실행 플래그 (`gateway [run]`)
- `--port <port>`: 기본 `18789`
- `--bind <loopback|lan|tailnet|auto|custom>`
- `--auth <token|password>`: auth 모드 오버라이드
- `--token <token>` / `--password <password>` / `--password-file <path>`
- `--tailscale <off|serve|funnel>`, `--tailscale-reset-on-exit`
- `--allow-unconfigured`: config guard bypass (config 안 씀·수리 안 함)
- `--dev`: dev config+workspace 생성 (BOOTSTRAP.md 스킵). `--reset`은 `--dev`랑만 조합 가능 — config/creds/sessions/workspace 리셋.
- `--force`: 포트 충돌 리스너 kill 후 시작
- `--verbose`, `--cli-backend-logs`
- `--ws-log <auto|full|compact>` (`--compact`는 alias)
- `--raw-stream`, `--raw-stream-path <path>`

시그널:
- `SIGUSR1` → 인프로세스 재시작 (`commands.restart: true` 기본; `false`면 막힘)
- `SIGINT`/`SIGTERM` → 종료. **TTY raw 모드 커스텀한 래퍼는 terminal 복원 직접**.

#### 1.4.2 Query 커맨드 (RPC 클라이언트)
공통: `--url`, `--token`, `--password`, `--timeout <ms>`, `--expect-final`, `--json`, `--no-color`.

- `openclaw gateway health [--url ...]` — 게이트웨이 health 스냅샷 RPC.
- `openclaw gateway usage-cost [--days <n>] [--json]` — 기본 30일. 세션 로그에서 집계.
- `openclaw gateway status [--url ...] [--no-probe] [--deep] [--require-rpc] [--json]`
  - 로컬 CLI config 망가졌을 때도 동작.
  - `--no-probe`: 서비스 파일만 (RPC probe 건너뜀)
  - `--require-rpc`: RPC probe 실패면 non-zero exit. `--no-probe`와 배타.
  - `--deep`: 시스템 서비스(launchd/systemd/schtasks) 추가 스캔.
- `openclaw gateway probe [--url ...] [--ssh user@host] [--ssh-identity <path>] [--ssh-auto] [--json]`
  - 항상 **configured remote + 로컬 루프백 둘 다** probe (명시 `--url`이 먼저). 경고 코드: `ssh_tunnel_failed`, `multiple_gateways`, `auth_secretref_unresolved`, `probe_scope_limited`.
  - JSON: `ok, degraded, primaryTargetId, warnings[], network, discovery.{timeoutMs,count}, targets[].connect.{ok,rpcOk,scopeLimited}`.
- `openclaw gateway call <method> [--params <json>] [--expect-final] ...` — 저수준 RPC helper. 예: `gateway call logs.tail --params '{"sinceMs":60000}'`.

#### 1.4.3 서비스 lifecycle
```bash
openclaw gateway install [--port <port>] [--runtime <node|bun>] [--token <token>] [--force] [--json]
openclaw gateway start [--json]
openclaw gateway stop [--json]
openclaw gateway restart [--json]
openclaw gateway uninstall [--json]
```
- `install`: 토큰 auth에서 `gateway.auth.token`이 SecretRef일 때 **resolvability만 검증**, resolved plaintext를 서비스 env에 영구 저장 안 함. 미해결이면 close fail.
- `token/password` 둘 다 있고 `gateway.auth.mode` 미설정이면 install 차단.

#### 1.4.4 Discovery (Bonjour)
```bash
openclaw gateway discover [--timeout <ms>] [--json]   # default 2000ms
```
- mDNS: `local.` + 설정한 wide-area 도메인.
- TXT 레코드: `role, transport, gatewayPort, sshPort, tailnetDns, gatewayTls, gatewayTlsSha256, cliPath`.
- `wsUrl`은 resolved endpoint에서 유도 (TXT 힌트인 `lanHost`/`tailnetDns` 아님).

예시:
```bash
openclaw gateway restart --json
openclaw gateway probe --ssh user@gateway-host
openclaw gateway call status --timeout 3000
```

출처: `/cli/gateway`, `/gateway/bonjour`, `/gateway/discovery`.

### 1.5 `openclaw doctor` — 헬스 체크 + 자동 복구

```bash
openclaw doctor [--repair | --fix] [--force] [--yes] [--non-interactive]
                [--deep] [--generate-gateway-token]
                [--no-workspace-suggestions]
```
- `--fix`는 `--repair`의 alias. **백업 `~/.openclaw/openclaw.json.bak`** 남기고 unknown key 제거(각 제거 로깅).
- `--force`: 공격적 수리 (커스텀 서비스 config 덮어쓰기 포함).
- `--non-interactive`: safe migration만. TTY 없으면 keychain/OAuth 프롬프트 자동 skip.
- `--generate-gateway-token`: 토큰 생성·구성.
- `--deep`: 추가 gateway install 스캔.

체크 항목(일부):
- 세션 orphan 트랜스크립트 → `.deleted.<ts>`로 archive 가능
- `~/.openclaw/cron/jobs.json` (또는 `cron.store`) 레거시 포맷 자동 재작성
- Legacy flat Talk config → `talk.provider` + `talk.providers.<provider>`
- Memory-search readiness + 임베딩 크레덴셜 체크
- Sandbox on + Docker 없음 → high-signal warning
- `gateway.auth.token/password` SecretRef 미해결이면 read-only warning (plaintext 안 씀)

macOS `launchctl` 힌트:
```bash
launchctl getenv OPENCLAW_GATEWAY_TOKEN
launchctl unsetenv OPENCLAW_GATEWAY_TOKEN
```

예시:
```bash
openclaw doctor --fix
openclaw doctor --repair --non-interactive
```

출처: `/cli/doctor`.

### 1.6 `openclaw health` — Gateway health 스냅샷

```bash
openclaw health [--json] [--timeout <ms>] [--verbose | --debug]
```
- 기본 timeout `10000`.
- 기본 호출은 **cache 스냅샷** 돌려받을 수 있음 (백그라운드 갱신). `--verbose`는 live probe 강제 + 연결 디테일 + 전체 계정/에이전트 확장 출력.
- 다중 에이전트면 per-agent session store 포함.

예시:
```bash
openclaw health --json | jq '.ok'
openclaw health --timeout 2500
```

출처: `/cli/health`.

### 1.7 `openclaw status` — 종합 진단

```bash
openclaw status [--all] [--deep] [--usage] [--json]
```
- `--deep`: live probe — WhatsApp Web + Telegram + Discord + Slack + Signal.
- `--usage`: provider usage window 정규화해서 `X% left` 표시.
- MiniMax `usage_percent`는 remaining으로 해석 후 반전. count-based 필드가 우선.
- 토큰/캐시 카운터는 live 스냅샷이 sparse일 때 최근 트랜스크립트 usage 로그로 **백필** (live nonzero가 우선).
- 트랜스크립트 fallback으로 runtime model label 복원 + context window 재계산.
- `--all`: Secrets overview + diagnostics 섹션 포함.

예시:
```bash
openclaw status --deep
openclaw status --all --json
```

출처: `/cli/status`.

### 1.8 `openclaw logs` — Gateway 파일 로그 tail (RPC)

```bash
openclaw logs [--limit <n>] [--max-bytes <n>] [--follow] [--interval <ms>]
              [--json] [--plain] [--no-color] [--local-time]
              [--url <url>] [--token <token>] [--timeout <ms>] [--expect-final]
```
- 기본 `--limit 200`, `--max-bytes 250000`, `--interval 1000`, `--timeout 30000`.
- `--url` 넘기면 config/env 크레덴셜 자동 사용 안 함 (auth 필요 시 `--token` 명시).
- 로컬 루프백 Gateway가 pairing 요구하면 local log 파일로 fallback. `--url` 명시 타겟은 fallback 안 함.

예시:
```bash
openclaw logs --follow --local-time
openclaw logs --limit 500 --json
```

출처: `/cli/logs`.

### 1.9 `openclaw config` / `openclaw configure` — 설정 편집

루트 옵션 (서브커맨드 없이):
- `--section <section>` (반복): `workspace | model | web | gateway | daemon | channels | plugins | skills | health`
- 서브커맨드 없이 실행하면 wizard. `openclaw configure`는 wizard 직행.

서브:
- `config file` — active config 파일 경로 출력 (`OPENCLAW_CONFIG_PATH` 또는 기본).
- `config schema [> schema.json]` — 현재 루트 config의 JSON Schema를 stdout에 출력 (editor tooling용 `$schema` 포함, live plugin/channel 메타 포함).
- `config get <path> [--json]` — dot/bracket 경로 (`agents.list[0].id`).
- `config set <path> <value> [--strict-json|--json] [--dry-run [--allow-exec]]`
- `config unset <path>`
- `config validate [--json]`

#### `config set` 4가지 모드
1. **Value mode**: `openclaw config set <path> <value>` — JSON5 parse 시도, 실패 시 string. `--strict-json`으로 JSON5 강제.
2. **SecretRef builder**:
   - `--ref-provider <alias>` `--ref-source <env|file|exec>` `--ref-id <id>`
3. **Provider builder** (경로가 `secrets.providers.<alias>`일 때만):
   - `--provider-source <env|file|exec>`
   - env: `--provider-allowlist <ENV>` (반복)
   - file: `--provider-path <path>` (필수), `--provider-mode <singleValue|json>`, `--provider-max-bytes <n>`
   - exec: `--provider-command <path>` (필수), `--provider-arg <arg>` (반복), `--provider-no-output-timeout-ms <ms>`, `--provider-max-output-bytes <n>`, `--provider-json-only`, `--provider-env <K=V>`, `--provider-pass-env <ENV>`, `--provider-trusted-dir <path>`, `--provider-allow-insecure-path`, `--provider-allow-symlink-command`
   - 공통: `--provider-timeout-ms <ms>`
4. **Batch**: `--batch-json '[...]'` 또는 `--batch-file <path>`. Batch는 payload가 source of truth (`--strict-json`/`--json` 무시).

`--dry-run` 동작:
- Builder 모드: ref/provider resolvability 체크
- JSON/batch 모드: schema validation + resolvability
- **Policy validation은 post-change 전체 config에 평가** — parent-object write로 우회 불가
- Exec ref는 기본 스킵 (side effect 방지). `--allow-exec`로 opt-in (dry-run only, 없으면 에러).

`--dry-run --json` 리포트 필드: `ok, operations, configPath, inputModes[], checks.{schema,resolvability,resolvabilityComplete}, refsChecked, skippedExecRefs, errors[]`.

**정책**: `hooks.token`, `commands.ownerDisplaySecret`, Discord thread-binding webhook tokens, WhatsApp creds JSON 등은 SecretRef 금지 — reject ([SecretRef Credential Surface](/reference/secretref-credential-surface)).

편집 후 **gateway restart** 필수 (런타임 hot-reload가 감지 못 한 필드가 있을 수 있음 — doc note).

예시:
```bash
openclaw config set agents.list[0].tools.exec.node "node-id-or-name"
openclaw config set channels.discord.token --ref-provider default --ref-source env --ref-id DISCORD_BOT_TOKEN --dry-run --json
openclaw config validate --json
```

출처: `/cli/config`, `/cli/configure`.

### 1.10 `openclaw plugins` — 플러그인/번들 관리

```bash
openclaw plugins list [--enabled] [--verbose] [--json]
openclaw plugins install <path|spec> [--force] [--pin] [-l|--link]
                                      [--marketplace <name|owner/repo|url|path>]
                                      [--dangerously-force-unsafe-install]
openclaw plugins inspect <id> [--json] | plugins inspect --all | plugins info <id>
openclaw plugins enable <id>
openclaw plugins disable <id>
openclaw plugins uninstall <id> [--dry-run] [--keep-files | --keep-config (alias)]
openclaw plugins doctor
openclaw plugins update <id-or-spec> [--dry-run] [--dangerously-force-unsafe-install]
openclaw plugins update --all
openclaw plugins marketplace list <source> [--json]
```
- 설치 순서: bare spec은 ClawHub first, 없으면 npm. 명시: `clawhub:<package>` / `<pkg>@<marketplace>` / `--marketplace`.
- **archives**: `.zip`, `.tgz`, `.tar.gz`, `.tar`.
- npm은 **registry-only** (name + exact version 또는 dist-tag). Git/URL/file/semver range 거부. `--ignore-scripts`로 dep 설치.
- Bare spec + `@latest`는 stable 트랙만; prerelease 쓰려면 `@beta`/`@rc` 또는 정확 버전(`@1.2.3-beta.4`).
- Bare spec이 bundled id(예: `diffs`)와 겹치면 번들 직접 설치. npm 같은 이름 원하면 `@scope/diffs`.
- `--pin`: npm install 전용 (marketplace과 비호환).
- `--link` (`-l`): 로컬 dir을 복사 대신 링크 (`plugins.load.paths`에 추가). `--force`와 비호환.
- `--dangerously-force-unsafe-install`: 빌트인 dangerous-code scanner `critical` finding 우회. **그러나** `before_install` hook policy 블록/스캔 실패 **block은 우회 못 함**.
- Compatible bundle 지원: `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`. Claude marketplace 설치 OK.
- `inspect`가 분류: `plain-capability`, `hybrid-capability`, `hook-only`, `non-capability`. `info`는 `inspect` alias.
- `uninstall` 시 active memory plugin이면 `memory-core`로 리셋. 기본적으로 디렉토리도 제거; `--keep-files`로 유지.
- Config invalid면 `plugins install`은 fail-closed (예외: `openclaw.install.allowInvalidConfigRecovery` 옵트-인 번들만).

예시:
```bash
openclaw plugins install clawhub:openclaw-codex-app-server@1.2.3 --pin
openclaw plugins install -l ./my-plugin
openclaw plugins inspect diffs --json
```

출처: `/cli/plugins`, `/plugins/bundles`, `/plugins/manifest`.

### 1.11 `openclaw channels` — 채널 계정·상태·로그

```bash
openclaw channels list
openclaw channels status [--probe] [--timeout <ms>] [--json]
openclaw channels capabilities [--channel <name>] [--account <id>] [--target <dest>] [--timeout <ms>] [--json]
openclaw channels resolve <entries...> --channel <name> [--account <id>] [--kind <auto|user|group>] [--json]
openclaw channels logs --channel <name|all> [--lines <n>] [--json]
openclaw channels add --channel <name> [per-channel flags...]
openclaw channels remove --channel <name> [--delete]
openclaw channels login --channel <name> [--verbose]
openclaw channels logout --channel <name>
```
- `status --probe`: gateway 연결되면 per-account `probeAccount` + optional `auditAccount`. 인자값 상태에 `works/probe failed/audit ok/audit failed`. Gateway 안되면 config-only로 fallback.
- `capabilities`: provider별 — Discord intents/채널 권한, Slack bot/user scope, Telegram bot/webhook, Signal daemon 버전, Teams app token + Graph. Probe 없는 채널은 `Probe: unavailable`.
- `resolve`: 이름→ID. `--kind user|group|auto`로 강제. 여러 매칭이면 active 우선. Read-only — SecretRef 미해결이면 degraded unresolved 반환.
- `add --help`: 채널별 플래그 문서화. 일반 패턴:
  - bot-token 채널: `--token`, `--bot-token`, `--app-token`, `--token-file`
  - Signal/iMessage: `--signal-number`, `--cli-path`, `--http-url`, `--http-host`, `--http-port`, `--db-path`, `--service`, `--region`
  - Google Chat: `--webhook-path`, `--webhook-url`, `--audience-type`, `--audience`
  - Matrix: `--homeserver`, `--user-id`, `--access-token`, `--password`, `--device-name`, `--initial-sync-limit`
  - Nostr: `--private-key`, `--relay-urls`
  - Tlon: `--ship`, `--url`, `--code`, `--group-channels`, `--dm-allowlist`, `--auto-discover-channels`
  - `--use-env`: 기본 account env-backed auth (지원 채널만)
- Interactive wizard는 "Bind configured channel accounts to agents now?" 물음.
- 비기본 계정을 채널에 추가하면 OpenClaw가 top-level single-account 값을 account map으로 **promote** (Matrix는 예외적으로 existing named account 보존).

예시:
```bash
openclaw channels add --channel telegram --token <bot-token>
openclaw channels capabilities --channel discord --target channel:123 --json
openclaw channels resolve --channel slack "#general" "@jane"
```

출처: `/cli/channels`.

### 1.12 `openclaw tui` — Terminal UI 런처 (세부는 §2)

```bash
openclaw tui [--url <url>] [--token <token>] [--password <password>]
             [--session <key>] [--deliver]
             [--thinking <level>] [--message <text>]
             [--timeout-ms <ms>] [--history-limit <n>]   # default history 200
```
- workspace dir 안에서 실행하면 해당 에이전트를 자동 선택 (단 `--session agent:<id>:...` 명시면 override).
- `--session` 생략 시 기본 `main` (session scope `global`이면 `global`).
- `--url` 명시하면 config/env creds fallback 안 됨.

예시:
```bash
openclaw tui --session bugfix
openclaw tui --url ws://127.0.0.1:18789 --token "$OPENCLAW_GATEWAY_TOKEN" --deliver
```

출처: `/cli/tui`, `/web/tui`.

### 1.13 `openclaw reset` — 로컬 상태 초기화

```bash
openclaw reset [--scope <config | config+creds+sessions | full>]
               [--yes] [--non-interactive] [--dry-run]
```
- `--non-interactive`는 `--scope`+`--yes` 둘 다 있을 때만 유효.
- 권장: `openclaw backup create` 먼저.

예시:
```bash
openclaw reset --dry-run
openclaw reset --scope config --yes --non-interactive
```

출처: `/cli/reset`.

### 1.14 `openclaw backup` — 로컬 백업 아카이브

```bash
openclaw backup create [--output <dir>] [--dry-run] [--verify]
                        [--no-include-workspace] [--only-config] [--json]
openclaw backup verify <archive.tar.gz>
```
- 기본 출력: CWD에 timestamp `.tar.gz`. CWD가 백업 소스 트리 안이면 홈으로 fallback.
- 기본 포함: state dir (~/.openclaw), active config, credentials/ (state 밖일 때), workspaces (설정에서 discovery).
- `--only-config`: config 파일만. config 파싱 실패여도 동작.
- `--no-include-workspace`: 큰 workspace 제외 — invalid config 상황에서 부분 백업 가능.
- 기존 아카이브 **덮어쓰기 안 함**. source 트리 안에 output 쓰기 거부.
- `--verify`(create 중) 또는 `verify <archive>`: manifest 검증, traversal path 거부, payload 존재 체크.

예시:
```bash
openclaw backup create --dry-run --json
openclaw backup verify ./2026-03-09T00-00-00.000Z-openclaw-backup.tar.gz
```

출처: `/cli/backup`.

### 1.15 `openclaw models` — 모델·프로바이더·auth

```bash
openclaw models status [--json] [--plain] [--check]
                        [--probe] [--probe-provider <name>]
                        [--probe-profile <id>...] [--probe-timeout <ms>]
                        [--probe-concurrency <n>] [--probe-max-tokens <n>]
                        [--agent <id>]
openclaw models list
openclaw models set <model-or-alias>
openclaw models scan
openclaw models aliases list
openclaw models fallbacks list
openclaw models auth add
openclaw models auth login --provider <id> [--set-default]
openclaw models auth setup-token --provider <id>
openclaw models auth paste-token --provider <id> [--profile-id <id>] [--expires-in <duration>]
```
- `set`: `provider/model` 또는 alias. 모델 id에 `/` 포함(OpenRouter)면 provider prefix 필수(`openrouter/moonshotai/kimi-k2`).
- `status --check`: exit code — `1=expired/missing`, `2=expiring`.
- `status --probe`: **실제 API 요청** (토큰 소모 + rate limit). Usage-window 프로바이더: Anthropic, GitHub Copilot, Gemini CLI, OpenAI Codex, MiniMax, Xiaomi, z.ai.
- Probe status bucket: `ok | auth | rate_limit | billing | timeout | format | unknown | no_model`.
- Reason code: `excluded_by_auth_order`, `missing_credential`, `invalid_expires`, `expired`, `unresolved_ref`, `no_model`.
- JSON: `auth.providers` = env/config/store-aware overview; `auth.oauth` = auth-store profiles 헬스.
- `setup-token`은 interactive TTY 필수. `paste-token`은 자동화 친화 (`--profile-id` 기본 `<provider>:manual`, `--expires-in 365d` 같은 절대 만료).

예시:
```bash
openclaw models status --probe --json
openclaw models set openai/gpt-5.4
openclaw models auth login --provider openai-codex --set-default
```

출처: `/cli/models`.

### 1.16 `openclaw skills` — 스킬 관리

```bash
openclaw skills search [query...] [--limit <n>] [--json]
openclaw skills install <slug> [--version <version>] [--force]
openclaw skills update <slug>
openclaw skills update --all
openclaw skills list [--eligible] [--verbose] [--json]
openclaw skills info <name> [--json]
openclaw skills check [--json]
```
- `search/install/update`는 ClawHub 직접 사용 → 활성 workspace의 `skills/` 설치.
- `list/info/check`는 로컬 visible 스킬만 (workspace + config).
- `update --all`: tracked ClawHub install만 업데이트.
- `list`는 default action.
- Gateway 기반 dependency 설치는 이 CLI가 아닌 `skills.install` RPC 경로.

예시:
```bash
openclaw skills search "calendar" --limit 20 --json
openclaw skills install prose --force
```

출처: `/cli/skills`.

### 1.17 `openclaw memory` — 시맨틱 메모리

```bash
openclaw memory status [--deep] [--index] [--fix] [--verbose] [--agent <id>] [--json]
openclaw memory index [--force] [--verbose] [--agent <id>]
openclaw memory search (<query> | --query <text>) [--max-results <n>] [--min-score <n>] [--agent <id>] [--json]
openclaw memory promote [--apply] [--limit <n>] [--min-score <n>]
                         [--min-recall-count <n>] [--min-unique-queries <n>]
                         [--include-promoted] [--agent <id>] [--json]
openclaw memory promote-explain <selector> [--include-promoted] [--agent <id>] [--json]
openclaw memory rem-harness [--include-promoted] [--agent <id>] [--json]
openclaw memory rem-harness --path <file-or-dir> --grounded
openclaw memory rem-backfill --path <file-or-dir> [--stage-short-term]
openclaw memory rem-backfill --rollback | --rollback-short-term
```
- Active memory plugin (`plugins.slots.memory`, 기본 `memory-core`; `"none"`으로 disable) 이 제공.
- `--agent` 생략 시 설정된 에이전트 각각에 대해 실행; agent list 없으면 default agent.
- `search`: 위치·`--query` 둘 다 주면 `--query` wins. 둘 다 없으면 에러.
- `status --fix`: stale recall lock 복구 + promotion metadata 정규화.
- `status --index`는 `--deep` implies.
- **Dreaming**: `plugins.entries.memory-core.config.dreaming.enabled: true`로 켬. 3 phase — light / REM / deep. Deep만 `MEMORY.md` 기록. cron 자동 관리(`dreaming.frequency`, 기본 `0 3 * * *`). 출력은 `DREAMS.md` + `memory/dreaming/<phase>/YYYY-MM-DD.md`.
- Deep default threshold: `minScore=0.8, minRecallCount=3, minUniqueQueries=3, recencyHalfLifeDays=14, maxAgeDays=30`.
- Gateway 없으면 memory CLI는 fail fast (older gateway는 `secrets.resolve` 미지원).

예시:
```bash
openclaw memory search "meeting notes" --json
openclaw memory promote --apply --limit 10
```

출처: `/cli/memory`, `/concepts/dreaming`.

### 1.18 `openclaw mcp` — MCP 브리지 (server + registry)

두 역할:
1. **OpenClaw를 MCP server로**: `openclaw mcp serve` (stdio, MCP 클라이언트가 spawn).
2. **MCP server registry**: `mcp.servers` 아래 OpenClaw-managed 정의를 `list|show|set|unset`.

```bash
openclaw mcp serve [--url <url>] [--token <t> | --token-file <path>]
                    [--password <p> | --password-file <path>]
                    [--claude-channel-mode <auto|on|off>] [-v|--verbose]
openclaw mcp list
openclaw mcp show [name] [--json]
openclaw mcp set <name> <json>
openclaw mcp unset <name>
```
- `serve` 브리지 툴: `conversations_list, conversation_get, messages_read, attachments_fetch, events_poll, events_wait, messages_send, permissions_list_open, permissions_respond`.
- Event: `message, exec_approval_requested/resolved, plugin_approval_requested/resolved, claude_permission_request`. 큐는 **connect 시점부터 live-only** — 과거는 `messages_read`로.
- `--claude-channel-mode on|auto`일 때만 Claude-specific notification (`notifications/claude/channel`, `notifications/claude/channel/permission`).
- `set <name> <json>`: 한 줄 JSON 객체. Transport: stdio (`command/args/env/cwd`), sse/http (`url/headers/connectionTimeoutMs`), `streamable-http` (`transport:"streamable-http"`).

예시:
```bash
openclaw mcp serve --url wss://gateway-host:18789 --token-file ~/.openclaw/gateway.token
openclaw mcp set context7 '{"command":"uvx","args":["context7-mcp"]}'
```

출처: `/cli/mcp`.

### 1.19 `openclaw acp` — ACP 브리지 (IDE ↔ Gateway)

```bash
openclaw acp [--url <url>] [--token <t> | --token-file <path>]
             [--password <p> | --password-file <path>]
             [--session <key>] [--session-label <label>]
             [--require-existing] [--reset-session]
             [--no-prefix-cwd] [--provenance <off|meta|meta+receipt>]
             [--verbose]
openclaw acp client [--cwd <dir>] [--server <cmd>] [--server-args <args...>]
                    [--server-verbose] [--verbose]
```
- stdio ACP server. Session key를 Gateway 세션에 매핑. 기본은 isolated `acp:<uuid>`.
- `--require-existing`: key/label 없으면 실패.
- `--reset-session`: key 유지하되 새 transcript.
- 환경: runtime backend child process는 `OPENCLAW_SHELL=acp`; `acp client`가 spawn한 bridge는 `OPENCLAW_SHELL=acp-client`.
- **bridge에서 per-session `mcpServers` 거부** — gateway-level/agent-level에서 MCP 설정. ACPX에서는 `acpx` plugin bridge 쓸 것.
- **이 명령 = OpenClaw가 ACP server 역할**. 반대 (Codex/Claude를 ACP로 돌림)는 `/acp spawn` + `acpx` + [ACP Agents](/tools/acp-agents).

ACP client debug mode 권한:
- Allowlist 기반 auto-approval, trusted core tool id만.
- `read`는 `--cwd` 하위로만. 자동 승인되는 readonly class: scoped `read`, readonly search (`search`, `web_search`, `memory_search`).
- 그 외(exec-capable, mutating, interactive, control-plane)는 **명시 prompt approval 필수**.

예시:
```bash
openclaw acp --session agent:main:main --reset-session
openclaw acp client --server-args --url wss://gateway:18789 --token-file ~/.openclaw/gateway.token
```

출처: `/cli/acp`, `/tools/acp-agents`.

### 1.20 `openclaw hooks` — 에이전트 훅

```bash
openclaw hooks [list] [--eligible] [--verbose] [--json]
openclaw hooks info <name> [--json]
openclaw hooks check [--json]
openclaw hooks enable <name>
openclaw hooks disable <name>
# 설치/업데이트는 `openclaw plugins install|update`로 통합 — `hooks install|update`는 deprecated alias
```
- Workspace hooks는 기본 disabled — `hooks enable <name>`로 opt-in 필수 (config `hooks.internal.entries.<name>.enabled = true`).
- Plugin-managed hook은 enable/disable 불가 — owning plugin을 toggle.
- 활성화/비활성화 후 **gateway restart**.

번들된 훅:
- `session-memory` — `/new`/`/reset` 시 session context를 `memory/YYYY-MM-DD-slug.md`에 저장.
- `bootstrap-extra-files` — monorepo-local `AGENTS.md`/`TOOLS.md`를 `agent:bootstrap`에 주입.
- `command-logger` — 명령 이벤트를 `~/.openclaw/logs/commands.log`에 기록.
- `boot-md` — `gateway:startup` 시 (채널 시작 후) `BOOT.md` 실행.

예시:
```bash
openclaw hooks list --verbose
openclaw hooks enable session-memory
```

출처: `/cli/hooks`, `/automation/hooks`.

### 1.21 `openclaw approvals` / `openclaw exec-approvals` / `openclaw exec-policy`

`approvals`는 **local host / gateway host / node host**별 exec 승인 관리. Alias: `exec-approvals`.

```bash
openclaw approvals get [--gateway | --node <id|name|ip>] [--url <url>] [--token <t>] [--timeout <ms>] [--json]
openclaw approvals set [--gateway | --node <id|name|ip>] (--file <path> | --stdin)
openclaw approvals allowlist add <pattern> [--gateway | --node <id|name|ip>] [--agent <id|*>]
openclaw approvals allowlist remove <pattern> [--gateway | --node <id|name|ip>] [--agent <id|*>]
```
- Target flag 없으면 local approvals 파일 (`~/.openclaw/exec-approvals.json`).
- `set`은 JSON5 accept. `--file` vs `--stdin` 중 하나.
- `--agent` 기본 `*` (all agents).
- Precedence: host approvals **file이 enforceable source of truth**, `tools.exec` 요구 정책은 narrow/broaden 의도만. 노드는 node file + gateway `tools.exec` 정책 둘 다 런타임 적용.

#### `openclaw exec-policy` (local convenience only)
```bash
openclaw exec-policy show [--json]
openclaw exec-policy preset <yolo|cautious|...> [--json]
openclaw exec-policy set --host <gateway|node|...> --security <...> --ask <...> --ask-fallback <...>
```
- 로컬 전용 — 로컬 `tools.exec.*` + 로컬 approvals 파일 동시 갱신.
- `--host node` reject (노드 approvals는 node 경로로만).
- `show`는 `host=node` 스코프를 node-managed at runtime으로 표시.

YOLO 예:
```bash
openclaw exec-policy preset yolo
# 또는 수동
openclaw approvals set --stdin <<'EOF'
{ version: 1, defaults: { security: "full", ask: "off", askFallback: "full" } }
EOF
openclaw config set tools.exec.host gateway
openclaw config set tools.exec.security full
openclaw config set tools.exec.ask off
```

출처: `/cli/approvals`.

### 1.22 `openclaw cron` — 스케줄 잡

```bash
openclaw cron add --name <...> --cron <expr> --session <main|isolated|current|session:<id>> --message <...>
                   [--model <...>] [--thinking <...>]
                   [--agent <id>] [--clear-agent]
                   [--announce | --no-deliver | --best-effort-deliver | --no-best-effort-deliver]
                   [--channel <name>] [--to <target>]
                   [--light-context]
                   [--at <datetime> [--tz <iana>]] [--keep-after-run]
openclaw cron edit <job-id> [위와 같은 플래그]
openclaw cron list
openclaw cron run <job-id> [--due]
openclaw cron runs --id <job-id> [--limit <n>]
```
- Isolated job은 default `--announce`. `--no-deliver`로 internal-only. (`--deliver`는 deprecated `--announce` alias.)
- `--at`: one-shot. 기본 UTC (offset-less일 때). `--tz <iana>`로 해당 존의 벽시계. 성공 시 auto-delete (유지는 `--keep-after-run`).
- `--session current`: 생성 시점 active session에 바인딩. `session:<id>`는 명시 key.
- `--model`이 allowed 아니면 warn + agent/default fallback.
- `--light-context` (isolated agent-turn jobs): bootstrap context 비움 (full workspace bootstrap set 안 주입).
- Recurring 잡은 consecutive error 시 exponential backoff (30s→1m→5m→15m→60m), 성공하면 정상 스케줄 복귀.
- `cron run` 기본 **force-run**. `--due`면 due일 때만. 응답은 `{ok,enqueued,runId}` 즉시; 결과는 `cron runs --id <job-id>`.
- 결과가 `NO_REPLY`/`no_reply`면 delivery 전체 suppress.
- Retention: `cron.sessionRetention` (기본 `24h`) + `cron.runLog.{maxBytes,keepLines}`.
- 업그레이드: 구 잡 포맷은 `openclaw doctor --fix`로 정규화.

예시:
```bash
openclaw cron add --name "morning brief" --cron "0 7 * * *" \
    --session isolated --message "Summarize overnight updates." --light-context --no-deliver
openclaw cron edit <job-id> --announce --channel slack --to "channel:C123"
```

출처: `/cli/cron`, `/automation/cron-jobs`.

### 1.23 `openclaw infer` (alias: `openclaw capability`) — 프로바이더 추론 CLI

헤드리스 추론 표준 surface. 로컬 실행 기본, stateful surface (`tts status`)만 gateway 기본.

커맨드 트리:
- `list`, `inspect`
- `model`: `run | list | inspect | providers | auth login|logout|status`
- `image`: `generate | edit | describe | describe-many | providers`
- `audio`: `transcribe | providers`
- `tts`: `convert | voices | providers | status | enable | disable | set-provider`
- `video`: `generate | describe | providers`
- `web`: `search | fetch | providers`
- `embedding`: `create | providers`

자주 쓰는 조합:
```bash
openclaw infer model run --prompt "..." --json
openclaw infer image generate --prompt "..." --json
openclaw infer image describe --file ./img.png --model openai/gpt-4.1-mini --json
openclaw infer audio transcribe --file ./memo.m4a --language en --json
openclaw infer tts convert --text "..." --output ./out.mp3 --json
openclaw infer video generate --prompt "..." --json
openclaw infer web search --query "..." --json
openclaw infer web fetch --url https://... --json
openclaw infer embedding create --text "..." --json
```
- `image describe`, `audio transcribe`, `video describe`의 `--model`은 **반드시 `<provider/model>`**.
- JSON envelope: `ok, capability, transport, provider, model, attempts, outputs, error`.
- Pitfall: `openclaw infer media image ...` 아님 — `openclaw infer image ...`.

출처: `/cli/infer`.

### 1.24 기타 (발견됨, 이 문서 범위 밖 — 경로만 표시)

- `openclaw acp` — §1.19
- `openclaw onboard` — 게이트웨이 초기 설정 (writes `gateway.mode=local`). 본문에는 상세 스캔 안 함.
- `openclaw setup` — guided setup. 상세 미명시(이 조사 범위 밖).
- `openclaw update`, `openclaw uninstall`, `openclaw dashboard`, `openclaw daemon`, `openclaw sandbox`, `openclaw node(s)`, `openclaw nodes`, `openclaw browser`, `openclaw clawbot`, `openclaw devices`, `openclaw directory`, `openclaw dns`, `openclaw docs`, `openclaw flows`, `openclaw message`, `openclaw onboard`, `openclaw pairing`, `openclaw qr`, `openclaw secrets`, `openclaw security`, `openclaw system`, `openclaw voicecall`, `openclaw webhooks`, `openclaw wiki`, `openclaw completion`, `openclaw configure` — `docs/cli/`에 존재. 주요 6개 외의 전수 옵션은 **이 문서에 수록 안 함** — 필요시 해당 경로 fetch.

### 참조 URL (섹션 1)
- https://docs.openclaw.ai/cli/agents
- https://docs.openclaw.ai/cli/agent
- https://docs.openclaw.ai/cli/sessions
- https://docs.openclaw.ai/cli/gateway
- https://docs.openclaw.ai/cli/doctor
- https://docs.openclaw.ai/cli/health
- https://docs.openclaw.ai/cli/status
- https://docs.openclaw.ai/cli/logs
- https://docs.openclaw.ai/cli/config
- https://docs.openclaw.ai/cli/plugins
- https://docs.openclaw.ai/cli/channels
- https://docs.openclaw.ai/cli/tui
- https://docs.openclaw.ai/cli/reset
- https://docs.openclaw.ai/cli/backup
- https://docs.openclaw.ai/cli/models
- https://docs.openclaw.ai/cli/skills
- https://docs.openclaw.ai/cli/memory
- https://docs.openclaw.ai/cli/mcp
- https://docs.openclaw.ai/cli/acp
- https://docs.openclaw.ai/cli/hooks
- https://docs.openclaw.ai/cli/approvals
- https://docs.openclaw.ai/cli/cron
- https://docs.openclaw.ai/cli/infer

---

## 2. TUI 키바인딩 + 레이아웃

`openclaw tui` 실행 시. Gateway와 WebSocket으로 연결. 등록 시 `mode: "tui"`.

### 2.1 화면 영역
- **Header**: connection URL, current agent, current session
- **Chat log**: 사용자/어시스턴트/시스템/툴 카드
- **Status line**: connecting/running/streaming/idle/error
- **Footer**: connection + agent + session + model + think/fast/verbose/trace/reasoning + token counts + deliver
- **Input**: autocomplete 포함 텍스트 에디터

### 2.2 키바인딩 (docs에 명시된 것만)
| 키 | 동작 |
|---|---|
| `Enter` | 메시지 전송 |
| `Esc` | active run 중단 |
| `Ctrl+C` | 입력 클리어 (연속 2회 → 종료) |
| `Ctrl+D` | 종료 |
| `Ctrl+L` | model picker |
| `Ctrl+G` | agent picker |
| `Ctrl+P` | session picker |
| `Ctrl+O` | tool output 확장/축소 토글 |
| `Ctrl+T` | thinking visibility 토글 (history reload) |

`Ctrl+R`, 방향키, `Tab` 등은 **docs에 미명시**.

### 2.3 세션 모델
- Agent는 Gateway가 노출하는 unique slug. 예: `main`, `research`.
- Session key 저장 포맷: `agent:<agentId>:<sessionKey>`.
  - `/session main` → `agent:<currentAgent>:main`으로 자동 확장
  - `/session agent:other:main` → 다른 에이전트의 session으로 명시 전환
- Scope:
  - `per-sender` (기본): agent당 여러 세션
  - `global`: TUI는 항상 `global` 사용 (picker가 비어 있을 수 있음)

### 2.4 Delivery
- 기본은 **channel delivery OFF** (Gateway에만 전송).
- 켜는 3가지:
  - TUI 입력에서 `/deliver on`
  - Settings 패널
  - 실행 시 `openclaw tui --deliver`

### 2.5 로컬 쉘 — `!` 프리픽스
- 라인 맨 앞에 `!` → TUI 호스트에서 로컬 쉘 실행.
- 세션당 최초 1회 permission 프롬프트 — 거부 시 세션 내내 `!` disabled.
- 프레시 non-interactive shell, TUI cwd. `cd`/env 누적 안 됨.
- env: `OPENCLAW_SHELL=tui-local`.
- 단독 `!`는 일반 메시지로 전송. 선행 공백 있으면 로컬 exec 발동 안 함.

### 2.6 테마
- Assistant 본문은 터미널 기본 foreground 유지 (라이트/다크 양쪽 가독).
- 자동감지 실패 시:
  - `OPENCLAW_THEME=light` — 라이트 강제
  - `OPENCLAW_THEME=dark` — 다크 팔레트 강제

### 2.7 히스토리·스트리밍
- 연결 시 최신 히스토리 load (기본 200, `--history-limit <n>`).
- Streaming은 in-place 업데이트 후 finalize.
- Agent tool events 수신 → 툴 카드 갱신.
- Reconnect는 system message로 표시, 이벤트 gap도 로그에 surface.

### 2.8 Picker / 오버레이
- Model picker, Agent picker, Session picker (현재 agent 한정)
- Settings: deliver 토글, tool output 확장, thinking visibility

### 2.9 트러블슈팅
- 메시지 응답 없음:
  - TUI 내에서 `/status`
  - 로그: `openclaw logs --follow`
  - 에이전트 실행 가능 체크: `openclaw status`, `openclaw models status`
  - 채널 딜리버리 기대하면 `/deliver on` 또는 `--deliver`
- `disconnected` 상태 → Gateway 실행 + `--url/--token/--password` 확인
- Agent picker 비어 있음 → `openclaw agents list` 확인
- Session picker 비어 있음 → global scope이거나 세션 없음

### 참조 URL (섹션 2)
- https://docs.openclaw.ai/web/tui
- https://docs.openclaw.ai/cli/tui

---

## 3. 슬래시 커맨드

슬래시 커맨드는 **standalone 메시지**로 전송 (`/` 로 시작). 호스트-only bash는 `! <cmd>` (또는 `/bash <cmd>` alias).

두 시스템:
- **Commands**: standalone `/...`
- **Directives**: `/think`, `/fast`, `/verbose`, `/trace`, `/reasoning`, `/elevated`, `/exec`, `/model`, `/queue`
  - 모델에 전달 전 stripped
  - 일반 메시지 안에 섞여 있으면 "inline hint" — 세션 설정 persist 안 함
  - Directive-only 메시지면 세션에 persist + ack
  - **authorized sender에게만 적용** (`commands.allowFrom` 또는 channel allowlist/pairing + `commands.useAccessGroups`)
  - 미인증 발신자가 보내면 plain text로 취급

### 3.1 설정 (`commands.*`)

```json5
{
  commands: {
    native: "auto",            // Discord/Telegram on, Slack off
    nativeSkills: "auto",
    text: true,                // default
    bash: false,               // /bash + "! <cmd>"
    bashForegroundMs: 2000,    // 0이면 즉시 background
    config: false,
    mcp: false,
    plugins: false,
    debug: false,
    restart: true,
    ownerAllowFrom: ["discord:123456789012345678"],
    ownerDisplay: "raw",
    ownerDisplaySecret: "${OWNER_ID_HASH_SECRET}",
    allowFrom: { "*": ["user1"], discord: ["user:123"] },
    useAccessGroups: true,
  },
}
```

- `native=false`면 Discord/Telegram에서 기존 등록 커맨드 clear. Slack은 Slack app에서 수동 관리.
- `bash`: `tools.elevated` allowlist 요구.
- `allowFrom`이 설정되면 **그게 유일한 authorization source** — channel allowlist/pairing/`useAccessGroups` 무시.
- 채널별 오버라이드: `channels.discord.commands.native|nativeSkills`, `channels.telegram.commands.native|nativeSkills`, `channels.slack.commands.native|nativeSkills` (bool 또는 `"auto"`).

### 3.2 Inline shortcut (authorized만, message 안에 박혀 있어도 동작)
- `/help`, `/commands`, `/status`, `/whoami` (`/id`)
- 즉시 실행, 모델에 보이기 전 stripped, 나머지 텍스트는 정상 진행. 예: `hey /status`.
- 미인증은 silent ignore (`/...` 토큰은 plain text).

### 3.3 Core 빌트인 명령

세션 제어:
- `/new [model]` — 새 세션 시작. alias `/reset`.
- `/compact [instructions]` — session context 압축.
- `/stop` — 현재 run abort (사용자 채팅에서 쓰면 모든 subagent cascade).
- `/session idle <duration|off>` — thread-binding idle 타임아웃.
- `/session max-age <duration|off>` — thread-binding 하드 cap.

Directives (persist vs inline hint):
- `/think <off|minimal|low|medium|high|xhigh>` (alias `/thinking`, `/t`)
- `/verbose on|off|full` (alias `/v`)
- `/trace on|off`
- `/fast [status|on|off]`
- `/reasoning [on|off|stream]` (alias `/reason`)
- `/elevated [on|off|ask|full]` (alias `/elev`)
- `/exec host=<auto|sandbox|gateway|node> security=<deny|allowlist|full> ask=<off|on-miss|always> node=<id>`
- `/model [name|#|status]` — status, numbered picker, fuzzy 매칭. Discord는 interactive picker.
- `/models [provider] [page] [limit=<n>|size=<n>|all]`
- `/queue <mode>` — `steer | interrupt | followup | collect | steer-backlog` + options (`debounce:2s cap:25 drop:summarize`)

표시·조회:
- `/help`
- `/commands` — 생성된 카탈로그
- `/tools [compact|verbose]` — **runtime 질문: "이 에이전트가 지금 쓸 수 있는 것"**. session-scoped (agent/channel/thread/sender/model 바뀌면 달라짐).
- `/status` — runtime status + provider usage/quota.
- `/tasks` — 현재 세션의 active/recent background task.
- `/context [list|detail|json]` — context 구성 설명.
- `/usage off|tokens|full|cost` — per-response usage footer 제어 / `/usage cost`는 local cost 요약.
- `/export-session [path]` — HTML export (alias `/export`).
- `/whoami` — sender id (alias `/id`).

Exec·승인:
- `/skill <name> [input]`
- `/allowlist [list|add|remove] ...` — text-only. `add|remove`는 `commands.config=true` 필요 + 채널 `configWrites` 존중.
- `/approve <id> <decision>` — exec approval prompt 해소.

Focus / thread (Discord 등 thread-binding 지원 채널만):
- `/focus <target>` — 현재 Discord thread 또는 Telegram topic을 세션 타겟에 바인딩.
- `/unfocus` — 바인딩 제거.
- `/agents` — 현재 세션의 thread-bound agents.
- `/kill <id|#|all>` — subagent abort (alias `/tell`은 `/steer`).
- `/steer <id|#> <message>` — steering message (alias `/tell`).

Subagents:
- `/subagents list|kill|log|info|send|steer|spawn`
  - `list`, `kill <id|#|all>`, `log <id|#> [limit] [tools]`, `info <id|#>`, `send <id|#> <message>`, `steer <id|#> <message>`, `spawn <agentId> <task> [--model <model>] [--thinking <level>]`
- `/stop` vs `/subagents kill all`: `/stop`은 현재 run + cascade all; `kill all`은 requester 쪽 sub-agent만.

ACP (외부 하네스):
- `/acp spawn|cancel|steer|close|sessions|status|set-mode|set|cwd|permissions|timeout|model|reset-options|doctor|install|help` — 세부는 `/tools/acp-agents`.

Side question:
- `/btw <question>` — 현재 세션 context 기반, tool-less one-shot, transcript 미기록, 미래 세션 context 안 바꿈.

Owner-only (기본 disabled):
- `/config show|get|set|unset` — `commands.config: true` 필요. **On-disk** `openclaw.json` 쓰기. Persist across restart.
- `/mcp show|get|set|unset` — `commands.mcp: true`. `mcp.servers`만.
- `/plugins list|inspect|show|get|install|enable|disable` (alias `/plugin` — 읽기 flow에서만) — `commands.plugins: true`. `enable|disable`은 config만 바꿈, install/uninstall 아님. 변경 후 restart 필요.
- `/debug show|set|unset|reset` — `commands.debug: true`. **Runtime-only** overrides (메모리, 디스크 X). `/debug reset`으로 모두 클리어.
- `/send on|off|inherit` — send policy.

기타:
- `/tts on|off|status|provider|limit|summary|audio|help` — `/tools/tts`.
- `/restart` — 기본 enabled; `commands.restart: false`면 막힘.
- `/activation mention|always` — 그룹 활성화 모드.
- `/bash <command>` — text-only. alias `! <command>`. `commands.bash: true` + `tools.elevated`.
- `!poll [sessionId]` — background bash job 체크.
- `!stop [sessionId]` — background bash job stop.

### 3.4 Generated dock commands

채널 플러그인이 native 커맨드를 지원할 때 자동 생성. 현재 번들:
- `/dock-discord` (alias `/dock_discord`)
- `/dock-mattermost` (alias `/dock_mattermost`)
- `/dock-slack` (alias `/dock_slack`)
- `/dock-telegram` (alias `/dock_telegram`)

### 3.5 번들 플러그인 커맨드

- `/dreaming [on|off|status|help]` — 메모리 dreaming 토글 (§1.17).
- `/pair [qr|status|pending|approve|cleanup|notify]` — 디바이스 페어링.
- `/phone status|arm <camera|screen|writes|all> [duration]|disarm` — 폰 노드 high-risk 일시 무장.
- `/voice status|list [limit]|set <voiceId|name>` — Talk voice config. Discord에서는 native `/talkvoice`.
- `/card ...` — LINE 리치 카드.
- `/codex status|models|threads|resume|compact|review|account|mcp|skills` — 번들 Codex app-server harness.
- QQBot only: `/bot-ping`, `/bot-version`, `/bot-help`, `/bot-upgrade`, `/bot-logs`.

### 3.6 Dynamic skill commands

- `/skill <name> [input]` — generic entry.
- 스킬/플러그인이 직접 커맨드 등록 시 `/prose` 같은 이름으로 노출.
- 이름은 `a-z0-9_`, 32자 이내, 충돌 시 숫자 suffix (`_2`).
- `command-dispatch: tool`로 선언하면 모델 경유 없이 툴로 직접 라우팅.

### 3.7 Surface별 주의

- **Text**: 일반 채팅 세션 (DM은 `main` 공유, group은 각자 세션).
- **Native**: isolated session —
  - Discord: `agent:<agentId>:discord:slash:<userId>`
  - Slack: `agent:<agentId>:slack:slash:<userId>` (prefix는 `channels.slack.slashCommand.sessionPrefix`)
  - Telegram: `telegram:slash:<userId>` (chat session을 `CommandTargetSessionKey`로 타겟)
- **`/stop`은 active chat session** 타겟.
- **Slack 예외**: `/status` reserved → `/agentstatus`로 등록. 텍스트 `/status`는 여전히 동작. Slack 인자 메뉴는 ephemeral Block Kit 버튼.
- **Discord 전용 native**: `/vc join|leave|status` (voice channel; `channels.discord.voice` + native 필요, 텍스트 불가).
- **Discord thread-binding commands** (`/focus`, `/unfocus`, `/agents`, `/session idle`, `/session max-age`)는 `session.threadBindings.enabled` 또는 `channels.discord.threadBindings.enabled` 필요.
- **인자 자동완성**: Discord autocomplete + 옵션 생략 시 버튼 메뉴. Telegram/Slack은 choices 있으면 버튼 메뉴.

### 3.8 기타 동작 규칙

- `:` 옵션: `/think: high`, `/send: on`, `/help:` 동작.
- `/new <model>`: alias / `provider/model` / provider (fuzzy). 매칭 실패 시 메시지 본문으로.
- `/fast`는 provider-specific:
  - OpenAI/OpenAI Codex: `service_tier=priority` (Responses)
  - Anthropic (public, OAuth 포함): `service_tier=auto` 또는 `standard_only`
- `/fast on|off`은 세션 override persist. 해제는 Sessions UI `inherit` 옵션.
- `/model`은 즉시 persist. 런 중이면 pending 마크 후 clean retry에서 switch.
- `/reasoning`, `/verbose`, `/trace`는 group chat 노출 위험 — 기본 off 권장.
- `/allowlist add|remove --account <id>`는 multi-account 채널에서 target account의 `configWrites` 존중.
- `/plugins install <spec>`은 `openclaw plugins install`과 같은 spec 수용 (local path/archive, npm, `clawhub:<pkg>`).
- `/verbose`는 tool 실패 상세 노출용 — off 기본.
- **Fast path**: authorized sender의 command-only 메시지는 queue+model 우회 즉시 처리.
- **Group mention gating**: authorized command-only 메시지는 mention 요구사항 우회.

### 3.9 사용 surface 요약

- **Provider usage/quota** (예: "Claude 80% left") → `/status`에 표시.
- **Token/cache 라인** → `/status`. live snapshot sparse할 때 트랜스크립트 최신 entry로 백필 (live nonzero 우선).
- **Per-response tokens/cost** → `/usage off|tokens|full` (normal reply에 append).
- **Local cost summary** → `/usage cost` (OpenClaw 세션 로그에서).
- **Model/auth/endpoint** → `/model status` (usage 아님).

### 참조 URL (섹션 3)
- https://docs.openclaw.ai/tools/slash-commands
- https://docs.openclaw.ai/tools/subagents
- https://docs.openclaw.ai/tools/acp-agents
- https://docs.openclaw.ai/tools/btw
- https://docs.openclaw.ai/concepts/compaction

---

## 4. 흔히 묶이는 워크플로

### 4.1 "게이트웨이 죽음 → 복구" (C 감시 패턴)

```bash
# 1) 상태 확인
openclaw health --json --timeout 8000
# 2) 세부 진단
openclaw status --deep --json
openclaw gateway probe --json
# 3) 자동 수리 시도
openclaw doctor --fix --non-interactive
# 4) config 수정 롤백 필요하면
git -C ~/.openclaw revert --no-edit HEAD
openclaw gateway restart --json
# 5) 로그로 원인 확인
openclaw logs --limit 500 --json --local-time
```

### 4.2 "새 에이전트 부트스트랩"

```bash
# 1) 생성 + 워크스페이스 + 라우팅 (non-interactive)
openclaw agents add a1 --workspace ~/.openclaw/workspace-a1 \
    --model anthropic/claude-sonnet-4-6 \
    --bind telegram:a1 --non-interactive
# 2) IDENTITY.md 쓴 후 identity 반영
openclaw agents set-identity --workspace ~/.openclaw/workspace-a1 --from-identity
# 3) 바인딩 확인
openclaw agents bindings --agent a1 --json
# 4) 샌드박스/권한 확인 (roots + tools + subagents 설정은 openclaw.json에서 직접)
openclaw config validate --json
# 5) 헬스
openclaw doctor --fix
```

### 4.3 "세션 정리 + 토큰 관찰"

```bash
# 1) 모든 에이전트 세션 프리뷰
openclaw sessions cleanup --all-agents --dry-run --json
# 2) 특정 key 보호하고 enforce
openclaw sessions cleanup --all-agents --enforce --active-key "agent:main:telegram:direct:123"
# 3) Usage/비용 요약
openclaw gateway usage-cost --days 7 --json
# 4) 모델 auth 프로브 (비용 주의)
openclaw models status --probe --probe-timeout 8000 --json
```

### 4.4 "플러그인 설치 + 롤백"

```bash
# 1) 사전 dry-run (config가 valid한지)
openclaw config validate --json
# 2) ClawHub + pin
openclaw plugins install clawhub:openclaw-codex-app-server@1.2.3 --pin
# 3) Inspect
openclaw plugins inspect openclaw-codex-app-server --json
# 4) 문제면 uninstall (파일 유지)
openclaw plugins uninstall openclaw-codex-app-server --keep-files
# 5) 전체 업데이트 dry-run
openclaw plugins update --all --dry-run
```

### 4.5 "TUI에서 라이브 오케스트레이션"

```bash
# 1) 게이트웨이
openclaw gateway restart
# 2) TUI (특정 agent 명시 세션)
openclaw tui --session agent:work:main --deliver
#    └→ 입력창에서 서브에이전트 스폰
#       /subagents spawn a1 "shared/tasks/a1-today.md 읽고 output/a1-<date>.md에 써"
#    └→ 상태
#       /subagents list
#       /tasks
#    └→ 특정 서브에이전트로 steering
#       /subagents steer 1 "우선순위는 A>B"
#    └→ 중지
#       /stop    (현재 세션 + cascade)
# 3) TUI 종료: Ctrl+D 또는 /exit
```

### 4.6 "Cron 잡 추가 + 점검"

```bash
openclaw cron add --name "morning-brief" --cron "0 7 * * *" \
  --session isolated --agent ops \
  --message "overnight 업데이트 요약" \
  --announce --channel slack --to "channel:C1234567890" \
  --light-context
openclaw cron list
openclaw cron run <job-id>           # force-run
openclaw cron runs --id <job-id> --limit 20
```

---

## 미명시 / 주의

- TUI `Ctrl+R`, 방향키, `Tab`의 구체 동작은 **docs에 미명시**.
- `openclaw setup`/`update`/`uninstall`/`onboard`/`daemon`/`sandbox`/`nodes`/`browser`/`wiki`/`webhooks`/`secrets` 등 서브커맨드의 세부 플래그는 이 조사 **범위 밖** — 필요시 `docs/cli/<name>.md`를 직접 fetch.
- `/pair`, `/phone`, `/voice`, `/card`, `/codex`의 서브 플래그 **세부 semantic은 slash-commands 페이지에서 자세히는 안 줌** — 각 플러그인 페이지 참조 (`/channels/pairing`, `/plugins/codex-harness`, 등).
- `openclaw agents set-identity`의 `--theme` 값 enum은 미명시 (자유 string으로 보임).
- `agent-dir`를 여러 에이전트가 공유할 때 auth 충돌 상세는 `/cli/agents`에 경고만 있고 정확한 merge 순서는 `/tools/subagents`의 auth 섹션에 따라 "agent overrides main"로 표시.
- `commands.allowFrom`에서 `"*"` 글로벌 vs provider-specific 우선순위는 "provider가 override"만 명시, 충돌 시 precedence 디테일 미명시.
