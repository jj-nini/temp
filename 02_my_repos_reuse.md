# 02. 내 레포에서 재활용할 자산

> 목적: `ohmyclaw`, `nanoclaw`, `claude-code-tips` 세 레포에서 ARCHITECTURE.md(B/A/C/D) 구축에 즉시 투입 가능한 자산만 추려냄.
> 결론(한 줄): **ohmyclaw = 에이전트 카드·라우팅 레이어, nanoclaw = 워크스페이스 격리·Slack 채널 레이어, claude-code-tips = 토큰/컨텍스트 졸업 스크립트.** 셋을 포개면 Day 1의 80%가 복붙으로 해결된다.

---

## 🏆 재활용 우선순위 TOP 10 (바로 쓸 수 있는 순서)

| # | 대상 | 어디에 쓰나 | 왜 1순위 |
|---|---|---|---|
| **1** | `ohmyclaw/agents/{planner,worker,reviewer,debugger,bridge}.md` 5개 카드 | **A 에이전트 SOUL.md + AGENTS.md 템플릿** | 이미 한국어 + YAML frontmatter(model/permissions/context_injection/triggers/output/guardrails). Day 1에 10분 복붙 |
| **2** | `ohmyclaw/agents/reviewer.md` 5관점 + GAP_DETECTED + `review_verdict_v1` | **B의 리뷰 루브릭** | 출력 스키마까지 확정됨. ARCHITECTURE §2.B "품질/효율 리뷰" 즉시 채택 |
| **3** | `claude-code-tips/skills/review-claudemd/SKILL.md` | **team_dna.md 자동 갱신 루프** | 최근 대화 JSONL → 서브에이전트 분석 → 4섹션 개선점 산출. "3일 반복 피드백 → DNA 승격" 구현체 |
| **4** | `claude-code-tips/GLOBAL-CLAUDE.md` | **team_dna.md 초기본** | 작성스타일/bash 관례/금지 패턴까지 완성된 팀 규범. YK 톤 → B 톤 치환만 |
| **5** | `claude-code-tips/scripts/{check-context.sh, half-clone-conversation.sh}` | **C의 컨텍스트 자동 압축 트리거** | 85% Stop hook + 후반만 남기는 JSONL 압축. §6 "knowledge 800줄 넘으면 자동 전환" 즉시 작동 |
| **6** | `claude-code-tips/skills/handoff/SKILL.md` | **coaching/{agent}/daily.md 포맷** | Goal/Progress/Worked/Didn't Work/Next Steps 5섹션이 코칭 기록 포맷으로 이상적 |
| **7** | `ohmyclaw/routing/{routing-rules,budget-profiles}.yaml` + `scripts/{select-model.sh,doctor.sh}` | **C의 모델 강등 매트릭스 + 예산 경보(80/95/100%) + 헬스체크** 세트 | C의 핵심 루프 #1 "모델 강등"과 Day 1 "게이트웨이 헬스체크" 동시 충족 |
| **8** | `ohmyclaw/orchestration/{message-protocol.md, pipelines.yaml}` + `examples/example-*.md` | **B↔A 메시지 envelope + 스크럼 사이클 + 출력 예시** | §4 "파일 기반 비동기 통신" YAML 페이로드 구조. `work_result_v1` 포맷 확정 |
| **9** | `nanoclaw/groups/{global,main}/CLAUDE.md` + 그룹 격리 구조 | **A 워크스페이스 디렉토리 레이아웃** | §7 디렉토리 구조와 동형. 채널별 포맷팅 가이드 포함 |
| **10** | `ohmyclaw/agents/bridge.md` + `scripts/bridge.sh` + `nanoclaw/container/skills/slack-formatting/SKILL.md` | **Slack 스레드 운용 + 포맷 규칙** | §4 Slack 운용(성공 배치/실패 즉시, 단계 전환) 즉시 작동 |

---

## 1. ohmyclaw — 에이전트 카드 & 라우팅·졸업 사다리 원형

B/A/C/D 역할과 1:1 매핑되는 **에이전트 카드 + 복잡도×카테고리 2D 라우팅 + 예산 프로파일 + pipeline.yaml + message envelope + HUD + doctor**가 한국어로 이미 완성되어 있음.

### 핵심 자산 테이블

| 경로 | 용도 | ARCHITECTURE 매핑 | 난이도 |
|---|---|---|---|
| `agents/planner.md` | YAML frontmatter + 역할정의 | A 에이전트 SOUL.md 통합 템플릿 | 복붙 |
| `agents/worker.md` | 실무자 + TDD + "Actually 루프/Let me just 금지" 폭주방지 | A SOUL.md + 셀프검열 규범 | 복붙 |
| `agents/reviewer.md` | 5관점 + `review_verdict_v1` + GAP_DETECTED | B의 리뷰 루브릭 전체 | 복붙 |
| `agents/bridge.md` | 상태추적 + 실시간 알림, `bridge-state.json` 스키마 | Slack 스레드 운용 템플릿 | 수정 |
| `agents/debugger.md` | 4단계 RCA | B의 셀프검열/장애 플레이북 | 복붙 |
| `orchestration/message-protocol.md` | YAML envelope + 9종 메시지타입 | B↔A↔C 파일 통신 뼈대 | 수정 |
| `orchestration/pipelines.yaml` | solo/parallel/full, HITL, fix_loop(최대 3회) | 스크럼 사이클 + 에스컬레이션 | 수정 |
| `routing/routing-rules.yaml` | 플랜별 복잡도×카테고리 2D 매트릭스 | **C의 모델 강등 루프 #1** | 수정 |
| `routing/budget-profiles.yaml` | 토큰 상한 + 80/95/100% 자동 강등 | C의 강등 임계값 | 복붙 |
| `routing/accounts.yaml` | 계정 풀 + round_robin/fan_out | rate limit 대응 | 참고만 |
| `scripts/select-model.sh` | 한국어/추론/복잡도 감지 → 모델 선택 JSON | C의 자동 강등 엔진 원본 | 수정 |
| `scripts/doctor.sh` | 10+ 항목 헬스체크 | C의 게이트웨이 헬스체크 Day1 | 수정 |
| `scripts/catalog-gen.sh` | `agents/*.md` → `CATALOG.md` 자동생성 | 에이전트 온보딩 자동화 | 수정 |
| `scripts/bridge.sh` | 사이클 reset/phase/상태 조회 | 스크럼 스크립트 졸업 | 수정 |
| `skills/ohmyclaw/SKILL.md` | `/ohmyclaw exec|plan|review|debug|team` + HUD | B의 슬래시커맨드 UX | 수정 |
| `skills/ohmyclaw/prompts/critic.md` | `[OKAY/REJECT]` + file:line 증거 필수 | B의 계획 검토 체크리스트 | 복붙 |
| `skills/ohmyclaw/prompts/verifier.md` | PASS/FAIL/PARTIAL + Evidence/Gaps/Risks | D의 증거 기반 검증 | 복붙 |
| `skills/ohmyclaw/prompts/team-{orchestrator,executor}.md` | 리더-워커 협업 프로토콜 | B↔A 협업 규범 | 복붙 |
| `skills/ohmyclaw/hud.sh` | 플랜/토큰/계정 대시보드 (compact 1줄) | D의 경량 대시보드 | 수정 |
| `examples/example-{plan,review,work-result}.md` | plan_v1/review_verdict_v1/work_result_v1 | shared/output/ 표준 학습셋 | 복붙 |
| `CATALOG.md` | 에이전트 목록 자동생성 결과 | 팀 구성원 인덱스 | 복붙 |

### 공백
team_dna.md 개념, coaching/{agent}/daily.md, 컨텍스트 주입 사다리(full→요약→RAG→하드코딩), C의 "OpenClaw 바깥 독립 프로세스" — ohmyclaw에 없음.

---

## 2. nanoclaw — 워크스페이스 격리·Slack 채널·스킬 분기

ohmyclaw가 "라우팅·오케스트레이션"이면 nanoclaw는 **인프라·격리·채널·스케줄러**. 각 그룹 = 독립 CLAUDE.md + 독립 마운트 구조가 ARCHITECTURE의 `workspace-a1/` 격리와 일치. "Skills = branches" 철학이 졸업 사다리와 동형.

### 핵심 자산 테이블

| 경로 | 용도 | ARCHITECTURE 매핑 | 난이도 |
|---|---|---|---|
| `groups/global/CLAUDE.md` | 채널별 포맷·태스크 스크립트·`<internal>` 태그·메모리 원칙 | **team_dna.md 직접 원형** | 복붙 |
| `groups/main/CLAUDE.md` | 메인(B 역할) 전용 — 관리자 권한·태스크 관리·크리덴셜 | B의 AGENTS.md | 수정 |
| `groups/{name}/CLAUDE.md` 패턴 | 그룹별 `conversations/`, `customers.md`, `preferences.md` 관례 | A의 knowledge/ + coaching/ 레이아웃 | 복붙 |
| `docs/SPEC.md` | 전체 아키텍처 + 채널 등록 + 메시지 흐름 + MCP | C의 외부 프로세스 설계 참고 | 참고만 |
| `docs/SECURITY.md` | 컨테이너 격리 + OneCLI Agent Vault | "에이전트는 API키 직접 보유 X" 원칙 | 참고만 |
| `docs/skills-as-branches.md` | **스킬을 feature 브랜치로 관리** (`/add-telegram` → merge) | **"스킬화" 졸업 프로세스** | 참고만 |
| `scripts/cleanup-sessions.sh` | 세션 JSONL·로그 retention 정리 (활성세션 제외) | **C의 컨텍스트 압축** 하드코딩 스크립트 | 수정 |
| `setup/{groups,mounts}.ts` + `config-examples/mount-allowlist.json` | 그룹 등록/마운트 허용리스트 | 새 A 온보딩 + 권한 관리 | 참고만 |
| `container/skills/status/SKILL.md` | `/status` — 세션/마운트/도구/태스크 스냅샷 | **B/D 일일보고서 스냅샷** 템플릿 | 복붙 |
| `container/skills/slack-formatting/SKILL.md` | Slack mrkdwn (`*bold*`, `<url\|text>`, no `##`) | **Slack 포스트 포맷 가이드** | 복붙 |
| `.claude/skills/claw/SKILL.md` | `claw` CLI — 컨테이너에 프롬프트 전송 | B가 Slack 밖에서 에이전트 소집 | 수정 |
| `.claude/skills/{setup,debug,customize}/SKILL.md` | 초기 설치·트러블슈팅·DNA 조정 | C 인프라 감시 + 복구 플레이북 | 수정/참고 |
| `.claude/skills/add-{ollama-tool,compact,telegram,slack,...}` 31개 | `/add-*` 레시피 모음 | **C의 스킬 브랜치 졸업** (Ollama 도입, 채널 추가) | 참고만 |
| `src/{index,group-queue,task-scheduler}.ts` | 단일 Node 오케스트레이터 + 그룹별 큐 | C(Python 데몬) 이벤트 루프 참고 | 참고만 |
| `container/Dockerfile` | 에이전트 런타임 컨테이너 | A 격리 실행환경 | 참고만 |

### ohmyclaw vs nanoclaw — 언제 뭘 쓰나
- **ohmyclaw** = 하네스 레이어. B/A/C/D 역할정의, 모델 강등 매트릭스, 리뷰 루브릭, 메시지 프로토콜은 여기서.
- **nanoclaw** = 런타임 레이어. 워크스페이스 격리, 그룹별 CLAUDE.md, Slack 연동, 스킬 브랜치 워크플로는 여기서.
- **둘은 보완** — ohmyclaw `agents/*.md` 카드를 nanoclaw `groups/{a1}/` 구조에 얹는 게 이상적.

---

## 3. claude-code-tips — 토큰·컨텍스트·코칭 루프의 실전 팁

**토큰 절약 스크립트, 컨텍스트 85% 훅, half-clone, HANDOFF.md, CLAUDE.md 리뷰 루프**가 C의 컨텍스트 압축 사다리와 B의 셀프검열 루프에 직결.

### 핵심 자산 테이블

| 경로 | 용도 | ARCHITECTURE 매핑 | 난이도 |
|---|---|---|---|
| `GLOBAL-CLAUDE.md` | 글로벌 규범 (작성스타일·컨테이너·bash 복잡도 금지·2>&1 금지·tmux) | **team_dna.md 초기본** | 복붙 |
| `CLAUDE.md` | 프로젝트별 규범 샘플 | B 워크스페이스 AGENTS.md | 수정 |
| `scripts/context-bar.sh` | 상태바 (모델/디렉토리/git/토큰%) | D의 경량 상태 + B 실시간 토큰 게이지 | 복붙 |
| `scripts/check-context.sh` | **Stop hook — 컨텍스트 85% 시 `/half-clone` 강제** | **C의 컨텍스트 자동 압축 트리거** | 복붙 |
| `scripts/half-clone-conversation.sh` | JSONL 대화 후반만 남긴 새 세션 | C의 md→요약본 졸업 스크립트 | 복붙 |
| `scripts/clone-conversation.sh` | 대화 전체 복제 | C의 A/B 테스트 브랜치 | 복붙 |
| `scripts/setup.sh` | settings.json 자동 설정 (권한·alias·상태줄) | 새 에이전트 초기화 템플릿 | 수정 |
| `scripts/generate-toc.js` | 마크다운 TOC 자동생성 | 일일보고서 TOC 졸업작업 | 복붙 |
| `skills/handoff/SKILL.md` | HANDOFF.md (Goal/Progress/Worked/Didn't Work/Next) | **coaching/daily.md 포맷** | 복붙 |
| `skills/{clone,half-clone}/SKILL.md` | 대화 복제 슬래시커맨드 | C 실험 / B 회고 | 복붙 |
| `skills/review-claudemd/SKILL.md` | **최근 15~20개 JSONL → Sonnet 분석 → global/local CLAUDE.md 개선점** (4섹션) | **team_dna.md 자동 갱신 루프** — 핵심 자산 | 복붙 |
| `skills/gha/SKILL.md` | gh CLI GHA 실패 분석 루브릭 | 장애 RCA 플레이북 | 참고만 |
| `.claude-plugin/{plugin,marketplace}.json` | 플러그인 패키징 | 팀 스킬 배포 인프라 | 참고만 |
| `README.md` Tip #5/#8/#25/#30/#33/#41 | 컨텍스트 압축·CLAUDE.md vs Skills·권한 감사·자동화의 자동화 | 졸업 사다리 사고법 근거 | 참고만 |

---

## 세 레포에서 못 가져오는 것 (직접 설계 필요)

- **C가 OpenClaw 바깥에서 도는 독립 프로세스** — nanoclaw가 가장 가깝지만 "감시자 분리" 개념은 없음
- **컨텍스트 주입 사다리의 벡터 RAG 단계** — Ollama 스킬만 있고 knowledge→vector_store 전환 규칙 없음
- **B의 "의도 번역 + 과제 기획" 고유 프롬프트** — planner가 비슷하지만 "내 아바타" 톤 아님
- **일일보고서 템플릿** (`shared/reports/YYYY-MM-DD.md`) — handoff·status 조각은 있으나 완성본 없음
- **C → B 직통 경보 라인** — bridge의 "브릿지 장애 알림"이 형태만 유사

---

## Day 1 복붙 체크리스트

1. `ohmyclaw/agents/*.md` 5개 → `workspace-b/agents/` 또는 `workspace-a{N}/SOUL.md`
2. `claude-code-tips/GLOBAL-CLAUDE.md` → `shared/team_dna.md` (톤 치환)
3. `claude-code-tips/skills/review-claudemd/` → `shared/skills/` (DNA 자동 갱신)
4. `claude-code-tips/scripts/{check-context,half-clone-conversation}.sh` → `scripts/c/`
5. `claude-code-tips/skills/handoff/` → `coaching/` 포맷 레퍼런스
6. `ohmyclaw/routing/{routing-rules,budget-profiles}.yaml` → `scripts/c/routing/` (모델명만 치환)
7. `ohmyclaw/scripts/{select-model,doctor}.sh` → `scripts/c/`
8. `ohmyclaw/orchestration/message-protocol.md` → `shared/protocol.md`
9. `nanoclaw/groups/global/CLAUDE.md` → 워크스페이스 구조 레퍼런스
10. `nanoclaw/container/skills/slack-formatting/` → Slack 포스트 규칙
