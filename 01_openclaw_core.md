# 01. OpenClaw Core — B/A 에이전트 구축 최소 지식

> 목적: ARCHITECTURE.md의 B(팀장)와 A(도메인 실무)를 OpenClaw로 돌리기 위한 최소 지식. 10분 목표.
> 출처: `openclaw_multiagent_webinar.md`(로컬) + `github.com/openclaw/docs` 11개 문서.

---

## ⚠️ 먼저: 용어 혼란 주의

**웨비나의 "ACP"와 공식 docs의 "ACP"는 다르다.** 헷갈리면 바인딩을 잘못 걸어서 전체가 Codex로 넘어간다.

| 용어 | 웨비나(코난쌤) | 공식 docs |
|---|---|---|
| ACP | 에이전트끼리 통신하는 프로토콜 통칭 | **Agent Client Protocol** — 외부 코딩 하네스(Codex/Claude Code/Gemini CLI)용 표준 |
| `sessions_spawn` | "소환" 일반 | 기본은 **`runtime: "subagent"`**(내부), `runtime: "acp"`일 때만 외부 하네스 |
| 바인딩 | 봇을 한 에이전트에 영구 붙이기 | (1) **라우팅 바인딩**(채널↔에이전트), (2) **ACP 바인딩**(대화를 외부 하네스에 고정) |

**결론**: ARCHITECTURE §4의 "파일 기반 통신"은 공식 ACP가 아니다. **`sessions_spawn`(내부 런타임) + 공유 파일시스템 + announce step** 조합으로 구현한다. 공식 ACP 바인딩은 **쓰지 마라** (OpenClaw 툴 접근이 막힘).

---

## 1. 독립 에이전트 만드는 법

### 명령어
```bash
openclaw agents add <name> [--workspace <dir>] [--bind <channel[:accountId]>] [--non-interactive]
```
- `main`은 예약어(재사용 불가)
- 삭제: `openclaw agents delete <id>` — 워크스페이스는 휴지통으로(하드 삭제 X)

### 상태가 3곳에 쪼개져 있음
- 워크스페이스(페르소나·메모리): `~/.openclaw/workspace-<id>/` (최근엔 `workspaces/workspace-<name>/`)
- `agentDir`(auth/모델/설정): `~/.openclaw/agents/<id>/agent/`
- 세션 스토어: `~/.openclaw/agents/<id>/sessions/`
- ⚠️ **`agentDir`를 에이전트끼리 공유 금지** — auth/session 충돌

### 워크스페이스 파일별 역할
| 파일 | 역할 |
|---|---|
| `SOUL.md` | 페르소나/톤/경계. 5~10줄. high-priority layer. |
| `AGENTS.md` | 운영 규칙/메모리 사용/레드라인. 세션 시작마다 주입 |
| `USER.md` | 사용자가 누구고 어떻게 부를지 |
| `IDENTITY.md` | 이름/이모지/아바타 (`set-identity --from-identity`) |
| `TOOLS.md` | 환경별 로컬 노트(카메라 이름 등). **도구 활성화 제어 아님** |
| `BOOTSTRAP.md` | 최초 1회 의식. 완료 후 자동 삭제 |
| `HEARTBEAT.md` | 주기 체크리스트. 짧게 (토큰 낭비) |
| `BOOT.md` | 게이트웨이 재시작 시 스타트업 체크리스트 |
| `memory/YYYY-MM-DD.md` | 일일 로그 |
| `MEMORY.md` | 큐레이션된 장기 기억. **메인 세션에만 로드** (그룹챗 유출 방지) |

### 세션 키 형태
`agent:<agentId>:<kind>:<id>` — 예: `agent:a1:main`, `agent:a1:subagent:<uuid>`

### 세션 운영
- **Daily reset**: 기본 로컬 4:00 AM. `/new`, `/reset` 수동
- **DM scope (⚠️ 필수)**: `session.dmScope: "per-channel-peer"` — 안 걸면 다른 사람 DM이 보임
- **트랜스크립트**: JSONL. `sessions_history` 툴은 **redacted view**만. 원본 필요하면 디스크 직접 읽기

---

## 2. 서브 에이전트 vs 독립 에이전트

| 항목 | 독립 (정직원) | 서브 (알바) |
|---|---|---|
| 워크스페이스 | O | X (부모 cwd 상속) |
| auth 분리 | O | 부모 + 자기 것 merge |
| **SOUL.md 주입** | O | **❌ 주입 안 됨** |
| 세션 영구 보존 | O | auto-archive 60분 후 |
| 채널 바인딩 | O | N/A |
| 호출 | 채널 메시지 또는 `sessions_spawn agentId:<id>` | `sessions_spawn` 툴 |

### ⚠️ 핵심 경고
**서브 에이전트는 `AGENTS.md + TOOLS.md`만 주입되고 `SOUL.md`는 안 들어간다.** 페르소나 일관성이 필요한 일(A1의 "아빠 육아 전문가" 톤 유지)에는 **반드시 독립 에이전트를 쓴다.**

### 매핑
- **A1/A2/A3/A4 (도메인 전문가)** = 독립 에이전트. 메모리·톤 축적 필요
- **일회성 병렬/리뷰/파편 작업** = 서브 에이전트. B 또는 A 내부에서 `sessions_spawn`으로

---

## 3. `sessions_spawn`, 타임아웃, 동시성

### 툴 시그니처 (요약)
```
task(필수), label?, agentId?, model?, thinking?,
runTimeoutSeconds? (0=무제한),
thread?, mode? (run|session),
cleanup? (delete|keep),
sandbox? (inherit|require),
runtime? (subagent|acp, default subagent)
```
**항상 즉시 반환** (`accepted/runId/childSessionKey`). **절대 블로킹 안 함.**

### B → A 호출 조건
`agents.list[].subagents.allowAgents`에 `"a1"`이 포함돼야 함. 기본값은 요청자 자신만. B 설정에 `subagents.allowAgents: ["a1","a2","a3","a4"]` 명시 필요.

### 타임아웃 — 두 값이 다른 뜻
- `acp.runtime.ttlMinutes` (기본 120) — **ACP(외부 하네스) 세션 idle 타임아웃**. 웨비나에서 "설정하라"던 건 이것
- 서브 에이전트에는 `ttlMinutes` 없음. 대신:
  - `agents.defaults.subagents.archiveAfterMinutes` (기본 60)
  - `runTimeoutSeconds` (per-call)

### 동시성 제어 (3단)
| 설정 | 기본값 | 의미 |
|---|---|---|
| `agents.defaults.subagents.maxConcurrent` | **8** | 전체 서브 에이전트 동시 실행 상한 |
| `agents.defaults.subagents.maxChildrenPerAgent` | **5** | 한 부모가 가질 수 있는 active 자식 수 |
| `agents.defaults.subagents.maxSpawnDepth` | **1** (최대 5) | 중첩 깊이. 2면 B → A(orchestrator) → A의 worker. Depth 2는 leaf |
| `acp.maxConcurrentSessions` | **8** | ACP 세션 상한 (서브와 별개) |

### 제어 명령
- `/subagents list | info | log | send | steer | kill | spawn`
- `/stop` — 현재 세션 + 모든 자식 캐스케이드 종료
- 툴: `subagents` action="list|steer|kill", `sessions_send`(메시지), `sessions_yield`(자식 완료 대기)

### ARCHITECTURE 매핑
| B가 원하는 것 | OpenClaw 구현 |
|---|---|
| B → A 과제 지시 | `sessions_spawn({agentId:"a1", task:"..."})` + `shared/tasks/a1-today.md` 참조 지시 |
| A → B 결과 알림 | announce step이 B 채널에 자동 요약 post |
| 중간 지시 변경 | `/subagents steer <id> <msg>` |
| 강제 종료 | `/subagents kill <id>` |
| A1~A4 동시 실행 | `sessions_spawn` 4번 → `sessions_yield`로 대기 |
| A 내부에서 또 spawn | `maxSpawnDepth: 2` |

### ⚠️ 바인딩 주의
- **라우팅 바인딩**(`openclaw agents bind`) = 채널↔에이전트 — **쓴다**
- **ACP 바인딩**(`bindings[].type="acp"`) = 대화를 외부 하네스에 영구 고정 — **쓰지 마라**. OpenClaw 툴이 막힘

---

## 4. 파일 기반 비동기 통신 — 실제 구현

**핵심**: "ACP로 파일 통신"이 아니라, **`sessions_spawn` + 공유 파일시스템 + announce step** 3종 세트.

### 패턴 A: B → A 과제
1. B가 `shared/tasks/a1-today.md` 작성
2. B가 `sessions_spawn({agentId:"a1", task:"shared/tasks/a1-today.md 읽고 수행해서 shared/output/a1-<date>.md에 써"})`
3. A1이 workspace에서 파일 r/w (절대경로로 `~/.openclaw/shared/` 접근 — **샌드박스 꺼져 있을 때만**)
4. announce step이 B 채널에 "완료, 경로 참고" post
5. B가 읽고 리뷰

### 패턴 B: A → B 산출물
- 파일에 쓰고 announce는 경로만 알림. **데이터 토큰 0, 알림만 과금** — ARCHITECTURE §4 원칙과 일치

### 패턴 C: C ↔ B (C는 바깥)
- C는 OpenClaw 세션 없음 → `sessions_spawn`으로 못 부름
- C는 파일 watch(inotify/fswatch) + `shared/requests-to-c.md`, `shared/c-activity.md` 폴링·드롭
- B → C: 파일 쓰기 + Slack DM이 C 데몬 트리거
- C → A/B 워크스페이스: 파일 쓰기 + git commit. 게이트웨이 재시작은 `openclaw gateway restart`

### 패턴 D: 배치 병렬
- `sessions_spawn` 4번 → `sessions_yield`로 첫 완료 대기 → 순차 처리. `maxConcurrent: 8` 안에서

### ⚠️ 위험
- announce는 **best-effort** — 게이트웨이 재시작 시 유실. **중요한 건 파일에 먼저 쓰고 announce는 알림만**
- Workspace는 **하드 샌드박스 아님**. 절대경로는 host 어디든 접근 가능. 보안 필요하면 per-agent `sandbox.mode: "all"`
- `sessions_history`는 redacted. 원본은 `.jsonl` 직접
- 폴링 루프(`sessions_list` 반복) **docs가 명시적으로 금지**

---

## 5. Config / 권한 / 게이트웨이 — C의 감시 대상

### 기본
- `~/.openclaw/openclaw.json` (JSON5, 주석·trailing comma OK)
- **strict validation** — unknown key 하나면 게이트웨이 부팅 실패
- 부팅 실패 시: `openclaw doctor`, `logs`, `health`, `status`만 동작. `doctor --fix` 자동 수리 시도
- **핫리로드** — watcher가 감지해 자동 적용. 스키마 위반이면 적용 안 됨
- ⚠️ **C가 수정할 땐 반드시 git commit 먼저 → 실패 시 `git revert` + `openclaw gateway restart`**

### Per-agent 권한 분리 (C가 자주 수정)
```json5
agents: {
  list: [{
    id: "a1",
    workspace: "~/.openclaw/workspace-a1",
    model: "anthropic/claude-sonnet-4-6",         // ← 강등 시 수정
    tools: { allow: ["read","exec","message"], deny: ["write","browser"] },
    sandbox: { mode: "all", scope: "agent" },
    subagents: { allowAgents: ["a2"], maxConcurrent: 4, model: "anthropic/claude-haiku" }
  }]
}
```
- `tools`: **deny가 이김**. allow 지정 시 allow-only 모드
- `sandbox.mode: "all" + scope: "agent"` = 에이전트별 도커 격리

### 인증 파일 (⚠️ git 커밋 금지)
- OAuth/API key: `~/.openclaw/agents/<id>/agent/auth-profiles.json`
- 채널 자격증명: `~/.openclaw/credentials/`

### C의 감시 체크리스트
| 대상 | 명령/경로 |
|---|---|
| 게이트웨이 생사 | `openclaw health --json` → `.ok == true` |
| 채널 stale | `openclaw status --deep` |
| 세션 증가 | `openclaw sessions --all-agents --active 120 --json` |
| 토큰 급증 | `~/.openclaw/agents/<id>/sessions/*.jsonl`의 usage 블록 파싱 |
| config 변경 | `openclaw.json` → git commit (C 소유 repo) |
| 워크스페이스 변경 | 에이전트별 git repo |

---

## 6. 개수·비용 특성

### 수치
- **독립 에이전트 상한**: 문서상 **없음**. 웨비나 12명 운영. Telegram의 "20개" 제한은 Telegram 쪽 제약이지 OpenClaw 아님
- `agents.defaults.subagents.maxConcurrent` = 8
- `acp.maxConcurrentSessions` = 8
- `agents.defaults.maxConcurrent` = 4 (에이전트 단위)
- `maxSpawnDepth` = 1 기본 (최대 5). Depth 2 추천

### 토큰 사다리 (ARCHITECTURE §1) 구현 지점
- 모델 강등: `agents.list[].model` + `agents.list[].subagents.model`
- Thinking 강등: `agents.list[].subagents.thinking`
- 컨텍스트 압축: `/compact` + `agents.defaults.contextPruning.mode: "cache-ttl"` (Anthropic 기본 ON)
- 이미지 압축: `agents.defaults.imageMaxDimensionPx` (기본 1200, 내리면 토큰↓)
- 프롬프트 캐시: Anthropic OAuth profile이면 자동
- 세션 스토리지: `session.maintenance.mode: "enforce"` + `pruneAfter: "30d"` + `maxEntries: 500`

### Announce step도 LLM 호출
조용히 하려면 자식이 `"ANNOUNCE_SKIP"`, `"NO_REPLY"`, `"no_reply"` 정확한 토큰 출력

### 함정
- **nonInteractivePermissions 기본 "fail"**: ACP 세션은 TTY 없으므로 write/exec 권한 프롬프트 뜨면 **세션 크래시**. 자동화는 `plugins.entries.acpx.config.permissionMode: "approve-all"` + `nonInteractivePermissions: "deny"`
- **Cross-agent 메모리 공유**: 기본 분리. 팀 DNA 공유하려면 `agents.list[].memorySearch.qmd.extraCollections` 명시

---

## 7. B가 내일 할 것 — Day 1 액션 3가지

### 액션 1: A1 뼈대 만들기 (30분)
```bash
openclaw agents add a1 \
  --workspace ~/.openclaw/workspace-a1 \
  --model anthropic/claude-sonnet-4-6 \
  --non-interactive
```
그 다음:
- `SOUL.md` 10줄 이내 (ex: "육아상담 콘텐츠 전문가" 톤)
- `AGENTS.md` — 과제 파일 읽는 법, 산출물 경로, 레드라인 3줄
- `USER.md` — "매니저는 B" 1줄
- `~/.openclaw/shared/` 만들고 symlink로 각 workspace에 연결
- 검증: `openclaw agents list --bindings`로 a1 확인

### 액션 2: B의 서브 spawn 권한·한도 설정 (15분)
`~/.openclaw/openclaw.json`:
```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace-b",
      subagents: {
        maxConcurrent: 4,
        maxSpawnDepth: 2,
        maxChildrenPerAgent: 3,
        archiveAfterMinutes: 60,
        runTimeoutSeconds: 900
      }
    },
    list: [
      { id: "b", default: true, workspace: "~/.openclaw/workspace-b",
        subagents: { allowAgents: ["a1","c","d"] } },
      { id: "a1", workspace: "~/.openclaw/workspace-a1",
        subagents: { allowAgents: [] } }
    ]
  },
  session: {
    dmScope: "per-channel-peer",
    maintenance: { mode: "enforce", pruneAfter: "30d", maxEntries: 500 }
  }
}
```
**수정 전 git commit 필수.** `openclaw doctor`로 validation 통과 확인.
- 검증: B 세션에서 "A1 테스트" → B가 `sessions_spawn({agentId:"a1", task:"ping"})` → Slack 응답 확인

### 액션 3: C 바깥 감시 스크립트 Day 1 최소본 (45분)
```python
# ~/hermes-c/watch.py
import subprocess, json, time, pathlib
REQ = pathlib.Path("~/.openclaw/shared/requests-to-c.md").expanduser()
ACT = pathlib.Path("~/.openclaw/shared/c-activity.md").expanduser()
CFG = pathlib.Path("~/.openclaw/openclaw.json").expanduser()

def health():
    r = subprocess.run(["openclaw","health","--json","--timeout","8000"],
                       capture_output=True, text=True)
    return json.loads(r.stdout) if r.returncode==0 else {"ok": False}

while True:
    h = health()
    if not h.get("ok"):
        # Slack DM 직통
        # 자동 복구: config revert + restart
        subprocess.run(["git","-C",str(CFG.parent),"revert","--no-edit","HEAD"])
        subprocess.run(["openclaw","gateway","restart"])
    # 세션 모니터링
    subprocess.run(["openclaw","sessions","cleanup","--dry-run","--all-agents","--json"],
                   capture_output=True, text=True)
    time.sleep(300)
```
+ 1분 cron으로 `openclaw.json` 수정 감지 시 git commit (pre-reload safety net)

**이 3개 끝나면 "B와 A1이 Slack에서 과제 → 리뷰 → 피드백 한 사이클" 가능.**

---

## 8. 웨비나 ↔ docs 충돌·불명확

| # | 주제 | 웨비나 | docs | 판정 |
|---|---|---|---|---|
| 1 | ACP 범위 | 에이전트 간 통신 전반 | 외부 하네스용 | **docs 정확**. 웨비나는 구어체 |
| 2 | `maxConcurrentSessions` | 세션 수 상한 (모호) | **ACP 전용**. 서브는 `subagents.maxConcurrent` 별도 | **웨비나 오해**. 둘 다 설정 필요 |
| 3 | Send vs Spawn | Send는 "씹힘", Spawn 권장 | Send = 기존 세션 메시지, Spawn = 새 자식 세션 | **목적 다름** |
| 4 | 워크스페이스 경로 | `~/.openclaw/workspaces/workspace-<name>/` | 기본 `~/.openclaw/workspace` 또는 `-<profile>` | 둘 다 유효. `--workspace` 명시 추천 |
| 5 | 20개 상한 | "텔레그램 20개" | Telegram BotFather 제약 | OpenClaw 자체 상한 X |

### 불명확 (테스트 필요)
웨비나 "한 몸 바인딩"(A1)이 `bindings[].type="acp" + mode: "persistent"`와 정확히 같은 것인지, 그때 OpenClaw 툴 접근 불가 사이드이펙트가 동일한지.

---

## 9. `02_my_repos_reuse.md` 작성자를 위한 노트

1. **"ACP"를 언급할 땐 반드시 출처**. 웨비나식과 공식이 섞이면 사고
2. **`sessions_spawn`은 fire-and-forget**. 결과는 announce(best-effort) 또는 `sessions_yield`. 폴링 루프 금지 (docs 명시)
3. **서브 에이전트는 `SOUL.md` 주입 안 됨** — 경고 박스 필수
4. **게이트웨이 부팅 실패 = 전체 다운**. config 수정은 git commit → doctor → restart 순서
5. **토큰 사다리 구현 지점은 `subagents.model`** 딱 하나. 임베딩·스크립트 전환은 OpenClaw 밖

---

## 출처
- 로컬: `/home/nini/.claude/downloads/openclaw_multiagent_webinar.md`
- 공식 docs (핵심 8개):
  - `docs/cli/agents.md`
  - `docs/concepts/{agent-workspace,multi-agent,session,session-tool,agent,soul,delegate-architecture,session-pruning}.md`
  - `docs/tools/{subagents,acp-agents}.md`
  - `docs/gateway/{configuration,configuration-reference,health}.md`
  - `docs/reference/templates/{SOUL,AGENTS,TOOLS}.md`
