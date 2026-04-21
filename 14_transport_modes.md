# 14. 에이전트 시스템 전송 모드(Transport Modes) 총람

> 목표: OpenClaw / Hermes / nanoclaw 세 하네스, 그리고 이들이 붙는 외부 플랫폼(Slack,
> Telegram, WhatsApp, Discord, MCP 서버, ACP 외부 CLI)에서 **실제로 쓰이는 모든 전송 모드**를
> 한 문서에 모은다. 자료는 로컬 study 노트들(`05`, `06`, `08b`, `09c`, `09d`, `04b1`)의 교차 정리.
> 추측은 "미명시"로 표기하고, 각 섹션 끝에 참조를 붙인다.
>
> 본 문서에서 "로컬 참조"는 `/home/nini/.claude/downloads/study/` 하위를 의미한다.
> 외부 URL은 해당 문서들에 인용된 것들을 재인용한다(본 세션에서 재fetch하지 않음).

---

## 1. 전송 모드 총람 — 개념·방향·지속성 매트릭스

### 1.1 한 장 매트릭스

| # | 모드 | 방향 | 연결 지속성 | 인증 전형 | 전형 지연 | 주요 장점 | 주요 단점 |
|---|---|---|---|---|---|---|---|
| 1 | HTTP Long Polling | 클라 → 서버 pull | 요청 단위(최대 timeout 만큼 hold) | Bearer/API key | 수백 ms ~ 수 초 | 공인 IP·HTTPS 불필요, 방화벽 친화 | 단방향, 인스턴스 1개 제약 |
| 2 | HTTP Webhook (outbound push) | 서버 → 클라 push | 각 이벤트당 짧은 요청 | HMAC/Secret/IP allowlist | ~즉시 | 서버 리소스 효율, stateless 스케일 | 공인 HTTPS 필수, 서명 검증 책임 |
| 3 | WebSocket | 양방향 full-duplex | 상주 연결(ping/pong) | 초기 HTTP Upgrade + 토큰 | 수십 ms | 저지연, 양방향 | 연결 유지 프로세스·재연결 로직 |
| 4 | Slack Socket Mode | 양방향 (WebSocket 기반) | 상주 | `xapp-` App-Level Token + `xoxb-` Bot Token | 수십 ms | 공인 URL 불필요, 개발-프로덕션 동일 | 엔터프라이즈 승인 문제, single connection |
| 5 | Server-Sent Events (SSE) | 서버 → 클라 단방향 스트림 | 상주 HTTP | 일반 HTTP 인증 + `Last-Event-ID` 재개 | ~즉시 | WebSocket보다 단순, HTTP 인프라 재활용 | 단방향, proxy 버퍼링 이슈 |
| 6 | stdio (프로세스 파이프) | 양방향 (stdin/stdout) | 프로세스 수명 동안 상주 | 프로세스 간 권한(부모가 spawn) | 수 ms | 인증 불필요·로컬 격리 용이 | 원격 불가, 로컬 한정 |
| 7 | File-based IPC | 비동기 양방향 | 없음(메시지가 파일) | 파일시스템 퍼미션 | 폴링/watch 주기에 종속 | 단순, 재시작 내성, 멀티 프로세스 | 레이스 컨디션 주의, 실시간 X(폴링 필요) |
| 8 | Local HTTP (loopback) | 요청/응답 | stateless | 토큰/소켓 퍼미션 | 수 ms | HTTP 생태계 활용 | 로컬 서비스 바인딩·포트 관리 |
| 9 | gRPC (참고) | 양방향 스트림(HTTP/2) | 상주 스트림 | mTLS/토큰 | 수 ms | 강타입 스키마 | 본 하네스군에서 직접 사용 사례 **미명시** |

### 1.2 이 문서가 다루는 관계

- **외부 채널 수신부**: (1) long polling, (2) webhook, (3)(4) WebSocket/Socket Mode.
- **브라우저/모델 스트리밍**: (5) SSE.
- **로컬 프로세스 간**: (6) stdio, (7) 파일 IPC, (8) 로컬 HTTP.
- **하네스 내부**: Hermes `gateway HTTP 서버`(webhook 수신) + session store 파일,
  OpenClaw `sessions_spawn` + 파일 기반 async, nanoclaw `GroupQueue` + `/workspace/ipc/`.

참조: `05_hermes_harness.md`, `06_harness_nanoclaw.md`, `04b1_openclaw_gateway_loop.md`.

---

## 2. HTTP Long Polling

### 2.1 원리

클라이언트가 `GET /getUpdates?timeout=30&offset=<next_id>` 같은 요청을 주기적으로
보낸다. 서버는 **새 이벤트가 있거나 timeout까지** 응답을 hold. 이벤트가 생기면 즉시
200 + payload를 내려주고, timeout이 걸리면 빈 배열이 온다. 클라이언트는 응답을 받으면
바로 다음 요청을 다시 쏜다.

즉, HTTP 요청/응답 위에 올린 **유사 푸시**. 연결은 단일 요청 수명 동안만 유지되며,
실제로는 *연이은 긴 요청의 체인*이다.

### 2.2 타임아웃 처리 & 재연결

- 보통 **timeout 30초** 정도로 요청을 쏜다(Telegram 기본 권장).
- TCP 쪽 timeout이 application timeout보다 길어야 응답이 끊기지 않는다.
- 네트워크 장애로 소켓이 죽으면 즉시 재연결. 새 요청에 가장 최근 받은 event id를 `offset`
  으로 넣어 이어받는다.

### 2.3 offset 관리 — Telegram `getUpdates` 사례

`09d_telegram_ops.md` §7.1, §12.4 기반:

- 각 update에는 단조 증가하는 `update_id`가 있다.
- 클라는 `offset = <last_update_id> + 1`로 다음 요청을 쏜다 → 서버가 그 이전 것들을 ack로 간주.
- 재시작 시 `offset`이 휘발되면 큐가 밀려 있는 동안 받은 것을 **중복 수신**하게 됨.
  → 실무 권장: 재시작 직후엔 `offset=-1`(가장 최근만 가져오기)로 시작하거나, 외부 store에
    `last_update_id`를 persist.
- 충돌 경고: 같은 토큰으로 **두 프로세스**가 동시에 `getUpdates`를 호출하면
  `409 Conflict: terminated by other getUpdates request`. long polling은 **동시 인스턴스 1개**만
  가능(§6).

### 2.4 장점

- **공인 IP 불필요.** 사내망, WSL, 노트북, Tailscale 뒤 등 어디서나 OK.
- HTTPS 인증서 관리 없음(요청만 쏘면 됨).
- 방화벽에 구멍 안 뚫어도 됨.
- 구현이 단순: HTTP client 루프 + `offset` 상태 하나.

### 2.5 단점

- 단방향(pull). 서버가 클라에게 즉시 이벤트를 밀어넣는 것이 아니라 "클라가 물어볼 때만 주는" 모델.
- 지연: timeout까지 대기, 응답 후 재요청 사이의 gap(수십 ms~)에는 이벤트가 지연될 수 있음.
- **인스턴스당 단일 연결** — HA 구성은 별도 라우터 필요.
- 에이전트 쪽이 항상 떠 있어야 하므로 서버리스(FaaS)와 궁합 나쁨.

### 2.6 이 하네스군에서의 사용

- **nanoclaw `/add-telegram`** (grammY 라이브러리) — long polling 기본.
  (`06_harness_nanoclaw.md` §3.1 "add-telegram").
- **Hermes** — `TELEGRAM_BOT_TOKEN`만 있고 `TELEGRAM_WEBHOOK_URL` 없으면 long polling.
  (`05_hermes_harness.md` §5.2, §15.3).
- **OpenClaw** — `channels.telegram.mode: long_polling | webhook` 설정값.
  기본값 및 `long_polling` 모드의 구체적인 라이브러리 구현은 **미명시**
  (`09d_telegram_ops.md` §11.1의 표기 기준).

참조: `09d_telegram_ops.md` §7, §8, §12.4; `05_hermes_harness.md` §15.3;
공식 Telegram Bot API `https://core.telegram.org/bots/api#getupdates`.

---

## 3. HTTP Webhook

### 3.1 원리

서버가 **클라이언트가 미리 등록한 URL**로 HTTPS POST를 쏜다. push 방향. 클라이언트는
**공인 HTTPS endpoint**를 띄워두고 본문을 200으로 빠르게 ack한다(3초 내 권장).

### 3.2 요구사항

- 공인 HTTPS URL (또는 Cloudflare Tunnel / ngrok / Fly.io 등 터널링).
- 유효한 TLS 인증서(체인 완결). Let's Encrypt 등.
- 서명 검증 secret (제공자별 HMAC 헤더).
- (권장) IP allowlist.

### 3.3 HMAC 검증 코드 예시 (GitHub / Slack 스타일)

다음은 GitHub Webhook의 `X-Hub-Signature-256` 검증 예시. Hermes `webhook subscribe`
플로우의 기본 가정(`05_hermes_harness.md` §5.3)에 맞춘 패턴.

```python
# HMAC-SHA256 검증: GitHub 스타일 X-Hub-Signature-256
import hmac, hashlib, os
from flask import Flask, request, abort

app = Flask(__name__)
SECRET = os.environ["HERMES_WEBHOOK_SECRET"].encode()

def verify(raw_body: bytes, sent: str) -> bool:
    # sent 예: "sha256=abcdef..."
    if not sent or "=" not in sent:
        return False
    algo, sig = sent.split("=", 1)
    if algo != "sha256":
        return False
    mac = hmac.new(SECRET, raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(mac, sig)

@app.post("/webhooks/<name>")
def hook(name):
    raw = request.get_data()  # 반드시 raw bytes 로 서명 검증
    sent = request.headers.get("X-Hub-Signature-256", "")
    if not verify(raw, sent):
        abort(401)
    # 이하 payload 처리 (idempotency key 체크 등)
    return "", 204
```

요점:
- `get_data()`로 **raw bytes**를 받아 서명. framework가 body를 재직렬화하면 해시가 깨진다.
- `hmac.compare_digest`로 constant-time 비교(타이밍 공격 방어).
- 실제 헤더명은 제공자별로 상이 (Slack은 `X-Slack-Signature` + `X-Slack-Request-Timestamp`,
  Telegram은 `X-Telegram-Bot-Api-Secret-Token`).

### 3.4 재시도·중복 방지 (idempotency)

- 제공자는 응답 비-200을 받으면 **지수 백오프로 재시도**(GitHub는 수 분~수 시간 동안 여러 번).
- 따라서 **같은 이벤트가 여러 번** 도착할 수 있다 → `event_id` 같은 unique key를 TTL 30분
  in-memory set에 보관하고 중복이면 무시.
- Slack Events API는 `event_id` + `event_time` 제공, GitHub는 `X-GitHub-Delivery`,
  Telegram Bot API는 `update_id`.

### 3.5 보안

- **서명 검증 필수**. 없으면 누구나 URL을 알아내 이벤트를 위조할 수 있음.
- 가능하면 IP allowlist(제공자의 공식 IP 범위).
- Replay 방어: timestamp 헤더(Slack: `X-Slack-Request-Timestamp`)를 확인해 5분 이상 지난 요청 거부.
- Secret은 환경변수/Secret manager에 저장. 코드/Git에 절대 커밋 금지.

### 3.6 Telegram `setWebhook` vs Hermes `hermes webhook subscribe` vs Slack Events API

| 속성 | Telegram `setWebhook` | Hermes `hermes webhook subscribe` | Slack Events API |
|---|---|---|---|
| 역할 | 봇 이벤트 수신 | 외부 시스템(GitHub 등) → Hermes 에이전트 트리거 | 봇 이벤트 수신 |
| 엔드포인트 | 사용자가 지정 | Hermes gateway `/webhooks/<NAME>` | 사용자가 지정 |
| 서명 | `secret_token` 헤더 (`X-Telegram-Bot-Api-Secret-Token`) | `--hmac-secret` → `X-Hub-Signature-256`/`X-Hermes-Signature` (정확 헤더명 **미명시**) | `X-Slack-Signature` (HMAC-SHA256) + timestamp |
| 재시도 | 200 아니면 재시도 + 반복 실패 시 일시 중단 | **미명시** | 내부 재시도 정책 존재 (`Retry-Num` 헤더) |
| 업데이트 필터 | `allowed_updates` | `--events` (GitHub event types 등) | Event Subscriptions 화면에서 체크 |
| 특이사항 | 포트 443/80/88/8443 중 하나 | payload placeholder → prompt 치환 | URL verification challenge 필요 |

(참조: `09d_telegram_ops.md` §7.2; `05_hermes_harness.md` §2.6, §5.3; `09c_slack_ops.md` §1.1)

### 3.7 운영 주의

- Telegram은 long polling과 webhook **동시 사용 불가** (`TELEGRAM_WEBHOOK_URL` 설정 시 자동 전환,
  `05_hermes_harness.md` §15.3).
- Webhook으로 바꿨는데 안 오면 `getWebhookInfo`로 `last_error_date/message` 확인
  (`09d_telegram_ops.md` §12.5).
- Slack Events API는 URL 등록 시 **challenge 응답**을 구현해야 함(`09c_slack_ops.md` §1.1).

참조: `09d_telegram_ops.md` §7.2, §12.5; `05_hermes_harness.md` §2.6, §5.3;
`09c_slack_ops.md` §1.1; `https://api.slack.com/apis/socket-mode` (비교용).

---

## 4. WebSocket

### 4.1 원리

HTTP 요청으로 시작해 `Upgrade: websocket` 헤더로 **프로토콜 전환**. 전환 이후는 TCP 위에
프레임 기반 양방향 메시지 교환. 한 연결에서 양방향으로 메시지를 자유롭게 주고받는다.

```
GET /socket HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
```

### 4.2 연결 유지 / heartbeat

- WebSocket은 **침묵 시 NAT/방화벽이 끊을 수 있음**. 그래서 ping/pong 프레임(제어 프레임)을
  30~60초 주기로 교환.
- 클라이언트가 ping에 응답 안 하면 서버가 연결 종료.
- 일부 라이브러리는 heartbeat 자동, 일부(저수준)는 수동 구현 필요.

### 4.3 재연결 백오프

- 드롭은 일상. `close` 이벤트 받으면 **지수 백오프**로 재시도: 0, 1, 2, 4, 8, … 최대 30s 상한.
- 지터(랜덤 0~수백ms)를 더해야 다중 클라이언트가 동시에 폭주하지 않음(연결 폭풍 방지).
- 재연결 후 **누락 이벤트는 대개 재전송되지 않음** → 중요한 상태는 외부 store에
  (`09c_slack_ops.md` §9.4).

### 4.4 사례

- **Slack Socket Mode** — `xapp-` 토큰으로 outbound WebSocket (§5).
- **WhatsApp (Baileys via `@whiskeysockets/baileys`)** — nanoclaw가 사용하는 라이브러리
  (`06_harness_nanoclaw.md` §3.1 "add-whatsapp"). Baileys는 WhatsApp Web 프로토콜을 그대로 말하는
  WebSocket 클라이언트.
- **Discord Gateway** — discord.js의 Intents Gateway(WebSocket). nanoclaw `/add-discord` 경로에서
  내부적으로 discord.js가 이 gateway를 쓴다(직접 명시 **미명시**; 관례).
- **OpenClaw 채널 어댑터** — "대부분 WebSocket, 일부 polling"이라고만 명시
  (`04b1_openclaw_gateway_loop.md` §2.1; 구체적 메커니즘은 **미명시**).

### 4.5 장점

- 저지연 양방향 — 봇이 서버 측에서 사용자에게 즉시 이벤트 밀어넣기 가능.
- HTTP 인프라(프록시/CDN)와도 어느 정도 호환.

### 4.6 단점

- 상주 프로세스 필요 → 서버리스 부적합.
- 각 연결이 서버 메모리를 잡음(대규모 클라에서 부담).
- 재연결/heartbeat/중복 제거 등 **클라 책임이 많음**.

참조: `09c_slack_ops.md` §1, §9.4; `06_harness_nanoclaw.md` §3.1 "add-whatsapp";
`04b1_openclaw_gateway_loop.md` §2.1.

---

## 5. Slack Socket Mode 심화

### 5.1 개요 (왜 "Slack 특화 WebSocket"인가)

Socket Mode는 Slack이 제공하는 **WebSocket 기반 이벤트 수신 모드**. 봇 프로세스가 Slack으로
**outbound WebSocket**을 먼저 열고 그 위로 이벤트가 내려온다.
(`09c_slack_ops.md` §1.2)

### 5.2 토큰 2종 분리

`09c_slack_ops.md` §2 기반:

- `xoxb-` **Bot Token** — `chat.postMessage`, `files.upload`, `reactions.add` 등
  **API 호출** 용도. Scope에 의해 능력이 결정됨.
- `xapp-` **App-Level Token** — **Socket Mode WebSocket 연결**을 여는 전용 토큰.
  Scope: `connections:write` (필수).

구분 비유: "xoxb는 봇이 말하는 열쇠, xapp은 Slack의 문을 여는 열쇠".

환경변수 관례:

```
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
```

세 하네스(OpenClaw/Hermes/nanoclaw) 모두 이 이름을 기본으로 가정
(`09c_slack_ops.md` §2.3, §10).

### 5.3 내부 구조: Bolt → WebSocket → Slack Events

```
Slack Events (app_mention, message.im, reaction_added, …)
        │
        ▼  (WebSocket frame)
┌──────────────────────────────────┐
│ Slack Edge (Socket Mode 서버)     │
└──────────────┬───────────────────┘
               │ WebSocket (outbound from bot)
               ▼
┌──────────────────────────────────┐
│ Bolt SocketModeHandler           │ ← xapp- 로 핸드셰이크
│   - 자동 재연결/heartbeat         │
│   - 라우터/미들웨어                │
└──────────────┬───────────────────┘
               │ 데코레이터 dispatch
               ▼
   @app.event("app_mention") etc.
               │
               ▼
   WebClient(xoxb-) → chat.postMessage
```

`09c_slack_ops.md` §9.1 기반:
- Bolt SocketModeHandler가 WebSocket 핸드셰이크·재연결·heartbeat·라우팅 전반을 처리.
- 저수준으로 짜려면 `slack_sdk.socket_mode.SocketModeClient`(Python) 또는
  `@slack/socket-mode`(JS).

### 5.4 Events API (webhook)와의 차이 — 언제 뭐 쓰나

`09c_slack_ops.md` §1.1~§1.4 매트릭스 그대로:

| 상황 | 권장 |
|---|---|
| 로컬 / 홈서버 / WSL | **Socket Mode** |
| VPS·클라우드 + 공개 URL | Events API |
| 서버리스(FaaS) 트리거 | Events API |
| 항상 떠 있는 데몬 (Hermes daemon, nanoclaw worker) | **Socket Mode** |
| 레거시 RTM | 사용 금지 |

### 5.5 방화벽 뒤에서 그대로 돌아가는 이유

봇이 **outbound** WebSocket을 먼저 연다 → 대부분의 방화벽은 outbound 443을 허용 →
별도 구멍 없이 양방향 이벤트 교환 가능. 반면 Events API는 **inbound** POST를 받아야 해서
공인 URL + 포워딩이 필요하다.

### 5.6 장단점

**장점**
- 공인 IP·HTTPS 불필요.
- `ngrok` 불필요. 개발-프로덕션 동일 코드.
- URL verification challenge 불필요(연결 자체가 인증).

**단점**
- 영구 연결 유지 프로세스 필요 → 서버리스 부적합.
- Enterprise Grid에서 Socket Mode 승인이 막히거나 scope 차단 (`09c_slack_ops.md` §11.2).
- 앱당 동시 WebSocket은 사실상 1개 권장 (`09c_slack_ops.md` §10.4) — 멀티 프로세스면 앱을 분리.
- 이벤트 중복 수신 가능(재연결 윈도우) → `event_id` 기반 dedupe (§11.4).

### 5.7 하네스별 연결 방식

`09c_slack_ops.md` §10 기반:

- **OpenClaw** — `channels.slack.mode: socket` + `bot_token_env`, `app_token_env`.
- **Hermes** — `.env`에 `SLACK_BOT_TOKEN` / `SLACK_APP_TOKEN`, `hermes-slack-bridge` 데몬이 WebSocket 연결.
- **nanoclaw** — `/add-slack` 스킬이 매니페스트 + `.env` + `doctor --slack` 자동화.

참조: `09c_slack_ops.md` §1, §2, §9, §10, §11; `https://api.slack.com/apis/socket-mode`.

---

## 6. Long polling vs Webhook 비교 (Telegram 기준)

### 6.1 결정 트리

```
공인 HTTPS endpoint 있나?
  └── yes ─▶ 다중 인스턴스 / HA 필요하나?
  │           ├── yes ─▶ Webhook + 로드밸런서
  │           └── no  ─▶ Webhook (단일 서버)
  └── no  ─▶ Long polling
```

`09d_telegram_ops.md` §7.3 매트릭스:

| 상황 | 권장 |
|---|---|
| 로컬 개발 / 노트북 | long polling |
| 단일 VPS, 안정 배포 | webhook |
| 여러 인스턴스 HA | webhook + 로드밸런서 |
| 일시적 실험 | ngrok + webhook 또는 long polling |
| Edge (Cloudflare Worker 등) | webhook |

### 6.2 하이브리드 패턴

- **개발**: long polling (공인 URL 불필요, 디버깅 쉬움).
- **프로덕션**: webhook (지연 낮음, 리소스 효율).
- 코드는 같고 **런타임에서 토큰/URL 둘 중 어느 게 있는가에 따라 분기**.
- Hermes는 이 패턴을 채택: `TELEGRAM_WEBHOOK_URL`이 있으면 webhook, 없으면 long poll
  (`05_hermes_harness.md` §5.2, §15.3).

### 6.3 비용·리소스

- **Webhook**이 서버 자원이 덜 든다 — 이벤트 있을 때만 요청 처리.
- **Long polling**은 클라이언트당 한 connection이 항상 열려 있고 timeout마다 재요청 → 연결 풀/소켓 유지 비용.
- 그러나 **Telegram 서버 부담**은 webhook 쪽이 조금 더(각 클라에 POST 보내는 정책 필요).
- 개별 개발자 기준에서 돈 문제는 거의 없음 — 방화벽/인증서 가용성이 결정변수.

### 6.4 충돌

두 모드 **동시 사용 불가**. `setWebhook` 상태에서 `getUpdates` 호출하면 `409 Conflict`.
역도 마찬가지. `09d_telegram_ops.md` §12.4, `05_hermes_harness.md` §15.3 참조.

참조: `09d_telegram_ops.md` §7; `05_hermes_harness.md` §5.2, §15.3;
`https://core.telegram.org/bots/api#getupdates`,
`https://core.telegram.org/bots/api#setwebhook`.

---

## 7. Server-Sent Events (SSE)

### 7.1 원리

- HTTP 1회 요청 → 서버가 `Content-Type: text/event-stream`으로 **무제한 응답 스트림** 유지.
- 응답 본문은 `data: ...\n\n` 포맷의 반복.
- 브라우저 API `EventSource`가 네이티브. 자동 재연결 포함.
- 방향은 **서버 → 클라 단방향**. 클라가 서버에 보내려면 별도 HTTP POST.

### 7.2 WebSocket 대비 단순함

- HTTP만 쓰므로 프록시/인증/방화벽 인프라 재활용 쉬움.
- 프레임 프로토콜 없음 — 텍스트 라인 기반.
- 단방향이므로 양방향이 필요하면 SSE(수신) + HTTP POST(송신) 조합.

### 7.3 재연결 — `Last-Event-ID`

- 스트림이 끊기면 클라가 마지막 수신 이벤트의 `id`를 `Last-Event-ID` 헤더에 실어 재요청.
- 서버는 이 id부터 이어서 내려줌(구현자가 책임).
- WebSocket의 "재연결 = 처음부터"와 달리 SSE는 resumability가 프로토콜 레벨.

### 7.4 MCP remote 서버 + Anthropic streaming

`08b_mcp_server.md` §1.4 기반:

> MCP transport는 두 가지: **stdio**와 **Streamable HTTP**. Streamable HTTP는 POST로
> client→server 메시지를 보내고, 스트리밍이 필요하면 **SSE**를 사용한다.

즉 MCP의 원격 전송은 SSE 위에 JSON-RPC를 흘린다. `08b_mcp_server.md`는 "Streamable HTTP"를
"SSE 대체 중"이라고 서술 — 최신 MCP 스펙은 **하나의 `Streamable HTTP` 엔드포인트**에서
`Accept: text/event-stream`일 때 SSE를 켜는 방식으로 통합되는 흐름
(정확한 프로토콜 세부는 `https://modelcontextprotocol.io/specification/latest` 참조).

Anthropic API의 streaming response도 **SSE**로 내려온다(공통 관례). 본 study 노트에는 명시적
URL은 없으나 업계 표준.

### 7.5 함정

- 일부 HTTP proxy/로드밸런서가 응답을 **버퍼링**해 이벤트가 배치로 묶임 → `X-Accel-Buffering: no`
  (nginx) 같은 헤더나 플러시 설정 필요.
- 브라우저 `EventSource`는 **cross-origin credential 전송**에 제한. 토큰은 query로 내리거나
  CORS 설정.

참조: `08b_mcp_server.md` §1.4; `https://modelcontextprotocol.io/docs/concepts/transports`.

---

## 8. MCP 전송 모드 3가지

MCP 스펙은 데이터 레이어(JSON-RPC 2.0)와 전송 레이어를 분리한다. 전송은 아래 3가지:
(`08b_mcp_server.md` §1.4)

### 8.1 stdio

- 로컬 자식 프로세스. 부모가 spawn하고 stdin/stdout으로 JSON-RPC.
- **기본 / 가장 안전**. 네트워크 오버헤드 없음. 원격 공격 표면 제로.
- Claude Code / Claude Desktop / VS Code / Cursor 모두 stdio MCP를 우선 지원.

### 8.2 HTTP + SSE (구형 / 공존기)

- 원격 MCP 서버. 클라 → 서버는 POST, 서버 → 클라는 **SSE** 이벤트.
- 인증: Bearer token / API key / OAuth (MCP는 OAuth 권장).
- `08b_mcp_server.md` §1.4의 Streamable HTTP 기술이 여기 해당.

### 8.3 Streamable HTTP (최신, SSE 대체 방향)

- 단일 엔드포인트에서 HTTP 요청을 처리하고, 필요 시 SSE 스트림을 반환하도록 통합된 방식.
- `08b_mcp_server.md`는 "SSE 대체 중" 서술. 본 세션에서 **스펙 최신 상태는 재확인 권장** (미명시).

### 8.4 세팅 예시

**stdio 서버 (FastMCP)**:

```python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("Demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    return a + b

if __name__ == "__main__":
    mcp.run()  # 기본 transport=stdio
```

**HTTP 서버(Streamable HTTP)**:

```python
mcp.run(transport="streamable-http")
```

**클라이언트(Claude Code `.mcp.json`) — stdio**:

```json
{
  "mcpServers": {
    "c_tools": {
      "command": "python",
      "args": ["-m", "c_tools_mcp"],
      "env": {"OPENCLAW_HOME": "/home/nini/.openclaw"}
    }
  }
}
```

참조: `08b_mcp_server.md` §1, §2, §6; `https://modelcontextprotocol.io/docs/concepts/transports`.

---

## 9. stdio IPC (프로세스 파이프)

### 9.1 개요

부모 프로세스가 자식을 `spawn`하면서 stdin/stdout을 **파이프**로 연결. 자식 입장에서
- **stdin**: 입력 채널(프로토콜 메시지 수신).
- **stdout**: 출력 채널(프로토콜 메시지 송신).
- **stderr**: 로그/디버그 전용.

```
[parent/host] ── stdin  ──▶ [child/MCP server]
[parent/host] ◀── stdout ── [child/MCP server]
                            [child] ──stderr──▶ logs
```

### 9.2 Claude Code ↔ MCP 서버의 기본

`08b_mcp_server.md` §4 기반:
- Host가 `mcpServers[*].command` + `args`로 자식 spawn.
- 자식은 **stdout에 print 금지** — JSON-RPC 프레임을 깬다. 로그는 **반드시 stderr**.
  (§8.2 "절대 `print()`을 쓰지 말 것").
- 메시지는 newline-delimited JSON(SDK 구현상; 스펙 정확 프레이밍은 `/specification/latest/basic/transports` 참조).

라이프사이클:
1. `initialize` request/response 교환.
2. `notifications/initialized` → 정상 동작 시작.
3. `tools/list`, `tools/call` 등 교환.
4. stdin EOF 또는 프로세스 kill → 연결 종료.

### 9.3 OpenClaw ACP 세션의 외부 CLI (Codex 등)

- OpenClaw의 `type: "acp"` binding은 외부 CLI(Codex, Claude Agent 등)를 **자식 프로세스**로
  spawn해서 ACP(Agent Communication Protocol — 본 study에 상세 없음, **미명시** 구조) stdio로 연결.
- `acp.maxConcurrentSessions: 8` (기본) — ACP 세션 상한
  (`04b1_openclaw_gateway_loop.md` §1.6).
- 라우팅 tier 밖의 별도 identity로 해결(§1.5 "exact conversation identity").

### 9.4 nanoclaw 컨테이너 agent-runner stdin JSON

`06_harness_nanoclaw.md` §2, §6.3 기반:
- 컨테이너 entrypoint: `node /tmp/dist/index.js < /tmp/input.json`.
- 호스트 → 컨테이너로 **stdin JSON** 1개:
  ```json
  {
    "prompt": "...",
    "chatJid": "...",
    "isMain": false,
    "secrets": {},
    "groupFolder": "whatsapp_family-chat",
    "sessionId": "...",
    "resumeAt": "latest"
  }
  ```
- 컨테이너는 Claude Agent SDK `query()` 루프를 돌고, **stdout 센티넬**로 결과 반환:
  ```
  ---NANOCLAW_OUTPUT_START---
  {...json...}
  ---NANOCLAW_OUTPUT_END---
  ```

즉 nanoclaw의 호스트-컨테이너 간 1회성 I/O도 전형적인 **stdio IPC** 패턴이지만, 메시지 수명이
stdin 1개 / stdout 1개 응답으로 한정된 **one-shot 모델**이다(MCP의 지속 세션과 다름).

### 9.5 장점

- 인증 불필요 — 부모가 spawn하는 순간 이미 신뢰 경계 안.
- 컨테이너/namespace로 격리 쉬움(네트워크 없이도).
- 원격 공격 표면 zero — 로컬이니까.

### 9.6 단점

- 로컬 한정. 원격 서버엔 못 씀(그때는 HTTP+SSE 또는 Streamable HTTP).
- 부모-자식 관계 필요 → 독립 서버로 운용하기 어려움.

참조: `08b_mcp_server.md` §4, §8; `06_harness_nanoclaw.md` §2, §6.3;
`04b1_openclaw_gateway_loop.md` §1.6.

---

## 10. File-based IPC (ARCHITECTURE의 B↔A↔C 통신)

### 10.1 원리

메시지를 **파일**로 표현. Producer가 디렉터리에 파일을 atomic write하고, Consumer가 폴링
또는 watch로 감지해 처리한다.

**Atomic write 관용구**:
```
temp = dir/.tmp-<rand>
write(temp, payload)
fsync(temp)
rename(temp, dir/<ts>-<rand>.json)   # POSIX rename은 atomic
```

rename이 atomic이므로 Consumer가 부분 파일을 읽는 race가 없다.

### 10.2 nanoclaw — `/workspace/ipc/input/<ts>-<rand>.json`

`06_harness_nanoclaw.md` §4.4 기반:

```
GroupQueue.sendMessage(groupJid, text):
  main 컨테이너 활성 시 `/workspace/ipc/input/<ts>-<rand>.json`
  temp 파일에 쓴 뒤 rename (atomic)
```

추가로:
- `closeStdin(groupJid)` — `_close` 센티넬 파일로 에이전트 정상 종료 신호.
- IPC 워처 `startIpcWatcher` — `data/ipc/<folder>/tasks/*.json` 감시
  (`06_harness_nanoclaw.md` §6.7).
- 컨테이너 내부 MCP 서버(`ipc-mcp-stdio.ts`)의 툴 호출이 `/workspace/ipc/tasks/<ts>.json`으로
  **직렬화** → 호스트 워처가 읽어 DB 반영 (§6.3).

디렉터리 레이아웃:
```
data/ipc/<folder>/
  ├── messages/   # 메시지 큐
  ├── tasks/      # 스케줄된 task
  └── input/      # 에이전트로 들어가는 메시지
```

### 10.3 OpenClaw — `shared/tasks/*.md`, `sessions_spawn`

`04b1_openclaw_gateway_loop.md` + `01`/`08b` 참조. 본 스터디 세트의 축약:
- 다른 에이전트에게 작업을 넘길 때 `shared/` 디렉터리의 markdown 파일을 던진다(파일 기반 async).
- `sessions_spawn` 도구로 동일 agent 내 부 세션 생성. 세션 스토어는
  `~/.openclaw/agents/<agentId>/sessions/sessions.json`
  (`04b1_openclaw_gateway_loop.md` §1.1 Step B).
- 파일 기반 async 패턴 A~D (C 에이전트가 감시 → 결과 pickup) — 01 참조.

### 10.4 Hermes — session store 파일

`05_hermes_harness.md` §1에 `~/.hermes/` 전체 트리. session store, memory, webhook 정의, cron 정의가
모두 디스크 파일. 프로세스 재시작에 살아남음.

### 10.5 장점

- **단순** — 어떤 언어든 파일 I/O만 있으면 됨.
- **비동기** — Producer가 쓰고 떠나면 됨. Consumer가 나중에 읽어도 OK.
- **재시작 내성** — 프로세스 죽어도 파일은 남음. Consumer 복구 시 이어서 처리.
- **멀티 프로세스** — 하나의 큐 디렉터리를 여러 워커가 소비 가능(파일별 lock 필요).
- **디버깅 쉬움** — 큐 상태를 `ls`로 직접 확인 가능.

### 10.6 단점

- 실시간 아님 — 폴링 주기(`IPC_POLL_INTERVAL=1000ms`가 nanoclaw 기본,
  `06_harness_nanoclaw.md` §...) 만큼 지연.
- **레이스 컨디션** — Consumer 2개가 같은 파일을 읽을 수 있음. 파일 rename(claim) 또는
  fcntl lock으로 해결.
- 오래된 파일 누적 관리(청소 cron 필요).
- OS별 rename/sync 보장 차이(Linux POSIX는 견고, Windows는 제약 존재).

### 10.7 inotify / fswatch로 근실시간

- Linux `inotify` 또는 `fswatch`(macOS)로 디렉터리 생성 이벤트 감시.
- 폴링 없이 **수십 ms** 이내 반응.
- nanoclaw IPC 워처의 실제 구현 방식(폴링인지 inotify인지)은 **미명시**. 상수 `IPC_POLL_INTERVAL=1000`
  (`06_harness_nanoclaw.md` §... env 표)만 명시되어 있어, 기본은 **폴링**으로 추정.

참조: `06_harness_nanoclaw.md` §2.3, §4.4, §6.3, §6.7; `04b1_openclaw_gateway_loop.md` §1.1;
`05_hermes_harness.md` §1.

---

## 11. 하네스별 전송 모드 정리 표

각 셀은 "이 하네스가 이 기능을 어떻게 연결하는가". 세 문서(`05`, `06`, `09c`, `09d`, `04b1`)
교차 요약. 본 study 세트에서 확인 안 된 항목은 "미명시".

| 기능 | OpenClaw | Hermes | nanoclaw |
|---|---|---|---|
| Slack 수신 | `channels.slack.mode: socket | events` (§5.6의 `09c` §10.1). `socket` 권장. | `SLACK_BOT_TOKEN`+`SLACK_APP_TOKEN` → `hermes-slack-bridge` WebSocket (Socket Mode) (`05` §5.1). Events API 모드 지원 여부 **미명시**. | `/add-slack` 스킬 → Socket Mode (`06` §3.1 "add-slack", `09c` §10.2). |
| Telegram 수신 | `channels.telegram.mode: long_polling | webhook` (`09d` §11.1). 기본 **미명시**. | long poll 기본, `TELEGRAM_WEBHOOK_URL` 설정 시 webhook 전환 (`05` §5.2, §15.3). | `/add-telegram` → grammY long polling (`06` §3.1 "add-telegram"). |
| WhatsApp 수신 | 본 study에 WhatsApp 어댑터 상세 **미명시** — `04b1` §2.2에 `whatsapp` provider 언급 수준. | Hermes 문서 §5.1의 "delivery platforms"에 `whatsapp` 존재 — 구현 방식 **미명시**. | **WebSocket (Baileys `@whiskeysockets/baileys`)** via `/add-whatsapp` (`06` §3.1). |
| Discord 수신 | `04b1` §2.2의 `channels.discord` — WebSocket 기반 추정, 구체 **미명시**. | 지원 플랫폼 목록에 `discord` 존재 (`05` §5.1). 상세 **미명시**. | `/add-discord` — discord.js gateway(WebSocket) 관례, 직접 명시 **미명시**. |
| 외부 webhook 수신 | `channels.webhook`(범용) — 본 study에 상세 **미명시**. | `hermes webhook subscribe <NAME>` → gateway HTTP `/webhooks/<NAME>` (`05` §2.6, §5.3). HMAC-SHA256 옵션. | 본 study에 **미명시**. |
| MCP 서버 연결 | `mcpServers` in openclaw.json (추정 — `08b` §6.2). stdio. | stdio MCP (`08b` §6.1 일반). Hermes 고유 설정 키 **미명시**. | 컨테이너 내부 `nanoclaw` MCP(`ipc-mcp-stdio.ts`) stdio (`06` §6.3). |
| ACP (외부 CLI) | `type: "acp"` binding, `acp.maxConcurrentSessions: 8` (`04b1` §1.5, §1.6). stdio. | 지원 여부 **미명시** (본 study에서 확인 못 함). | 지원 여부 **미명시**. |
| 에이전트 간 통신 | `sessions_spawn` + `shared/` 파일 (01 참조). | subagent + Honcho (`05` 본문 언급, 구체 **미명시**). | `GroupQueue` + `/workspace/ipc/` 파일 + IPC 워처 (`06` §4.4, §6.7). |

추가 포인트:
- **범용 webhook 수신**: Hermes가 유일하게 표준화된 CLI(`hermes webhook subscribe`)를 제공.
- **SSE 수신부**: 세 하네스 중 누구도 SSE를 **직접 클라이언트로 소비**하는 사례는 명시되지 않음 —
  MCP remote 서버 쪽(§8)에서만 등장.

---

## 12. ARCHITECTURE에 맞는 전송 설계

### 12.1 채널별 설계 원칙

- **Slack은 팀 가시성** — 여러 사람이 봇을 보게 됨 → Socket Mode로 공개 URL 노출 최소화.
  Enterprise Grid가 아니라면 Socket Mode가 Dev/Prod 동일 코드로 운용 최단 경로
  (`09c_slack_ops.md` §1.4).
- **Telegram은 개인 DM** — 혼자 또는 소수 채팅. 개발은 long polling, 프로덕션은 webhook.
  운영자가 공인 HTTPS 인프라를 이미 가진 경우에만 webhook으로 이동 (`09d_telegram_ops.md` §7.3).
- **WhatsApp**은 Baileys(WebSocket) 외 대안 없음. `store/auth/` 약 20일 만료 → 재연결 플로우 필요
  (`06_harness_nanoclaw.md` §9.6).
- **Discord**는 WebSocket gateway 권장. Webhook은 채널 알림 송신용(수신 X).

### 12.2 B/A/C 구성에서의 권장 전송

(ARCHITECTURE의 B = Backend Agent, A = Application 에이전트들, C = Control/감시 에이전트.
본 study 세트의 `01_openclaw_core.md`, `04b1_openclaw_gateway_loop.md` 맥락.)

| 링크 | 권장 전송 | 이유 |
|---|---|---|
| C ↔ OpenClaw (감시) | 파일 IPC (`shared/tasks`) + `openclaw health --json` 폴링 | 재시작 내성, 명시적 상태 확인 |
| C → 사람 직통 알림 | Slack webhook (또는 DM via Bot Token) | 긴급 push, 공용 로그 |
| B ↔ A (세션 간) | OpenClaw `sessions_spawn` + `shared/` 파일 | 병렬 세션, async 회수 |
| A ↔ 사용자 (DM) | Telegram long polling (개발) / webhook (프로덕션) | 환경별 분기 |
| A ↔ 팀 | Slack Socket Mode | 팀 가시성, 채널 스레드 |
| A ↔ MCP 도구 | stdio | 로컬 격리, 인증 불요 |

### 12.3 메시지 폴링 주기 튜닝

nanoclaw 상수(`06_harness_nanoclaw.md` §...):
- `POLL_INTERVAL=2000ms` — 메시지 폴링.
- `SCHEDULER_POLL_INTERVAL=60000ms` — 스케줄러.
- `IPC_POLL_INTERVAL=1000ms` — IPC 워처.

OpenClaw channel health(`04b1_openclaw_gateway_loop.md` §1.3):
- `channelHealthCheckMinutes=5`
- `channelStaleEventThresholdMinutes=30`
- `channelMaxRestartsPerHour=10`

이 값들이 **실시간성과 CPU 부하의 trade-off 지점**. 공격적으로 줄이면 체감 지연↓, CPU↑.

---

## 13. 전송별 함정·보안

### 13.1 Webhook

- 공개 endpoint가 공격 표면. **signature 검증 필수**(§3.3).
- **재시도로 인한 중복 처리** → `event_id` dedupe 필수.
- HTTPS 인증서 체인 누락이 흔한 실패 원인(`09d_telegram_ops.md` §12.5).
- `.env`에 secret 누출 방지. 퍼미션 `600`.

### 13.2 Long polling

- 재시작 시 **offset 유실**로 큐가 쌓였던 것을 중복 처리 → 재시작 직후 `offset=-1`(최신부터) 정책 권장
  (`09d_telegram_ops.md` §2).
- 같은 토큰으로 두 프로세스가 동시 polling하면 `409 Conflict` (§2.3, `09d` §12.4).
- 토큰 revoke 시 즉시 `invalid_auth` — health ping 필수.

### 13.3 WebSocket

- **재연결 폭풍** 주의. `close`가 동시에 많이 발생하면 모든 클라가 동시에 재연결 시도 → 서버·rate limit 재타격.
  지터로 분산.
- heartbeat 실패 → 연결 dead 감지 → 재연결 트리거.
- 누락 이벤트 재전송 없음 → 상태는 외부 store에.

### 13.4 Socket Mode

- Enterprise 승인 이슈(`09c_slack_ops.md` §11.2).
- 이벤트 중복(재연결 윈도우) → `event_id` dedupe (§11.4).
- `refresh_requested` disconnect는 정상 → 자동 재연결 필요.
- 앱당 WebSocket 1개 권장 — 프로세스 여러 개면 앱 분리(§10.4).

### 13.5 SSE

- Proxy 버퍼링 이슈(`X-Accel-Buffering: no` 또는 per-chunk flush).
- `Last-Event-ID` 서버 구현 안 되면 재연결 시 처음부터 → 중복.

### 13.6 stdio MCP

- **stdout에 print 금지** — JSON-RPC 프레임 깨짐(`08b_mcp_server.md` §8.2).
- 로그는 stderr, stdout은 프로토콜 전용.
- 자식이 hang되면 부모가 timeout + kill 해야 함. MCP 스펙 자체에는 timeout 규정 **미명시**.

### 13.7 파일 IPC

- **Atomic rename 필수** — 부분 파일 읽기 방지 (§10.1).
- 동일 파일을 두 Consumer가 읽는 race → rename-on-claim 또는 fcntl lock.
- 오래된 파일 누적 — 주기적 청소(TTL 기반).
- 재시작 시 "이미 처리된 파일"을 다시 처리하지 않도록 processed 마커 또는 archive 디렉터리.

---

## 14. 디버깅 도구

### 14.1 WebSocket

- **websocat** — CLI WebSocket 클라이언트. 서버에 직접 connect해 프레임 확인.
  ```
  websocat -v wss://example.com/socket
  ```
- **wscat** — Node 기반 동일 목적 CLI.
- Chrome/Firefox DevTools → Network → "WS" 탭으로 프레임 덤프.

### 14.2 HTTP (webhook/SSE)

- **curl --no-buffer** — SSE 스트림 확인.
  ```
  curl -N -H "Accept: text/event-stream" https://example.com/stream
  ```
- **ngrok / Cloudflare Tunnel** — 로컬 개발 서버에 공인 URL 붙여 webhook 수신.
- **Postman / hurl / httpie** — webhook payload 재현.

### 14.3 패킷 캡처

- `tcpdump -i any -A port 443` — 페이로드 확인 (TLS 안이라 내용은 안 보이지만, 타이밍/크기로 감만).
- TLS 내부까지 보려면 SSLKEYLOGFILE + Wireshark.

### 14.4 Slack / Telegram 전용

- **Slack**: App 설정 → Socket Mode → "Socket Mode tester" (`09c_slack_ops.md` §11.4 암시). 연결 직접 테스트.
  `auth.test` API로 토큰 유효성 확인.
- **Telegram**: `getMe`, `getWebhookInfo`로 현재 모드/최근 에러 확인
  (`09d_telegram_ops.md` §12.5, §13).

### 14.5 MCP

- **MCP Inspector** — `npx @modelcontextprotocol/inspector python -m c_tools_mcp`
  (`08b_mcp_server.md` §8.1). UI에서 `tools/list`, `tools/call` 수동 호출.
- **수동 JSON-RPC 테스트**:
  ```
  echo '{"jsonrpc":"2.0","id":1,"method":"initialize",...}' | python -m c_tools_mcp
  ```
  (§8.4)

### 14.6 파일 IPC

- `inotifywait -m dir/` — 디렉터리 이벤트 스트림.
- `ls -la` + `stat` — 파일 mtime/ctime으로 순서 확인.
- 비어 있을 때 문제: **퍼미션** 또는 **경로 오탈자** 대부분 (§9.3 nanoclaw 셋업 참고).

---

## 15. 성능·스케일

### 15.1 WebSocket

- Long-lived connection → **서버 메모리 per client**. C10K 이상에서 epoll/io_uring 튜닝 필요.
- 재연결 폭풍 ↔ 회복력. 백오프 + 지터 + 서버 쪽 admission control.
- 상태 유지 필요 → 세션 스티키니스(특정 LB 인스턴스에 붙어야). 멀티 프로세스면 세션 전파 계층 추가.

### 15.2 Webhook

- **Stateless** — 이벤트 각자가 독립. 로드밸런서 뒤로 워커를 얼마든지 늘림.
- 재시도/중복이 내재되어 있어 at-least-once → 멱등 설계 필수.
- 인증서 만료, URL 변경 시 재등록 필요.

### 15.3 Long polling

- 클라이언트당 **항상 한 connection** 열림. 모바일이면 배터리.
- Telegram은 단일 인스턴스 제약이 있어 수평 확장이 webhook보다 어려움.
- 빠른 응답을 원하면 timeout을 짧게(5~10s) 하되, 서버 부하 커짐.

### 15.4 하이브리드

- 메시지: WebSocket(실시간 UX).
- 이벤트 알림: Webhook(스케일 + 서버리스).
- 내부 명령: stdio/파일 IPC(로컬 격리).

### 15.5 레이트 리밋·버퍼 설계

- Slack `chat.postMessage` ~1 msg/channel/sec + 글로벌 Tier 한도(`09c_slack_ops.md` §8).
- Telegram chat당 1 msg/sec, 글로벌 30 msg/sec, 그룹 bulk 20/min(`09d_telegram_ops.md` §8).
- 프로듀서/컨슈머 사이에 **per-channel 토큰 버킷**을 두고 FIFO 큐로 드레인(§8.4).

### 15.6 nanoclaw `GroupQueue` 예

`06_harness_nanoclaw.md` §4.4:
- `activeCount ≤ MAX_CONCURRENT_CONTAINERS` (기본 5).
- `MAX_RETRIES=5`, `BASE_RETRY_MS=5000`, 지수 백오프.
- 그룹별 상태 머신(active / idleWaiting / runningTaskId / pendingMessages / ...).
- 셧다운 시 **활성 컨테이너는 죽이지 않음** — `--rm` + IDLE_TIMEOUT/CONTAINER_TIMEOUT에 자연 종료.

이런 패턴을 외부 채널 adapter 단에도 유사하게 적용 가능(채널당 워커 + 전역 동시성 상한).

---

## 16. 미명시 / 재확인 필요 항목

본 study 세트로는 확정되지 않은 항목을 모아둔다.

- **OpenClaw `channels.telegram.mode` 기본값** — `long_polling`/`webhook` 중 어느 쪽이 기본인지 문서 범위 밖.
- **OpenClaw WhatsApp 어댑터 구현 세부** — WebSocket인지 MTProto-equiv인지, Baileys 사용 여부.
- **OpenClaw Discord streaming 기본값** — `04b1` §3.4에 "progress는 partial로 매핑"만 명시.
- **Hermes webhook HMAC 헤더 정확한 이름** — `X-Hub-Signature-256` vs `X-Hermes-Signature`
  (`05_hermes_harness.md` §15.x).
- **Hermes의 Events API 지원 여부** — 본 study엔 Socket Mode만 언급됨.
- **nanoclaw IPC 워처가 inotify를 쓰는지 polling만 쓰는지** — `IPC_POLL_INTERVAL=1000` 상수만 명시.
- **MCP Streamable HTTP vs HTTP+SSE 현재 권장** — `08b` §1.4는 "SSE 대체 중" 서술. 스펙 최신 상태는
  `https://modelcontextprotocol.io/docs/concepts/transports`에서 재확인.
- **ACP 프로토콜 자체의 전송 프레이밍** — OpenClaw가 ACP를 stdio로 쓴다는 것만 명시, 메시지 포맷 미상.
- **OpenClaw 채널 어댑터별 outbound rate limit 수치** — `04b1` §2.4가 "숫자로 고정돼 있지 않음"이라 명시.
- **Telegram local bot API server 2GB 상한 vs Bot API 공용 20/50MB** — `09d` §9 참조.

---

## 17. 체크리스트 — 전송 모드 선택

### 17.1 외부 채널 수신

- [ ] 공인 HTTPS endpoint가 있나?
  - 예 → webhook 우선.
  - 아니요 → long polling 또는 Socket Mode(Slack).
- [ ] 데몬 프로세스를 상시 돌릴 수 있나?
  - 예 → WebSocket 기반 (Socket Mode / Baileys / Discord Gateway) OK.
  - 아니요 (FaaS) → webhook.
- [ ] HA 필요?
  - 예 → webhook + LB.
  - 아니요 → 단일 인스턴스 long polling도 OK.
- [ ] 엔터프라이즈 Slack?
  - Events API가 승인 받기 쉬울 수 있음 (Socket Mode 반려 가능 `09c` §11.2).

### 17.2 로컬 프로세스 간

- [ ] 부모가 자식을 spawn하나?
  - 예 → stdio MCP / ACP.
  - 아니요 → 파일 IPC 또는 로컬 HTTP.
- [ ] 재시작 내성이 중요한가?
  - 예 → 파일 IPC (atomic rename).
  - 아니요 → stdio로 간결하게.
- [ ] 실시간성?
  - ~1s 이내면 → inotify/fswatch + 파일 IPC.
  - 더 빨라야 → stdio 또는 local HTTP(Unix socket).

### 17.3 스트리밍

- [ ] 서버 → 클라 단방향?
  - 예 → SSE.
  - 아니요 → WebSocket.
- [ ] 브라우저 호환?
  - SSE는 `EventSource` 네이티브.
  - WebSocket도 브라우저 네이티브.

### 17.4 보안

- [ ] Webhook → HMAC 서명 검증 + timestamp replay 방어.
- [ ] Long polling → 토큰 `.env` 600 + 주기 `auth.test`/`getMe`.
- [ ] WebSocket → 재연결 지터 + heartbeat + dedupe.
- [ ] 파일 IPC → 디렉터리 퍼미션 + atomic rename + TTL 청소.
- [ ] stdio → stdout에 로그 금지, stderr 전용.

---

## 18. 빠른 레퍼런스

| 속성 | Value |
|---|---|
| Telegram 메시지 최대 | 4096 문자 (`09d` §14) |
| Telegram 캡션 최대 | 1024 문자 |
| Telegram `callback_query.data` | 64 bytes |
| Telegram Bot API 다운로드 상한 | 20 MB (local server는 2GB) |
| Slack 메시지 상한 | 40,000자 (`09c` §5.2) |
| Slack `textChunkLimit` (OpenClaw) | 4000 (`04b1` §2.2) |
| Slack chat.postMessage 권장 rps | ~1/sec per channel |
| Telegram chat당 rps | ~1/sec |
| Telegram 글로벌 rps | ~30/sec |
| WebSocket heartbeat 권장 | 30~60s ping/pong |
| SSE 재개 헤더 | `Last-Event-ID` |
| MCP stdio 프레이밍 | newline-delimited JSON (SDK 관례) |
| nanoclaw IPC 폴링 | `IPC_POLL_INTERVAL=1000ms` |
| OpenClaw channel health check | 5분 (`channelHealthCheckMinutes`) |
| OpenClaw stale threshold | 30분 (`channelStaleEventThresholdMinutes`) |
| OpenClaw max restarts / hour | 10 |

---

## 19. 종합 참조

**로컬 study 문서** (본 문서의 주 자료):
- `/home/nini/.claude/downloads/study/09c_slack_ops.md` — Socket Mode, 토큰 2종, scopes, chat.postMessage
- `/home/nini/.claude/downloads/study/09d_telegram_ops.md` — BotFather, long poll vs webhook, rate limit
- `/home/nini/.claude/downloads/study/05_hermes_harness.md` — `hermes webhook subscribe`, TELEGRAM_WEBHOOK_URL 분기
- `/home/nini/.claude/downloads/study/06_harness_nanoclaw.md` — Baileys WebSocket, GroupQueue, 파일 IPC
- `/home/nini/.claude/downloads/study/08b_mcp_server.md` — MCP stdio / HTTP+SSE / Streamable HTTP
- `/home/nini/.claude/downloads/study/04b1_openclaw_gateway_loop.md` — 채널 어댑터, health check, 라우팅

**공식 원문** (본 세션에서는 재fetch하지 않음 — 위 문서들의 참조를 그대로 재인용):
- Slack Socket Mode — `https://api.slack.com/apis/socket-mode`
- Slack `chat.postMessage` — `https://api.slack.com/methods/chat.postMessage`
- Slack Scopes — `https://api.slack.com/scopes`
- Telegram Bot API — `https://core.telegram.org/bots/api`
- Telegram `getUpdates` — `https://core.telegram.org/bots/api#getupdates`
- Telegram `setWebhook` — `https://core.telegram.org/bots/api#setwebhook`
- Telegram Features (privacy, inline, keyboards) — `https://core.telegram.org/bots/features`
- Telegram FAQ (limits) — `https://core.telegram.org/bots/faq`
- MCP 개요 — `https://modelcontextprotocol.io/introduction`
- MCP transports — `https://modelcontextprotocol.io/docs/concepts/transports`
- MCP 스펙 — `https://modelcontextprotocol.io/specification/latest`
- MCP Inspector — `https://github.com/modelcontextprotocol/inspector`
- Baileys — `https://github.com/WhiskeySockets/Baileys` (`@whiskeysockets/baileys` 패키지)
- Telegram Local Bot API Server — `https://github.com/tdlib/telegram-bot-api`

> 수치·정책은 업스트림이 조용히 바뀔 수 있다. 특히 Telegram의 rate/파일, Slack의 Enterprise 승인,
> MCP 전송 권장(HTTP+SSE → Streamable HTTP 이행)은 분기별로 재검증할 것.
