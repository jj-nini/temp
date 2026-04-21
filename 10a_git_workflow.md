# 10a. C 에이전트의 Git 운용 패턴 — config/workspace 안전 관리

> ARCHITECTURE.md §2.C 연장선. "config 변경 전 git commit → 문제 시 rollback"을 데몬 레벨로 자동화하는 실전 레시피.
> 대상: Architect(C) 에이전트 + Builder(B) 감사자. Author(A)는 직접 git을 다루지 않고 commit 메시지 단서만 남긴다.

---

## 1. 왜 git이 C의 필수 도구인가

C의 역할은 "시스템이 스스로를 수리하게" 만드는 것이다. 수리란 곧 **config·workspace 변경**이며, 변경은 언제나 깨질 수 있다.

### 1.1 핵심 불변식 (invariant)

- **모든 config 변경은 git commit 이후에만 적용된다** — 적용 실패 시 `git revert`로 원복 가능해야 한다.
- **실행 중 상태(process memory)와 선언 상태(repo HEAD)는 언제나 수렴 가능해야 한다** — HEAD로 reset하면 작동하는 시스템이 복원되어야 함.
- **외부 요인(LLM 요금, API 장애)에 의한 강등/우회는 자동 commit으로 기록** — 나중에 A가 "왜 어제 Haiku로 떨어졌지?" 물을 때 git log가 답한다.

### 1.2 ARCHITECTURE §2.C 인용 해석

> "C는 config 변경 전 git commit → 문제 시 rollback"

이 문장을 그냥 "조심해라"로 읽으면 안 된다. C 데몬이 **파일시스템 이벤트(inotify) 또는 주기적 polling으로 config 상태를 git에 동기화**하는 백그라운드 워커를 돌린다는 뜻이다. 즉 git은 C의 **로깅 시스템이자 롤백 메커니즘이자 감사 추적**이다.

### 1.3 git 없이 운영하면 생기는 재앙 (실제 사례)

- 새벽에 Haiku 강등 → 품질 떨어짐 → 아침에 A가 발견 → "언제 누가 바꿨지?" 추적 불가
- B가 `openclaw.json` 편집 중 crash → 파일 절반만 남음 → 모든 에이전트 기동 실패
- knowledge/ 자동 편집 도중 A가 동일 파일 수정 → 충돌 없이 overwrite → 작업물 소실

git만 깔려 있었다면 전부 `git reflog` + `git reset`로 1분 내 복구.

---

## 2. 저장소 구조 설계

### 2.1 Option A: monorepo (권장, 단순)

```
~/openclaw-system/           # 단일 git repo
├── config/
│   ├── openclaw.json        # ← ~/.openclaw/openclaw.json symlink 원본
│   ├── agents/
│   │   ├── A.profile.json
│   │   ├── B.profile.json
│   │   └── C.profile.json
│   └── hooks/
├── workspaces/
│   ├── A/
│   │   ├── knowledge/
│   │   ├── SOUL.md
│   │   └── scratch/
│   ├── B/
│   └── C/
├── shared/
│   ├── lore/
│   └── templates/
├── scripts/                 # c_autocommit.sh 등
└── .gitignore
```

**장점**: 한 번의 `git log`로 시스템 전체 타임라인 확인. atomic commit(config + workspace 동시 변경)이 자연스러움.

**단점**: repo 크기 증가. 특히 A의 세션 로그가 많으면 bloat. → `.gitignore`로 강하게 제외 필요.

### 2.2 Option B: per-agent repo

```
~/openclaw-config/     # config만
~/openclaw-ws-A/       # A의 workspace
~/openclaw-ws-B/
~/openclaw-ws-C/
~/openclaw-shared/
```

**장점**: 각 repo가 작고 권한 분리 쉬움(A는 자기 workspace만 push).

**단점**: "config 버전 X일 때 workspace 상태 Y" 같은 cross-cut 스냅샷이 어려움. C의 rollback 스크립트가 복잡해짐(여러 repo 동시 revert).

### 2.3 Option C: bare + worktree (고급)

```
~/.openclaw-repo.git/  # bare
  └── (worktrees)
~/openclaw-system/      # main worktree (production)
~/experiment-haiku/     # experiment/haiku-downgrade worktree
~/hotfix-auth/          # hotfix/auth-profile worktree
```

C가 여러 브랜치를 **동시에 체크아웃**해 실험할 수 있음. main worktree가 돌아가는 동안 experiment에서 config 검증.

### 2.4 추천: A (기본) → A + worktree (C가 실험 단계에 들어가면)

처음엔 monorepo 하나로 시작. C의 실험 빈도가 주당 3회 이상으로 늘어나면 worktree 도입.

---

## 3. C의 config 자동 백업 루프

### 3.1 symlink 설정

```bash
# 원본 위치는 openclaw가 기대하는 경로
mkdir -p ~/.openclaw
mv ~/.openclaw/openclaw.json ~/openclaw-system/config/openclaw.json  # 최초 1회
ln -s ~/openclaw-system/config/openclaw.json ~/.openclaw/openclaw.json
```

이제 openclaw는 symlink 너머의 git-tracked 파일을 읽고 쓴다.

> 확인 필요: openclaw 바이너리가 symlink를 따라가는지(follow) 아니면 realpath로 해석하는지는 버전별 차이가 있을 수 있음. `readlink -f`로 확인 권장.

### 3.2 c_autocommit.sh

```bash
#!/usr/bin/env bash
# ~/openclaw-system/scripts/c_autocommit.sh
# C 데몬이 60초 주기로 호출. config/workspace 변경을 감지해 commit.

set -euo pipefail

REPO="${OPENCLAW_REPO:-$HOME/openclaw-system}"
INTERVAL="${OPENCLAW_AUTOCOMMIT_INTERVAL:-60}"
LOG="$REPO/.git/autocommit.log"

cd "$REPO"

while true; do
  # 변경 없으면 skip
  if git diff --quiet && git diff --cached --quiet && \
     [ -z "$(git ls-files --others --exclude-standard)" ]; then
    sleep "$INTERVAL"; continue
  fi

  # 변경 요약 생성
  CHANGED=$(git status --porcelain | head -n 20 | awk '{print $2}' | paste -sd, -)
  TS=$(date -Iseconds)
  SUMMARY="auto: ${CHANGED:0:80}"

  # pre-commit hook이 실패하면 여기서 abort (의도된 동작)
  git add -A -- config/ workspaces/ shared/ 2>>"$LOG"

  if git commit -m "[C:auto ${TS}] ${SUMMARY}" \
       -m "files: ${CHANGED}" \
       -m "agent: C" \
       -m "trigger: polling" >>"$LOG" 2>&1; then
    echo "[${TS}] committed: ${SUMMARY}" >>"$LOG"
  else
    echo "[${TS}] commit failed, holding changes" >>"$LOG"
    # 실패 원인이 pre-commit hook이면 B에게 알림 남기기
    echo "[${TS}] NEEDS_REVIEW" > "$REPO/.git/autocommit.status"
  fi

  sleep "$INTERVAL"
done
```

### 3.3 실패 감지 시 자동 revert

`c_health_watchdog.sh` (별도 데몬, 본문 외 간략)가 openclaw 프로세스의 헬스를 체크.
- 헬스 실패 3회 연속 → `c_rollback.sh 1` 호출 (섹션 9 참조).
- 호출 후 openclaw 재기동 → 여전히 실패하면 N을 늘려가며 다시 시도(최대 5).

```bash
# 사용 예시
HEAD_BEFORE=$(git rev-parse HEAD)
apply_config_change   # C가 실제로 config 편집
if ! openclaw doctor --strict; then
  git revert --no-edit "$HEAD_BEFORE"..HEAD
  openclaw restart
fi
```

### 3.4 systemd unit (선택)

```ini
# ~/.config/systemd/user/openclaw-autocommit.service
[Unit]
Description=OpenClaw C agent git autocommit loop
After=default.target

[Service]
Type=simple
ExecStart=%h/openclaw-system/scripts/c_autocommit.sh
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
```

`systemctl --user enable --now openclaw-autocommit` 로 영구 기동.

---

## 4. pre-commit hook 패턴

### 4.1 `.git/hooks/pre-commit` (또는 `core.hooksPath` 리다이렉트)

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT=$(git rev-parse --show-toplevel)
STAGED=$(git diff --cached --name-only --diff-filter=ACMR)

# 1) config 문법 검증
if echo "$STAGED" | grep -qE '^config/.+\.json5?$'; then
  for f in $(echo "$STAGED" | grep -E '^config/.+\.json5?$'); do
    if [[ "$f" == *.json ]]; then
      python3 -m json.tool < "$REPO_ROOT/$f" >/dev/null || {
        echo "invalid JSON: $f"; exit 1; }
    else
      # JSON5: node -e 또는 json5 CLI
      node -e "require('json5').parse(require('fs').readFileSync('$REPO_ROOT/$f','utf8'))" || {
        echo "invalid JSON5: $f"; exit 1; }
    fi
  done
fi

# 2) openclaw doctor
if echo "$STAGED" | grep -qE '^config/'; then
  if command -v openclaw >/dev/null; then
    openclaw doctor --config-check --config "$REPO_ROOT/config/openclaw.json" \
      || { echo "openclaw doctor failed"; exit 1; }
  fi
fi

# 3) secret scan
if command -v gitleaks >/dev/null; then
  gitleaks protect --staged --redact --no-banner \
    || { echo "secrets detected by gitleaks"; exit 1; }
fi

# 4) SOUL.md 변경은 B 승인 필요
if echo "$STAGED" | grep -qE 'workspaces/[AC]/SOUL\.md$'; then
  if [ ! -f "$REPO_ROOT/.git/soul-approval" ]; then
    echo "SOUL.md change requires B approval (.git/soul-approval touch)"
    exit 1
  fi
  rm "$REPO_ROOT/.git/soul-approval"  # one-shot 토큰
fi

exit 0
```

### 4.2 JSON5 검증 도구 선택지

- `json5` npm 패키지
- `pyjson5`
- 자체 openclaw 서브커맨드(`openclaw config validate`)가 있으면 그게 최선

### 4.3 secret 도구

- **gitleaks**: 커밋 전 스캔. `gitleaks.toml`로 룰 커스텀.
- **git-secrets**(AWS Labs): AWS 키 중심. 보조로 사용.
- 둘 다 pre-commit에 걸어도 무방. 다만 CI 루프 타임이 길어지니 실전에선 하나만.

### 4.4 hook 관리 팁

- `.git/hooks/`는 clone 시 복사되지 않음. `core.hooksPath`를 repo 내부로 지정해서 공유.
  ```bash
  git config core.hooksPath scripts/githooks
  chmod +x scripts/githooks/*
  ```
- hook 자체도 버전 관리되므로 A가 볼 수 있어야 한다(투명성).

---

## 5. git worktree로 실험 격리

### 5.1 기본 명령

```bash
# 현재 repo에서 새 브랜치 + 별도 디렉토리 생성
git worktree add ../experiment-haiku -b experiment/haiku-downgrade

# 또는 기존 브랜치로
git worktree add ../hotfix-auth hotfix/auth-profile

# 목록
git worktree list

# 제거 (브랜치는 남음)
git worktree remove ../experiment-haiku

# 브랜치까지 삭제
git branch -D experiment/haiku-downgrade
```

### 5.2 Haiku 강등 실험 시나리오

```bash
# 1) experiment worktree 생성
cd ~/openclaw-system
git worktree add ~/experiment-haiku -b experiment/haiku-downgrade

# 2) experiment 쪽 openclaw 인스턴스를 다른 포트로 기동
cd ~/experiment-haiku
# config 편집: default model을 Haiku로
sed -i 's/"model": "sonnet"/"model": "haiku"/' config/openclaw.json

# 3) 별도 socket/port로 openclaw 기동
OPENCLAW_HOME=~/experiment-haiku/.openclaw \
OPENCLAW_PORT=9101 \
  openclaw serve &

# 4) 벤치 태스크 실행 → 품질 지표 수집
openclaw bench --endpoint localhost:9101 --suite basic > bench-haiku.json

# 5) 판단
if python3 scripts/bench_ok.py bench-haiku.json; then
  cd ~/openclaw-system
  git merge experiment/haiku-downgrade
else
  git worktree remove ~/experiment-haiku
  git branch -D experiment/haiku-downgrade
fi
```

핵심: **production openclaw는 ~/openclaw-system에서 돌고 있고 전혀 영향 없음**. worktree는 파일시스템만 분리, repo 히스토리는 공유.

### 5.3 주의사항

- 동일 브랜치를 두 worktree에서 동시 체크아웃 불가 (git이 막음).
- worktree 디렉토리를 그냥 `rm -rf` 하면 `git worktree prune` 필요.
- submodule 섞이면 worktree 동작이 미묘해짐 — 확인 필요.

참조: https://git-scm.com/docs/git-worktree

---

## 6. Workspace git 관리

### 6.1 구조 선택

**권장: monorepo 내부 디렉토리** (submodule 아님)
- 단순, atomic commit 자연스러움, cross-agent 변경 한 번에 기록.

**대안: per-agent bare repo + 각자 checkout**
- 에이전트별 권한 분리가 강제될 때.
- 단점: C가 A의 workspace를 감사하려면 clone 필요 → 동기화 비용.

### 6.2 A의 knowledge/ 자동 커밋

A는 직접 git을 모른다. A가 파일을 저장하면 C가 감지해 commit한다.

```bash
# inotify 기반 이벤트 트리거 (polling보다 반응 빠름)
inotifywait -m -r -e close_write,moved_to,delete \
  ~/openclaw-system/workspaces/A/knowledge/ |
while read dir events file; do
  cd ~/openclaw-system
  git add "workspaces/A/knowledge/"
  git commit -m "[C:auto] A wrote ${file} (${events})" || true
done
```

실무에선 섹션 3의 polling 루프로도 충분. 세밀한 제어가 필요할 때만 inotify.

### 6.3 SOUL.md 변경은 B 승인

ARCHITECTURE상 SOUL.md는 에이전트의 정체성 파일. 자동 편집 금지.

- pre-commit hook(섹션 4.1)에서 `.git/soul-approval` 파일 유무로 게이트.
- B가 리뷰 후 `touch .git/soul-approval` → 다음 commit 1회만 통과.
- A나 C가 스스로 touch하지 못하게 파일 권한은 B 전용 uid/gid로 제한하는 것이 이상적.

### 6.4 세션 로그는 커밋하지 않음 (섹션 7로 연결)

`*.jsonl`, `logs/`는 `.gitignore`로 완전 차단. knowledge로 승격된 요약본만 저장.

---

## 7. 민감 파일 exclude

### 7.1 `.gitignore`

```gitignore
# credentials / auth
credentials/
**/auth-profiles.json
**/auth-profile.json
*.token
*.key
*.pem
.env
.env.*
!.env.example

# 세션 로그 (승격된 요약만 knowledge/에 들어감)
*.jsonl
**/logs/
**/sessions/
**/trace/

# OS / editor junk
.DS_Store
*.swp
*~
.vscode/
.idea/

# openclaw 런타임
**/.openclaw/cache/
**/.openclaw/tmp/
**/*.pid
**/*.sock

# 실험 산출물
**/bench-*.json
**/profile-*.out
```

### 7.2 git-secrets / gitleaks 패턴

`.gitleaks.toml` 예시:
```toml
[extend]
useDefault = true

[[rules]]
id = "anthropic-key"
description = "Anthropic API key"
regex = '''sk-ant-[A-Za-z0-9\-_]{32,}'''
tags = ["key", "anthropic"]

[[rules]]
id = "openclaw-profile"
description = "OpenClaw auth profile payload"
regex = '''"refresh_token"\s*:\s*"[^"]+"'''
```

> 위 정규식은 예시. 실제 키 포맷은 발급사 문서 기준으로 조정 — 확인 필요.

### 7.3 이미 커밋된 비밀 제거

```bash
# BFG Repo-Cleaner (가장 쉬움)
bfg --delete-files auth-profiles.json
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# 또는 git filter-repo
git filter-repo --path credentials --invert-paths
```

**중요**: remote에 이미 push됐다면 key rotation이 우선. 리포 정리는 2차 조치.

---

## 8. 브랜치 전략

### 8.1 브랜치 종류

| 브랜치 | 목적 | 누가 쓰나 | 보호 |
|--------|------|-----------|------|
| `main` | production, 현재 running 시스템 | C가 auto-commit, B가 merge | force-push 금지, linear history |
| `develop` | 변경 묶음(다음 배포 후보) | C가 실험 merge 축적 | protected |
| `experiment/<topic>` | C의 실험 (Haiku, 프롬프트 변형 등) | C | 자유 |
| `hotfix/<topic>` | B의 응급 픽스 | B | PR 없이 main 직접 가능 |
| `a-knowledge/<date>` | (선택) A의 대량 knowledge 편집을 PR로 | A (자동) → B 리뷰 | squash merge |

### 8.2 플로우

```
experiment/haiku-downgrade ──┐
                             ├─→ develop ──→ main (tagged release)
experiment/prompt-v3 ────────┘                 ↑
                                               │
hotfix/auth-leak ──────────────────────────────┘
```

### 8.3 태깅

- main으로 merge 될 때마다 `v2026.04.19-1` 형식 태그.
- rollback 시 태그 기준으로 `git reset --hard v2026.04.18-3` 가능.

### 8.4 머지 전략

- `experiment → develop`: `--squash` (실험 커밋 히스토리 날림).
- `develop → main`: `--no-ff` (배포 경계 명확).
- `hotfix → main`: fast-forward 또는 direct commit, 이후 develop으로 back-merge.

---

## 9. 자동화 스크립트 세트

### 9.1 `scripts/c_autocommit.sh`

섹션 3.2에 전문 수록. 약 50줄.

### 9.2 `scripts/c_rollback.sh`

```bash
#!/usr/bin/env bash
# c_rollback.sh [N]
# 마지막 N개의 auto commit을 revert. 기본 N=1.

set -euo pipefail
N="${1:-1}"
REPO="${OPENCLAW_REPO:-$HOME/openclaw-system}"
cd "$REPO"

TARGETS=$(git log -n "$N" --format=%H --grep='^\[C:auto')
if [ -z "$TARGETS" ]; then
  echo "no recent C auto-commits to revert"
  exit 0
fi

for SHA in $TARGETS; do
  # 머지 커밋인지 확인
  PARENTS=$(git rev-list --parents -n 1 "$SHA" | wc -w)
  if [ "$PARENTS" -gt 2 ]; then
    git revert --no-edit -m 1 "$SHA"
  else
    git revert --no-edit "$SHA"
  fi
done

echo "reverted $N commit(s). restarting openclaw..."
systemctl --user restart openclaw || openclaw restart
```

### 9.3 `scripts/c_worktree_add.sh`

```bash
#!/usr/bin/env bash
# c_worktree_add.sh <topic>
# 예: c_worktree_add.sh haiku-downgrade

set -euo pipefail
TOPIC="$1"
REPO="${OPENCLAW_REPO:-$HOME/openclaw-system}"
WT_DIR="${OPENCLAW_WT_ROOT:-$HOME}/experiment-${TOPIC}"
BR="experiment/${TOPIC}"

cd "$REPO"
git worktree add "$WT_DIR" -b "$BR"

# 실험용 .openclaw 격리 디렉토리 생성
mkdir -p "$WT_DIR/.openclaw"
ln -sf "$WT_DIR/config/openclaw.json" "$WT_DIR/.openclaw/openclaw.json"

echo "worktree ready: $WT_DIR (branch: $BR)"
echo "launch with: OPENCLAW_HOME=$WT_DIR/.openclaw OPENCLAW_PORT=91xx openclaw serve"
```

### 9.4 `scripts/c_worktree_remove.sh`

```bash
#!/usr/bin/env bash
# c_worktree_remove.sh <topic> [--keep-branch]

set -euo pipefail
TOPIC="$1"
KEEP="${2:-}"
REPO="${OPENCLAW_REPO:-$HOME/openclaw-system}"
WT_DIR="${OPENCLAW_WT_ROOT:-$HOME}/experiment-${TOPIC}"
BR="experiment/${TOPIC}"

cd "$REPO"
git worktree remove "$WT_DIR" --force
git worktree prune

if [ "$KEEP" != "--keep-branch" ]; then
  git branch -D "$BR" || true
fi
echo "removed: $WT_DIR"
```

### 9.5 `scripts/c_emergency_reset.sh` (보너스)

```bash
#!/usr/bin/env bash
# 모든 걸 포기하고 마지막 known-good 태그로 되돌림.
set -euo pipefail
TAG=$(git tag -l 'v*' --sort=-creatordate | head -n 1)
git reset --hard "$TAG"
systemctl --user restart openclaw
echo "reset to $TAG"
```

---

## 10. 함정 (실제로 겪은 것들)

### 10.1 `git add .`으로 크리덴셜 커밋

- `.gitignore`에 `credentials/`를 넣었지만 **이미 tracked** 상태면 무시 안 됨.
  - 해결: `git rm --cached credentials/auth-profiles.json` 후 재커밋.
- 방어: pre-commit hook의 gitleaks가 있으면 막힘. hook 없이 운영 금지.

### 10.2 `git revert`가 머지 커밋이면 `-m 1` 필요

```bash
# 일반 커밋
git revert abc123

# 머지 커밋 (두 부모) — 어느 쪽을 "mainline"으로 볼 건가?
git revert -m 1 abc123   # 1번 부모(보통 main)를 기준으로 되돌림
```

`c_rollback.sh`에 parent 수 체크 로직을 넣은 이유가 이것.

### 10.3 workspace 파일 owner가 root면 push 실패

- Docker나 sudo로 실행되는 에이전트가 파일을 root:root로 남기면 일반 uid의 C 데몬이 `git add` 후 commit 단계에서 권한 에러.
- 해결: 에이전트 컨테이너는 항상 host uid로 run (`--user $(id -u):$(id -g)`).
- 치료: `sudo chown -R $USER:$USER workspaces/`.

### 10.4 symlink가 repo 바깥을 가리키면 git이 내용 추적 안 함

- git은 symlink를 **심볼 자체로** 저장. 타겟 파일 변경은 repo가 모름.
- 섹션 3.1은 **반대 방향**(repo 내 파일 → ~/.openclaw/로 symlink)이라 안전.
- 실수로 `ln -s ~/.openclaw/openclaw.json config/openclaw.json`하면 무한 참조 + 추적 실패.

### 10.5 `.gitignore`가 worktree마다 다르게 동작?

- `.gitignore`는 tracked 파일. worktree끼리 공유됨.
- worktree별 로컬 ignore는 `.git/worktrees/<name>/info/exclude` 사용.

### 10.6 auto-commit 폭주

- polling 주기 너무 짧으면 `.git` 내부도 bloat.
- 1커밋당 평균 diff 200B × 1440commits/day = 288KB/day × 365 = 100MB/year. 관리 가능하나 정기 `git gc` 필요.
- 완화: diff가 whitespace뿐이면 skip, 동일 파일 연속 변경은 amend로 합치는 로직 추가.

### 10.7 pre-commit hook에서 openclaw 서브커맨드 호출하다 데드락

- commit 중인 repo를 openclaw가 읽으면(내부에서 git 호출) lock 경합.
- 해결: hook 안에서는 openclaw를 `--no-git`/`--dry-run` 플래그로 돌리거나, 다른 checkout(`git archive | openclaw doctor --stdin`)에 대해 검증.

### 10.8 reflog 만료

- `git reflog`는 기본 90일 후 만료. 오래된 auto-commit 복구 어려워짐.
- `git config gc.reflogExpire 365.days` 로 늘리면 안전.

### 10.9 hook 건너뛰기 유혹

- `git commit --no-verify`는 **금지**. C 데몬의 스크립트에 절대 넣지 말 것.
- B조차 수동으로 쓰지 말 것 — hook이 실패하면 원인을 고쳐야지 우회하면 감사 추적 깨짐.

### 10.10 remote push 실패 후 repo 상태 혼란

- push 실패했는데 auto-commit은 계속 진행 → local이 remote보다 100커밋 앞섬.
- 대책: `c_autocommit.sh`에 `git push --dry-run` 주기적 체크, 실패 시 알림.

---

## 부록 A: 최소 권장 `git config`

```bash
git config --global user.name "openclaw-C"
git config --global user.email "c@openclaw.local"
git config --global pull.rebase true
git config --global merge.ff only       # develop/main 외엔 override
git config --global core.autocrlf input
git config --global gc.reflogExpire 365.days
git config --global gc.reflogExpireUnreachable 180.days

# repo 내
git config core.hooksPath scripts/githooks
git config commit.gpgsign false         # C 데몬 commit은 서명 불가 (키 관리 별문제)
```

> 에이전트별 서명(A/B/C)을 구분하려면 SSH signing 키를 에이전트별로 발급해 `user.signingkey`를 repo-local로 덮어쓰는 방식을 고려 — 확인 필요(복잡도 높음).

## 부록 B: 참조 (확인 필요 포함)

- Pro Git book: https://git-scm.com/book — 특히 7장(hook), 7.6(reset/revert), 7.11(worktree 간접)
- `git-worktree(1)`: https://git-scm.com/docs/git-worktree
- gitleaks: https://github.com/gitleaks/gitleaks — `gitleaks protect`/`gitleaks detect` 차이 숙지
- git-secrets (AWS Labs): https://github.com/awslabs/git-secrets
- BFG Repo-Cleaner: https://rtyley.github.io/bfg-repo-cleaner/
- git filter-repo: https://github.com/newren/git-filter-repo

## 부록 C: 체크리스트 (C 데몬 기동 전)

- [ ] `~/.openclaw/openclaw.json`이 repo 내부로 symlink 되어 있다
- [ ] `.gitignore`가 credentials / logs / sessions를 막고 있다
- [ ] `core.hooksPath`가 repo 내부 경로로 설정됨
- [ ] pre-commit hook에서 JSON 검증 + gitleaks 동작 확인
- [ ] `c_autocommit.sh`가 systemd user service로 등록됨
- [ ] `c_rollback.sh`로 1-commit 되돌리기 리허설 성공
- [ ] 최소 1개의 known-good 태그 존재
- [ ] B가 `.git/soul-approval` 토큰 메커니즘을 이해함
- [ ] remote(github/gitea)가 있다면 deploy key 발급 + push 리허설

---

## 끝맺음

git은 C에게 "취소 버튼이 있는 편집기"를 만들어주는 인프라다. auto-commit + pre-commit + worktree 세 축을 갖추면 C는 대담하게 실험하고 조용히 복구한다. 이것이 ARCHITECTURE §2.C가 한 줄로 요구한 "config 변경 전 git commit → 문제 시 rollback"의 실천 형태다.
