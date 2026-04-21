# 05. Hermes Agent 하네스 — 내부 구조·CLI·슬래시·루틴 완전 해부

> **목적**: Hermes Agent를 "OpenClaw 대체 런타임"으로 실제 돌리거나, C 에이전트의 alert·cron·모델 스위치 레이어로 얇게 흡수할 때 필요한 **모든 표면**(CLI / 슬래시 / cron / 채널 / 내부 루프 / 압축 / Honcho / skill / MCP / 세션 / provider / 설정 / migrate / 함정)을 한 문서에 정리.
> **조사일**: 2026-04-19. 저장소 main 브랜치 HEAD 기준.
> 이전 문서 `03_hermes_for_C.md`의 판단(= "Day 1 순수 Python 데몬, Hermes는 얇게")은 유지. 이 문서는 그 판단을 근거로 쓰려고 **실제 표면과 동작을 뽑은 참조 자료**다.

---

## 0. 요약 카드

| 항목 | 값 |
|---|---|
| 설치 | `pip install hermes-agent` / `curl install.sh | bash` |
| Python | 3.11+ (3.10 일부, 3.13까지 지원 추정) |
| OS | Linux · macOS · WSL2 · Android Termux `.[termux]` extra · Windows 네이티브 **미지원** |
| 엔트리 | `hermes` (TUI/CLI) / `hermes gateway` (메신저 브리지) / `hermes acp` (ACP 서버) |
| 설정 루트 | `~/.hermes/` (환경변수 `HERMES_HOME`으로 이동 · profile 지원) |
| 대표 슬래시 | `/new /compress /model /skills /cron /memory /usage /retry /undo` 외 40+ |
| CLI 서브커맨드 수 | 30+ (chat/model/gateway/cron/webhook/skills/mcp/sessions/profiles/...) |
| 프레임워크 위치 | Nous Research · MIT · 자기 포지션 = "OpenClaw 대체재" |
| 소스 | https://github.com/NousResearch/hermes-agent (main) |

---

## 1. 설치·부팅

### 1.1 설치

**권장**: 프로젝트 설치 스크립트
```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

**pip 직접**:
```bash
pip install hermes-agent
```

**소스 개발 설치**:
```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
./setup-hermes.sh          # uv venv + .[all] + ~/.local/bin/hermes 심볼릭
# 또는
uv venv venv --python 3.11
source venv/bin/activate
uv pip install -e ".[all,dev]"
python -m pytest tests/ -q
```

**Termux(Android)**: 전체 `.[all]` extra는 Android-비호환 voice 의존성이 포함돼서 `.[termux]` extra 를 쓴다. 상세는 docs/getting-started/termux.

**Windows**: 네이티브 미지원. WSL2 위에서 돌려라.

### 1.2 Python 버전 정책 (from `hermes_cli/doctor.py`)

`run_doctor()`의 체크:
- **>=3.11** → OK (RL Training 의존성 `tinker`가 3.11+ 요구)
- 3.10 → OK + "3.11+ recommended" 경고
- 3.8~3.9 → warn "3.10+ recommended"
- <3.8 → fail "upgrade"

### 1.3 부팅 — 두 상주 모드

```bash
hermes                     # 대화형 TUI 기본 진입. TTY 없으면 에러.
hermes gateway             # 메신저 게이트웨이 포그라운드.
hermes gateway start       # 데몬(백그라운드) 시작.
hermes gateway install     # systemd user service 설치 (Linux).
hermes acp                 # VS Code/Zed 등 ACP 서버 모드.
```

둘은 완전 별개 프로세스다. **같은 `~/.hermes/` 공유**하지만 서로의 세션·AIAgent 인스턴스는 각자 캐시. Gateway는 `gateway/run.py`의 `GatewayRunner`가, TUI는 `cli.py`의 `HermesCLI`가 메인 루프. TUI 재진입 방식(`hermes --tui`)은 Ink(React) 프론트엔드 + Python JSON-RPC 백엔드 구조(`ui-tui/`, `tui_gateway/`).

### 1.4 `~/.hermes/` 디렉토리 트리

아래는 코드 베이스에서 직접 확인되는 경로들. `hermes_constants.get_hermes_home()`이 base.

```
~/.hermes/
├── config.yaml              # 메인 설정 (하단 §13)
├── .env                     # API 키 (하단 §13)
├── auth.json                # OAuth 토큰 (Nous Portal 등)
├── SOUL.md                  # 페르소나 파일 (agent identity seed)
├── active_profile           # 활성 프로파일 이름 sticky
├── memories/
│   ├── MEMORY.md            # 에이전트 큐레이션 메모리
│   └── USER.md              # 사용자 프로파일
├── skills/                  # 사용자 skill 디렉토리
│   └── openclaw-imports/    # migrate로 가져온 것들
├── skins/                   # 사용자 정의 테마 YAML
├── scripts/                 # 루틴에서 쓰는 Python 전처리
├── cron/
│   ├── jobs.json            # 스케줄 저장소
│   ├── output/{job_id}/     # 실행 결과 md
│   └── .tick.lock           # 동시 tick 방지 파일락
├── sessions.db              # SQLite FTS5 세션 스토어
├── logs/
│   ├── agent.log
│   ├── errors.log
│   └── session_*.json       # trajectory
├── tts/                     # migrate로 가져온 TTS assets
├── migration/openclaw/<ts>/ # 마이그레이션 리포트
└── profiles/<name>/         # profile별 fully isolated HERMES_HOME
```

참조: `AGENTS.md`, `hermes_constants.py`, `cron/jobs.py`, `hermes_cli/main.py`.

### 1.5 프로파일 (multi-instance)

`hermes -p coder` / `hermes --profile coder` → `HERMES_HOME=~/.hermes/profiles/coder`로 세팅. 모든 상태(세션·메모리·skill·gateway·API 키) 완전 격리.

- `hermes profile list|use|create|delete|show|alias|rename|export|import`
- `active_profile` 파일로 sticky default
- Gateway adapter가 token lock(`gateway.status.acquire_scoped_lock`)으로 두 프로파일이 **같은 bot token 동시 점유 방지**

---

## 2. CLI 명령어 전수조사

`hermes_cli/main.py`의 argparse `subparsers` 기준. 약 30개 이상의 최상위 서브커맨드.

### 2.1 `hermes` / `hermes chat` — 대화형 진입

```bash
hermes [--model MODEL] [--provider NAME] [--profile NAME]
       [--session-id ID] [--skip-memory] [--skip-context-files]
       [--worktree] [--tui] [--quiet] [--trajectories]
       [--yolo] [--max-iterations N] [--toolsets T1,T2] [--disable-toolsets T1]
       [--personality NAME] [--skin NAME] [--stdin-message MSG]
```

모든 플래그는 argparse에서 확인한 chat_parser 인자(일부 샘플). 기본은 `chat` 서브커맨드가 default action.

**예시**:
```bash
hermes                                   # TUI 기본
hermes --model google/gemini-3-pro --provider openrouter
HERMES_TUI=1 hermes                      # Ink TUI 강제
hermes -p coder --skip-memory            # 프로파일 coder, 메모리 주입 없이
```

### 2.2 `hermes model` — 모델 스위치 / 카탈로그

argparse 정의 (main.py 라인 6519~6561):
```bash
hermes model                             # 대화형 선택 메뉴(curses)
hermes model <MODEL>                     # 직접 설정
hermes model --provider <PROVIDER>       # provider 고정
hermes model --global                    # config.yaml에 영구 저장
hermes model --list                      # 현재 provider의 모델 리스트
hermes model --show                      # 현재 선택 표시
hermes model --base-url <URL>            # custom endpoint
hermes model --api-key <KEY>             # 인라인 키
```

모델 스위치 파이프라인(`hermes_cli/model_switch.py`): **parse flags → alias resolve → provider resolve → credential resolve → normalize model name → metadata lookup → build result**. `--provider` 플래그 배타적. `provider:model` 콜론 문법은 **금지**(콜론은 OpenRouter variant `:free`/`:extended`/`:fast` 전용).

Nous Hermes 3/4 모델은 **비-agentic**이라 경고 출력(`_NOUS_HERMES_NON_AGENTIC_RE`).

**예시**:
```bash
hermes model anthropic/claude-opus-4.6 --global
hermes model qwen3-coder --provider custom --base-url http://localhost:11434/v1
```

### 2.3 `hermes gateway` — 메신저 상주 프로세스

```bash
hermes gateway                 # 포그라운드 run (기본)
hermes gateway run [--log-level] [--no-auto-stop] [--drain-timeout N]
hermes gateway start [--log-level] [--system]
hermes gateway stop [--system] [--force]
hermes gateway restart [--log-level] [--system]
hermes gateway status [--deep] [--json]
hermes gateway install [--force] [--system] [--user]       # systemd unit 설치
hermes gateway uninstall [--system]
hermes gateway setup                   # 플랫폼 토큰 대화형 구성
hermes gateway migrate-legacy [--dry-run] [--source PATH]  # 구버전 경로 이관
```

- `--system`: root systemd unit (서버용) · 없으면 systemd user unit
- `doctor`가 linger 상태(`loginctl enable-linger $USER`) 체크해서 로그아웃 후 죽는 케이스 경고
- `status --deep`: 소켓 응답까지 확인

**예시**:
```bash
sudo hermes gateway install --system
hermes gateway status --json
```

### 2.4 `hermes setup` — 대화형 마법사

```bash
hermes setup [--force] [--skip-openclaw-check] [--skip-provider]
```

- `~/.openclaw` 있으면 자동 감지 → OpenClaw migrate 먼저 권유
- provider 선택 → 키 입력 → model 선택 → tool 활성화 → config.yaml 저장

### 2.5 `hermes cron` — 스케줄러

argparse(main.py 6869~6965):
```bash
hermes cron list [--all]               # --all 하면 paused/completed 포함
hermes cron create <SCHED> <PROMPT>
     [--name NAME] [--deliver CHANNEL] [--repeat N]
     [--skill SKILL | --skills a,b,c] [--script PATH]
hermes cron edit <JOB_ID>
     [--schedule S] [--prompt P] [--name N] [--deliver D] [--repeat N]
     [--skill S] [--skills S1,S2] [--script P] [--deliver-add] [--deliver-remove]
hermes cron pause <JOB_ID>
hermes cron resume <JOB_ID>
hermes cron run <JOB_ID>                # 즉시 1회 실행
hermes cron remove <JOB_ID>
hermes cron status                      # gateway 살아있는지
hermes cron tick                        # 한 번 tick 실행(cron 대체 실행)
```

**cron 문법 (from `cron/jobs.py::parse_schedule`)** — 4가지 형식:

| 형식 | 예시 | 의미 |
|---|---|---|
| Duration (one-shot) | `30m`, `2h`, `1d` | 지금으로부터 N분/시간/일 뒤 1회 |
| Interval | `every 30m`, `every 2h` | 반복 |
| Cron 표현식 | `0 9 * * *`, `*/15 * * * *` | **5필드** (minute hour day month weekday) · `croniter` 사용 |
| ISO timestamp | `2026-04-20T14:00` | 1회 고정 시간 |

6필드는 코드상 `len(parts) >= 5`로 허용하긴 하나 croniter가 거부할 수 있다. 사실상 **5필드가 표준**.

**grace 윈도우**: interval/cron 둘 다 `period/2`, 120초~2시간 범위로 자동 catch-up. daily 잡이 2시간 놓쳐도 따라잡음.

**`[SILENT]` 패턴** (from `cron/scheduler.py::SILENT_MARKER`):
- 에이전트가 응답 **맨 앞에 `[SILENT]`**를 쓰면 delivery 억제.
- 출력은 로컬 파일(`~/.hermes/cron/output/{job_id}/{ts}.md`)에 감사용으로 저장.
- "변화 없으면 알림 안 감" 모니터링 패턴의 핵심.

**`--deliver` 채널 값**:
- `local` : 파일에만 저장, 전송 안함 (기본)
- `origin` : 잡을 만든 원래 채널(작성 시점 messaging origin). origin 없으면 각 플랫폼 home channel로 fallback.
- `telegram`, `discord`, `slack`, `whatsapp`, `signal`, `matrix`, `mattermost`, `homeassistant`, `dingtalk`, `feishu`, `wecom`, `wecom_callback`, `weixin`, `sms`, `email`, `webhook`, `bluebubbles`, `qqbot` (from `_KNOWN_DELIVERY_PLATFORMS`)
- `telegram:CHAT_ID:THREAD_ID`, `slack:C12345`, `sms:+15551234567` — 특정 타겟
- 쉼표 여러 채널 동시: `--deliver telegram,slack`

각 플랫폼 home 채널 환경변수 (from `_HOME_TARGET_ENV_VARS`):
- `TELEGRAM_HOME_CHANNEL`, `DISCORD_HOME_CHANNEL`, `SLACK_HOME_CHANNEL`, `SIGNAL_HOME_CHANNEL`, `MATTERMOST_HOME_CHANNEL`, `MATRIX_HOME_ROOM`, `SMS_HOME_CHANNEL`, `EMAIL_HOME_ADDRESS`, `DINGTALK_HOME_CHANNEL`, `FEISHU_HOME_CHANNEL`, `WECOM_HOME_CHANNEL`, `WEIXIN_HOME_CHANNEL`, `BLUEBUBBLES_HOME_CHANNEL`, `QQBOT_HOME_CHANNEL`.

**`--script` 주입**: Python 스크립트를 **에이전트 호출 전**에 실행. stdout이 에이전트 context로 들어감. "기계적 작업(fetch, diff)은 스크립트, 추론은 에이전트"의 분업 패턴. `hermes-already-has-routines.md` 핵심 차별점.

**jobs.py 내부 자료구조** (요약):
```python
job = {
    "id": "<uuid>",
    "name": "Human-friendly name",
    "schedule": {"kind": "cron|interval|once", "expr": "0 9 * * *", "display": "..."},
    "prompt": "Task instruction for the agent",
    "deliver": "telegram,slack" | "local" | "origin:telegram:...",
    "skills": ["arxiv", "obsidian"],  # 복수, legacy 단수 `skill`도 함께 유지됨
    "script": "~/.hermes/scripts/watch.py",
    "repeat": {"times": 5, "completed": 2},
    "enabled": True,
    "state": "scheduled|paused|completed",
    "origin": {"platform": "telegram", "chat_id": "...", "thread_id": "..."},
    "last_run_at": "ISO ts",
    "last_status": "ok|error",
    "last_error": "...",
    "next_run_at": "ISO ts",
    "last_delivery_error": "...",
}
```

저장: `~/.hermes/cron/jobs.json` (0600), 출력: `~/.hermes/cron/output/{job_id}/{ts}.md`.

**예시 2개**:
```bash
# 매일 09:00 backlog triage를 claude sonnet으로 돌려 텔레그램/슬랙 동시 전송
hermes cron create "0 9 * * *" \
  "Top 3 backlog issues, propose fix plan." \
  --name "AM triage" --deliver telegram,slack \
  --skills "arxiv,obsidian"

# 매 시간 웹사이트 스크린샷 diff — 변화 없으면 [SILENT]
hermes cron create "every 1h" \
  "If pricing changed, describe what. Else respond with [SILENT]." \
  --script ~/.hermes/scripts/diff_pricing.py \
  --name "Pricing monitor" --deliver telegram
```

### 2.6 `hermes webhook` — API 트리거

```bash
hermes webhook subscribe <NAME>
     --events "EVENT1,EVENT2"     # GitHub event types 등
     --prompt "TEMPLATE {var}"    # payload 필드 치환
     [--skills S1,S2] [--deliver CH] [--hmac-secret S] [--allowed-ips ...]
hermes webhook list
hermes webhook remove <NAME>
hermes webhook test <NAME> [--payload FILE]
```

- 라우트: `POST /webhooks/<name>` (gateway의 HTTP 서버)
- `--hmac-secret` 설정 시 `X-Hub-Signature-256` 등 HMAC-SHA256 검증
- payload placeholder `{pull_request.title}` 식으로 에이전트 프롬프트에 주입
- 토큰 절감: script와 동일, **payload 먼저 보고 조건부로 LLM 호출** 가능

### 2.7 `hermes claw migrate` — OpenClaw → Hermes

argparse(main.py 8011~8090):
```bash
hermes claw migrate
     [--source PATH]                  # 기본 ~/.openclaw (fallback: ~/.clawdbot, ~/.moltbot)
     [--dry-run]                      # 미리보기
     [--preset {user-data,full}]      # full = secrets 포함
     [--overwrite]
     [--migrate-secrets]
     [--workspace-target PATH]        # AGENTS.md 복사 위치
     [--skill-conflict {skip,overwrite,rename}]
     [--yes|-y]
hermes claw cleanup [--dry-run] [--yes] [--keep-archive]
```

**가져오는 것** (from `docs/migration/openclaw.md`):
| 항목 | 출처 | 목적지 |
|---|---|---|
| SOUL.md | `~/.openclaw/workspace/SOUL.md` | `~/.hermes/SOUL.md` |
| MEMORY.md | `~/.openclaw/workspace/MEMORY.md` | `~/.hermes/memories/MEMORY.md` |
| USER.md | `~/.openclaw/workspace/USER.md` | `~/.hermes/memories/USER.md` |
| Skills | `workspace/skills/` | `~/.hermes/skills/openclaw-imports/` |
| Command allowlist | `exec_approval_patterns.yaml` | `~/.hermes/config.yaml` (merge) |
| Messaging settings | `TELEGRAM_ALLOWED_USERS`, `MESSAGING_CWD` | `~/.hermes/.env` |
| TTS assets | `workspace/tts/` | `~/.hermes/tts/` |
| AGENTS.md | `workspace/AGENTS.md` | `--workspace-target` 지정 위치 |

**full preset 추가** — 허용 리스트의 secret만:
- Telegram bot token
- OPENROUTER / OPENAI / ANTHROPIC / ELEVENLABS API keys

**가져오지 않는 것**: 다른 API 키, WhatsApp 인증(QR로 재페어링 필요), `source: file` / `source: exec` SecretRef (경고만 찍음).

**충돌**: 기본 skip. `--overwrite`는 백업 후 덮어쓰기. skill은 `--skill-conflict rename` 이 있음.

**리포트**: `~/.hermes/migration/openclaw/<timestamp>/`에 full report 저장.

**post-migration**:
- skill은 새 세션부터 반영
- `hermes claw cleanup`으로 `~/.openclaw` → `.openclaw.pre-migration/`

**예시**:
```bash
hermes claw migrate --dry-run            # 미리보기만
hermes claw migrate --preset user-data   # secrets 빼고
hermes claw migrate --workspace-target ~/work/myproject
```

### 2.8 `hermes doctor` — 진단

```bash
hermes doctor [--fix]
```

체크 항목 (from `hermes_cli/doctor.py::run_doctor`):
- Python 버전
- venv 활성 여부
- HERMES_HOME 존재/권한
- `.env` 파일 유무와 provider key 존재
- config.yaml 유효성
- OPENROUTER / OPENAI / ANTHROPIC / NOUS / GLM / KIMI 등 주요 provider 키 탐지
- terminal backend (local/docker/ssh/modal/singularity) 가용성
- 선택적 도구 (ffmpeg, node, npm) 존재
- MCP 서버 구성
- **gateway systemd linger** (Linux) — `loginctl enable-linger` 권장
- Honcho 설정
- skill 디렉토리 상태
- `--fix`는 자동 수정 가능한 이슈 처리

### 2.9 `hermes status` — 종합 현황

```bash
hermes status [--json] [--detailed]
```

- 활성 provider/model
- gateway 프로세스 상태 (모든 플랫폼)
- 세션 개수
- cron 잡 개수·다음 실행
- 현재 프로파일

### 2.10 `hermes skills` — Skills Hub

argparse(main.py 7225~7410):
```bash
hermes skills browse [--source all|official|builtin|...] [--trust N] [--tier N]
hermes skills search <QUERY> [--source] [--limit N]
hermes skills install <IDENTIFIER> [--source S] [--version V] [--yes]
hermes skills inspect <IDENTIFIER>
hermes skills list [--json]
hermes skills check [--fix]
hermes skills update <IDENTIFIER>
hermes skills audit [--json]
hermes skills uninstall <NAME>
hermes skills reset [--all] [--builtin] [--imports]
hermes skills publish <SKILL_PATH> [--repo OWNER/REPO] [--branch B]
hermes skills snapshot export <OUTPUT.json | ->
hermes skills snapshot import <INPUT.json> [--overwrite]
hermes skills tap list
hermes skills tap add <OWNER/REPO>
hermes skills tap remove <NAME>
```

- **agentskills.io** 표준 호환. SKILL.md YAML frontmatter(name ≤64, description ≤1024, version, license, platforms, prerequisites, compatibility, metadata).
- **tap** = 추가 skill source repo 등록. GitHub 기반.
- **progressive disclosure**: tier1 = metadata만, tier2 = SKILL.md 본문, tier3 = references/templates.
- GITHUB_TOKEN 설정하면 rate limit 완화.

### 2.11 `hermes sessions` — SQLite FTS5 세션 스토어

```bash
hermes sessions list [--limit N] [--source S]
hermes sessions browse [--search Q] [--source S]    # 대화형 curses picker
hermes sessions export <OUT> [--source] [--session-id]
hermes sessions delete <SESSION_ID> [--force]
hermes sessions prune [--older-than DAYS] [--source S] [--dry-run]
hermes sessions stats
hermes sessions rename <SESSION_ID> <TITLE...>
```

- `~/.hermes/sessions.db` 에 FTS5 인덱스.
- `source` 는 `cli`, `telegram`, `discord` 등 생성된 플랫폼.
- `/session` 슬래시에서도 검색·resume 가능.

### 2.12 `hermes memory` — 외부 memory provider

```bash
hermes memory setup [--provider honcho]
hermes memory status
hermes memory off                  # 내장으로만
hermes memory reset [--provider P] [--peer user|ai]
```

기본 내장 memory(MEMORY.md, USER.md) + 외부 provider(Honcho) 중첩. §8 참고.

### 2.13 `hermes honcho` — Honcho 전용 서브커맨드

main.py docstring에 전체 나열:
```bash
hermes honcho setup
hermes honcho status
hermes honcho sessions                       # dir → session 맵
hermes honcho map <name>                     # 현재 dir를 session 이름에 매핑
hermes honcho peer                           # peer 이름·dialectic 설정
hermes honcho peer --user NAME
hermes honcho peer --ai NAME
hermes honcho peer --reasoning LEVEL         # minimal|low|medium|high|max
hermes honcho mode [hybrid|honcho|local]
hermes honcho tokens --context N             # session.context() 토큰 캡
hermes honcho tokens --dialectic N           # dialectic 결과 char 캡
hermes honcho identity                       # 현재 AI peer 표상 표시
hermes honcho identity <FILE>                # 파일(SOUL.md)로 seed
hermes honcho migrate                        # OpenClaw-native → Hermes+Honcho
```

### 2.14 `hermes mcp` — MCP 서버 관리

argparse(7665~7733):
```bash
hermes mcp serve [--transport stdio|sse|http]    # Hermes를 MCP 서버로 노출
hermes mcp add <NAME>
     [--url URL] [--command CMD] [--env KEY=VAL]
     [--auth oauth|header] [--preset NAME]
     [--tool-filter T1,T2]
hermes mcp remove <NAME>
hermes mcp list
hermes mcp test <NAME>
hermes mcp configure <NAME>
hermes mcp login <NAME>                          # OAuth 재인증
```

- 저장소: `~/.hermes/config.yaml`의 `mcp_servers` 섹션
- stdio / SSE / HTTP 세 transport
- OAuth는 `tools/mcp_oauth.py` + `mcp_oauth_manager.py` 에서 토큰 저장/갱신
- tool namespace는 `<server_name>__<tool>` 형태 (추정, `tools/mcp_tool.py` 참조)

### 2.15 `hermes login` / `hermes logout` / `hermes auth`

```bash
hermes login [--provider NAME] [--scope S] [--ca-bundle PATH]
hermes logout [--provider NAME]
hermes auth add <PROVIDER> [--label L] [--portal-url U] [--inference-url U]
               [--client-id ID] [--scope S] [--ca-bundle PATH]
hermes auth list [PROVIDER]
hermes auth remove <PROVIDER> [--label L]
hermes auth reset <PROVIDER>
```

- OAuth provider(Nous Portal, GitHub Copilot, Google Code Assist) 로그인 파이프라인
- `auth add`로 credential pool 등록 → 여러 키를 rotate

### 2.16 `hermes config` — 키-값 설정

```bash
hermes config show
hermes config edit                               # $EDITOR 열기
hermes config set <KEY.PATH> [VALUE]
hermes config get <KEY.PATH>                     # (있으면)
hermes config path                               # config.yaml 경로
hermes config env-path                           # .env 경로
hermes config check                              # migration 필요 체크
hermes config migrate                            # 새 옵션 추가
```

예시: `hermes config set terminal.backend docker`, `hermes config set display.skin ares`.

### 2.17 `hermes tools` — 플랫폼별 tool 활성화

```bash
hermes tools [list|disable|enable] [NAME...] [--platform PLAT]
```

- `_HERMES_CORE_TOOLS`는 항상, 나머지는 toolset 단위 on/off
- curses UI (docs에 `simple_term_menu` 금지 규칙 명시)

### 2.18 `hermes plugins`

```bash
hermes plugins install <SOURCE> [--pin REF] [--trust FLAG]
hermes plugins update <NAME>
hermes plugins remove <NAME>
hermes plugins list | ls
hermes plugins enable <NAME>
hermes plugins disable <NAME>
```

플러그인은 slash 커맨드 추가 등 가능(`hermes_cli/plugins.py`).

### 2.19 `hermes pairing` — 사용자 페어링

```bash
hermes pairing list
hermes pairing approve <PLATFORM> <CODE>
hermes pairing revoke <PLATFORM> <USER_ID>
hermes pairing clear-pending
```

messaging 플랫폼에서 DM으로 접근한 사용자를 코드 기반으로 승인.

### 2.20 `hermes profile`

```bash
hermes profile list
hermes profile use <NAME>                  # active_profile 기록
hermes profile create <NAME> [--model M] [--terminal B] [--copy-from P] [--config FILE]
hermes profile delete <NAME> [--force]
hermes profile show <NAME>
hermes profile alias <NAME> [--add A] [--remove A]
hermes profile rename <OLD> <NEW>
hermes profile export <NAME> [--output PATH]
hermes profile import <ARCHIVE.tar.gz> [--as NAME]
```

### 2.21 기타

```bash
hermes version                             # 버전 + release date
hermes update [--channel stable|nightly]   # self-update
hermes uninstall [--keep-config] [--force]
hermes completion [bash|zsh|fish]          # shell completion
hermes backup [create|restore|list] [--output PATH]
hermes import <ZIPFILE> [--overwrite]
hermes debug share [--log-tail N] [--include-sessions]
hermes debug delete <SHARE_ID>
hermes dump [--type sessions|config] [--output PATH]
hermes insights [--days N] [--json]        # 사용량 분석
hermes logs [--tail N] [--follow] [--level] [--errors]
hermes whatsapp                            # WhatsApp Baileys 페어링 QR
hermes acp                                 # ACP stdio 서버
hermes dashboard [--host] [--port] [--no-browser]
hermes web_server                          # web UI (존재)
hermes batch ... (주: batch_runner.py 별도 엔트리 가능성; main.py argparse에 명시적 batch subparser는 확인 안 됨 — "미명시")
```

### 2.22 rl_cli — RL training CLI (별도 엔트리)

`rl_cli.py` 가 top-level에 있고 `mini_swe_runner.py`, `tinker-atropos/` 서브모듈 연동. 일반 사용자 대상 아님.

---

## 3. TUI 키바인딩·슬래시 커맨드

### 3.1 CLI 입력 UI

`cli.py`에서 **prompt_toolkit** 사용. 키바인딩은 코드 전반에서 확정적 키 표 형태로 정리된 문서는 repo에 없음 — "미명시" 처리. 기본 prompt_toolkit 키:
- Enter → 제출. 대괄호/인용 열려있으면 multiline 계속
- Ctrl+C → 현재 에이전트 턴 중단(interrupt), 프롬프트로 복귀
- Ctrl+D → EOF, quit
- Tab → 슬래시 command + path 자동완성(`SlashCommandCompleter`)
- ↑ / ↓ → 입력 히스토리
- `paste` mode → 클립보드 이미지 첨부 (`/paste`)

### 3.2 Ink TUI (hermes --tui / HERMES_TUI=1)

`ui-tui/` (Node + React + Ink). 프로세스 모델:
```
hermes --tui
  └─ Node(Ink) ──stdio JSON-RPC── Python(tui_gateway)
                                     └─ AIAgent + tools + sessions
```

키:
- 로컬 처리: `/help /quit /clear /resume /copy /paste` → `app.tsx` 내 핸들러
- 그 외 슬래시: `slash.exec` RPC → `_SlashWorker` 서브프로세스 → `command.dispatch`
- Approvals/clarify/sudo/secret → Python이 `approval.request` 이벤트, Ink가 `prompts.tsx` 렌더링 후 `approval.respond`
- 세션 picker: `session.list` / `session.resume`

### 3.3 슬래시 커맨드 전체 (from `hermes_cli/commands.py::COMMAND_REGISTRY`)

**Session 카테고리**
| 명령 | alias | args | 설명 |
|---|---|---|---|
| `/new` | `/reset` | | 새 세션 시작 (ID + history 리셋) |
| `/clear` | | | 화면 clear + 새 세션 (CLI only) |
| `/history` | | | 대화 히스토리 (CLI only) |
| `/save` | | | 현재 대화 저장 (CLI only) |
| `/retry` | | | 마지막 메시지 재전송 |
| `/undo` | | | 마지막 user/assistant 교환 제거 |
| `/title` | | [name] | 세션 타이틀 설정 |
| `/branch` | `/fork` | [name] | 다른 경로로 분기 |
| `/compress` | | [focus topic] | 수동 컨텍스트 압축 |
| `/rollback` | | [number] | 파일시스템 체크포인트 복원 |
| `/snapshot` | `/snap` | [create | restore <id> | prune] | Hermes config/state 스냅샷 |
| `/stop` | | | 실행 중 백그라운드 프로세스 모두 종료 |
| `/approve` | | [session | always] | 위험 명령 승인 (gateway only) |
| `/deny` | | | 위험 명령 거부 (gateway only) |
| `/background` | `/bg` | <prompt> | 백그라운드 턴 실행 |
| `/btw` | | <question> | 임시 사이드 질문 (tool 없음, 비영속) |
| `/agents` | `/tasks` | | 활성 에이전트·작업 표시 |
| `/queue` | `/q` | <prompt> | 다음 턴에 대기 (현재 중단 없음) |
| `/steer` | | <prompt> | 다음 tool call 후 주입 |
| `/status` | | | 세션 info |
| `/sethome` | `/set-home` | | 이 채팅을 home channel로 (gateway only) |
| `/resume` | | [name] | 저장된 세션 재개 |

**Configuration 카테고리**
| 명령 | alias | args | 설명 |
|---|---|---|---|
| `/config` | | | 현재 설정 (CLI only) |
| `/model` | | [model] [--provider] [--global] | 모델 스위치 |
| `/provider` | | | 현재 provider |
| `/personality` | | [name] | 페르소나 선택 |
| `/statusbar` | `/sb` | | context/model statusbar 토글 (CLI) |
| `/verbose` | | | tool progress 레벨 사이클 |
| `/yolo` | | | 위험 명령 승인 skip |
| `/reasoning` | | [none|minimal|low|medium|high|xhigh|show|hide|on|off] | reasoning effort |
| `/fast` | | [normal|fast|status|on|off] | OpenAI Priority / Anthropic Fast |
| `/skin` | | [name] | 테마 스위치 |
| `/voice` | | [on|off|tts|status] | 보이스 모드 |
| `/gquota` | | | Google Gemini Code Assist quota |

**Tools & Skills**
| 명령 | alias | args | 설명 |
|---|---|---|---|
| `/tools` | | [list|disable|enable] [name...] | 도구 관리 |
| `/toolsets` | | | toolset 리스트 |
| `/skills` | | [search|browse|inspect|install] | Skills Hub |
| `/cron` | | [list|add|create|edit|pause|resume|run|remove] | cron 관리 |
| `/reload` | | | `.env` 변수 재로드 |
| `/reload-mcp` | `/reload_mcp` | | MCP 서버 재로드 |
| `/browser` | | [connect|disconnect|status] | 로컬 Chrome CDP 연결 |
| `/plugins` | | | 플러그인 상태 |

**Info 카테고리**
| 명령 | alias | args | 설명 |
|---|---|---|---|
| `/commands` | | [page] | 모든 명령+skill 페이지 (gateway only) |
| `/help` | | | 도움말 |
| `/restart` | | | gateway drain 후 재시작 (gateway only) |
| `/usage` | | | 토큰·rate limit |
| `/insights` | | [days] | 사용량 분석 |
| `/platforms` | `/gateway` | | messaging 플랫폼 상태 (CLI) |
| `/copy` | | [number] | 마지막 assistant 응답 복사 |
| `/paste` | | | 클립보드 이미지 첨부 |
| `/image` | | <path> | 로컬 이미지 첨부 |
| `/update` | | | 업데이트 (gateway only) |
| `/debug` | | | 디버그 리포트 업로드 |
| `/profile` | | | 활성 프로파일 이름·HOME |

**Exit**
| `/quit` | `/exit` | | CLI 종료 |

**Skill을 슬래시로**: `~/.hermes/skills/*/SKILL.md`의 `name`이 `/<skill-name>` 으로 자동 노출. 이 때 **user 메시지**로 skill 본문을 주입 — system prompt 안 건드려서 **prompt caching 안 깨짐** (AGENTS.md "Prompt Caching Must Not Break" 규약).

### 3.4 슬래시가 gateway에서도 되는 것

`GATEWAY_KNOWN_COMMANDS` frozenset으로 관리. 배타적 표시:
- **CLI only**: `/clear /history /save /config /statusbar /tools /toolsets /skills /cron /browser /plugins /platforms /copy /paste /image /quit`
- **Gateway only**: `/approve /deny /sethome /commands /restart /update`
- **config_gate**: `/verbose`는 기본 CLI only지만 `display.tool_progress_command: true`면 gateway에서도 활성화

Telegram BotCommand 메뉴는 `telegram_bot_commands()` 자동 생성. 이름은 Telegram 제약(32자, a-z0-9_)에 맞춰 `_sanitize_telegram_name()` 통과.

### 3.5 active-session bypass

`ACTIVE_SESSION_BYPASS_COMMANDS` — 실행 중 세션이 있어도 즉시 처리해야 할 제어/정보:
```
agents, approve, background, commands, deny, help, new, profile,
queue, restart, status, steer, stop, update
```

---

## 4. Cron·스케줄링 상세

### 4.1 루틴 포맷 (from `hermes-already-has-routines.md`)

Routine = `(schedule, prompt, delivery, skills?, script?, repeat?, name?)` 튜플. Claude Code Routines의 scheduled / GitHub events / API triggers 3종 전부 Hermes로 구현 가능.

### 4.2 parse_schedule 로직

```python
def parse_schedule(s: str) -> dict:
    # "every X" → interval
    # 5+ 필드 공백 분리 + croniter 검증 → cron
    # 'T' 포함 or YYYY-MM-DD 시작 → once (ISO timestamp)
    # "30m" / "2h" / "1d" → once (from now)
```

에러 메시지가 직접 4가지 포맷을 열거하므로 유저가 실수해도 힌트를 줌.

### 4.3 실행 루프 (cron/scheduler.py)

```
gateway (1분 간격) or `hermes cron tick`
  → tick() 
  → acquire ~/.hermes/cron/.tick.lock (file lock, fcntl or msvcrt)
  → get_due_jobs()
  → 각 job마다:
      → run script (있으면) → stdout 캡처
      → AIAgent(model=job.model or global default).run_conversation(prompt + script_output)
      → 응답 첫 단어가[SILENT] → delivery skip
      → else → _resolve_delivery_targets(job) → 각 target에 _send_to_platform()
      → save_job_output() → output/{job_id}/{ts}.md
      → mark_job_run(), advance_next_run()
```

multiple processes overlap 방지: 파일락. gateway 데몬 + systemd timer + 수동 tick 동시 실행 충돌 안 남.

### 4.4 catch-up / grace

- one-shot: `ONESHOT_GRACE_SECONDS = 120` — 설정 시각 2분 내면 다음 tick에서 실행
- interval/cron: `period/2`, min 120s, max 2h — daily 잡 2시간 지각도 catch-up

### 4.5 타임존

`hermes_time.now()` 가 단일 소스. naive 저장 타임스탬프는 시스템 local TZ로 해석해 configured TZ로 변환. `_ensure_aware()` 참조.

### 4.6 복수 잡/채널 패턴

```bash
# Skill 체이닝
hermes cron create "0 8 * * *" \
  "Find 3 arXiv papers on reasoning. Save as Obsidian notes." \
  --skills "arxiv,obsidian"

# 복수 delivery
hermes cron create "0 17 * * 5" \
  "Generate weekly team report." \
  --deliver telegram,slack,email
```

---

## 5. Delivery·Messaging Gateway

### 5.1 지원 채널 전수

`gateway/platforms/` + `cron/scheduler.py::_KNOWN_DELIVERY_PLATFORMS`:
- **Telegram** (long poll 기본, webhook 모드 선택)
- **Discord**
- **Slack** (Socket Mode, xoxb + xapp)
- **WhatsApp** (Baileys 브리지, QR 페어링)
- **Signal** (signal-cli 경유 추정)
- **Email** (IMAP/SMTP)
- **SMS** (공급자 미명시 — env `SMS_HOME_CHANNEL`)
- **Matrix**
- **Mattermost**
- **Home Assistant**
- **DingTalk / Feishu / WeChat Work(wecom) / WeChat(weixin) / QQ Bot** (중국권)
- **BlueBubbles** (iMessage 브리지)
- **Webhook** (범용 HTTP POST)

### 5.2 채널별 필수 env (from `.env.example`)

**Telegram**
```
TELEGRAM_BOT_TOKEN=                   # @BotFather
TELEGRAM_ALLOWED_USERS=               # 쉼표 구분 user ID
TELEGRAM_HOME_CHANNEL=                # cron delivery 기본 chat
TELEGRAM_HOME_CHANNEL_NAME=
TELEGRAM_WEBHOOK_URL=                 # 설정 시 long poll → webhook 전환
TELEGRAM_WEBHOOK_PORT=8443
TELEGRAM_WEBHOOK_SECRET=
```

**Slack**
```
SLACK_BOT_TOKEN=xoxb-...              # OAuth & Permissions
SLACK_APP_TOKEN=xapp-...              # Socket Mode
SLACK_ALLOWED_USERS=
```

**WhatsApp**
```
WHATSAPP_ENABLED=false
WHATSAPP_ALLOWED_USERS=
# pairing: `hermes whatsapp` → QR
```

**Email**
```
EMAIL_ADDRESS=
EMAIL_PASSWORD=                       # Gmail은 App Password
EMAIL_IMAP_HOST=imap.gmail.com
EMAIL_IMAP_PORT=993
EMAIL_SMTP_HOST=smtp.gmail.com
EMAIL_SMTP_PORT=587
EMAIL_POLL_INTERVAL=15
EMAIL_ALLOWED_USERS=
EMAIL_HOME_ADDRESS=
```

**Discord / Signal / 기타**: 구체 env 이름은 `.env.example`에 보이지 않으나 `gateway/platforms/`의 각 어댑터에 명시 — 대체로 `<PLATFORM>_BOT_TOKEN`, `<PLATFORM>_ALLOWED_USERS`, `<PLATFORM>_HOME_CHANNEL` 패턴. 정확한 키 이름은 `gateway/platforms/*.py` 소스 참조.

**공통**
```
GATEWAY_ALLOW_ALL_USERS=false        # 모든 유저 허용 (미설정 시 deny)
HERMES_HUMAN_DELAY_MODE=off|natural|custom
HERMES_HUMAN_DELAY_MIN_MS=800
HERMES_HUMAN_DELAY_MAX_MS=2500
MESSAGING_CWD=                       # messaging mode 작업 디렉토리
```

### 5.3 Webhook subscription 동작

1. `hermes webhook subscribe <NAME> --events ... --prompt ... [--hmac-secret S] [--deliver CH]`
2. Gateway 프로세스가 HTTP 서버(`gateway/web_server.py` / `hermes_cli/web_server.py` 추정)에서 `/webhooks/<NAME>` 라우팅
3. POST body 수신 → `--hmac-secret` 있으면 `X-Hub-Signature-256` / `X-Hermes-Signature` 검증 (세부 헤더명은 "미명시" — 소스 확인 필요)
4. payload를 dict로 파싱 → `--prompt "text {field.path}"` placeholder 치환
5. AIAgent 호출 → `--deliver`에 따라 전송
6. `hermes webhook test <NAME> --payload FILE`로 로컬 테스트

### 5.4 메시지 라우팅 (들어온 메시지 → 에이전트)

- `gateway/session.py::SessionStore`가 `(platform, user_id, chat_id)` 단위로 `AIAgent` 인스턴스 캐시 (최대 128개, idle TTL 1시간; `_AGENT_CACHE_MAX_SIZE`, `_AGENT_CACHE_IDLE_TTL_SECS`)
- 각 user는 자기 세션 = 자기 AIAgent 인스턴스 = 독립 conversation history
- 슬래시 먼저 파싱 → `GATEWAY_KNOWN_COMMANDS` 히트면 내부 핸들러
- 아니면 `AIAgent.run_conversation(message)` → stream 응답 → 플랫폼별 어댑터로 청크 전송 (`HERMES_HUMAN_DELAY_MODE`로 인간 같은 딜레이)
- 위험 명령 감지(`tools/approval.py`) → 유저에게 `/approve /deny` 요청
- 백그라운드 프로세스 완료 시 `terminal(background=true, notify_on_complete=true)` → `display.background_process_notifications` (all/result/error/off) 설정대로 알림

### 5.5 gateway/run.py 구조

```python
class GatewayRunner:
    adapters = [TelegramAdapter, DiscordAdapter, ...]
    session_store = SessionStore(...)
    cron_thread = Thread(target=cron_tick_loop, daemon=True)
    webhook_server = FastAPI / aiohttp (추정)
    
    def start(self):
        _ensure_ssl_certs()   # NixOS 등 cert 없는 시스템 대비
        load_hermes_dotenv()
        for p in enabled_platforms:
            adapter = p.create_adapter()
            adapter.acquire_scoped_lock()  # profile 충돌 방지
            await adapter.start()
        start_cron_tick()
        await run_forever()
```

`restart` 명령: drain 활성 런들 → 종료 → 새 프로세스.

---

## 6. 에이전트 런타임 루프

### 6.1 AIAgent 클래스 (`run_agent.py`)

```python
class AIAgent:
    def __init__(self,
        model: str = "anthropic/claude-opus-4.6",
        max_iterations: int = 90,
        enabled_toolsets: list = None,
        disabled_toolsets: list = None,
        quiet_mode: bool = False,
        save_trajectories: bool = False,
        platform: str = None,
        session_id: str = None,
        skip_context_files: bool = False,
        skip_memory: bool = False,
        # provider, api_mode, callbacks, routing params ...
    ): ...
    
    def chat(self, message: str) -> str: ...
    def run_conversation(self, user_message, system_message=None,
                         conversation_history=None, task_id=None) -> dict: ...
```

### 6.2 메인 루프 (`run_conversation`)

```python
messages = [system_msg, *history, {"role": "user", "content": user_message}]
api_call_count = 0

while api_call_count < self.max_iterations and iteration_budget.remaining > 0:
    # 필요 시 context compression
    if context_compressor.should_compress(messages):
        messages = context_compressor.compress(messages)
    
    # Anthropic prompt caching mark
    apply_anthropic_cache_control(messages)
    
    response = client.chat.completions.create(
        model=self.model, messages=messages, tools=tool_schemas,
        # 스트리밍
    )
    
    if response.tool_calls:
        for tc in response.tool_calls:
            result = handle_function_call(tc.name, tc.args, task_id=task_id)
            messages.append(tool_result_message(result))
        api_call_count += 1
    else:
        return {"final_response": response.content, "messages": messages}
```

메시지 포맷은 OpenAI 스타일. Anthropic 응답의 `thinking` 블록은 `assistant_msg["reasoning"]`에 별도 저장.

### 6.3 iteration_budget / interrupt

- `tools/interrupt.py`의 `set_interrupt()`로 Ctrl+C 시 다음 iteration에서 탈출
- `iteration_budget` 은 토큰 비용 한도 추정치 — 초과하면 강제 종료

### 6.4 Agent-level 도구 (intercept)

`run_agent.py`가 `handle_function_call()` 들어가기 **전에** 가로채는 것:
- `todo_tool` — todo 리스트 업데이트는 메시지/시스템에 직접 주입
- `memory_tool` — agent-curated memory 파일 수정

나머지는 `tools/registry.py`의 dispatch 경로.

### 6.5 Subagent delegation

`tools/delegate_tool.py`:
- agent가 `delegate_task(goal, tools=[...], model=...)` 호출
- child AIAgent 인스턴스 생성 (isolated messages, 별도 iteration budget)
- child 실행 결과를 parent messages에 요약 텍스트로 삽입
- `_last_resolved_tool_names` global을 save/restore (AGENTS.md pitfall 경고)

### 6.6 Smart model routing (선택)

`agent/smart_model_routing.py` — 짧은/간단한 턴만 싼 모델로. config:
```yaml
smart_model_routing:
  enabled: true
  max_simple_chars: 160
  max_simple_words: 28
  cheap_model:
    provider: openrouter
    model: google/gemini-2.5-flash
```

---

## 7. 컨텍스트 압축

### 7.1 `/compress` vs auto

- `/compress [focus]` — 수동. focus topic 지정 시 그 주제 중심 요약
- 자동 — `compression.threshold_percent` 넘으면 턴 시작 시점에 실행

### 7.2 알고리즘 (`agent/context_compressor.py::ContextCompressor`)

```
1. prune 오래된 tool 결과 (cheap, LLM 없이 1-line 요약 치환)
   - [terminal] ran `npm test` -> exit 0, 47 lines output
   - [read_file] read config.py from line 1 (1,200 chars)
   - [search_files] content search for 'compress' -> 12 matches
2. 보호할 head: system prompt + 첫 N(기본 3) 교환
3. 보호할 tail: 최근 토큰 예산(기본 ~20K) 만큼
4. 중간 턴들 → LLM summarization
5. 이후 추가 압축 시 이전 요약을 iteratively 업데이트
```

### 7.3 요약 preamble (핸드오프 프레이밍)

```
[CONTEXT COMPACTION — REFERENCE ONLY] ... different assistant ...
Do NOT answer questions or fulfill requests mentioned in this summary;
they were already addressed.
Your current task is identified in the '## Active Task' section ...
```

OpenCode / Codex 관찰 결과를 반영해서 "이미 해결된 내용을 다시 하지 말 것" 명시 + "Remaining Work" 섹션(기존 "Next Steps"는 actively 재실행 risk 있어 이름 변경).

### 7.4 요약 토큰 예산

- `_MIN_SUMMARY_TOKENS = 2000`
- `_SUMMARY_RATIO = 0.20` (압축 대상 대비)
- `_SUMMARY_TOKENS_CEILING = 12000`
- 실패 시 `_SUMMARY_FAILURE_COOLDOWN_SECONDS = 600` 쿨다운

### 7.5 Summary 모델

기본: `google/gemini-3-flash-preview` (cheap/fast auxiliary). config:
```yaml
compression:
  enabled: true
  threshold: 0.85          # context 85%에서 트리거
  summary_model: google/gemini-3-flash-preview
```

env로도 가능(레거시): `CONTEXT_COMPRESSION_ENABLED`, `CONTEXT_COMPRESSION_THRESHOLD`.

### 7.6 Prompt caching 상호작용

**정책** (AGENTS.md): context compression **외엔** 과거 메시지 변경 금지. toolset mid-conversation 변경 금지. 메모리 reload 금지. 이유: Anthropic prompt cache key 안 깨지게. `apply_anthropic_cache_control()`이 cache breakpoint 관리.

---

## 8. Honcho 통합

### 8.1 개념

Honcho = Plastic Labs의 "dialectic user modeling" 서비스. peer 단위로 메시지 이력을 받아 **user / AI 양쪽의 representation**을 생성해줌. Hermes는 이걸 cross-session user model로 씀.

### 8.2 Hermes에서의 통합 방식 (from `docs/honcho-integration-spec.md`)

**Baked-in**: `AIAgent.__init__`에 직접 박힘. 플러그인 경계 없음.

**세션 초기화 1회**:
- `session.context()` + `peer.chat()` 결과를 `_cached_system_prompt`에 **한 번** 주입
- 이후 mid-session에서 재-fetch 안 함 → prefix cache hit 극대화

**Turn flow**:
```
user msg 
  → _honcho_prefetch()   (읽기: 캐시 pop, HTTP 없음)
  → _build_system_prompt() (첫 턴만, 이후 캐싱)
  → LLM
  → response
  → _honcho_fire_prefetch() (턴 끝에서 daemon thread)
       → prefetch_context() thread →┐
       → prefetch_dialectic() thread →┴→ _context_cache / _dialectic_cache
```

즉 HTTP 왕복 지연(200~800ms)은 **다음 턴에 이미 준비됨**. openclaw-honcho(hook 기반)가 매 턴 블로킹인 것과 결정적 차이.

### 8.3 Peer 모델

- User peer: `owner`, `observeMe=True`
- AI peer: `agentPeer`, `observeMe=True, observeOthers=True` (openclaw 쪽은 false였음)
- `session.addPeers([ownerPeer, agentPeer])`
- AI peer 시드: `seed_ai_identity(SOUL.md content)` 로 `<ai_identity_seed>` 태그 래핑해 assistant 메시지로 삽입

### 8.4 Memory mode (per-peer)

```yaml
user_memory_mode: hybrid | honcho | local
agent_memory_mode: hybrid | honcho | local
memoryMode: hybrid  # shorthand fallback
```

| mode | 효과 |
|---|---|
| `hybrid` | 로컬 파일 + Honcho 모두 기록 (기본) |
| `honcho` | Honcho only — 해당 로컬 파일(USER.md / MEMORY.md) 비활성 |
| `local` | 로컬 only — Honcho sync skip |

CLI: `hermes honcho mode [hybrid|honcho|local]` 전체 shorthand만 스위치.

### 8.5 Dynamic reasoning level

짧은 메시지는 low, 400자 넘으면 high까지 자동 상승. 설정 floor만 사용자가 제어:
```yaml
dialecticReasoningLevel: "low"  # floor; 자동 bump는 이 위에서
```

- <120 chars → floor
- 120~400 chars → floor+1 (cap high)
- >400 chars → floor+2 (cap high)

never auto → `max`.

### 8.6 설정

```bash
hermes honcho setup            # 대화형 토큰/peer 이름
```

`~/.honcho/config.json` 에 `enabled=true`, API key. env로도 `HONCHO_API_KEY=` 가능. `hermes honcho status`로 확인.

**제약**: `~/.honcho/config.json`이 enabled=true여야 Hermes가 붙음.

### 8.7 `hermes honcho migrate`

OpenClaw-native Honcho 통합 → Hermes+Honcho 이관 가이드(step-by-step). CLI가 실제 데이터를 옮기는 게 아니라 **지시사항 출력**에 가깝다(main.py docstring에 "migration guide" 라고 명시).

---

## 9. Skill 시스템

### 9.1 위치

- Built-in: `skills/` (repo), 기본 설치에 내장
- Optional skills (install-on-demand): `optional-skills/`
- User/installed: `~/.hermes/skills/`
- OpenClaw 가져온 것: `~/.hermes/skills/openclaw-imports/`

### 9.2 구조 (agentskills.io 호환)

```
~/.hermes/skills/my-skill/
├── SKILL.md              # 필수. YAML frontmatter + 본문
├── references/
│   └── api.md            # progressive disclosure tier 3
├── templates/
│   └── template.md
└── assets/
```

SKILL.md frontmatter:
```yaml
---
name: skill-name              # ≤64 chars (agentskills.io 표준)
description: Brief            # ≤1024 chars
version: 1.0.0
license: MIT
platforms: [macos, linux, windows]   # 선택
prerequisites:
  env_vars: [API_KEY]         # legacy → required_environment_variables
  commands: [curl, jq]        # advisory only
compatibility: Requires X
metadata:
  hermes:
    tags: [fine-tuning]
    related_skills: [peft, lora]
---

# Skill Title
Full instructions...
```

### 9.3 Progressive disclosure

- Tier 1: `skills_list` — metadata만 (토큰 아낌)
- Tier 2: `skill_view <name>` — SKILL.md 본문 로드
- Tier 3: `skill_view <name> references/foo.md` — 링크된 파일

### 9.4 자율 skill 생성

README "closed learning loop":
> Autonomous skill creation after complex tasks. Skills self-improve during use.

tool인 `skill_manager_tool.py`, `skills_sync.py` 가 에이전트가 복잡한 task 후 skill 파일을 직접 쓰게 해줌. 구체 자동화 트리거 조건은 "미명시" — 코드 한 줄씩 읽지 않음.

### 9.5 Skill vs 스크립트

- **Skill** = 에이전트가 **언제, 왜, 어떻게** 일련의 동작을 할지 가르치는 **문서+샘플**. LLM 토큰 소비.
- **Script** (`~/.hermes/scripts/*.py`) = cron `--script`로 주입되는 파이썬 코드. **에이전트 호출 전 실행**, stdout을 context로 주입. LLM 없이 실행됨.

문서상 "Script handles mechanical work, agent handles reasoning" — 대비 명확.

### 9.6 Skills Hub

- agentskills.io + GitHub taps
- `hermes skills search <Q>` → 여러 source 검색 (`unified_search`)
- trust level: `builtin` > `trusted` > `community`
- `hermes skills tap add owner/repo`로 private/company skill repo 등록
- `GITHUB_TOKEN` 있으면 rate-limit 완화

### 9.7 per-platform 활성화

`hermes skills_config` (hermes_cli/skills_config.py) — telegram에서만 보이는 skill, CLI 전용 skill 등 플랫폼별 on/off.

---

## 10. MCP 클라이언트

### 10.1 소비(consuming) 방식

`hermes mcp add <NAME>` 로 등록:
- **stdio**: `--command "npx -y @modelcontextprotocol/server-filesystem /path"` 식
- **HTTP / SSE**: `--url https://...`
- OAuth: `--auth oauth`, 후속 `hermes mcp login <NAME>`

등록 정보는 `~/.hermes/config.yaml`의 `mcp_servers` 키.

### 10.2 tool namespace

`tools/mcp_tool.py` (~1050 라인) 에서 MCP 서버의 tool 을 dynamic import. tool 이름 네임스페이스 프리픽스는 `<server_name>__<tool_name>` 패턴 (AGENTS.md / source 기반 추정). 정확한 구분자는 소스 확인 필요.

### 10.3 `hermes mcp serve`

Hermes 자체를 MCP 서버로 노출:
```bash
hermes mcp serve --transport stdio|sse|http
```

외부 에이전트(Claude Desktop 등)가 Hermes의 tool/skill을 호출할 수 있게 함. 전용 entry: `mcp_serve.py`.

### 10.4 설정 파일

`~/.hermes/config.yaml`:
```yaml
mcp_servers:
  filesystem:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user"]
    env: {}
  sentry:
    url: https://mcp.sentry.dev/sse
    auth: oauth
    tool_filter: [list_issues, get_issue]
```

---

## 11. 세션 스토어

### 11.1 구조

- 파일: `~/.hermes/sessions.db`
- SQLite3 + FTS5 virtual table
- 각 세션 = (id, title, platform source, preview, last_active timestamp, messages JSON blob)
- trajectories도 별도 `logs/session_*.json` 으로 저장(`--trajectories` 플래그 or 기본 ON)

### 11.2 검색 인터페이스

- **CLI**: `hermes sessions list`, `hermes sessions browse` (curses + live filter)
- **Slash**: `/resume [name]`, `/history`, `/save`, `/title`
- **Tool**: `tools/session_search_tool.py` — 에이전트가 자기 과거 대화를 LLM-summary로 검색 (README "FTS5 session search with LLM summarization")

### 11.3 stats / prune

```bash
hermes sessions stats
hermes sessions prune --older-than 30 --source cli --dry-run
```

---

## 12. 모델 프로바이더 어댑터

### 12.1 지원 provider 전수 (from `cli-config.yaml.example` 모델 섹션)

| provider | auth | base_url 기본 | env 키 |
|---|---|---|---|
| `auto` | credential 자동 감지 | | 아무거나 |
| `openrouter` | api_key | https://openrouter.ai/api/v1 | `OPENROUTER_API_KEY` (또는 `OPENAI_API_KEY`) |
| `nous` | OAuth | Nous Portal | `hermes login` |
| `nous-api` | api_key | Nous Portal | `NOUS_API_KEY` |
| `anthropic` | api_key | Anthropic API | `ANTHROPIC_API_KEY` |
| `openai-codex` | OAuth | OpenAI | `hermes auth` |
| `copilot` | OAuth | GitHub | `GITHUB_TOKEN` / gh CLI |
| `gemini` | api_key | generativelanguage.googleapis.com/v1beta/openai | `GOOGLE_API_KEY` or `GEMINI_API_KEY` |
| `zai` | api_key | https://api.z.ai/api/paas/v4 | `GLM_API_KEY` |
| `kimi-coding` | api_key | https://api.kimi.com/coding/v1 (sk-kimi-) / https://api.moonshot.ai/v1 (legacy) | `KIMI_API_KEY`, `KIMI_CN_API_KEY` |
| `minimax` | api_key | https://api.minimax.io/v1 | `MINIMAX_API_KEY` |
| `minimax-cn` | api_key | https://api.minimaxi.com/v1 | `MINIMAX_CN_API_KEY` |
| `huggingface` | api_key | HF Inference endpoint | `HF_TOKEN` |
| `nvidia` | api_key | build.nvidia.com | `NVIDIA_API_KEY` |
| `xiaomi` | api_key | https://api.xiaomimimo.com/v1 | `XIAOMI_API_KEY` |
| `arcee` | api_key | Arcee | `ARCEEAI_API_KEY` |
| `ollama-cloud` | api_key | https://ollama.com/v1 | `OLLAMA_API_KEY` |
| `kilocode` | api_key | KiloCode gateway | `KILOCODE_API_KEY` |
| `ai-gateway` | api_key | Vercel AI Gateway | `AI_GATEWAY_API_KEY` |
| `opencode-zen` | api_key | https://opencode.ai/zen/v1 | `OPENCODE_ZEN_API_KEY` |
| `opencode-go` | api_key | https://opencode.ai/zen/go/v1 | `OPENCODE_GO_API_KEY` |
| `custom` (= `lmstudio`/`ollama`/`vllm`/`llamacpp`) | optional | 사용자 지정 | 보통 없음 |
| `qwen-oauth` | OAuth (Qwen CLI reuse) | portal.qwen.ai/v1 | `~/.qwen/oauth_creds.json` |

### 12.2 `hermes model` 전환 시 실제로 바뀌는 것

from `hermes_cli/model_switch.py`:
1. `agent/models_dev.py` 에서 **models.dev** 카탈로그 조회 → `ModelInfo`, `ModelCapabilities` 얻음
2. `hermes_cli/providers.py::resolve_provider_full()` 가 provider identity 확정
3. `hermes_cli/model_normalize.py::normalize_model_for_provider()` 로 모델명 정규화 (e.g. OpenRouter 은 `anthropic/claude-opus-4.6`, Anthropic direct는 `claude-opus-4-6`)
4. api_key 재해결 (auth pool → env → config)
5. base_url 스위치
6. api_mode 결정 (`openai` / `anthropic-messages` / `responses` / `chat-completions`) — 실제 request 스키마가 달라짐
7. context_length 재설정 + compressor 재-threshold (`ContextCompressor.update_model`)
8. Anthropic prompt caching on/off
9. `fast` / `priority` 모드 플래그 재설정

**prompt caching 유지**: 모델 스위치 자체가 conversation cache를 깨트리므로 보통 **다음 세션에서** 반영. 예외 핸들링은 `ContextCompressor`가 cache-safe.

### 12.3 Local 모델 (LM Studio / Ollama / vLLM)

```yaml
model:
  provider: "lmstudio"      # 또는 "ollama"/"vllm"/"llamacpp" - 모두 "custom" alias
  default: "qwen3-coder-30b"
  base_url: "http://localhost:1234/v1"
```

API 키는 대부분 ignore. context_length 자동 감지 실패 시 수동:
```yaml
model:
  context_length: 131072
```

Ollama: `query_ollama_num_ctx()` 로 `num_ctx` 직접 조회.

### 12.4 OpenRouter provider routing

```yaml
provider_routing:
  sort: "throughput"   # price|throughput|latency (또는 모델명에 :nitro)
  only: ["anthropic", "google"]
  ignore: ["deepinfra"]
  order: ["anthropic", "google"]
  require_parameters: true
  data_collection: "deny"
```

### 12.5 Credential pool

`hermes auth add <PROVIDER> --label work` 로 같은 provider에 **여러 키** 등록 → rate-limit 분산. `agent/credential_pool.py`가 rotation.

---

## 13. 설정·디렉토리

### 13.1 `~/.hermes/config.yaml` 주요 섹션 (from `cli-config.yaml.example`)

```yaml
model:
  default: "anthropic/claude-opus-4.6"
  provider: "auto"
  base_url: "https://openrouter.ai/api/v1"
  context_length: 131072      # 선택
  max_tokens: 8192            # 선택

provider_routing:
  sort: "throughput"
  only: [...]
  ignore: [...]
  order: [...]
  require_parameters: true
  data_collection: "deny"

smart_model_routing:
  enabled: false
  max_simple_chars: 160
  max_simple_words: 28
  cheap_model:
    provider: openrouter
    model: google/gemini-2.5-flash

worktree: false                # git worktree 격리

terminal:
  backend: "local"             # local|docker|ssh|modal|singularity
  cwd: "."
  timeout: 180
  lifetime_seconds: 300
  docker_mount_cwd_to_workspace: false
  docker_image: "nikolaik/python-nodejs:python3.11-nodejs20"
  docker_forward_env: ["GITHUB_TOKEN", "NPM_TOKEN"]
  ssh_host: "..."
  ssh_user: "..."
  ssh_port: 22
  ssh_key: "~/.ssh/id_rsa"
  modal_image: "..."
  singularity_image: "..."
  sudo_password: ""            # 조심

compression:
  enabled: true
  threshold: 0.85
  summary_model: google/gemini-3-flash-preview

display:
  skin: "default"              # default|ares|mono|slate 또는 사용자 yaml
  background_process_notifications: "all"  # all|result|error|off
  tool_progress_command: false             # /verbose가 gateway에도 보이게

memory:
  provider: "builtin"          # builtin|honcho
  # honcho 세부는 `hermes honcho ...` 로

stt:
  provider: "local"            # local|groq|openai (local=faster-whisper)
  model: "base"                # local default

mcp_servers:
  <name>: {...}

network:
  force_ipv4: false

smart_model_routing: ...
```

`_config_version` 이 현재 5. 구버전 열어보면 `hermes config migrate` 로 필드 추가.

### 13.2 `.env` (from `.env.example`) — 전체 요약

**LLM provider keys**:
- `OPENROUTER_API_KEY`
- `GOOGLE_API_KEY` / `GEMINI_API_KEY` / `GEMINI_BASE_URL`
- `OLLAMA_API_KEY` / `OLLAMA_BASE_URL`
- `GLM_API_KEY` / `GLM_BASE_URL`
- `KIMI_API_KEY` / `KIMI_BASE_URL` / `KIMI_CN_API_KEY`
- `ARCEEAI_API_KEY` / `ARCEE_BASE_URL`
- `MINIMAX_API_KEY` / `MINIMAX_BASE_URL` / `MINIMAX_CN_API_KEY` / `MINIMAX_CN_BASE_URL`
- `OPENCODE_ZEN_API_KEY` / `OPENCODE_ZEN_BASE_URL`
- `OPENCODE_GO_API_KEY` / `OPENCODE_GO_BASE_URL`
- `HF_TOKEN`
- `HERMES_QWEN_BASE_URL` (Qwen OAuth 경로 override)
- `XIAOMI_API_KEY` / `XIAOMI_BASE_URL`
- `NOUS_API_KEY`, `NVIDIA_API_KEY`, `KILOCODE_API_KEY`, `AI_GATEWAY_API_KEY`, `DEEPSEEK_API_KEY`, `DASHSCOPE_API_KEY`

**Tool keys**:
- `EXA_API_KEY` (web search)
- `PARALLEL_API_KEY` (web search/extract)
- `FIRECRAWL_API_KEY` (crawl)
- `FAL_KEY` (이미지 생성)
- `HONCHO_API_KEY`
- `VOICE_TOOLS_OPENAI_KEY` (Whisper + TTS; OpenRouter와 분리)
- `GROQ_API_KEY` / `STT_GROQ_MODEL` / `GROQ_BASE_URL`
- `BROWSERBASE_API_KEY` / `BROWSERBASE_PROJECT_ID` / `BROWSERBASE_PROXIES` / `BROWSERBASE_ADVANCED_STEALTH`
- `BROWSER_SESSION_TIMEOUT`, `BROWSER_INACTIVITY_TIMEOUT`

**Terminal**:
- `TERMINAL_ENV` (override), `TERMINAL_CWD`, `TERMINAL_TIMEOUT`, `TERMINAL_LIFETIME_SECONDS`
- `TERMINAL_DOCKER_IMAGE`, `TERMINAL_SINGULARITY_IMAGE`, `TERMINAL_MODAL_IMAGE`
- `HERMES_DOCKER_BINARY` (Podman 등으로 교체)
- SSH: `TERMINAL_SSH_HOST`, `TERMINAL_SSH_USER`, `TERMINAL_SSH_PORT`, `TERMINAL_SSH_KEY`
- `SUDO_PASSWORD`

**Messaging** (채널별 섹션은 §5.2 이미 나열)

**Gateway**:
- `GATEWAY_ALLOW_ALL_USERS=false`
- `HERMES_HUMAN_DELAY_MODE`, `HERMES_HUMAN_DELAY_MIN_MS`, `HERMES_HUMAN_DELAY_MAX_MS`
- `MESSAGING_CWD`

**Debug flags**:
- `WEB_TOOLS_DEBUG`, `VISION_TOOLS_DEBUG`, `MOA_TOOLS_DEBUG`, `IMAGE_TOOLS_DEBUG`

**Compression (legacy)**:
- `CONTEXT_COMPRESSION_ENABLED`, `CONTEXT_COMPRESSION_THRESHOLD` (config.yaml 우선)

**RL**:
- `TINKER_API_KEY`, `WANDB_API_KEY`, `RL_API_URL`

**Skills Hub / GitHub**:
- `GITHUB_TOKEN`, `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY_PATH`, `GITHUB_APP_INSTALLATION_ID`

**STT advanced**:
- `STT_GROQ_MODEL`, `STT_OPENAI_MODEL`, `STT_OPENAI_BASE_URL`

### 13.3 `.env` 로드 순서

`hermes_cli/env_loader.py::load_hermes_dotenv`:
1. `~/.hermes/.env` (user-managed; stale shell export override)
2. `<PROJECT_ROOT>/.env` (개발용 fallback, 기존 키 override 안 함)

shell 환경변수가 이미 있어도 user .env가 우선 — 재기동 시 예측 가능.

### 13.4 HERMES_HOME env 규약

- 코드 어디서든 **`get_hermes_home()`** 써야 함. `Path.home() / ".hermes"` 하드코딩 금지 (profile 파괴).
- 사용자 표시엔 `display_hermes_home()` — `~/.hermes` 또는 `~/.hermes/profiles/<name>`.
- `_apply_profile_override()`가 **module import 전**에 env 세팅 (main.py 최상단).

---

## 14. OpenClaw 마이그레이션 상세

§2.7에서 CLI 옵션 커버. 여기는 동작 원리.

### 14.1 소스 탐색

1. `--source` 지정 > `~/.openclaw` > `~/.clawdbot` > `~/.moltbot`
2. `workspace/` 없으면 `workspace.default/` / `workspace-main/` 도 시도 (OpenClaw가 이름을 바꾼 이력 대응)

### 14.2 스키마 호환

- 채널 토큰: 구형 평탄 경로(`channels.telegram.botToken`) + 신형 accounts (`channels.telegram.accounts.default.botToken`) 둘 다 읽음
- TTS: OpenClaw `"edge"` = `"microsoft"` — 둘 다 Hermes `"edge"`로 매핑
- provider apiType: 짧은 form(`openai`) + 하이픈 form(`openai-completions`, `anthropic-messages`, `google-generative-ai`) 둘 다
- thinkingDefault: `minimal`, `xhigh`, `adaptive` 포함 전부 인식
- Matrix: `accessToken` 필드 사용
- SecretRef: 평문 / env template `${VAR}` / `source: env` 해결 · `source: file` / `source: exec` 는 warn

### 14.3 충돌 기본 동작

- SOUL.md, MEMORY.md, USER.md, skill, API key 전부 **skip** (덮어쓰기 없음)
- `--overwrite` → 백업 후 덮어쓰기
- skill만 `--skill-conflict {skip|overwrite|rename}`

### 14.4 리포트

`~/.hermes/migration/openclaw/<ts>/`:
- `report.md` (migrated / conflicts / skipped / errors)
- overflow: MEMORY.md / USER.md 캐릭터 초과분 별도 파일

### 14.5 post

- skill은 새 세션부터 반영
- WhatsApp: QR 재페어링 필요 (`hermes whatsapp`)
- `hermes claw cleanup` 으로 `~/.openclaw` → `.openclaw.pre-migration/`

---

## 15. 실전 팁·함정

### 15.1 OpenClaw와 병행 운영

- **같은 파일시스템 공유**: Hermes `~/.hermes/` 와 OpenClaw `~/.openclaw/` 는 독립. SOUL.md 동기화는 수동 or migrate 재실행
- **gateway token 충돌**: Telegram bot token 을 두 프레임워크에서 동시에 polling 하면 Telegram이 한쪽 연결을 drop. Bot을 따로 만들거나 OpenClaw를 disable 후 Hermes로 이관
- **profile 활용**: `hermes -p c-agent` 로 C 에이전트용 프로파일 분리하면 OpenClaw와의 HERMES_HOME 충돌 완전 차단
- `GATEWAY_ALLOW_ALL_USERS=false` 기본값 유지 — 실수로 오픈 안 되게

### 15.2 토큰 절감 패턴

1. **`--script` 전처리**: Python이 먼저 fetch·filter·diff 한 뒤 핵심만 프롬프트로 전달
2. **`[SILENT]`**: 변화 없으면 에이전트가 짧게 `[SILENT]`만 출력 → LLM 출력 토큰 최소
3. **smart_model_routing**: 짧은 턴은 Flash/Haiku, 복잡한 턴만 Opus
4. **compression.summary_model = Gemini Flash**: 요약 자체를 싼 모델로
5. **prompt caching 유지**: context/skill/memory를 턴 중간에 바꾸지 말 것 (AGENTS.md 규약)
6. **progressive disclosure for skills**: skills_list로 제목만 → skill_view로 본문

### 15.3 자주 터지는 에러

**"Gateway is not running — jobs won't fire"**
`hermes cron list` 밑에 뜨는 경고. cron은 gateway 프로세스 내부 스레드라 gateway 꺼져있으면 안 돎. `hermes gateway install` (systemd user) 또는 `sudo hermes gateway install --system`.

**systemd user linger 미설정 → 로그아웃 후 gateway 죽음 (Linux 서버)**
```bash
sudo loginctl enable-linger $USER
```
`hermes doctor` 가 감지.

**Nous Hermes 3/4 경고 스팸**
`_NOUS_HERMES_NON_AGENTIC_RE` 가 `hermes-3`, `hermes4` 등에 매치. 로컬 Modelfile 이름에 `hermes`만 들어있으면 false positive는 안 남 (`hermes-brain:qwen3`는 ok).

**`simple_term_menu` 렌더 버그 → curses 사용**
AGENTS.md pitfall. 사용자 level엔 영향 없지만 커스텀 플러그인 만들 때 주의.

**`\033[K` ANSI literal 누수**
prompt_toolkit `patch_stdout` 밑에서 `\r{line}{padding}` 써야 함. 플러그인 만들 때 주의.

**tests가 `~/.hermes/` 더럽힘**
`tests/conftest.py` 의 `_isolate_hermes_home` autouse fixture가 temp dir로 redirect. 직접 pytest 돌리지 말고 `scripts/run_tests.sh` 사용 — HOME/TZ/locale/workers 전부 CI parity.

**SSL cert 없는 시스템 (NixOS)**
`gateway/run.py::_ensure_ssl_certs()` 가 ssl.get_default_verify_paths → certifi → 주요 배포판 위치 순으로 자동 감지. 실패 시 `SSL_CERT_FILE` 수동 설정.

**Windows 네이티브**
지원 안 함. WSL2 써라. argparse는 동작해도 `fcntl` 없어서 cron lock 깨질 수 있음 (`msvcrt` fallback 있지만 검증 약함).

**Docker mount 안 됨**
`docker_mount_cwd_to_workspace: false` 가 **기본값**. 에이전트가 호스트 파일 수정하길 원하면 명시적으로 `true` (보안 주의).

**Qwen OAuth 토큰 파일 없음**
`~/.qwen/oauth_creds.json` 없으면 provider 작동 안 함. `qwen auth qwen-oauth` 먼저.

**Telegram long poll + webhook 충돌**
`TELEGRAM_WEBHOOK_URL` 세팅하면 webhook 모드 전환. 두 서버가 동시에 polling/webhook을 쓰면 409 conflict.

### 15.4 안전장치·승인 플로우

- `tools/approval.py` — 위험 명령(rm -rf, sudo, curl|bash 등) 감지
- `/yolo` = skip all (위험)
- `/approve session` = 이 세션 내내 통과
- `/approve always` = 영구 allowlist → config.yaml의 approval_patterns에 저장
- OpenClaw `exec_approval_patterns.yaml` 도 migrate가 가져옴

### 15.5 Prompt-caching 파괴 금지 정책 (AGENTS.md)

변경 금지 항목 — cache hit 날아감:
- past context 수정(compression 외)
- toolset 변경
- memory reload
- system prompt rebuild

"The ONLY time we alter context is during context compression." 이 규약을 모르면 gateway에서 cost 폭증.

---

## 참조 (GitHub 경로)

- `README.md` — 설치·슬래시 요약·docs 링크
- `AGENTS.md` — 개발자 가이드, 프로젝트 구조, 코딩 규약, 함정
- `hermes-already-has-routines.md` — cron 루틴 설계 철학, `[SILENT]`, `--script`, skill chaining
- `.env.example` — 환경변수 전체
- `cli-config.yaml.example` — config.yaml 예시
- `cli.py`, `run_agent.py` — AIAgent 루프
- `model_tools.py`, `toolsets.py`, `tools/` — 도구·toolset
- `hermes_cli/main.py` — 모든 argparse subparser (30+)
- `hermes_cli/commands.py` — `COMMAND_REGISTRY` (슬래시 전수)
- `hermes_cli/model_switch.py` — 모델 스위치 파이프라인
- `hermes_cli/mcp_config.py`, `hermes_cli/cron.py`, `hermes_cli/doctor.py`, `hermes_cli/setup.py`, `hermes_cli/profiles.py` — 각 서브커맨드
- `hermes_cli/skills_hub.py`, `tools/skills_tool.py`, `tools/skills_hub.py` — skill 시스템
- `cron/scheduler.py` — tick 루프, `[SILENT]`, delivery
- `cron/jobs.py` — `parse_schedule`, grace, job 데이터 모델
- `agent/context_compressor.py` — 압축 알고리즘
- `agent/memory_manager.py`, `agent/memory_provider.py` — memory 주입
- `agent/prompt_builder.py`, `agent/prompt_caching.py` — system prompt, Anthropic cache
- `gateway/run.py` — GatewayRunner, 메인 루프
- `gateway/session.py` — SessionStore, AIAgent 캐시
- `gateway/platforms/*.py` — 플랫폼 어댑터 각각
- `docs/honcho-integration-spec.md` — Honcho 통합 상세
- `docs/migration/openclaw.md` — OpenClaw migrate 가이드
- `docs/acp-setup.md` — ACP 서버 모드
- `docs/specs/container-cli-review-fixes.md`, `docs/plans/*` — 계획·스펙
- `ui-tui/` — Ink TUI (React)
- `tui_gateway/` — TUI Python 백엔드
- `acp_adapter/`, `acp_registry/` — ACP
- `batch_runner.py`, `rl_cli.py`, `mini_swe_runner.py`, `tinker-atropos/` — 배치·RL

---

## 확인 불가 항목

- `hermes-agent.nousresearch.com/docs/` 원문 페이지(fetch 차단) — docstring/README에 대부분 동일 정보 있음
- `hermes batch` 서브커맨드 argparse: `batch_runner.py` 는 top-level에 있으나 `hermes_cli/main.py` argparse에 명시 `batch` subparser 못 찾음 → 별도 entry 또는 `--batch` 플래그일 가능성. **미명시**
- webhook HMAC 헤더 정확한 이름 (`X-Hub-Signature-256` vs `X-Hermes-Signature`) — 소스 직접 확인 필요
- MCP tool namespace 구분자 (`__` vs `.`) — `tools/mcp_tool.py` 직접 확인 필요
- 자율 skill 생성 트리거 정확한 조건 — 코드 직접 트레이싱 필요
- Discord/Signal 채널의 정확한 env 변수 이름 — `gateway/platforms/discord.py`, `signal.py` 직접 확인
- TUI Ink 키바인딩 매핑 전수 — `ui-tui/src/app.tsx` 직접 읽어야
- `hermes dashboard` / `hermes web_server` 상세 UI — 소스 확인 필요
- rl_cli 사용법 — 연구자 대상, 본 문서 범위 밖으로 제외

---

*조사: 2026-04-19 / 저장소 main 브랜치. 코드 베이스의 정확한 파일명·라인은 버전마다 움직일 수 있으니 upstream 변경 추적 필요.*
