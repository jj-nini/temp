# 08d. systemd/launchd로 C 감시 데몬 24/7 띄우기

> 목적: ARCHITECTURE §2.C의 "바깥 감시자 C"를 **재부팅에도 살아남게** 영구 배포한다.
> 대상: Linux/WSL2(systemd user unit), macOS(launchd). 복붙 가능한 완성본만.

---

## 1. C 데몬이 필요한 이유 (ARCHITECTURE §2.C 재진술)

"왜 C는 **바깥에** 있는가" — 세 줄 요약:

1. **B(팀장)/A(도메인)는 OpenClaw 게이트웨이 프로세스 안의 세션**이다. 게이트웨이가 죽으면 같이 죽는다.
2. **C는 그 게이트웨이를 감시하는 역할**이다. 감시 대상과 같은 프로세스 트리에 있으면 감시가 아니라 공범이다.
3. 따라서 C는 **별도 프로세스**, 더 나아가 **별도의 서비스 매니저**(systemd/launchd)가 라이프사이클을 관리해야 한다.

### C가 해야 하는 일
- OpenClaw 게이트웨이 프로세스 존재 여부 폴링(`pgrep -f openclaw` 등)
- 디스크 여유 / 토큰 사용량 / 일일 비용 카운터 감시
- 임계치 초과 시 **자기 자신이 OpenClaw를 재시작**(또는 관리자에게 알림)
- 자신이 죽으면? → **systemd/launchd가 C 자신을 재시작**. 이게 핵심.

### 배포 원칙 (타협 불가)
- C는 **B/A와 같은 venv/node 환경에 있어도 되지만, 같은 프로세스로 묶지 마라**.
- C의 로그는 **별도 파일** 또는 journald. B/A 로그와 섞이면 장애 분석 불가.
- C의 crash 시 재시작은 **외부 supervisor**가 한다. Python `while True: try/except`는 C 자신의 로직 버그를 가려서 더 위험하다.

---

## 2. 배포 옵션 비교

| 옵션 | 재부팅 생존 | 로그아웃 생존 | crash 재시작 | 로그 관리 | 난이도 | 추천 |
|---|---|---|---|---|---|---|
| `tmux`/`screen` 수동 | X | X(lingering 없으면) | X | 수동 | 최저 | 개발용만 |
| `cron @reboot` | O | O | X (프로세스 한 번만 시작) | 수동 | 낮음 | 비추 |
| `nohup` + `start-at-login` | O* | X | X | 수동 | 낮음 | WSL2 fallback만 |
| **systemd user unit** | O(linger O) | O(linger O) | O | journald | 중 | **Linux 권장** |
| systemd **system** unit (root) | O | O | O | journald | 중 | 멀티유저/서버 |
| **launchd (LaunchAgent)** | O | O | O | 파일 직접 | 중 | **macOS 권장** |
| launchd (LaunchDaemon, root) | O | O | O | 파일 직접 | 중 | macOS 서버용 |

### user unit vs root unit (systemd)
- **user unit** (`~/.config/systemd/user/`): `systemctl --user` 로 조작. **로그인 세션 범위**. 권한 단순(자기 홈만 건드림). → **C에 적합**.
- **root unit** (`/etc/systemd/system/`): `sudo systemctl`. 부팅 즉시 시작. `User=` 로 강등 필요. 멀티유저 서버/언어모델 게이트웨이가 시스템 서비스일 때.

단일 사용자 워크스테이션/WSL2이면 **user unit + `loginctl enable-linger` 조합이 정답**.

---

## 3. systemd user unit 작성 (Linux/WSL2)

### 3.1 디렉토리 준비
```bash
mkdir -p ~/.config/systemd/user
mkdir -p ~/.local/state/openclaw-c/log
```

### 3.2 서비스 파일 완성본

`~/.config/systemd/user/openclaw-c.service`:

```ini
[Unit]
Description=OpenClaw Outside Watchdog (C)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
# PATH에 venv/uv/claude CLI 들어가도록 명시
Environment=PATH=%h/.local/bin:%h/bin:/usr/local/bin:/usr/bin:/bin
Environment=PYTHONUNBUFFERED=1
EnvironmentFile=-%h/.config/openclaw-c/env

WorkingDirectory=%h/openclaw-c
ExecStart=%h/openclaw-c/.venv/bin/python -m watchdog_c

# 재시작 정책
Restart=always
RestartSec=10
# 10초 안에 5번 이상 죽으면 영구 실패 처리 (무한 재시작 루프 방지)
StartLimitIntervalSec=60
StartLimitBurst=5

# 로그 — journald 기본 + 파일 병행
StandardOutput=append:%h/.local/state/openclaw-c/log/out.log
StandardError=append:%h/.local/state/openclaw-c/log/err.log
SyslogIdentifier=openclaw-c

# 리소스 상한 (선택)
MemoryMax=512M
CPUQuota=50%

# 셧다운 시 깔끔하게
KillSignal=SIGTERM
TimeoutStopSec=30

[Install]
WantedBy=default.target
```

**`%h` 는 유저 홈**. systemd가 전개한다. 하드코딩 금지.

### 3.3 활성화
```bash
systemctl --user daemon-reload
systemctl --user enable --now openclaw-c.service

# 상태 확인
systemctl --user status openclaw-c
journalctl --user -u openclaw-c -f         # 실시간 로그
journalctl --user -u openclaw-c --since "10 min ago"
```

### 3.4 로그아웃해도 계속 실행 (핵심)

기본 user unit은 **세션이 끝나면 죽는다.** lingering을 켜야 한다:
```bash
loginctl enable-linger $USER
# 확인
loginctl show-user $USER | grep Linger   # Linger=yes
```
이 플래그가 켜져야 **재부팅 후에도 자동 기동**된다. 이거 하나 빠뜨려서 "reboot 하니까 C가 안 올라옵니다" 사고가 90%다.

### 3.5 일회성 조작
```bash
systemctl --user restart openclaw-c
systemctl --user stop openclaw-c
systemctl --user disable --now openclaw-c
systemctl --user cat openclaw-c          # 현재 merged 설정
systemctl --user show openclaw-c -p Restart,RestartSec,StartLimitBurst
```

---

## 4. WSL2 특이 — systemd 활성화

WSL2는 **기본적으로 PID 1이 systemd가 아니다.** 활성화 필요:

### 4.1 `/etc/wsl.conf` 편집 (WSL 안에서, sudo)
```ini
[boot]
systemd=true
```

### 4.2 Windows PowerShell에서 재시작
```powershell
wsl --shutdown
# 다음 wsl 진입부터 systemd PID 1
```

확인:
```bash
ps -p 1 -o comm=    # systemd 나와야 함
systemctl --user status    # 정상 동작
```

### 4.3 systemd 없는 WSL2 fallback — `nohup` 스크립트

systemd 못 켜는 환경이면 (옛날 WSL1, 제한적 회사 이미지 등):

`~/bin/start-openclaw-c.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_DIR="$HOME/.local/state/openclaw-c/log"
mkdir -p "$LOG_DIR"

# 이미 실행 중이면 skip
if pgrep -f "watchdog_c" >/dev/null; then
    echo "already running"; exit 0
fi

cd "$HOME/openclaw-c"
nohup .venv/bin/python -m watchdog_c \
    >> "$LOG_DIR/out.log" 2>> "$LOG_DIR/err.log" &

disown
echo "started pid=$!"
```

`.bashrc` 또는 `.profile`에:
```bash
[ -z "$OPENCLAW_C_STARTED" ] && {
    export OPENCLAW_C_STARTED=1
    ~/bin/start-openclaw-c.sh
}
```
**주의**: crash 재시작 없음. 별도의 1분 단위 cron으로 `start-openclaw-c.sh` 재호출(위 스크립트는 이미 실행 중이면 noop) 하는 식으로 땜질.

Windows **작업 스케줄러 → "로그온 시" `wsl -d Ubuntu -u $USER ~/bin/start-openclaw-c.sh`** 방식도 가능. systemd가 본래 옳다.

---

## 5. macOS launchd

### 5.1 plist 완성본

`~/Library/LaunchAgents/com.user.openclaw-c.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.openclaw-c</string>

    <key>ProgramArguments</key>
    <array>
        <string>/Users/USERNAME/openclaw-c/.venv/bin/python</string>
        <string>-m</string>
        <string>watchdog_c</string>
    </array>

    <key>WorkingDirectory</key>
    <string>/Users/USERNAME/openclaw-c</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/Users/USERNAME/.local/bin:/usr/local/bin:/usr/bin:/bin</string>
        <key>PYTHONUNBUFFERED</key>
        <string>1</string>
    </dict>

    <!-- 로그인 시 + 로드 시 기동 -->
    <key>RunAtLoad</key>
    <true/>

    <!-- crash 시 재시작 -->
    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
        <key>Crashed</key>
        <true/>
    </dict>

    <!-- 최소 재시작 간격 (systemd RestartSec 대응) -->
    <key>ThrottleInterval</key>
    <integer>10</integer>

    <!-- 로그 -->
    <key>StandardOutPath</key>
    <string>/Users/USERNAME/Library/Logs/openclaw-c/out.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/USERNAME/Library/Logs/openclaw-c/err.log</string>

    <!-- 부하 가드 -->
    <key>ProcessType</key>
    <string>Background</string>
    <key>Nice</key>
    <integer>5</integer>
</dict>
</plist>
```

`USERNAME`은 **실제 유저명으로 치환**. launchd는 `$HOME` 같은 전개를 안 해준다.

### 5.2 로드/언로드
```bash
mkdir -p ~/Library/Logs/openclaw-c

# 구식 API (호환성 좋음)
launchctl load   ~/Library/LaunchAgents/com.user.openclaw-c.plist
launchctl unload ~/Library/LaunchAgents/com.user.openclaw-c.plist

# 신식 API (macOS 10.11+, 권장)
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.openclaw-c.plist
launchctl bootout   gui/$(id -u)/com.user.openclaw-c

# 지금 당장 한 번 kickstart
launchctl kickstart -k gui/$(id -u)/com.user.openclaw-c

# 상태
launchctl print gui/$(id -u)/com.user.openclaw-c | head -40
launchctl list | grep openclaw-c
```

### 5.3 LaunchAgent vs LaunchDaemon
- **LaunchAgent** (`~/Library/LaunchAgents/`): 로그인 유저 세션. GUI 접근 가능. **C는 이쪽.**
- **LaunchDaemon** (`/Library/LaunchDaemons/`): root, 부팅 시작. GUI 없음. 멀티유저 서버에서만.

---

## 6. 헬스체크 + 자기 재시작 (watchdog 패턴)

"C가 살아 있기는 한데 **멍 때리고 있을 때**" 감지하기. systemd의 **Watchdog** 기능:

### 6.1 서비스 파일에 추가
```ini
[Service]
# ...
WatchdogSec=60
NotifyAccess=main
Type=notify         # simple 대신 notify 로 변경
```

이러면 C는 **60초마다 systemd에 생존 신호를 보내야** 한다. 안 보내면 systemd가 강제 재시작.

### 6.2 Python에서 `sd_notify` 구현

`systemd-python` 쓰면 편하지만 **순수 Python으로도 소켓 한 줄**이다:

```python
import os
import socket
import threading
import time

def sd_notify(msg: str) -> None:
    """systemd NOTIFY_SOCKET으로 메시지 전송. 소켓 없으면 무시."""
    sock_path = os.environ.get("NOTIFY_SOCKET")
    if not sock_path:
        return
    # abstract socket 처리
    if sock_path.startswith("@"):
        sock_path = "\0" + sock_path[1:]
    with socket.socket(socket.AF_UNIX, socket.SOCK_DGRAM) as s:
        s.connect(sock_path)
        s.sendall(msg.encode())

def watchdog_loop(interval: float) -> None:
    sd_notify("READY=1")
    while True:
        # 여기서 실제 헬스 체크 — DB/파일/임계치 등
        if health_ok():
            sd_notify("WATCHDOG=1")
        time.sleep(interval)

def health_ok() -> bool:
    # 예: OpenClaw 게이트웨이 핑
    return os.path.exists("/tmp/openclaw.pid")

if __name__ == "__main__":
    # 메인 로직과 별도 스레드로 ping
    t = threading.Thread(target=watchdog_loop, args=(20,), daemon=True)
    t.start()
    main_loop()    # 본래의 감시 루틴
```

**규칙**: `WatchdogSec=60` 이면 **그 절반(30초) 주기로 ping** 해라. 네트워크/GC로 한 번 늦어도 살아남도록.

### 6.3 launchd의 watchdog?
launchd는 systemd만큼 강력한 watchdog이 없다. **대안**:
- `KeepAlive` 만으로 crash 재시작은 됨.
- "멍 때리기" 감지는 C 자신이 **별도 파일에 mtime 갱신** → 별도 주기적 `launchd` job이 mtime 오래되면 `kickstart -k`.

---

## 7. 로그 로테이션

### 7.1 journald (Linux 기본, 가장 쉬움)

`StandardOutput=journal` (또는 생략) 로 두면 끝. 로테이션은 journald가 자동.

시스템 전역:
```bash
# /etc/systemd/journald.conf
SystemMaxUse=500M
MaxFileSec=1week
```

조회:
```bash
journalctl --user -u openclaw-c --since yesterday
journalctl --user -u openclaw-c -p err        # 에러만
journalctl --user -u openclaw-c -o json | jq .
```

### 7.2 파일로 직접 쓸 때 — `logrotate`

`/etc/logrotate.d/openclaw-c` (root 권한 필요) 또는 개인 `logrotate` cron:

```
/home/USERNAME/.local/state/openclaw-c/log/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

`copytruncate` 중요 — 데몬이 파일핸들 잡고 있을 때 안전.

### 7.3 Python에서 `RotatingFileHandler`

서비스 파일에서 로그 관리 안 하고 **앱이 직접** 로테이션:

```python
import logging
from logging.handlers import RotatingFileHandler

h = RotatingFileHandler(
    "/home/USERNAME/.local/state/openclaw-c/log/c.log",
    maxBytes=10_000_000,    # 10MB
    backupCount=7,
    encoding="utf-8",
)
h.setFormatter(logging.Formatter(
    "%(asctime)s %(levelname)s %(name)s: %(message)s"
))
logging.basicConfig(level=logging.INFO, handlers=[h])
```

**주의**: 이 방식이면 `StandardOutput=` 은 쓰지 마라. 두 경로로 쓰면 섞인다.

### 7.4 macOS — `newsyslog` 또는 자체 로테이션
macOS는 `/etc/newsyslog.d/openclaw-c.conf` 있지만 유저 경로 관리가 애매해서 **Python `RotatingFileHandler` 추천**.

---

## 8. 환경변수 / 시크릿 주입

### 8.1 `EnvironmentFile`
서비스 파일에 이미 넣었다:
```ini
EnvironmentFile=-%h/.config/openclaw-c/env
```
(`-` prefix = 파일 없어도 에러 X)

`~/.config/openclaw-c/env`:
```
ANTHROPIC_API_KEY=sk-ant-...
OPENCLAW_C_POLL_SECS=30
OPENCLAW_C_DAILY_BUDGET_USD=20
SLACK_WEBHOOK=https://hooks.slack.com/...
```

**권한 필수**:
```bash
chmod 600 ~/.config/openclaw-c/env
```
systemd는 `key=value` 만 인식. **따옴표/exporting/주석(#) 모두 해석 안 함.** 쉘스크립트처럼 쓰면 깨진다.

### 8.2 `systemd-creds` (systemd 250+, 가능하면)
하드코딩 평문 회피:
```bash
# 암호화 (호스트에 바인딩됨)
systemd-creds encrypt --name=anthropic_key - ~/.config/openclaw-c/creds/anthropic_key <<< "sk-ant-..."
```

서비스 파일:
```ini
[Service]
LoadCredentialEncrypted=anthropic_key:%h/.config/openclaw-c/creds/anthropic_key
```

앱에서 읽기: `$CREDENTIALS_DIRECTORY/anthropic_key` 경로의 파일. 메모리 상주 tmpfs, 자동 정리. **user unit은 LoadCredential 일부 제한**이 있어서 배포 전 `systemctl --user cat` 으로 실제 반영 확인.

### 8.3 launchd의 경우
plist `EnvironmentVariables`에 직접. 파일 주입은 **스크립트 wrapper**로:
```xml
<key>ProgramArguments</key>
<array>
    <string>/bin/bash</string>
    <string>-c</string>
    <string>set -a; source ~/.config/openclaw-c/env; exec ~/openclaw-c/.venv/bin/python -m watchdog_c</string>
</array>
```
macOS는 Keychain도 선택지(`security find-generic-password -s openclaw-c -w`).

---

## 9. 배포 자동화 — `setup.sh`

프로젝트 루트에 두고 한 방에 깔리게:

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_DIR="$(cd "$(dirname "$0")" && pwd)"
UNIT_DIR="$HOME/.config/systemd/user"
LOG_DIR="$HOME/.local/state/openclaw-c/log"
ENV_DIR="$HOME/.config/openclaw-c"

# 1. 디렉토리
mkdir -p "$UNIT_DIR" "$LOG_DIR" "$ENV_DIR"

# 2. venv (없으면)
if [ ! -d "$REPO_DIR/.venv" ]; then
    python3 -m venv "$REPO_DIR/.venv"
    "$REPO_DIR/.venv/bin/pip" install -U pip
    "$REPO_DIR/.venv/bin/pip" install -r "$REPO_DIR/requirements.txt"
fi

# 3. env 템플릿 (처음만)
if [ ! -f "$ENV_DIR/env" ]; then
    cat > "$ENV_DIR/env" <<'EOF'
ANTHROPIC_API_KEY=change-me
OPENCLAW_C_POLL_SECS=30
EOF
    chmod 600 "$ENV_DIR/env"
    echo "!! edit $ENV_DIR/env before starting !!"
fi

# 4. 서비스 파일 생성 (heredoc — 변수 전개는 systemd %h 쓰니까 싱글쿼트)
cat > "$UNIT_DIR/openclaw-c.service" <<EOF
[Unit]
Description=OpenClaw Outside Watchdog (C)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
Environment=PYTHONUNBUFFERED=1
EnvironmentFile=-%h/.config/openclaw-c/env
WorkingDirectory=$REPO_DIR
ExecStart=$REPO_DIR/.venv/bin/python -m watchdog_c
Restart=always
RestartSec=10
StartLimitIntervalSec=60
StartLimitBurst=5
StandardOutput=append:%h/.local/state/openclaw-c/log/out.log
StandardError=append:%h/.local/state/openclaw-c/log/err.log
SyslogIdentifier=openclaw-c

[Install]
WantedBy=default.target
EOF

# 5. 리로드 + linger + 기동
systemctl --user daemon-reload
loginctl enable-linger "$USER" || true
systemctl --user enable --now openclaw-c.service

echo "=== status ==="
systemctl --user --no-pager status openclaw-c | head -20
```

사용:
```bash
chmod +x setup.sh
./setup.sh
# env 편집 후
systemctl --user restart openclaw-c
```

macOS 버전은 `plist`를 `sed`로 USERNAME 치환 후 `launchctl bootstrap` 하는 식.

---

## 10. 흔한 함정 & 해법

| 증상 | 원인 | 해법 |
|---|---|---|
| reboot 후 C 안 올라옴 | user unit인데 linger 미설정 | `loginctl enable-linger $USER` |
| `start request repeated too quickly` | 재시작 루프로 `StartLimit` 트리거 | `StartLimitIntervalSec` 늘리거나 Burst 높임. **진짜는 코드 버그** — `journalctl -u ... -p err` 로 근본원인 보기 |
| `claude: command not found` 류 | 서비스의 `PATH`에 유저 bin 없음 | `Environment=PATH=%h/.local/bin:...` 명시 |
| `.env` 가 파싱 안 됨 | systemd `EnvironmentFile`은 `export`, 따옴표, 주석 다 안 받음 | 순수 `KEY=VALUE` 줄만 두기. `chmod 600` |
| 로그가 나오다 말다 | Python 버퍼링 | `Environment=PYTHONUNBUFFERED=1` 또는 `python -u` |
| 권한 에러(파일 못 읽음) | user unit이라도 실제 uid/gid 확인 필요 | `systemctl --user show openclaw-c -p UID,GID` / 파일 owner·mode 점검 |
| WSL2에서 `systemctl --user` "Failed to connect to bus" | systemd 비활성 or 로그인 세션 없음 | `/etc/wsl.conf` `[boot] systemd=true` + `wsl --shutdown` |
| `EnvironmentFile` 경로 `~` 안 먹음 | systemd는 `~` 전개 안 함 | `%h/` 쓰기 |
| 재시작 시 좀비 남음 | C가 자식 프로세스 fork했는데 signal forward 안 함 | `KillMode=control-group` (기본) 유지 + 앱에서 SIGTERM 핸들러로 자식 정리 |
| launchd 로드됐는데 실행 안 됨 | plist XML 문법 에러 | `plutil -lint ~/Library/LaunchAgents/com.user.openclaw-c.plist` |
| launchd throttling | 10초 안에 죽으면 10초 대기 기본 | `ThrottleInterval` 조정 / 근본 원인 수정 |
| journald가 너무 커짐 | 기본 제한 없음 | `journalctl --vacuum-size=200M` / `SystemMaxUse=` 설정 |
| C는 살았는데 일을 안 함 | "멍 때리기" — crash만 감지됨 | §6 watchdog 패턴 적용 (`WatchdogSec` + `sd_notify`) |
| root unit에서 `%h`가 `/root` | system unit은 `User=` 지정해도 `%h`는 root의 홈 | 경로를 절대경로로 쓰거나 user unit으로 전환 |

---

## 부록: 빠른 체크리스트

배포 직전에 이 순서로 확인:

```bash
# 1. 문법 검증
systemd-analyze --user verify ~/.config/systemd/user/openclaw-c.service

# 2. 실제 merged 설정
systemctl --user cat openclaw-c

# 3. 첫 기동 + 로그 보기
systemctl --user start openclaw-c
journalctl --user -u openclaw-c -f

# 4. 강제 crash 시뮬레이션 (재시작 되는지)
systemctl --user --signal=SIGKILL kill openclaw-c
# -> 10초 후 다시 active (running) 이어야 정상

# 5. reboot 생존 시험
sudo reboot
# 재로그인 없이 → systemctl --user status openclaw-c 가 active 면 linger OK
```

**배포 완료 기준**: 위 5개 모두 통과 + env 편집 후 restart 반영됨 + 14일간 `journalctl --since "14 days ago" -p err` 에 반복 에러 없음.
