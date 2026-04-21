# Day 1 실행 체크리스트 — ARCHITECTURE B/A/C 가동까지

> 목적: `study/` 다른 문서에 흩어진 Day 1 액션을 한 곳에 모은 실행 순서. 이 문서만 보면서 한 사이클을 완료할 수 있어야 함.
> 전제: Linux/macOS/WSL2, Claude Code CLI 설치됨, Anthropic API 키(또는 Pro/Max OAuth), git 사용 가능.
> 소요 시간: 집중해서 하면 3-4시간. 중간에 도커 빌드/의존성 설치로 끊김 가능.

---

## 체크리스트 전체 개요 (10단계)

```
[ ] 1. 레포 준비 & OpenClaw 설치
[ ] 2. 글로벌 설정 (openclaw.json 초안 + git 백업)
[ ] 3. B 워크스페이스 생성
[ ] 4. A1 워크스페이스 생성 (육아상담 콘텐츠 전문가 예시)
[ ] 5. 서브에이전트 권한·한도 설정 + doctor 통과
[ ] 6. team_dna.md 초기본 작성 (claude-code-tips GLOBAL-CLAUDE.md 기반)
[ ] 7. Slack 또는 Telegram 채널 하나 연결
[ ] 8. B → A1 첫 sessions_spawn 테스트
[ ] 9. C Python 데몬 최소본 + systemd user unit
[ ] 10. 한 사이클 end-to-end 검증 (과제 → 수행 → 리뷰 → 코칭 로그)
```

---

## 1. 레포 준비 & OpenClaw 설치 (15분)

### 1.1 작업 디렉토리
```bash
mkdir -p ~/work/openclaw-config
cd ~/work/openclaw-config
git init
echo "*.jsonl" > .gitignore
echo "credentials/" >> .gitignore
echo "auth-profiles.json" >> .gitignore
```

### 1.2 OpenClaw 설치
(설치 명령은 공식 docs 기준 — 버전 변화 가능, `openclaw --version`으로 확인)
```bash
# 예시 (실제 명령은 docs 확인)
npm install -g openclaw   # 또는 pip/brew 방식 — 공식 문서 확인
openclaw --version
```

### 1.3 shared 디렉토리
```bash
mkdir -p ~/.openclaw/shared/{tasks,output,reports,coaching,skills}
```

---

## 2. 글로벌 설정 + git 백업 (20분)

### 2.1 `~/.openclaw/openclaw.json` 초안
```json5
{
  // 에이전트 기본값
  agents: {
    defaults: {
      model: "anthropic/claude-sonnet-4-6",
      maxConcurrent: 4,                        // 에이전트 단위 동시 실행
      subagents: {
        maxConcurrent: 4,                      // 서브에이전트 lane 상한
        maxSpawnDepth: 2,                      // B → A → A-worker 허용
        maxChildrenPerAgent: 3,
        archiveAfterMinutes: 60,
        runTimeoutSeconds: 900,                // 15분 자동 abort
        model: "anthropic/claude-sonnet-4-6"   // 서브에이전트 기본 (C가 Haiku로 강등 가능)
      },
      contextPruning: { mode: "cache-ttl" }    // Anthropic prompt caching 자동
    },
    list: []  // 아래 3/4단계에서 추가
  },

  // ACP (외부 코딩 하네스용) — Day 1엔 비워둠
  acp: {
    runtime: {
      ttlMinutes: 120,
      permissionMode: "default",
      nonInteractivePermissions: "fail",
      maxConcurrentSessions: 4
    }
  },

  // 세션 관리
  session: {
    dmScope: "per-channel-peer",               // ⚠️ 필수 — DM 혼선 방지
    reset: { idleMinutes: 180 },
    maintenance: {
      mode: "enforce",
      pruneAfter: "30d",
      maxEntries: 500
    }
  },

  // 게이트웨이 헬스
  gateway: {
    channelHealthCheckMinutes: 5,
    channelStaleEventThresholdMinutes: 30,
    channelMaxRestartsPerHour: 10
  },

  // 바인딩 — Day 1엔 비워둠 (7단계에서 추가)
  bindings: []
}
```

### 2.2 git 초기 커밋
```bash
cd ~/work/openclaw-config
ln -s ~/.openclaw/openclaw.json openclaw.json
git add openclaw.json
git commit -m "initial: openclaw config scaffold"
```

### 2.3 doctor 검증
```bash
openclaw doctor
# 에러 나오면 고치고 git commit 새로
```

---

## 3. B 워크스페이스 생성 (20분)

### 3.1 B 에이전트 추가
```bash
openclaw agents add b \
  --workspace ~/.openclaw/workspace-b \
  --model anthropic/claude-sonnet-4-6 \
  --non-interactive
```

### 3.2 B의 파일 작성 (5분)

`~/.openclaw/workspace-b/SOUL.md`:
```
# B — 팀장 (B의 아바타)

## 톤
짧게. 결론 먼저. 근거는 필요할 때만.
비속어 X. 친밀하되 존댓말.

## 판단 기준
1. 사용자(진짜 사람)의 시간을 최우선.
2. 비용·품질·속도 중 비용을 가장 민감하게.
3. 불확실하면 사용자에게 한 줄로 묻는다.

## 레드라인
- 외부로 메시지 보내기 전 무조건 확인받는다.
- API 키·자격증명을 문서·로그에 남기지 않는다.
- 확신 없는 내용은 "확인 필요" 표기.
```

`~/.openclaw/workspace-b/AGENTS.md`:
```
# B 운영 규칙

## 파일 통신 규약
- 과제 지시: `~/.openclaw/shared/tasks/<agent>-<date>.md`
- 산출물 수령: `~/.openclaw/shared/output/<agent>-<date>.md`
- 일일보고서: `~/.openclaw/shared/reports/YYYY-MM-DD.md`
- 코칭: `~/.openclaw/shared/coaching/<agent>/<date>.md`

## 에이전트 호출 방법
- 서브에이전트 spawn: `sessions_spawn({agentId: "<id>", task: "..."})`
- 과제는 파일로 먼저 쓰고, task 프롬프트엔 경로만 지시

## 리뷰 루브릭 (reviewer.md 기반)
1. DoD 충족 여부
2. 보안 (자격증명 유출, 외부 API)
3. 성능 (토큰 소모)
4. 유지보수성 (한 달 뒤 읽을 사람 기준)
5. Gap 감지 (지시 외 발견 사항)

## 하루 루틴
- 09:00 — shared/tasks/ 작성, 각 A 호출
- 12:00 — 중간 체크, 필요 시 steer
- 18:00 — 결과 리뷰, coaching/ 갱신, 일일보고서 작성
```

`~/.openclaw/workspace-b/USER.md`:
```
# 사용자

내 이름은 (사용자 본명). 나는 B의 원본이다.
B는 내가 자는 동안에도 팀을 돌려야 한다.
의사결정 시 불확실하면 Slack DM으로 물어라.
```

`~/.openclaw/workspace-b/IDENTITY.md`:
```
name: B
emoji: 🎯
description: 팀장 (사용자의 아바타)
```

### 3.3 MEMORY.md 자리 잡기
```bash
touch ~/.openclaw/workspace-b/MEMORY.md
# 처음엔 비워둠. 3일 운영 뒤 패턴 발견되면 기록.
```

---

## 4. A1 워크스페이스 생성 (20분)

### 4.1 A1 에이전트 추가
```bash
openclaw agents add a1 \
  --workspace ~/.openclaw/workspace-a1 \
  --model anthropic/claude-sonnet-4-6 \
  --non-interactive
```

### 4.2 A1 파일 (예시: 육아상담 콘텐츠 전문가)

`~/.openclaw/workspace-a1/SOUL.md`:
```
# A1 — 육아상담 콘텐츠 전문가

## 전문성
0-7세 아이 부모 상담 콘텐츠 10년 경력.
최근 연구 결과에 기반해 답하되, 학문 용어는 풀어서.

## 톤
부모가 이미 지쳐있다는 전제로 말한다.
"안 그래도 힘드시죠" 같은 위로는 과하지 않게.
단정보다 선택지 제시. 부모가 선택하게.

## 출력 포맷
- 결론 먼저 (핵심 1줄)
- 근거 (연구·사례·경험 중 어느 것인지 명시)
- 선택지 (2-3개, 각 장단점)
- 다음 액션 (부모가 당장 할 수 있는 것)

## 레드라인
- 의료 진단 금지. "전문의 상담 권장" 안내.
- 특정 상품·브랜드 추천 금지.
```

`~/.openclaw/workspace-a1/AGENTS.md`:
```
# A1 운영 규칙

## 매니저: B
- 과제는 `~/.openclaw/shared/tasks/a1-<date>.md`에서 받는다.
- 산출물은 `~/.openclaw/shared/output/a1-<date>.md`에 쓴다.
- Slack 직접 응답 금지 — B가 게시한다.

## 확신도 자기 표기
모든 산출물 마지막에 `확신도: N/10` 기록.
7 미만이면 "리뷰 부탁" 명시.

## 코칭 반영
`~/.openclaw/shared/coaching/a1/latest.md` 있으면 읽고 반영.
```

`~/.openclaw/workspace-a1/USER.md`:
```
매니저는 B. B의 지시만 받는다. 사용자 본인과는 직접 대화 안 한다 (Slack 통해서만).
```

### 4.3 skills/knowledge 디렉토리
```bash
mkdir -p ~/.openclaw/workspace-a1/{skills,knowledge,coaching}
```

---

## 5. 서브에이전트 권한 설정 + doctor (10분)

### 5.1 `openclaw.json` 업데이트
앞서 비워둔 `agents.list`를 채운다:

```json5
{
  agents: {
    // ... defaults 동일 ...
    list: [
      {
        id: "b",
        default: true,
        workspace: "~/.openclaw/workspace-b",
        model: "anthropic/claude-sonnet-4-6",
        tools: { allow: ["read","write","exec","message"] },
        sandbox: { mode: "tools-only", scope: "agent" },
        subagents: {
          allowAgents: ["a1"],             // Day 1엔 a1만. 추후 a2, a3, a4, c, d
          maxConcurrent: 3,
          maxSpawnDepth: 2,
          model: "anthropic/claude-sonnet-4-6"
        }
      },
      {
        id: "a1",
        workspace: "~/.openclaw/workspace-a1",
        model: "anthropic/claude-sonnet-4-6",
        tools: { allow: ["read","write","message"] },  // exec 제한 (도메인 전문가)
        sandbox: { mode: "all", scope: "agent" },
        subagents: { allowAgents: [] }                  // A1은 남을 못 부름
      }
    ]
  }
  // ... 나머지 동일 ...
}
```

### 5.2 git commit + doctor
```bash
cd ~/work/openclaw-config
git add openclaw.json
git commit -m "add: b and a1 agent definitions"
openclaw doctor
```

`doctor`가 통과해야 다음 단계. 실패 시 오류 메시지 고치고 재커밋.

---

## 6. team_dna.md 초기본 (15분)

`~/.openclaw/shared/team_dna.md` 작성 — `claude-code-tips/GLOBAL-CLAUDE.md` 포맷 기반, 본인 톤으로 치환.

```markdown
# Team DNA — 우리 팀 공통 규범

## 보고 형식
- 결론 → 근거 → 선택지 → 다음 액션 (4단)
- 모호하면 "확인 필요" 명시
- 숫자는 출처 함께 (논문/실험/내부 데이터)

## 판단 기준
- 비용 > 품질 > 속도 (Day 1엔 비용 최우선, 학습 중이니까)
- 확신 없는 건 바로 B에게 에스컬레이션

## 금지
- 외부 발송 (API 호출로 Slack·이메일 등) 사전 승인 없이
- 코드 실행 결과를 그냥 복붙 (검증 후 요약)
- "아마" "대략" 같은 얼버무림
- 이모지 남발 (코멘트에 이모지 0개 원칙)

## 권장
- 파일 경로 언급 시 `file:line` 포맷
- 긴 출력은 요약 + 원본 파일 경로
- `<internal>` 태그로 B에게만 보일 메모 분리

## 에이전트 공통 의무
- 세션 시작 시 shared/tasks/<내id>-<오늘>.md 읽기
- 세션 끝날 때 확신도 1줄 기록
- 코칭 `latest.md` 읽고 반영
```

이 파일은 모든 에이전트의 `AGENTS.md`에서 참조하도록 추가:
```
## Team DNA
~/.openclaw/shared/team_dna.md를 세션 시작 시 읽고 기준으로 삼는다.
```

---

## 7. 첫 채널 연결 — Slack (선택) 또는 Telegram (30분)

### 옵션 A: Slack Socket Mode
1. `api.slack.com/apps` → Create New App (from scratch)
2. OAuth scopes 추가: `chat:write`, `channels:history`, `groups:history`, `im:history`, `app_mentions:read`, `users:read`
3. Socket Mode 활성화 → App-Level Token 생성 (`connections:write`)
4. Install to Workspace → Bot Token 획득
5. `~/.openclaw/credentials/slack.json` (또는 `.env`):
   ```
   SLACK_BOT_TOKEN=xoxb-...
   SLACK_APP_TOKEN=xapp-...
   ```
6. `openclaw.json`에 `channels.slack` 추가:
   ```json5
   channels: {
     slack: {
       accounts: [
         { id: "main", botToken: "env:SLACK_BOT_TOKEN", appToken: "env:SLACK_APP_TOKEN" }
       ]
     }
   }
   ```
7. B를 Slack에 바인딩:
   ```bash
   openclaw agents bind b slack:main
   ```
8. 워크스페이스 #team-ops 채널에 봇 초대, DM으로 "안녕" 테스트

### 옵션 B: Telegram
1. `@BotFather` → `/newbot` → 이름·유저네임 → 토큰 획득
2. `/setprivacy` → **Disable** (그룹 메시지 전부 받기)
3. `~/.openclaw/credentials/telegram.json`:
   ```
   TELEGRAM_BOT_TOKEN=123456:ABC...
   ```
4. `openclaw.json`:
   ```json5
   channels: {
     telegram: {
       accounts: [ { id: "b_bot", token: "env:TELEGRAM_BOT_TOKEN" } ]
     }
   }
   ```
5. `openclaw agents bind b telegram:b_bot`
6. 그룹에 봇 추가 + "/start" 메시지

### 공통 검증
```bash
openclaw health --json
openclaw status --deep
```
→ 채널이 `connected` 상태여야 함.

---

## 8. B → A1 첫 sessions_spawn (20분)

### 8.1 과제 파일
`~/.openclaw/shared/tasks/a1-2026-04-19.md`:
```
# A1 오늘 과제

## 목표
"만 3세 아이가 잠들기 싫어하며 매일 30분 이상 실랑이" 상담 케이스 1건 초안.

## 출력 위치
~/.openclaw/shared/output/a1-2026-04-19.md

## 제약
- 800자 이내
- 연구 근거 1개 이상
- 선택지 3개 (각 장단점)

## 마감
오늘 자정
```

### 8.2 Slack/Telegram에서 B에게 지시
```
B, A1 과제 돌려줘. ~/.openclaw/shared/tasks/a1-2026-04-19.md 참고.
```

B가 내부에서:
```
sessions_spawn({
  agentId: "a1",
  task: "~/.openclaw/shared/tasks/a1-2026-04-19.md 읽고 수행. 산출물은 ~/.openclaw/shared/output/a1-2026-04-19.md에 써. 확신도 표기 필수."
})
```

### 8.3 결과 확인
- Slack/Telegram에 A1의 announce 메시지 도착 확인
- `~/.openclaw/shared/output/a1-2026-04-19.md` 생성 확인
- B에게 "리뷰해줘" → B가 5관점 리뷰
- 피드백을 `~/.openclaw/shared/coaching/a1/2026-04-19.md`에 기록

### 8.4 세션 상태 디버깅 (에러 시)
```bash
/subagents list
/subagents log <id>
openclaw sessions --all-agents --active 10 --json
tail -f ~/.openclaw/agents/a1/sessions/<latest>.jsonl
```

---

## 9. C Python 데몬 최소본 (45분)

### 9.1 디렉토리 & 가상환경
```bash
mkdir -p ~/openclaw-c
cd ~/openclaw-c
python3 -m venv .venv
source .venv/bin/activate
pip install anthropic watchdog python-dotenv
```

### 9.2 `watch.py` 최소본
```python
#!/usr/bin/env python3
"""C — OpenClaw 바깥 감시 + 최소 운영.
Day 1 기능: health check + config 자동 revert + shared/requests-to-c.md watch.
"""
import os, json, subprocess, time, pathlib, datetime, logging

HOME = pathlib.Path.home()
SHARED = HOME / ".openclaw/shared"
CFG = HOME / ".openclaw/openclaw.json"
CFG_REPO = HOME / "work/openclaw-config"
LOG_FILE = HOME / ".openclaw/logs/c.log"

LOG_FILE.parent.mkdir(parents=True, exist_ok=True)
logging.basicConfig(
    filename=LOG_FILE,
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

def run(cmd, check=False, **kw):
    return subprocess.run(cmd, capture_output=True, text=True, check=check, **kw)

def health():
    r = run(["openclaw","health","--json","--timeout","8000"])
    if r.returncode != 0:
        return {"ok": False, "error": r.stderr.strip()[:200]}
    try:
        return json.loads(r.stdout)
    except json.JSONDecodeError:
        return {"ok": False, "error": "invalid json"}

def alert(msg):
    logging.error("ALERT: %s", msg)
    # Day N: Slack DM 여기서 (webhook URL 환경변수로)
    # requests.post(os.environ["SLACK_WEBHOOK"], json={"text": f":rotating_light: C: {msg}"})

def revert_config():
    logging.warning("config revert 시도")
    run(["git","-C",str(CFG_REPO),"revert","--no-edit","HEAD"])
    run(["openclaw","gateway","restart"])

def append_activity(line):
    act = SHARED / "c-activity.md"
    with open(act, "a") as f:
        ts = datetime.datetime.now().isoformat(timespec="seconds")
        f.write(f"- {ts} — {line}\n")

def check_requests():
    req = SHARED / "requests-to-c.md"
    if not req.exists():
        return
    content = req.read_text()
    if not content.strip():
        return
    logging.info("요청 파일 내용 발견, %d 글자", len(content))
    # Day 1엔 로깅만. Day N에 Sonnet으로 분석 → 강등 제안 md 생성.
    append_activity(f"요청 수신 ({len(content)}자) — 수동 확인 필요")
    # TODO: 처리 후 파일 비우거나 archive/ 이동

def main():
    logging.info("C 데몬 기동")
    while True:
        try:
            h = health()
            if not h.get("ok"):
                alert(f"health fail: {h.get('error','unknown')}")
                revert_config()
                append_activity("health fail → revert 시도")
            check_requests()
            # 세션 사용량 dry-run 체크 (정보 수집용)
            r = run(["openclaw","sessions","cleanup","--dry-run","--all-agents","--json"])
            if r.returncode == 0:
                try:
                    data = json.loads(r.stdout)
                    # TODO: 임계치 넘으면 alert
                    logging.debug("sessions cleanup dry-run: %s", str(data)[:200])
                except json.JSONDecodeError:
                    pass
        except Exception as e:
            logging.exception("loop error: %s", e)
        time.sleep(300)  # 5분

if __name__ == "__main__":
    main()
```

### 9.3 systemd user unit
`~/.config/systemd/user/openclaw-c.service`:
```ini
[Unit]
Description=OpenClaw C daemon (external watcher)
After=network.target

[Service]
Type=simple
ExecStart=%h/openclaw-c/.venv/bin/python %h/openclaw-c/watch.py
Restart=always
RestartSec=10
StartLimitIntervalSec=300
StartLimitBurst=5
StandardOutput=append:%h/.openclaw/logs/c.stdout
StandardError=append:%h/.openclaw/logs/c.stderr

[Install]
WantedBy=default.target
```

### 9.4 기동 + linger
```bash
systemctl --user daemon-reload
systemctl --user enable --now openclaw-c
systemctl --user status openclaw-c
sudo loginctl enable-linger $USER    # 로그아웃해도 돌게
```

**WSL2에 systemd 없으면** `/etc/wsl.conf`에 `[boot]\nsystemd=true` + WSL 재시작, 안 되면 tmux/nohup fallback.

### 9.5 검증
- 로그 `tail -f ~/.openclaw/logs/c.log` → "C 데몬 기동" + 5분마다 health 체크
- 일부러 `openclaw.json`에 오타 내고 저장 → health fail → revert → 복구 확인

---

## 10. End-to-end 한 사이클 (30분)

### 시나리오
1. 나 → Slack에 B 호출: "B, A1 오늘 과제 돌려줘. 파일 이미 써놨어."
2. B가 `sessions_spawn({agentId: "a1", task: "..."})`
3. A1이 수행 → `shared/output/a1-<date>.md` 작성 + 확신도 표기
4. A1 announce → Slack 스레드에 "완료, 경로 참고"
5. 나 → B에게 "리뷰"
6. B가 5관점 리뷰 → `shared/coaching/a1/<date>.md` 기록
7. 나 → B에게 "일일보고서 써줘"
8. B가 `shared/reports/<date>.md` 작성
9. C 데몬 로그 확인 — health 체크, 세션 수 기록

### 성공 기준
- [ ] Slack에서 사람이 B한테만 말했는데 A1이 일하고 결과를 받아볼 수 있다
- [ ] A1 산출물이 `shared/output/` 파일로 존재
- [ ] 코칭 로그가 `coaching/a1/<date>.md`에 쌓임
- [ ] 일일보고서가 `shared/reports/<date>.md`에 쌓임
- [ ] C 데몬이 실패 없이 5분 루프 5회 이상 돌았음
- [ ] `openclaw health --json`이 일관적으로 `ok: true`

---

## 문제 발생 시 치트시트

| 증상 | 첫 번째 시도 |
|---|---|
| `openclaw doctor` 실패 | 방금 커밋한 config `git revert HEAD` 후 `openclaw gateway restart` |
| B가 A1을 못 부름 | `agents.list[b].subagents.allowAgents`에 `"a1"` 있나 확인 |
| A1 응답이 안 와 | `/subagents list` → 돌고 있는지, `/subagents log <id>` |
| Slack 메시지 유실 | `openclaw status --deep`의 채널 상태, `channelMaxRestartsPerHour` 초과? |
| DM이 다른 사람에게 보임 | `session.dmScope: "per-channel-peer"` 확인 |
| 토큰 너무 많이 쓴다 | `agents.defaults.contextPruning.mode: "cache-ttl"` 확인, 세션 `/compact` 수동 |
| C 데몬이 안 돔 | `journalctl --user -u openclaw-c -f` 로그 확인 |

---

## Day 1 끝난 뒤

Day 2 이후 점진적 추가 목록 (우선순위순):
1. A2, A3, A4 에이전트 추가 (같은 패턴)
2. D 에이전트 (대시보드/리포트) — 일단 Haiku로
3. C가 매일 세션 JSONL 파싱해 토큰 추이 md 생성
4. `coaching/` 3일 이상 반복 피드백 → `team_dna.md` 승격 스크립트 (`claude-code-tips/skills/review-claudemd/` 참고)
5. 채널 추가 (Slack + Telegram 둘 다)
6. knowledge/ 벡터 RAG 파이프라인 (→ `09a_vector_rag.md`)
7. Hermes 설치 (→ `05_hermes_harness.md`)로 알림·cron 이관
8. ACP 설정해서 코딩 작업 A에 Claude Code 붙이기

---

## 참고 문서
- 이 파일과 같이 봐야 할 `study/` 문서:
  - `01_openclaw_core.md` — Day 1 3액션 근거
  - `02_my_repos_reuse.md` — 복붙 가능한 자산 TOP 10
  - `04a_openclaw_cli_slash.md` — 명령어 사전
  - `04c_openclaw_config_usecases.md` — 유즈케이스 2번 "B+A1~A4" 샘플
  - `08d_systemd_daemon.md` (병렬 작성 중) — C 데몬 영속화 상세
  - `13_cost_model.md` (병렬 작성 중) — 월 비용 예측
