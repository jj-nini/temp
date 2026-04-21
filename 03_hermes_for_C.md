# 03. Hermes Agent — C 에이전트에 쓸지 말지 판단 자료

> 목적: ARCHITECTURE §2.C "OpenClaw 바깥에 독립 프로세스 — Hermes 또는 Python 데몬"을 결정하기 위한 근거 자료.
> 결론(한 줄): **Day 1은 순수 Python 데몬으로 시작, Hermes는 cron·다채널 알림·모델 스위치 레이어로 얇게 흡수.**

---

## 1. Hermes가 대체 뭐냐

**1줄 정의**: Nous Research가 만든 **독립 프로세스로 상주하는 멀티-LLM 에이전트 런타임**. CLI + messaging gateway + cron + skills + MCP 클라이언트를 한 Python 앱에 묶어둔 것.

### 5줄 요약
1. `pip install hermes-agent` → `hermes` 명령으로 기동. Python 3.11+, Linux/macOS/WSL2. VPS·노트북 어디서든.
2. 두 상주 모드: 대화형 TUI(`hermes`)와 메신저 게이트웨이(`hermes gateway start` — Telegram/Discord/Slack/WhatsApp/Signal).
3. 모델 비종속: OpenRouter·OpenAI·Anthropic·Gemini·Ollama·z.ai·Kimi·Qwen 등 `hermes model`로 스위치.
4. 내장 cron 스케줄러, webhook subscription, skill 시스템, batch runner, subagent delegation, MCP 클라이언트 탑재.
5. **OpenClaw와 별개 런타임**. `hermes claw migrate`로 OpenClaw 데이터(SOUL.md, skills, AGENTS.md 등)를 흡수해 `~/.hermes/`로 가져옴. 대체재로 포지셔닝됨.

---

## 2. C의 7개 역할별 적합성

| # | C 역할 | Hermes | 근거 |
|---|---|---|---|
| 1 | 모델 강등 (Sonnet→Haiku→로컬→스크립트) | ○ | `hermes model`로 코드 수정 없이 스위치. 루틴별 `--model` 지정. Ollama·OpenRouter 내장. |
| 2 | 컨텍스트 압축 (md→요약→RAG→하드코딩) | △ | 자기 세션 압축(`/compress`, Honcho 연동)은 강함. **다른 에이전트의 knowledge를 벡터화해 OpenClaw 파일에 심기**는 명시 없음 — 스크립트 직접 구현. |
| 3 | 스킬화 (반복 패턴 → Lobster 워크플로) | △ | Hermes skill 시스템(`~/.hermes/skills/`, agentskills.io 표준)은 탄탄. 단 **Lobster는 OpenClaw 내장** 엔진이라 Hermes skill↔Lobster 변환은 확인 불가. 파일 쓰기로 수동 브리지 가능. |
| 4 | 배치 최적화 | ○ | `batch_runner.py`, subagent delegation, `--script`로 파이썬 전처리 주입 — 토큰 절약 패턴 그대로. |
| 5 | OpenClaw 게이트웨이 헬스체크 + config git rollback | △ | Hermes는 자기 자신 상태만 본다(`hermes doctor`, `hermes status`). OpenClaw 감시 전용 훅은 **없음** — cron + `pgrep`/`curl` 스크립트를 직접 꽂아야 함. git rollback도 수동 구현. |
| 6 | B 이상 징후 감지 → 사람 직통 경보 | ○ | cron + `--deliver telegram/slack/sms/email` + `[SILENT]` 패턴(이상 없으면 알림 안 감). **가장 성숙한 부분.** |
| 7 | 산출물을 OpenClaw 파일에 심기 | ○ | `tools/file_tools.py`(read/write/patch), `tools/terminal_tool.py`. 같은 파일시스템 공유하므로 ARCHITECTURE §4 파일 기반 통신과 궁합 좋음. |

○ 직접 지원 · △ 부분(스크립트 필요) · ✗ 미지원

---

## 3. Hermes vs 순수 Python 데몬

### Hermes 장점
- **cron + 다채널 delivery 즉시**: Slack/Telegram/SMS + cron + 웹훅 HMAC을 CLI 한 줄로. 직접 짜면 며칠.
- **멀티 프로바이더 스위치 공짜**: 모델 강등 실험에 최적.
- **MCP 클라이언트 내장**: OpenClaw MCP 서버 있으면 소비 가능.
- **세션/메모리/스킬 영속화 공짜**: SQLite FTS5, Honcho peer memory.
- **검증됨**: v0.10.0대, 테스트 3,000+.

### Hermes 단점
- **무거움**: 레포 대형(TUI/Node 의존, uv/Python 3.11). C의 코어 로직("토큰 로그 파싱 → 강등 제안 md")에 비해 오버킬.
- **대화형 중심**: 사람이 같이 앉는 TUI가 1급 시민. "사람 없이 조용히 도는 감시자"로 쓰려면 `[SILENT]` 루틴을 돌려야 하고, 문서가 그쪽에 덜 집중됨.
- **인프라 감시는 네이티브 아님**: OpenClaw 게이트웨이 health polling·git rollback은 스크립트 직접 짜야 함 — Python 데몬과 차이 없음.
- **업스트림 의존**: 스키마/API가 바뀌면 C도 영향.
- **프레임워크 중복 리스크**: Hermes는 "OpenClaw 대체재"로 포지셔닝됨. C를 Hermes로 두면 **두 프레임워크를 동시 운영** — 학습비용·버전 드리프트.
- **"인프라 수리자가 인프라에 의존"**: ARCHITECTURE §2.C의 원칙은 "OpenClaw가 죽어도 C가 살아 복구". Hermes 자체 버그/업데이트가 C를 마비시킬 수 있음. 순수 Python은 내구성 더 높음.

### 순수 Python 데몬 장점/단점
- **장점**: 100% 통제, stdlib + 최소 의존성, 디버깅 투명. systemd/cron + 스크립트로 C 코어 역할 1·4·7은 300줄 내 가능.
- **단점**: LLM 호출·다채널 알림·webhook 인증·스케줄러 전부 직접.

---

## 4. 판단 권고

> **부분만 써라 — Day 1은 순수 Python 데몬, Hermes는 Day N에 "C의 알림·cron·모델 스위치 레이어"로만 흡수.**

1. **C의 본질적 가치**(토큰 로그 분석, 강등 제안 생성, OpenClaw 파일 패치, git 백업)는 Hermes가 대신 해주지 않는다. Day 1에 Hermes 얹으면 러닝커브만 사고 본질엔 도움 안 됨.
2. **Hermes의 명확한 승리 구간**은 cron 스케줄 + 다채널 delivery + 모델 스위치 + `--script` 주입 네 가지뿐. 이게 필요해지는 시점(로컬 LLM 셋업·주간 리포트 자동화)에 **C의 Python 스크립트를 `hermes cron --script`로 감싸기만** 하면 됨 — 전면 교체가 아닌 얇은 래퍼.
3. C를 Hermes로 통째로 구현하면 OpenClaw + Hermes 두 프레임워크의 **업스트림 리스크를 동시에 부담**. ARCHITECTURE §2.C "왜 바깥에 있는가" 원칙상 Hermes는 **"C를 감시하는 더 바깥의 감시자"** 로 장기 포지셔닝하는 게 맞다.

### 구체 액션
- **Day 1**: Python 데몬 (`c_daemon.py` + systemd user unit). 기능: 토큰 로그 tail → Sonnet 호출로 강등 제안 md 생성 → `shared/c-activity.md`에 append.
- **Day 3**: 같은 데몬에 git commit/rollback, `shared/requests-to-c.md` watcher 추가.
- **Day N (알림 필요 시점)**: Hermes 설치 → 알림과 cron만 Hermes로 이관. 코어 스크립트는 그대로 `hermes cron --script c_daemon.py` 로 실행.
- **Day N+M (장기)**: Hermes를 "C를 감시하는 감시자"로 올리는 옵션 검토.

---

## 5. 확인 불가 항목
- `hermes-agent.nousresearch.com/docs/` 호스팅 가이드 전문 (cron 문법, config 전체 옵션, memory best practices) — fetch 차단
- OpenClaw health endpoint polling용 공식 프리셋 존재 여부
- 실시간 파일 watch (inotify/fsevents) 네이티브 기능 — 미언급. cron polling으로 우회
- Hermes skill → OpenClaw Lobster 자동 변환
- Hermes 자체의 crash recovery / systemd 공식 통합 문서

---

## 출처
- `https://github.com/NousResearch/hermes-agent` (README, AGENTS.md, `hermes-already-has-routines.md`, `.env.example`)
- `docs/acp-setup.md`, `docs/migration/openclaw.md`, `docs/honcho-integration-spec.md`
- `docs/plans/2026-04-01-ink-gateway-tui-migration-plan.md`
- 레포 디렉토리 인벤토리 (`cron/`, `gateway/`, `hermes_cli/`, `tools/`)
