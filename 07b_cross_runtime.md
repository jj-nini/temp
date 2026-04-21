# 07b · 세 하네스 공통 런타임·아키텍처 비교 (OpenClaw / Hermes / nanoclaw)

> 대상: 한국어 파워유저. 세 하네스를 병행/대체/조합해서 ARCHITECTURE B-A-C-D를 운영할 사람.
> 방침: 추측 금지. 로컬 문서에 근거 없으면 **미명시**. 비교표 우선.
> 주 소스: `01_openclaw_core.md`, `05_hermes_harness.md`, `06_harness_nanoclaw.md`, `04c_openclaw_config_usecases.md`, `ARCHITECTURE.md`.

---

## 1. 에이전트 런타임 · 에이전트 루프

### 1.1 공통 뼈대
세 하네스 모두 "user 메시지 → 컨텍스트 빌드 → LLM 호출 → tool call 실행 → 결과를 메시지에 붙여 재호출" 이라는 에이전틱 루프를 돈다. 차이는 **어디에서 루프를 돌리느냐**, **무엇을 주입하느냐**, **tool call을 어디에서 실행하느냐** 세 축이다.

### 1.2 OpenClaw 루프
- 루프 주체: 게이트웨이 프로세스 내부의 에이전트 세션(main 또는 `sessions_spawn`으로 생성된 자식).
- 컨텍스트 빌드: `SOUL.md` + `AGENTS.md` + `USER.md` + `IDENTITY.md` + `TOOLS.md` + `HEARTBEAT.md`(on heartbeat) + (MEMORY.md는 **main 세션만**) 주입. 서브 에이전트는 `SOUL.md` **미주입**.
- Tool 실행 위치: 호스트 프로세스(기본) 또는 `sandbox.mode != "off"`일 때 Docker/SSH 컨테이너.
- 스트리밍: 채널 어댑터가 chunk를 받아 전송(`messages.queue`, `typingMode`).
- 루프 상한: `agents.defaults.subagents.runTimeoutSeconds`(spawn별), heartbeat는 `suppressToolErrorWarnings` 등으로 per-iteration 제어.

### 1.3 Hermes 루프
- 루프 주체: `AIAgent.run_conversation()` (`run_agent.py`).
- 컨텍스트 빌드: `_cached_system_prompt`(세션 시작 1회만 생성; Honcho `session.context()` + `peer.chat()` 포함) + `SOUL.md` + `memories/MEMORY.md` + `memories/USER.md` + skill 본문(user 메시지로 주입 — prompt cache 보호).
- Tool 실행 위치: `terminal.backend`에 따라 `local | docker | ssh | modal | singularity`. Docker는 `docker_mount_cwd_to_workspace` 기본 false.
- 스트리밍: OpenAI 스타일 메시지 포맷, Anthropic은 `thinking` 블록을 `assistant_msg["reasoning"]`에 분리 저장. `apply_anthropic_cache_control()` 이 cache breakpoint 관리.
- 루프 상한: `max_iterations=90` (기본), `iteration_budget.remaining`, Ctrl+C는 `tools/interrupt.py::set_interrupt()`.

### 1.4 nanoclaw 루프
- 루프 주체: **컨테이너 내부**의 Claude Code CLI + `@anthropic-ai/claude-agent-sdk@0.2.29`의 `query()` 루프. 호스트 Node는 오케스트레이터일 뿐 LLM 호출 안 함.
- 컨텍스트 빌드: 컨테이너 진입 시 stdin JSON `{prompt, sessionId, groupFolder, chatJid, isMain, secrets, assistantName}` + `settingSources: ['project']`이 `../CLAUDE.md`(전역) → `./CLAUDE.md`(그룹) 자동 로드.
- Tool 실행 위치: **항상 컨테이너 내부**. Bash/Read/Write는 컨테이너 파일시스템에 갇힘. MCP `nanoclaw` 서버는 IPC(파일) 경유로 호스트에 작업 위임.
- 스트리밍: stdout JSON-lines → `---NANOCLAW_OUTPUT_START---...END---` 센티넬. `result` 이벤트마다 `<internal>...</internal>` 제거 후 채널로 전송.
- 루프 상한: `IDLE_TIMEOUT=30min` (result 후 stdin close 지연), `CONTAINER_TIMEOUT=30min` 하드 수명, `MAX_MESSAGES_PER_PROMPT=10`.

### 1.5 비교표
| 축 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| 루프 주체 | 게이트웨이 내부 세션 | `AIAgent` 객체 | 컨테이너 내 Claude Code CLI |
| LLM 호출 위치 | 호스트 프로세스 | 호스트 프로세스 | **컨테이너 내부** |
| 컨텍스트 주입 파일 | SOUL/AGENTS/USER/TOOLS/IDENTITY/HEARTBEAT/(MEMORY) | SOUL/MEMORY/USER + Honcho context | CLAUDE.md(전역 + 그룹) |
| 서브에이전트에 SOUL 주입 | **안 됨** (핵심 함정) | baked-in (delegate_tool) | 계층 CLAUDE.md로 대체 |
| tool 실행 격리 | sandbox.mode 선택적 | terminal.backend 선택적 | **강제 컨테이너** |
| 스트리밍 chunking | `messages.queue` + typingMode | prompt_toolkit/Ink | `result` 이벤트 즉시 전송 |
| 루프 반복 상한 | runTimeoutSeconds(기본 없음) | max_iterations=90 | 컨테이너 수명 기반 |
| 컨텍스트 첫 턴 최적화 | `contextInjection: continuation-skip` | `_cached_system_prompt` 1회 | 매 컨테이너 새 빌드 |
| 세션 파일 | `~/.openclaw/agents/<id>/sessions/*.jsonl` | `~/.hermes/sessions.db` (FTS5) | `data/sessions/<folder>/.claude/projects/-workspace-group/<id>.jsonl` |

**핵심 구분**: OpenClaw/Hermes는 LLM을 호스트에서 직접 호출하고 tool만 선택적으로 격리. nanoclaw는 **에이전트 턴 자체가 컨테이너 안에서** 돌아가서 LLM 요청까지 OneCLI gateway로 프록시.

### 1.6 루프 내 iteration 정책 차이
- OpenClaw는 iteration 상한을 직접 숫자로 노출하지 않고 **시간 기반 상한**(`runTimeoutSeconds`, `acp.runtime.ttlMinutes`)에 의존. 대신 루프 내부 반복 감지는 `tools.loopDetection.*`가 맡는다.
- Hermes는 **iteration 카운트 기반**(`max_iterations=90`)과 `iteration_budget`이라는 토큰 비용 추정 두 축을 병행. `tools/interrupt.py::set_interrupt()`는 Ctrl+C 시 다음 iteration 시작 전 탈출.
- nanoclaw는 **컨테이너 수명**이 사실상 iteration 상한. `IDLE_TIMEOUT`(result 후 stdin 대기), `CONTAINER_TIMEOUT`(하드 수명) 둘 다 30분. 한 컨테이너가 처리할 사용자 메시지 수는 `MAX_MESSAGES_PER_PROMPT=10`으로 배치 상한.

### 1.7 "tool call → 결과 주입" 메시지 포맷
- OpenClaw: 내부 포맷은 docs에 직접 명시 없음(**미명시**). 세션 JSONL에 redacted view는 `sessions_history` 툴로, 원본은 디스크 직접.
- Hermes: OpenAI 스타일(`messages=[...]` + `tool_calls`). Anthropic 응답에서만 `thinking` 블록을 `assistant_msg["reasoning"]`에 분리 저장.
- nanoclaw: Claude Agent SDK 네이티브 JSON-lines — `{type: "result", ...}` 등 SDK 스키마.

---

## 2. 컨텍스트 엔진

### 2.1 OpenClaw: `/compact` + cache-ttl + QMD
- 수동: `/compact` 슬래시.
- 자동: `agents.defaults.compaction.{mode, provider, timeoutSeconds, reserveTokensFloor, identifierPolicy, identifierInstructions, postCompactionSections, model, notifyUser, memoryFlush.*}`.
  - `mode: "default" | "safeguard"` — safeguard는 청크별 요약.
  - `memoryFlush`: auto-compaction 직전 silent "메모리 저장" 턴을 돌린다. `softThresholdTokens`, `systemPrompt`, `prompt`.
- cache-ttl pruning (별개 축): `agents.defaults.contextPruning.{mode, ttl, keepLastAssistants, softTrimRatio, hardClearRatio, minPrunableToolChars, softTrim.{maxChars,headChars,tailChars}, hardClear.{enabled, placeholder}, tools.deny}`. **in-memory only**, 디스크 transcript 불변.
- QMD(query/memory/document) 메모리: `memory.backend`, `memory.qmd.*`, per-agent `memorySearch.qmd.extraCollections[]`로 다른 에이전트 transcript 컬렉션 공유.

### 2.2 Hermes: `/compress` + `context_compressor.py` + Honcho
- 수동: `/compress [focus]`. focus 지정 시 그 주제 중심.
- 자동: `compression.threshold` (기본 0.85). 턴 시작 시점에 트리거.
- 알고리즘 (`agent/context_compressor.py::ContextCompressor`):
  1. 오래된 tool 결과를 LLM 없이 1-line 요약으로 prune (`[terminal] ran \`npm test\` -> exit 0, 47 lines output` 형식).
  2. head 보호: system prompt + 첫 N(=3) 교환.
  3. tail 보호: 최근 토큰 예산(~20K).
  4. 중간 턴은 LLM(기본 `google/gemini-3-flash-preview`)으로 summarize.
  5. 이후 재압축 시 이전 요약을 iterative 업데이트.
- 상수: `_MIN_SUMMARY_TOKENS=2000`, `_SUMMARY_RATIO=0.20`, `_SUMMARY_TOKENS_CEILING=12000`, 실패 쿨다운 `_SUMMARY_FAILURE_COOLDOWN_SECONDS=600`.
- preamble에 "[CONTEXT COMPACTION — REFERENCE ONLY]" + "Remaining Work" 섹션으로 재실행 방지.
- Honcho: cross-session user model. `prefetch_context` + `prefetch_dialectic`을 **턴 끝 daemon thread**로 미리 가져와 다음 턴에 0-latency 주입.

### 2.3 nanoclaw: `/add-compact` (SDK 포워딩)
- 자체 압축 엔진 없음. `.claude/skills/add-compact/SKILL.md`가 Claude Agent SDK의 `/compact` 세션 명령을 **그룹 채널에서 포워딩**.
- 조건: main 그룹 또는 신뢰 sender(`src/session-commands.ts` 권한 체크).
- SDK가 `init` 메시지에서 **새 세션 ID**를 발급 → `newSessionId`로 오케스트레이터에 전달 → DB `setSession` 갱신.
- 전략적으로 "컨텍스트는 Anthropic SDK에 맡긴다" 자세.

### 2.4 비교표
| 축 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| 수동 명령 | `/compact` | `/compress [focus]` | `/add-compact` → SDK `/compact` |
| 자동 트리거 | `compaction.mode` + memoryFlush.softThresholdTokens | `compression.threshold` (기본 0.85) | SDK 자체 로직 |
| 요약 모델 override | `compaction.model` | `compression.summary_model` | SDK 정책 |
| in-memory pruning | cache-ttl (별개 축) | tool 결과 1-line 치환 | 미명시 |
| cross-session 기억 | QMD + `extraCollections` | Honcho peer model | CLAUDE.md 계층(수동) |
| post-compaction 재주입 | `postCompactionSections` (기본 Session Startup + Red Lines) | preamble 'Remaining Work' | 새 세션 ID로 초기화 |
| 디스크 transcript 영향 | **불변** | **불변** | 세션 ID 바뀌면 신규 JSONL |

### 2.5 발동 타이밍 차이
- OpenClaw `contextPruning`: **매 턴 시작**에 ttl 경과 체크. 프롬프트 캐시 재기록 비용 감소가 핵심 목표. 이미지 블록은 절대 트림/클리어 안 됨.
- OpenClaw `compaction.memoryFlush`: auto-compaction **직전** 한 턴 silent 호출 → MEMORY.md에 저장 후 압축. `softThresholdTokens` 넘으면 트리거.
- Hermes `compression`: **매 턴 시작**에 threshold 넘으면. Honcho는 별개로 **턴 끝에** daemon으로 prefetch.
- nanoclaw: 컨테이너 자체 수명이 기본 30분이라 상당 부분을 **컨테이너 교체(새 세션)** 로 해결. 장기 세션만 SDK `/compact` 필요.

### 2.6 프롬프트 캐시 보호 정책
- OpenClaw: cache-ttl pruning이 Anthropic OAuth/API key에서 자동 on. 다른 provider는 명시 필요. `contextInjection: "continuation-skip"`으로 이어지는 턴 bootstrap 재주입 생략.
- Hermes: **"The ONLY time we alter context is during context compression"** 규약(AGENTS.md). toolset 중간 변경, memory reload, system prompt rebuild 전부 금지. `apply_anthropic_cache_control()`이 breakpoint 관리.
- nanoclaw: SDK가 cache 관리. 새 `/compact`마다 새 session ID → 이전 캐시는 자연 만료.

---

## 3. 세션 Pruning

### 3.1 OpenClaw `session.maintenance.*`
- 모드: `"warn" | "enforce"`. enforce면 실제 삭제. warn은 경고만.
- 키: `pruneAfter` (기본 `"30d"`), `maxEntries` (500), `rotateBytes` (`"10mb"`), `resetArchiveRetention` (default = pruneAfter, `false`로 끔), `maxDiskBytes`, `highWaterBytes` (default 80% of maxDiskBytes).
- `visibility`는 `tools.sessions.visibility: "self"|"tree"|"agent"|"all"`로 **별도 제어** — `maintenance.visibility`는 docs 원문에 직접 명시 없음 → **미명시**.
- 대상: `~/.openclaw/agents/<id>/sessions/*.jsonl` + reset archive.
- 동작: 오래된 순으로 삭제. rotate/highWater 통과 시 oldest부터.

### 3.2 nanoclaw `scripts/cleanup-sessions.sh` + `src/session-cleanup.ts`
- 실행 주기: **부팅 30초 후 1회 → 24시간 주기** (`src/session-cleanup.ts`). 수동은 `./scripts/cleanup-sessions.sh [--dry-run]`.
- Retention:
  | 대상 | 기간 |
  |---|---|
  | 세션 JSONL + tool-results | 7일 |
  | debug 로그 | 3일 |
  | todo 파일 | 3일 |
  | telemetry | 7일 |
  | 그룹 로그 `groups/<f>/logs/*` | 7일 |
- 활성 세션 보호: `sqlite3 store/messages.db "SELECT session_id FROM sessions;"` → `ACTIVE_IDS` 집합. `is_active()` grep fixed string으로 JSONL/debug/todos/telemetry 파일명 매칭 시 삭제 금지.
- todo 파일명 `{session_id}-agent-{session_id}.json` 부분 매칭도 보호.
- timeout 60초.

### 3.3 Hermes `sessions.db` (SQLite FTS5)
- 파일: `~/.hermes/sessions.db`.
- CLI: `hermes sessions list | browse | export | delete <ID> [--force] | prune [--older-than DAYS] [--source S] [--dry-run] | stats | rename`.
- `prune` 호출 기반 — **자동 주기 pruning 여부는 미명시** (cron/scheduler 문서에 언급 없음).
- FTS5 인덱스로 제목/preview/messages 검색 가능. `source`는 생성 플랫폼(`cli`, `telegram`, `discord`).

### 3.4 삭제 vs 압축 vs archive
| 동작 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| 삭제 | `session.maintenance.mode=enforce` + `pruneAfter` | `hermes sessions prune --older-than N` | `scripts/cleanup-sessions.sh` 24h |
| 압축(in-memory) | `contextPruning.{softTrim,hardClear}` | `context_compressor` | 없음(SDK `/compact` 위임) |
| archive(복구 가능) | reset archive `*.reset.<ts>` | 미명시(sessions.db 단일) | 7일 후 파일 삭제 |
| 주기 자동화 | 게이트웨이 watcher | **미명시** | 24h 고정 |
| 활성 세션 보호 | visibility/scope | 미명시 | SQLite 활성 ID 교차 |

**요점**: OpenClaw는 **정책 기반(선언적)**, nanoclaw는 **고정 주기 + 활성 집합 교차**, Hermes는 **수동 prune 또는 CLI 호출**. 헬스체크·로테이션 수준은 OpenClaw가 가장 세밀.

### 3.5 세션 키 · 스코프
- OpenClaw: `agent:<agentId>:<kind>:<id>` — 예: `agent:a1:main`, `agent:a1:subagent:<uuid>`. `session.scope={per-sender|global}`, `dmScope={main|per-peer|per-channel-peer|per-account-channel-peer}`, `threadBindings.{enabled,idleHours,maxAgeHours}`.
- Hermes: `(platform, user_id, chat_id)` 튜플이 `SessionStore` 캐시 키. FTS5 `sessions.db`의 `(id, title, platform, preview, last_active, messages)`.
- nanoclaw: **그룹 폴더명**이 세션 ID 소스. `data/sessions/<folder>/.claude/projects/-workspace-group/<session-id>.jsonl`. DB `sessions` 테이블에 `(group_folder → session_id)` 매핑.

### 3.6 Reset / 새 세션 트리거
- OpenClaw: `session.reset.{mode:"daily"|"idle", atHour, idleMinutes}`, `resetByType.{direct|group|thread}`, `resetByChannel.<id>`, `resetTriggers: ["/new","/reset"]`. reset archive는 `*.reset.<ts>` 로 보존(retention은 `resetArchiveRetention`).
- Hermes: `/new`(alias `/reset`), `/clear`, `/fork [name]`, `/rollback [number]`(파일시스템 체크포인트), `/snapshot`.
- nanoclaw: SDK `/compact`가 사실상 새 세션 ID 발급. 수동 reset 슬래시는 별도 **미명시**.

---

## 4. QMD 메모리 vs Honcho

### 4.1 OpenClaw QMD (파일 기반)
- 위치: 각 에이전트 워크스페이스 `memory/YYYY-MM-DD.md` + `MEMORY.md` (큐레이션).
- 스코프 분리: 에이전트별 독립. `MEMORY.md`는 **main 세션에만** 로드(그룹챗 유출 방지).
- 공유: `agents.list[].memorySearch.qmd.extraCollections[]`에 다른 에이전트의 collection id를 넣어 cross-agent transcript 검색 가능.
- 백엔드: `memory.backend`, `memory.qmd.*`, `memory.citations`.
- 장점: 인간이 읽기 쉬움(md), git 커밋 가능, 명시적 범위 제어.
- 단점: 용량·중복 관리는 수동 또는 C 에이전트가 압축.

### 4.2 Hermes Honcho (peer memory + dialectic)
- 모델: Plastic Labs Honcho. peer 단위(user/AI)로 이력을 보내면 양쪽 representation을 생성.
- baked-in: `AIAgent.__init__`에 직접 내장. 플러그인 경계 없음.
- 주입 시점: 세션 시작 1회만 `session.context() + peer.chat()`을 `_cached_system_prompt`에 삽입 → prefix cache hit 극대화.
- 업데이트: 턴 끝 daemon thread로 `prefetch_context + prefetch_dialectic` 미리 수집 → 다음 턴에 즉시 사용.
- 모드: `user_memory_mode / agent_memory_mode`가 각각 `hybrid | honcho | local`. hybrid = 파일 + Honcho 모두 기록.
- dynamic reasoning: 메시지 길이 따라 floor 위로 자동 bump (`<120ch` = floor, `120~400` = floor+1, `>400` = floor+2; max는 자동 X).
- 장점: dialectic 모델이 "이 사람은 어떤 사람인가"를 구조화. cross-session/cross-channel 일관.
- 단점: 외부 서비스 의존(`~/.honcho/config.json` 필수, `HONCHO_API_KEY`), OpenClaw-native Honcho와는 baked-in vs hook 차이.

### 4.3 nanoclaw CLAUDE.md 계층
- 메모리 대신 **설정/규칙 파일**을 계층적으로 로드.
- 로드 순서 (Claude Agent SDK `settingSources: ['project']`):
  1. `../CLAUDE.md` = 전역(`groups/global/CLAUDE.md`, main은 `groups/main/CLAUDE.md`)
  2. `./CLAUDE.md` = 그룹 메모리
- 쓰기 권한: 그룹 자체 CLAUDE.md는 모든 그룹, 전역은 main만.
- 500줄 초과 시 폴더로 split 권장.
- 장점: SDK 네이티브, Claude Code와 그대로 호환, 트래커 불필요.
- 단점: "사용자 모델"은 아님 — 그룹 문화/규칙에 가깝다.

### 4.4 비교표
| 축 | OpenClaw QMD | Hermes Honcho | nanoclaw CLAUDE.md |
|---|---|---|---|
| 데이터 구조 | md 파일 + 컬렉션 검색 | peer model (dialectic) | md 계층 파일 |
| 스코프 | 에이전트별 + extraCollections 공유 | peer(user/AI) | project/global/group 계층 |
| 외부 의존 | 없음(로컬) | Honcho API | 없음 |
| 프롬프트 주입 시점 | main 세션 부트 + heartbeat | 세션 시작 1회 + 턴 끝 prefetch | 세션 매 진입 |
| 자동 요약 | C 에이전트 또는 compaction.memoryFlush | Honcho가 관리 | 수동 (main 에이전트가 split) |
| cross-channel 일관성 | `session.identityLinks` 필요 | peer 기준 자동 | 채널별 그룹 폴더 → 별개 |

### 4.5 용도별 권장
- **장기 사용자 모델링**: Honcho.
- **팀 규범 · 레드라인**: CLAUDE.md(nanoclaw) 또는 AGENTS.md(OpenClaw).
- **도메인 지식 축적 + 검색**: QMD `extraCollections` 또는 외부 벡터 RAG.

### 4.6 주입 시 프롬프트 캐시 영향
- OpenClaw MEMORY.md는 **main 세션에만** → 서브/그룹챗 세션은 MEMORY.md 미주입이라 프롬프트 캐시 키가 다름(의도).
- Hermes Honcho context는 세션 시작 1회만 주입 후 `_cached_system_prompt`에 붙박이 → 이후 prefix cache 깨지지 않음. 턴 끝 prefetch는 **다음 세션의 시작 프롬프트**에만 반영.
- nanoclaw CLAUDE.md는 매 컨테이너 부트마다 로드 → 컨테이너 교체 = 새 캐시 빌드. 30분 idle 이후 자연 만료 + 재빌드 비용.

### 4.7 "승격(DNA화)" 경로
- OpenClaw: 일간 코칭(`coaching/<id>/daily.md`) → 3일 이상 반복 패턴 → `team_dna.md` 승격(ARCHITECTURE §3). 수동 판단 기반.
- Hermes: skill 자체가 자율 생성(`skill_manager_tool.py`, "closed learning loop") — 복잡한 task 완료 후 에이전트가 새 skill 파일 생성. 정확한 트리거 조건은 **미명시**.
- nanoclaw: main 에이전트가 전역 CLAUDE.md에 직접 써서 승격. 500줄 초과 시 폴더 split.

---

## 5. 위임 아키텍처

### 5.1 OpenClaw `delegate-architecture`
- 기본 단위: `sessions_spawn` 툴 호출 → 자식 세션 생성(기본 `runtime: "subagent"`, 외부 하네스는 `runtime: "acp"`).
- per-agent sandbox: `agents.list[].sandbox.{mode, scope, workspaceAccess, docker.*}`, `scope: "agent"`면 에이전트마다 별도 컨테이너.
- tool deny: `agents.list[].tools.{allow, deny}` — **deny가 이김**. `byProvider.<provider|provider/model>.{allow,deny}`로 모델별 추가 제한.
- `subagents.model`: 서브 에이전트 강등 모델. `subagents.thinking`으로 thinking 강등. ARCHITECTURE §1 토큰 사다리의 핵심 knob.
- `subagents.tools.{allow,deny}`는 부모 `tools` 위에서 **더 좁게만** 가능.
- 깊이 제어: `maxSpawnDepth` 기본 1(최대 5). depth 2 = B → A(orchestrator) → worker.
- 바인딩: 라우팅 바인딩(채널↔에이전트)은 `openclaw agents bind`. ACP 바인딩은 **피하라**(OpenClaw 툴 막힘).

### 5.2 nanoclaw: 컨테이너 격리 + OneCLI vault
- 단위: **그룹 = 컨테이너**. 그룹 간 격리가 기본.
- 마운트 경계: `/workspace/group`(rw) + `/workspace/global`(ro, main만 쓰기) + `/workspace/extra/*`(allowlist 통과만) + `/workspace/ipc`(rw).
- main vs non-main 권한:
  - main: `/workspace/project` ro, 다른 그룹에 메시지 송신, 다른 그룹 task 스케줄, 전역 메모리 쓰기, `register_group` MCP.
  - non-main: 자기 채팅/자기 tasks만.
- OneCLI Agent Vault: 컨테이너는 **실제 API 키를 전혀 못 봄**. 아웃바운드 HTTPS가 OneCLI gateway로 라우팅되어 host/path 매칭으로 자격증명 주입. env/stdin/file/`/proc` 어디서도 원본 발견 불가.
- Apple Container 버전: OneCLI 대신 `src/credential-proxy.ts` (native).
- 위임은 "main이 `send_message`로 다른 그룹에 지시 + `schedule_task` MCP로 잡 등록" 형태. 진짜 서브에이전트는 아님 — 그룹 간 통신.

### 5.3 Hermes: subagent delegation + `--model` override
- 단위: `tools/delegate_tool.py`의 `delegate_task(goal, tools=[...], model=...)`.
- child `AIAgent` 인스턴스 생성 (isolated messages, 별도 iteration_budget).
- child 결과는 parent messages에 요약 텍스트로 삽입.
- `_last_resolved_tool_names` global을 save/restore (AGENTS.md pitfall 경고).
- 모델 override: child 호출 시 `model=` 파라미터로 강등 지정 가능.
- sandbox는 `terminal.backend` 수준(아래 §9).
- 별개로 `smart_model_routing`이 짧은 턴을 cheap 모델로 자동 라우팅.

### 5.4 B-A-C-D ARCHITECTURE 매핑
| ARCHITECTURE 역할 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| B (팀장) | 독립 에이전트 `default: true` | AIAgent 메인 프로파일 | main 그룹 |
| A1~A4 (도메인) | 독립 에이전트 `agents.list[]` | 독립 프로파일 or delegate 대상 | 채널 그룹 (각각 non-main) |
| C (바깥 감시) | **본 하네스 바깥 권장** | Hermes 자체가 C 전용 런타임 후보 | 미지원(컨테이너 안에서 바깥 감시 불가) |
| D (대시보드) | 독립 에이전트(Haiku) | cron + delivery + webhook | 별도 스크립트 |
| 위임 축 | `sessions_spawn` + announce step | `delegate_tool` + `delegate_task` | main → non-main (IPC send_message) |
| 토큰 강등 knob | `subagents.model`, `subagents.thinking` | `model=` 인자, `smart_model_routing` | 컨테이너 env `ANTHROPIC_*`(그룹별 교체 가능) |

### 5.5 핵심 경고
- OpenClaw 서브에이전트는 `SOUL.md` **미주입** → 페르소나 필요하면 독립 에이전트.
- nanoclaw는 "서브에이전트" 개념 대신 "다른 그룹에 IPC 전송" — 실시간 위임보다는 **비동기 task 스케줄**이 자연스럽다.
- Hermes delegate는 tool 리스트까지 자식에 지정 가능 → 샌드박스 + 토큰 강등 둘 다 한 번에.

### 5.6 위임 결과 회수 방식
- OpenClaw: 세 가지 경로.
  1. announce step이 부모 채널에 요약 post (best-effort — 게이트웨이 재시작 시 유실).
  2. `sessions_yield`로 첫 완료 자식 대기 (툴 호출).
  3. 공유 파일시스템(`shared/output/`)에 파일 쓰고 부모가 읽기.
- Hermes: child `AIAgent`의 최종 응답이 parent messages에 **요약 텍스트**로 자동 삽입.
- nanoclaw: `send_message` MCP 툴로 main 그룹에 결과 메시지 전송, 또는 `/workspace/ipc/tasks/` JSON으로 호스트 IPC 워처가 DB 반영.

### 5.7 depth 제어
- OpenClaw: `maxSpawnDepth` 기본 1. 2면 B → A(orchestrator) → leaf, 최대 5. depth 2 leaf는 더 spawn 불가.
- Hermes: depth 제어 **미명시** — delegate 체인 무제한인지 상한 있는지 소스 확인 필요.
- nanoclaw: 컨테이너 중첩 없음(main → non-main 단계만).

---

## 6. 스트리밍과 청킹

### 6.1 LLM 응답 스트림 수신
- OpenClaw: 게이트웨이 세션이 SSE/chunk를 받아 채널별 어댑터에 전달. `agents.defaults.blockStreaming*` 플래그로 억제 가능.
- Hermes: OpenAI-style stream(`client.chat.completions.create(..., stream=True)` 추정, 본문엔 직접 명시 없음 → **소스 확인 필요**). Anthropic `thinking` 블록은 별도 필드.
- nanoclaw: Claude Code CLI의 JSON-lines stdout을 `runContainerAgent`가 파싱. `result` 이벤트 수신 즉시 `channel.sendMessage`.

### 6.2 채널별 메시지 길이 제한 (대략)
| 채널 | 상한 |
|---|---|
| Telegram | 4096자 |
| Slack | 40000자 (블록 기준) |
| Discord | 2000자 |
| WhatsApp | 65536자 (Baileys 기준, 실제 UX는 훨씬 낮음) |

정확한 값·바이트 카운팅은 채널 SDK에 의존 → 세부는 **미명시**(각 채널 공식 docs 참고).

### 6.3 쪼개기 전략
- OpenClaw `acp.stream.*`: `coalesceIdleMs` (50ms — 유휴 후 합침), `maxChunkChars` (1000), `repeatSuppression` (true), `deliveryMode: "live" | "final_only"`, `hiddenBoundarySeparator`, `maxOutputChars` (50000), `maxSessionUpdateChars` (500), `tagVisibility`. ACP 세션에 주로 적용.
- OpenClaw `messages.queue.*`: `mode: "steer" | "followup" | "collect" | "steer-backlog" | "steer+backlog" | "queue" | "interrupt"`, `debounceMs`, `cap`, `drop: "old" | "new" | "summarize"`. 채널별 override `byChannel`.
- Hermes `HERMES_HUMAN_DELAY_MODE={off|natural|custom}` + `HERMES_HUMAN_DELAY_MIN_MS` / `MAX_MS`. gateway 어댑터가 chunk 사이에 딜레이.
- Hermes Telegram BotCommand 메뉴는 `telegram_bot_commands()`가 자동 생성 + `_sanitize_telegram_name()` (32자, a-z0-9_).
- nanoclaw: 명시 청킹 없음. `result` 이벤트 단위 전송 + `<internal>...</internal>` 태그 제거만. 채널 SDK가 자체 분할.

### 6.4 비교표
| 축 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| 유휴 coalesce | `acp.stream.coalesceIdleMs` | human-delay MIN_MS/MAX_MS | 없음 |
| 최대 chunk | `acp.stream.maxChunkChars` | 미명시 | 채널 SDK 의존 |
| live vs final | `deliveryMode` | 기본 live | result 이벤트 단위 |
| 태그 가시성 | `tagVisibility` | 미명시 | `<internal>` 제거 고정 |
| 채널별 override | `messages.queue.byChannel` | platform adapter | 채널 어댑터 별도 |
| `typing` 표시 | `typingMode`, `typingIntervalSeconds` | 미명시 | `channel.setTyping?.(jid, true)` |
| 알림 억제 패턴 | announce skip(`ANNOUNCE_SKIP`) | `[SILENT]` 프리픽스 | 없음(모든 result 전송) |

### 6.5 "변화 없으면 무음" 패턴
- OpenClaw: 자식이 `"ANNOUNCE_SKIP" | "NO_REPLY" | "no_reply"` 정확 토큰 → announce step 생략.
- Hermes: cron job 응답 첫 토큰이 `[SILENT]` → delivery 억제(로컬 파일엔 저장). `cron/scheduler.py::SILENT_MARKER`.
- nanoclaw: 명시 메커니즘 **미명시**. main 에이전트가 `send_message` 호출 안 하면 자연 억제.

### 6.6 응답 프리픽스 · 상태 이모지
- OpenClaw: `messages.responsePrefix` — 고정 이모지/빈 문자열/`"auto"`(자동 `[{identity.name}]`). 템플릿 변수 `{model}`, `{modelFull}`, `{provider}`, `{thinkingLevel}`. `ackReaction`(기본 `"👀"`) + `ackReactionScope={group-mentions|group-all|direct|all}`. `statusReactions.enabled`로 lifecycle 이모지.
- Hermes: `/personality`로 페르소나 프리픽스 제어. `/statusbar` 토글로 context/model statusbar.
- nanoclaw: `<internal>...</internal>` 태그는 자동 제거. 프리픽스 정책은 CLAUDE.md로 관리.

### 6.7 TTS · 음성 (옵션)
- OpenClaw: `messages.tts.*` — `auto={off|always|inbound|tagged}`, `mode`, `provider`, `summaryModel`, `modelOverrides`, elevenlabs/openai 설정.
- Hermes: `/voice [on|off|tts|status]` 슬래시, `stt.provider={local|groq|openai}`, `VOICE_TOOLS_OPENAI_KEY` env.
- nanoclaw: `/add-voice-transcription`(OpenAI Whisper) + `/use-local-whisper`(whisper.cpp). 전제로 `/add-whatsapp` 필요. 이미지는 `/add-image-vision`으로 sharp → base64 multimodal.

---

## 7. 재시도 정책

### 7.1 LLM 에러별
- **OpenClaw**: 모델 정의가 `{primary, fallbacks: []}` 구조 → primary 실패 시 fallbacks 순서대로 시도. `agents.defaults.params` 의 `maxTokens`, `cacheRetention`, `context1m` 등은 provider별. **rate-limit/network/auth 세부 재시도 횟수/백오프는 docs 원문에 직접 명시 없음** → **미명시**.
- **Hermes**: credential pool (`agent/credential_pool.py`)이 같은 provider에 등록된 여러 키를 rotation — rate-limit 분산. OpenRouter는 `provider_routing.{sort, only, ignore, order, require_parameters, data_collection}` 로 routing 정책 지정. 개별 재시도 횟수는 **미명시**.
- **nanoclaw**: LLM 호출은 Claude Code CLI / Agent SDK 내부 — 재시도 정책은 SDK가 결정. 호스트에서는 토큰 재발 시 401 감지 후 `~/.claude/.credentials.json` 만료 관련 경고만.

### 7.2 툴 실패 재시도
- OpenClaw: `tools.loopDetection.{enabled, historySize, warningThreshold, criticalThreshold, globalCircuitBreakerThreshold, detectors.{genericRepeat, knownPollNoProgress, pingPong}}`. **기본 off**. 반복 감지되면 circuit breaker로 차단.
- Hermes: `tools/approval.py`가 위험 명령 감지 시 사용자 승인 요구. 실패 시 재시도는 에이전트 루프가 결정.
- nanoclaw: MCP `schedule_task` 등이 IPC 파일 기반 → 파일 I/O 실패 시 재시도는 `startIpcWatcher`가 주기 감지(`IPC_POLL_INTERVAL=1000ms`).

### 7.3 채널 재연결
- OpenClaw: `gateway.channelHealthCheckMinutes` + `channelStaleEventThresholdMinutes` + `channelMaxRestartsPerHour` 세 값으로 자동 재시작. 한도 넘으면 중지.
- Hermes: SSL cert 자동 감지(`_ensure_ssl_certs()` — `ssl.get_default_verify_paths → certifi → 주요 배포판 순`). 어댑터 연결 실패 시 재연결 정책은 **미명시**.
- nanoclaw: `GroupQueue`의 메시지 레벨 재시도 `MAX_RETRIES=5`, `BASE_RETRY_MS=5000`, 지수 백오프 `BASE * 2^(count-1)`. 초과 시 `retryCount=0` 리셋 + 드롭. 채널 자체 재연결은 각 어댑터에 위임.

### 7.4 비교표
| 축 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| LLM fallback | `model.{primary, fallbacks}` | credential pool + provider_routing | SDK 내부 |
| rate-limit 분산 | provider별 model list | auth label 로 다중 키 | OneCLI per-agent rate limit |
| 툴 루프 차단 | `loopDetection.*` | 미명시 | 미명시 |
| 채널 재시작 | 3-knob 자동 | 미명시 | 메시지 레벨만 |
| 메시지 재시도 | `messages.queue.mode` | 미명시 | 5회 지수 백오프 |

### 7.5 실전 패턴
- **OpenClaw**에서 "LLM이 자꾸 같은 툴을 반복"할 때는 `loopDetection.detectors.{genericRepeat, knownPollNoProgress, pingPong}` 중 해당 detector를 enable + threshold 낮추기.
- **Hermes**에서 429가 잦을 때는 `hermes auth add <PROVIDER> --label alt` 로 두 번째 키 등록 → `credential_pool`이 rotation. OpenRouter 쓰면 `provider_routing.sort: "throughput"` + `ignore: [느린 provider들]`.
- **nanoclaw**에서 컨테이너 스폰 실패가 반복되면 `GroupQueue.retryCount`가 5회까지 지수 백오프 후 드롭 — 원인은 `docker info` / `container system status` 와 이미지 존재 여부(`container/build.sh` 재실행).

### 7.6 announce 유실 대책 (OpenClaw 고유)
- announce step은 **best-effort** — 게이트웨이 재시작 시점에 in-flight면 유실. 대응 규칙:
  1. **중요 데이터는 파일에 먼저 쓰고** announce는 경로 링크만.
  2. 서브에이전트 정책 `archiveAfterMinutes`를 60보다 길게 설정하면 사후 `sessions_history`로 transcript 복구 가능(redacted view).
  3. C 에이전트가 `shared/output/` inotify로 파일 생성 감지 → announce 유실과 독립된 신호 경로 확보.

---

## 8. 명령 큐

### 8.1 OpenClaw `agents.defaults.maxConcurrent`
- 에이전트 단위 동시 실행 상한 (기본 4). `agents.list[].maxConcurrent`로 per-agent override.
- 서브에이전트: `agents.defaults.subagents.{maxConcurrent, maxChildrenPerAgent, maxSpawnDepth, archiveAfterMinutes, runTimeoutSeconds}`. 기본 8 / 5 / 1 / 60min / 없음.
- ACP: `acp.maxConcurrentSessions` 별개(기본 8). 서브 vs ACP는 **서로 다른 풀** — 01_core 주의 항목.
- 큐 정책: `messages.queue.{mode, debounceMs, cap, drop}`.
  - `mode: "steer" | "followup" | "collect" | "steer-backlog" | "steer+backlog" | "queue" | "interrupt"` — 새 메시지 도착 시 동작.
  - `drop: "old" | "new" | "summarize"` — cap 초과 시.
- 인바운드 debounce: `messages.inbound.{debounceMs, byChannel}` — 연속 메시지 배치.

### 8.2 nanoclaw `GroupQueue` (상세)
- 클래스: `src/group-queue.ts`. 그룹별 상태 `{active, idleWaiting, isTaskContainer, runningTaskId, pendingMessages, pendingTasks[], process, containerName, groupFolder, retryCount}`.
- 전역 제약: `activeCount ≤ MAX_CONCURRENT_CONTAINERS` (기본 5). 초과 시 `waitingGroups: string[]`에 대기.
- 핵심 메서드:
  - `enqueueMessageCheck(jid)`:
    1. 그룹 active → `pendingMessages=true`
    2. 전역 한계 → `pendingMessages=true` + waitingGroups push
    3. 외 → 즉시 `runForGroup(jid, 'messages')`
  - `enqueueTask(jid, taskId, fn)`:
    1. 중복 방지: `runningTaskId === taskId || taskId in pendingTasks`면 스킵
    2. active → task 큐 push, idleWaiting면 `closeStdin` **선점**
    3. 한계 도달 → waitingGroups
    4. 외 → `runTask` 즉시
  - `drainGroup(jid)` — active 해제 후 우선순위: **태스크 > 메시지**(태스크는 SQLite 재발견 안 됨). 둘 다 없으면 `drainWaiting()`으로 타 그룹에 슬롯 양보.
- 선점(preemption): idleWaiting 컨테이너는 task 들어오면 `closeStdin`으로 정상 종료 유도 후 새 컨테이너 스폰.
- 셧다운: `shuttingDown=true` 플래그. 활성 컨테이너는 **죽이지 않음** — `--rm` + `IDLE_TIMEOUT`/`CONTAINER_TIMEOUT` 자연 종료 대기(WhatsApp 재연결 중 작업 에이전트 보호).
- IPC 제어:
  - `sendMessage(jid, text)` — main 컨테이너 활성 시 `/workspace/ipc/input/<ts>-<rand>.json` atomic(temp + rename).
  - `closeStdin(jid)` — `_close` 센티넬 파일 → 에이전트 graceful 종료.
  - `notifyIdle(jid)` — 대기 태스크 즉시 선점.

### 8.3 Hermes gateway 내부 큐
- `gateway/run.py::GatewayRunner`가 어댑터별 루프 + cron tick thread + webhook server.
- `SessionStore`가 `(platform, user_id, chat_id)` 단위 AIAgent 인스턴스 캐시 (최대 128, idle TTL 1시간 — `_AGENT_CACHE_MAX_SIZE`, `_AGENT_CACHE_IDLE_TTL_SECS`).
- 각 세션 = 별도 AIAgent = 독립 conversation. 명시적 per-session 동시 실행 큐는 **미명시** — 한 세션 내 동시 호출 방어 정책은 소스 확인 필요.
- cron: 파일락 `~/.hermes/cron/.tick.lock` (fcntl or msvcrt)으로 multi-process tick 충돌 방지. grace window `period/2`(min 120s, max 2h) 자동 catch-up. one-shot은 `ONESHOT_GRACE_SECONDS=120`.
- `/queue <prompt>`, `/steer <prompt>`, `/background <prompt>` 슬래시로 세션 내 큐 조작.

### 8.4 교착·기아 방지
| 위험 | OpenClaw 대응 | Hermes 대응 | nanoclaw 대응 |
|---|---|---|---|
| 동시 spawn 폭주 | `subagents.maxConcurrent=8` | `delegate_tool` child별 iteration_budget | `MAX_CONCURRENT_CONTAINERS=5` |
| 한 부모 자식 과다 | `maxChildrenPerAgent=5` | 미명시 | 그룹 단위 자동 분리 |
| 무한 중첩 | `maxSpawnDepth=1` (최대 5) | 미명시 | 컨테이너 구조상 중첩 거의 없음 |
| 메시지 홍수 | `messages.inbound.debounceMs` | `HERMES_HUMAN_DELAY_MODE=natural` | `MAX_MESSAGES_PER_PROMPT=10` 배치 |
| 과밀 cap | `messages.queue.cap + drop` | 미명시 | `waitingGroups` 대기 |
| 기아(starvation) | 미명시 | 미명시 | `drainWaiting()`이 슬롯 양보 |

### 8.5 패턴 요약
- OpenClaw: **선언적 상한 + 큐 모드 선택**. steer/collect/interrupt 등으로 대화 흐름 제어.
- Hermes: **세션 기반 비동기** (각 user 독립). cron은 별개 스레드.
- nanoclaw: **그룹=프로세스** 모델. 선점·양보 로직을 `GroupQueue`가 직접 구현.

### 8.6 `/queue` · `/steer` · `/interrupt` 계열 동작
- OpenClaw: `messages.queue.mode`가 7가지. `"interrupt"`는 현재 턴 중단 후 새 메시지 처리, `"steer+backlog"`는 steer + 지난 메시지 백로그 유지. `/stop`은 자식까지 캐스케이드 종료.
- Hermes: `/queue <prompt>`(다음 턴 대기), `/steer <prompt>`(다음 tool call 후 주입), `/background <prompt>`(백그라운드 턴), `/stop`(백그라운드 프로세스 종료). active session bypass: `agents, approve, background, commands, deny, help, new, profile, queue, restart, status, steer, stop, update`.
- nanoclaw: 큐 제어 슬래시 없음. `closeStdin` 선점으로 idleWaiting 컨테이너를 task 쪽으로 전환.

### 8.7 외부 이벤트 트리거
- OpenClaw: `hooks.{enabled, token, path, maxBodyBytes, mappings[], gmail.*}` 로 HTTP hook endpoint. `cron.{enabled, maxConcurrentRuns, sessionRetention, runLog.*, retry.*, failureAlert.*, failureDestination.*}` 로 스케줄.
- Hermes: `hermes webhook subscribe <NAME> --events ... --prompt ... [--hmac-secret S]` + `hermes cron create <SCHED> <PROMPT>`. cron 4가지 포맷(Duration, Interval `every 30m`, Cron 5필드, ISO timestamp). grace window `period/2` (min 120s, max 2h) 자동 catch-up.
- nanoclaw: `src/task-scheduler.ts`의 `computeNextRun`이 `cron | interval | once` 지원(`cron-parser`). task 사전 필터 스크립트 (`wakeAgent: bool` 반환으로 LLM 호출 여부 결정) — Hermes `--script` 철학과 유사.

---

## 9. 샌드박스

### 9.1 OpenClaw `sandbox.mode` × `scope`
- `agents.defaults.sandbox.mode`:
  - `"off"`: 샌드박스 없음(호스트에서 실행).
  - `"non-main"`: default 에이전트만 호스트, 나머지 전부 sandbox.
  - `"all"`: 전부 sandbox.
- `sandbox.scope`:
  - `"session"`: 세션마다 새 컨테이너.
  - `"agent"`: 에이전트별 영구 컨테이너(권장).
  - `"shared"`: 여러 세션 공유.
- `sandbox.backend`: `"docker" | "ssh" | "openshell"`.
- `workspaceAccess`: `"none" | "ro" | "rw"`. ro면 `/agent`에 read-only 마운트.
- `docker.*`: `image`(기본 `openclaw-sandbox:bookworm-slim`), `network`("none"|"bridge"), `capDrop`, `seccompProfile`, `apparmorProfile`, `memory`, `cpus`, `pidsLimit`, `ulimits.{nofile,nproc}` — 표준 Docker 리소스 제어 전부.
- `browser.*`: 별도 `openclaw-sandbox-browser:bookworm-slim` 이미지 + CDP 9222 + noVNC 6080.
- `prune.{idleHours, maxAgeDays}`: 24/7.
- 이미지 빌드: `scripts/sandbox-setup.sh`, `scripts/sandbox-browser-setup.sh`.
- **실제 격리 대상**: 모델 선택 아님, **tool 실행 환경만**. LLM 호출은 host에서.

### 9.2 nanoclaw 컨테이너
- **기본이자 유일한 모드**가 컨테이너 격리. 비활성화 옵션 없음.
- 런타임: Docker 또는 Apple Container (macOS).
- 이미지: `nanoclaw-agent:latest` (node:22-slim + Chromium + agent-browser + `@anthropic-ai/claude-code`).
- user: `USER node` (uid 1000), `--dangerously-skip-permissions`는 non-root에서만 허용.
- 마운트 경계: §5.2 및 `src/mount-security.ts`.
- 기본 차단 패턴: `.ssh, .gnupg, .gpg, .aws, .azure, .gcloud, .kube, .docker, credentials, .env, .netrc, .npmrc, .pypirc, id_rsa, id_ed25519, private_key, .secret`.
- Allowlist: `~/.config/nanoclaw/mount-allowlist.json` 프로젝트 루트 **외부**, 파일 미존재 → **fail-closed**(추가 마운트 전부 차단). 심볼릭 링크 resolve, traversal 거부, `nonMainReadOnly:true` 강제.
- Sender allowlist: `~/.config/nanoclaw/sender-allowlist.json`. 모드 `trigger`(기본) / `drop`. bot 메시지는 DB에서 제외.
- OneCLI Agent Vault: API 키를 컨테이너에 절대 안 넘김. HTTPS 아웃바운드 → OneCLI gateway → 자격증명 주입 → 포워드.
- Apple Container는 파일 마운트 불가 → `mount --bind`로 `.env` 쉐도잉.

### 9.3 Hermes OS 프로세스 수준
- `terminal.backend`: `local | docker | ssh | modal | singularity`.
- `docker_mount_cwd_to_workspace: false` 기본값 → 에이전트가 호스트 파일 수정하려면 명시 `true`.
- `docker_forward_env: ["GITHUB_TOKEN", "NPM_TOKEN"]` 식 whitelist.
- `docker_image: "nikolaik/python-nodejs:python3.11-nodejs20"` 기본.
- **LLM 호출 자체는 호스트 프로세스** — terminal 격리는 `run_terminal` 툴 수준에만 적용.
- `tools/approval.py`가 위험 명령(`rm -rf`, `sudo`, `curl|bash` 등) 감지 후 승인 요구. `/yolo`로 skip, `/approve session` / `/approve always`로 영속화.
- **강제 격리 없음** — 기본 `backend=local`은 그냥 호스트에서 subprocess. 샌드박스 성격이 OpenClaw/nanoclaw보다 약하다.

### 9.4 보안 모델 비교표
| 축 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| 격리 기본 | off | local | **컨테이너 강제** |
| 백엔드 | docker / ssh / openshell | local / docker / ssh / modal / singularity | docker / apple-container |
| 네트워크 제어 | `docker.network="none"\|"bridge"` | 미명시 | 허용 도메인 리스트(`.claude/settings.json.sandbox.network.allowedDomains`) |
| 자격증명 분리 | `agents/<id>/agent/auth-profiles.json` per-agent | credential pool, env | OneCLI Vault (컨테이너에서 키 안 보임) |
| seccomp/apparmor | 설정 가능 | 미명시 | Docker 기본 프로파일 |
| 파일 마운트 allowlist | `docker.binds[]` | `docker_mount_cwd_to_workspace` | `mount-allowlist.json` fail-closed |
| sender/peer 필터 | `session.dmScope`, `commands.allowFrom` | `GATEWAY_ALLOW_ALL_USERS`, `<PLATFORM>_ALLOWED_USERS` | `sender-allowlist.json` 모드 |
| 위험 명령 승인 | `nonInteractivePermissions`, `permissionMode` | `tools/approval.py` + `/approve` | `--dangerously-skip-permissions` + 컨테이너 경계 |

### 9.5 보안 우선순위 랭킹 (문서 기반 정성 판단)
1. **nanoclaw**: 컨테이너 강제 + OneCLI vault + sender/mount allowlist fail-closed. LLM 호출도 컨테이너 내부.
2. **OpenClaw**: per-agent sandbox + deny wins 도구 정책 + strict validation. 선택적으로 on.
3. **Hermes**: 위험 명령 승인 있지만 `terminal.backend=local`이 기본이라 강제 격리 약함. 프로파일 분리로 완화 가능.

### 9.6 per-agent 권한 차이
- OpenClaw: `agents.list[].tools.{allow, deny, elevated}` — 전역보다 **더 좁게만** 설정 가능. `elevated.{enabled, allowFrom.<channel>: string[]}`로 host shell 접근 제한. `byProvider.<provider|provider/model>.{allow,deny}`로 모델마다 추가 deny.
- Hermes: `hermes tools [list|disable|enable] [NAME...] [--platform PLAT]` — 플랫폼별 on/off. `_HERMES_CORE_TOOLS`는 항상 on.
- nanoclaw: 도구 종류는 Claude Code가 결정. 컨테이너 mount/sender allowlist가 실질 권한 경계.

### 9.7 자격증명 저장 위치
- OpenClaw: OAuth/API key `~/.openclaw/agents/<id>/agent/auth-profiles.json`, 채널 자격증명 `~/.openclaw/credentials/`. git 커밋 금지.
- Hermes: `~/.hermes/auth.json`(OAuth), `.env`(API key). `hermes auth add --label` 로 다중 인증 풀.
- nanoclaw: `.env`(기본), OneCLI secrets(Docker 모드), `src/credential-proxy.ts`(Apple Container 모드). `.env`는 프로젝트 루트 마운트에서 `/dev/null` 쉐도잉.

### 9.8 ACP 외부 하네스 권한 (OpenClaw 전용 함정)
- `plugins.entries.acpx.config.permissionMode`: `"approve-all" | "approve-reads" | "deny-all"` (기본 `approve-reads`).
- `nonInteractivePermissions`: `"fail" | "deny"` (기본 `fail` — ACP 세션은 TTY 없으므로 write/exec 권한 프롬프트가 뜨면 **세션 크래시**).
- 자동화 권장: `permissionMode: "approve-all"` + `nonInteractivePermissions: "deny"` 조합.
- 주의: 이 두 값은 **ACPX 하네스 수준**. OpenClaw의 exec approval / CLI backend vendor bypass와 다른 레이어다.

### 9.9 네트워크 경계
- OpenClaw sandbox: `docker.network: "none" | "bridge"` + `docker.dns[]`, `extraHosts[]`.
- Hermes: `network.force_ipv4: false` (config.yaml). 외부 도메인 제한 직접 제공 **미명시**.
- nanoclaw: `.claude/settings.json.sandbox.network.allowedDomains` — 현재 저장소 기본값 `["npm.registry.com", "us.i.posthog.com"]` 만. agent-browser/Playwright는 컨테이너 내부에서 모든 경로 접근 가능 — allowlist와 별개.

---

## 10. CLI 백엔드 + 게이트웨이 설정 + 유즈케이스 가이드

### 10.1 CLI 백엔드 역할
- **OpenClaw**: 자신이 ACP(Agent Client Protocol) **서버**로서 Codex CLI, Claude Code, Gemini CLI 같은 외부 코딩 하네스를 클라이언트로 받는다. `acp.backend`는 기본 `"acpx"`, `acp.allowedAgents`에 `claude, codex, copilot, cursor, droid, gemini, iflow, kilocode, kimi, kiro, openclaw, opencode, pi, qwen` 등이 화이트리스트. OpenClaw가 LLM을 직접 호출하지 않는 경로가 ACP 런타임. `acp.runtime.ttlMinutes`(기본 120) = ACP 세션 idle TTL.
- **Hermes**: 자체가 LLM을 호출하는 주체. provider 20+ 직접 지원(`openrouter`, `anthropic`, `openai-codex`, `copilot`, `gemini`, `zai`, `kimi-coding`, `minimax`, `nvidia`, `custom(lmstudio/ollama/vllm/llamacpp)`, `qwen-oauth` 등). MCP **클라이언트**로 외부 tool 서버 붙일 수 있고 `hermes mcp serve`로 자신을 MCP **서버**로도 노출.
- **nanoclaw**: 컨테이너 내부에서 **Claude Code CLI + Claude Agent SDK**를 돌린다. 호스트 Node는 오케스트레이션만. `.env`의 `CLAUDE_CODE_OAUTH_TOKEN` 또는 `ANTHROPIC_API_KEY` + OneCLI secret이 모델 접근 단일 채널.

### 10.2 백엔드 선택 기준표
| 조건 | 추천 | 이유 |
|---|---|---|
| Codex CLI / Claude Code 그대로 활용 | OpenClaw | ACP 서버로 받아 하네스가 워크스페이스·멀티에이전트 혜택 |
| 로컬 LLM(LM Studio / Ollama / vLLM) 혼용 | Hermes | `custom` provider, `base_url` 자유 |
| 일반 Claude Pro/Max OAuth만 | nanoclaw | `CLAUDE_CODE_OAUTH_TOKEN` 한 줄 |
| 여러 provider 로테이션 | Hermes | `hermes auth add --label` 로 credential pool |
| 자격증명을 에이전트에게 절대 안 보여줌 | nanoclaw | OneCLI Vault |
| 하나의 게이트웨이로 에이전트 12+명 | OpenClaw | 웨비나 예시 12명. 공식 상한 **미명시** |
| C 에이전트(인프라 감시) 독립 프로세스 | Hermes | Day 1 순수 Python 데몬이 더 얇지만 cron/alert 필요하면 Hermes 프로파일 분리 |

### 10.3 게이트웨이 핵심 설정

#### OpenClaw (`gateway.*`)
- `channelHealthCheckMinutes` — 채널 헬스체크 주기.
- `channelStaleEventThresholdMinutes` — 이 시간 이상 이벤트 없으면 stale 판정.
- `channelMaxRestartsPerHour` — 시간당 자동 재시작 한도 초과 시 중지.
- 그 외: `mode: "local" | "remote"`, `port` (기본 18789), `bind: "auto"|"loopback"|"lan"|"tailnet"|"custom"` (기본 loopback; Docker bridge 쓰면 loopback은 외부 접근 불가), `auth.{mode, token, password, rateLimit.*, trustedProxy.*}`, `tls.{enabled, autoGenerate, certPath, keyPath}`, `reload.{mode: "hybrid"|..., debounceMs, deferralTimeoutMs}` (기본 hybrid), `tools.{allow, deny}`(HTTP `/tools/invoke`만).
- 정확한 **기본값** (분 단위 숫자)은 docs에 직접 수치 노출이 없는 경우 **미명시**.

#### nanoclaw (env 기반)
- `POLL_INTERVAL=2000` (ms) — 메시지 폴링.
- `SCHEDULER_POLL_INTERVAL=60000` (ms) — 태스크 스케줄러.
- `IPC_POLL_INTERVAL=1000` (ms) — IPC 워처.
- `IDLE_TIMEOUT=1800000` (30분) — result 후 컨테이너 유지.
- `CONTAINER_TIMEOUT=1800000` (30분) — 컨테이너 최대 수명.
- `MAX_CONCURRENT_CONTAINERS=5`.
- `MAX_MESSAGES_PER_PROMPT=10`.
- `CONTAINER_MAX_OUTPUT_SIZE=10485760` (10MB).
- `ASSISTANT_NAME=Andy` (트리거 이름).
- `ONECLI_URL` — 자격증명 gateway.
- `TZ` — IANA 타임존.
- 재시도: `GroupQueue`의 `MAX_RETRIES=5`, `BASE_RETRY_MS=5000` 지수 백오프.

#### Hermes (`hermes gateway`)
- 설치: `hermes gateway install` (systemd user) 또는 `--system` (root systemd).
- `setup-token`: Linux 로그아웃 후 gateway 유지는 `sudo loginctl enable-linger $USER` — `hermes doctor`가 감지.
- 어댑터: `TelegramAdapter, DiscordAdapter, SlackAdapter, WhatsApp, Signal, Email, SMS, Matrix, Mattermost, HomeAssistant, DingTalk, Feishu, Wecom, Weixin, QQBot, BlueBubbles, Webhook`.
- 토큰 lock: `adapter.acquire_scoped_lock()` 로 profile 충돌 방지 (두 Hermes 인스턴스가 같은 bot token polling 방지).
- Human-delay: `HERMES_HUMAN_DELAY_MODE={off|natural|custom}`, `HERMES_HUMAN_DELAY_MIN_MS=800`, `MAX_MS=2500`.
- Gateway allow: `GATEWAY_ALLOW_ALL_USERS=false` (기본 deny — 실수 방지).
- 커맨드: `hermes gateway {run | start | stop | restart | status [--deep] [--json] | install | uninstall | setup | migrate-legacy}`. `--no-auto-stop`, `--drain-timeout N` 옵션.
- Session store: `SessionStore` 최대 128 AIAgent, idle TTL 1시간.
- cron은 gateway 내부 thread — gateway 죽으면 cron 중단 (`"Gateway is not running — jobs won't fire"` 경고).

### 10.4 교차 매핑표
| 역할 | OpenClaw | nanoclaw | Hermes |
|---|---|---|---|
| 채널 헬스체크 주기 | `channelHealthCheckMinutes` | 없음(어댑터별) | 미명시 |
| 태스크 스케줄러 폴링 | `cron.*` (별도) | `SCHEDULER_POLL_INTERVAL=60000ms` | cron thread tick (파일락 보호) |
| 동시 실행 상한 | `agents.defaults.maxConcurrent=4`, `subagents.maxConcurrent=8`, `acp.maxConcurrentSessions=8` | `MAX_CONCURRENT_CONTAINERS=5` | `_AGENT_CACHE_MAX_SIZE=128` |
| 유휴 종료 | `session.maintenance.*` + `acp.runtime.ttlMinutes=120` | `IDLE_TIMEOUT=30min` | `_AGENT_CACHE_IDLE_TTL_SECS=3600` |
| 메시지 배치 | `messages.inbound.debounceMs` | `MAX_MESSAGES_PER_PROMPT=10` | 미명시 |
| 재시작 상한 | `channelMaxRestartsPerHour` | 없음 | 미명시 |
| config 핫리로드 | `gateway.reload.{mode:"hybrid",debounceMs}` | 없음(파일 수정 → 재시작) | `/reload`, `/reload-mcp` |
| 데몬화 | `openclaw gateway restart` | launchd/systemd/WSL fallback | `hermes gateway install [--system]` |

### 10.5 유즈케이스별 하네스 선택

#### UC1. 1인 개인용 봇
- **추천**: Hermes.
- **근거**: 프로파일 + cron + 40+ 슬래시 + 20+ provider를 CLI 한 줄로 쓸 수 있어 설정 비용 최저. `hermes` 단독 TUI도 가능.

#### UC2. 팀 내부 다채널 (WhatsApp + Slack + Telegram 혼합)
- **추천**: nanoclaw.
- **근거**: 채널 추가가 `skill/*` 브랜치 merge 한 줄 (`/add-whatsapp`, `/add-slack` 등). 그룹=컨테이너 모델로 팀별 격리 자연스럽고 sender-allowlist로 권한 분리.

#### UC3. 연구용·토큰 최적
- **추천**: OpenClaw.
- **근거**: `subagents.model` / `subagents.thinking` / `imageMaxDimensionPx` / `contextPruning.cache-ttl` 등 토큰 사다리 knob이 가장 많고, `sessions_spawn` 기반 다중 에이전트 + announce 파일 통신으로 ARCHITECTURE §4 데이터=md/알림=Slack 원칙 구현에 최적.

#### UC4. 샌드박스 필수 고보안
- **추천**: nanoclaw.
- **근거**: 컨테이너 강제 + OneCLI Vault(에이전트에 키 노출 0) + mount-allowlist fail-closed + sender-allowlist. LLM 호출도 컨테이너 안.

#### UC5. 여러 LLM 실험
- **추천**: Hermes.
- **근거**: `hermes model <name> --provider <p>` 로 20+ provider 즉시 스위치, credential pool로 다중 키 rotation, OpenRouter `provider_routing`으로 정책 지정, 로컬(LM Studio/Ollama/vLLM/llamacpp)까지 `custom` alias로 통합.

#### UC6. ARCHITECTURE B/A/C/D 구현
- **추천 조합**: OpenClaw(B, A1~A4, D) + Hermes 또는 Python 데몬(C).
- **근거**: B/A/D는 공유 워크스페이스 + `sessions_spawn` + announce 파일로 파일 기반 비동기 통신 최적. C는 OpenClaw가 깨질 때 살아야 하므로 **반드시 바깥 프로세스**. C에 cron/alert/다양한 provider가 필요하면 Hermes 프로파일(`hermes -p c-agent`)로 토큰 충돌 없이 분리. 단순 감시만이면 Day 1은 Python 데몬.

### 10.6 병행 운영 시 주의
- **같은 Telegram bot token**을 두 프레임워크에서 동시에 polling하면 Telegram이 한쪽을 drop. OpenClaw와 Hermes를 동시에 돌릴 땐 봇을 따로 만들거나 한쪽을 disable.
- **Hermes profile 분리**: `hermes -p c-agent` → `HERMES_HOME=~/.hermes/profiles/c-agent` 완전 격리. OpenClaw와 세션/메모리 충돌 제로.
- **nanoclaw는 단일 인스턴스 전제** — 같은 호스트에서 두 인스턴스 돌리면 `GroupQueue` 파일락/DB 충돌 (검증은 **미명시**).
- **같은 디렉토리 공유 금지**: OpenClaw `~/.openclaw/agents/<id>/`를 에이전트끼리 공유하면 auth/session 충돌. nanoclaw도 그룹 폴더 공유는 `resolveGroupFolderPath`가 traversal 방지하지만 권장 안 함.
- **config strict validation** 차이: OpenClaw는 unknown key 1개로 게이트웨이 부팅 실패. Hermes는 `hermes config migrate`로 필드 추가. nanoclaw는 `.env` 누락 키는 기본값으로 fallback.

### 10.7 세 하네스를 역할별로 조합 (권장 조합 예)
| 역할 | 컴포넌트 선택 |
|---|---|
| 메인 운영(B + A들) | OpenClaw 또는 nanoclaw 택1 |
| C(인프라 감시, 반드시 바깥) | Hermes 프로파일 or Python 데몬 |
| D(대시보드/리포트) | OpenClaw 독립 에이전트(Haiku) or Hermes cron job |
| 코드 편집 하네스 연결 | OpenClaw ACP + Claude Code/Codex CLI |
| 로컬 LLM 실험 라인 | Hermes `custom` provider |

---

## 11. 전체 미명시 목록

다음 항목은 본 문서 작성 기준 로컬 소스(`01/04c/05/06` + ARCHITECTURE)에서 **수치/동작이 명시되지 않은** 것들. 사용 전 코드/공식 docs 재확인 필요.

- OpenClaw `gateway.channelHealthCheckMinutes` / `channelStaleEventThresholdMinutes` / `channelMaxRestartsPerHour`의 **기본값**
- OpenClaw `session.maintenance.visibility` 필드 존재 여부
- OpenClaw LLM rate-limit / network / auth 에러별 재시도 횟수·백오프
- OpenClaw 독립 에이전트 **개수 상한** (웨비나 12명 운영, 공식 상한 미명시)
- OpenClaw `agentToAgent.maxPingPongTurns` 기본값 (허용 범위 0~5만 명시)
- Hermes TUI / CLI 입력 키바인딩의 확정된 표
- Hermes 세션 스토어 **자동 주기 pruning** 존재 여부
- Hermes 어댑터 연결 실패 시 재연결 정책
- Hermes 세션 내 동시 호출 방어 정책(한 세션 내)
- Hermes Webhook HMAC 헤더명 확정치(`X-Hub-Signature-256` / `X-Hermes-Signature` 어느 쪽인지)
- Hermes 스트리밍 `stream=True` 여부 / 세부 프로토콜
- Hermes MCP tool namespace 구분자 확정치 (추정 `<server_name>__<tool_name>`)
- Hermes batch 서브커맨드 존재 여부 (`batch_runner.py` 가 top-level인지)
- Hermes 스킬 자동 생성 트리거 조건
- Hermes 채널별 메시지 길이 제한 / 세부 쪼개기 상수
- Hermes tool loop detection 정책
- nanoclaw "변화 없으면 무음" 패턴 존재 여부
- nanoclaw `/add-macos-statusbar` 단축키
- nanoclaw `ohmyclaw` 연동 여부 (저장소에 관련 코드 없음)
- nanoclaw `.env.example` 전체 내용(소스 확인 때 본문 0 bytes 반환 가능성)
- nanoclaw package.json `bin` 엔트리 존재 여부
- 세 하네스 공통: 각 채널 SDK의 **정확한** 메시지 길이 상한 (Telegram 4096, Slack 40000, Discord 2000, WhatsApp 65536은 통념값; 바이트 카운팅 방식은 각 SDK 문서)

---

## 12. 공통 운영 체크리스트

세 하네스 어느 쪽을 선택해도 주기적으로 확인할 항목.

### 12.1 일일
- (공통) 자격증명 만료 임박 체크 (`~/.claude/.credentials.json`은 수 시간, Telegram bot token은 영구, Claude OAuth는 `CLAUDE_CODE_OAUTH_TOKEN` 장기).
- (OpenClaw) `openclaw health --json` → `.ok == true`, `openclaw status --deep`.
- (Hermes) `hermes status --json`, `hermes doctor`.
- (nanoclaw) `logs/nanoclaw.error.log` 스캔, `groups/<f>/logs/container-*.log` 신규 오류.

### 12.2 주간
- (공통) 세션 스토어 크기 추이. 급증 시 retention 정책 재검토.
- (OpenClaw) `openclaw sessions --all-agents --active 120 --json`.
- (Hermes) `hermes sessions stats`, `hermes insights --days 7`.
- (nanoclaw) `./scripts/cleanup-sessions.sh --dry-run`로 cleanup 대상 예측.

### 12.3 config 변경 시
- (OpenClaw) **수정 전 `git commit` 필수**. 저장 후 `openclaw doctor`. 문제 시 `git revert` + `openclaw gateway restart`.
- (Hermes) `hermes config check` 후 `hermes config edit`. migration 필요 시 `hermes config migrate`.
- (nanoclaw) `.env` 수정 후 서비스 재시작 (launchd `launchctl kickstart -k`, systemd `systemctl --user restart nanoclaw`).

### 12.4 보안 점검
- (공통) 각 하네스가 열어둔 포트 확인 (OpenClaw 18789, Hermes gateway, nanoclaw MCP stdio).
- (OpenClaw) `gateway.bind: "loopback"` 유지 여부.
- (Hermes) `GATEWAY_ALLOW_ALL_USERS=false` 유지, `<PLATFORM>_ALLOWED_USERS` 명시.
- (nanoclaw) `sender-allowlist.json` 모드가 `trigger` / `drop` 맞게 설정됐는지, `mount-allowlist.json`이 프로젝트 루트 **바깥**에 있는지 (fail-closed 조건).

---

## 13. 닫는 요약

- **에이전트 루프**는 셋 다 같은 뼈대지만 **LLM 호출 위치**(OpenClaw/Hermes: 호스트, nanoclaw: 컨테이너)와 **컨텍스트 주입 철학**(OpenClaw: 파일 다중 계층 + main-only MEMORY, Hermes: 1회 cached + Honcho prefetch, nanoclaw: CLAUDE.md 계층 + 매 컨테이너 빌드)이 근본적으로 다르다.
- **컨텍스트 엔진**은 OpenClaw가 `/compact` + cache-ttl + QMD 3축, Hermes는 threshold 기반 자동 + Honcho dialectic, nanoclaw는 SDK `/compact` 포워딩만.
- **세션 pruning**은 OpenClaw가 정책 선언형으로 가장 세밀, nanoclaw는 24h 고정 + 활성 집합 교차, Hermes는 수동 CLI 위주.
- **위임**은 OpenClaw `sessions_spawn`(SOUL 미주입 함정), Hermes `delegate_tool`(model override 자유), nanoclaw는 "그룹 간 IPC"로 비동기.
- **스트리밍**은 OpenClaw `acp.stream.*`이 가장 세밀, Hermes는 human-delay, nanoclaw는 result 이벤트 단위.
- **명령 큐**는 nanoclaw `GroupQueue` 선점·양보·retryCount가 가장 구체적, OpenClaw는 선언적 상한 3층(에이전트/서브/ACP), Hermes는 세션 캐시 + cron 파일락.
- **샌드박스**는 nanoclaw가 컨테이너 강제로 가장 강, OpenClaw는 선택적, Hermes는 terminal.backend 수준(기본 local).
- **유즈케이스별**: 개인/멀티 LLM → Hermes, 팀 다채널/고보안 → nanoclaw, 연구·토큰 최적·ARCHITECTURE B/A/D → OpenClaw, C는 바깥 독립 프로세스.

한 문장 요약: **OpenClaw는 "오케스트레이터 + ACP 허브", Hermes는 "만능 개인 에이전트 + cron/routine", nanoclaw는 "컨테이너 강제 + 채널 중심 팀 봇"** 이다. 이 세 가지 정체성의 차이가 위 10개 섹션의 모든 세부 차이를 낳는다.

### 13.1 다음 단계 참고 문서
- ACP 바인딩 함정 / `sessions_spawn` 동작 → `01_openclaw_core.md`.
- 전체 `openclaw.json` 섹션별 의미·기본값 → `04c_openclaw_config_usecases.md`.
- Hermes CLI/슬래시/cron 상세 → `05_hermes_harness.md`.
- nanoclaw 그룹·컨테이너·OneCLI → `06_harness_nanoclaw.md`.
- ARCHITECTURE B/A/C/D 설계 원칙 → `ARCHITECTURE.md` §1~§10.
