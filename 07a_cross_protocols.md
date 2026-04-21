# 07a. 세 하네스 공통 개념 비교 — Skill / Session / Protocol / Channel / Routing / Group

> **목적**: OpenClaw · Hermes · nanoclaw 세 하네스를 같은 축으로 비교해, 같은 단어가 다른 뜻인 지점을 먼저 잠그고, ARCHITECTURE.md의 B/A/C/D 설계와 어떤 하네스가 가장 잘 맞는지 결정 근거를 제공한다.
> **원칙**: 추측 금지. 소스에 근거가 없는 항목은 "미명시"로 표기.
> **주 소스**:
> - `/home/nini/.claude/downloads/study/01_openclaw_core.md`
> - `/home/nini/.claude/downloads/study/05_hermes_harness.md`
> - `/home/nini/.claude/downloads/study/06_harness_nanoclaw.md`
> - `/home/nini/.claude/downloads/ARCHITECTURE.md`
> **외부 인용**: Model Context Protocol 공식(`https://modelcontextprotocol.io/introduction`) 1회.

---

## 1. 스킬(Skill) vs 스크립트(Script)

### 1.1 정의

- **스킬(Skill)**: LLM이 **실행하는** 패키징된 루틴. 프롬프트(지시문) + 허용 도구 세트 + 리소스(템플릿/스크립트 보조) 묶음. 매 호출마다 **토큰이 든다**(프롬프트가 컨텍스트에 들어감).
- **스크립트(Script)**: LLM 없이 결정론적으로 도는 코드. 정규식·파이프·자동화. **0토큰** 확정 로직. 한 번 만들면 호출당 비용 0.

ARCHITECTURE의 졸업 사다리 관점에서 "스킬"은 사다리 상단(LLM), "스크립트"는 사다리 하단(0원). `C`의 핵심 루프 3번("스킬화")은 반복 패턴을 **먼저 스킬로 고정**했다가, 더 굳어지면 **스크립트/Lobster로 졸업**시킨다.

### 1.2 4열 비교표

| 개념 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| 스킬 정의 | 워크스페이스의 운영 문서(`SOUL.md`, `AGENTS.md`, `TOOLS.md` 등)가 프롬프트 레이어. 별도 "skills/" 개념은 01 문서 범위에선 얇음 | `~/.hermes/skills/*/SKILL.md`(agentskills.io 표준 frontmatter). 슬래시로 자동 노출. Skills Hub: `hermes skills browse/install/inspect/tap add` | `.claude/skills/<name>/SKILL.md` (32개). 타입 4가지: Feature/Utility/Operational/Container |
| 배포 방식 | 파일 복사 / `openclaw agents add` 시 템플릿 주입 | Skills Hub(GitHub taps, 플러그인) + 로컬 `~/.hermes/skills/` | **git 브랜치**. `skill/<name>` upstream 브랜치를 `git merge`로 설치 — docs/skills-as-branches.md |
| 스킬 실행 주체 | 에이전트 세션 (워크스페이스 SOUL/AGENTS 주입 + 도구) | AIAgent 런타임. SKILL 본문을 **user 메시지로 주입**(prompt caching 보존) | Claude Agent SDK 컨테이너. `settingSources: ['project']`로 `CLAUDE.md` 자동 로드 |
| 스킬 프롬프트 주입 경로 | system prompt 레이어 (워크스페이스 파일들) | **user 메시지** (AGENTS.md 규약: "Prompt Caching Must Not Break") | `CLAUDE.md` (프로젝트 세팅) + 컨테이너 skills `container/skills/<name>/SKILL.md` |
| 프롬프트 캐시 보존 | Anthropic OAuth 프로파일이면 자동 | **명시적 보장** — SKILL은 user 메시지이므로 system prompt를 변조하지 않음 | 미명시 (Claude Agent SDK 기본 동작에 의존) |
| 스크립트 실행 경로 | Lobster(내장 워크플로 엔진). `~/.openclaw/lobster/*.lobster`. 졸업된 워크플로 전용 | `hermes cron --script PATH`: **에이전트 호출 전** Python 스크립트 실행 → stdout이 에이전트 context로. "기계적 작업은 스크립트, 추론은 에이전트" 분업 | `schedule_task`의 `script` 필드: bash 30초 timeout → `{wakeAgent: bool, data: {...}}`. false면 LLM 미호출 |
| 스킬↔스크립트 혼합 | Lobster 내부에서 LLM 노드와 deterministic 노드 혼합 가능 (본문 범위 밖 세부) | cron job = `(schedule, prompt, deliver, skill, script)` 튜플. **같은 잡 안에서** script 먼저 → 그 출력을 prompt에 붙여 LLM | `schedule_task`의 `script`로 사전 필터링(wakeAgent). 본 호출 자체엔 스크립트 없음 |
| 스킬 개수(현재) | 워크스페이스 템플릿 수준(명시 카탈로그 미표기) | Hub + builtin (수는 동적; `hermes skills list --json`) | `.claude/skills/` 32 + `container/skills/` 4 |

### 1.3 졸업 사다리 관점 — 스킬 → 스크립트 졸업 조건

C가 패턴 감지 → 강등 제안 → A/B 테스트 → B 승인 순서(ARCHITECTURE §6). 스킬이 스크립트로 졸업될 조건(관찰 가능한 신호):

1. **입력 형태가 ≥5일 연속 거의 동일** (ARCHITECTURE §6 "패턴 감지")
2. **LLM 출력이 구조화** (리스트/템플릿 채우기) — regex/jinja로 재현 가능
3. **판단 여지 0** — "리뷰"가 아니라 "체크"에 가까움
4. **호출 빈도·누적 토큰이 비용 바닥 돌파**

졸업 타겟별 하네스 대응:
- OpenClaw → **Lobster** 파일 생성(`~/.openclaw/lobster/daily-scrum.lobster` 등)
- Hermes → `hermes cron ... --script <path>` 로 전환. 에이전트 prompt를 "만약 script stdout이 X면 [SILENT]"로 교체 → 변화 없을 땐 LLM 호출 자체 없음
- nanoclaw → `schedule_task`에 `script` 추가, wakeAgent로 LLM 호출 차단

### 1.4 ARCHITECTURE B/A/C/D 매핑

| 역할 | 스킬이 담당하는 것 | 스크립트가 담당하는 것 |
|---|---|---|
| B(팀장) | 의도 번역, 과제 기획, 리뷰(주관 판단) | 스크럼 소집 메시지, 일일보고서 템플릿 채우기 |
| A(실무) | 도메인 연구·초안 작성 | 출처 포함 여부 check, 포맷 변환 |
| C(효율/인프라) | 패턴 감지·A/B 테스트 설계 | 헬스체크(`openclaw health --json`), config git commit, 토큰 로그 파싱 |
| D(대시보드) | 리포트 서사 작성 | 차트 생성, md → HTML 렌더 |

### 1.5 함정

- Hermes SKILL을 "system prompt에 욱여넣으면" prompt caching이 깨진다. 반드시 user 메시지로 주입하는 Hermes 규약을 유지. OpenClaw/nanoclaw에서 같은 원리를 이식할 때도 **SOUL.md/CLAUDE.md 갱신은 드물게**, 반복 주입은 user 메시지로.
- nanoclaw의 "스킬 = 브랜치" 모델은 충돌 비용이 크다. `src/channels/index.ts` barrel과 `package.json`/`package-lock.json`이 최빈 충돌 파일.
- Lobster/cron script/schedule_task script 셋 다 "LLM 호출 전 단축 가능성"을 만든다는 점이 공통. 여기를 먼저 만들지 않으면 "스킬만 쌓이고 졸업이 안 됨" → 비용 고정.

---

## 2. sessions_spawn vs sessions_send

### 2.1 정의

- **`sessions_spawn`**: **새 자식 세션**을 띄우는 비동기 fire-and-forget. 즉시 `{accepted, runId, childSessionKey}` 반환. 절대 블로킹 안 함. 결과는 **announce step**(best-effort post) 또는 **`sessions_yield`**(명시적 대기)로 회수. (01 §3)
- **`sessions_send`**: **기존 세션**에 메시지 주입. 옵션으로 reply-back loop 5턴. 세션 스택 유지. (01 §8, webinar 판정표)

세션 키 규약(OpenClaw): `agent:<agentId>:<kind>:<id>` — 자식은 `agent:a1:subagent:<uuid>` (01 §1).

### 2.2 의사결정 트리

```
요청 = "어떤 일을 시킨다"
 ├─ 새 컨텍스트가 필요한가? (독립 작업, 격리, 병렬 가능)
 │    YES → sessions_spawn
 │           ├─ 결과 기다려야 하나?
 │           │    YES → 뒤에 sessions_yield
 │           │    NO  → 그냥 던지고 announce로 회수
 │           └─ 결과 토큰을 부모 세션에 싣기 싫다? → 파일로 주고받기
 │                (ARCHITECTURE §4 "데이터=파일, 알림=Slack")
 │
 └─ 기존 대화의 연장인가? (문맥 이어가기, 수정 지시)
      YES → sessions_send
             ├─ 자식이 아직 살아있나? → send로 중간 지시 가능(steer와 유사)
             └─ 이미 죽었다? → spawn으로 새로 띄우되, 필요한 파일 레퍼런스를 task에 포함
```

### 2.3 OpenClaw 기준 표

| 축 | `sessions_spawn` | `sessions_send` |
|---|---|---|
| 의미 | 새 자식 세션 생성 | 기존 세션에 message 주입 |
| 반환 | 즉시 accepted/runId | 전송 결과 (ack) |
| 블로킹 | X | X |
| 결과 회수 | announce step 또는 `sessions_yield` | 자식의 이후 turn 응답 (reply-back loop) |
| 동시성 한도 | `agents.defaults.subagents.maxConcurrent`(8) / `maxChildrenPerAgent`(5) / `maxSpawnDepth`(1, 최대 5) | 기존 세션 안이므로 별도 카운트 아님 |
| TTL/아카이브 | `subagents.archiveAfterMinutes`(60) / `runTimeoutSeconds` per-call | 세션 자체 정책 (daily reset, `session.maintenance`) |
| SOUL 주입 | 자식은 `AGENTS.md + TOOLS.md`만. **`SOUL.md` 미주입** (01 §2 ⚠️) | 원 세션의 모든 레이어 유지 |
| 폴링 금지 | `sessions_list` 반복 금지(docs) | 해당 없음 |
| 웨비나 오해 | "소환" 일반화 → 실제는 subagent 기본, ACP는 `runtime:"acp"` 때만 | "씹힘" 오해 있었음 — 실제는 목적이 다름 |

### 2.4 Hermes 대응

- **spawn ≈ subagent delegation**: Hermes AIAgent가 Claude API `tools_use`로 서브태스크를 위임. 본문 05의 §6 `AIAgent` 클래스 루프 참조. 다만 **OpenClaw처럼 명시적 `sessions_spawn` 툴이 표면화된 기록은 05 본문 범위 내 미명시** → 01이 더 명확.
- **send ≈ gateway message injection**: Gateway adapter가 `(platform, user_id, chat_id)` 단위로 캐시된 AIAgent 인스턴스에 새 message를 주입 (05 §5.4 `SessionStore`, `_AGENT_CACHE_*`). 이는 같은 conversation에 turn을 추가하는 동작이므로 send에 대응.
- **백그라운드 턴**: `/background <prompt>` / `/bg` 슬래시(05 §3.3)가 spawn에 가장 가깝다. `/queue`(다음 턴 대기)·`/steer`(다음 tool call 후 주입)는 send-계열 제어.

### 2.5 nanoclaw 대응

nanoclaw는 **세션 = 그룹(chat JID) 단위**로 강하게 묶여 있고, 호출 단위는 "컨테이너 실행"이다(06 §6.1~6.3). 그래서 대응이 1:1 아니다.

| OpenClaw 개념 | nanoclaw 대응 |
|---|---|
| `sessions_spawn` | `GroupQueue.enqueueTask(groupJid, taskId, fn)` — 새 태스크 컨테이너 실행 (06 §4.4). `task-scheduler`의 `runTask`가 `runContainerAgent` 스폰. 중복 방지(runningTaskId/pendingTasks). |
| `sessions_send` | `GroupQueue.enqueueMessageCheck(groupJid)` — 같은 그룹의 기존 대화 턴 진행. `processGroupMessages`가 cursor 이후 메시지를 묶어 `runAgent`에 전달. |
| `sessions_yield` | 해당 개념 직접 없음. IPC 센티넬(`---NANOCLAW_OUTPUT_START/END---`) 수신 시 proc 종료로 결과 도착 판단. |
| Reply-back loop | 그룹별 메시지 폴링 루프 (`POLL_INTERVAL=2000ms`, 06 §6.1) + `setTyping` |
| 동시성 한도 | `MAX_CONCURRENT_CONTAINERS`(5, 06 §7.6). 그룹 단위 active flag. |
| TTL | `IDLE_TIMEOUT`(30분)·`CONTAINER_TIMEOUT`(30분, 06 §7.6) |
| SOUL/AGENTS 주입 | `settingSources: ['project']`로 `../CLAUDE.md`(전역) + `./CLAUDE.md`(그룹). 자식·부모 구분이 아니라 **그룹 공간에 통합** |

### 2.6 함정

- OpenClaw **폴링 루프 금지**(docs 명시). 결과는 announce(best-effort) 또는 `sessions_yield`. 루프 돌리면 차단.
- 자식 세션은 `SOUL.md` 안 들어간다 → 페르소나가 필요하면 **독립 에이전트**(OpenClaw) 또는 **별도 그룹**(nanoclaw).
- nanoclaw의 `enqueueTask`와 `enqueueMessageCheck`는 **같은 큐**에 들어가며 태스크가 메시지보다 우선(06 §4.4 `drainGroup`). 메시지만 쏟아지는 그룹에서 스케줄러 태스크가 밀리지 않게 설계된 점 유의.
- Hermes `/queue`는 OpenClaw send와 동의어가 아니다. 현재 실행 **중단 없이** 다음 턴에 대기한다 (05 §3.3).

---

## 3. MCP vs ACP — 용어 완전 정리

### 3.1 MCP (Model Context Protocol)

- 공식 정의(modelcontextprotocol.io/introduction): "AI 애플리케이션을 외부 시스템에 연결하는 오픈 표준". Anthropic 주도, Claude/ChatGPT/VS Code/Cursor 등 광범위 지원.
- 역할 모델: **client**(AI 앱/에이전트) ↔ **server**(데이터 소스·도구·워크플로 제공자). 서버는 tools, resources, prompts 세 가지를 노출.
- "AI 앱을 위한 USB-C"라는 비유(공식 introduction).
- Hermes: `hermes mcp add/list/serve` (05 §2.14). transport = stdio/sse/http. OAuth 토큰은 `tools/mcp_oauth.py`.
- nanoclaw: `.mcp.json`은 빈 셸. 실제 MCP는 `src/container-runner.ts`에서 동적 구성 + `container/agent-runner/src/ipc-mcp-stdio.ts`의 `nanoclaw` MCP 서버(06 §6.3, tools: `schedule_task`, `send_message`, `register_group` 등). OneCLI SDK도 MCP 연계(`@onecli-sh/sdk`).
- OpenClaw: MCP는 01 본문 범위에서 직접 언급 없음 — 미명시(01 범위 내). tool 접근은 `agents.list[].tools.allow/deny` 레벨로 제어(01 §5).

### 3.2 ACP (Agent Client Protocol)

- 공식 위치: **외부 코딩 하네스**(Codex / Claude Code / Gemini CLI 등) ↔ 상위 에이전트. 01 §0 판정표, 공식 docs `docs/tools/acp-agents.md`.
- OpenClaw: `runtime: "acp"`일 때만 외부 하네스. `bindings[].type="acp"`는 **대화를 외부 하네스에 영구 고정** → OpenClaw 툴이 막힘. 01 §3 경고: "쓰지 마라".
- Hermes: `hermes acp` 엔트리(stdio 서버, 05 §1.3, §2.21). **즉 Hermes는 ACP server 역할로 동작**(VS Code/Zed 등이 client).
- nanoclaw: ACP 직접 언급 미명시(06 범위 내). 채널 브리지 아키텍처이지 ACP 하네스 모델 아님.

### 3.3 세 하네스의 역할 표

| 하네스 | MCP client 가능? | MCP server 가능? | ACP client? | ACP server? |
|---|---|---|---|---|
| OpenClaw | O (도구 접근, 01 §5 `tools`) | 미명시 | O (`runtime:"acp"`로 외부 하네스 호출) | 미명시 |
| Hermes | O (`hermes mcp add`) | O (`hermes mcp serve`, 05 §2.14) | 미명시(AIAgent가 내부) | O (`hermes acp`, 05 §2.21) |
| nanoclaw | O (컨테이너 agent-runner가 `nanoclaw` MCP 서버로 연결) | O (컨테이너 내부 stdio MCP `ipc-mcp-stdio.ts`) | 미명시 | 미명시 |

### 3.4 웨비나 한국어 "ACP" vs 공식 ACP 혼동 해소

웨비나(코난쌤)에서 "ACP"라 부른 것은 **에이전트끼리 통신하는 프로토콜 일반** — 즉 내부 통신 방식의 총칭으로 구어체로 사용(01 §0). 공식 ACP는 **외부 코딩 하네스** 연결 전용 프로토콜. 동일한 약자이지만 대상·범위가 다르다.

| 항목 | 웨비나(구어) | 공식 ACP |
|---|---|---|
| 대상 | OpenClaw 안팎 통신 일반 | 외부 코딩 하네스(Codex 등) ↔ 상위 에이전트 |
| 실제 메커니즘 | `sessions_spawn`(subagent) + 공유 파일 + announce | JSON-RPC stdio 기반 코딩 하네스 프로토콜 |
| 오용 시 사이드이펙트 | 혼동만 발생 | `bindings[].type="acp"`·`runtime:"acp"` 걸면 OpenClaw 자체 툴 접근 차단 |

ARCHITECTURE §4의 "파일 기반 통신"은 **공식 ACP가 아니다**. `sessions_spawn` + 공유 파일시스템 + announce step 3종 세트로 구현(01 §4).

### 3.5 인용 출처

- MCP 정의·역할: `https://modelcontextprotocol.io/introduction` (2026-04-19 fetch).
- OpenClaw ACP: `01_openclaw_core.md` §0, §3 (ACP 바인딩 경고), §8 충돌 표 #1.
- Hermes ACP 엔트리: `05_hermes_harness.md` §1.3, §2.21.
- Hermes MCP: `05_hermes_harness.md` §2.14.
- nanoclaw MCP: `06_harness_nanoclaw.md` §6.3.

---

## 4. 채널 페어링

### 4.1 기본 구도

| 하네스 | 페어링 단위 | 페어링 명령/방법 | 자격증명 저장 |
|---|---|---|---|
| OpenClaw | 에이전트 ↔ 채널 바인딩 | `openclaw agents bind <channel[:accountId]>` + `channels.*` 설정 | `~/.openclaw/credentials/`, 에이전트별 `~/.openclaw/agents/<id>/agent/auth-profiles.json` |
| Hermes | 프로파일 ↔ 플랫폼 어댑터 | `.env` 변수 + `hermes gateway setup` 대화형 + 플랫폼별 OAuth/토큰 | `~/.hermes/.env`, `~/.hermes/auth.json`, 프로파일별 격리 |
| nanoclaw | 채널 feature 스킬 = git 브랜치 + `registered_groups` DB 레코드 | `/add-whatsapp`, `/add-telegram`, `/add-slack`, `/add-discord`, `/add-gmail` 등 스킬 실행 → `git merge` + `.env` 토큰 + `setup/register.ts` | `.env`, `store/auth/creds.json`(WhatsApp), OneCLI Vault(선택) |

### 4.2 채널별 페어링 메커니즘

#### Slack
- **OpenClaw**: 01 범위에서 구체 env 미명시. `openclaw agents bind slack[:workspaceId]` 패턴(추론; 01 §1 명령 시그니처 기반). 정확한 스코프 설정은 01 범위 밖 → 미명시.
- **Hermes**: Socket Mode. `SLACK_BOT_TOKEN=xoxb-...` + `SLACK_APP_TOKEN=xapp-...` + `SLACK_ALLOWED_USERS` (05 §5.2).
- **nanoclaw**: `/add-slack` → `git remote add slack https://github.com/qwibitai/nanoclaw-slack.git` → `git merge slack/main` → `@slack/bolt` + `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN` (06 §3.1).

#### Telegram
- **OpenClaw**: BotFather 토큰 + `openclaw agents bind telegram`. 01 §6 "텔레그램 20개"는 BotFather 계정당 봇 수 제약이지 OpenClaw 아님.
- **Hermes**: `TELEGRAM_BOT_TOKEN`(@BotFather) + `TELEGRAM_ALLOWED_USERS` + `TELEGRAM_HOME_CHANNEL`. 기본 long poll, `TELEGRAM_WEBHOOK_URL` 설정 시 webhook 전환 (05 §5.2).
- **nanoclaw**: `/add-telegram` → `grammy` 머지 → `TELEGRAM_BOT_TOKEN`. `/add-telegram-swarm`은 3-5 봇 생성해 sender 파라미터로 역할별 봇 배정(**Group Privacy Off 필수**, 06 §3.1).

#### Discord
- **OpenClaw**: `openclaw agents bind discord` (미명시 세부 scope, 01 범위 밖).
- **Hermes**: `.env.example` 공통 env 미명시 — 05 §5.2 "각 어댑터 파일 참조" 주석. `DISCORD_BOT_TOKEN`·`DISCORD_ALLOWED_USERS` 패턴 예상(명시 확인 필요).
- **nanoclaw**: `/add-discord` → `discord.js` 머지 → `DISCORD_BOT_TOKEN` (06 §3.1).

#### WhatsApp
- **OpenClaw**: 01 본문 직접 언급 미명시(일반 `channels.*` 범주).
- **Hermes**: Baileys 브리지. `WHATSAPP_ENABLED=true` + `hermes whatsapp`으로 QR 페어링 (05 §2.21, §5.2).
- **nanoclaw**: `/add-whatsapp` → `@whiskeysockets/baileys`. pairing code / browser QR / 터미널 QR 3가지 (06 §3.1). `store/auth/creds.json` 약 **20일 만료** — 삭제 후 재연결 (06 §9.6).

#### Gmail
- **OpenClaw**: 01 범위 미명시.
- **Hermes**: `EMAIL_ADDRESS`/`EMAIL_PASSWORD`(Gmail은 App Password)/IMAP·SMTP 호스트·포트/`EMAIL_POLL_INTERVAL=15`/`EMAIL_ALLOWED_USERS`/`EMAIL_HOME_ADDRESS` (05 §5.2).
- **nanoclaw**: `/add-gmail` 두 모드 — Tool-only(MCP `@gongrzhe/server-gmail-autoauth-mcp`) vs Full channel. GCP OAuth, `~/.gmail-mcp` 마운트 (06 §3.1).

### 4.3 함정

- **Telegram Group Privacy**: 봇을 그룹에 넣고 명시 mention 없는 메시지를 받으려면 BotFather에서 **Group Privacy OFF**. nanoclaw swarm은 필수(06 §3.1). OpenClaw/Hermes에서도 동일 Telegram 제약.
- **Slack Socket Mode**: `xapp-` App-Level Token 필요. 웹훅 모드와 혼동 주의 — Hermes와 nanoclaw 모두 **Socket Mode** 전제.
- **계정 충돌(프로파일/에이전트)**: Hermes Gateway adapter는 `acquire_scoped_lock`로 동일 bot token을 두 프로파일이 동시 점유하지 못하게 한다(05 §1.5). OpenClaw는 **`agentDir`를 에이전트끼리 공유 금지**(01 §1) — auth/session 충돌.
- **WhatsApp 세션 만료**: nanoclaw 20일. Hermes Baileys도 유사 특성 예상(명시 미확인). 만료 시 재페어링 외 방법 없음.
- **OneCLI vs native credential proxy(nanoclaw)**: `/use-native-credential-proxy`를 Apple Container 브랜치에 실행하면 **이중 적용** — 06 §3.4 `/convert-to-apple-container`에서 경고. Apple Container는 네이티브 proxy 내장이라 OneCLI 불필요.

---

## 5. 라우팅(Routing) — 들어온 메시지 → 어느 에이전트

### 5.1 OpenClaw

- 라우팅 바인딩(`openclaw agents bind`) = 채널 ↔ 에이전트. 01 §3에서 "ACP 바인딩과 구분" 경고.
- 매칭 축: **channel** 종류(slack/telegram/...) · **accountId**(워크스페이스·봇 계정) · **peer**(DM 상대, 채널 ID). DM 스코프는 `session.dmScope: "per-channel-peer"` 필수(01 §1) — 안 걸면 다른 사람 DM이 섞임.
- 우선순위(관찰 규칙 — 01 본문 명시도는 제한적):
  1. 명시적 peer 매칭(특정 DM peer → 특정 에이전트)
  2. accountId 매칭(봇 계정별)
  3. channel 매칭(같은 채널 여러 에이전트 중 default)
  4. 기본 에이전트(`agents.list[].default: true`, 01 §7 config 예시)

### 5.2 nanoclaw

- 1차 매칭 = **chat JID** (채널 종류 무관 유일 키). `registered_groups` 테이블의 primary key (06 §4.1).
- 2차 필터:
  - `requiresTrigger`(기본 true): non-main은 `@${ASSISTANT_NAME}` 트리거 패턴 필요 (06 §6.2)
  - `sender-allowlist.json` 모드: `trigger`(기본, 허용 sender만 트리거) / `drop`(비허용 DB 저장 안 함) (06 §4.3)
  - `is_from_me`는 allowlist 우회, bot 메시지는 DB 단계에서 제외
- **main 그룹**(`isMain: true`)은 트리거 불필요 + 특권 마운트 + 다른 그룹 제어권 (06 §9.7)

### 5.3 Hermes

- 라우팅 단위 = **`(platform, user_id, chat_id)` 튜플** → AIAgent 인스턴스 캐시 (05 §5.4 `SessionStore`)
- 최대 128개 인스턴스, idle TTL 1시간
- `GATEWAY_ALLOW_ALL_USERS=false` 기본 → `<PLATFORM>_ALLOWED_USERS` 목록 매칭 필수
- **`/sethome`**: 현재 채팅을 home channel로 등록 → cron delivery `--deliver origin` fallback 대상
- **단일 에이전트 중심**: Hermes 자체는 "하나의 AIAgent"가 모든 대화를 소화. OpenClaw의 multi-agent persona 분리 모델과 다름. 페르소나는 `/personality` 스위치나 프로파일(`hermes profile`)로 격리.

### 5.4 3열 비교표

| 축 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| 1차 키 | (channel, accountId) | (platform, user_id, chat_id) | chat JID |
| 에이전트 다수 매칭 | `bindings[]` + default 에이전트 | **단일 AIAgent** / 프로파일별 격리 | 그룹 = 에이전트 공간. 한 JID = 한 워크스페이스 |
| DM 격리 | `session.dmScope` 필수 | user_id가 이미 분리 축 | JID 자체가 DM/group 구분 |
| Allowlist | 미명시(01 범위) | `<PLATFORM>_ALLOWED_USERS` + `GATEWAY_ALLOW_ALL_USERS` | `sender-allowlist.json` + per-chat 오버라이드 |
| Trigger 요구 | 바인딩에 따라 | 없음(보낸 메시지 전부 처리) | non-main: `@ASSISTANT_NAME` 기본 필수 |
| fan-out | `sessions_spawn` 다수 + `sessions_yield` (01 패턴 D) | cron `--deliver a,b,c` 여러 채널 동시 (05 §4.6) | main이 다른 그룹 `register_group`·메시지 송신 (06 §9.7) |
| round-robin | 미명시 | 프로파일 간 수동 스위치 | `/add-telegram-swarm`의 서브봇 라운드로빈 (06 §3.1) |
| rule-based | `bindings[]` 세부 규칙(미명시 세부) | `GATEWAY_KNOWN_COMMANDS` 슬래시 배타적 라우팅 | `sender-allowlist.json` + trigger pattern |

### 5.5 다중 에이전트 라우팅 패턴 맵핑(ARCHITECTURE 5역할 기준)

- **B=메인 라우터**: OpenClaw가 가장 자연스러움. B에 `subagents.allowAgents: ["a1","a2","a3","a4"]` 설정해 `sessions_spawn`으로 팬아웃.
- **Round-robin(동일 과제를 여러 A에 교대)**: OpenClaw는 명시 프리미티브 없음 → Lobster 워크플로로 구현. nanoclaw는 telegram-swarm이 유일 내장 라운드로빈(송신 쪽).
- **Rule-based(주제→A1, 코드→A4)**: OpenClaw는 B의 판단에 맡김(LLM이 분기 후 spawn). nanoclaw는 **chat JID가 주제 분리선** — `whatsapp_parenting`, `whatsapp_finance` 식 채팅을 나눠 JID별 워크스페이스에서 판단. Hermes는 단일 에이전트라 rule은 prompt 내에.

### 5.6 함정

- OpenClaw의 "ACP 바인딩"(`bindings[].type="acp"`)을 라우팅 바인딩과 혼동하지 말 것. 01 §3 경고.
- Hermes는 **한 사용자가 여러 페르소나를 쓰고 싶을 때** 프로파일로 분리해야 한다(공유 HOME으로는 충돌). 05 §1.5 token lock.
- nanoclaw에서 main 그룹을 잘못 지정하면 전역 권한이 엉뚱한 채팅으로 빠진다 — `groups/main/CLAUDE.md`의 `isMain: true` 매핑은 DB `registered_groups` 레코드 생성 시 1회 결정(06 §4.1).

---

## 6. 그룹(Group) 개념

### 6.1 하네스별 그룹 모델

#### nanoclaw — 명시적이고 강함
- **chat JID별 독립 워크스페이스**: `groups/<folder>/` + 고유 `CLAUDE.md`(그룹 메모리) + `data/sessions/<folder>/.claude/` + `data/ipc/<folder>/` (06 §4.1, §4.2).
- 컨테이너 인스턴스는 그룹 단위 격리 — 같은 이미지이지만 **마운트가 달라 워크스페이스 분리**.
- **main 그룹 특권**(06 §9.7):
  - `/workspace/project` ro 마운트 → SQLite 직접 쿼리
  - 다른 그룹에 메시지 송신(`send_message` MCP)
  - 다른 그룹 `schedule_task` / `register_group`(main 전용)
  - 전역 `groups/global/CLAUDE.md` 쓰기
- 폴더 컨벤션: `{channel}_{slug}` (`whatsapp_family-chat`, `telegram_dev-team`).

#### OpenClaw — "에이전트 워크스페이스 + 바인딩"으로 분산
- "그룹"이라는 1급 용어는 01 본문에 **약하다**(미명시에 가까움).
- 가장 가까운 대응: **에이전트 + 라우팅 바인딩** = `agents.list[id]` + `bindings[]`.
- `agents.list[].default: true`가 "기본 접속 에이전트"(01 §7 config 예시 `{id:"b", default:true, ...}`).
- 공유 공간: `~/.openclaw/shared/`(ARCHITECTURE §7, 01 §4). 이건 "team 단위 공용"이지 "그룹 단위"는 아님.

#### Hermes — 그룹 개념 약함, peer 단위
- 1급 단위는 **세션**. 세션은 `(platform, user_id, chat_id)` 튜플로 생성(05 §5.4).
- Telegram 그룹채팅 = 그냥 `chat_id`가 다른 세션 하나. "그룹 워크스페이스"라는 파일 공간 자체가 없음.
- 프로파일(`hermes profile`)은 HERMES_HOME 전체를 교체하는 레벨 — 그룹 개념의 대체재로는 무거움.

### 6.2 ARCHITECTURE의 "그룹"은 어느 모델과 가장 맞나

ARCHITECTURE의 B/A/C/D는 명시적 "그룹"이라기보다 **에이전트 팀 + 공유 파일 시스템(`~/.openclaw/shared/`)** 구조(§4, §7). OpenClaw의 모델이 1:1 매핑된다.

그러나 **"여러 채팅(WhatsApp 가족방, Slack 팀, Telegram DM)에서 독립적으로 돌되 서로 간섭하지 않게"** 하려는 요구는 **nanoclaw의 그룹 모델이 가장 명시적**이다. chat JID별 워크스페이스 격리는 다중 채널 운영에서 강점.

| 요구 | 최적 하네스 |
|---|---|
| B/A/C/D 팀 내부 역할 분리 + 공유 파일 | OpenClaw |
| 채팅별(가족·회사·친구) 완전 격리 워크스페이스 | nanoclaw |
| 1인 1봇 단일 에이전트 + cron/webhook 루틴 | Hermes |

### 6.3 main 그룹 특권(nanoclaw) vs OpenClaw `default: true`의 관계

| 축 | nanoclaw `isMain: true` | OpenClaw `agents.list[].default: true` |
|---|---|---|
| 적용 대상 | 그룹(chat JID) | 에이전트 |
| 제어 권한 확장 | 다른 그룹에 메시지·태스크·전역 CLAUDE.md 쓰기 | "기본 라우팅"일 뿐 — 권한 확장은 **별개**(`tools.allow`, `subagents.allowAgents`) |
| 마운트 확장 | 프로젝트 루트 ro + store rw | 해당 없음(OpenClaw는 컨테이너 격리가 선택: `sandbox.mode:"all"`) |
| 유일성 | 1개만 | `default: true`는 라우팅 기본값 — 여러 에이전트가 독립 존재 |

**결론**: 두 개념이 같아 보이지만 **관할 범위가 다르다**. nanoclaw의 main은 "관리자 그룹"에 가깝고, OpenClaw의 default는 "라우팅 기본 에이전트"에 가깝다. OpenClaw에서 "관리자" 권한은 `subagents.allowAgents`와 `tools`로 명시 설정해야 한다(01 §3, §5).

### 6.4 함정

- nanoclaw의 **그룹 폴더 이름 변경**은 `resolveGroupFolderPath`의 traversal 방지와 맞물려 있어 경솔히 rename 금지(06 §4.1).
- OpenClaw의 **`agentDir` 공유 금지**(01 §1)는 "팀 공용 어댑터" 만들려다 흔히 위반. auth/session 충돌.
- Hermes에서 "그룹"이 필요하면 실제로는 **프로파일**을 다르게 쓰거나(`hermes -p <name>`), **채팅 ID별로 다른 home channel을 `/sethome`**으로 분리. 파일 격리는 프로파일이 아니면 얻기 어렵다.
- ARCHITECTURE의 `~/.openclaw/shared/`는 **nanoclaw의 `groups/global/`과 역할이 다르다**: shared는 팀 내부 과제/산출물 교환장, global은 non-main 공통 전역 메모리(읽기만). 단어가 비슷해도 방향이 반대(교환 vs 읽기전용 공통).

---

## 미명시(소스에서 확인되지 않은 항목)

본 문서는 추측 금지 원칙을 따른다. 아래는 주 소스 4종 + MCP 공식 1회 fetch 범위에서 확인되지 않아 "미명시"로 표기한 항목들:

1. **OpenClaw MCP 지원 여부와 `mcp add`류 CLI의 존재** — 01 본문 범위 내 직접 언급 없음. (공식 docs의 `tools/` 섹션 접근 필요)
2. **Hermes ACP client 방향 동작** — `hermes acp` 엔트리는 서버 역할 기록만 명확(05 §2.21). client 쪽은 미명시.
3. **nanoclaw의 ACP 지원** — 06 본문 범위 내 직접 언급 없음.
4. **OpenClaw `bindings[]` 매칭 우선순위 세부 규칙** — 01 §3의 예시 이상은 본문 범위 내 미명시.
5. **Hermes Discord/Signal/SMS 등 세부 env 이름** — 05 §5.2 "각 어댑터 파일 참조" 주석 — 정확 키 미명시.
6. **Hermes webhook HMAC 헤더명**(`X-Hub-Signature-256` vs `X-Hermes-Signature`) — 05 §5.3 "세부 헤더명은 미명시".
7. **Hermes MCP tool namespace 포맷**(`<server>__<tool>` 추정) — 05 §2.14 "추정, `tools/mcp_tool.py` 참조" 명시.
8. **nanoclaw `package.json` `bin` 엔트리** — 06 §2.2 미명시.
9. **OpenClaw `sessions_spawn` 툴 시그니처의 `runtime:"acp"`와 ACP 바인딩 `mode:"persistent"`의 동일성** — 01 §8 "테스트 필요" 표시.
10. **Hermes `batch` subparser 존재** — 05 §2.21 "명시적 batch subparser는 확인 안 됨 — 미명시".
11. **nanoclaw `macOS-statusbar` 단축키** — 06 §8 미명시.
12. **Hermes WhatsApp 세션 만료 기간** — 05 범위 내 미명시(nanoclaw 20일과 달리).
13. **OpenClaw "그룹(group)" 1급 용어** — 01 본문에 에이전트·워크스페이스·바인딩 용어는 있으나 "group"은 미명시.
14. **OpenClaw `tools.allow/deny`가 MCP 서버 경유 도구까지 제어하는지** — 01 §5는 일반 tools 정책만 명시. MCP와의 경계는 미명시.

---

## 마무리 체크리스트

- [ ] 스킬 vs 스크립트: 졸업 사다리에서 **스크립트가 바닥**임을 C 루프에 고정. C가 "스킬만 쌓지 말 것"을 AGENTS.md에 명시.
- [ ] spawn vs send: 폴링 루프 만들지 말 것(OpenClaw 명시 금지). 필요한 회수는 `sessions_yield` 또는 announce + 파일 기반.
- [ ] MCP vs ACP: 코드·문서에서 "ACP"를 쓸 때 **출처 표기**(웨비나 vs 공식). ACP 바인딩을 라우팅 바인딩과 혼동 금지.
- [ ] 채널 페어링: Telegram Group Privacy Off, Slack Socket Mode 두 가지가 3 하네스 공통 함정.
- [ ] 라우팅: OpenClaw `session.dmScope: "per-channel-peer"`는 기본값이 아니다 — **명시 설정 필수**.
- [ ] 그룹: nanoclaw에서 main 그룹을 잘못 잡지 말 것. chat JID 1:1로 등록 후 변경 비용 큼.

**끝.**
