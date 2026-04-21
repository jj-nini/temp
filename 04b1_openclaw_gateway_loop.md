# 04b1. OpenClaw 게이트웨이 이벤트 루프 / 채널 어댑터 / 에이전트 턴 루프

> 목표: 01_openclaw_core.md에서 다룬 "무엇(what)"을 넘어서, **게이트웨이 프로세스 안에서 메시지 1건이 어떻게 흐르는지**를 시퀀스 단위로 파악한다.
> 전제: 01의 `bindings`, `agentId`, `sessionKey` 규칙을 이미 읽었다고 가정.
> 출처: `docs/gateway/configuration-reference.md`, `docs/concepts/multi-agent.md`, `docs/concepts/session.md`, `docs/gateway/health.md` + 01.

---

## 0. 읽기 전 요약 — 이 문서가 답하는 3가지

1. 게이트웨이가 부팅에서 정상 루프에 진입하기까지 **어떤 순서**로 일이 벌어지며, 핫리로드는 **어느 지점**에 끼어드는가.
2. Slack/Telegram DM 한 건이 들어오면, 어떤 **라우팅 우선순위**를 거쳐 어떤 에이전트의 **세션 버킷**에 꽂히고, 동시성은 **어디서** 제한되는가.
3. 에이전트가 LLM 호출 → tool_use → 권한 게이트 → 결과 주입 → 다음 사이클을 **몇 단계**로 돈다고 명시돼 있는가, 그리고 **문서에 명시 안 된 부분**은 무엇인가.

> **주의**: 이 문서는 docs에 **명시된 동작**만 다룬다. 내부 구현 디테일(이벤트 루프 구현 언어, 실제 함수 이름)은 docs 범위 밖이므로 "미명시"로 표기한다.

---

## 1. 게이트웨이 이벤트 루프

### 1.1 부팅 시퀀스 — docs가 기술하는 순서

OpenClaw 게이트웨이는 단일 프로세스다. `openclaw gateway start` 또는 OS 부팅 훅으로 기동된다. docs 기준으로 부팅은 다음 단계를 차례로 거친다.

#### 단계 A. config 로드 + strict validation

- 경로: `~/.openclaw/openclaw.json` (또는 `OPENCLAW_CONFIG_PATH`).
- 포맷: JSON5 (주석·trailing comma 허용).
- 검증: **unknown key 1개라도 있으면 부팅 중단.** 01에서 정리한 "strict validation"이 여기서 실행된다.
- 실패 시 동작: 전체 채널 어댑터·에이전트·RPC가 올라오지 않는다. 01에 정리한 대로 `openclaw doctor`, `logs`, `health`, `status`만 응답. `doctor --fix`가 자동 수리 시도.
- SecretRef가 active surface에서 미해결이면 "startup aborts" (docs/gateway/secrets.md).

#### 단계 B. state 디렉토리 + per-agent 경로 확립

- State dir: `~/.openclaw` (또는 `OPENCLAW_STATE_DIR`).
- 에이전트별로 다음 경로를 고정한다 (multi-agent.md §Paths):
  - Workspace: `~/.openclaw/workspace` 또는 `agents.list[].workspace` 경로
  - Agent dir: `~/.openclaw/agents/<agentId>/agent`
  - Sessions: `~/.openclaw/agents/<agentId>/sessions/sessions.json`
- `main`은 예약 agentId. 단일 에이전트 모드에서 default.

#### 단계 C. auth + secrets 스냅샷 활성화

- 각 에이전트의 `agent/auth-profiles.json` 로드.
- SecretRef preflight → final activation. 성공 시 "snapshot swaps atomically".
- 여기까지 실패 없으면 정상 루프로 진입. 이후 reload 시에도 같은 activation path를 돈다.

#### 단계 D. 플러그인 / 확장 로드

- `~/.openclaw/extensions`, `<workspace>/.openclaw/extensions`, `plugins.load.paths` 순서로 디스커버리.
- 네이티브 OpenClaw 플러그인 + Codex bundle + Claude bundle (manifestless default-layout 포함).
- **플러그인 config 변경은 반드시 게이트웨이 restart** (reference.md: "Config changes require a gateway restart").

#### 단계 E. 채널 어댑터 기동

- `channels.*`의 각 provider × accountId 조합으로 어댑터를 기동.
- 어댑터는 로그인/토큰 검증 → 장기 연결(WebSocket/long-poll) 또는 polling 루프 진입.
- 어댑터 종류(docs에 등장한 provider): `whatsapp`, `telegram`, `discord`, `slack`, `signal`, `imessage`, `irc`, `line`, `googlechat`, `mattermost`, `matrix`, `nextcloud-talk`, `bluebubbles`, `zalo`, `zalouser`, `nostr`, `feishu`.

#### 단계 F. watcher + 헬스 모니터 시작

- **Config 파일 watcher**: config 변경 시 재검증 + hot apply.
- **Skills watcher**: `SKILL.md` 변경 시 다음 에이전트 턴에서 스킬 스냅샷 업데이트 (security/index.md §390).
- **Channel health monitor**: `gateway.channelHealthCheckMinutes` 주기로 폴링 (§1.3).

### 1.2 Config 핫리로드

docs/gateway/secrets.md §346-358에 명시된 activation timing:

```
Secret activation runs on:
- Startup (preflight plus final activation)
- Config reload hot-apply path
- Config reload restart-check path
- Manual reload via `secrets.reload`
```

즉 reload는 두 경로가 있다:

| 경로 | 언제 | 실패 시 |
|---|---|---|
| **hot-apply path** | 런타임 안전하게 반영 가능한 변경 | 실패 시 **last-known-good 스냅샷 유지** |
| **restart-check path** | restart가 필요한 변경 (예: 플러그인 entries) | 사용자에게 restart 요구 |

핵심 규칙:
- Strict validation은 reload 시에도 동일 적용. 스키마 위반이면 **반영 안 됨**. 기존 상태 유지.
- SecretRef가 active surface에서 미해결이면 reload 실패. Degraded state 진입 후 "one-shot system event + log code" 발생(secrets.md §362).
- 플러그인 entries 변경은 hot-apply 불가능 → restart 필수.
- 채널 `token` / `botToken` 변경은 SecretRef 기반이면 reload 대상. 일반적으로 reload 후 해당 어댑터가 reconnect.
- 01의 규칙: **C(감시 에이전트)가 config 수정 시 git commit → doctor → restart.** reload가 실패하면 git revert로 원복.

### 1.3 채널 헬스 체크 루프 — 3개 키의 실제 의미

docs/gateway/health.md + configuration-reference.md §2604-2608 기준:

| 키 | 기본값 | 정확한 의미 |
|---|---|---|
| `gateway.channelHealthCheckMinutes` | **5** | 채널 헬스 모니터 폴링 간격(분). **`0`이면 헬스 모니터 restart 기능 전역 OFF** |
| `gateway.channelStaleEventThresholdMinutes` | **30** | 연결된 채널이 "이벤트 없음" 상태를 얼마나 유지하면 stale로 판정할지. **반드시 `channelHealthCheckMinutes` 이상**이어야 함 |
| `gateway.channelMaxRestartsPerHour` | **10** | **롤링 1시간** 내 채널/계정 단위 최대 자동 restart 횟수 |

동작:
1. 매 `channelHealthCheckMinutes`마다 어댑터 순회.
2. 각 어댑터의 "last event" 타임스탬프 확인. `now - lastEvent > channelStaleEventThresholdMinutes`면 stale.
3. stale이면 해당 어댑터 restart 시도. 단, 롤링 1시간 창 내 restart 누적 ≥ `channelMaxRestartsPerHour`면 skip (로그만).
4. Per-channel opt-out: `channels.<provider>.healthMonitor.enabled: false` → 해당 provider는 자동 restart 대상 아님. 전역 모니터는 여전히 돈다.
5. Per-account override: `channels.<provider>.accounts.<accountId>.healthMonitor.enabled`가 provider-level보다 우선.
6. 지원 provider (health.md §34): Discord, Google Chat, iMessage, Microsoft Teams, Signal, Slack, Telegram, WhatsApp.

설정 예 (reference.md §2604 cross-ref, configuration.md §184):
```json5
{
  gateway: {
    channelHealthCheckMinutes: 5,
    channelStaleEventThresholdMinutes: 30,
    channelMaxRestartsPerHour: 10,
  },
  channels: {
    telegram: { healthMonitor: { enabled: false } }, // 이 채널은 자동 restart 끔
    whatsapp: {
      accounts: {
        biz: { healthMonitor: { enabled: false } }, // biz 계정만 끔
      },
    },
  },
}
```

### 1.4 메시지 수신 → 라우팅 → 에이전트 디스패치 경로

inbound 1건이 흐르는 경로(multi-agent.md §Routing rules + reference.md §Binding match fields):

```
[channel adapter] 원 메시지 수신
   → 정규화: Provider, chatType(direct|group|channel), peer.id, accountId, guildId/teamId 추출
   → [inbound debounce]
       - messages.inbound.debounceMs (기본 2000ms)
       - byChannel 오버라이드 (whatsapp 5000, slack 1500 예시)
       - 미디어/첨부 있으면 즉시 flush
       - control command (/new, /reset, /stop 등) 은 bypass
   → [routing engine]: 아래 bindings 우선순위표 적용
   → [session resolver]: session.dmScope 규칙으로 sessionKey 결정
   → [message queue] (messages.queue.mode에 따라 collect/steer/interrupt/…)
   → [agent turn loop] — §3에서 상세
   → [outbound]: 어댑터의 sendMessage로 회신
```

### 1.5 라우팅 우선순위 — 정확한 tier

reference.md §1443 + multi-agent.md §172:

**Deterministic, most-specific-wins. 같은 tier면 config 순서상 첫 번째가 이긴다.**

| Tier | 매칭 필드 |
|---|---|
| 1 | `match.peer` (exact DM/group/channel id) |
| 2 | `match.parentPeer` (thread 상속) |
| 3 | `match.guildId + roles` (Discord role routing) |
| 4 | `match.guildId` (Discord) |
| 5 | `match.teamId` (Slack) |
| 6 | `match.accountId` (exact, peer/guild/team 없이) |
| 7 | `match.accountId: "*"` (channel-wide) |
| 8 | default agent (`agents.list[].default`, 없으면 첫 entry, 최종 fallback: `main`) |

주의:
- **한 binding에 여러 match 필드 있으면 AND.** 예: `peer` + `guildId` 둘 다 지정하면 둘 다 맞아야 매칭.
- `accountId` 생략 = **default account에만** 매칭. 전 계정 대상이면 `"*"`.
- `type: "acp"` binding은 위 tier를 쓰지 않는다. exact conversation identity(`channel + account + peer.id`)로 해결.

### 1.6 Lane 스케줄러 / maxConcurrent의 정체

docs가 명시하는 동시성 노브는 아래 5개(01에 요약했던 내용의 **정확한 의미**):

| 키 | 기본 | 의미 |
|---|---|---|
| `agents.defaults.maxConcurrent` | **1** | **한 에이전트가 동시에 실행할 수 있는 agent run 수** (reference.md §919: "max parallel agent runs across sessions (each session still serialized). Default: 1.") |
| `agents.defaults.subagents.maxConcurrent` | 8 | 서브 에이전트 전체 동시 실행 상한 |
| `agents.defaults.subagents.maxChildrenPerAgent` | 5 | 부모 1인당 active 자식 수 |
| `agents.defaults.subagents.maxSpawnDepth` | 1 (최대 5) | 중첩 깊이 |
| `acp.maxConcurrentSessions` | 8 | ACP (외부 하네스) 세션 상한 |

**중요 포인트**: `agents.defaults.maxConcurrent`의 의미는 **"한 에이전트 브레인이 서로 다른 세션에 대해 병렬로 LLM 턴을 돌릴 수 있는 수"**다. **하나의 세션 안은 여전히 serialize**된다.

예: `maxConcurrent: 4`인 a1 에이전트가 Slack DM, Telegram 그룹, Discord 스레드, WhatsApp에서 동시에 메시지를 받으면 4개 턴이 병렬 돌 수 있다. 그러나 같은 Slack DM에서 연속 메시지 2건이 오면 한 건이 끝나고 다음이 시작된다. — 다중 메시지 처리는 `messages.queue` 모드가 결정(§1.7).

**"lane 스케줄러"**: docs에 명시적으로 "lane scheduler"라는 용어는 없다. 대신 세션 단위 직렬화 + 에이전트 단위 병렬 한도 조합으로 기술된다. **미명시**: 내부 워크 큐 구현 방식, lane 분할 알고리즘.

### 1.7 `messages.queue` — 한 세션에 연속 메시지가 오면

reference.md §1652 기준 `messages.queue.mode` 7가지:

| mode | 동작 |
|---|---|
| `steer` | 실행 중 턴에 중간 지시로 주입 |
| `followup` | 실행 중 턴 완료 후 다음 턴으로 |
| `collect` | 일정 debounce 창 안의 메시지를 합쳐 한 턴으로 (기본값) |
| `steer-backlog` | `steer` + 대기 큐 유지 |
| `steer+backlog` | 동의어 |
| `queue` | 순수 FIFO |
| `interrupt` | 실행 중 턴 중단하고 새 것 시작 |

관련 필드:
- `debounceMs`: 기본 1000ms
- `cap`: 기본 20 (큐 상한)
- `drop`: `old | new | summarize` (cap 초과 시)
- `byChannel`: provider별 덮어쓰기

01의 "메시지 큐(동시 메시지 처리)"는 바로 이것. **`agents.defaults.maxConcurrent: 4`와 독립**이다. `maxConcurrent`는 서로 다른 세션 간 병렬성, `messages.queue`는 한 세션 내 연속 메시지 처리 정책.

### 1.8 ASCII 시퀀스 다이어그램 — inbound 1건의 생애

```
Slack (텔레그램/디스코드 등) 서버
        │ WebSocket event
        ▼
┌──────────────────────────────────────────────┐
│ [slack adapter]                              │
│   - 토큰 검증 세션 (부팅 시 완료)             │
│   - lastEvent 타임스탬프 갱신 (stale 방지)    │
│   - 원 payload → 정규화 envelope             │
└──────────────┬───────────────────────────────┘
               │ {channel:"slack", accountId, peer, teamId, text, ...}
               ▼
┌──────────────────────────────────────────────┐
│ [inbound debouncer]                          │
│   messages.inbound.debounceMs=2000           │
│   byChannel.slack=1500                       │
│   - 미디어/첨부/ control 명령 → 즉시 flush    │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│ [routing engine]                             │
│   bindings[] tier 1→8 스캔                   │
│   첫 매칭 entry의 agentId 결정                │
└──────────────┬───────────────────────────────┘
               │ agentId="a1"
               ▼
┌──────────────────────────────────────────────┐
│ [session resolver]                           │
│   session.dmScope="per-channel-peer"         │
│   sessionKey = agent:a1:slack:direct:<peer>  │
│   reset 정책 평가(daily+idle 중 먼저 만료)    │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│ [messages.queue]                             │
│   mode="collect", debounceMs=1000, cap=20    │
│   - 이미 이 세션에서 턴이 돌고 있으면 큐잉    │
│   - agents.defaults.maxConcurrent=4 체크      │
└──────────────┬───────────────────────────────┘
               │ 실행 허가
               ▼
┌──────────────────────────────────────────────┐
│ [agent turn loop]                            │
│   §3에서 상세                                 │
└──────────────┬───────────────────────────────┘
               │ 최종 텍스트 + 툴 결과
               ▼
┌──────────────────────────────────────────────┐
│ [slack adapter.sendMessage]                  │
│   - responsePrefix 적용                      │
│   - streaming 설정(off|partial|block|progress)│
│   - textChunkLimit(=4000) 분할                │
│   - ackReaction 제거(removeAckAfterReply)    │
└──────────────────────────────────────────────┘
```

### 1.9 참조

- `docs/gateway/configuration-reference.md` (특히 §2604-2608 health, §1443-1463 bindings, §919 maxConcurrent, §1652 queue)
- `docs/gateway/health.md`
- `docs/concepts/multi-agent.md` §Routing rules

---

## 2. 채널 어댑터 내부

### 2.1 공통 구조 — 모든 어댑터에 공통인 4가지 역할

docs는 각 채널 어댑터를 "provider"라고 부른다. reference.md의 `channels.*` 블록 + multi-agent.md §Platform examples를 정리하면, 어댑터의 공통 역할은 다음 4개다:

| 역할 | 설명 | docs에 나타나는 설정 근거 |
|---|---|---|
| **connect (login)** | 토큰/자격증명으로 장기 연결. WhatsApp은 QR 페어링, Slack은 bot token, Telegram은 `botToken`, Discord는 `token` | `channels.<provider>.accounts.<id>.token` / `botToken`, `openclaw channels login` |
| **pollForMessages (receive)** | 이벤트 수신. 대부분 WebSocket, 일부 polling (iMessage DB tail 등) | 어댑터별 구현 (미명시 — 구체적 메커니즘은 문서화 안 됨) |
| **sendMessage** | 아웃바운드. `actions.sendMessage: true/false`로 on/off, streaming 모드 지원 | `channels.<p>.actions.sendMessage`, `channels.<p>.streaming` |
| **setTyping / react** | 타이핑 인디케이터 혹은 ack 반응. Slack은 `typingReaction`(reaction emoji), Discord는 `typingIndicator` | `agents.defaults.typingMode` (never/instant/thinking/message), `channels.<p>.typingIndicator`, `messages.ackReaction` |

> **명시적 경고**: "connect / pollForMessages / sendMessage / setTyping"은 docs에 직접 쓰인 함수 이름이 아니다. 여기서는 **역할을 정리한 것**이고, 실제 메서드 시그니처는 소스코드 레벨(미명시).

### 2.2 channel 어댑터별 주요 config 필드

#### Slack
```json5
channels: {
  slack: {
    accounts: { default: { token: "xoxb-..." /* 또는 tokenFile */ } },
    actions: { reactions: true, stickers: true, polls: true, permissions: true, messages: true },
    typingReaction: "hourglass_flowing_sand", // reaction emoji 로 대체
    textChunkLimit: 4000,                      // 메시지 길이 분할 단위
    chunkMode: "length",                       // length | newline
    ephemeral: true,
    thread: { historyScope: "per-thread", inheritParent: false },
  },
}
```
- Slack은 네이티브 typing 인디케이터가 없어 **reaction 이모지로 대체**. reply 완료되면 자동 제거.
- `/focus`/`/unfocus`로 thread-bound 세션 기능(focus mode) 지원.

#### Telegram
```json5
channels: {
  telegram: {
    accounts: { default: { botToken: "123456:ABC...", dmPolicy: "pairing" } },
    defaultAccount: "default",
    streaming: "partial", // off|partial|block|progress
    linkPreview: true,
    actions: { reactions: true, sendMessage: true },
    reactionNotifications: "own", // off|own|all
    mediaMaxMb: 100,
    configWrites: true,
  },
}
```
- 스트리밍 프리뷰는 `sendMessage + editMessageText` 조합 (reference.md §210).
- `configWrites: false`로 Telegram 발 config 쓰기(슈퍼그룹 ID 마이그레이션, `/config set|unset`) 차단.

#### Discord
```json5
channels: {
  discord: {
    groupPolicy: "allowlist",
    accounts: {
      default: {
        token: "DISCORD_BOT_TOKEN",
        guilds: { "<guildId>": { channels: { "<channelId>": { allow: true, requireMention: false } } } },
      },
    },
    streaming: "off",
    chunkMode: "length",
    maxLinesPerMessage: 17,           // 2000자 이하여도 17줄 넘으면 분할
    threadBindings: { enabled: true, idleHours: 24, maxAgeHours: 0 },
    allowBots: false,                  // true|"mentions"|false
  },
}
```
- Message Content Intent 필요. 각 bot이 별도 account.
- `maxLinesPerMessage`(기본 17)가 길이 외 추가 스플릿 트리거.

#### WhatsApp
```json5
channels: {
  whatsapp: {
    dmPolicy: "allowlist",
    allowFrom: ["+1555...", "+1555..."],
    accounts: {
      personal: { /* authDir 기본: ~/.openclaw/credentials/whatsapp/personal */ },
      biz: {},
    },
  },
}
```
- QR 페어링. `openclaw channels login --channel whatsapp --account <id>`.
- DM 접근 통제는 **account 단위 글로벌**. agent별 아님(multi-agent.md §169).
- 한 번호로 여러 사람 DM 처리 시: `peer.kind: "direct"` + E.164 매칭으로 agent 분기. **DM collapse로 인해 진짜 격리는 agent를 사람 수만큼 만들어야 함**.

### 2.3 Stale 판정 → restart 로직 (상세)

§1.3의 key 3개가 연결되는 흐름:

```
health tick (매 channelHealthCheckMinutes=5분)
  ├─ for each (channel, accountId):
  │    │
  │    ├─ healthMonitor.enabled == false? → skip
  │    │
  │    ├─ account-level healthMonitor.enabled (있으면 override) == false? → skip
  │    │
  │    ├─ idleMinutes = now - lastEventTs
  │    │
  │    ├─ idleMinutes < channelStaleEventThresholdMinutes(=30)? → healthy, continue
  │    │
  │    ├─ rolling1hRestartCount >= channelMaxRestartsPerHour(=10)? 
  │    │     → log warning, **don't restart** (보호)
  │    │
  │    └─ else: restart adapter
  │         - disconnect
  │         - reconnect (token/QR 재확인)
  │         - lastEventTs 리셋
  │         - rolling1hRestartCount += 1
  └─ end
```

이것이 01에서 언급한 "C가 감시하는 채널 stale" 자동복구 메커니즘.

### 2.4 메시지 길이 / 레이트 리미트 처리

docs에 **명시된** 부분:
- Slack: `textChunkLimit: 4000` (Slack 메시지 4000자 제한), `chunkMode: length|newline`.
- Discord: 네이티브 2000자 + `maxLinesPerMessage: 17` (추가 split).
- Telegram: `streaming: partial` 모드가 편집 rate limit 회피 용도로 권장 ("partial" 기본 off인 이유: reference.md §182 "opt in explicitly to avoid preview-edit rate limits").
- WhatsApp/Telegram: `mediaMaxMb` (Telegram 100, WhatsApp 5).

**미명시**: 어댑터별 구체적 outbound rate limit(초당 몇 메시지 등), 재시도 백오프 상수는 docs에 숫자로 고정돼 있지 않음.

### 2.5 `openclaw agents bind` 실행 시 일어나는 일

CLI flow (reference.md bindings + multi-agent.md §Quick start):

1. `~/.openclaw/openclaw.json`의 `bindings[]`에 항목 추가/갱신.
2. `agents.list[]`에 해당 agent가 없으면 **요구**(명시적으로 먼저 `agents add`).
3. strict validation 통과 확인.
4. config hot-reload 경로 트리거. 라우팅 테이블이 재구성됨. 필요하면 `openclaw gateway restart` 안내.
5. 검증 커맨드: `openclaw agents list --bindings`.

**upgrade 규칙(multi-agent.md §192)**: 동일 agent에 대해 `accountId` 없는 기존 binding이 있고 나중에 명시적 `accountId` binding을 추가하면, **중복이 아니라 기존 channel-only binding이 account-scoped로 "업그레이드"** 된다. 이 동작 때문에 라우팅 테이블이 덮어써지는 순간이 있으니 reload 타이밍 주의.

**single-account top-level migration**(reference.md §646): `openclaw channels add`로 non-default account를 추가할 때, 기존 single-account top-level 값이 **`channels.<channel>.accounts.default`로 이동**된다. 기존 계정 binding은 그대로 유지.

### 2.6 참조

- `docs/gateway/configuration-reference.md` §Channels
- `docs/gateway/health.md`
- `docs/concepts/multi-agent.md` §Platform examples

---

## 3. 에이전트 런타임 + 턴 루프

### 3.1 세션 시작 시 워크스페이스 파일 주입

01에서 표로 정리한 파일들을 **주입 순서** 관점으로 다시 본다.

docs(특히 reference.md §agents.defaults.skipBootstrap, concepts/agent-workspace.md)에서 "bootstrap files"로 묶이는 7개는:

```
AGENTS.md, SOUL.md, TOOLS.md, IDENTITY.md, USER.md, HEARTBEAT.md, BOOTSTRAP.md
```

세션 부트스트랩 컨텍스트 조립 순서 (docs가 명시적으로 순서를 번호로 박아놓은 건 아니지만, 역할·우선순위를 종합하면 다음과 같이 해석된다 — **이 순서 자체는 일부 추정임. 명시적 순번 리스트는 미명시.**):

| 순서 | 항목 | 역할 | 미명시 여부 |
|---|---|---|---|
| 1 | **SOUL.md** | high-priority 페르소나 레이어 | 순번 미명시, 역할은 명시 |
| 2 | **AGENTS.md** | 운영 규칙/메모리 사용/레드라인 | 순번 미명시 |
| 3 | **USER.md** | 사용자 who/호칭 | 순번 미명시 |
| 4 | **IDENTITY.md** | 이름/이모지/아바타 | 순번 미명시 |
| 5 | **HEARTBEAT.md** | 주기 체크리스트 | `heartbeat.lightContext: true`면 **이것만** 남김 |
| 6 | **memory/YYYY-MM-DD.md** | 최근 일일 로그 | 순번·개수 미명시 |
| 7 | **MEMORY.md** | 큐레이션된 장기 기억 | **main 세션에만** 로드 (01 §1) |

관련 제한:
- `agents.defaults.bootstrapMaxChars: 20000` — 파일당 최대 주입 글자 수.
- `agents.defaults.bootstrapTotalMaxChars: 150000` — 전체 부트스트랩 총량 상한.
- `agents.defaults.bootstrapPromptTruncationWarning: "once"` — 잘렸을 때 모델에 경고 문장 주입(off|once|always).
- `agents.defaults.skipBootstrap: true` — 부트스트랩 파일 **자동 생성 차단**(주입 차단이 아님. 이미 있는 파일은 그대로 읽힘).

`/context list` 혹은 `/context detail`로 실제 주입된 내용을 확인 가능(session.md §287).

### 3.2 세션 키 + auth 로드 + 툴 권한 해석

세션 시작은 다음을 한 번에 결정:

1. **sessionKey 확정** — `session.dmScope` 규칙(01 §1 + session.md §Mapping transports)
   - `main`: `agent:<agentId>:main`
   - `per-peer`: `agent:<agentId>:direct:<peerId>`
   - `per-channel-peer`: `agent:<agentId>:<channel>:direct:<peerId>`
   - `per-account-channel-peer`: `agent:<agentId>:<channel>:<accountId>:direct:<peerId>`
   - 그룹: `agent:<agentId>:<channel>:group:<id>`
   - 스레드(Telegram 토픽 등): 위에 `:topic:<threadId>` 덧붙임

2. **reset 평가** — `session.reset.mode` (daily `atHour=4` + idle `idleMinutes`) 중 먼저 만료되는 쪽 승리. resetByType/resetByChannel 오버라이드.

3. **auth 로드** — `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` (multi-agent.md §21). agent별 격리. 공유하려면 파일 복사만.

4. **툴 권한 해석** (reference.md §Tools):
   - 순서: `tools.profile` (minimal/coding/messaging/full) → `tools.allow` → `tools.deny` → provider profile(`tools.byProvider`)
   - **deny가 이김**. allow 명시 시 allow-only 모드.
   - Per-agent override `agents.list[].tools`는 **더 제한**만 가능.
   - `tools.elevated`는 **글로벌, sender 기반**. per-agent 아님(multi-agent.md §548).

### 3.3 턴 루프 — 내부 순환

docs에는 `concepts/agent-loop.md`와 `concepts/delegate-architecture.md`가 따로 있지만 이 연구에서는 읽기 할당량상 열지 않았다. 대신 session.md + reference.md에서 명시된 것만 정리한다.

한 턴의 전형적 사이클:

```
[A] inbound 메시지 확정 (queue에서 fetch)
     │
     ▼
[B] 컨텍스트 조립
     - system prompt (SOUL, AGENTS, USER, IDENTITY, HEARTBEAT, memory, MEMORY)
     - 최근 transcript (세션 pruning 적용: "trims old tool results from in-memory context right before LLM calls" — session.md §179)
     - session.maintenance: JSONL은 그대로 유지 (rewrites X)
     │
     ▼
[C] LLM 호출 (provider/model 결정: agents.list[].model > defaults)
     - thinking level (off|low|high)
     - streaming: partial면 partial chunk도 어댑터 sendMessage 스트림 경로로
     │
     ▼
[D] 응답 파싱
     ├─ 텍스트만 → [G]로
     └─ tool_use 포함 → [E]
     │
     ▼
[E] permission gate
     - nonInteractivePermissions: "fail" | "deny" | "approve-all" 등
     - 세션에 TTY 없고 권한 프롬프트 필요하면: 기본 "fail" → 세션 크래시 (01 §6)
     - /approvals로 결정 시 approval mode가 request context + concrete operand 바인딩
     │
     ▼
[F] tool 실행
     - 성공: 결과를 tool_result로 컨텍스트에 추가
     - 실패: 오류 메시지 + (retry policy에 따라) 재시도 허용
     - no-progress 탐지: tools.detectors.{genericRepeat,knownPollNoProgress,pingPong}
       - warningThreshold / criticalThreshold / globalCircuitBreakerThreshold
       - 한계 넘으면 루프 강제 종료
     │
     ▼
[D]로 복귀 (LLM이 또 tool_use 낼 수 있음. 텍스트만 나오면 [G])

[G] 최종 텍스트 → 어댑터 sendMessage
     - responsePrefix 적용
     - chunking (textChunkLimit / maxLinesPerMessage)
     - 스트리밍 모드면 partial chunk들을 edit로 이어 붙임
     - removeAckAfterReply면 ack reaction 제거
     - session.sendPolicy로 배달 차단 가능
```

### 3.4 스트리밍 수신과 사용자 노출 타이밍

- `channels.<provider>.streaming`: `off | partial | block | progress`.
- Telegram: `partial` 시 `sendMessage` 후 `editMessageText`로 진행. Telegram API의 edit rate limit 고려해 **기본 off**.
- Discord: `progress`는 내부적으로 `partial`로 매핑됨 (reference.md §266).
- Slack: 스트리밍 시 typing 대신 reaction emoji로 진행 상태 표시.
- WhatsApp: streaming 관련 명시적 기본값은 **미명시**.

### 3.5 재시도 정책

명시된 것:
- Telegram: `docs/concepts/retry.md` 참조 (reference.md §211). **세부 값은 이 문서 범위 밖**.
- auth 만료 시: 채널 어댑터의 자격증명 재검증 루트. WhatsApp은 relink 플로우(health.md §25: 상태 코드 409–515 또는 `loggedOut` → `channels logout && channels login --verbose`).
- LLM rate limit / network 오류: **구체적 재시도 횟수·백오프는 미명시**. 단, tool 실행 단계의 no-progress 서킷 브레이커는 `tools` 설정에 있음.

### 3.6 동시 메시지 — `agents.defaults.maxConcurrent: 4`의 실제 의미

다시 짚는다:

- 값의 의미: **"max parallel agent runs across sessions (each session still serialized). Default: 1."**
- 즉 a1이 `maxConcurrent: 4`면:
  - Slack DM A, Telegram B, Discord C, WhatsApp D — **4개 다른 세션에서 동시에 턴 실행 가능**.
  - Slack DM A에 연속 메시지 2건 오면 **직렬**로 처리(두 번째는 대기). 대기 방식은 `messages.queue.mode`가 결정.
- 기본값이 **1**이라는 건, 대부분 사용자는 여러 채널 동시 수신 시에도 에이전트가 한 번에 하나씩 처리한다는 뜻. 고부하 시나리오면 명시적으로 올려야 함.

이건 서브 에이전트의 `subagents.maxConcurrent: 8`과는 별개 축이다. 서브 에이전트는 "부모 턴 안에서 spawn된 자식들"의 병렬 한도.

### 3.7 ASCII 상태도 — 세션 / 턴 / 에이전트 상태 전이

```
[에이전트 프로세스 상태]

   booted  ──(config valid + auth ok + channel up)──▶  ready
      │                                                   │
      │                                                   │ inbound
      │                                                   ▼
      │                                              session:resolve
      │                                                   │
      │                                       ┌──────────┴───────────┐
      │                                       │                       │
      │                              (new session 필요)        (기존 재사용)
      │                                       │                       │
      │                                       ▼                       ▼
      │                               bootstrap 주입         pruning 적용
      │                                       │                       │
      │                                       └──────────┬───────────┘
      │                                                  ▼
      │                                            turn:running
      │                                                  │
      │                                      ┌───────────┼───────────┐
      │                                      │           │           │
      │                                  tool_use     text only   error
      │                                      │           │           │
      │                                      ▼           ▼           ▼
      │                               permission    outbound    retry|abort
      │                                   gate        send          │
      │                                      │                      │
      │                                 ┌────┴────┐                 │
      │                                 │         │                 │
      │                             approved    denied              │
      │                                 │         │                 │
      │                                 ▼         ▼                 │
      │                             tool exec  tool_error           │
      │                                 │         │                 │
      │                                 └────┬────┘                 │
      │                                      ▼                      │
      │                                 turn:running ◀──────────────┘
      │                                      │ (text only)
      │                                      ▼
      │                                 turn:done
      │                                      │
      │                                 (queue 남은 것 → 다음 턴)
      │                                      │
      │                                      ▼
      │                                    ready
      │
   shutdown ◀──── /stop  |  reset 정책 만료  |  gateway restart
```

### 3.8 참조

- `docs/concepts/session.md`
- `docs/gateway/configuration-reference.md` §agents.defaults.*, §Tools
- `docs/concepts/multi-agent.md`

---

## 4. 미명시 항목 (추측 금지 → 필요하면 직접 실험해야 할 것들)

docs 범위 안에서 **확정되지 않은** 항목을 모아둔다. 이 문서는 **이 이상 가정하지 않는다**.

### 게이트웨이 / 부팅
- 부팅 단계 A~F의 **정확한 병렬/직렬 순서**가 docs에 순번 리스트로 박혀 있지 않음. (역할 기반으로 재구성).
- Config 파일 watcher의 **디바운스 시간**, 중복 reload 억제 로직.
- hot-apply vs restart-check 경로 분기의 **정확한 필드 맵** (어떤 필드 바꾸면 restart 필요한지 전수 리스트 없음 — "plugins config changes require restart"만 명시).
- `gateway.channelMaxRestartsPerHour`의 **rolling window 구현 세부**(정확히 어떤 타임스탬프를 기준으로 1시간을 롤링하는지).
- `openclaw doctor --fix`가 자동 수리하는 항목의 완전한 카탈로그.

### 채널 어댑터
- 어댑터의 **내부 함수 이름** (connect / pollForMessages / sendMessage / setTyping은 역할 기술이지 실제 API 이름 아님).
- 어댑터별 **outbound rate limit** 수치와 백오프 상수.
- WhatsApp `streaming` 기본값.
- iMessage adapter가 DB를 **polling하는 주기**.
- Discord/Slack의 bot reconnect 시 **자동 재전송/중복 방지** 로직.
- Stale 판정 시 restart가 실제로 **TCP 재연결**인지 **토큰 재검증 포함**인지.

### 에이전트 턴 루프
- 세션 시작 시 bootstrap 7개 파일의 **절대적 주입 순서**. (SOUL→AGENTS→USER→IDENTITY→HEARTBEAT→memory→MEMORY는 합리적 추정이나 순번 자체는 명시 없음.)
- 각 `memory/YYYY-MM-DD.md`의 **주입 개수 상한** (`bootstrapTotalMaxChars` 150000 이내라는 것만 명시).
- permission gate의 **프롬프트 타임아웃**.
- `nonInteractivePermissions: "fail"` 시 세션 크래시 후 **자동 재시도 여부**.
- LLM rate limit 재시도의 **기본 횟수/백오프**.
- `messages.queue.drop: "summarize"`의 요약 알고리즘 세부(LLM 호출인지 토큰 단순 자르기인지).
- `agents.defaults.maxConcurrent`와 `messages.queue.mode: "steer"`의 **교차 동작**(실행 중 턴에 steer 들어오고 병렬 슬롯도 비어있으면 어느 쪽이 이기는지).
- 스트리밍 "partial"에서 **chunk 병합 최소 간격**.

### 라우팅
- 같은 tier 안에서 "config order 첫 entry가 이긴다"의 **config order 정의**(파일 줄 번호 기준인지 파싱 후 순서인지 — 사실상 동일하나 명시 표현은 "first in config order").
- `bindings[]` 업그레이드 규칙이 적용되는 **정확한 트리거 조건** (CLI `agents bind`만인지, 수동 편집 + reload도인지).

### 기타
- `session.agentToAgent.maxPingPongTurns: 5`의 **ping-pong 정의**와 카운팅 기준.
- `parentForkMaxTokens: 100000` 초과 시 **잘리는 vs 새 세션**의 분기 기준.
- `tools.web`, `tools.byProvider` 세부(본 연구 범위 초과).

---

## 5. 01과의 관계 — 이 문서가 "추가로" 제공하는 것

01에서 이미 정리:
- bootstrap 파일 역할 / agentDir 구조 / 세션 키 폼 / dmScope 권장값
- 동시성 3단 + ACP와 서브의 분리
- `sessions_spawn` 동작 / 파일 기반 async 패턴 A~D
- config strict validation + hot reload의 존재
- 토큰 사다리 구현 지점

이 04b1이 **추가로** 제공:
1. **부팅 A~F 단계 분해** — config 로드부터 watcher 시작까지의 역할별 순서.
2. **핫리로드 2경로** — hot-apply vs restart-check, 실패 시 last-known-good.
3. **채널 헬스 모니터 3-key 동작 공식** — check interval × stale threshold × max restarts의 상호 작용.
4. **라우팅 tier 8단계** — `peer → parentPeer → guildId+roles → guildId → teamId → accountId → accountId:* → default`.
5. **`agents.defaults.maxConcurrent` 기본값 1의 정확한 의미** — "세션 간 병렬, 세션 내 직렬".
6. **`messages.queue.mode` 7종** — collect / steer / interrupt / ... 과 maxConcurrent와의 분리.
7. **채널 어댑터 공통 4역할** + provider별 주요 필드 차이.
8. **턴 루프 A~G 상세** — 컨텍스트 조립부터 outbound까지, permission gate와 no-progress 서킷브레이커 포함.
9. **ASCII 시퀀스 + 상태도 2종** — inbound 생애 + 세션/턴 상태 전이.
10. **미명시 항목 수거** — 실험 전에 추측 금지 목록.

---

## 출처 (본 연구에서 실제 읽은 4개)

1. 로컬 요약: `/home/nini/.claude/downloads/study/01_openclaw_core.md`
2. `docs/gateway/configuration-reference.md` (로컬 카피: `/home/nini/my-ai-agent/node_modules/openclaw/docs/gateway/configuration-reference.md`) — strict/reload, bindings, health keys, queue, maxConcurrent, 채널별 필드
3. `docs/concepts/multi-agent.md` — 라우팅 tier, agent isolation, platform 예시
4. `docs/concepts/session.md` — 세션 키 매핑, reset, dmScope, pruning, 유지보수

> **경고**: `docs/concepts/agent-loop.md`, `docs/concepts/delegate-architecture.md`, `docs/concepts/session-tool.md`, `docs/gateway/configuration.md` 원문은 이 연구에서 읽지 않았다. 이 3~4개에는 턴 루프의 더 세밀한 설명이 있을 수 있다(§3 미명시 항목 중 일부는 거기에 있을 가능성 높음).
