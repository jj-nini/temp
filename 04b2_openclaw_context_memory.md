# 04b2. OpenClaw Context / Memory / 위임 아키텍처 — 심화

> 목적: 01_openclaw_core.md 에서 "그런 게 있다"까지만 다룬 컨텍스트·메모리·위임·JSONL 계층을 한 단계 더 파고든다.
> 기준: `openclaw/docs` (공식) + 04c(검증된 키 목록) + 01_core 요약. **추측 금지, 미명시는 끝에 모아둠.**
> 전제: 01_core 읽었다고 가정 (중복 최소화).

---

## ⚠️ 이 문서의 스코프

01_core 에서 이미 다룬 항목은 **다시 쓰지 않는다**:
- 독립 vs 서브 에이전트, 워크스페이스 파일 구조(SOUL/AGENTS/USER…), Daily reset, DM scope
- `sessions_spawn` 파라미터, 동시성 3단, ACP 바인딩 경고, 파일 기반 통신 4패턴

대신 이 문서는 **런타임에 컨텍스트가 어떻게 깎이고/캐시되고/저장되고/요약되는지**, **서브 lane vs ACP lane이 왜 분리돼 있는지**, **JSONL에 실제로 뭐가 쌓이는지**만 본다.

---

## 1. 컨텍스트 엔진 — cache-ttl pruning, /compact, 이미지 압축

### 1.1 `agents.defaults.contextPruning.mode: "cache-ttl"` 의 의미

**정확한 정의** (04c §2.1.4, docs/concepts/session-pruning 기반):

- Anthropic의 prompt caching은 **cache_control 블록** 단위로 hit 판정. 블록 내용이 이전과 **바이트 단위로 동일**해야 한다. 한 메시지만 바뀌어도 그 뒤가 전부 cache miss → 재입력 토큰 과금.
- `cache-ttl` 모드는 **히스토리 앞쪽을 손대지 않고**, 중간의 비활성 tool_use/tool_result 같은 **큰 블록을 softTrim 또는 hardClear로 치환**해 **다음 cache breakpoint까지의 거리**를 줄인다. 즉 "cache 재기록 비용"을 낮추는 게 목적이지, 토큰 창을 직접 줄이는 게 아니다.
- **in-memory only** — 디스크의 JSONL 트랜스크립트는 **절대 건드리지 않는다**. 복원·리플레이는 JSONL 기준.
- 이미지 블록은 **트림/클리어 금지**. vision 입력을 다시 업로드하는 게 텍스트 재입력보다 비싸기 때문.

관련 하위 키:

| 키 | 기본값/동작 |
|---|---|
| `mode` | `"off" \| "cache-ttl"`. Anthropic OAuth/token/API-key 는 **자동 ON**, 타 provider는 명시 필요 |
| `ttl` | 다음 프루닝까지 대기 시간. duration string (`1h`, `5m`). unit 기본 minutes |
| `keepLastAssistants` | 최근 보존할 어시스턴트 메시지 수. 기본 3 |
| `softTrimRatio` | softTrim 발동 비율 (임계) |
| `hardClearRatio` | hardClear 발동 비율 (더 공격적) |
| `minPrunableToolChars` | 이 크기 이하인 tool 블록은 건드리지 않음 |
| `softTrim.maxChars` / `headChars` / `tailChars` | 앞/뒤 일부만 남기고 `…` 삽입 |
| `hardClear.enabled` / `placeholder` | 블록을 placeholder 문자열로 통째 치환 |
| `tools.deny: string[]` | 프루닝 대상에서 제외할 도구명 |

### 1.2 `/compact` 슬래시 내부 동작

`/compact` 는 `cache-ttl` 과 **다른 레이어**다.

- `agents.defaults.compaction` 블록 설정 기반. `mode: "default" \| "safeguard"`.
- `safeguard` = 히스토리를 **청크 단위로 나눠 요약**. 긴 세션에서 단일 요약이 컨텍스트 창을 넘는 경우 대응.
- `provider` 지정 시 강제로 `safeguard` 모드.
- `identifierPolicy: "strict" \| "off" \| "custom"` — strict 는 "ID·UUID·경로 등 식별자는 **그대로 보존**" 지침을 built-in 프롬프트에 prepend. custom 은 `identifierInstructions` 로 사용자 지침.
- `postCompactionSections` — 요약 직후 AGENTS.md 어느 섹션을 **재주입**할지. 기본 `["Session Startup", "Red Lines"]`. `[]` 로 재주입 완전 끄기.
- `reserveTokensFloor` (24000) — 요약 후 남겨둘 최소 토큰 공간.
- `timeoutSeconds` (900) — 요약 호출 자체의 타임아웃.
- `model` — 요약 전용 모델 override. 보통 요약은 싼 모델로.
- `notifyUser` (false) — 시작 시 사용자에게 "요약 시작합니다" 알림 여부.
- `memoryFlush.{enabled, softThresholdTokens, systemPrompt, prompt}` — auto-compaction **직전**에 silent "지금까지 중요한 거 메모리에 저장해라" 턴을 한 번 돌림. 여기서 QMD 에 기록하도록 유도.

**무엇을 압축하고 무엇을 버리나**:
- 오래된 user/assistant 메시지 → 요약 블록 한 덩어리로 치환.
- 식별자(경로, ID)는 strict 모드면 그대로 유지.
- AGENTS.md 재주입 섹션은 **요약 뒤에 다시 prepend** (페르소나·레드라인 날아가지 않게).
- 대용량 tool_result 는 `cache-ttl` 쪽에서 먼저 trim 되어 있을 수 있음 → `/compact` 는 그 위에서 다시 한 번.

**발동 트리거**:
- 수동: `/compact` 슬래시.
- 자동: `memoryFlush.softThresholdTokens` 초과 시 auto-compaction 파이프라인 (memoryFlush → compaction).
- `postCompactionMaxChars` (`agents.defaults.contextLimits.postCompactionMaxChars`, 1800) — 요약 결과 상한.

### 1.3 `imageMaxDimensionPx` 효과

- 위치: `agents.defaults.imageMaxDimensionPx`. 기본 **1200**.
- 동작: 이미지 입력 **최장변(longest side)** 이 이 px를 넘으면 리사이즈 후 모델에 전달.
- 비용 영향: Anthropic vision 토큰은 픽셀 면적에 비례 → 1200 → 800 이면 면적은 약 44%, 토큰도 비슷하게 감소.
- 01_core §6 "토큰 사다리"의 가장 큰 knob 중 하나. 04c 유즈케이스 3·4 샘플에서 800/900으로 내리는 예.
- 단점: OCR·세밀한 UI 스크린샷 읽기에는 디테일 손실.

### 1.4 프롬프트 캐시 hit 조건 + OAuth profile 자동 ON

**프롬프트 캐시는 Anthropic 기능**이고 OpenClaw는 "캐시 친화적으로 블록을 정렬" 하는 역할만 한다.

Hit 조건 (Anthropic SDK 계층):
1. 해당 request 에 `cache_control: {type: "ephemeral"}` 블록이 있음.
2. 해당 블록의 **바이트 내용**이 직전 요청과 동일.
3. 5분(기본 ephemeral) 또는 1시간(1h extended) 이내.
4. 동일 provider + 동일 model + 동일 tenant.

OpenClaw에서:
- **Anthropic OAuth 또는 API-key profile 이면 `contextPruning.mode: "cache-ttl"` 이 자동 ON**. 명시적으로 `"off"` 주지 않으면 OpenClaw가 덮어쓰지 않는다 (04c §4.1 주석: `// Anthropic은 cache-ttl 프루닝 기본 ON (docs/concepts/session-pruning) — 명시 생략`).
- 타 provider (OpenAI, Gemini, Groq …) 는 `mode: "off"` 가 기본 → `cache-ttl` 이 의미 없음 (해당 provider가 prompt caching을 지원 안 하거나 다른 방식).
- 01_core §6: "프롬프트 캐시: Anthropic OAuth profile 이면 자동."

### 1.5 캐시·압축·프루닝이 언제 발동되나 (threshold 계층)

**발동 순서** (토큰 사용량 기준, 낮음 → 높음):

1. **매 요청마다**: `cache-ttl` pruning 계산 → `softTrimRatio` 넘으면 soft trim.
2. **누적 증가 시**: `hardClearRatio` 넘으면 hard clear (placeholder 치환).
3. **`softThresholdTokens` 도달**: `memoryFlush` silent 턴 (저장 유도).
4. **직후**: auto-compaction (mode=default 또는 safeguard).
5. **`/compact` 수동**: 언제든 사용자가 호출 가능.
6. **Daily reset (4AM local)** 또는 `/new` / `/reset`: 세션 자체 리셋 → §2.

덧붙임:
- `parentForkMaxTokens` (기본 100000, 04c §2.4). parent 세션 totalTokens 이 값 초과면 thread spawn 시 **fork 대신 fresh 시작**. thread child가 parent의 무거운 컨텍스트를 이어받지 않게 하는 안전장치. `0` = 항상 fork.
- `contextTokens` (`agents.defaults.contextTokens`) — 에이전트별 컨텍스트 창 크기 힌트.
- `toolResultMaxChars` (16000) — 개별 tool_result 자체의 상한. 넘으면 잘림.

### 참조
- `docs/concepts/session-pruning.md` (in-memory, 이미지 예외)
- `docs/gateway/configuration-reference.md` — contextPruning / compaction 전체 스키마
- 로컬: `04c_openclaw_config_usecases.md` §2.1.4–2.1.5

---

## 2. 세션 Pruning — 디스크 스토어 유지관리

> 1장의 `contextPruning` 은 **in-memory**. 이 장은 **디스크**의 `sessions.json` / JSONL 파일들.

### 2.1 `session.maintenance.mode`

공식 값은 **2개** (04c §2.4 명시):

| mode | 동작 |
|---|---|
| `"warn"` | 위반(stale, 용량 초과) 발견 시 로그 경고만. **삭제 안 함** |
| `"enforce"` | 실제 삭제 실행 |

> 01_core §6, 04c 어디에도 `"off"` / `"preserve"` 는 나오지 않는다. 웨비나식 "off|preserve|enforce" 3단은 **docs 미일치** — 실제 스키마는 `warn \| enforce` 2단으로 봐야 안전.

### 2.2 `pruneAfter` 와 `maxEntries` — 단위

- **`pruneAfter`**: stale cutoff. duration string (`"30d"`). 세션이 **마지막 활동 시점** 기준 이 기간 넘으면 stale. 단위는 **세션 단위**. 한 세션 내 오래된 메시지만 부분 삭제하는 게 아님.
- **`maxEntries`**: **`sessions.json` 의 엔트리 수** 상한. 기본 500. 세션 메타 레코드 개수. 넘으면 oldest 부터 제거.
- **`rotateBytes`**: 개별 JSONL 파일 로테이트 임계치 (`"10mb"`). 넘으면 새 파일로 분할. 회전된 이전 파일은 보관 정책 따름.
- **`resetArchiveRetention`**: `/reset` 이 남긴 `*.reset.<ts>` 트랜스크립트 보관 기간. **`false`** 로 완전히 끄기, 미지정 시 `pruneAfter` 와 동일.
- **`maxDiskBytes`**: 세션 디렉터리 전체 디스크 budget. warn 모드면 경고, enforce 면 oldest 부터 제거.
- **`highWaterBytes`**: 정리 타겟. 기본 `maxDiskBytes` 의 **80%**. maxDiskBytes 치면 highWater까지 깎아내림.

**즉 삭제 단위는**:
- 레코드(메시지) 단위 부분 삭제는 없다. **세션 전체** 또는 **JSONL 파일 전체** 단위.
- 디스크 budget 초과 시 가장 오래된 세션부터 통째로 제거.

### 2.3 `session.reset` 과 Daily reset(4AM)

- `session.reset.mode`: `"daily"` 또는 `"idle"`.
- `session.reset.atHour`: local hour. 기본 4 (01_core §1).
- `session.reset.idleMinutes`: 이 만큼 무활동이면 자동 리셋 (mode=idle 일 때). daily 모드에서도 보조로 동작할 수 있음 (04c §2.4 상 키 존재).
- `resetByType.{direct, group, thread}`: 채널 타입별 override. legacy `dm` alias 허용.
- `resetByChannel.<id>`: 특정 채널 override. 예: `discord: { mode: "idle", idleMinutes: 10080 }` (1주).
- `resetTriggers`: 수동 트리거. 기본 `["/new", "/reset"]`.

**reset 과 maintenance의 관계**:
- reset 은 **세션 자체를 새로 시작**. 기존 세션은 `*.reset.<ts>` 로 archive.
- maintenance 는 archive된 것들을 포함해 **디스크에서 지운다**. `resetArchiveRetention` 으로 reset archive 만 별도 정책.
- 관계: reset → archive → maintenance enforce → 실제 파일 삭제.

### 2.4 visibility 설정

**`session.maintenance.visibility` 는 docs 원문에 명시 없음** (04c §2.4 주석: "미명시").

대신 존재하는 visibility 관련 설정:
- `tools.sessions.visibility`: `"self" \| "tree" \| "agent" \| "all"`. 기본 `"tree"`. `sessions_list` / `sessions_history` 등 세션 도구가 **어느 범위의 세션을 볼 수 있나**. self = 자기 세션만, tree = 자기 + 자식, agent = 같은 에이전트 전체, all = 전 에이전트.
- sessions 도구의 visibility 이지 maintenance 쪽은 아님. 혼동 주의.

### 2.5 삭제 vs 보관 vs 요약

| 레이어 | 무엇을 | 어디에서 |
|---|---|---|
| `contextPruning` (1장) | tool 블록 trim/clear | **in-memory 만** |
| `/compact` (1장) | 히스토리 요약 블록 치환 | in-memory + 새 요약 메시지 JSONL에 append |
| `session.reset` | 세션 통째 리셋 | JSONL → `*.reset.<ts>` 로 rename/archive |
| `session.maintenance` | stale/초과 세션 파일 삭제 | **디스크 파일 실제 unlink** |

> "요약" 은 in-memory 에서는 이루어지고 JSONL 에는 그 요약 메시지가 새 어시스턴트 메시지로 기록된다. 원본 과거 메시지는 JSONL에 그대로 남아있다. 즉 **디스크는 append-only** 가 기본 (maintenance 가 통째 지우기 전까지).

### 참조
- `docs/concepts/session-pruning.md`
- `docs/gateway/configuration-reference.md` — session.maintenance 스키마
- 로컬: `04c_openclaw_config_usecases.md` §2.4

---

## 3. QMD 메모리 — `memorySearch.qmd.*`

### 3.1 QMD 풀 네임·포맷

**`QMD` 의 풀 네임은 docs 어디에도 직접 명시돼 있지 않다** — 추측 금지. 아래에 **확인된 것**만 적는다.

확인된 사실:
- 루트 섹션: `memory.{backend, qmd.*, citations}` (04c §2.12). deep link `/reference/memory-config`.
- per-agent override: `agents.list[].memorySearch.*` (04c §2.2).
- 에이전트 간 공유: `memorySearch.qmd.extraCollections[]`.
- `memory.backend` 가 있고 qmd 가 그 하위 — 즉 qmd 는 **하나의 백엔드 이름**.
- 저장소 위치·파일 포맷(예: markdown + frontmatter인지, SQLite 인지, vector index 인지)은 **docs deep link 없이 불명** → "미명시" 목록에 넣음.

### 3.2 `memorySearch.qmd.*` 확인되는 필드

04c + 01_core 교차 확인 결과, 명시적으로 언급되는 필드는:
- `memorySearch.qmd.extraCollections: string[]` — 에이전트별 **추가 collection id 리스트**. 기본은 자기 collection 만, 여기에 다른 에이전트 id 를 넣으면 그 collection 도 검색 범위에 포함 (cross-agent 공유).

그 외 하위 필드 (provider, model, topK, threshold 같은 파라미터) 는 **docs 참조 링크만 있고 본 문서 스택에선 나열되지 않았다** → 미명시.

상위 `memorySearch.*` 레벨에서는:
- **provider / model override** 가 존재 (04c §2.2: "provider/model override + qmd.extraCollections[]"). 기본 에이전트 model 과 별개로 memory search 전용 모델 지정 가능 — embedding 또는 rerank 모델로 추정되나 정확한 세부 키 이름은 미명시.

### 3.3 `extraCollections` 로 에이전트 간 공유

사용 패턴 (01_core §6 "Cross-agent 메모리 공유"):
```json5
agents: {
  list: [
    { id: "a1", memorySearch: { qmd: { extraCollections: ["b", "a2"] } } },
    { id: "a2", memorySearch: { qmd: { extraCollections: ["b"] } } }
  ]
}
```
- A1 은 자기 것 + B collection + A2 collection 을 같이 검색.
- A2 는 자기 것 + B collection.
- B 는 자기 것만 (기본).

**팀 DNA 전파**에 쓰는 패턴: B에만 공통 메모리를 쓰고 모든 A 에 `extraCollections: ["b"]`.

### 3.4 인덱싱·검색 메커니즘

docs 에서 **명시적으로 확인되는 것만**:
- `memorySearch` 는 검색 레이어 설정. 즉 **별도의 backend(QMD)** 가 존재하고 그 위에 검색 설정이 올라간다.
- `memory.citations` 필드 존재 (04c §2.12) — 검색 결과에 출처 인용 붙이는 옵션으로 추정되나 정확한 동작 미명시.
- `/memory` 슬래시가 존재 (05 참조) — 저장/조회 엔트리.

인덱싱 주기·refresh 정책·vector embedding 모델·chunk 크기 등 세부는 **`docs/reference/memory-config.md` 직접 참조 필요**. 본 문서 스택에서는 미명시.

### 3.5 `memory/YYYY-MM-DD.md` 와 `MEMORY.md` 의 관계

01_core §1 워크스페이스 테이블에서 확인:

| 파일 | 역할 |
|---|---|
| `memory/YYYY-MM-DD.md` | **일일 로그**. 각 날짜별로 그 날의 대화·결정·결과. 자동 append 또는 에이전트가 명시적 쓰기. |
| `MEMORY.md` | **큐레이션된 장기 기억**. 일일 로그에서 뽑아낸 "잊으면 안 되는 것". 메인 세션에만 로드 (그룹챗 유출 방지). |

즉 **파이프라인**:
1. 세션 중 중요한 거 발생 → `memory/YYYY-MM-DD.md` 에 기록 (workspace bootstrap context가 날짜별 N일치 prelude에 포함).
2. 주기적으로 (heartbeat / 사람이 수동) → `MEMORY.md` 로 승격.
3. QMD 백엔드는 별개 — 이 md 파일을 읽어 인덱싱하는지, 아니면 독립적으로 저장하는지는 미명시.

bootstrap 관련:
- `agents.defaults.startupContext.dailyMemoryDays: 2` (04c §2.1.1) — 최근 2일치 daily memory 를 `/new` / `/reset` prelude 에 자동 주입.
- `contextLimits.memoryGetMaxChars: 12000` / `memoryGetDefaultLines: 120` — `memory_get` tool 이 한 번에 읽을 수 있는 상한.

### 참조
- `docs/reference/memory-config.md` (deep — 본 문서 스택에 요약 없음)
- `docs/concepts/agent-workspace.md` — memory/MEMORY.md 위치
- 로컬: `01_openclaw_core.md` §1 (워크스페이스 테이블), `04c` §2.1.1 / §2.2 / §2.12

---

## 4. 서브에이전트 vs ACP 스케줄러 — 두 독립 lane

01_core §3 에서 "개수 제한이 별도" 라고만 했던 것을 **왜 분리돼 있나, 어떻게 같이 도는가** 까지 판다.

### 4.1 서브에이전트 lane — `agents.defaults.subagents.*`

| 키 | 기본값 | 의미 |
|---|---|---|
| `allowAgents: string[]` | (요청자 자기) | 요청자가 자기 `subagents.allowAgents` 없을 때 default. `["*"]` = 전부 |
| `requireAgentId: bool` | (false) | `sessions_spawn` 에 `agentId` 없으면 거부 |
| `maxConcurrent` | **8** | 전체 동시 spawn 상한 (**부모·자식 합산**) |
| `maxChildrenPerAgent` | **5** | 한 부모가 동시 보유 가능한 active 자식 |
| `maxSpawnDepth` | **1** (최대 5) | 중첩 깊이. 2 면 B → A → worker (worker=leaf) |
| `archiveAfterMinutes` | **60** | 완료·실패 세션을 archived 로 이동까지 |
| `runTimeoutSeconds` | — | spawn 호출에 값 안 쓰면 사용. 0=무제한. 예 900 |
| `model` | — | 서브 default 모델 (예 `"anthropic/claude-haiku"`). **토큰 사다리 핵심 knob** |
| `thinking` | — | 서브 기본 thinking 레벨 (off/minimal/low/medium/high/xhigh) |

스케줄러 동작:
- 내부 런타임(`runtime: "subagent"`). OpenClaw 프로세스가 직접 사이드 세션을 띄움.
- `sessions_spawn` 호출 시 `accepted / runId / childSessionKey` 즉시 반환 (fire-and-forget).
- 결과 수집: announce step(자동 요약 post) 또는 `sessions_yield` 명시 대기.
- 완료 후 `archiveAfterMinutes` 지나면 active → archived 이동.

### 4.2 ACP lane — `acp.runtime.*` + `plugins.entries.acpx.config.*`

공식 ACP = **Agent Client Protocol** — 외부 코딩 하네스(Codex CLI, Claude Code, Gemini CLI, Cursor, Droid, Copilot, Pi, qwen, kimi, kiro, kilocode, iflow, opencode 등)와 말하는 표준.

ACP 전용 설정:
| 키 | 기본값 | 의미 |
|---|---|---|
| `acp.enabled` | false | feature gate |
| `acp.dispatch.enabled` | — | `/acp` 커맨드 살려두되 실행만 멈출 때 false |
| `acp.backend` | `"acpx"` | plugin id |
| `acp.defaultAgent` | — | spawn 시 agentId 생략하면 사용 (예 `"codex"`) |
| `acp.allowedAgents: string[]` | — | 허용 하네스 화이트리스트 |
| `acp.maxConcurrentSessions` | **8** | ACP 세션 상한. **서브 에이전트 `maxConcurrent` 와 별도** |
| `acp.runtime.ttlMinutes` | **120** | ACP 세션 idle TTL (2h). 웨비나의 "`ttlMinutes` 설정" 이 이것 |
| `acp.runtime.installCommand` | — | 부트스트랩 install command |

ACPX 플러그인 레벨:
| 키 | 기본값 | 의미 |
|---|---|---|
| `permissionMode` | `"approve-reads"` | ACP 세션의 권한 모드. `"approve-all" \| "approve-reads" \| "deny-all"` |
| `nonInteractivePermissions` | `"fail"` | TTY 없는 상태에서 권한 프롬프트 뜰 때. **기본 `fail` = 세션 크래시**. 자동화는 `"deny"` 필수 |
| `timeoutSeconds` | 120 | embedded turn timeout. Gemini CLI 등 느리면 180+ |
| `pluginToolsMcpBridge: bool` | false | ACPX 세션이 OpenClaw plugin tools 호출 가능 (memory store/recall 등) |

### 4.3 두 lane이 독립적으로 도는 이유

| 이유 | 설명 |
|---|---|
| **상한 독립** | `subagents.maxConcurrent: 8` + `acp.maxConcurrentSessions: 8` = 이론상 16 (서브 8 + ACP 8) |
| **런타임 종류 다름** | 서브는 OpenClaw 내부 세션. ACP는 외부 프로세스 (Codex 바이너리 등) stdin/stdout wire |
| **권한 체계 다름** | 서브는 `tools.allow/deny`. ACP는 `permissionMode` + `nonInteractivePermissions` — 완전 별개 축 |
| **TTL 독립** | 서브 `archiveAfterMinutes: 60` vs ACP `ttlMinutes: 120` |
| **모델 결정** | 서브 `subagents.model` (OpenClaw가 호출). ACP 모델은 외부 하네스 자체 설정 (Codex 프로필 등) — OpenClaw 모름 |
| **바인딩 경로 다름** | 서브는 `sessions_spawn({runtime:"subagent"})`. ACP는 `bindings[].type="acp"` 또는 `sessions_spawn({runtime:"acp"})` |

즉 둘은 같은 `sessions_spawn` 진입점을 공유하지만 `runtime` 플래그로 분기되고, 그 뒤로 전혀 다른 자원 계좌를 쓴다. 한 쪽이 꽉 차도 다른 쪽은 계속 돈다.

### 4.4 announce step 의 best-effort 성격

- 서브에이전트가 종료 시 부모 채널에 결과 요약을 post 하는 단계.
- 01_core §4: "announce는 **best-effort** — 게이트웨이 재시작 시 유실".
- 04a CLI `openclaw cron edit ... --announce --channel slack --to ...` 처럼 **`--announce` / `--no-deliver` / `--best-effort-deliver`** 플래그 계열이 존재.
- 자식 출력이 정확히 `"NO_REPLY"` / `"no_reply"` / `"ANNOUNCE_SKIP"` 이면 delivery **전체 suppress** (01_core §6).
- 중요한 건 **파일에 먼저 쓰고** announce 는 "경로만 알림" — 데이터 유실 리스크 피함.

### 4.5 `sessions_yield` 로 자식 완료 대기

- `sessions_spawn` 은 fire-and-forget → `runId` 반환.
- 부모가 자식 결과 기다려야 하면 `sessions_yield` 호출. 블로킹.
- docs 가 명시적으로 **폴링 루프 (`sessions_list` 반복) 금지** (01_core §4 마지막).
- 병렬 패턴: `sessions_spawn` N번 → `sessions_yield` 로 "첫 완료" 또는 "전부" 대기.
- Timeout: spawn 시 `runTimeoutSeconds` 또는 defaults 값이 상한 역할. yield 자체의 상한은 미명시.

### 참조
- `docs/tools/subagents.md` (subagents 툴 + defaults 블록)
- `docs/tools/acp-agents.md` (ACP 하네스 툴)
- `docs/gateway/configuration-reference.md` — acp.* 전체 스키마
- 로컬: `01_openclaw_core.md` §3, `04c` §2.1.3 / §2.3

---

## 5. 위임 아키텍처 + MCP vs ACP + 세션 JSONL

### 5.1 Per-agent sandbox + tool deny + subagents.model 강등 패턴

**골든 패턴** (04c 유즈케이스 3·4 기반):

```json5
agents: {
  defaults: {
    model: "anthropic/claude-sonnet-4-6",                 // 비싼 루트
    subagents: {
      model: "anthropic/claude-haiku",                     // 자식은 싼 모델 강등
      thinking: "off",
      maxConcurrent: 4
    },
    sandbox: { mode: "non-main", scope: "agent" }         // main 은 host, 나머지 docker
  },
  list: [
    {
      id: "a1",
      model: "anthropic/claude-sonnet-4-6",
      tools: {
        allow: ["read", "exec", "message"],
        deny: ["write", "browser"]                         // deny wins
      },
      sandbox: { mode: "all", scope: "agent" },           // a1 은 완전 격리
      subagents: { allowAgents: ["a2"], model: "anthropic/claude-haiku" }
    }
  ]
}
```

핵심 3층:
1. **Model 강등**: `subagents.model` — 부모는 sonnet, 자식은 haiku. 04a §1 토큰 사다리 구현점.
2. **Tool deny**: `tools.deny` 가 `allow` 를 이긴다. per-agent 는 **더 좁게만** 가능 (전역을 뚫고 넓힐 수 없음).
3. **Sandbox**: `mode: "all"` + `scope: "agent"` = 에이전트별 Docker 격리. `workspaceAccess: "ro"` 로 workspace 읽기만 허용.

**위임 관점**: 부모가 민감한 일만 직접 하고, 반복·대량·실험은 `sessions_spawn` 으로 모델·권한 **모두 강등된** 자식에게 시킨다.

### 5.2 MCP vs ACP — 정확한 구분

이 혼동이 웨비나·ARCHITECTURE·docs 사이에서 반복적으로 사고를 낸다. 확실히 분리한다.

| | **MCP** | **ACP** |
|---|---|---|
| 풀 네임 | Model Context Protocol | Agent Client Protocol |
| 역할 | 도구·데이터 소스를 모델에 제공하는 **서버 프로토콜** | 코딩 하네스(Codex/Claude Code/Gemini CLI 등) 를 **감싸는 표준** |
| OpenClaw 포지션 | **MCP 클라이언트** — 외부 MCP 서버에 접속해 도구 가져옴 | **ACP 서버** — 외부 ACP 하네스를 OpenClaw 안에서 세션으로 돌림 |
| 설정 진입점 | `plugins.entries.<mcpPluginId>` / `commands.mcp` | `acp.*` + `plugins.entries.acpx.config.*` |
| 동시성 상한 | (MCP 쪽 상한 미명시) | `acp.maxConcurrentSessions: 8` |
| 바인딩 | 없음 (도구 단위) | `bindings[].type: "acp"` (대화 ↔ 하네스) |
| 권한 모델 | 도구별 `tools.allow/deny` | `permissionMode` / `nonInteractivePermissions` |
| TTL | 없음 (요청 단위) | `acp.runtime.ttlMinutes: 120` |

**웨비나의 "ACP"** 는 "에이전트 간 통신 프로토콜 일반" 이라는 **구어체**. 실제 OpenClaw 공식 ACP 는 외부 하네스 전용. 01_core §1 경고 참고.

### 5.3 웨비나 "ACP" 혼란 정리

웨비나에서 "A1 은 ACP 로 바인딩" 이라고 말할 때의 실제 의미:
- 웨비나 맥락: "A1 을 Claude Code 에 한 몸으로 붙여서 파일 건드리게 한다"
- 공식 매핑: `bindings[].type="acp"` + `mode: "persistent"` + backend=`claude`
- **사이드이펙트**: 그 대화에서는 OpenClaw의 자체 tools (`sessions_spawn`, `memory_get`, …) 가 **막힌다** (모든 턴이 Claude Code 로 넘어감). 01_core §1 결론: "ACP 바인딩은 쓰지 마라".
- 대안: 라우팅 바인딩(`type="route"`, default) + 필요할 때만 `sessions_spawn({runtime:"acp", agentId:"claude"})` 으로 one-shot 호출.

### 5.4 세션 JSONL 레코드 종류

`~/.openclaw/agents/<id>/sessions/*.jsonl` 에 실제로 쌓이는 레코드 타입.

01_core §5 에서 usage 블록 파싱을 언급했고, 06_harness 와 ARCHITECTURE 에서 타입별 등장:

| 레코드 타입 | 내용 |
|---|---|
| `system_prompt` | 세션 시작 시 주입된 시스템 프롬프트 (SOUL+AGENTS+USER+identity 합성본). ARCHITECTURE §5 "system_prompt": 800 토큰 예시 |
| `user_message` | 사용자 입력 (채널에서 들어온 텍스트/첨부) |
| `assistant_message` | 모델 응답 텍스트 |
| `tool_use` | 모델이 tool 호출 요청한 블록 (name, input) |
| `tool_result` | tool 실행 결과 (stdout, exit code, 또는 error) |
| `usage` | 토큰 사용량 블록 (input_tokens, output_tokens, cache_creation, cache_read 등). **C 의 토큰 급증 감시 지점** (01_core §5) |
| `thinking` | Anthropic extended thinking / reasoning 블록. 05 §harness "assistant_msg['reasoning']에 별도 저장" |

추가로 등장할 수 있는 것 (문서 내 단서는 있으나 완전 목록 확정 안 됨):
- 요약/컴팩션 결과 메시지 (어시스턴트 메시지 형태로 append, 메타 태그로 구분 가능성)
- reset/archive 마커 (`*.reset.<ts>` 파일명 자체에 들어감)

### 5.5 `sessions_history` 의 sanitization

01_core §1, §4: "`sessions_history` 툴은 **redacted view** 만. 원본 필요하면 디스크 직접 읽기."

확인되는 sanitization 축:
- **thinking tags 처리**: redact 또는 hide 되는 것으로 추정. 정확한 정책은 미명시.
- **자격증명 마스킹**: `logging.redactSensitive: "off" \| "tools"` + `logging.redactPatterns[]` 가 **로그** 쪽 마스킹 설정. sessions_history 가 이걸 재사용하는지 별도 규칙을 쓰는지는 미명시.
- ACP 쪽 `acp.stream.tagVisibility.{<tagName>: bool}` — 태그 단위 노출 제어 (ACP 스트림 한정).
- UI 단: `Ctrl+T` thinking visibility 토글 (04a §TUI). 즉 sessions_history 가 기본 hidden으로 주고 UI 에서 토글.

### 5.6 원본 JSONL 위치와 접근

경로:
```
~/.openclaw/agents/<id>/sessions/sessions.json     # 세션 메타 인덱스
~/.openclaw/agents/<id>/sessions/*.jsonl           # 세션별 트랜스크립트
```

`session.store` 설정으로 override 가능 (기본 `"~/.openclaw/agents/{agentId}/sessions/sessions.json"`, 04c §2.4).

접근 방식:
- **권장**: `sessions_history` 툴. redacted but safe.
- **원본 필요 시**: 디스크 JSONL 직접 read. 단 `logging.redactSensitive` 가 `"tools"` 로 세팅돼 있어도 **JSONL 자체는 원문**. redact 는 log 출력 경로에만.
- **자격증명 주의**: JSONL 에 tool output 이 원문으로 들어가므로, 세션 중 `cat ~/.bashrc` 같은 명령이 실행됐으면 그 결과가 통째 저장됨. git commit 금지 목록에 `~/.openclaw/agents/<id>/sessions/` 추가 권장.
- **사이즈**: `session.maintenance.rotateBytes: "10mb"` 에 맞춰 회전. oldest 부터 enforce 로 정리.

C (감시자) 활용 예:
- `jq -c 'select(.type=="usage")' *.jsonl` → 토큰 집계
- `jq -c 'select(.type=="tool_use" and .name=="exec")' *.jsonl` → exec 호출 전수 조사
- `openclaw gateway usage-cost --days 30 --json` 이 내부적으로 이 JSONL usage 레코드를 긁어옴 (04a §1).

### 참조
- `docs/concepts/delegate-architecture.md` — per-agent sandbox + 위임 원칙
- `docs/gateway/configuration-reference.md` — tools/sandbox/acp 전체 스키마
- `docs/concepts/session.md` + `session-tool.md` — JSONL 스키마, sessions_history 동작
- `docs/tools/acp-agents.md` — ACP 하네스 구분
- 로컬: `01_openclaw_core.md` §1/§4/§5, `04c` §2.1.7 / §2.3 / §2.6, `04a_openclaw_cli_slash.md` §1 (usage-cost)

---

## 미명시 항목 (docs 원문 확인 필요)

본 문서를 쓰면서 **추측을 거절하고 남겨둔** 것들. 실제 작업 전에 `docs/reference/memory-config.md` · `docs/concepts/session-pruning.md` · `docs/tools/subagents.md` · `docs/concepts/delegate-architecture.md` 원문으로 확인.

1. **QMD 의 풀 네임**. `memory.qmd.*` 라는 네임스페이스만 확인됨. "Queryable Markdown Database" 같은 풀 네임은 본 스택에 없음.
2. **QMD 백엔드 저장 포맷** — 파일 기반인지 SQLite 인지 vector store 인지. `memory.backend` 값 enum 미확인.
3. **QMD 인덱싱 주기·embedding 모델·chunk 크기**. `memorySearch.provider/model` override 존재만 확인.
4. **`memory.citations`** 필드의 정확한 동작. 이름만 확인.
5. **`session.maintenance.mode` 에 `"off"` 값 존재 여부**. 04c 는 `"warn" \| "enforce"` 만 명시. 웨비나의 "off|preserve|enforce" 3단은 docs 미일치 — **2단이 공식**.
6. **`session.maintenance.visibility`** — 04c 에 "직접 명시 없음" 주석. sessions 도구의 visibility 와 혼동 주의.
7. **`sessions_history` sanitization 규칙의 구체적 정책** — thinking/credential/tool output 별 redact 기준. `logging.redactSensitive` 와 공유인지 별개인지.
8. **세션 JSONL 레코드 타입의 완전한 enum**. 본 문서 7개는 확인된 것들. 요약/archive 마커 등은 관찰적 추론.
9. **`sessions_yield`** 의 타임아웃 상한 / 취소 방법 / "전부 대기 vs 첫 완료" 옵션 시그니처.
10. **`contextPruning.ttl` 의 단위**. "unit 기본 minutes" 라고만 확인. duration string 스펙(`1h5m` 같은 조합 허용 여부)은 미명시.
11. **`memoryFlush.softThresholdTokens` 의 기본값**. 키 존재만 확인.
12. **Anthropic 외 provider 의 prompt caching 지원 매트릭스** — `cache-ttl` 이 타 provider 에서 어떻게 no-op 되는지.
13. **Cross-agent `extraCollections`** 가 **실시간 읽기 반영**인지, 재시작 필요한지.
14. **`bindings[].type="acp"` 바인딩 시 OpenClaw tools 가 정확히 어떤 것들이 막히는지** 전수 리스트. 01_core §1 은 "모든 게 넘어간다" 로만 경고.

---

## 부록: 01_core 와의 중복 회피 맵

| 주제 | 01_core | 04b2 (이 문서) |
|---|---|---|
| 워크스페이스 파일 구조 | §1 테이블 | memory/MEMORY.md 관계만 §3.5 |
| `sessions_spawn` 파라미터 | §3 | 다루지 않음 |
| 동시성 수치 (8/5/1/8) | §3/§6 | §4 에서 재배치, **분리 이유** 중심 |
| Daily reset 4AM | §1 | §2.3 에서 maintenance와의 관계 추가 |
| announce best-effort | §4 | §4.4 에서 숨김 토큰·플래그 추가 |
| 토큰 사다리 | §6 | §5.1 에서 per-agent 구체 샘플 |
| `sessions_history` redacted | §1/§4 | §5.5 sanitization 축 정리 |
| ACP 혼란 | §1 | §5.2-5.3 MCP 와 맞붙여 정리 |
| `cache-ttl`, `/compact`, `imageMaxDimensionPx` | §6 한 줄씩 | **§1 전체를 여기에 할당** |
| QMD / `extraCollections` | §6 한 줄 | **§3 전체** |
| 세션 JSONL 레코드 | §5 usage 언급만 | **§5.4 타입 enum + §5.6 접근** |

끝. 분량: ~560 lines.
