# 10d. 멀티 에이전트 시스템 실전 장애 카탈로그

> 목적: OpenClaw + 서브에이전트 + 채널 어댑터 + 외부 자격증명 프록시로 구성된 멀티 에이전트 런타임에서 **실제로 자주 터지는 14가지 실패**를 한 자리에 모은다.
> 축: **증상 / 원인 / 탐지 / 복구 / 예방** 5축. 각 항목에 실제와 유사한 로그 스니펫 포함.
> 범위: 01, 04b1의 개념을 전제. 이 문서는 그 위에서 **운영 중 무엇이 깨지고 어떻게 멈추는지**만 다룬다.
> 주의: 구체적 로그 포맷·메시지 텍스트는 예시이며, docs에 그대로 박혀 있는 문구가 아님(실제 메시지는 버전에 따라 다를 수 있음). 원리를 보이기 위한 재구성이다.

---

## 0. 읽기 전 — 14장애를 2차원으로

| # | 이름 | 주 원인축 | 2차 원인축 |
|---|---|---|---|
| 1 | Spawn Storm | 설정(allowAgents/depth) | 프롬프트(재귀 지시) |
| 2 | Agent Ping-Pong | 설정(양방향 allowAgents) | 종료조건 |
| 3 | Announce Storm | 프롬프트 | 채널 레이트 |
| 4 | 세션 JSONL 무한 증가 | 유지보수 정책 | 디스크 |
| 5 | Context Bloat | 프롬프트/첨부 | 캐시 정책 |
| 6 | 캐시 미스 폭주 | 프롬프트 순서 | 동적 필드 |
| 7 | 채널 Flapping | 네트워크/토큰 | health key 세팅 |
| 8 | Tool permission 크래시 | nonInteractivePermissions | ACP TTY 없음 |
| 9 | SOUL 누락 톤 이탈 | 서브에이전트 주입 규칙 | 도메인 일관성 |
| 10 | Cursor Race | 동시성/큐 | 그룹 직렬화 |
| 11 | Credential Proxy 장애 | 외부 vault | 토큰 rotate |
| 12 | 게이트웨이 부팅 실패 | strict validation | config 드리프트 |
| 13 | Workspace 교차오염 | sandbox.mode | 절대경로 접근 |
| 14 | Daily reset 상태 유실 | reset 정책 | MEMORY.md 미활용 |

장애 #1~#3은 **자가 증식형**, #4~#6은 **누적형**, #7~#8은 **연결/권한형**, #9~#14는 **경계 위반형**이다. 운영 초반 3주는 #1·#4·#8·#12가 가장 자주 발생한다.

---

## 1. 서브에이전트 무한 스폰 (Spawn Storm)

### 증상
- `/subagents list`를 연타해서 봐도 active 자식이 계속 늘어난다.
- `agents.defaults.subagents.maxConcurrent`(기본 8) 한계에 닿아 새 spawn이 `maxConcurrent reached` 로그와 함께 거부되기 시작.
- 부모 에이전트의 CPU는 조용한데 LLM 사용량만 폭증. Slack/Telegram에는 아직 새 메시지가 거의 안 나옴(자식들이 각자 LLM 호출 중).
- 특정 시점 이후 응답이 끊기거나 지연. `openclaw status --deep`에서 active subagent 수가 2~3분 간격으로 계단식으로 오른다.

### 원인
- 부모 에이전트(대부분 B/팀장)가 `subagents.allowAgents`에 A1·A2·A3·A4를 열어두었고,
- A1 자체도 `subagents.allowAgents: ["A1_worker"]`처럼 **spawn 권한을 또 갖고 있음**,
- 거기에 `task` 프롬프트가 "**필요하면 서브태스크로 쪼개서 sessions_spawn 해라**" 식으로 무한 재귀를 허용한 경우.
- `maxSpawnDepth: 2` 이상으로 올려두면 depth 2 leaf에서도 spawn이 허용된다는 오해가 겹치면 문제 악화. 실제 docs는 maxSpawnDepth를 최대 5까지 허용하지만 **leaf depth에서는 더 못 내려가는 게 원칙**.
- 흔한 트리거 문구:
  - "if the task turns out too big, break it into subtasks and spawn them"
  - "for each item in the list, spawn a worker"
  - "verify your own output by spawning a reviewer"

### 탐지
- `/subagents list`를 30초 간격 2~3회 실행해 **active 수의 증가 기울기**를 확인.
- C(감시 에이전트)가 `openclaw sessions --all-agents --active 60 --json`을 1분 주기로 폴링해서 "지난 5분 active subagent 증가 > 0"이면 경보.
- `~/.openclaw/agents/<id>/sessions/*.jsonl`에 `sessions_spawn` tool_use 빈도가 분당 2회 이상이면 위험.
- 로그 예시:
  ```
  [gateway] subagent.spawn agent=b child=a1_worker depth=2 parent=a1 run=... accepted
  [gateway] subagent.spawn agent=b child=a1_worker depth=2 parent=a1 run=... accepted
  [gateway] subagent.spawn agent=b child=a1_worker depth=2 parent=a1 run=... accepted
  [gateway] subagent.limit reached maxConcurrent=8 child=a1_worker rejected
  ```

### 복구
1. **즉시**: `openclaw` CLI로 `/stop`을 부모 세션에 보내 캐스케이드 종료(`/stop` 한 번이면 현재 세션 + 모든 자식이 함께 꺼짐).
2. 현장 확인: `/subagents list`로 active가 0 되는지 검증.
3. config 재검토:
   - `agents.defaults.subagents.maxSpawnDepth`를 현재 시나리오에 맞게 1로 낮추기.
   - A1·A2 등 도메인 에이전트에서 `subagents.allowAgents: []`(빈 배열)로 완전 차단.
4. 프롬프트 재작성: "필요하면 spawn" 문장을 **"반드시 당신 한 턴으로 끝내라. 쪼갤 필요 보이면 B에게 보고하고 중단"**으로.

### 예방
- **원칙**: 도메인 A 에이전트는 `subagents.allowAgents: []`. spawn 권한은 B(오케스트레이터)에게만.
- `maxSpawnDepth`는 가능하면 **1**. 정말 A가 또 spawn해야만 하는 시나리오가 검증되기 전에는 올리지 않기.
- 부모 턴의 `runTimeoutSeconds` 상한을 두어 무한 실행 자체를 차단(기본 0=무제한).
- AGENTS.md에 "**절대 재귀적 spawn 금지**" 레드라인 한 줄.

---

## 2. Agent Ping-Pong (서로 호출)

### 증상
- B가 A1에게 sessions_spawn → A1이 B에게 "다음 단계 지시해 주세요"를 **또 sessions_spawn으로** 질문 → B가 그걸 받고 A1에게 다시 spawn …
- Slack 채널에 양쪽이 서로 "완료됐으니 다음?" "그럼 X 해줘" "확인" "그럼 Y" 식 대화가 **자동 반복**.
- 턴마다 둘 다 LLM 호출이 일어나 총 사용량이 linear × 2로 늘어남.
- OpenClaw에는 `session.agentToAgent.maxPingPongTurns`(기본 5) 방호벽이 있어 결국 차단되지만, 그 사이에 수 만 토큰이 타들어 감.

### 원인
- A1 설정에 `subagents.allowAgents: ["b"]` 처럼 **자식이 부모를 spawn하도록 허용**되어 있음(양방향 열림).
- A1의 프롬프트/SOUL에 "불명확하면 B에게 물어봐라"가 있는데, 물어보는 방법이 "채널에 write하고 기다린다"가 아니라 "`sessions_spawn` 툴로 B를 부른다"로 구현된 경우.
- 또는 B의 AGENTS.md에 "A가 질문하면 즉시 답하고 다시 작업 지시" 규칙만 있고 **"자체 종료 신호"** 규칙이 없음.

### 탐지
- 세션 키의 `kind: "subagent"` 세션이 **같은 childSessionKey 패턴으로 반복 생성**.
- `openclaw sessions --active --json`에서 `parent_session`이 순환 참조에 가까워지는지 확인.
- 턴당 비용이 아니라 **"1분당 sessions_spawn 건수"**를 지표화. 2건/분 넘기면 경보.
- 로그 예시:
  ```
  [gateway] agentToAgent.ping_pong_turn n=1 from=b to=a1
  [gateway] agentToAgent.ping_pong_turn n=2 from=a1 to=b
  [gateway] agentToAgent.ping_pong_turn n=3 from=b to=a1
  [gateway] agentToAgent.ping_pong_turn n=4 from=a1 to=b
  [gateway] agentToAgent.ping_pong_turn n=5 from=b to=a1
  [gateway] agentToAgent.ping_pong_limit max=5 reached; loop aborted
  ```

### 복구
- `/stop`으로 즉시 절단. 큐에 쌓인 잔여 spawn은 gateway restart로도 비워짐.
- `allowAgents`를 **비대칭**으로: B→A는 허용, A→B는 금지. A가 B에게 보고할 땐 announce 또는 `shared/results/*.md` 파일 write만 쓰도록 강제.
- 운영이 자주 틀어지면 `session.agentToAgent.maxPingPongTurns`를 5에서 3으로 낮춰 방호벽을 더 이른 지점에 둠(비용 절감).

### 예방
- **비대칭 원칙**: 오케스트레이터(B) → 도메인(A)는 spawn. 도메인 → 오케스트레이터는 **channel announce** 또는 **shared file**.
- "묻고 기다리기"는 파일 패턴으로. 예: `shared/questions/a1-<ts>.md`에 써 두면 B가 다음 턴에 읽는다. spawn으로 B를 흔들지 않음.
- B의 SOUL/AGENTS에 "A가 `QUESTION:`으로 시작하는 파일을 쓰면 그에 답하고 과제를 재발주. A를 호출하는 것은 B의 한 번만" 규칙.

---

## 3. Announce Storm

### 증상
- Slack/Telegram DM·채널에 봇의 **완료/진행 보고 메시지가 초당 수 건**씩 쏟아진다.
- 체감상 "말이 많은 봇"이 아니라 **같은 형식의 한 줄 짜리 post가 같은 시간에 여러 개** 붙는 게 특징.
- 몇 분 안에 채널 레이트 리밋(Slack `ratelimited`, Telegram `429 Too Many Requests`)에 닿아 실제 유용한 메시지가 지연 또는 drop.

### 원인
- 부모 B가 4~8개의 서브 에이전트를 동시 spawn.
- 각 서브가 announce step을 돌려 **B 채널에 개별 완료 알림을 post**.
- 동시에 B도 "지시 내렸다"는 요약을 채널에 올리고, 모두 완료 후 **다시 종합 요약**을 post.
- 즉 N개의 서브당 2건(시작/종료) + B의 요약 2건 = **2N+2건**이 몇 초 내 몰림.
- 추가로 A 측 SOUL에 "진행 상황 중간 보고"가 있으면 N×k 배율로 증폭.

### 탐지
- `channels.slack` / `channels.telegram` 어댑터의 outbound 로그에서 같은 peer 앞으로 **10초 내 5건 이상** 전송 시 알림.
- 4xx `ratelimited` 응답 누적 수를 분당 지표화.
- 로그 예시:
  ```
  [slack] sendMessage ch=C0123 bytes=188 ok
  [slack] sendMessage ch=C0123 bytes=192 ok
  [slack] sendMessage ch=C0123 bytes=175 ok
  [slack] sendMessage ch=C0123 bytes=201 429 ratelimited retry_after=12s
  [slack] sendMessage ch=C0123 bytes=198 429 ratelimited retry_after=12s
  ```

### 복구
- 자식 측 프롬프트에 **`NO_REPLY`**(또는 `ANNOUNCE_SKIP`, `no_reply`) 정확한 토큰을 출력하라고 지시 → announce step이 채널 post를 **스킵**.
- 결과는 **파일에만 write**. B가 `sessions_yield` 또는 다음 턴 시작 시 파일을 읽어 한 번의 종합 메시지로 post.
- 채널에 이미 쌓인 잔여 큐는 어댑터 restart로 비워지지 않음(이미 가버렸거나 지연 중). 시간이 지나면 자연 해소.

### 예방
- **원칙: 자식은 조용히, 부모만 말한다.** 서브 에이전트 SOUL/AGENTS에 "답변 마지막 줄은 `NO_REPLY`만 쓸 것".
- 진행 로그는 파일 append (`shared/progress/<run>.md`)로. 채널 post는 최종 한 번.
- Slack/Telegram 각각 `textChunkLimit` 활용해 여러 짧은 메시지 → 한 긴 메시지로 묶기.

---

## 4. 세션 JSONL 무한 증가

### 증상
- `du -sh ~/.openclaw/agents/*/sessions` 결과가 매주 수 GB씩 증가.
- 오래된 에이전트 세션의 JSONL이 **100 MB를 초과**하면서 메시지 1건 처리 시간이 눈에 띄게 느려짐(로딩 지연).
- 디스크 free < 10%로 떨어지면 OS가 swap로 밀리고 게이트웨이 응답성 악화.
- 새 세션 생성 시 "disk space low" 경고.

### 원인
- `session.maintenance.mode`가 `"off"` 또는 `"observe"`(기본). **자동 정리 안 함**.
- 사용자가 `/compact`를 거의 안 씀.
- `session.maintenance.pruneAfter`, `maxEntries` 미설정.
- 이미지·첨부가 JSONL에 base64로 들어가는 채널(Slack 이미지 공유)이면 JSONL 자체가 부풀어 오름.

### 탐지
- C가 1시간 주기로 `du -sh ~/.openclaw/agents/<id>/sessions` 출력 기록.
- `openclaw sessions cleanup --dry-run --all-agents --json`을 돌려 정리 가능한 크기를 지표로.
- 개별 파일이 50 MB 넘으면 알림.
- 로그 예시:
  ```
  [maintenance] mode=observe disk=91% sessions=312 largest=~/.openclaw/agents/a1/sessions/2026-03-15.jsonl 184MB
  [maintenance] no prune executed (mode!=enforce); emit warning only
  ```

### 복구
- `openclaw sessions cleanup --all-agents --execute`로 즉시 prune.
- config에 `session.maintenance`:
  ```json5
  session: {
    maintenance: {
      mode: "enforce",
      pruneAfter: "30d",
      maxEntries: 500
    }
  }
  ```
- 너무 과격하게 지우지 않도록 `--dry-run`으로 먼저 확인 후 실행.

### 예방
- 처음부터 `mode: "enforce"`로. `pruneAfter`는 운영 품질 요구에 따라 14~60일 사이.
- C가 주 1회 디스크 사용량 report를 Slack에 post.
- 이미지/첨부는 **파일 참조**로 넣고 본문에 base64를 넣지 않도록 어댑터 설정 확인.

---

## 5. 컨텍스트 팽창 (Context Bloat)

### 증상
- 같은 세션에서 턴이 거듭될수록 `usage.input_tokens`가 직전 턴 대비 **1.5~2배씩 뛴다**.
- 응답 시간도 턴마다 길어짐. 10턴쯤에는 초기 대비 5~10배.
- Anthropic 요금 일일 예상치를 아침에 넘음.

### 원인
- 부트스트랩에서 `knowledge/*.md` 같은 대형 참고 자료를 **전문 주입**(RAG 없이).
- HEARTBEAT.md가 짧지 않고 "지금까지의 상태"가 누적되어 매 턴 길어짐.
- 이미지 첨부가 원해상도 그대로 들어옴(`imageMaxDimensionPx` 미조정, 기본 1200보다 큰 값으로 올려둔 경우).
- 중간 중간 사람이 **"잊지 말고 X도 기억해"**를 반복 → 코칭이 누적.
- `agents.defaults.bootstrapTotalMaxChars`(150000)까지 주입되고 있는데 사람이 그걸 모르고 있음.

### 탐지
- `~/.openclaw/agents/<id>/sessions/*.jsonl`의 `usage.input_tokens` 추이를 플롯.
- `/context list` / `/context detail`로 부트스트랩 실제 주입량 확인.
- 동일 세션 3턴 연속 input_tokens 증가폭 30% 넘으면 경보.
- 로그 예시:
  ```
  [llm.call] agent=a1 session=... input_tokens=12,440 cache_read=4,200 cache_write=980
  [llm.call] agent=a1 session=... input_tokens=19,870 cache_read=4,200 cache_write=1,430
  [llm.call] agent=a1 session=... input_tokens=32,110 cache_read=4,200 cache_write=3,900
  ```

### 복구
- 세션에서 `/compact` 실행 → transcript를 요약으로 대체.
- `imageMaxDimensionPx`를 1200 또는 더 낮게(800) 조정.
- knowledge 자료는 주입 대신 **벡터 RAG**나 `sessions_spawn`으로 일회성 조회.
- HEARTBEAT.md를 10줄 이내로 다이어트.

### 예방
- bootstrap budget을 config에서 명시(`bootstrapMaxChars: 10000`, `bootstrapTotalMaxChars: 40000`).
- SOUL 10줄 이내, AGENTS 60줄 이내 가이드 유지.
- 이미지 정책: agent별 `imageMaxDimensionPx: 800~1000`.
- 주간 리뷰: 각 에이전트 부트스트랩 총 char 수를 C가 리포트.

---

## 6. 캐시 미스 폭주

### 증상
- 요금 청구서가 예상의 3~4배.
- LLM 호출 응답 시간이 느려지고 비용 라인당 `cache_read_input_tokens`가 비정상적으로 낮음.
- 프롬프트 캐시 "수혜"가 거의 없는 것처럼 보임.

### 원인
- 시스템 프롬프트 **앞부분**에 동적 타임스탬프, 에이전트 상태, 현재 시각 등이 박힘.
- 프롬프트 캐시는 prefix가 바뀌면 이후 전체가 미스. 동적 값이 앞에 있으면 **매 턴 전체 캐시 무효화**.
- 예: `"현재 시각은 2026-04-19 03:14:22. 당신은 A1입니다..."`.
- 또 다른 원인: `/new` 없이 긴 세션에서 `session.maintenance`가 공격적이면 캐시 ttl 내에 접근이 못 이뤄져 cold.

### 탐지
- JSONL의 `usage.cache_read_input_tokens / usage.input_tokens` 비율을 계산.
- 건강한 경우 **0.7 이상**. 0.5 미만이면 의심, 0.2 미만이면 확정.
- 로그 예시:
  ```
  [llm.call] input=14,000 cache_read=600 cache_write=13,200 ratio=0.04  -- BAD
  [llm.call] input=14,000 cache_read=11,900 cache_write=150 ratio=0.85 -- GOOD
  ```

### 복구
- 시스템 프롬프트를 **static 먼저, dynamic 나중** 순서로 재배치.
  ```
  [1] SOUL (정적)
  [2] AGENTS (정적)
  [3] TOOLS (정적)
  [4] USER (정적)
  [5] 지금 시각 / 최근 상태 / 동적 필드   ← 맨 끝으로
  ```
- 불가피한 동적 값은 system block 밖(사용자 메시지의 일부)으로 빼기.
- `contextPruning.mode: "cache-ttl"` 확인(Anthropic 기본 ON).

### 예방
- 프롬프트 템플릿 작성 시 **정적/동적 경계를 명시적으로 주석**.
- PR 검토 시 "시스템 프롬프트 앞부분이 정적인가?"를 체크 항목으로.
- 주간 KPI에 `cache_read_ratio` 평균 포함.

---

## 7. 채널 Flapping (stale → restart 반복)

### 증상
- `openclaw status --deep`에서 특정 채널이 `connected` ↔ `disconnected`를 10~15분 간격으로 반복.
- Slack의 reaction ack가 갑자기 사라졌다가 다시 나타나는 현상.
- `openclaw.logs`에 `channel.restart` 이벤트가 밀집.
- 최종적으로 `channelMaxRestartsPerHour`(기본 10) 한도에 걸려 자동 restart가 중단되고 **수동 개입 필요** 상태로.

### 원인
- 네트워크 불안정(VPN, DNS flapping).
- bot 토큰 만료 또는 workspace 관리자 쪽에서 토큰 revoke.
- Slack/Telegram 쪽 글로벌 레이트 리밋에 걸려 이벤트가 한동안 오지 않음(= stale 판정).
- `channelStaleEventThresholdMinutes`(기본 30)가 실제 트래픽이 적은 에이전트에는 너무 짧음 → 정상인데도 stale 판정.

### 탐지
- `gateway.channelMaxRestartsPerHour` 누적을 C가 분 단위로 폴링.
- 로그에 `channel.stale` + `channel.restart` 쌍 반복.
- 로그 예시:
  ```
  [health] tick check=5m channel=slack/default idle=32m > threshold=30m -> STALE
  [health] channel.restart channel=slack/default attempt=1/10
  [health] tick check=5m channel=slack/default idle=0m connected
  [health] tick check=5m channel=slack/default idle=31m > threshold=30m -> STALE
  [health] channel.restart channel=slack/default attempt=2/10
  ...
  [health] channel.restart_ceiling reached attempts=10/10 channel=slack/default
  [health] auto-restart disabled until next hour window
  ```

### 복구
- 토큰 검증: `openclaw channels login --channel slack --account default --verbose` 재실행.
- 네트워크 확인: 게이트웨이 호스트에서 Slack/Telegram API 핑.
- 트래픽이 원래 적은 에이전트라면 `channelStaleEventThresholdMinutes`를 60~120으로 상향.
- 특정 채널의 `healthMonitor.enabled: false`로 **자동 restart 끄고** 수동 관리로 전환(임시 완화책).

### 예방
- `channelStaleEventThresholdMinutes ≥ channelHealthCheckMinutes` (반드시).
- 트래픽 적은 서브 에이전트는 health monitor opt-out.
- 토큰 로테이션 플레이북을 매 분기 리허설.
- WhatsApp은 `status` 코드 409~515 / `loggedOut` 감지 시 `channels logout && login --verbose` 즉시.

---

## 8. Tool permission prompt 크래시 (ACP / 비대화 세션)

### 증상
- ACP runtime으로 돌아가는 세션이 write 또는 exec 툴을 시도하면 **hang 후 세션 종료**.
- 에이전트가 중간에 "권한 필요" 메시지를 띄우려다 TTY가 없어서 실패.
- JSONL에 tool_use는 있는데 tool_result가 비어 있거나 `error: permission_prompt_required_no_tty`.

### 원인
- `plugins.entries.acpx.config.nonInteractivePermissions` 기본값이 `"fail"`.
- ACP 세션은 외부 하네스(Codex, Claude Code CLI)로 실행되는데 이 경로에 **상호작용 TTY가 없음**.
- 권한 프롬프트가 뜨면 fail → 세션 크래시.

### 탐지
- 세션 JSONL 마지막 라인이 `tool_use` 직후 `session_ended_unexpectedly`.
- `openclaw logs --since 10m --grep permission`으로 권한 관련 오류 다수.
- 로그 예시:
  ```
  [acp] session=acp-... tool_use=write args=...
  [acp] permission_prompt required op=write path=... mode=nonInteractive=fail
  [acp] session=acp-... ended code=permission_prompt_required_no_tty
  ```

### 복구
- config 수정:
  ```json5
  plugins: {
    entries: {
      acpx: {
        config: {
          permissionMode: "approve-all",           // 또는 "deny-all"
          nonInteractivePermissions: "deny"         // fail 대신 deny
        }
      }
    }
  }
  ```
- `approve-all`은 보안 리스크이므로 **sandbox.mode: "all"**과 병행.
- 개별 툴에 per-agent `tools.deny`로 write/exec 차단을 덧대기.

### 예방
- ACP runtime 세션을 만들기 전에 `nonInteractivePermissions: "deny"` 기본 값을 항상 세팅.
- 중요한 write는 인간 검토를 거쳐 shared/ 영역 내로만 허용.
- 테스트 환경에서 write/exec을 실제로 돌려 보고 크래시 여부 확인.

---

## 9. SOUL.md 누락으로 서브에이전트 톤 이탈

### 증상
- 부모 A1은 "아빠 육아 전문가" 톤인데, `sessions_spawn`으로 만든 서브는 **중립적 기본 톤**으로 응답.
- 결과물의 단어 선택·호칭·문장 길이가 부모와 확연히 다름.
- 사용자가 "왜 갑자기 말투가 바뀌지?"로 혼란.

### 원인
- 서브 에이전트에는 부모의 `SOUL.md`가 **주입되지 않음** (01 §2 명시). `AGENTS.md`, `TOOLS.md`만 전달.
- 서브의 system prompt에는 페르소나 소스가 사실상 없음.
- 프롬프트에 "너는 A1과 같은 톤으로 답하라"를 안 썼거나, 써도 SOUL 10줄 분량보다 약함.

### 탐지
- 결과물 사후 검토 시 "톤 일관성 점수"가 낮음.
- 사용자 피드백(혼란/재확인 질문)으로 간접 파악.
- 자동화는 어려움(LLM-as-judge 필요).

### 복구
- 톤 일관성이 중요한 도메인은 **서브 에이전트가 아니라 독립 에이전트**로 승격. 독립 에이전트는 SOUL이 자동 주입됨.
- 서브 에이전트를 써야 한다면 `task` 프롬프트 앞에 SOUL 내용을 **명시적으로 inline 포함**.
  ```
  task: |
    [페르소나: 아빠 육아 전문가, 반말 금지, 결론부터]
    실제 할 일: ...
  ```
- 부모가 자식에게 "기존 A1 톤으로 회신해. 호칭은 '아버님'" 같은 제약을 명시.

### 예방
- 판단 기준: **톤/도메인 일관성이 핵심이면 독립 에이전트, 단순 병렬 처리면 서브 에이전트.**
- 팀 문서에 "서브는 SOUL 없음" 경고 박스 고정.
- 서브 에이전트 템플릿에 SOUL inline 블록 슬롯을 만들어 두기.

---

## 10. Cursor Race Condition (메시지 누락/중복)

### 증상
- 그룹챗에서 유저 3명이 거의 동시에 발언 → 봇이 **한 메시지에만 반응**하거나 **같은 반응을 두 번** 보냄.
- 드물게 세션 transcript에 user 메시지가 들어가지 않은 채로 assistant 응답만 있음.
- DB(세션 스토어) 로그에 `saveState conflict` 경고.

### 원인
- 한 세션에 대한 `processGroupMessages`가 병렬로 동시 실행.
- `messages.queue.mode: "collect"`의 debounce 창에 여러 메시지가 들어왔는데, flush 시점에 이미 **다른 flush가 실행 중**.
- 세션 상태(transcript cursor) 저장이 **원자적이지 않음**: 읽기 → 수정 → 쓰기 사이에 다른 프로세스가 씀.

### 탐지
- JSONL에 동일 timestamp 근처에서 user 메시지 누락 또는 assistant 중복.
- DB 경고 로그:
  ```
  [session.store] saveState conflict sessionKey=agent:a1:slack:group:C0123 retries=2
  [session.store] saveState conflict sessionKey=agent:a1:slack:group:C0123 retries=3
  [session.store] saveState giveup sessionKey=agent:a1:slack:group:C0123 message_lost=1
  ```
- 운영 사용자가 "내 메시지에 답이 안 왔다" 제보.

### 복구
- 그룹 단위로 **GroupQueue** 직렬화를 명시적으로 설정: `messages.queue.mode: "collect"` + `debounceMs: 2000~3000` + `drop: "summarize"`.
- `agents.defaults.maxConcurrent`는 **세션 간 병렬**만 담당하므로, 같은 그룹 세션에 병렬 주입이 일어나는 게 아닌지 확인.
- 세션 스토어가 파일 기반일 경우 write lock 정책 재검토.

### 예방
- 그룹챗에는 `collect` 모드 기본. debounce는 1500ms 미만으로 내리지 않기.
- `cap`에 도달 시 `drop: "summarize"`로 전환해 메시지 유실보다 요약 처리.
- Cursor/transcript write 경로는 single writer per session 원칙.

---

## 11. OneCLI / Credential Proxy 장애

### 증상
- 에이전트가 LLM 호출 시 반복해서 401/403을 받음.
- OAuth profile이 "expired" 상태.
- `openclaw doctor`가 auth 관련 warning을 줄줄이 출력.
- 사용자는 아무것도 건드리지 않았는데 아침에 갑자기 전 에이전트 불통.

### 원인
- 토큰을 외부 vault(OneCLI, Hashicorp Vault, 1Password CLI 등)에서 Just-in-Time 가져오는 구성.
- vault 서비스가 down, 또는 **토큰 rotate 시 새 값이 vault에는 있으나 OpenClaw 스냅샷에는 미반영**.
- SecretRef가 active surface에서 미해결 → docs 말대로 "one-shot system event + log code" 발생.
- 네트워크 상 vault 호스트에 도달 불가(DNS, 방화벽).

### 탐지
- C가 `onecli doctor` 또는 동등 커맨드를 1분 주기로 polling.
- `openclaw secrets reload`를 수동 트리거 후 실패 여부 확인.
- 로그 예시:
  ```
  [secrets] ref=vault://kv/openclaw/anthropic/a1 resolve_error=connection_refused
  [secrets] degraded_state active_surface=agent:a1 one_shot_code=SEC-DEGR-001
  [llm.call] agent=a1 provider=anthropic status=401 body="..."
  ```

### 복구
- vault 서비스 재기동 또는 백업 credential proxy로 fallback.
- 임시: `auth-profiles.json`에 평문 토큰 직접 기입 후 `openclaw secrets reload`(보안 리스크, 당일 내 제거).
- vault 복구 후 `openclaw doctor --fix`로 SecretRef 재활성화.

### 예방
- **이중 vault** 구성(primary + read-only fallback).
- 토큰 rotate 스크립트는 "vault 업데이트 → OpenClaw secrets reload 성공 검증"까지 한 트랜잭션으로.
- C가 secrets degraded 1회라도 감지하면 즉시 Slack 경보.
- 주기적 rotate drill(월 1회).

---

## 12. 게이트웨이 부팅 실패 (Config Strict Validation)

### 증상
- `openclaw gateway start` 직후 프로세스가 정상 루프에 진입하지 못함.
- `openclaw agents list`, `openclaw sessions ...` 등 대부분 명령이 "gateway not ready".
- **유일하게 동작하는 명령**: `doctor`, `logs`, `health`, `status`.
- Slack/Telegram 봇이 응답 없음. 새 메시지에도 이벤트 수신 전부 중단.

### 원인
- config 파일(`~/.openclaw/openclaw.json`)에 **unknown key**가 1개라도 있으면 strict validation 실패.
- 흔한 원인:
  - 오타 (`allowedAgents` vs `allowAgents`, `maxConcurrentSession` vs `maxConcurrentSessions`)
  - 새 버전에서 제거된 키가 남아있음
  - 새 버전에서 추가된 키를 따라잡지 못하고 문서 복사 중 잘못 넣음
  - SecretRef가 active surface에서 미해결(secrets.md: "startup aborts")
- Hot reload 시 validation 실패는 last-known-good을 유지하지만, **최초 부팅 실패**는 last-known-good이 없어 가능 명령이 제한됨.

### 탐지
- `openclaw health --json`: `.ok == false` + `reason` 필드에 원인 키 이름.
- `openclaw logs --since 5m` 맨 위에 validation error.
- 로그 예시:
  ```
  [config] loading /home/u/.openclaw/openclaw.json
  [config] strict_validation_failed key="agents.defaults.subagents.allowedAgents" (did you mean "allowAgents"?)
  [gateway] degraded_startup only [doctor, logs, health, status] available
  ```

### 복구
1. **즉시**: `openclaw doctor --fix`로 자동 수리 시도. 일부 흔한 오타는 자동 보정.
2. 안 되면: `git -C ~/.openclaw revert --no-edit HEAD` (C가 config를 git repo로 관리하고 있다는 전제).
3. revert 후 `openclaw gateway restart`.
4. 필요하면 last-known-good 커밋 해시로 하드 체크아웃.

### 예방
- **config는 반드시 git repo**. 모든 수정은 commit 후 반영.
- 수정 워크플로: edit → `openclaw doctor` (dry validation) → commit → `openclaw gateway restart`.
- C의 감시 스크립트에 "부팅 실패 시 자동 revert + restart" 훅.
- 새 버전 업그레이드 시 CHANGELOG 확인하고 키 이름 diff를 먼저 테스트 환경에서 검증.

---

## 13. Workspace 교차오염 (Cross-contamination)

### 증상
- A1이 A2의 `memory/2026-04-19.md`를 읽어와 응답에 인용.
- A1이 다른 유저의 DM 내용을 언급(dmScope 잘못 설정과 결합되면 더 치명적).
- 파일 시스템 감사 로그에 A1 프로세스가 `~/.openclaw/workspace-a2/` 경로를 read.

### 원인
- `sandbox.mode` 기본이 `"off"` 또는 일부 경로만 격리.
- 에이전트가 절대경로로 `~/.openclaw/...` 아래를 자유롭게 접근 가능(docs 경고: "workspace is not a hard sandbox").
- `shared/` 경로를 여러 에이전트가 공용으로 쓰는데, **write 권한을 모두에게 주고** read도 제한하지 않음.
- 프롬프트에 "필요하면 다른 에이전트 워크스페이스를 참고해"를 넣어 두면 합법적으로 넘어감.

### 탐지
- fs 감사(audit) 로그 또는 `inotifywait`로 cross-workspace read 감지.
- C가 각 에이전트 세션 JSONL에서 다른 에이전트 workspace 경로 문자열 포함 여부 주기 점검.
- 로그 예시:
  ```
  [audit] agent=a1 pid=2341 open path=/home/u/.openclaw/workspace-a2/memory/2026-04-19.md mode=r
  [audit] agent=a1 pid=2341 read bytes=14220 from cross-agent-workspace=a2
  ```

### 복구
- `sandbox.mode: "all"` + `scope: "agent"`로 강제 (docker 격리):
  ```json5
  agents: {
    list: [{ id: "a1", sandbox: { mode: "all", scope: "agent" } }]
  }
  ```
- `shared/` 경로는 mount allowlist를 명시적으로 제한.
- 이미 쓴 cross-agent 데이터가 있다면 해당 세션을 `/reset` 또는 MEMORY.md에서 삭제.

### 예방
- per-agent sandbox 기본. `shared/`는 **write 권한을 B와 C에만**, 나머지는 read-only.
- AGENTS.md 레드라인에 "다른 에이전트 workspace 직접 접근 금지" 명시.
- 주기적 fs 감사 리뷰.

---

## 14. Daily Reset 후 상태 유실

### 증상
- 오전 4시(또는 설정된 reset 시각) 직후 세션에 말을 걸면 **전날 맥락을 모른다**.
- "어제 이야기한 X 기억해?" → "어떤 X 말씀이신가요?"
- 사용자 체감: "매일 처음부터 설명해야 한다."

### 원인
- `session.reset.mode`의 daily reset (기본 `atHour: 4`)이 활성화.
- Session transcript가 매일 새 세션으로 교체됨. 이전 transcript는 디스크에는 있지만 **다음 턴의 컨텍스트로 자동 로드되지 않음**.
- 에이전트가 `MEMORY.md`에 중요한 상태를 persist하지 않음(있는데 쓰지 않음).
- 또는 reset이 daily만이 아니라 `idleMinutes`도 짧게(예: 60분) 설정돼 있어 낮에도 끊김.

### 탐지
- "왜 기억 못해?" 유저 불만.
- JSONL에서 매일 4시 근처에 새 sessionKey가 생성되고 이전 transcript는 아카이브 처리됨.
- 로그 예시:
  ```
  [session] reset daily atHour=4 sessionKey=agent:a1:slack:direct:peer123 archived
  [session] new sessionKey=agent:a1:slack:direct:peer123 bootstrap=injected entries=7
  ```

### 복구
- 중요한 상태는 **MEMORY.md**로 수동 또는 자동 승격.
  - "오늘 다룬 주제 요약 → MEMORY.md에 append"를 HEARTBEAT 또는 턴 종료 단계에 넣기.
  - main 세션에만 로드되는 특성 유의(그룹챗 유출 방지).
- `session.reset.idleMinutes`를 너무 짧게 잡지 않기(최소 8시간 권장).
- 24h 연속 세션이 필요하면 `session.reset.mode`의 daily 부분만 꺼두는 방법도 있음(디스크 및 캐시 이슈와 트레이드).

### 예방
- **원칙**: 세션은 일회성 맥락, MEMORY.md는 장기 기억.
- 에이전트 AGENTS.md에 "중요한 결론은 MEMORY.md에 기록한 뒤 응답" 규칙.
- 주간 memory curation: C가 MEMORY.md 길이와 중복을 점검.
- daily reset을 바꾸기 전에 "무엇이 남아야 하는가"를 MEMORY 설계로 먼저 정리.

---

## 15. 교차 매트릭스 — 증상별 역추적

하나의 증상이 여러 원인에서 올 수 있으므로, 운영 시 **증상 → 후보 장애 번호** 역인덱스를 준비해 두면 빠르다.

| 증상 관측 | 가능한 장애 번호 |
|---|---|
| 토큰 사용량 급증 | #1, #3, #5, #6 |
| 응답 지연/hang | #1, #4, #7, #8, #12 |
| 채널 메시지 drop | #3, #7, #10 |
| 401/403 반복 | #11, #7 |
| 세션 transcript 이상 | #10, #14 |
| 디스크 부족 | #4, #5 |
| 답변 톤/품질 이탈 | #5, #9, #13 |
| 전체 다운 | #12, #11 |
| 자동 restart가 "한도 도달" | #7 |
| write/exec 시도 후 세션 사망 | #8 |

---

## 16. 운영 플레이북 — 장애 대응 시간 순서

실제 on-call 상황에서 사용할 30분 플레이북:

```
0~3분
  - openclaw health --json
  - openclaw status --deep
  - 결과 ok=false면 → #12(부팅), #11(secrets) 후보
  - active subagent 수 급증 → #1
  - channel disconnected 다수 → #7

3~10분
  - /subagents list (부모 세션)    → #1, #2
  - openclaw logs --since 10m --grep "strict|validation|permission|restart|ratelimit"
  - du -sh ~/.openclaw/agents/*/sessions → #4
  - tail -n 50 agent jsonl, usage 추이 확인 → #5, #6

10~20분
  - 결정: 원인 category 확정
  - 완화책 적용:
     * Spawn storm → /stop + allowAgents=[]
     * Ping-pong   → /stop + 비대칭 allow
     * Flapping    → healthMonitor.enabled=false (임시)
     * Bloat       → /compact
     * Cache miss  → 프롬프트 순서 hotfix
     * Secrets     → fallback vault
     * Boot fail   → git revert + restart

20~30분
  - 재발 방지 config 커밋
  - 포스트모템 티켓
  - C의 감시 스크립트 규칙 보강
```

---

## 17. 요약 — 가장 흔한 상위 5

운영 첫 달 기준 체감 빈도:

1. **#12 게이트웨이 부팅 실패** — config 오타/키 이름 변경이 원인 대다수. git revert가 최단 복구.
2. **#8 Permission 크래시** — ACP 세션 write 첫 시도 때 바로 터짐. `nonInteractivePermissions: "deny"`로 선제 차단.
3. **#1 Spawn Storm** — "필요하면 spawn" 프롬프트가 원인. `allowAgents: []` 원칙으로 구조적 차단.
4. **#4 JSONL 증가** — 운영자가 잊기 쉬움. `mode: "enforce"`를 day 1에 설정.
5. **#5 Context Bloat** — 초기엔 느리게 커지다 2주차부터 눈에 띈다. `/compact` 습관화.

나머지 9가지는 발생 빈도는 낮지만, 한 번 터지면 복구 시간이 길거나 데이터 손상 가능성이 있어 **탐지 규칙만큼은 day 1부터** 걸어두는 편이 이득.

---

## 출처 / 연결

- `/home/nini/.claude/downloads/study/01_openclaw_core.md` — 개념·설정 키·권한·토큰 사다리
- `/home/nini/.claude/downloads/study/04b1_openclaw_gateway_loop.md` — 부팅/루프/라우팅/채널 헬스/턴 루프
- `/home/nini/.claude/downloads/study/07b_cross_runtime.md` — 크로스 런타임(ACP, vault) 일반론 (본 문서 작성 시 제목만 참조)
- 공식 docs 재참조 키: `configuration-reference.md` (strict validation, maxConcurrent, health keys), `secrets.md` (SecretRef activation), `multi-agent.md` (routing, isolation), `session.md` (reset, maintenance, pruning)

> 본 문서에 들어간 로그 스니펫은 **원리 설명용 재구성**이며, 실제 버전에 따라 메시지 문자열은 다를 수 있다. 숫자 기본값(5/30/10, 8/5/1, 150000 등)은 01·04b1에서 확인한 값 그대로 옮겨 왔다.
