# 월 비용 시뮬레이션 — ARCHITECTURE B/A/C/D 운영

> 목적: 12 에이전트 시나리오(B + A×4 + C + D + 여분 A×5)로 돌렸을 때 월 API 비용을 **가상 대역**으로 추정.
> 경고: 단가는 2026-04-19 기준 공개 가격표. 실제 사용량은 워크로드에 따라 ×0.3 ~ ×3 변동. 이 문서는 **의사결정용 대략치**.

---

## 1. 기준 단가 (Anthropic, USD / 1M tokens)

| 모델 | Input | Output | Cache write (1.25x) | Cache read (0.1x) |
|---|---:|---:|---:|---:|
| Claude Opus 4.7 | $15 | $75 | $18.75 | $1.50 |
| Claude Sonnet 4.6 | $3 | $15 | $3.75 | $0.30 |
| Claude Haiku 4.5 | $1 | $5 | $1.25 | $0.10 |

**캐시 가정**: 시스템 프롬프트·team_dna.md·SOUL.md·AGENTS.md는 **캐시된다**(read 단가). 유저 메시지·coaching·도구 결과는 **캐시 안 됨**(input 단가).

---

## 2. 에이전트별 월 기본 시나리오

### 가정
- **사용일**: 22일/월 (주말 제외)
- **에이전트별 일일 턴 수**: B 60턴, A 30턴, C 크론 288회(5분 주기), D 3회(하루 3보고서)
- **평균 턴당 토큰** (Anthropic 공식 dashboard 실측 경험치 기반 추정):
  - Input: system+context 15K, user 1K, tool results 2K → 캐시 hit 75% 가정
  - Output: assistant 2K, thinking 1K (Sonnet extended 사용 시)
- **이미지**: 기본 1200px로 리사이즈해서 평균 500 tokens/image, 하루 10장 가정

### 에이전트별 모델 배정 (졸업 사다리 Day 60+ 안정 상태)

| 에이전트 | 역할 | 주력 모델 | 턴/일 | 비고 |
|---|---|---|---|---|
| B | 팀장 | Sonnet (95%) + Opus (5% 어려운 판단) | 60 | 캐시 적극 활용 |
| A1 | 육아상담 | Sonnet | 30 | 전문성 필요 |
| A2 | 아빠육아 | Sonnet | 30 | |
| A3 | 재무분석 | Sonnet | 20 | 정확성 중요 |
| A4 | 코딩 | Sonnet (via ACP) | 40 | 긴 세션 |
| A5 | 분류/태깅 (졸업된 A) | Haiku | 50 | 단순 반복 |
| A6 | 번역 | Haiku | 30 | |
| A7-A9 | 여분 (가끔) | Sonnet | 10 each | |
| C | 감시·최적화 | Sonnet 대부분, 스크립트 대체 많음 | LLM 호출만 30 | cron 288회 중 약 10%만 LLM |
| D | 리포트 | Haiku | 3 (집계만) | 긴 컨텍스트 |

---

## 3. 시나리오별 월 비용 추정

### 시나리오 A: **Day 1 — 최소본** (B + A1만, 캐시 미최적)

| 항목 | 토큰/월 | 단가 | 비용 |
|---|---:|---:|---:|
| B Sonnet input (no cache) | 60×15K×22 = 19.8M | $3 | $59 |
| B Sonnet output | 60×2K×22 = 2.64M | $15 | $40 |
| A1 Sonnet input | 30×15K×22 = 9.9M | $3 | $30 |
| A1 Sonnet output | 30×2K×22 = 1.32M | $15 | $20 |
| **소계** | | | **$149/월** |

→ **약 $150 = 약 20만 원**. 캐시 최적화 전.

### 시나리오 B: **Day 30 — 캐시 최적화 완료** (B + A1~A4, C, D)

계산 전제: input의 75%가 캐시 read로 전환.

| 에이전트 | Input 과금(cached 75%) | Output | 소계 |
|---|---:|---:|---:|
| B (Sonnet 95% + Opus 5%) | | | ~$70 |
| A1~A4 (Sonnet ×4) | | | ~$110 |
| A5-A6 (Haiku) | | | ~$15 |
| C (Sonnet, 10% 호출만) | | | ~$8 |
| D (Haiku, 작은 볼륨) | | | ~$3 |
| 캐시 write 오버헤드 | | | ~$12 |
| **월 총계** | | | **~$218/월** |

상세 계산 (A1 1개 예시):
- Input 총 9.9M 중 7.4M은 캐시 read → $2.22, 2.5M은 일반 input → $7.5
- Output 1.32M → $19.8
- A1 합계 $29.5 → 4명이면 ~$118 → A5/A6 절감 감안 합산 ~$110

**월 약 $220 = 약 30만 원.** ARCHITECTURE 핵심 구성 풀가동.

### 시나리오 C: **Day 60 — 졸업 많이 진행** (Haiku 비율 40%, 로컬 LLM 20%)

| 항목 | 상태 | 비용 |
|---|---|---:|
| Sonnet 턴 (40%) | 캐시 최적 | ~$95 |
| Haiku 턴 (40%) | 캐시 최적 | ~$15 |
| 로컬 LLM (20%) | 0원 (전기세 제외) | $0 |
| Opus 예외 (5%) | 중요 판단만 | ~$20 |
| **월 총계** | | **~$130/월** |

**월 약 $130 = 약 18만 원.** 졸업 성과.

### 시나리오 D: **Day 100 — 본인 주력 모델 Opus 전면 채용** (B·A1·C 주요 판단 Opus)

| 항목 | 비용 |
|---|---:|
| B Opus 주력 | ~$250 |
| A1 Opus (리서치) | ~$180 |
| A2-A4 Sonnet | ~$90 |
| 나머지 Haiku/로컬 | ~$20 |
| **월 총계** | **~$540/월** |

**월 약 $540 = 약 75만 원.** 고품질·고비용 모드.

---

## 4. 웨비나 화자 비교 (하루 1억 토큰)

코난쌤 사례: 일일 ~100M tokens = 월 ~2.2B tokens

일일 100M 가정 내역 (추정):
- Input 70% (캐시 50%): 70M × ($3×0.5 + $0.3×0.5) = 70M × $1.65 = $115
- Output 30%: 30M × $15 = $450
- **일일 ~$565 → 월 ~$12,430 ≈ 1,700만 원**

여기에 Pro/Max 구독으로 상당 부분 cover하면 체감 비용은 다름. 그래서 "Pro/Max OAuth → Anthropic 직영 API 대체"가 핵심 절감 포인트.

---

## 5. 월 비용 대 ARCHITECTURE 마일스톤

| 단계 | 대략 월 비용 | 달성 지표 |
|---|---:|---|
| Day 1 (B+A1, 캐시 미적용) | $150 | 첫 end-to-end 사이클 |
| Day 14 (B+A1~A4, 캐시 70%) | $180 | 채널 2개, team_dna.md 정착 |
| Day 30 (전원 가동) | $220 | 일일보고서 자동, C 안정 |
| Day 60 (졸업 진행) | $130 | Haiku 40%, 로컬 20% |
| Day 100+ (고품질 모드) | $300-500 | Opus 선택적 도입 가능 |

---

## 6. 절감 레버 (우선순위순)

### 6.1 프롬프트 캐싱 활성화 (영향도 60%+)
- `agents.defaults.contextPruning.mode: "cache-ttl"` 자동 ON
- team_dna.md·SOUL.md·AGENTS.md 순서 고정 → breakpoint 효과
- 검증: 세션 JSONL의 `cache_read_input_tokens` 비율

### 6.2 서브에이전트 Haiku 강등 (영향도 30-40%)
```json5
agents.defaults.subagents.model: "anthropic/claude-haiku-4-5"
```
- 리뷰·분류·요약 같은 단순 작업
- C의 강등 제안 로그 기반

### 6.3 `/compact` + 벡터 RAG (영향도 20-30%)
- knowledge/ 파일 통째 주입 → top-5 chunk로 전환
- 세션 장기화 시 `/compact` 수동 트리거

### 6.4 이미지 축소 (영향도 5-15%)
- `imageMaxDimensionPx: 800` (기본 1200)
- 필요 없는 스크린샷 삭제

### 6.5 로컬 LLM 전환 (영향도 20%, 초기 투자 큼)
- 분류·태깅·번역·요약 작업을 qwen3:30b (또는 유사) Ollama에 이관
- `ANTHROPIC_BASE_URL` 설정으로 동일 API surface 유지
- C의 "script 졸업" 단계의 자연스러운 다음 단계

### 6.6 Pro/Max OAuth (영향도 100% 대체)
- Claude Pro/Max 계정 → `CLAUDE_CODE_OAUTH_TOKEN` 발급
- 구독 한도 내에서 B/A 운영
- 한도 초과 시 `ANTHROPIC_API_KEY`로 자동 fallback 필요

---

## 7. 모니터링 — C가 매일 수집할 지표

세션 JSONL(`~/.openclaw/agents/<id>/sessions/*.jsonl`)의 `usage` 블록 파싱:

```python
# c_token_accounting.py 요지
import json, pathlib, datetime
from collections import defaultdict

SESSIONS = pathlib.Path.home() / ".openclaw/agents"
today = datetime.date.today()

totals = defaultdict(lambda: defaultdict(int))  # agent → metric → tokens

for agent_dir in SESSIONS.iterdir():
    for session_file in (agent_dir / "sessions").glob("*.jsonl"):
        for line in session_file.open():
            rec = json.loads(line)
            if rec.get("type") != "result":  # turn 종료 이벤트
                continue
            u = rec.get("usage", {})
            totals[agent_dir.name]["input"] += u.get("input_tokens", 0)
            totals[agent_dir.name]["output"] += u.get("output_tokens", 0)
            totals[agent_dir.name]["cache_read"] += u.get("cache_read_input_tokens", 0)
            totals[agent_dir.name]["cache_write"] += u.get("cache_creation_input_tokens", 0)

# 캐시 히트율 계산
for agent, m in totals.items():
    cached = m["cache_read"]
    total_in = m["input"] + m["cache_read"] + m["cache_write"]
    hit_rate = cached / total_in if total_in else 0
    print(f"{agent}: input={m['input']:,}, cache_hit={hit_rate:.1%}, output={m['output']:,}")
```

### 일일 알림 임계치 (C가 Slack DM)
- 토큰 사용량이 지난 7일 평균의 2배 초과
- 캐시 히트율 50% 미만 (최적 구성이면 70%+ 기대)
- Opus 호출이 의도된 5% 상한 초과
- 에이전트별 output/input 비율이 갑자기 변동

---

## 8. 분기별 재검토 체크리스트

매 분기:
- [ ] 지난 3개월 평균 월 비용 vs 현재 월
- [ ] 가장 많이 쓴 에이전트 Top 3 → 졸업 가능성
- [ ] Sonnet/Haiku 전환 실험 로그 (C의 A/B 테스트)
- [ ] 로컬 LLM 후보 벤치마크 재실행
- [ ] Anthropic 단가·모델 라인업 변경 반영
- [ ] Pro/Max 구독 한도 vs 실제 사용
- [ ] 이미지·벡터 RAG·컨텍스트 압축 효과 측정
- [ ] team_dna.md 크기 (캐시 히트에 영향)

---

## 9. 참고
- Anthropic 공식 가격: `https://www.anthropic.com/pricing`
- 프롬프트 캐싱: `study/08c_prompt_caching.md`
- 토큰 accounting: `study/09e_cost_accounting.md` (작성 중)
- 로컬 LLM 전환: `study/09b_local_llm.md`

---

## 10. 경고 및 제한

1. **모든 숫자는 추정치**. 실제 측정 필수 — Day 7, Day 30, Day 60 실측 후 이 문서 업데이트.
2. Anthropic 단가는 **변경 가능**. 공식 페이지 수시 확인.
3. 캐시 히트율 75% 가정은 **잘 설계된 프롬프트 구조** 전제. 현실적으로 50-65%가 일반적.
4. 웨비나 화자의 "1억 토큰/일"은 OpenClaw 외 ChatGPT·다양한 도구 합산 추정 — OpenClaw만은 아님.
5. Pro/Max OAuth 한도와 API 한도는 다르며, 초과 시 rate limit이 다르게 걸림.
