# 08c. Prompt Caching — Anthropic 공식 + ARCHITECTURE 대입

> 대상: Claude API / OpenClaw / Claude Code 를 직접 호출·튜닝하는 파워유저.
> 원칙: **추측 금지**. 구체 숫자는 `docs.claude.com/en/docs/build-with-claude/prompt-caching` 근거. 불명확하면 명시.
> 길이 목표: 400-600줄.

---

## 1. 캐시 기본 개념 — TTL·breakpoint 상한

**What it is**: 동일한 프롬프트 프리픽스(시스템 프롬프트, tools 정의, 초반 대화)를 서버에 일정 기간 **압축 캐시**해두고, 다음 호출에서 프리픽스가 바이트 일치하면 **재계산 없이 재사용**하는 기능.

**확정 수치** (Anthropic docs, prompt-caching 페이지):

| 항목 | 값 | 비고 |
|---|---|---|
| 기본 TTL | **5분** (ephemeral) | 마지막 히트마다 자동 갱신(sliding) |
| 확장 TTL | **1시간** | beta 헤더 `anthropic-beta: extended-cache-ttl-2025-04-11` 필요 |
| 캐시 breakpoint 최대 | **4개** | 한 요청당 `cache_control` 블록 ≤ 4 |
| 최소 캐시 가능 프리픽스 | **1024 tokens** (Sonnet/Opus), **2048 tokens** (Haiku) | 이보다 짧으면 marker를 붙여도 캐시 안 됨 |
| 캐시 scope | **API key + organization + model + tool 구성 동일** | 키가 바뀌면 miss |
| 이미지/tools/system/messages | 모두 캐시 가능 | `cache_control` 을 해당 블록에 붙임 |

**TTL 동작**:
- 5분 ephemeral: 호출이 5분 내에 또 들어오면 TTL **재시작**. 즉 트래픽이 지속되면 계속 살아있다.
- 1시간 extended: beta로 `ttl: "1h"` 를 `cache_control` 에 명시. 쓰기 비용이 더 비쌈(§4).
- 한 요청 안에서 5분 블록과 1시간 블록을 **섞을 수 있음** (가장 긴 TTL 기준으로 계산되지 않고 블록 단위).

**참조**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching

---

## 2. API 사용법 — `cache_control: {type: "ephemeral"}` 위치

**핵심 규칙**: `cache_control` 은 **블록 끝에 붙인 marker**. "여기까지의 프리픽스를 캐시하라" 라는 뜻. 그 블록 **이전**(이 블록을 포함한 그 앞 전체)이 캐시 단위가 된다.

### 2.1 System prompt 캐시

```python
import anthropic

client = anthropic.Anthropic()
resp = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": "너는 ARCHITECTURE 의 메인 에이전트다…",  # static 긴 페르소나
        },
        {
            "type": "text",
            "text": open("team_dna.md").read(),  # 수천 토큰
            "cache_control": {"type": "ephemeral"}
        }
    ],
    messages=[
        {"role": "user", "content": "오늘 뭐해?"}
    ]
)
```

`system` 은 배열. 마지막 블록에 `cache_control` 을 붙이면 **system 전체가 캐시**된다.

### 2.2 Tools 캐시

```python
tools=[
    {"name": "read", "description": "...", "input_schema": {...}},
    {"name": "exec", "description": "...", "input_schema": {...}},
    {
        "name": "memory_get",
        "description": "...",
        "input_schema": {...},
        "cache_control": {"type": "ephemeral"}  # tools 배열 마지막 tool 에
    }
]
```

tools 배열 끝 tool 의 `cache_control` → **tools 전체** 가 캐시된다. tools 는 전송 순서가 보존되어야 하며, 순서가 바뀌면 cache miss(§8).

### 2.3 Messages 안에서 캐시

```python
messages=[
    {
        "role": "user",
        "content": [
            {"type": "text", "text": "참고 문서:\n" + long_doc,
             "cache_control": {"type": "ephemeral"}},  # 긴 RAG 문서 끝
            {"type": "text", "text": "이 문서 기준으로 답해."}
        ]
    }
]
```

content 배열 **중간의 특정 블록**에 marker 를 붙이면 그 블록까지가 프리픽스.

### 2.4 1시간 TTL

```python
"cache_control": {"type": "ephemeral", "ttl": "1h"}
```

- beta 헤더 필수: `extra_headers={"anthropic-beta": "extended-cache-ttl-2025-04-11"}`.
- 요청 하나에 `ttl: "5m"` / `"1h"` 블록 혼재 가능.

**참조**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching#how-to-implement-prompt-caching

---

## 3. 캐시 히트 조건 — 프리픽스 일치·순서

**공식 조건** (모두 AND):

1. **바이트 완전 일치**: 해당 `cache_control` marker **이전의 모든 콘텐츠** 가 이전 요청과 바이트 단위 동일.
   - 공백·개행·JSON 필드 순서까지 포함. 직렬화 차이 있으면 miss.
2. **프리픽스 순서 보존**: `tools → system → messages` 순으로 조립되며, 각 섹션 내부도 배열 순서 유지.
3. **최소 토큰 충족**: 프리픽스 ≥ 모델별 최소치(Sonnet/Opus 1024, Haiku 2048).
4. **TTL 유효**: 5분 / 1시간 이내.
5. **동일 model + 동일 API key(+organization)**.
6. **동일 beta 헤더 집합** (thinking, tool choice 등도 구성 일치).

**히트 판정 단위는 breakpoint 당**:
- breakpoint 여러 개를 걸었다면, 가장 긴 프리픽스 것부터 역순으로 체크. **가장 긴 매칭 breakpoint 의 캐시** 사용, 그 뒤는 새로 계산.
- 예: 4개 breakpoint 중 3번째까지만 일치 → 3번째까지 cache read, 이후는 cache write (또는 normal input).

**자주 놓치는 요인**:
- 시스템 프롬프트 앞에 **타임스탬프·세션 ID** 주입 → 매번 miss (§8).
- tools 정의에 `Dict` 순서 비보장 언어(파이썬 3.7 미만, 일부 JSON 라이브러리) → 직렬화 흔들림.
- messages 첫 user 턴에 **사용자 이름·이메일** 같은 동적 값 주입 → static 프리픽스가 끊김.

**참조**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching#what-can-be-cached

---

## 4. 과금 — 쓰기·읽기 단가와 회수 시점

**Anthropic 공식 pricing 승수** (base input token 가격 기준):

| 항목 | 5분 ephemeral | 1시간 extended |
|---|---|---|
| Cache write (첫 쓰기) | **1.25× base input** | **2.0× base input** |
| Cache read (히트) | **0.1× base input** | **0.1× base input** |
| Output tokens | 1.0× base output | 1.0× base output |
| 일반 input (캐시 없음) | 1.0× base input | — |

**단가 예** (Sonnet 4.5, 대략 — 정확값은 pricing 페이지 확인):
- base input $3/Mtok → 5분 write $3.75, 1h write $6, read $0.3.
- base output $15/Mtok.

**회수 시점 (break-even)**:
- 5분 write 는 1회성에 +25% 비용 → 같은 프리픽스가 **2회 이상** 히트하면 누적 이득.
- 정확히는 쓰기 1.25× + 읽기 0.1× vs 매번 1.0×. **2회** 호출 시: 캐시 = 1.25 + 0.1 = 1.35. 미캐시 = 2.0. → 이득.
- **1회 호출 후 TTL 만료**: 1.25× 만 내고 아무 이득 없음. 즉 "캐시 했지만 한 번만 쓰고 버림" 이 최악 시나리오.
- 1시간 write 는 break-even 이 더 늦음: 2.0 + 0.1 = 2.1 vs 2.0 → **3회째**부터 이득.

**1시간 캐시를 쓸 가치**:
- 프리픽스가 정말 안 바뀌고 호출이 5분 간격보다 드문드문 들어올 때. 예: 슬랙 봇이 1시간에 3-10번 호출 받는 경우.
- 5분 안에 꾸준히 트래픽 있으면 기본 5분으로 충분 (sliding TTL).

**참조**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching#pricing

---

## 5. ARCHITECTURE 파일 대입 — 뭘 캐시하고 뭘 안 하나

ARCHITECTURE 의 파일 카테고리별로 **static/dynamic** 을 나누고 캐시 대상 결정.

### 5.1 `team_dna.md` (팀 공용 DNA, 거의 안 바뀜)

- **위치**: system 배열의 **가장 앞**. 모든 에이전트 공유.
- **캐시**: O. `cache_control` marker 를 team_dna 블록 끝에 둔다.
- **근거**: 바이트 변화가 드물고, 에이전트 전체가 동일 버전을 씀 → 재사용률 최대.

### 5.2 `SOUL.md` (에이전트 페르소나)

- **위치**: team_dna 다음. 에이전트별로 다름.
- **캐시**: O. team_dna + SOUL.md 까지 한 묶음으로 묶어 **SOUL.md 끝에 breakpoint**.
- 주의: SOUL.md 를 수정하면 그 에이전트의 프리픽스 전체가 miss. 수정 빈도 낮음(주/월 단위)이므로 문제 없음.

### 5.3 `AGENTS.md` (에이전트별 운영 규칙, Session Startup / Red Lines 등)

- **위치**: SOUL.md 다음.
- **캐시**: O. 여기에 breakpoint 를 또 둘지 여부는 §6 에서 배치 패턴 따짐.
- OpenClaw `postCompactionSections: ["Session Startup", "Red Lines"]` 가 자동 재주입하므로, auto-compaction 후에도 동일 바이트 유지되도록 재주입 텍스트가 **deterministic** 해야 한다.

### 5.4 `coaching/daily.md` (매일 갱신)

- **위치**: 맨 뒤 쪽(messages 에 가깝게).
- **캐시**: **X**. 매일 바뀜 → breakpoint 뒤로 밀어 **캐시 경계 바깥**에 둔다.
- 넣고 싶으면 1시간 TTL 에도 무의미. 차라리 messages 의 첫 user 턴 안에 참조로 삽입.

### 5.5 `knowledge/` 벡터 RAG

- **동작**: 질의마다 top-k 문서가 달라짐 → static 하지 않음.
- **캐시**: **X**. breakpoint 뒤 user 턴에 삽입.
- 예외: "오늘 이 문서만 계속 본다" 식 핀 고정 workflow 라면 그 세션 범위 안에서 user 턴 첫 블록에 marker 붙이기는 가능. 일반 RAG 에는 권장 X.

### 5.6 시스템 프롬프트 → user 턴 이전 breakpoint

**원칙**: **user 턴 직전**에 breakpoint 하나를 반드시 둔다.
- 이유: system + tools + 과거 대화 모두가 그 breakpoint 앞에 모이면, 다음 user 메시지가 들어와도 system/tools 는 캐시에서 읽힘.
- 구현: system 배열 마지막 블록, 또는 messages 의 마지막 assistant 턴 content 끝.

### 5.7 요약 테이블

| 파일 | 변경 빈도 | 캐시 | 위치 |
|---|---|---|---|
| team_dna.md | 월 단위 | O | system[0] |
| SOUL.md | 주/월 | O | system[1] |
| AGENTS.md | 주 | O | system[2] (breakpoint 후보) |
| coaching/daily.md | 매일 | X | user 턴 안 |
| knowledge/ (RAG) | 쿼리마다 | X | user 턴 안 |
| memory/YYYY-MM-DD.md | 매일 | X | user 턴 안 (bootstrap 제외) |
| MEMORY.md (static 승격본) | 주 | O(조건부) | system 끝 breakpoint 후보 |

---

## 6. 실전 breakpoint 배치 패턴 (static → dynamic)

**4개 상한을 어떻게 쓰나**. 순서는 항상 **가장 static → 가장 dynamic**.

### 6.1 3-layer 표준 패턴 (breakpoint 3개)

```
[tools: 고정 도구 정의] ───── breakpoint #1 (tools 마지막 tool에)
[system: team_dna.md]
[system: SOUL.md] ───────── breakpoint #2 (SOUL 블록 끝)
[system: AGENTS.md]
[system: MEMORY.md (static)] ─ breakpoint #3 (system 마지막 블록)
─ messages: 과거 대화 압축본 (cache-ttl pruning 결과)
─ messages: 현재 user 턴 (캐시 안 함)
```

- #1 tools 끝: tools 가 가장 static. 모델 업그레이드·도구 추가 전까지 불변.
- #2 SOUL 끝: 에이전트 identity. 수정 드물다.
- #3 system 끝: AGENTS.md + 선택적 MEMORY static 파트. 주 단위 변화.

### 6.2 4-layer 패턴 (긴 RAG 문서 pin)

```
#1 tools 끝
#2 team_dna + SOUL 끝
#3 AGENTS.md 끝
#4 messages[0] 에 고정 pin 문서 끝 (예: 이번 세션 내내 참조할 스펙 문서)
```

- #4 는 세션 단위 pin. 세션 바뀌면 버려지니 1시간 TTL 과 맞물림.

### 6.3 피해야 할 패턴

- breakpoint 를 중간중간 **조각조각** 박기 → 각 segment 가 모두 `min prefix tokens` 미만이면 전부 no-op.
- breakpoint 를 messages 앞쪽 user 턴에 박기 → 그 앞의 system/tools 까지 같이 캐시되지만 user 첫 턴 내용이 조금만 달라져도 miss.
- 이미지 블록 뒤에 바로 breakpoint: 이미지 자체가 큰 토큰을 먹어 재업로드 비싸짐. 이미지는 가능하면 static system 안에 넣고 한 번 캐시.

**참조**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching#caching-with-tool-use  +  https://docs.claude.com/en/docs/build-with-claude/prompt-caching#structuring-your-prompt

---

## 7. 캐시 히트율 모니터링 — `usage` 블록

**응답의 `usage` 필드** (Anthropic API):

```json
{
  "usage": {
    "input_tokens": 120,
    "cache_creation_input_tokens": 2843,
    "cache_read_input_tokens": 14501,
    "output_tokens": 512
  }
}
```

**필드 정의**:
- `input_tokens`: 캐시 **밖**의 일반 input 토큰. user 최신 턴 등.
- `cache_creation_input_tokens`: 이번 요청에서 **새로 써진** 캐시 토큰. 1.25× 또는 2.0× 과금.
- `cache_read_input_tokens`: 이번 요청에서 **히트** 해 재사용된 토큰. 0.1× 과금.
- `output_tokens`: 생성 토큰.

**히트율 지표**:
```
hit_rate = cache_read / (cache_read + cache_creation + input_tokens)
```

- 건강: 80% 이상 (system 큰 경우).
- 경고: 50% 이하 → 프리픽스가 자주 깨짐(§8).
- 0 이면 캐시 marker 누락 또는 최소 토큰 미달.

**OpenClaw 쪽 연동**:
- 세션 JSONL 의 `usage` 레코드에 이 필드들이 그대로 쌓인다 (04b2 §5.4).
- `openclaw gateway usage-cost --days 30 --json` 이 이 JSONL 을 긁음. `--json` 출력을 `jq` 로 hit rate 계산 가능.
- 예: `jq -c 'select(.type=="usage")' *.jsonl | jq -s 'map(.cache_read_input_tokens) | add'`

**참조**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching#tracking-cache-performance

---

## 8. 흔한 실수 TOP 10

### 8.1 동적 타임스탬프를 static 블록 **앞** 에 박음
```
system = f"현재 시각: {now}\n{team_dna}"  # NG — 매 요청 miss
```
→ 타임스탬프는 **user 턴** 안, 또는 breakpoint 뒤로.

### 8.2 breakpoint 5개 이상 지정
- 5번째부터 **조용히 무시** 또는 에러. 최대 4개 (§1).

### 8.3 tools 정의 순서 바뀜
- 파이썬 `set()` / 딕셔너리 정렬 / `tools` 동적 구성에서 순서 비결정적 → miss.
- 해결: `sorted(tools, key=lambda t: t["name"])` 로 **명시적 고정**.

### 8.4 messages 첫 턴을 static 처럼 취급
- 첫 user 턴에 `"안녕 {user_name}"` 같은 변수 주입 → 여기부터 miss.
- 첫 턴은 **동적** 취급. static 은 system 으로.

### 8.5 최소 토큰 미달인데 marker 붙임
- system 이 300 토큰인데 `cache_control` 붙이면 **no-op** (Sonnet 1024 미달).
- `usage.cache_creation_input_tokens` 가 0 으로 나오면 의심.

### 8.6 TTL 서로 다른 블록 섞음 + 의도 못 맞춤
- 5분 블록 뒤에 1시간 블록을 두면, 5분 블록이 만료될 때 1시간 블록도 프리픽스가 깨져 같이 miss.
- **더 긴 TTL 을 항상 앞** 쪽에 둘 것.

### 8.7 thinking/extra 헤더 토글 반복
- `thinking` on/off 번갈아 호출 → 구성 키가 바뀌어 miss.
- 에이전트별로 thinking 모드 **고정**.

### 8.8 `system` 을 string 한 줄로 전달
- `system="..."` 는 캐시 marker 못 붙임. **배열** 형태로 전달해야 블록 단위 marker 가능.

### 8.9 tool_choice 바꿈
- `tool_choice: {"type": "auto"}` ↔ `{"type": "tool", "name": "x"}` 변경은 프리픽스 구성 변화로 취급됨.

### 8.10 쓰기 한 번 하고 바로 못 써서 TTL 만료
- 배치/크론 스케줄이 5분보다 긴 간격 → 1.25× 만 내고 매번 새로 씀.
- 해결: 1시간 TTL (주기 30분-1시간) 또는 캐시 포기.

---

## 9. 비용 절감 예상치 — ARCHITECTURE 12 에이전트 시나리오

**가정** (정확한 수치 아님, 계산 예시):
- 에이전트 12개. 각자 메인 세션 활성.
- 에이전트별 프리픽스: team_dna(3k) + SOUL(1.5k) + AGENTS(2k) + tools(1k) = **약 7.5k tokens**.
- user 턴 평균 150 tokens, output 평균 400 tokens.
- 일일 메시지: 에이전트당 평균 40 turns → 480 turns/day.

**미캐시 시**:
- input: 7.5k × 480 = 3.6M tokens/day. $3/Mtok 가정 → **$10.8/day**.
- output: 400 × 480 = 192k tokens. $15/Mtok → $2.88/day.
- 합: **$13.68/day**, $410/month.

**캐시 적용 (5분 sliding, 평균 히트율 85%)**:
- cache write: 15% × 3.6M × 1.25 = 0.675M equiv → $2.025.
- cache read: 85% × 3.6M × 0.1 = 0.306M equiv → $0.918.
- user input (unchanged): 150 × 480 = 72k → $0.216.
- output: $2.88.
- 합: **$6.04/day**, $181/month.

**절감**: **약 56% input 비용 절감**, 전체 약 44% 절감.

**주의**:
- Sonnet 4.5 기준 base input $3/Mtok 가정치. 모델·시점에 따라 다름.
- 히트율 85% 는 "프리픽스 수정 주 1-2회" 가정. 잦은 SOUL 수정은 급락시킴.
- coaching/daily.md · RAG 청크 비용은 별도(캐시 안 됨).
- 1시간 TTL 이 유효한 경우(드문드문 트래픽) +α 절감 가능.

**참조**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching#pricing (base 가격은 https://docs.claude.com/en/docs/about-claude/pricing )

---

## 10. OpenClaw `contextPruning.mode: "cache-ttl"` 과 상호작용

### 10.1 cache-ttl pruning 이 하는 일

`04b2 §1.1` 요약:
- **in-memory만**. 히스토리 중간의 비활성 tool_use/tool_result 블록을 trim/clear.
- 목적: **다음 cache breakpoint 까지의 거리** 를 줄여 cache write 비용 절감.
- 이미지는 건드리지 않음 (재업로드 비쌈).

### 10.2 prompt caching 과의 결합 방식

**전제**: `cache_control` breakpoint 는 OpenClaw 가 자동으로 system 프롬프트 끝에 배치한다(Anthropic OAuth/API-key profile 기본 ON, 04b2 §1.4).

흐름:
1. 사용자 메시지 도착.
2. OpenClaw 가 cache-ttl pruning 판정 — softTrimRatio / hardClearRatio 체크.
3. 임계 넘으면 히스토리 중간의 큰 tool_result 를 `<truncated>` placeholder 로 치환.
4. 프리픽스가 이전 요청과 **같은 모양** 으로 복원됨 → Anthropic 쪽에서 cache hit 판정 용이.
5. 요청 전송. `usage.cache_read_input_tokens` 에 반영.

### 10.3 `contextPruning.mode: "cache-ttl"` 이 꺼져 있으면

- 긴 tool_result 가 누적되면 프리픽스가 계속 늘어남 → breakpoint 뒤쪽 콘텐츠가 매번 바뀜.
- OpenClaw가 breakpoint 를 movable 하게 관리하지 않는 한, cache write 반복 → 비용 상승.
- 그래서 Anthropic profile 은 **기본 ON**.

### 10.4 `/compact` 와 분리

- `/compact` 는 **요약 메시지로 치환** — 프리픽스 바이트 자체가 달라지는 이벤트.
- 결과: compact 직후 **첫 요청은 cache miss 100% → cache write** 가 일어난다. 이게 `postCompactionSections` (AGENTS.md 재주입) 가 **deterministic** 해야 하는 이유 (04b2 §1.2).
- compact 직후 수 분 내 트래픽이 있어야 5분 TTL 회수 가능.

### 10.5 `imageMaxDimensionPx` + caching

- 이미지 블록은 trim/clear 금지 → 캐시해야 할 경우 system 안에 두고 처음에만 비용 내기.
- `imageMaxDimensionPx: 800` 은 업로드 토큰을 먼저 줄여 **cache write 의 1.25× 승수 기준 토큰 자체** 를 줄인다. 캐시와 직교.

### 10.6 실전 가드라인

1. OpenClaw Anthropic profile → `contextPruning.mode: "cache-ttl"` 그대로 둔다. 끄지 말 것.
2. `/compact` 직후 5분 내 여러 턴 돌도록 워크플로우 설계 (batch 메시지 모아치기).
3. 장시간 idle 후 재개 가능성이 높으면 **1시간 TTL** 을 system 끝 breakpoint 에만 고려. 비용 계산은 3회 이상 히트 확인 후.
4. `usage.cache_creation_input_tokens` 가 **매 요청마다** 나오면 어딘가 프리픽스가 깨지고 있음. JSONL 에서 직전 요청과 diff 뜨기.

**참조**:
- https://docs.claude.com/en/docs/build-with-claude/prompt-caching
- 로컬: `/home/nini/.claude/downloads/study/04b2_openclaw_context_memory.md` §1.1, §1.2, §1.4, §1.5

---

## 미명시·확인필요

1. **Haiku 4.5 의 최소 캐시 프리픽스** 가 정말 2048 인지, 3.5 이후 변동 있는지 — docs 최신판 확인.
2. 이미지 블록을 `cache_control` 으로 덮었을 때 **re-upload 생략 범위** 구체 규칙. docs 는 "캐시 가능" 만 명시.
3. **조직/워크스페이스 수준 scope** 세부. 동일 org 내 다른 key 가 동일 캐시를 공유하는지 여부.
4. 1시간 extended TTL 의 **GA 여부** (2025-Q2 시점 beta). 현재 프로덕션 사용 전 상태 재확인.
5. OpenClaw 가 자동 배치하는 breakpoint **개수·위치** 의 정확한 규칙. 04b2 는 "배치한다" 까지만.

---

끝. 분량 기준: ~540 줄 (목표 400-600 내).
