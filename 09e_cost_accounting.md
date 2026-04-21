# 09e. 토큰·비용 회계 — 실측·모니터링·대시보드

> **이 문서의 역할**: `13_cost_model.md`는 *월 단위 시뮬레이션/예측*을 다룬다.
> 이 문서는 그와 중복되지 않게 **이미 실행된 세션의 실측값을 어떻게 긁어모아,
> 실시간으로 감시하고, 주간 리포트로 뽑아내는가**에 집중한다.
> — 예측(ex-ante) 과 실측(ex-post) 은 별개의 파이프라인이다.

---

## 1. 왜 별도 회계(accounting)가 필요한가

`ARCHITECTURE.md §6 "토큰 추이 차트"`가 요구하는 그림은 단순한 "이번 달 얼마
썼지?"가 아니다. 다중 에이전트 워크플로에서 **누가 얼마나, 언제, 왜** 토큰을
태웠는지 인과적으로 역추적할 수 있어야 다음 질문에 답할 수 있다.

- 어제 A 에이전트의 output 토큰이 평소의 3배였다 — 어느 태스크 때문인가?
- D가 만든 리포트의 캐시 히트율이 40%로 떨어졌다 — 프롬프트 구조가 바뀌었나?
- Opus 호출이 한 주에 $180을 찍었는데, 어느 서브태스크가 범인인가?
- 이번 달 예산 75%를 이미 소진했는데, 남은 기간 어떤 에이전트를 해스크로
  다운그레이드해야 하는가?

Anthropic 콘솔(console.anthropic.com → Usage 탭)은 계정 **총합**만 보여준다.
에이전트별, 태스크별, 심지어 "어떤 MCP 서버가 얼마나 썼는지"는 **세션 JSONL
파싱 없이는 알 수 없다**. 이 문서가 채우는 공백은 정확히 이 세분화다.

세 가지 목적:

1. **가시성(visibility)** — 주간 Markdown 리포트로 에이전트별 토큰 흐름 파악
2. **이상 탐지(anomaly detection)** — 7일 이동평균의 2σ 초과 시 즉시 Slack DM
3. **예산 관리(budgeting)** — Pro/Max 일일 메시지 한도, 월 예산 임계치 알림

---

## 2. 데이터 소스 3가지

세 소스를 **교차 검증**하면 한 소스의 결손/지연을 다른 소스가 메운다.

### (a) 세션 JSONL의 `usage` 블록 — 턴 단위, 에이전트별

- 위치: `~/.openclaw/agents/<agent>/sessions/<session-id>.jsonl`
- 각 assistant 메시지 한 줄마다 `message.usage` 포함
- 해상도: **턴(turn) 단위** — 가장 세밀
- 지연: **실시간** — 응답 수신 즉시 디스크 기록
- 신뢰도: 높음 — Anthropic SDK가 직접 채워주는 필드
- 단점: 에이전트 프로세스가 kill -9 로 죽으면 해당 세션 마지막 턴 누락 가능

### (b) Anthropic Usage API — 계정 단위, 일 단위 집계

- 정확한 엔드포인트: **미명시** — 공식 docs 확인 필요
  - `https://docs.anthropic.com/en/api/admin-api/usage-cost/get-messages-usage-report`
  - `https://docs.anthropic.com/en/api/admin-api/usage-cost/get-cost-report`
- Admin API 키 (`sk-ant-admin-...`) 필요 — 일반 API 키로는 **401 Unauthorized**
- 해상도: 일(day) 단위 bucket — 시간 단위도 지원할 수 있으나 미확인
- 지연: 보통 **수 분 ~ 수 시간** (Anthropic 내부 집계 파이프라인)
- 신뢰도: 최종 진실(source of truth) — 과금 기준
- 단점: 에이전트/세션 구분 불가 — 계정 전체 총합만

### (c) nanoclaw SQLite `store/messages.db` — 메시지/태스크 단위

- 위치: `~/.openclaw/store/messages.db` (스키마는 별도 문서 참조)
- 해상도: **메시지** 단위, `task_id`로 그룹핑 가능
- 지연: 실시간 (세션 JSONL과 동시 기록)
- 신뢰도: 중간 — 토큰 값은 세션 JSONL에서 복사된 것이므로 **2차 소스**
- 용도: 태스크 단위 집계, ACK 체인 추적에 유리

### 비교표

| 소스              | 해상도        | 지연      | 신뢰도 | 에이전트 구분 | 모델 구분 |
|-------------------|---------------|-----------|--------|---------------|-----------|
| 세션 JSONL        | 턴            | 실시간    | 상     | O             | O         |
| Usage API         | 일 (bucket)   | 수 분~시간| 최상   | X             | O         |
| messages.db       | 메시지/태스크 | 실시간    | 중     | O             | O         |

**권장 조합**:
- 실시간 감시·이상 탐지 → (a) 세션 JSONL
- 주간 리포트의 에이전트 세분화 → (a) + (c)
- 월말 과금 대조(reconciliation) → (b) Usage API

---

## 3. 세션 JSONL `usage` 필드 해부

assistant 턴 한 줄 샘플(공백 정리, 일부 필드 생략):

```json
{
  "type": "assistant",
  "timestamp": "2026-04-19T10:23:14.551Z",
  "session_id": "a1b2c3d4-...",
  "message": {
    "id": "msg_01Xx...",
    "model": "claude-opus-4-7-20260115",
    "role": "assistant",
    "content": [{"type": "text", "text": "..."}],
    "stop_reason": "end_turn",
    "stop_sequence": null,
    "usage": {
      "input_tokens": 412,
      "output_tokens": 1843,
      "cache_creation_input_tokens": 8192,
      "cache_read_input_tokens": 24576,
      "service_tier": "standard"
    }
  }
}
```

### 필드별 의미

| 필드                          | 의미                                        | 집계 시 주의 |
|-------------------------------|---------------------------------------------|--------------|
| `input_tokens`                | 캐시 미적용 입력 토큰                       | **누적 가능** |
| `output_tokens`               | 생성된 토큰 (thinking 포함)                 | **누적 가능** |
| `cache_creation_input_tokens` | 이 턴에서 캐시에 기록한 토큰 (1.25x 과금)   | **누적 가능** |
| `cache_read_input_tokens`     | 캐시에서 읽은 토큰 (0.1x 과금)              | **누적 가능** |
| `service_tier`                | `standard` / `priority` / `batch` 등        | 가격 테이블 분기 |
| `stop_reason`                 | `end_turn` / `max_tokens` / `tool_use` 등   | 오류 필터링  |

### Thinking (extended thinking)

extended thinking 블록의 토큰은 **`output_tokens`에 포함**된다.
별도 필드로 분리되지 않으므로 "순수 응답 토큰 vs thinking 토큰" 구분은
기본 usage 블록만으로는 **불가능**(content 배열의 `thinking` 블록 텍스트를
tokenizer로 다시 세어야 근사치 가능).

### Service tier

- `standard`: 정가
- `priority`: 프리미엄 (가격 ~1.5x — 정확 배수는 **미명시**, 공식 가격표 확인)
- `batch`: 0.5x — 대량 배치 처리용

가격 계산 시 `service_tier`별 곱수를 테이블로 두고 분기해야 한다.

### Stop reason 분포

이상 탐지의 약한 신호:
- `max_tokens` 비율이 급증 → 프롬프트가 응답을 너무 길게 유도
- `tool_use`가 과도 → 도구 체인 길이 점검
- `refusal` 발생 → safety 관련 prompting 이슈

---

## 4. 파싱 스크립트 — `c_token_accounting.py`

복붙 가능한 완성본. Python 3.10+, 표준 라이브러리만 사용.

```python
#!/usr/bin/env python3
"""
c_token_accounting.py — 세션 JSONL → 일자별·에이전트별·모델별 집계 리포트.

실행:  python3 c_token_accounting.py [--date YYYY-MM-DD] [--days 7]
출력:  ~/.openclaw/shared/reports/tokens-YYYY-MM-DD.md
"""
from __future__ import annotations
import argparse
import json
import os
import sys
from collections import defaultdict
from datetime import date, datetime, timedelta, timezone
from pathlib import Path
from typing import Any, Iterator

# --- 설정 ---------------------------------------------------------------------
HOME = Path.home()
AGENTS_ROOT = HOME / ".openclaw" / "agents"
REPORT_DIR = HOME / ".openclaw" / "shared" / "reports"
REPORT_DIR.mkdir(parents=True, exist_ok=True)

# 가격표 — 2026-01 기준 (단위: USD / 1M tokens). 변경 시 여기만 수정.
# 실제 값은 https://www.anthropic.com/pricing 확인.
PRICE = {
    "claude-opus-4-7":   {"in": 15.00, "out": 75.00, "cache_w": 18.75, "cache_r": 1.50},
    "claude-sonnet-4-5": {"in":  3.00, "out": 15.00, "cache_w":  3.75, "cache_r": 0.30},
    "claude-haiku-4":    {"in":  0.80, "out":  4.00, "cache_w":  1.00, "cache_r": 0.08},
}
TIER_MULT = {"standard": 1.0, "priority": 1.5, "batch": 0.5}  # priority 배수 미확인

# --- 파싱 ---------------------------------------------------------------------
def iter_usage_rows(root: Path) -> Iterator[dict[str, Any]]:
    """모든 JSONL을 스트리밍하며 assistant 턴의 usage dict를 yield."""
    for jsonl in root.glob("*/sessions/*.jsonl"):
        agent = jsonl.parents[1].name
        session_id = jsonl.stem
        try:
            with jsonl.open("r", encoding="utf-8") as f:
                for lineno, line in enumerate(f, 1):
                    line = line.strip()
                    if not line:
                        continue
                    try:
                        rec = json.loads(line)
                    except json.JSONDecodeError:
                        # 세션이 쓰기 중일 수 있음 → 마지막 줄 잘림 허용
                        continue
                    if rec.get("type") != "assistant":
                        continue
                    msg = rec.get("message") or {}
                    usage = msg.get("usage")
                    if not usage:
                        continue
                    ts = rec.get("timestamp")
                    if not ts:
                        continue
                    dt = datetime.fromisoformat(ts.replace("Z", "+00:00"))
                    yield {
                        "date": dt.astimezone(timezone.utc).date(),
                        "agent": agent,
                        "session": session_id,
                        "model": _norm_model(msg.get("model", "unknown")),
                        "tier": usage.get("service_tier", "standard"),
                        "in": usage.get("input_tokens", 0) or 0,
                        "out": usage.get("output_tokens", 0) or 0,
                        "cw": usage.get("cache_creation_input_tokens", 0) or 0,
                        "cr": usage.get("cache_read_input_tokens", 0) or 0,
                        "stop": msg.get("stop_reason"),
                    }
        except OSError as e:
            print(f"[warn] {jsonl}: {e}", file=sys.stderr)


def _norm_model(raw: str) -> str:
    """'claude-opus-4-7-20260115' → 'claude-opus-4-7' 로 버전 suffix 제거."""
    for key in PRICE:
        if raw.startswith(key):
            return key
    return raw


# --- 집계 ---------------------------------------------------------------------
def aggregate(rows: Iterator[dict], since: date, until: date) -> dict:
    """기간 필터 + 다차원 집계. 반환: 여러 pivot dict."""
    by_day_agent: dict[tuple[date, str], dict[str, int]] = defaultdict(
        lambda: {"in": 0, "out": 0, "cw": 0, "cr": 0, "turns": 0}
    )
    by_model: dict[str, dict[str, int]] = defaultdict(
        lambda: {"in": 0, "out": 0, "cw": 0, "cr": 0, "turns": 0, "cost": 0.0}
    )
    stop_reasons: dict[str, int] = defaultdict(int)
    total_turns = 0

    for r in rows:
        if not (since <= r["date"] <= until):
            continue
        k = (r["date"], r["agent"])
        for f in ("in", "out", "cw", "cr"):
            by_day_agent[k][f] += r[f]
            by_model[r["model"]][f] += r[f]
        by_day_agent[k]["turns"] += 1
        by_model[r["model"]]["turns"] += 1
        stop_reasons[r["stop"] or "unknown"] += 1
        total_turns += 1
        by_model[r["model"]]["cost"] += _cost(r)

    return {
        "by_day_agent": dict(by_day_agent),
        "by_model": dict(by_model),
        "stop_reasons": dict(stop_reasons),
        "total_turns": total_turns,
    }


def _cost(r: dict) -> float:
    p = PRICE.get(r["model"])
    if not p:
        return 0.0
    mult = TIER_MULT.get(r["tier"], 1.0)
    return mult * (
        r["in"] * p["in"] + r["out"] * p["out"]
        + r["cw"] * p["cache_w"] + r["cr"] * p["cache_r"]
    ) / 1_000_000


def cache_hit_rate(agg: dict) -> float:
    """cache_read / (cache_read + input) — 캐시가 얼마나 일을 덜었는지."""
    cr = sum(v["cr"] for v in agg["by_model"].values())
    ip = sum(v["in"] for v in agg["by_model"].values())
    denom = cr + ip
    return (cr / denom) if denom else 0.0


# --- 리포트 ---------------------------------------------------------------------
def render(agg: dict, since: date, until: date) -> str:
    lines: list[str] = []
    lines.append(f"# 토큰 회계 리포트 — {since} ~ {until}")
    lines.append("")
    lines.append(f"- 기간: {(until - since).days + 1}일")
    lines.append(f"- 총 턴 수: {agg['total_turns']:,}")
    lines.append(f"- 캐시 히트율: {cache_hit_rate(agg) * 100:.1f} %")
    lines.append(f"- 총 비용(추정): ${sum(v['cost'] for v in agg['by_model'].values()):.2f}")
    lines.append("")

    # 모델별 총계
    lines.append("## 모델별 총계")
    lines.append("| 모델 | 턴 | input | output | cache_w | cache_r | 비용(USD) |")
    lines.append("|---|---:|---:|---:|---:|---:|---:|")
    for m, v in sorted(agg["by_model"].items(), key=lambda x: -x[1]["cost"]):
        lines.append(
            f"| {m} | {v['turns']:,} | {v['in']:,} | {v['out']:,} "
            f"| {v['cw']:,} | {v['cr']:,} | ${v['cost']:.2f} |"
        )
    lines.append("")

    # 일자 × 에이전트 pivot
    days = sorted({d for d, _ in agg["by_day_agent"]})
    agents = sorted({a for _, a in agg["by_day_agent"]})
    lines.append("## 일자 × 에이전트 (output tokens)")
    lines.append("| 일자 | " + " | ".join(agents) + " |")
    lines.append("|---|" + "---:|" * len(agents))
    for d in days:
        row = [f"{d}"]
        for a in agents:
            v = agg["by_day_agent"].get((d, a), {}).get("out", 0)
            row.append(f"{v:,}" if v else "·")
        lines.append("| " + " | ".join(row) + " |")
    lines.append("")

    # stop_reason 분포
    lines.append("## Stop reason 분포")
    for k, v in sorted(agg["stop_reasons"].items(), key=lambda x: -x[1]):
        lines.append(f"- `{k}`: {v}")
    lines.append("")

    return "\n".join(lines)


# --- main ---------------------------------------------------------------------
def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("--date", default=date.today().isoformat())
    ap.add_argument("--days", type=int, default=7)
    args = ap.parse_args()

    until = date.fromisoformat(args.date)
    since = until - timedelta(days=args.days - 1)

    rows = list(iter_usage_rows(AGENTS_ROOT))
    agg = aggregate(iter(rows), since, until)
    md = render(agg, since, until)

    out = REPORT_DIR / f"tokens-{until.isoformat()}.md"
    out.write_text(md, encoding="utf-8")
    print(f"[ok] wrote {out}  ({len(rows):,} turns scanned)")


if __name__ == "__main__":
    main()
```

실행:

```bash
python3 c_token_accounting.py                    # 오늘 기준 7일
python3 c_token_accounting.py --date 2026-04-18 --days 30
```

---

## 5. 이상 탐지 로직

위 스크립트의 출력(`by_day_agent`)을 **시계열**로 저장해두고, 매일 돌면서
임계치를 넘으면 Slack DM.

### 5.1 2σ 초과 룰 (지난 7일 기준)

```python
# c_anomaly_detect.py — c_token_accounting.py 의 aggregate 결과를 입력으로
import statistics

def flag_spikes(history: list[dict], today: dict, sigma: float = 2.0) -> list[str]:
    """history: 지난 7일 각 날의 agent→out 딕셔너리. today: 오늘의 동일."""
    alerts = []
    for agent, today_out in today.items():
        series = [h.get(agent, 0) for h in history]
        if len(series) < 3 or sum(series) == 0:
            continue
        mu = statistics.mean(series)
        sd = statistics.pstdev(series) or 1.0
        z = (today_out - mu) / sd
        if z > sigma:
            alerts.append(
                f":rotating_light: `{agent}` output_tokens={today_out:,} "
                f"(7d avg {mu:,.0f}, z={z:.1f}σ)"
            )
    return alerts
```

### 5.2 캐시 히트율 50% 미만 경고

```python
if cache_hit_rate(agg) < 0.50:
    alerts.append(
        f":warning: 캐시 히트율 {cache_hit_rate(agg)*100:.1f}% — "
        f"프롬프트 구조 변경 또는 TTL 5분 만료 의심"
    )
```

### 5.3 Opus 일일 예산 상한

```python
OPUS_DAILY_CAP_USD = 20.0
opus_today = agg["by_model"].get("claude-opus-4-7", {}).get("cost", 0)
if opus_today > OPUS_DAILY_CAP_USD:
    alerts.append(
        f":money_with_wings: Opus 오늘 ${opus_today:.2f} — "
        f"상한 ${OPUS_DAILY_CAP_USD} 초과"
    )
```

### 5.4 output/input 비율 급변

각 에이전트마다 정상적인 out/in 비율 범위가 있다 (예: A는 보통 3~5배, D는
8~12배). 비율이 평소의 2배 이상 튀면 "프롬프트가 비정상적으로 짧거나 응답이
이상하게 길다"는 신호.

```python
def flag_ratio_shift(today: dict, baseline: dict, threshold: float = 2.0) -> list[str]:
    alerts = []
    for agent, v in today.items():
        if not v["in"]:
            continue
        ratio = v["out"] / v["in"]
        base = baseline.get(agent)
        if not base or base == 0:
            continue
        if ratio / base > threshold or base / ratio > threshold:
            alerts.append(
                f":chart_with_upwards_trend: `{agent}` out/in={ratio:.1f} "
                f"(baseline {base:.1f})"
            )
    return alerts
```

### 5.5 Slack DM 전송

```python
import urllib.request, json

def slack_dm(webhook_url: str, text: str) -> None:
    req = urllib.request.Request(
        webhook_url,
        data=json.dumps({"text": text}).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req, timeout=5) as r:
        r.read()
```

---

## 6. Anthropic Usage API 호출

> **경고**: 아래 엔드포인트·쿼리 파라미터·헤더 구조는 **미명시** — Anthropic
> docs 원문 확인 후 수정 필요.
> 공식 출처:
> - https://docs.anthropic.com/en/api/admin-api/usage-cost/get-messages-usage-report
> - https://docs.anthropic.com/en/api/admin-api/usage-cost/get-cost-report

### 6.1 추정 구조 (확인 전까지 프로토타입용)

```python
import os, urllib.request, urllib.parse, json

ADMIN_KEY = os.environ["ANTHROPIC_ADMIN_KEY"]   # sk-ant-admin-...
# 실제 path/버전은 docs 확인
BASE = "https://api.anthropic.com/v1/organizations/usage_report/messages"

def fetch_usage(starting_at: str, ending_at: str, bucket: str = "1d") -> dict:
    params = {
        "starting_at": starting_at,   # ISO8601
        "ending_at": ending_at,
        "bucket_width": bucket,       # "1d" / "1h" — 지원 여부 미확인
        # "group_by": "model",        # 지원 여부 미확인
    }
    url = BASE + "?" + urllib.parse.urlencode(params)
    req = urllib.request.Request(
        url,
        headers={
            "x-api-key": ADMIN_KEY,
            "anthropic-version": "2023-06-01",   # 버전 헤더 — docs 확인
            "content-type": "application/json",
        },
    )
    with urllib.request.urlopen(req, timeout=30) as r:
        return json.loads(r.read())
```

### 6.2 Admin API 키 발급

1. console.anthropic.com → Settings → **Admin Keys** (일반 API 키와 별도 탭)
2. 조직 관리자 권한 필요
3. 키 prefix: `sk-ant-admin-...`
4. 환경변수 `ANTHROPIC_ADMIN_KEY`에 저장 — 일반 `ANTHROPIC_API_KEY`와 혼동 금지

### 6.3 교차 검증 로직

```python
def reconcile(jsonl_agg: dict, api_resp: dict, tolerance: float = 0.05) -> list[str]:
    """세션 JSONL 총합과 Usage API 총합의 차이가 5% 이상이면 경고."""
    diffs = []
    jsonl_total_in  = sum(v["in"]  for v in jsonl_agg["by_model"].values())
    jsonl_total_out = sum(v["out"] for v in jsonl_agg["by_model"].values())
    # api_resp 구조는 docs 확인 후 아래 키 수정
    api_in  = api_resp.get("total_input_tokens", 0)   # 키 이름 미명시
    api_out = api_resp.get("total_output_tokens", 0)
    for label, a, b in [("input", jsonl_total_in, api_in),
                        ("output", jsonl_total_out, api_out)]:
        if b == 0:
            continue
        delta = abs(a - b) / b
        if delta > tolerance:
            diffs.append(f"{label}: JSONL={a:,} API={b:,} (Δ={delta*100:.1f}%)")
    return diffs
```

차이가 지속적으로 5% 이상이면: (i) JSONL 기록 누락, (ii) API 집계 지연,
(iii) cache/tier 가격 적용 오류 중 하나.

---

## 7. 대시보드 — D의 주간 리포트

D 에이전트가 매주 월요일 09:00에 호출하는 리포트 양식. `c_token_accounting.py`의
Markdown 출력을 기본으로 하고, D가 **서사(narrative)** 를 덧붙인다.

### 7.1 샘플 출력 (`tokens-2026-04-19.md`)

```markdown
# 토큰 회계 리포트 — 2026-04-13 ~ 2026-04-19

- 기간: 7일
- 총 턴 수: 4,127
- 캐시 히트율: 68.3 %
- 총 비용(추정): $42.17

## 모델별 총계
| 모델              | 턴    | input     | output    | cache_w   | cache_r    | 비용(USD) |
|---|---:|---:|---:|---:|---:|---:|
| claude-opus-4-7   |   214 |   186,440 |   428,910 |   512,300 |  1,204,800 | $35.28 |
| claude-sonnet-4-5 | 3,018 | 1,224,010 | 2,118,750 | 1,880,400 |  8,940,120 |  $5.98 |
| claude-haiku-4    |   895 |   412,200 |   318,040 |   290,100 |  1,610,500 |  $0.91 |

## 일자 × 에이전트 (output tokens)
| 일자       | A       | B      | C      | D      | J       |
|---|---:|---:|---:|---:|---:|
| 2026-04-13 | 182,430 | 41,200 | 18,400 |  8,120 | 102,440 |
| 2026-04-14 | 201,880 | 38,600 | 22,190 |  9,010 | 114,320 |
| 2026-04-15 | 198,200 | 44,100 | 19,880 | 12,400 |  98,770 |
| 2026-04-16 | 220,110 | 51,300 | 24,200 | 10,500 | 128,440 |
| 2026-04-17 | 188,440 | 39,200 | 20,100 |  9,880 | 106,100 |
| 2026-04-18 |  ·      |  ·     |  ·     |  ·     |    2,100 |
| 2026-04-19 | 412,880 | 42,100 | 21,400 | 11,800 | 118,900 |

## Stop reason 분포
- `end_turn`: 3,842
- `tool_use`: 244
- `max_tokens`: 38
- `refusal`: 3
```

### 7.2 D의 서사 오버레이 (예시)

> **이번 주 하이라이트**
> - **2026-04-19 A 급증**: output 412k (7일 평균의 2.1배, z=2.3σ). 범인은
>   오후 3시경 실행된 `refactor_auth_module` 태스크 — Opus가 1시간 걸쳐
>   단일 파일 1,200 줄 재작성. 정상 범위이나 다음엔 sonnet으로 시작 권장.
> - **캐시 히트율 68% 유지**: 시스템 프롬프트 캐싱이 제대로 동작. 지난주
>   54% 대비 개선. D의 주간 리포트 템플릿 캐싱이 주효.
> - **2026-04-18 공백**: 전사 점검 — 이날 모든 에이전트 offline. 예정된
>   WSL 커널 업그레이드로 인한 다운타임, 이상 없음.

### 7.3 ASCII sparkline

외부 차트 라이브러리 없이 Markdown에 박을 수 있는 트릭:

```python
def sparkline(values: list[int], width: int = 8) -> str:
    bars = "▁▂▃▄▅▆▇█"
    if not values:
        return ""
    mn, mx = min(values), max(values)
    if mx == mn:
        return bars[0] * len(values)
    return "".join(bars[int((v - mn) / (mx - mn) * (len(bars) - 1))] for v in values)

# 사용 예:
# A: ▅▆▆▇▅▁█  (182k → 412k 스파이크 시각화)
```

`plotly.js` HTML 리포트가 필요하면 D가 별도 파일로 생성. 기본 출력은
Markdown 단일 파일 — 터미널에서도 읽힘.

---

## 8. 실시간 알림

### 8.1 Pro/Max 일일 메시지 한도 근접

- Pro: **미명시** — 공식 https://support.anthropic.com/ 에서 현재 한도 확인
- Max 5x: 대략 5배 (정확 숫자 변동, docs 확인)
- API 요금제에는 "메시지 수" 개념 없음 (토큰 기준)

```python
DAILY_MSG_LIMIT = 45   # Pro 기준 추정치 — 실제 값은 공식 docs 확인
msgs_today = agg["total_turns"]
if msgs_today > DAILY_MSG_LIMIT * 0.85:
    alert(f"일일 메시지 85% 도달: {msgs_today}/{DAILY_MSG_LIMIT}")
```

### 8.2 월 예산 임계치 (50/75/90%)

```python
MONTHLY_BUDGET_USD = 200.0
# month_to_date_cost 는 누적 리포트에서 산출
if mtd >= MONTHLY_BUDGET_USD * 0.90:
    slack_dm(W, f":bangbang: 월 예산 90% 도달 ${mtd:.2f}/${MONTHLY_BUDGET_USD}")
elif mtd >= MONTHLY_BUDGET_USD * 0.75:
    slack_dm(W, f":warning: 월 예산 75% 도달 ${mtd:.2f}")
elif mtd >= MONTHLY_BUDGET_USD * 0.50:
    slack_dm(W, f":information_source: 월 예산 50% 도달 ${mtd:.2f}")
```

단계별 알림은 **중복 발송 방지**를 위해 lock 파일 필요:
`~/.openclaw/state/budget-alerts/2026-04.lock` 에 이미 발송한 임계치 기록.

### 8.3 특정 에이전트 토큰 급증 (리얼타임)

5분마다 크론으로 `c_token_accounting.py --days 1` 실행 후, 직전 결과와
비교해 10분 창에서 이미 7일 평균의 일평균을 넘으면 즉시 알림.

```cron
*/5 * * * * /usr/bin/python3 /home/nini/.openclaw/bin/c_live_watch.py
```

---

## 9. 로컬 LLM (Ollama) 사용량 집계

Ollama는 기본 응답에 토큰 카운트를 **포함하지 않는다**. 다만 `/api/chat`
엔드포인트는 `prompt_eval_count`, `eval_count` 필드를 반환 — 각각 input,
output 토큰 수.

### 9.1 `/api/chat` 응답 활용

```python
# POST http://localhost:11434/api/chat 응답 마지막 이벤트
# {"done":true,"prompt_eval_count":128,"eval_count":640,...}
```

세션 브로커가 Ollama 호출 결과도 JSONL에 기록할 때 이 필드를 표준 shape으로
변환:

```python
def ollama_usage(resp: dict) -> dict:
    return {
        "input_tokens":  resp.get("prompt_eval_count", 0),
        "output_tokens": resp.get("eval_count", 0),
        "cache_creation_input_tokens": 0,
        "cache_read_input_tokens": 0,
        "service_tier": "local",
    }
```

### 9.2 `ollama show` + tokenizer 방식 (fallback)

`prompt_eval_count`가 없는 구버전 클라이언트/커스텀 wrapper인 경우:

```bash
ollama show --modelfile llama3.1:8b       # 모델이 쓰는 tokenizer 식별
```

대부분 Llama/Mistral 계열은 `tiktoken`의 `cl100k_base`와 완전히 호환되지
**않는다**. 정확한 카운트가 필요하면 Hugging Face `transformers`의 해당 모델
tokenizer를 쓰거나, Ollama의 `/api/tokenize` (있다면) 사용. 근사치면 `tiktoken`
cl100k_base의 ±10% 오차 허용.

가격은 0 (로컬) — 대신 **GPU 시간·전력**으로 별도 회계.

---

## 10. 데이터 보존·프라이버시

### 10.1 retention 정책

| 데이터               | 보존 기간 | 위치                               | 정리 주기 |
|----------------------|-----------|------------------------------------|-----------|
| 세션 JSONL 원본      | 30일      | `~/.openclaw/agents/*/sessions/`   | 매일 03:00 |
| 집계 Markdown 리포트 | 무기한    | `~/.openclaw/shared/reports/`      | 수동      |
| SQLite `messages.db` | 90일      | `~/.openclaw/store/`               | 주간 VACUUM |
| Slack 알림 로그      | 14일      | `~/.openclaw/state/alerts.log`     | logrotate |

### 10.2 redaction 전 점검

주간 리포트가 Slack에 올라가기 전 **자동 redaction** 필수:

```python
import re
REDACT_PATTERNS = [
    (re.compile(r"sk-[A-Za-z0-9_-]{20,}"), "sk-***REDACTED***"),
    (re.compile(r"Bearer\s+[A-Za-z0-9_.-]+"), "Bearer ***REDACTED***"),
    (re.compile(r"[\w._%+-]+@[\w.-]+\.[A-Za-z]{2,}"), "***@***"),
]

def redact(text: str) -> str:
    for pat, repl in REDACT_PATTERNS:
        text = pat.sub(repl, text)
    return text
```

리포트 본문은 집계 숫자만 담으므로 redaction 대상은 드물지만, 에이전트
이름이 프로젝트명을 드러낼 경우 **alias 매핑** 고려.

### 10.3 Anthropic 측 retention

Anthropic은 API 입력/출력을 기본 **30일** 보관 (ZDR 계약 시 0일). 과거 세션
재생산이 필요하면 로컬 JSONL이 유일한 원천. 따라서 `~/.openclaw/agents` 백업은
주 1회 암호화하여 별도 저장소로.

---

## 11. 함정 모음

### 11.1 JSONL 동시 쓰기 — 중간 레코드 불완전

세션이 진행 중일 때 파싱 스크립트를 돌리면 마지막 줄이 **잘린 JSON**일 수
있다. 위 `iter_usage_rows`는 `JSONDecodeError`를 조용히 건너뛰지만, 이는
"잘린 줄은 다음 실행에서 잡힌다"는 전제. 만약 세션이 **비정상 종료**하면
그 줄은 영구 손실.

대응:
- write 쪽에서 `fsync` 호출 (에이전트 측 구현)
- read 쪽에서 `inotify`로 "쓰기 끝난 파일"만 처리

### 11.2 `cache_creation` 중복 집계

`cache_creation_input_tokens`는 캐시에 **기록한 시점 단 한 번만** 청구된다.
이후 같은 캐시를 재사용하는 턴들은 `cache_read_input_tokens`로만 계상.
따라서:

- `cache_creation`은 **누적** 합산 OK (각 턴마다 다른 새 캐시)
- 단, 비용 계산 시 **`cache_creation` × 1.25배**, **`cache_read` × 0.1배**를
  분명히 분리. 섞어서 `input` 단가로 합치면 과대·과소 계상.

### 11.3 tool_use 턴 overhead

assistant가 tool_use만 내보낸 턴은 `output_tokens`가 매우 작지만 (수십~수백)
**tool 결과를 다음 턴 input으로 다시 받는다**. 즉 도구 호출 1회당 최소
2턴. 도구 체인 10단계면 20턴이 쌓이고, 시스템 프롬프트·대화 history가
20번 재전송된다 (캐시가 없다면). 에이전트별 `turns`만 보면 "응답은 짧은데
왜 이렇게 비싸지?"가 설명된다.

### 11.4 thinking token은 별도 집계 불가 (기본)

`output_tokens`는 thinking 포함. thinking ON/OFF 비교 실험을 하려면
별도 플래그로 태스크를 분리하고, 태스크 ID 기준으로 집계.

### 11.5 모델 이름 suffix

`claude-opus-4-7-20260115` 처럼 날짜 suffix가 붙은 full ID와
`claude-opus-4-7` alias가 혼재. 가격 테이블 조회 시 prefix 매칭 필수 (위
`_norm_model` 참조). 새 모델이 추가되면 `PRICE` dict도 동시 갱신.

### 11.6 service_tier `priority` 가격 배수

정확한 배수는 **미명시** — https://www.anthropic.com/pricing 에서 확인.
스크립트의 `TIER_MULT`는 placeholder이므로 실사용 전 검증.

### 11.7 Usage API 지연

Anthropic Usage API는 **거의 실시간이 아니다**. 5~60분 지연 흔함. 이상 탐지
파이프라인은 반드시 **로컬 JSONL** 기준으로 돌리고, Usage API는 과금 대조용.
반대로 돌리면 이상 감지가 1시간 뒤 오는 셈.

### 11.8 시간대

세션 JSONL의 timestamp는 ISO8601 + Z (UTC). 하지만 리포트는 한국 시간(KST)
기준이 자연스러움. 집계 시 UTC로 처리하다가 **렌더링 시점에만 KST로 변환**
— 중간에 섞으면 자정 근처 레코드가 다른 날짜로 튄다.

```python
def to_kst_date(utc_iso: str) -> date:
    dt = datetime.fromisoformat(utc_iso.replace("Z", "+00:00"))
    return dt.astimezone(timezone(timedelta(hours=9))).date()
```

### 11.9 에이전트 rename

`~/.openclaw/agents/A` → `A_research` 로 rename하면 과거 데이터 연속성
깨짐. 리포트 생성기는 **alias 맵**을 두고 `A == A_research`로 합치는 후처리
단계를 권장. alias는 `~/.openclaw/config/agent_aliases.json`에 두고
`c_token_accounting.py`가 로드.

### 11.10 Ollama `eval_count` 신뢰도

Ollama의 `eval_count`는 **KV 캐시 hit된 프롬프트 토큰은 포함되지 않을 수
있다** (버전별 차이). 버전 업그레이드 후 갑자기 집계가 20% 줄어들면 이 변경
때문일 수 있음. Ollama 릴리스 노트 확인 필수.

---

## 부록: 크론 스케줄

```cron
# ~/.openclaw/cron/cost-accounting
*/5  * * * *  /usr/bin/python3 /home/nini/.openclaw/bin/c_live_watch.py
0    9 * * 1  /usr/bin/python3 /home/nini/.openclaw/bin/c_token_accounting.py --days 7
30   9 * * 1  /usr/bin/python3 /home/nini/.openclaw/bin/c_weekly_slack.py
0    3 * * *  /usr/bin/python3 /home/nini/.openclaw/bin/c_jsonl_retention.py --keep-days 30
0    2 1 * *  /usr/bin/python3 /home/nini/.openclaw/bin/c_monthly_reconcile.py   # Usage API 대조
```

## 부록: 환경변수 체크리스트

```bash
export ANTHROPIC_API_KEY=sk-ant-api03-...         # 세션용 (일반)
export ANTHROPIC_ADMIN_KEY=sk-ant-admin-...       # Usage API용 (관리자)
export SLACK_WEBHOOK_URL=https://hooks.slack.com/... # 알림용
export OPENCLAW_MONTHLY_BUDGET_USD=200
export OPENCLAW_OPUS_DAILY_CAP_USD=20
```

## 부록: 관련 문서

- `13_cost_model.md` — 월 단위 시뮬레이션·예측 (본 문서의 짝)
- `ARCHITECTURE.md §6` — 토큰 추이 차트 UI 요구사항
- `08_session_jsonl.md` — JSONL record shape 세부
- `messages_db_schema.md` — SQLite 스키마 (별도)
