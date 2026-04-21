# 자가 검증 질문지 — study/ 이해도 점검

> 사용법: 질문을 먼저 읽고 **혼자 답해보고**, 아래 `정답` 블록을 열어 비교. 틀린 문항은 해당 파일·줄 표시를 따라가서 복습.
> 점수: 각 섹션 8문제. 6점 이상이면 "그 섹션은 OK", 5점 이하면 재독 권장.

---

## 섹션 1. 기본 개념 (03·07a·07b 기반)

### 1-1. 스킬과 스크립트의 본질적 차이는?
<details><summary>정답</summary>
스킬은 LLM이 실행하는 패키징된 루틴(프롬프트+도구+리소스, 토큰 소비). 스크립트는 LLM 없이 실행되는 확정 로직(0 토큰). ARCHITECTURE의 졸업 사다리에서 "반복 패턴이 확정되면 스킬 → 스크립트로 졸업"시키는 흐름의 근거.
→ `07a_cross_protocols.md §1`
</details>

### 1-2. `sessions_spawn`과 `sessions_send`의 차이를 한 줄로.
<details><summary>정답</summary>
spawn = 새 자식 세션 생성(비동기 fire-and-forget, `agent:<id>:subagent:<uuid>`). send = 기존 세션에 메시지 주입(옵션으로 reply-back 5턴). 목적이 다르다 — 새 작업이면 spawn, 진행 중 세션에 추가 지시면 send.
→ `07a_cross_protocols.md §2`, `04b2_openclaw_context_memory.md §4`
</details>

### 1-3. MCP와 ACP의 차이를 20초 안에 설명.
<details><summary>정답</summary>
MCP(Model Context Protocol) = 도구·데이터 소스 서버 프로토콜. OpenClaw는 MCP 클라이언트 역할.
ACP(Agent Client Protocol) = 외부 코딩 CLI(Codex/Claude Code/Gemini CLI)가 상위 에이전트에 연결되는 프로토콜. OpenClaw는 ACP 서버 역할로 Codex 등을 받을 수 있음.
웨비나 한국어 "ACP"는 공식 용어와 다르니 문맥 주의.
→ `01_openclaw_core.md §1`, `07a_cross_protocols.md §3`
</details>

### 1-4. 서브에이전트에 SOUL.md가 주입되지 **않는다**는 사실의 실전 의미는?
<details><summary>정답</summary>
페르소나·톤 일관성이 필요한 도메인 전문가(A1, A2...)는 **반드시 독립 에이전트**로 만들어야 한다. 서브에이전트는 `AGENTS.md + TOOLS.md`만 받으므로 일회성 병렬 작업·리뷰 루프에만 적합.
→ `01_openclaw_core.md §2`, `04b1_openclaw_gateway_loop.md`
</details>

### 1-5. `sessions_spawn`은 왜 "fire-and-forget"이고, 결과는 어떻게 받나?
<details><summary>정답</summary>
spawn 호출은 즉시 `{accepted, runId, childSessionKey}` 반환. 결과는 두 가지 경로 — (1) 자식의 announce step이 부모 채널에 요약 post(best-effort, 재시작 시 유실 가능), (2) 부모가 `sessions_yield`로 자식 완료 이벤트 대기. 폴링 루프(`sessions_list` 반복)는 docs가 명시 금지.
→ `04b2_openclaw_context_memory.md §4`, `01_openclaw_core.md §3`
</details>

### 1-6. 웨비나 "바인딩(A1 영구)"과 공식 docs "ACP binding"의 관계, 그리고 왜 쓰지 말라고 했나?
<details><summary>정답</summary>
웨비나의 "A1 영구 바인딩"은 `bindings[].type: "acp" + mode: "persistent"`에 가까움. 쓰지 말라는 이유 — 그 세션은 외부 하네스(Codex 등)에 고정되어 **OpenClaw 자체 툴 접근 불가**. 라우팅 바인딩(`openclaw agents bind`)은 써도 OK, ACP 바인딩은 피한다.
→ `01_openclaw_core.md §3c`
</details>

### 1-7. 토큰 사다리에서 "로컬 LLM" 단계는 어떤 작업에 넣나?
<details><summary>정답</summary>
Haiku급 난이도인 반복·확정된 작업 — 분류, 태깅, 요약, 번역. 이 4가지가 Day 60+에 로컬로 졸업 1순위. 한국어 품질 때문에 qwen3-30b나 gemma3-27b 추천.
→ `09b_local_llm.md §3·§10`
</details>

### 1-8. "그룹"이라는 개념이 가장 명시적인 하네스는?
<details><summary>정답</summary>
**nanoclaw**. chat JID별로 독립 워크스페이스+CLAUDE.md+컨테이너를 가진다. OpenClaw는 "agent workspace + binding"으로 분산되어 있고, Hermes는 peer 단위라 그룹 개념이 약하다.
→ `07a_cross_protocols.md §6`, `06_harness_nanoclaw.md §4.1`
</details>

---

## 섹션 2. OpenClaw 실전 (01·04 시리즈)

### 2-1. `openclaw agents add` 명령에서 workspace 경로를 명시하지 않으면 어디에 생기나? 공유해도 되나?
<details><summary>정답</summary>
기본 `~/.openclaw/workspaces/workspace-<name>/` (최근)이나 `~/.openclaw/workspace-<name>/`. **에이전트별 `agentDir`은 절대 공유하면 안 됨** — auth/session 충돌 발생. 워크스페이스 폴더는 격리되어야 함.
→ `01_openclaw_core.md §1`, `04a_openclaw_cli_slash.md`
</details>

### 2-2. `session.dmScope`를 "per-channel-peer"로 안 설정하면 무슨 일이 벌어지나?
<details><summary>정답</summary>
기본값 `"main"`이면 Alice가 보낸 DM을 Bob이 볼 수 있다. 반드시 `per-channel-peer`로 설정해야 DM 격리. Day 1 필수 설정.
→ `01_openclaw_core.md §1c`, `12_day1_checklist.md §2`
</details>

### 2-3. 서브에이전트 동시 실행 기본 상한 몇 개? 중첩 깊이는?
<details><summary>정답</summary>
`agents.defaults.subagents.maxConcurrent: 8`, `maxSpawnDepth: 1`(기본, 최대 5), `maxChildrenPerAgent: 5`. ACP lane은 별도로 `acp.maxConcurrentSessions: 8`. B가 A에 또 spawn시키려면 `maxSpawnDepth: 2` 필요.
→ `04b2_openclaw_context_memory.md §4`, `04c_openclaw_config_usecases.md §2`
</details>

### 2-4. `openclaw.json`에 오타 냈는데 게이트웨이가 안 뜰 때 복구 순서?
<details><summary>정답</summary>
1. `openclaw doctor [--fix]` 로 자동 수리 시도
2. 안 되면 `git revert HEAD`로 이전 config로 복귀
3. `openclaw gateway restart`
부팅 실패 상태에서도 `doctor`, `logs`, `health`, `status`는 동작. C 데몬이 자동으로 이 루프를 돌게 하면 Day 1부터 안전망 확보.
→ `01_openclaw_core.md §5·§8`, `12_day1_checklist.md §9`
</details>

### 2-5. `tools.allow`와 `tools.deny`가 동시에 있으면 어느 쪽이 이기나?
<details><summary>정답</summary>
**deny가 이긴다**. 즉 allow 리스트에 있어도 deny에도 있으면 거부. allow 지정 시 allow-only 모드로 동작(그 외는 암묵적 deny). 보안상 deny가 기본 방어선.
→ `01_openclaw_core.md §5a`, `10c_security_audit.md §3`
</details>

### 2-6. B가 A1을 부를 수 있게 하려면 어느 설정 추가?
<details><summary>정답</summary>
`agents.list[b].subagents.allowAgents: ["a1"]`. 기본값은 요청자 자신만 허용이므로 명시 필수. `["*"]`로 모두 허용 가능하지만 보안상 명시 권장.
→ `01_openclaw_core.md §3a`, `12_day1_checklist.md §5.1`
</details>

### 2-7. 세션 daily reset은 기본 몇 시? 어떻게 바꾸나?
<details><summary>정답</summary>
로컬 **4:00 AM** 자동 초기화. 수동은 `/new`, `/reset`. idle 기반으로 바꾸려면 `session.reset.idleMinutes: <N>` 설정.
→ `01_openclaw_core.md §1c`
</details>

### 2-8. Anthropic prompt caching이 활성화되려면 OpenClaw 설정은?
<details><summary>정답</summary>
`agents.defaults.contextPruning.mode: "cache-ttl"` — Anthropic OAuth profile이면 기본 ON. 캐시 히트 조건 만족하려면 static 프롬프트(team_dna/SOUL/AGENTS)가 앞에 배치돼야 함.
→ `04b2_openclaw_context_memory.md §1`, `08c_prompt_caching.md §5`
</details>

---

## 섹션 3. Hermes (05)

### 3-1. Hermes를 설치하고 처음 띄우는 명령은?
<details><summary>정답</summary>
`pip install hermes-agent` → `hermes` 실행(TUI). 게이트웨이 모드는 `hermes gateway start`. Python 3.11+, `~/.hermes/` 생성.
→ `05_hermes_harness.md §1·§2`
</details>

### 3-2. Hermes의 `[SILENT]` 패턴은 뭐하는 것?
<details><summary>정답</summary>
cron 루틴에서 이상 없으면 알림 안 보내는 패턴. "서비스 정상"처럼 매번 알리면 피곤하니, 결과에 `[SILENT]`가 포함되면 deliver 채널로 안 내보냄. "조용한 모니터" 구현.
→ `05_hermes_harness.md §4`
</details>

### 3-3. `hermes claw migrate`로 가져오는 게 뭐고, 안 가져오는 게 뭐?
<details><summary>정답</summary>
가져옴: OpenClaw의 SOUL.md, skills, AGENTS.md, API 키, messaging 설정 → `~/.hermes/`로 흡수.
안 가져옴: 세션 JSONL 전체, OpenClaw config 전체 (migration 후 재구성).
→ `05_hermes_harness.md §14`, `03_hermes_for_C.md §1`
</details>

### 3-4. Hermes가 대체 "OpenClaw 대체재"냐 "보완재"냐?
<details><summary>정답</summary>
둘 다 가능. `claw migrate`는 **대체** 뉘앙스지만, ARCHITECTURE에서는 C(바깥 감시자)의 **알림·cron·모델 스위치 레이어**로 흡수하는 **보완** 방식이 권장. 코어 C 로직은 Python 데몬으로 두고 Hermes는 얇은 래퍼.
→ `03_hermes_for_C.md §4`
</details>

### 3-5. `hermes cron` + `--deliver slack` + `--script`로 뭘 하는 패턴?
<details><summary>정답</summary>
주기적 모니터. 파이썬 스크립트가 먼저 실행되어 결과 가공, Hermes 에이전트가 해석·요약, Slack으로 발송. 이상 없으면 `[SILENT]`로 조용히. C 데몬의 알림 레이어로 쓰기 좋음.
→ `05_hermes_harness.md §4`
</details>

### 3-6. Honcho의 peer memory가 OpenClaw QMD와 다른 결정적 특징?
<details><summary>정답</summary>
Honcho는 **dialectic model** — 각 peer가 다른 peer를 "어떻게 이해하는지" 표현을 저장. 관계 중심. QMD는 파일 기반 키워드 검색, peer 관계 모델 없음. 사용자 프로필을 오래 기억하는 데는 Honcho가 강하다.
→ `11b_honcho.md §7`
</details>

### 3-7. Hermes에 Ollama 로컬 LLM 붙이려면 어디 설정?
<details><summary>정답</summary>
`hermes model set <model>` 명령으로 스위치, `.env`에 `OLLAMA_HOST` 설정. 모델별 endpoint는 OpenAI 호환 `/v1/chat/completions`. 코드 수정 없이 프로바이더 전환.
→ `05_hermes_harness.md §12`
</details>

### 3-8. Hermes 세션 스토어 백엔드?
<details><summary>정답</summary>
SQLite FTS5. 전문 검색 가능. pruning 방식은 **미명시** — docs 재확인 필요.
→ `05_hermes_harness.md §11`
</details>

---

## 섹션 4. nanoclaw (06)

### 4-1. `/setup`이 첫 단계에서 확인하는 git 상태 3가지 케이스는?
<details><summary>정답</summary>
A: `origin`이 upstream(`qwibitai/nanoclaw`)인 경우 → fork 권장.
B: `origin`=fork, `upstream` 없음 → upstream 추가.
C: 둘 다 있음 → 그대로 진행.
→ `06_harness_nanoclaw.md §1.3`
</details>

### 4-2. `/add-telegram-swarm` 전제 조건은?
<details><summary>정답</summary>
먼저 `/add-telegram`이 적용돼 있어야 함(`src/telegram.ts` 존재). 여러 bot identity를 BotFather에 3-5개 생성, Group Privacy Off, MCP `send_message`의 `sender` 파라미터로 역할별 봇 배정(라운드로빈).
→ `06_harness_nanoclaw.md §3.1`
</details>

### 4-3. `GroupQueue.enqueueMessageCheck` vs `enqueueTask` 우선순위?
<details><summary>정답</summary>
**Task > Message**. drain 시 우선 태스크부터 처리. 태스크는 SQLite에서 재발견되지 않기 때문(한 번 놓치면 다음 cron까지 대기).
→ `06_harness_nanoclaw.md §4.4`
</details>

### 4-4. main 그룹이 non-main 그룹과 다르게 갖는 권한 3가지?
<details><summary>정답</summary>
1. `/workspace/project` ro 마운트 → SQLite 직접 쿼리
2. 다른 그룹에 메시지 송신, 다른 그룹 tasks 스케줄
3. 전역 메모리(`groups/global/CLAUDE.md`) 쓰기, 그룹 등록/해제
→ `06_harness_nanoclaw.md §9.7`
</details>

### 4-5. 컨테이너에서 세션 디렉토리가 `/root/.claude`가 아니라 `/home/node/.claude`인 이유?
<details><summary>정답</summary>
Dockerfile이 `USER node` (uid 1000)로 non-root 실행. `--dangerously-skip-permissions`가 root에서 거부되기 때문에 반드시 non-root. 잘못 마운트하면 세션 resume 무한 실패.
→ `06_harness_nanoclaw.md §9.1`
</details>

### 4-6. Docker와 Apple Container의 마운트 문법 차이?
<details><summary>정답</summary>
Docker: `-v host:container[:ro]`
Apple Container: ro는 반드시 `--mount type=bind,source=...,target=...,readonly`
`.env` 쉐도잉도 Docker는 `/dev/null` 파일 마운트 가능, Apple은 `mount --bind`로.
→ `06_harness_nanoclaw.md §4.3`
</details>

### 4-7. OneCLI Agent Vault가 해결하는 보안 문제?
<details><summary>정답</summary>
컨테이너(에이전트)가 **실제 API 키를 전혀 못 봄**. OneCLI gateway가 아웃바운드 HTTPS를 가로채 host/path 매칭으로 자격증명 주입 후 포워딩. 에이전트는 env/stdin/file/`/proc` 어디서도 원본 키 접근 불가.
→ `06_harness_nanoclaw.md §6.6`
</details>

### 4-8. `<internal>...</internal>` 태그의 역할?
<details><summary>정답</summary>
에이전트가 로깅용으로만 쓰고 사용자에게 송신 안 할 내용을 담는 태그. `src/index.ts::processGroupMessages`에서 정규식 제거 후 채널 발송. `send_message`로 이미 보낸 내용의 recap을 숨길 때.
→ `06_harness_nanoclaw.md §9.10`
</details>

---

## 섹션 5. 운영·보안 (08·10)

### 5-1. 프롬프트 캐시 히트율이 50% 미만이면 보통 어디서 잘못됐나?
<details><summary>정답</summary>
동적 내용(타임스탬프, 최근 turn, coaching/daily)이 static 블록 앞에 섞였을 가능성. 순서를 `team_dna → SOUL → AGENTS → USER → memory → coaching(동적)`로 정렬. breakpoint 위치 확인.
→ `08c_prompt_caching.md §6·§8`
</details>

### 5-2. systemd user unit이 로그아웃 후 멈추지 않게 하려면?
<details><summary>정답</summary>
`sudo loginctl enable-linger $USER`. 이게 없으면 사용자 세션이 끝날 때 user instance가 shutdown.
→ `08d_systemd_daemon.md §3`
</details>

### 5-3. C 데몬이 `openclaw.json`을 rollback할 때 git 명령?
<details><summary>정답</summary>
`git -C <config-repo> revert --no-edit HEAD`. merge 커밋이면 `-m 1` 필요. 이후 `openclaw gateway restart`. rollback 실패 시 Slack DM 알림.
→ `12_day1_checklist.md §9.2`, `10a_git_workflow.md §3`
</details>

### 5-4. Claude Agent SDK의 `settingSources: ['project']`가 하는 일?
<details><summary>정답</summary>
Claude Code settings.json + CLAUDE.md/AGENTS.md 자동 로드. 명시하지 않으면 기본 주입 안 됨. nanoclaw는 이걸 써서 `../CLAUDE.md`와 `./CLAUDE.md`가 자동으로 들어간다.
→ `08a_agent_sdk.md §3`, `06_harness_nanoclaw.md §6.3`
</details>

### 5-5. MCP 서버의 3가지 타입(Resources/Prompts/Tools) 차이?
<details><summary>정답</summary>
Resources: 읽기 전용 데이터(파일, URL 등). Prompts: 재사용 가능한 프롬프트 템플릿. Tools: 실행 가능한 함수(읽기/쓰기/액션). C의 커스텀 MCP 서버에서는 Tools 위주로 설계(read_session_usage, health_check 등).
→ `08b_mcp_server.md §3·§5`
</details>

### 5-6. 멀티에이전트 spawn storm을 예방하는 구조적 규칙?
<details><summary>정답</summary>
**A 에이전트는 원칙적으로 `subagents.allowAgents: []`로 설정** — 남을 못 부르게 한다. 스폰 권한은 B에 집중. `maxSpawnDepth: 2` 상한. C가 `/subagents list` 모니터링하며 임계치 초과 시 `/stop`.
→ `10d_failure_cases.md §1`, `10c_security_audit.md §7`
</details>

### 5-7. SOUL.md 작성 핵심 3요소?
<details><summary>정답</summary>
1. "is" — 역할·전문성 (1-2줄)
2. "does" — 톤·출력 포맷 규칙 (3-5줄)
3. "doesn't" — 레드라인 (2-3줄)
총 5-10줄. 구체 예시 1개 포함.
→ `10b_agent_prompting.md §2`
</details>

### 5-8. 비상 대응 — 의심 에이전트 즉시 격리하는 4단계?
<details><summary>정답</summary>
1. `/stop` — 현재 세션 + 자식 캐스케이드 종료
2. `openclaw agents delete <id>` (soft, 휴지통으로)
3. credential rotate (해당 에이전트가 썼을 수 있는 것)
4. 세션 JSONL을 `archive/incidents/`로 이동 + 5whys 분석
→ `10c_security_audit.md §10`
</details>

---

## 섹션 6. 비용·모니터링 (09e·13)

### 6-1. ARCHITECTURE "Day 30 + 캐시 최적화" 가정 월 비용 대략?
<details><summary>정답</summary>
약 $220/월 (약 30만 원). B+A1~A4+C+D, Sonnet 주력, 캐시 히트율 75% 가정.
→ `13_cost_model.md §3`
</details>

### 6-2. 세션 JSONL에서 캐시 히트율을 계산하는 공식?
<details><summary>정답</summary>
`cache_read_input_tokens / (input_tokens + cache_read_input_tokens + cache_creation_input_tokens)`
70% 이상이면 잘 설계된 상태. 50% 미만이면 프롬프트 구조 재검토.
→ `09e_cost_accounting.md §4`, `13_cost_model.md §7`
</details>

### 6-3. 가장 효과 큰 비용 절감 레버 2개?
<details><summary>정답</summary>
1. 프롬프트 캐싱 활성화 (영향 60%+)
2. 서브에이전트 Haiku 강등 (영향 30-40%)
순위대로: 캐시 → Haiku 강등 → /compact+RAG → 이미지 축소 → 로컬 LLM → Pro/Max OAuth 대체.
→ `13_cost_model.md §6`
</details>

### 6-4. `cache_creation_input_tokens`와 `cache_read_input_tokens` 중 비싼 것?
<details><summary>정답</summary>
**Creation이 비싸다** (1.25x input 단가). Read는 싸다(0.1x input 단가). 그래서 "캐시 한 번 만들고 여러 턴 재사용"이 이득. 5분(기본) TTL 내에 턴 반복되어야 수익.
→ `08c_prompt_caching.md §1·§4`
</details>

### 6-5. 웨비나 화자 "하루 1억 토큰" 시나리오의 월 추정 비용?
<details><summary>정답</summary>
월 약 $12,430(1,700만 원). 실제는 Pro/Max 구독으로 상당 부분 cover되어 체감 비용은 다를 수 있음.
→ `13_cost_model.md §4`
</details>

### 6-6. C가 매일 자동 수집해야 할 핵심 지표 3개?
<details><summary>정답</summary>
1. 에이전트별 input/output/cache 토큰
2. 캐시 히트율
3. 이상치 (지난 7일 평균의 2σ 초과 여부)
→ `09e_cost_accounting.md §4·§5`
</details>

### 6-7. Opus 4.7 output과 Haiku 4.5 output의 단가 비율은?
<details><summary>정답</summary>
**15배**. Opus $75/M vs Haiku $5/M. 그래서 "이 작업 정말 Opus 필요?" 질문이 중요. C가 강등 제안하는 기준이 이 비율.
→ `13_cost_model.md §1`
</details>

### 6-8. Pro/Max OAuth와 API 키 병행의 전략?
<details><summary>정답</summary>
Pro/Max 구독 한도 내 우선 사용, 한도 초과 시 `ANTHROPIC_API_KEY`로 자동 fallback. 환경변수 두 개 동시 설정. 다만 rate limit 체계가 다르니 모니터링 별도.
→ `13_cost_model.md §6.6`
</details>

---

## 섹션 7. 전송 모드 (14 + 분산된 내용)

### 7-1. Slack Socket Mode가 webhook Events API보다 좋은 경우?
<details><summary>정답</summary>
공인 HTTPS endpoint가 없거나(로컬·방화벽 뒤), 빠른 개발이 필요할 때. WebSocket이 Slack → 내 프로세스 방향으로 연결되어 들어오므로 내 쪽 endpoint 불필요. Enterprise Grid에서는 승인 어려울 수 있음이 단점.
→ `09c_slack_ops.md §1`
</details>

### 7-2. Telegram에서 long polling vs webhook 결정 기준?
<details><summary>정답</summary>
공인 HTTPS 있나? → yes면 webhook(효율 좋음), no면 long polling(개발·소규모). 하이브리드 — 개발 long polling, 프로덕션 webhook.
→ `09d_telegram_ops.md §7`
</details>

### 7-3. MCP의 3가지 전송 방식?
<details><summary>정답</summary>
1. stdio (로컬 자식 프로세스, 가장 안전·기본)
2. HTTP+SSE (원격 MCP 서버, SSE로 서버→클라 이벤트)
3. Streamable HTTP (최신, SSE 대체 중)
→ `08b_mcp_server.md`, `14_transport_modes.md §8`
</details>

### 7-4. webhook 보안 3요소?
<details><summary>정답</summary>
1. HMAC 서명 검증 (request body + timestamp + secret)
2. IP allowlist (Slack·GitHub 등 발신지)
3. replay 방어 (timestamp TTL, nonce)
→ `14_transport_modes.md §3`
</details>

### 7-5. B↔A가 파일 IPC로 통신할 때의 atomic write 패턴?
<details><summary>정답</summary>
temp 파일에 쓰고 원자적 `rename`. 중간 상태의 부분 읽기를 방지. nanoclaw `/workspace/ipc/input/<ts>-<rand>.json`이 이 패턴. 파일 watcher는 `CLOSE_WRITE`나 `MOVED_TO` 이벤트만 잡아야 정상.
→ `14_transport_modes.md §10`, `06_harness_nanoclaw.md §4.4`
</details>

### 7-6. WebSocket 연결을 유지하는 heartbeat 패턴?
<details><summary>정답</summary>
Ping/pong 주기 메시지 (30-60초). 서버가 ping 보내면 클라이언트 pong 반환, 일정 시간 답 없으면 stale로 판정해 재연결. Slack Socket Mode는 Bolt가 자동 처리.
→ `14_transport_modes.md §4·§5`
</details>

### 7-7. SSE vs WebSocket 선택 기준?
<details><summary>정답</summary>
단방향(서버→클라)만 필요하면 SSE (단순, 자동 재연결, HTTP 위에서 동작). 양방향 필요하면 WebSocket. Anthropic API streaming response도 SSE 기반.
→ `14_transport_modes.md §7`
</details>

### 7-8. ARCHITECTURE에 가장 적합한 채널 조합?
<details><summary>정답</summary>
- 팀 가시성 Slack: Socket Mode
- 개인 DM Telegram: long polling (간단) 또는 webhook (공인 서버 있으면)
- C → 사람 직통: Slack webhook
- B ↔ A: sessions_spawn + shared/ 파일 IPC
→ `14_transport_modes.md §12`, `12_day1_checklist.md §7`
</details>

---

## 섹션 8. ARCHITECTURE 시나리오 (통합)

### 8-1. Day 1에 꼭 해야 할 3가지 액션?
<details><summary>정답</summary>
1. A1 워크스페이스 뼈대 (30분) — SOUL/AGENTS/USER 작성, shared 연결
2. B의 subagent spawn 권한·한도 설정 (15분) — allowAgents, maxConcurrent, dmScope
3. C Python 데몬 최소본 (45분) — health loop + config revert + systemd unit
→ `01_openclaw_core.md §7`, `12_day1_checklist.md §3-§9`
</details>

### 8-2. A1의 knowledge가 800줄을 넘었을 때 C가 해야 할 일?
<details><summary>정답</summary>
벡터 RAG로 졸업. Ollama 임베딩 + Chroma에 re-index → 프롬프트에서는 top-5 chunk만 주입. `check-context.sh`를 Stop hook으로, `half-clone-conversation.sh`로 자동 압축.
→ `01_openclaw_core.md §3` 컨텍스트 사다리, `09a_vector_rag.md §4-§6`
</details>

### 8-3. 3일 연속 같은 코칭 피드백이 나왔을 때 어떻게?
<details><summary>정답</summary>
팀 DNA로 승격 — `team_dna.md`에 추가해 모든 에이전트에게 공통 규범 주입. `claude-code-tips/skills/review-claudemd/` 스킬이 최근 15-20개 JSONL을 분석해서 개선점 4섹션으로 자동 생성. B가 승인 후 DNA 편집.
→ `02_my_repos_reuse.md §3`, `12_day1_checklist.md §10`
</details>

### 8-4. C가 OpenClaw 바깥에 있어야 하는 근본 이유?
<details><summary>정답</summary>
B가 `openclaw.json`을 수정하다 게이트웨이가 깨지면 **OpenClaw 안의 모든 에이전트가 죽는다**. C가 바깥(systemd user unit의 독립 Python 프로세스)에 있으면 C만 살아서 복구 가능. git revert → gateway restart. 이게 "인프라 수리자가 인프라에 의존하면 안 된다"는 원칙.
→ `ARCHITECTURE.md §2.C`, `01_openclaw_core.md §7 액션 3`, `12_day1_checklist.md §9`
</details>

### 8-5. A4(코딩 전담)를 만들 때 선택지 2가지?
<details><summary>정답</summary>
(a) 독립 에이전트 + 내부 서브에이전트로 돌림 — Claude Agent SDK 경로, B가 `sessions_spawn`으로 호출.
(b) 독립 에이전트 + **ACP runtime**으로 외부 Claude Code 또는 Codex CLI를 붙임 — `bindings[].type: "acp"` 또는 spawn 시 `runtime: "acp"`. 긴 코딩 세션·로컬 파일 편집·git 조작이 필요하면 (b).
주의: ACP 세션은 OpenClaw 자체 툴 접근 제한.
→ `11a_acp_client.md §2·§10`, `01_openclaw_core.md §4 패턴`
</details>

### 8-6. 일일보고서가 `shared/reports/YYYY-MM-DD.md`에 안 쌓이는데 원인 추적 순서?
<details><summary>정답</summary>
1. B가 그 파일을 정말 만드는지 — 세션 JSONL tail로 tool_use 확인
2. B에 write 툴 허용 됐나 — `tools.allow`에 `write` 있는지
3. 경로 권한 — `ls -la ~/.openclaw/shared/reports/` 소유·쓰기 권한
4. 샌드박스 — `sandbox.mode: "all"`이면 호스트 경로 접근 제한됨
5. `/subagents log <id>` 로 실패 메시지 확인
→ `10d_failure_cases.md §12`, `04b1_openclaw_gateway_loop.md §3`
</details>

### 8-7. "Announce Storm"을 예방하려면 자식 에이전트 프롬프트에 뭘 넣어야?
<details><summary>정답</summary>
`NO_REPLY` 또는 `no_reply` 또는 `ANNOUNCE_SKIP` 정확한 토큰 출력 지시. 이게 있으면 announce step이 채널 post 생략. 즉 "결과는 파일에 썼으니 채널엔 조용히" 패턴. 부모만 최종 announce.
→ `10d_failure_cases.md §3`, `04b2_openclaw_context_memory.md §4`
</details>

### 8-8. ARCHITECTURE 플라이휠 6단계를 순서대로?
<details><summary>정답</summary>
1. B가 새 과제를 팀에 던짐
2. 에이전트들이 수행, B가 리뷰, 반복
3. C가 패턴 감지 → 더 싼 계층으로 강등 제안
4. 졸업 → 기존 작업의 토큰 단가 하락
5. B에게 여유 생김 → 더 어려운 새 과제 기획
6. 1로 돌아감
매 사이클마다 역량 범위↑, 기존 작업 비용↓.
→ `ARCHITECTURE.md §1`
</details>

---

## 섹션 9. 빠진 것 알아차리기 (메타 체크)

### 9-1. "ACP"를 문맥상 쓸 때 혼동 없이 구분하려면 어떻게 표기?
<details><summary>정답</summary>
공식 용어는 "Agent Client Protocol" 또는 "ACP(Agent Client Protocol)". 웨비나식 통칭은 "OpenClaw 에이전트 간 통신" 같이 풀어 쓴다. 문서에서 "ACP"만 단독으로 쓰면 오해 소지 — `bindings[].type: "acp"`인지, 단순 통신인지 명시.
→ `01_openclaw_core.md §1`
</details>

### 9-2. "session.maintenance.visibility"의 정확한 동작?
<details><summary>정답</summary>
**미명시 / 확인 필요**. `04b2_openclaw_context_memory.md §2`와 `04c_openclaw_config_usecases.md`에 "미명시"로 나옴. 공식 docs 직접 확인 필요 항목. visibility 4단계 존재 추정(public/team/private/internal)이지만 근거 없음.
</details>

### 9-3. Anthropic usage API의 정확한 엔드포인트와 스키마는?
<details><summary>정답</summary>
**미명시 / 확인 필요**. `09e_cost_accounting.md §6`에서 추정 URL(`/v1/organizations/usage_report/messages`)은 실제 검증 안 됨. Admin API 키 필요성도 docs 확인 필요. `https://docs.claude.com`의 admin API 섹션 재확인 권장.
</details>

### 9-4. Hermes가 inotify/fsevents로 파일 실시간 watch하는 기능 있나?
<details><summary>정답</summary>
**미명시**. docs에 언급 없음. cron polling으로 우회하거나 별도 Python `watchdog` 라이브러리로 감싸야 할 것으로 보임. 확인 필요 항목.
→ `03_hermes_for_C.md §5 확인 불가`
</details>

### 9-5. QMD의 풀 네임은?
<details><summary>정답</summary>
**미명시 / 확인 필요**. 추정: Quarto Markdown, Qualified Memory Directory, 또는 OpenClaw 내부 약어. `04b2_openclaw_context_memory.md §3`에서 "미명시" 처리. 공식 docs 재확인.
</details>

### 9-6. OpenClaw의 `channelHealthCheckMinutes` 기본값?
<details><summary>정답</summary>
5분. 같이 기억할 것 — `channelStaleEventThresholdMinutes: 30`, `channelMaxRestartsPerHour: 10`.
→ `01_openclaw_core.md §5a`
</details>

### 9-7. 내가 지금까지 study/에서 읽은 파일 중 **제일 자주 참조하게 될 것** 3개는?
<details><summary>정답 (참고용 추천)</summary>
1. `12_day1_checklist.md` — 실제 부트스트랩 시 바로 옆에 두고
2. `04c_openclaw_config_usecases.md` — 설정 복붙용
3. `10d_failure_cases.md` — 문제 생길 때 먼저 열어볼 사전
</details>

### 9-8. "Verify against live docs" 체크리스트가 있는 파일 3개?
<details><summary>정답</summary>
1. `08a_agent_sdk.md §11` — Agent SDK 슬러그/MCP SSE/TS 별칭
2. `09e_cost_accounting.md` — Usage API 엔드포인트
3. `04c_openclaw_config_usecases.md` — session.maintenance.visibility
각 파일 말미의 "미명시 / 확인 필요" 섹션을 나중에 공식 docs로 일괄 검증.
</details>

---

## 점수 계산 & 다음 스텝

### 섹션별 점수
| 섹션 | 8문항 | 기준 |
|---|---|---|
| 1. 기본 개념 | /8 | <5면 `01`, `07a`, `07b` 재독 |
| 2. OpenClaw 실전 | /8 | <5면 `01`, `04a`, `04c`, `12` 재독 |
| 3. Hermes | /8 | <5면 `05`, `03` 재독 |
| 4. nanoclaw | /8 | <5면 `06` 재독 |
| 5. 운영·보안 | /8 | <5면 `08c`, `08d`, `10b`, `10c` 재독 |
| 6. 비용·모니터링 | /8 | <5면 `13`, `09e` 재독 |
| 7. 전송 모드 | /8 | <5면 `14`, `09c`, `09d` 재독 |
| 8. ARCHITECTURE 시나리오 | /8 | <5면 `ARCHITECTURE.md` + `12` 재독 |
| 9. 메타 체크 | /8 | <5면 각 파일 말미 "미명시" 블록 재독 |

### 총점
- **56점 이상 (78%+)**: ARCHITECTURE 실행 가능 상태. Day 1 착수 OK
- **45-55점**: 주요 개념 OK, 약한 섹션 재독 후 시작
- **44점 이하**: 전체 개요(`01`, `02`, `03`) 한번 더 읽은 뒤 재도전

### 구술 검증 요청 형식
언제든 이렇게 말하면 Q&A:
- `"시험: OpenClaw 설정"` → 내가 3-5문항 질문
- `"개념: QMD"` → 20초 요약 + 확인 질문 1개
- `"설명해봐: 서브에이전트 vs 독립 에이전트"` → 본인이 설명 → 내가 빠진 부분 지적
- `"상황: B가 A1을 부르는데 응답이 안 와"` → 본인이 디버깅 순서 제시 → 내가 채점

---

## 참고
- 이 문서는 `15_self_check.md`. `study/` 다른 파일들에서 유도된 질문들 모음.
- 1주일·1개월 후 다시 풀면 자연스럽게 spaced repetition.
- 답이 바뀌거나 미명시 항목이 해결되면 이 파일도 업데이트 필요.