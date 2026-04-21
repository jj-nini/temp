# 11a — OpenClaw에 Codex / Claude Code / Gemini CLI를 ACP 클라이언트로 연결

> **작성일**: 2026-04-19
> **대상**: 한국어 파워유저 — OpenClaw를 "상위 오케스트레이터"로 두고, 외부 코딩 CLI(Codex / Claude Code / Gemini CLI)를 **ACP 런타임 백엔드**로 붙여 코딩 작업을 위임하는 구성
> **소스(검증됨)**:
> - `openclaw/docs` → `docs/tools/acp-agents.md` (직접 fetch 불가로 로컬 요약 경유)
> - 로컬 `/home/nini/.claude/downloads/study/04c_openclaw_config_usecases.md`
> - 로컬 `/home/nini/.claude/downloads/study/01_openclaw_core.md`
> **미검증**: Claude Code CLI / Codex CLI / Gemini CLI 각각의 "ACP mode" 전용 플래그·내부 RPC 메시지. WebFetch 권한 미허용 상태 — 해당 항목은 **"미명시"** 라고 명시하고 추측 금지.

---

## 0. TL;DR

- **ACP**(Agent Client Protocol)는 OpenClaw가 외부 코딩 전담 CLI(Codex / Claude Code / Gemini CLI 등)를 **stdio 기반 하네스**로 가둬두고, 세션 단위로 spawn / 관찰 / 종료하는 공식 프로토콜이다.
- OpenClaw 내부에서의 이름은 **acpx** 플러그인. `plugins.entries.acpx.config.*` 로 조정한다.
- 실운영 정답은 **`permissionMode: "approve-all"` + `nonInteractivePermissions: "deny"`** — 이 둘을 함께 두지 않으면 write/exec 권한 프롬프트에서 세션이 크래시한다.
- OpenClaw는 "상위 오케스트레이터"(B, A1~A3 등 내부 에이전트) + "코딩 전담 A4"(ACP 런타임으로 Claude Code / Codex 바인딩)로 분할하는 것이 깔끔하다.
- `bindings[].type: "acp"` 로 **대화를 persistent하게 외부 하네스에 못박을 수 있지만**, 그 대화 세션에서는 OpenClaw plugin tools 접근이 기본 막힌다 — 무턱대고 쓰지 마라.

---

## 1. ACP 개념 재정리 (MCP와 구분)

### 1.1 ACP ≠ MCP

| 구분 | MCP (Model Context Protocol) | ACP (Agent Client Protocol) |
|---|---|---|
| 누가 정의 | Anthropic | Anthropic (코딩 CLI 하네스 표준) |
| 역할 | 도구/리소스 제공자 — "LLM에게 툴을 노출" | 코딩 에이전트 하네스 — "외부 CLI를 자식 프로세스로 띄워 세션 단위 위임" |
| 방향 | LLM → (MCP 서버) → tool | OpenClaw → (ACP 클라이언트 = acpx) → 외부 CLI 프로세스 |
| 통신 | 주로 JSON-RPC(stdio/HTTP) | stdio 파이프 기반 (세부 메시지 스키마 **미명시** — 본 문서 범위 외) |
| OpenClaw 내 지점 | `plugins.entries.*` 중 MCP bridge들 | `plugins.entries.acpx` + `acp.*` 블록 |

> **01_core §1 경고**: 웨비나에서 말하는 "ACP"(에이전트 간 통신 일반)와 공식 ACP는 다른 개념이다. 공식 ACP는 **외부 코딩 하네스 표준** 하나만 가리킨다.

### 1.2 상위-하위 관계

```
┌────────────── OpenClaw Gateway (상위 오케스트레이터) ──────────────┐
│                                                                   │
│  B (메인)                                                         │
│   ├─ A1 (내부 서브, SOUL/AGENTS 주입)                              │
│   ├─ A2 (내부 서브)                                                │
│   ├─ A3 (내부 서브)                                                │
│   └─ A4 (독립 에이전트 + runtime: acp) ─── spawn ──▶ acpx plugin ─┐│
│                                                                  ││
└──────────────────────────────────────────────────────────────────┘│
                                                                    │
                                  ┌─ stdio pipe ──▶ Codex CLI       │
                                  ├─ stdio pipe ──▶ Claude Code CLI │
                                  └─ stdio pipe ──▶ Gemini CLI      │
```

- 상위 오케스트레이터: B + A1~A3 — OpenClaw 내장 런타임(`subagent`), SOUL/AGENTS/TOOLS 주입, memorySearch 접근.
- 코딩 전담 백엔드: A4 — 외부 CLI를 ACP 프로토콜로 래핑. 로컬 파일 쓰기/bash 실행이 일상 업무.

### 1.3 "`sessions_spawn`은 기본 내부, ACP는 옵션"

`sessions_spawn` 호출 시 `runtime` 파라미터 값:
- `"subagent"` (기본) — 내부 서브 에이전트
- `"acp"` — 외부 하네스

> 01_core §3: 기본은 subagent. runtime을 명시해야 ACP로 나간다.

---

## 2. 언제 ACP를 쓰나

### 2.1 ACP가 맞는 작업

- **리팩토링** — 다수 파일에 걸친 코드 이동/서명 변경. Claude Code의 대규모 edit 툴셋이 강함.
- **버그 픽스** — 실패하는 테스트 → 최소 변경으로 통과시키기. bash 실행 + 파일 패치 루프가 필요.
- **테스트 작성** — 기존 코드 읽고 pytest/jest 스타일 테스트 파일 생성.
- **PR 생성** — `git` / `gh` CLI를 자유롭게 호출하는 하네스가 있을 때.
- **장기 코딩 세션** — ttl 60~120분 동안 하나의 대화 맥락을 유지. `persistent` 모드 적합.
- **로컬 bash 실행** — OpenClaw의 sandboxed exec 정책이 불편할 때, 외부 CLI 자체 sandbox로 위임.

### 2.2 ACP를 쓰면 안 되는 작업

- **OpenClaw 고유 툴이 필수** — memory store/recall, vector search, Slack/Discord 송신 등. 기본으로는 acpx 세션이 plugin tool에 접근 못 함. `pluginToolsMcpBridge: true` 로 명시적으로 열어줘야 함.
- **짧고 빠른 질의응답** — ACP 세션 부팅 비용이 더 크다. 내부 subagent가 낫다.
- **에이전트-간 핑퐁** — ACP 세션 안에서는 `agentToAgent` 호출이 **제약**된다 (§9 참고).

### 2.3 Claude Code 특화 기능이 필요할 때

- `/init` 계열 저장소 부트스트랩
- 로컬 파일 편집/읽기 내장 툴셋
- bash 실행, 테스트 러너 자동 호출

> 이 기능이 필요하면 주저 없이 ACP. 내부 subagent는 exec 권한·sandbox 정책이 더 빡빡하다.

---

## 3. OpenClaw 측 설정 (`openclaw.json`)

### 3.1 `acp.*` 블록

```json5
{
  acp: {
    enabled: true,                          // feature gate, 기본 false
    dispatch: { enabled: true },            // /acp 커맨드 활성
    backend: "acpx",                        // plugin id, 기본값
    defaultAgent: "codex",                  // spawn 시 agentId 생략하면
    allowedAgents: ["codex", "claude", "gemini"],
    maxConcurrentSessions: 6,               // ACP 전용 상한, 기본 8

    stream: {
      coalesceIdleMs: 50,
      maxChunkChars: 1200,
      repeatSuppression: true,
      deliveryMode: "live",                 // "live" | "final_only"
      hiddenBoundarySeparator: "newline",   // "none"|"space"|"newline"|"paragraph"
      maxOutputChars: 50000,
      maxSessionUpdateChars: 500,
      tagVisibility: { /* <tagName>: bool */ },
    },

    runtime: {
      ttlMinutes: 60,                       // idle TTL, 기본 120
      installCommand: null,                 // 부트스트랩 install command
    },
  },
}
```

### 3.2 `plugins.entries.acpx.config.*` (하네스 동작 핵심)

```json5
{
  plugins: {
    enabled: true,
    entries: {
      acpx: {
        enabled: true,
        config: {
          // command: (절대/상대/커맨드이름 모두 OK, 기본 plugin-local pinned)
          // expectedVersion: "any",        // extension pin 끄기
          pluginToolsMcpBridge: false,      // 기본 false. true면 ACP 세션이 OpenClaw plugin tools 호출 가능
          timeoutSeconds: 180,              // embedded turn timeout. Gemini CLI 등 느린 하네스 대비 넉넉히
          permissionMode: "approve-all",    // "approve-all" | "approve-reads" | "deny-all"
          nonInteractivePermissions: "deny",// "fail" | "deny"
        },
      },
    },
  },
}
```

필드 뜻 정리:

| 필드 | 값 | 비고 |
|---|---|---|
| `command` | 파일 경로 or 커맨드명 | 기본: plugin-local pinned binary |
| `expectedVersion` | 버전 문자열 or `"any"` | pin 끄려면 `"any"` |
| `pluginToolsMcpBridge` | bool | **기본 false** — 켜면 ACP 세션에서 OpenClaw memory 등 plugin tools 호출 가능 |
| `timeoutSeconds` | 정수 | 기본 120. Gemini CLI는 180+ 권장 |
| `permissionMode` | enum | 기본 `approve-reads`. 자동화면 `approve-all` |
| `nonInteractivePermissions` | enum | 기본 `fail`. 자동화면 **반드시 `deny`** |

> `permissionMode` 와 `nonInteractivePermissions` 는 **acpx 하네스 레벨** 값이다. OpenClaw exec approval / CLI backend vendor bypass 와는 다른 축 — 헷갈리지 말 것.

### 3.3 `bindings[].type: "acp"` (대화-고정 바인딩)

```json5
{
  bindings: [
    {
      type: "acp",                          // "route" | "acp"
      agentId: "codex",
      match: {
        channel: "discord",
        accountId: "default",
        peer: { kind: "channel", id: "222222222222222222" },
      },
      acp: {
        mode: "persistent",                 // "persistent" | "oneshot"
        label: "codex-main",
        cwd: "/home/nini/Projects/main-repo",
        backend: "acpx",
      },
    },
  ],
}
```

- `mode: "persistent"` — 해당 대화(채널/스레드/토픽)가 살아있는 동안 ACP 세션을 재사용. ttl 경과 전까지 유지.
- `mode: "oneshot"` — 매 턴마다 새 ACP 세션 기동. 짧은 작업에만.

> ACP 바인딩은 **대화-ID 기반**으로 정확히 해결된다 — route 순서(peer → guildId → teamId → accountId…) 해결 순서를 쓰지 않는다.

### 3.4 에이전트 기본 런타임을 ACP로 고정

```json5
{
  agents: {
    list: [
      {
        id: "a4_coding",
        workspace: "~/.openclaw/workspace-a4",
        runtime: {
          type: "acp",
          acp: {
            agent: "codex",                 // 어떤 하네스 id
            backend: "acpx",
            mode: "persistent",
            cwd: "/home/nini/Projects/main-repo",
          },
        },
        // ... skills / identity 등
      },
    ],
  },
}
```

### 3.5 완성형 샘플 (A4 = Claude Code ACP)

```json5
{
  acp: {
    enabled: true,
    dispatch: { enabled: true },
    backend: "acpx",
    defaultAgent: "claude",
    allowedAgents: ["claude", "codex", "gemini"],
    maxConcurrentSessions: 4,
    stream: { deliveryMode: "live", maxChunkChars: 1200 },
    runtime: { ttlMinutes: 90 },
  },

  plugins: {
    enabled: true,
    entries: {
      acpx: {
        enabled: true,
        config: {
          timeoutSeconds: 180,
          permissionMode: "approve-all",
          nonInteractivePermissions: "deny",
          pluginToolsMcpBridge: false,
        },
      },
    },
  },

  agents: {
    defaults: { /* 생략 */ },
    list: [
      { id: "b_main", /* ... */ },
      { id: "a1_ops", /* ... */ },
      { id: "a2_research", /* ... */ },
      { id: "a3_writing", /* ... */ },
      {
        id: "a4_coding",
        workspace: "~/.openclaw/workspace-a4",
        runtime: {
          type: "acp",
          acp: {
            agent: "claude",
            backend: "acpx",
            mode: "persistent",
            cwd: "/home/nini/Projects/main-repo",
          },
        },
        subagents: { allowAgents: [] },     // A4가 자식 안 만듦
      },
    ],
  },

  channels: {
    discord: {
      threadBindings: {
        enabled: true,
        idleHours: 24,
        maxAgeHours: 0,
        spawnAcpSessions: true,             // 스레드 자동 ACP spawn
      },
    },
  },

  bindings: [
    {
      type: "acp",
      agentId: "a4_coding",
      match: {
        channel: "discord",
        peer: { kind: "channel", id: "111111111111111111" },
      },
      acp: { mode: "persistent", label: "a4-main",
             cwd: "/home/nini/Projects/main-repo" },
    },
    // route 바인딩은 type: "route" 명시해두면 디버깅 편함
  ],
}
```

---

## 4. Claude Code를 ACP 클라이언트로

### 4.1 acpx 내장 하네스 id

`acp.allowedAgents` 로 허용 가능한 acpx 내장 하네스 id (문서 원문):
`claude, codex, copilot, cursor, droid, gemini, iflow, kilocode, kimi, kiro, openclaw, opencode, pi, qwen`

즉 Claude Code는 `claude` 식별자로 붙는다.

### 4.2 연결 절차 (확인된 부분만)

1. Claude Code CLI 설치 — **공식 설치 방법은 Anthropic 배포 채널 경유**. 정확한 설치 커맨드·pin 버전은 OpenClaw 문서에 **미명시** (본 문서 범위 외).
2. `openclaw.json` 의 `acp.allowedAgents` 에 `"claude"` 포함.
3. `plugins.entries.acpx.config.permissionMode = "approve-all"`, `nonInteractivePermissions = "deny"`.
4. 에이전트 `runtime.acp.agent = "claude"` 로 지정 or `acp.defaultAgent = "claude"` 전역 설정.
5. `sessions_spawn({runtime: "acp", agentId: "a4_coding", task: "..."})` 로 기동.

### 4.3 인증·세션 핸드오버

- Claude Code 자체 인증 토큰/키링은 Claude Code CLI 쪽이 관리 — OpenClaw가 대신 하지 않음.
- acpx는 stdio 파이프 기반으로 세션을 가둬두므로, 인증은 Claude Code의 호스트 사용자 계정 자격증명(설치 시 로그인 세션)을 상속한다. (정확한 세션 전달 RPC 메시지는 **미명시**.)

### 4.4 샘플 명령 (OpenClaw 관점)

```bash
# OpenClaw CLI로 ACP 세션 spawn
openclaw sessions spawn \
  --agent a4_coding \
  --runtime acp \
  --task "src/auth/*.ts 리팩토링: callback → async/await"

# 활성 ACP 세션 목록
openclaw sessions list --runtime acp

# 세션 강제 종료
openclaw sessions close <sessionKey>
```

Claude Code CLI를 **수동으로** acpx 없이 직접 기동하는 방법(있다면)은 OpenClaw 문서 기준으로 **미명시** — 본 문서에서는 "acpx 플러그인 경유"만 다룬다.

---

## 5. Codex CLI (OpenAI) 연결

### 5.1 설치·설정

- Codex CLI 설치·로그인: **OpenAI 배포 채널 경유**. 정확한 버전·플래그는 OpenClaw 문서에 **미명시**.
- acpx 내장 id: `codex`.

### 5.2 OpenClaw 쪽 설정

```json5
{
  acp: {
    enabled: true,
    defaultAgent: "codex",
    allowedAgents: ["codex"],
  },
  agents: {
    list: [
      {
        id: "a4_coding",
        runtime: {
          type: "acp",
          acp: { agent: "codex", backend: "acpx", mode: "persistent",
                 cwd: "/home/nini/Projects/main-repo" },
        },
      },
    ],
  },
}
```

### 5.3 샘플 명령

```bash
openclaw sessions spawn \
  --agent a4_coding \
  --runtime acp \
  --task "failing test tests/auth.test.ts 디버그 후 최소 수정 patch"
```

Codex CLI 자체의 비대화형 모드 플래그는 **미명시** (acpx 내부에서 관리).

### 5.4 `cliBackends` 와의 차이

> 주의: `agents.defaults.cliBackends.*` 는 **텍스트-only 폴백 CLI**용 블록이다 (예시로 "Codex CLI" 가 언급됨: `command/args/output/modelArg/sessionArg/sessionMode/systemPromptArg/imageArg/imageMode` 필드).
>
> 이는 ACP 하네스가 아니다. 폴백 경로(주 provider 다운 시)용. ACP와 혼동 금지.

---

## 6. Gemini CLI 연결

### 6.1 설치·설정

- Gemini CLI 설치·인증: **Google 배포 채널 경유**. 정확한 버전·플래그는 OpenClaw 문서에 **미명시**.
- acpx 내장 id: `gemini`.

### 6.2 특이사항

- **Gemini CLI는 상대적으로 느리다** — `plugins.entries.acpx.config.timeoutSeconds` 를 기본 120에서 **180 이상**으로 늘리는 것이 docs 권고.

### 6.3 샘플 명령

```bash
openclaw sessions spawn \
  --agent a4_coding_gemini \
  --runtime acp \
  --task "docs/*.md 전체 lint 후 개선 diff 출력"
```

---

## 7. 세션 라이프사이클

### 7.1 Spawn → 기동 → 관찰 → 종료

```
1. OpenClaw 쪽에서 sessions_spawn({runtime: "acp", agentId: "a4_coding", task: "..."})
       │
       ▼
2. acpx 플러그인이 새 자식 프로세스 fork
       - command = plugins.entries.acpx.config.command (기본 pinned)
       - env = OPENCLAW_SHELL="acp" 주입 (child 컨텍스트 마커)
       - cwd = agents.list[].runtime.acp.cwd (or binding.acp.cwd)
       │
       ▼
3. stdio 파이프 연결 — OpenClaw가 턴별 프롬프트/응답 교환
       - stream.deliveryMode: "live" 이면 chunk 단위 relay
       - stream.coalesceIdleMs (50ms) 로 flapping 방지
       │
       ▼
4. 외부 CLI가 작업 수행 — 로컬 파일 수정, bash 실행 등
       - permissionMode 에 따라 OpenClaw가 허용/거부 응답
       - nonInteractivePermissions = "deny" 면 프롬프트 대신 즉시 거부 반환
       │
       ▼
5. 완료 announce — A4가 결과 요약 메시지를 B/상위로 송신
       (ACP 자체는 sync, announce 는 OpenClaw가 wrap)
       │
       ▼
6a. idle 유지 (mode: "persistent") — ttlMinutes 카운트다운
       → ttl 도달 시 auto close, 자식 프로세스 reap
6b. oneshot 이면 즉시 close
```

### 7.2 즉시 반환 원칙

- `sessions_spawn` 은 **fire-and-forget** (01_core §3). `accepted / runId / childSessionKey` 만 돌려주고 블로킹 안 함.
- ACP 세션의 결과는 **announce step** 또는 `sessions_yield` 로 상위에 전달.
- 폴링 루프 금지 (docs 명시).

### 7.3 동시 실행 상한

| 변수 | 기본 | 의미 |
|---|---|---|
| `acp.maxConcurrentSessions` | 8 | ACP 세션 전체 상한 |
| `agents.defaults.subagents.maxConcurrent` | 8 | 내부 subagent 상한 (ACP와 별개) |
| `agents.defaults.maxConcurrent` | 4 | 한 에이전트가 동시에 돌릴 수 있는 세션 |

> 01_core §3 충돌 주의: `maxConcurrentSessions` 와 `subagents.maxConcurrent` 는 **별도 축**이다. 둘 다 설정 필요.

---

## 8. Permission Mode 3가지

### 8.1 값 매트릭스

| `permissionMode` | 동작 | 프롬프트 필요? | 자동화 적합성 |
|---|---|---|---|
| `approve-reads` | 읽기 허용, write/exec 만 프롬프트 | 일부 Yes | **애매** — TTY 없으면 hang |
| `approve-all` | 모든 권한 자동 승인 | No | **최적** (자동화) |
| `deny-all` | 모든 쓰기/exec 거부 | No | 읽기 전용 사용처 |

docs 기본값은 **`approve-reads`**.

### 8.2 `nonInteractivePermissions`

| 값 | 동작 |
|---|---|
| `fail` | 권한 프롬프트 떴는데 TTY 없으면 **세션 크래시** (기본값) |
| `deny` | 프롬프트 대신 즉시 거부 응답 |

### 8.3 비상호작용 환경 권장 조합

| 환경 | `permissionMode` | `nonInteractivePermissions` | 비고 |
|---|---|---|---|
| 자동화 (daemon, cron, chat bot) | `approve-all` | `deny` | **docs 원문 경고 그대로**. 둘 다 필요 |
| 대화형 (TTY 있음, 수동 실행) | `approve-reads` | `fail` | 기본값 유지 가능 |
| 감사·관찰용 (읽기만) | `deny-all` | `deny` | 변경 차단 |

> 04c §4.4 해설 재확인: **`approve-all` + `deny` 조합이 없으면** write/exec 권한 프롬프트가 뜨는 순간 ACP 세션이 크래시한다. 반드시 둘 다.

---

## 9. ACP 세션의 한계 (docs 기준)

### 9.1 OpenClaw 자체 툴 접근 제한

- ACP 세션은 기본적으로 **OpenClaw plugin tools(memory store/recall, vector search 등) 접근 불가**.
- 필요하면 `plugins.entries.acpx.config.pluginToolsMcpBridge: true` 로 명시적으로 열어야 함.
- 이 브리지는 "ACPX 세션이 OpenClaw plugin tools를 MCP처럼 호출" 하는 경로 (04c §2.3 원문).

### 9.2 세션 간 메모리 공유 약함

- ACP 세션끼리는 기본 분리. 메모리 collection을 공유하려면:
  - `agents.list[].memorySearch.qmd.extraCollections` 에 cross-agent collection 명시.
- 01_core §6 함정: 기본은 분리되어 있다.

### 9.3 `bindings[].type: "acp"` 의 부작용

> 01_core §3 경고: **ACP 바인딩을 걸면 그 대화의 OpenClaw 툴 접근이 막힌다.**
>
> 웨비나식 "한 몸 바인딩"(A1 같은 패턴)이 정확히 `bindings[].type="acp"` + `mode: "persistent"` 와 같은지, 그 때 OpenClaw 툴 접근 불가 사이드이펙트가 동일한지는 **테스트 필요**(01_core §7 "불명확" 섹션).

### 9.4 에이전트-간 호출 제약

- `type: "acp"` 바인딩 하에서는 `agentToAgent` 호출이 제약됨.
- 상위 오케스트레이터(B)가 A4(ACP)를 부르는 **단방향** 패턴이 안전. A4 → 다른 에이전트 호출은 피하라.

### 9.5 SOUL/AGENTS/TOOLS 주입

- 내부 subagent는 SOUL.md 주입이 케이스별로 제한된다 (01_core §9).
- ACP 세션은 외부 CLI의 자체 부트스트랩(예: Claude Code는 `/init` 으로 `CLAUDE.md` 읽기)에 의존. OpenClaw SOUL이 자동 주입되지는 않음 — 필요하면 `cwd` 에 해당 파일을 미리 배치.

---

## 10. 실전 패턴

### 10.1 A4 = 코딩 전담 독립 에이전트 + ACP

```
[B (Slack 메인)]
     │ sessions_spawn({agentId: "a4_coding", runtime: "acp", task: "..."})
     ▼
[A4 (독립 에이전트, runtime: acp, agent: claude)]
     │ acpx fork
     ▼
[Claude Code CLI] — 저장소 clone/edit
     │
     │ bash: gh pr create ...
     ▼
[GitHub PR 생성 완료]
     │
     │ announce → B
     ▼
[shared/output/a4-2026-04-19.md 요약 저장]
```

### 10.2 공유 파일시스템 규약

- `~/.openclaw/shared/output/a4-<YYYY-MM-DD>.md` — A4의 작업 로그/요약.
- 상위 에이전트가 이 파일을 읽어 후속 분석/공지.
- ACP 세션 안에서는 파일 접근이 자연스럽다 (로컬 파일 편집 = 외부 CLI 장점).

### 10.3 B → A4 위임 flow 예시 (의사 JSON)

```json
// B의 tool call
{
  "tool": "sessions_spawn",
  "args": {
    "agentId": "a4_coding",
    "runtime": "acp",
    "task": "repo foo: auth 모듈 async 리팩토링 후 PR 생성",
    "cleanup": "keep",
    "sandbox": "inherit"
  }
}
// 즉시 반환:
{ "accepted": true, "runId": "...", "childSessionKey": "..." }
```

### 10.4 thread 바인딩 자동화

- Discord/Telegram 에서 새 스레드 생성 시 자동 ACP 세션 붙이기:
  ```json5
  channels: {
    discord: { threadBindings: { enabled: true, spawnAcpSessions: true } },
  }
  ```
- `spawnAcpSessions: true` 없이는 thread spawn이 일어나지 않음.

---

## 11. 디버깅

### 11.1 로그 위치

- OpenClaw session store: `~/.openclaw/agents/{agentId}/sessions/sessions.json` (04c §2.4)
- ACP child 프로세스는 `OPENCLAW_SHELL=acp` 환경 변수로 식별 가능 (04c env var 표 원문).
- acpx 플러그인 자체 로그 경로는 docs에 **미명시** — 본 문서 범위 외.

### 11.2 stdin/stdout 파이프 hang

가장 흔한 hang 원인:
1. **`nonInteractivePermissions: "fail"` (기본)** 인데 CLI가 권한 프롬프트를 띄움 → 크래시 아니면 무한 대기. → `deny` 로 바꾸기.
2. **`timeoutSeconds` 너무 짧음** — Gemini CLI 등이 180s를 자주 넘김. → 240~300s로 상향.
3. **`coalesceIdleMs` 너무 김** — delivery 지연으로 hang처럼 보임. 기본 50ms 유지.

### 11.3 non-zero exit 대응

- ACP 세션 crash 시 OpenClaw는 해당 `childSessionKey` 를 failed 상태로 기록.
- 상위 에이전트는 announce 실패로 감지. 재시도 로직은 에이전트 로직에서 구현.
- 직접 재현: `openclaw sessions spawn ... --runtime acp` 수동 기동 후 로그 확인.

### 11.4 체크리스트

- [ ] `acp.enabled: true` 맞나?
- [ ] `plugins.entries.acpx.enabled: true` 맞나?
- [ ] `permissionMode`, `nonInteractivePermissions` 조합이 자동화 기준(`approve-all` + `deny`)인가?
- [ ] `allowedAgents` 에 원하는 하네스 id 포함됐나?
- [ ] `cwd` 경로가 실존하고 대상 저장소인가?
- [ ] `ttlMinutes` 가 너무 짧아 세션이 일찍 죽는 건 아닌가?
- [ ] `maxConcurrentSessions` 상한에 걸린 건 아닌가?
- [ ] thread 바인딩 쓸 거면 `spawnAcpSessions: true` 켰나?

---

## 12. ARCHITECTURE와 매핑

### 12.1 역할 분담

| 역할 | 구현 | 런타임 |
|---|---|---|
| B (메인 오케스트레이터) | 내부 에이전트 | subagent (내장) |
| A1 (운영/스케줄) | 내부 에이전트 or 독립 에이전트 | subagent |
| A2 (리서치) | 내부 에이전트 | subagent |
| A3 (글쓰기) | 내부 에이전트 | subagent |
| **A4 (코딩 전문)** | **독립 에이전트** | **ACP (acpx + Claude Code / Codex)** |

### 12.2 A4를 ACP로 두는 이유

- 파일 편집·bash·git/gh CLI 같은 "코딩 일상 업무"는 외부 CLI가 월등.
- OpenClaw 내부 subagent로 같은 일을 시키려면 sandbox 정책·exec 권한을 풀어줘야 함 — 보안 표면이 넓어진다.
- ACP로 가두면 **하네스 프로세스 단위 격리** + **ttl 기반 자동 정리**가 공짜.

### 12.3 B, A1~A3는 내부 유지

- B/A1/A3는 대화 중심 + memory / vector / notification tool 접근이 빈번 → plugin tool 직접 호출 가능한 내부 런타임이 유리.
- ACP 세션은 plugin tool 기본 차단 — 이 에이전트들을 ACP로 돌리면 무슨 기능을 없애는 꼴.

### 12.4 설정 상 분기점

```json5
{
  agents: {
    list: [
      { id: "b_main",    /* subagent 기본 */ },
      { id: "a1_ops",    /* subagent */ },
      { id: "a2_research", /* subagent */ },
      { id: "a3_writing",  /* subagent */ },
      { id: "a4_coding",
        runtime: { type: "acp", acp: { agent: "claude", backend: "acpx", mode: "persistent",
                                       cwd: "/home/nini/Projects/main-repo" } } },
    ],
  },
}
```

---

## 13. 미명시·추측 금지 목록

본 문서 작성 시 확실히 확인 안 된 항목 — **절대 상상으로 채우지 말 것**:

- Claude Code CLI / Codex CLI / Gemini CLI 각각의 **"ACP mode 진입 플래그"** (있다면 무엇인지). acpx 플러그인 내부에서 관리되며 OpenClaw 문서가 외부 CLI 고유 플래그를 나열하지 않음.
- 각 CLI의 **설치 커맨드·배포 URL** (벤더 공식 채널 경유).
- Claude Code CLI README에 기록된 ACP 지원 세부 RPC 메시지 스키마 (WebFetch 권한 거부로 직접 확인 불가).
- acpx 자체 로그 파일 위치.
- `acp.runtime.installCommand` 의 디폴트 값·실제 실행 타이밍.
- `acp.stream.tagVisibility.<tagName>` 에서 유효한 `<tagName>` 목록.
- `mode: "persistent"` vs `mode: "oneshot"` 바인딩 전환 시 기존 세션의 처리(유지/폐기) 디테일.

---

## 14. 한 장 요약

- OpenClaw ACP = **외부 코딩 CLI를 acpx 플러그인으로 래핑해 세션 단위로 위임**.
- 건들 블록 세 개: `acp.*`, `plugins.entries.acpx.config.*`, `bindings[].type: "acp"` (+ 에이전트 `runtime.acp.*`).
- 자동화 정답: `permissionMode: "approve-all"` + `nonInteractivePermissions: "deny"` + `timeoutSeconds: 180+` + `ttlMinutes: 60~120`.
- A4를 독립 에이전트 + ACP 런타임으로 두고, B/A1~A3는 내부 subagent 유지 — 가장 깔끔한 토폴로지.
- 함정: plugin tools 차단(bridge로 명시 해제), 세션 간 메모리 분리(extraCollections), 바인딩 시 툴 접근 제한, 기본 `fail` 모드의 크래시.

끝.
