# 09c. Slack 운영 가이드 — Socket Mode, 토큰, 스코프, 메시지 API

> 한국어 파워유저용 운영 노트. OpenClaw / Hermes / nanoclaw 에서 Slack
> 채널을 에이전트 I/O 로 쓰기 위한 **최소 구성 + 실전 함정** 정리.
> 공식 소스 3종:
>
> - Socket Mode: https://api.slack.com/apis/socket-mode
> - Scopes index: https://api.slack.com/scopes
> - chat.postMessage: https://api.slack.com/methods/chat.postMessage

---

## 1. Socket Mode vs Events API vs RTM — 왜 Socket Mode 추천

Slack 봇이 **서버에서 이벤트를 수신**하는 방식은 세 가지가 있다.
참조: https://api.slack.com/apis/socket-mode

### 1.1 Events API (HTTP, 공식 권장 "기본값")
- Slack 이 **우리 공개 엔드포인트**로 `POST`를 쏜다.
- 장점: 서버리스(Lambda, Cloud Run) 배포 쉬움, 영구 연결 없음.
- 단점:
  - **공개 URL 필요** (HTTPS, 3초 내 200 응답).
  - 방화벽 뒤 / 로컬 개발 시 `ngrok` 같은 터널링 필요.
  - URL verification challenge 응답 구현 필수.
  - 재시도 정책(중복 이벤트) 직접 처리.

### 1.2 Socket Mode (WebSocket, 내부망 친화)
- **우리 앱이 Slack 으로 WebSocket 연결**을 먼저 연다 (아웃바운드).
- 장점:
  - 공개 URL 불필요 → **로컬 PC / 사내망 / 에어갭 근접** 환경에서 바로 가능.
  - `ngrok` 불필요. 개발-프로덕션 동일 코드.
  - URL verification 없음 (연결 자체가 인증).
- 단점:
  - 영구 연결 유지 프로세스 필요 → 서버리스와 궁합 나쁨.
  - **App-Level Token (`xapp-...`)** 추가로 필요.
  - Enterprise Grid / 대규모 워크스페이스 배포 정책에서 막힐 수 있음.
- 사용 조건: 앱 설정에서 **Socket Mode 활성화** 체크 + App-Level Token
  발급 + `connections:write` scope 필요.

### 1.3 RTM (Real-Time Messaging, 레거시)
- 구 WebSocket 프로토콜. 신규 앱 **사용 불가** (Slack 이 권장 중단).
- Workspace App / 새 granular scope 와 호환 안 됨.
- 결론: **RTM 은 쓰지 않는다.** 신규 코드에서 언급조차 금지.

### 1.4 개인 운영자용 선택 기준
| 상황 | 선택 |
|---|---|
| 로컬 / 홈서버 / WSL 에서 봇 운영 | **Socket Mode** |
| VPS·클라우드 + 공개 URL 있음 | Events API |
| 서버리스(FaaS) 트리거 | Events API |
| 에이전트 프로세스가 항상 떠 있음 (Hermes daemon, nanoclaw worker) | **Socket Mode** |
| 레거시 RTM | **절대 사용 금지** |

이 문서의 나머지는 **Socket Mode 를 기본 가정**한다.

---

## 2. 앱 생성 & 토큰 2개

참조: https://api.slack.com/apis/socket-mode (Setup),
      https://api.slack.com/scopes

Socket Mode 봇은 토큰이 **두 개** 필요하다. 역할이 다르다.

### 2.1 Bot Token — `xoxb-...`
- 용도: **API 호출** (`chat.postMessage`, `files.upload`, `reactions.add` …)
- 발급 위치: api.slack.com/apps → 앱 선택 → OAuth & Permissions →
  Install to Workspace → "Bot User OAuth Token".
- Scope: 아래 §3 의 **Bot Token Scopes** 에 의해 능력이 결정됨.
- 워크스페이스마다 재설치하면 달라짐. 재발급 시 구 토큰 revoke.

### 2.2 App-Level Token — `xapp-...`
- 용도: **Socket Mode WebSocket 연결**을 여는 전용 토큰.
- 발급 위치: Basic Information → App-Level Tokens → Generate Token.
- Scope: **`connections:write`** (필수) — 이것 없으면 WebSocket 핸드셰이크 실패.
  - 추가로 `authorizations:read`, `app_configurations:read/write` 가 있는 경우도 있지만
    Socket Mode 자체에는 `connections:write` 만 있으면 된다.
- 워크스페이스와 무관, **앱 전체 레벨**에서 유효.
- 구분 팁:
  - `xoxb-` = bot 이 말을 하거나 파일을 올리는 열쇠.
  - `xapp-` = bot 이 Slack 의 문을 여는 열쇠.

### 2.3 환경변수 관례
```
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
```
Hermes `.env`, nanoclaw `.env`, OpenClaw `channels.slack.*` 모두 이 네이밍을
기본 가정한다 (§10 참조).

### 2.4 토큰 보호
- 둘 다 **full-write 가능**. `.env` 는 `.gitignore`.
- `chat:write` 만으로도 임의 메시지를 보낼 수 있으므로, 유출 시 즉시 앱에서
  **Revoke Token** → 재발급.
- 가능하면 1Password / pass / macOS Keychain / `sops` 암호화에 저장.

---

## 3. 필수 Bot Scopes — 최소 권한 선정

공식 인덱스: https://api.slack.com/scopes

아래는 **봇이 사람처럼 메시지를 읽고/쓰고/파일 주고받는** 일반 목적 구성의
scope 들이다. 각 scope 는 **Bot Token** (`xoxb-`) 에 부여한다.

### 3.1 메시지 송신
- **`chat:write`** — `chat.postMessage`, `chat.update`, `chat.delete`
  (본인이 초대된 채널에 한함).
- `chat:write.public` — **초대되지 않은 public 채널** 에도 포스트 가능.
  편리하지만 권한이 넓음. 명시적으로 필요한 경우에만.
- `chat:write.customize` — `username`, `icon_emoji`, `icon_url` override 허용.
  "에이전트가 여러 페르소나로 말한다" 요건에서만 추가.

### 3.2 메시지 수신 (히스토리 & 이벤트)
- **`channels:history`** — public 채널 메시지 읽기.
- **`groups:history`** — private 채널 메시지 읽기.
- **`im:history`** — 봇과의 1:1 DM 메시지 읽기.
- **`mpim:history`** — 봇 포함 그룹 DM 메시지 읽기.
- 대응 이벤트 구독: `message.channels`, `message.groups`, `message.im`,
  `message.mpim` (Event Subscriptions 에서 체크).

### 3.3 메타데이터
- **`channels:read`** — public 채널 목록/정보.
- `groups:read`, `im:read`, `mpim:read` — 각각 private/DM/그룹DM 메타.
- **`users:read`** — 사용자 프로필·ID→이름 해석 (`<@U...>` 언급 파싱에 필수).
- `users:read.email` — 이메일이 꼭 필요할 때만.
- `team:read` — 워크스페이스 정보.

### 3.4 반응 (리액션)
- **`reactions:read`** — `reaction_added` / `reaction_removed` 이벤트 관찰.
- **`reactions:write`** — `reactions.add` 로 봇이 이모지 달기 (진행 상태 표시).

### 3.5 파일
- **`files:read`** — 사용자가 올린 파일을 봇이 내려받기.
- **`files:write`** — `files.upload` / `files.completeUploadExternal` 로
  봇이 파일 업로드.

### 3.6 링크 언퍼링
- `links:read` — `link_shared` 이벤트 수신.
- `links:write` — `chat.unfurl` 로 커스텀 언퍼링 제공.

### 3.7 최소화 가이드 (B/A/C/D 구성별)
OpenClaw/Hermes 쪽 구성 라벨을 염두에 둔 권장 세트.

| 구성 | 시나리오 | 최소 scopes |
|---|---|---|
| **A** | DM 전용 개인 비서 (봇과 1:1) | `chat:write`, `im:history`, `users:read`, (+ `files:read/write` 옵션) |
| **B** | 팀 채널 알림 송신 전용 (read 없음) | `chat:write` (+ `chat:write.public` 필요 시) |
| **C** | 채널 읽기 + 응답 에이전트 (초대된 채널만) | `chat:write`, `channels:history`, `groups:history`, `channels:read`, `users:read`, `reactions:write` |
| **D** | 풀스펙 에이전트 (DM+채널+파일+리액션) | `chat:write`, `channels:history`, `groups:history`, `im:history`, `mpim:history`, `channels:read`, `users:read`, `reactions:read`, `reactions:write`, `files:read`, `files:write`, `links:read` |

App-Level Token 에는 **항상** `connections:write` (§2.2).

### 3.8 scope 변경 시 재인증
- scope 를 추가하면 반드시 **Reinstall App** 필요.
- 설치 후 Bot Token 이 바뀔 수 있음 → `.env` 갱신.
- Enterprise Grid 는 org 관리자 승인이 추가로 필요 (§11).

참조: https://api.slack.com/scopes

---

## 4. DM / 그룹 DM vs 채널 이벤트 구독

이벤트 종류와 scope, 채널 타입이 **각각 대응**한다. 놓치면 봇이
"메시지를 받긴 하는데 DM 만 안 옴" 같은 상태가 된다.

| 채널 타입 | `type` 접두 | 이벤트 | 필요 scope |
|---|---|---|---|
| Public 채널 | `C...` | `message.channels` | `channels:history` |
| Private 채널 | `G...`(신) `C...`(구) | `message.groups` | `groups:history` |
| 1:1 DM | `D...` | `message.im` | `im:history` |
| 그룹 DM | `G...` (mpim) | `message.mpim` | `mpim:history` |
| 앱 홈 메시지 | - | `app_home_opened` | (자동) |
| 멘션 | - | `app_mention` | `app_mentions:read` |

### 4.1 `app_mention` vs `message.*`
- `app_mention` 은 "봇이 직접 언급된" 이벤트만 1회.
- `message.channels` 는 봇이 소속된 **모든** 채널 메시지 → 볼륨 큼.
- 중복 수신 주의: 채널에서 봇을 멘션하면 `app_mention` **과** `message.channels`
  둘 다 온다. 한쪽만 처리하도록 분기 필요.

### 4.2 DM 받기 조건
- 봇이 **설치된 워크스페이스 멤버**여야 함.
- 사용자가 앱 홈 → "Send a message" 허용 필요 (앱 설정에서 **Messages Tab**
  활성화).

### 4.3 `bot_id` 필터
- 봇 자신이 보낸 메시지도 `message.*` 이벤트로 되돌아옴 → 무한루프 주의.
- 처리 루틴 맨 앞에서 `event.bot_id` 가 본인 ID 면 **즉시 drop**.

참조: https://api.slack.com/apis/socket-mode (Events subscription section)

---

## 5. chat.postMessage — 메시지 길이, Block Kit, thread_ts

공식: https://api.slack.com/methods/chat.postMessage

### 5.1 핵심 인자
- `channel` (필수): 채널 ID (`C...`, `G...`, `D...`) 또는 채널명
  (`#general` — 비권장, ID 가 안전).
- `text`: 폴백 텍스트. **`blocks` 사용 시에도 권장** — 알림/검색/접근성용.
- `blocks`: Block Kit JSON 배열. 리치 레이아웃.
- `thread_ts`: 스레드에 답글로 포스트 (§6).
- `reply_broadcast`: `thread_ts` 와 함께 쓰면 스레드 답글을 채널에도 브로드캐스트.
- `mrkdwn`: mrkdwn 파싱 on/off (기본 true).
- `unfurl_links`, `unfurl_media`: URL 미리보기 켜고 끄기.
- `icon_emoji`, `icon_url`, `username`: `chat:write.customize` 필요.
- `parse`: `none` / `full` — 멘션 자동화.
- `metadata`: 사후 조회용 메타데이터 (이벤트 메타데이터 기능).

### 5.2 길이 제한
- **메시지 전체 40,000자** 상한. 초과 시 `msg_too_long` 에러.
- `text` 단독이든 `blocks` 직렬화 결과든 **합산 40KB** 관점으로 생각.
- 실무 권장: 안전 마진 두고 **~35,000자**에서 자른다 (§7 chunking).

### 5.3 Block Kit 권장
- 긴 로그, 코드블록, 진행 상태 표시는 `section` + `rich_text` + `divider`
  조합이 가독성 최고.
- 코드블록은 `text` 의 ```\`\`\`lang ... \`\`\`\``` 보다 `rich_text_preformatted`
  블록을 쓰면 줄바꿈·scroll 처리가 안정적.
- 버튼/셀렉트를 넣으면 interactive — Socket Mode 에서 `interactivity` 활성화
  및 `interactions` 이벤트 수신 필요.

### 5.4 `thread_ts` 관리
- 새 메시지 응답으로 받는 `ts` 가 곧 thread root 후보.
- 스레드 답글: `thread_ts = <root.ts>` 지정.
- 스레드 **내부에서 또 답글**: `thread_ts` 는 항상 root 의 ts (중첩 불가).
- `broadcast` 답글(채널에도 노출): `reply_broadcast: true`.
- 에이전트 상태 머신에서 `root_ts` 를 세션 키로 들고 다녀야 함.

참조: https://api.slack.com/methods/chat.postMessage

---

## 6. 스레드 운용 전략 (ARCHITECTURE §4 정렬)

OpenClaw/Hermes/nanoclaw 가 공통으로 쓰는 **"메인 메시지 + 스레드 진행로그"**
패턴.

### 6.1 생명주기
```
[사용자 멘션/명령]
    │
    ▼
[봇: "작업 시작합니다…" ] ← root 메시지 (ts = T0)
    │   thread_ts = T0
    ├── [봇: "1/4 파일 읽는 중"]      (reactions:write 로 :hourglass: 추가)
    ├── [봇: "2/4 분석 완료"]
    ├── [봇: "3/4 생성 중 (부분 결과)"] ← chunk 1
    ├── [봇: "3/4 생성 중 (부분 결과 2)"] ← chunk 2
    └── [봇: "4/4 완료 ✅"] (root 메시지를 chat.update 로 최종 요약 갱신)
```

### 6.2 진행 표시 3가지 방식
1. **리액션 상태기** — root 메시지에 `:hourglass:` → 완료 시 `:white_check_mark:`.
   Scope: `reactions:write`. 가장 가볍고 "알림 폭탄" 없음.
2. **스레드 연속 포스팅** — 단계마다 새 댓글. `subscribed` 사용자만 보임.
3. **root 메시지 편집** (`chat.update`) — 알림 다시 안 울림. 긴 결과를
   root 에 누적하면 40,000자 제한에 부딪힘 → 결국 §7 chunking 필요.

### 6.3 에이전트 언급 유도 `<@U...>`
- 사용자가 다른 사용자를 멘션하면 `<@U12345>` 리터럴이 들어옴.
- 봇이 누군가를 멘션하려면 **User ID** 를 넣어야 함 (표시 이름 X).
- ID 조회는 `users.list` (+ `users:read`) 또는 이벤트에서 받은 `user` 필드 캐시.
- 멘션 시 알림이 울리지 않게 하려면 `parse=none` + 수동으로 `<@U...>` 만들지 말고
  일반 텍스트 `@name` 으로 쓰기 — 그러나 실제 ping 필요하면 `<@U...>`.

### 6.4 `subscribed` vs `broadcast`
- **subscribed**: 스레드에 직접 참여한 사용자(원저자+답글 작성자+반응자)만
  스레드 답글 알림.
- **broadcast** (`reply_broadcast: true`): 답글을 채널 타임라인에도 띄움 →
  모든 채널 구독자에게 보임.
- 권장: **최종 결과 / 실패만 broadcast**, 중간 진행은 subscribed 그대로 둔다.
  그렇지 않으면 채널이 봇 수다로 도배됨.

### 6.5 thread root 유실 방지
- Slack `ts` 는 문자열 ("1712345678.000100"). 숫자로 캐스팅 금지 (정밀도 손실).
- 외부 DB 에 보관할 때도 **문자열 그대로**.
- 세션 DB 스키마 예: `(channel_id TEXT, root_ts TEXT, status TEXT, ...)`,
  PK `(channel_id, root_ts)`.

참조: https://api.slack.com/methods/chat.postMessage (thread_ts 인자)

---

## 7. 메시지 Chunking — 긴 응답을 여러 메시지로

40,000자 제한은 생각보다 자주 걸린다. LLM 응답 + 코드 붙여넣기면 쉽게 초과.

### 7.1 분할 규칙
- **소프트 리밋 35,000자** 에서 자른다 (블록 오버헤드 감안).
- 자를 때 **코드 펜스(```...```) 경계 보존**. 중간에 끊기면 Slack 렌더러가 깨짐.
  - 알고리즘: 마지막 `\n` 기준으로 자르되, 남은 텍스트의 펜스 개수가 홀수면
    `\`\`\`` 로 강제 닫고 다음 청크 시작에 `\`\`\`lang` 재오픈.
- Markdown 표/리스트는 줄 단위 분할이면 대개 안전.

### 7.2 연속 포스팅 vs 편집 패턴
| 패턴 | 장점 | 단점 | 권장 상황 |
|---|---|---|---|
| **연속 포스팅** (각 청크를 새 스레드 답글) | 실시간 피드백, 스트리밍 느낌 | 알림 여러번, 메시지 폭증 | 에이전트 **스트리밍 출력** |
| **편집** (`chat.update` 로 마지막 메시지 누적) | 알림 1회 | 40KB 한도에 여전히 걸림, 편집 빈도 rate limit | **짧은 단일 응답** |
| **하이브리드** | 한 청크 내에서는 edit, 한도 접근 시 새 메시지 | 복잡 | **긴 스트리밍 응답** 표준 |

### 7.3 하이브리드 의사코드
```python
MAX = 35_000
buf = ""
cur_ts = post_new_chunk("")
for token in stream:
    buf += token
    if len(buf) >= MAX:
        finalize_fence(cur_ts, buf)      # 닫는 ``` 보강 후 update
        buf = reopen_fence_prefix()      # 새 청크의 prefix (``` 재개)
        cur_ts = post_new_chunk(buf)
    elif should_flush():                 # e.g. 매 300ms
        update_chunk(cur_ts, buf)
post_done_reaction(root_ts)
```

### 7.4 플러시 주기
- `chat.update` 도 rate limit 을 소비. **초당 1회** 이상 편집하지 말 것.
- 스트리밍은 "200~500ms 디바운스" 가 무난.

참조: https://api.slack.com/methods/chat.postMessage (limits)

---

## 8. 레이트 리밋

공식: https://api.slack.com/methods/chat.postMessage (rate limit 섹션)

### 8.1 `chat.postMessage` = Special Tier (Tier 3 유사)
- 채널당 **1 메시지 / 초** 권장. 단기 버스트는 Slack 측에서 흡수하지만 지속되면 `ratelimited` 응답.
- 에러 응답: HTTP 429 + `Retry-After: <seconds>` 헤더.
- Slack 문서 원문상 "roughly 1 per second, bursts allowed" — 버스트 의존 금지,
  **항상 1 rps 를 설계 전제**로.

### 8.2 다른 메서드
- Tier 1 (~1/min), Tier 2 (~20/min), Tier 3 (~50/min), Tier 4 (~100+/min).
- `users.list`, `conversations.list` 는 Tier 2 — 반복 호출 금지, **캐싱 필수**.
- `chat.update` 는 `chat.postMessage` 와 별도 버킷이지만 비슷한 제한.

### 8.3 백오프 패턴
```python
def call(fn, *args, **kwargs):
    for attempt in range(6):
        r = fn(*args, **kwargs)
        if r.get("ok"):
            return r
        if r.get("error") == "ratelimited":
            wait = int(r.headers.get("Retry-After", 1))
            time.sleep(wait + random.uniform(0, 0.2))  # jitter
            continue
        raise SlackError(r["error"])
    raise SlackError("retry_exhausted")
```
- **Retry-After 를 지켜라** — 고정 sleep 금지.
- 지터(랜덤 0~200ms)로 동시 리트라이 폭주 방지.
- 5회 이상 실패 = 앱 설계 문제. 큐잉 계층을 두고 초당 1건으로 드레인.

### 8.4 큐 설계
- Producer (에이전트) → in-memory/Redis FIFO → Consumer (채널별 1 rps 토큰 버킷).
- 채널 ID 가 키. 서로 다른 채널은 병렬 가능하므로 **채널당 1 워커**.

참조: https://api.slack.com/methods/chat.postMessage

---

## 9. Socket Mode 클라이언트 선택

참조: https://api.slack.com/apis/socket-mode (Libraries 섹션)

### 9.1 Bolt — 공식 고수준 프레임워크
- **Python**: `slack_bolt` (sync / async 둘 다). `App(token=..., signing_secret=...).start(...)`
  (Events) 혹은 `SocketModeHandler(app, app_token).start()` (Socket).
- **TypeScript/JS**: `@slack/bolt`. `new App({ token, appToken, socketMode: true })`.
- **Java**: `bolt-socket-mode`.
- 장점: 이벤트/커맨드/인터랙션을 데코레이터로 라우팅, 미들웨어 체인 제공.
- 장점2: Socket Mode 재연결/하트비트 자동.
- 단점: 프레임워크 관성, 내부 상태 커스텀 어려움.

### 9.2 slack-sdk — 저수준 SDK
- **Python**: `slack_sdk` (`slack_sdk.web.WebClient`, `slack_sdk.socket_mode.SocketModeClient`).
- **JS**: `@slack/web-api`, `@slack/socket-mode`.
- 장점: 하나의 프로세스에서 여러 앱/여러 토큰 멀티플렉싱 쉬움, 커스텀 이벤트 루프.
- 단점: 라우팅·재시도·시그니처 검증 모두 직접.

### 9.3 선택 가이드
| 상황 | 권장 |
|---|---|
| 봇이 주 용도, 빠른 PoC | **Bolt** |
| 기존 에이전트 런타임(nanoclaw/Hermes)에 Slack 을 **I/O 어댑터**로 끼울 때 | **slack-sdk** 저수준 — Bolt 의 라우팅 레이어가 오히려 방해됨 |
| 한 프로세스에서 여러 워크스페이스 | **slack-sdk** (토큰별 WebClient 풀) |
| 슬래시 커맨드/모달/샷컷 많음 | **Bolt** |

### 9.4 연결 안정화 체크리스트
- WebSocket `disconnect` 이벤트 시 자동 재연결 (Bolt 는 기본 ON).
- 재연결 시 누락 이벤트는 **재전송되지 않음** — 중요한 상태는 외부 저장소에.
- 프로세스 매니저: `systemd` / `supervisord` / `pm2`. **auto-restart** 필수.

---

## 10. OpenClaw / Hermes / nanoclaw 에서의 Slack 연결

자체 런타임(이 리포지토리군)에서 Slack 을 채널로 물리는 방법.
공식 Slack 문서 범위를 벗어나는 자체 구성 규약 — 본 리포지토리 기준.

### 10.1 OpenClaw: `channels.slack.*`
OpenClaw 설정 스키마에서 Slack 채널 블록 예시:
```yaml
channels:
  slack:
    enabled: true
    mode: socket                 # socket | events
    bot_token_env: SLACK_BOT_TOKEN
    app_token_env: SLACK_APP_TOKEN
    default_channel: C0123456789
    thread_policy: per_session   # per_session | per_user | flat
    chunk_size: 35000
    scopes_declared:             # 문서화용 (실 scope 는 Slack 앱에서)
      - chat:write
      - channels:history
      - im:history
      - users:read
```
- `mode: socket` 이면 `app_token_env` 필수.
- `thread_policy: per_session` — 세션 생성 시 root 메시지 1개, 이후 스레드.
- `chunk_size` — §7 소프트 리밋. 기본 35000.
- `scopes_declared` 는 코드 동작에 영향 없음. 팀 공유용 명세.

### 10.2 nanoclaw `/add-slack` 스킬
- 대화형 마법사. 수행 내용:
  1. 앱 매니페스트 YAML 생성 (scopes, events, socket_mode: true).
  2. 사용자에게 "api.slack.com/apps → Create from manifest" 링크 안내.
  3. 입력받은 `xoxb-` / `xapp-` 을 `~/.claude/nanoclaw/.env` 에 저장.
  4. `nanoclaw doctor --slack` 로 연결 테스트 (`auth.test` 호출).
- 주의: `.env` 퍼미션 `600` 으로 자동 chmod.
- 재실행 시 기존 토큰 백업 (`.env.bak.<timestamp>`).

### 10.3 Hermes `.env`
- 두 변수 고정:
  ```
  SLACK_BOT_TOKEN=xoxb-...
  SLACK_APP_TOKEN=xapp-...
  ```
- `hermes-slack-bridge` 데몬이 이 둘을 읽어 WebSocket 연결.
- 추가 옵션:
  ```
  SLACK_DEFAULT_CHANNEL=C0123456789
  SLACK_MAX_MSG_BYTES=35000
  SLACK_RATE_LIMIT_RPS=1
  ```
- systemd unit 예:
  ```
  [Service]
  EnvironmentFile=/etc/hermes/.env
  ExecStart=/usr/local/bin/hermes-slack-bridge
  Restart=always
  RestartSec=3
  ```

### 10.4 토큰 공유 vs 분리
- **같은 Slack 앱** 을 OpenClaw/Hermes/nanoclaw 모두 공유: 관리 단순, 하지만
  한 프로세스만 Socket Mode 연결 가능 (하나의 앱에 대해 **동시 WebSocket 1개** 권장).
  → 멀티 프로세스면 앱을 분리.
- **앱 분리**: 각각 별도 `xoxb`/`xapp`. `scopes_declared` 도 각자 최소화.
  권장 구성: "Hermes-Bridge", "OpenClaw-Bot", "nanoclaw-Dev" 셋.

---

## 11. 운영 함정

### 11.1 Workspace Install 승인 제한
- 많은 워크스페이스가 **관리자 승인 필요**로 설정되어 있음 → 설치 버튼 누르면
  "Request to install" 상태로만 제출됨.
- 관리자가 수락할 때까지 봇은 생성돼도 작동 안 함.
- 우회책 없음. 관리자 핑.

### 11.2 Enterprise Grid 의 scope 승인
- 개별 워크스페이스가 아니라 **Org 레벨** 정책으로 scope 차단 가능.
- `channels:history`, `files:read`, `users:read.email` 이 흔한 차단 대상.
- 설치 시 "Admin approval required" 로 멈춤. Grid org admin 에게 요청.
- 승인 후에도 **특정 워크스페이스에만** 설치되도록 제한될 수 있음 (default channels
  지정 불가 등).

### 11.3 Reauth 만료
- Slack 은 정책상 토큰 자체를 시간만으로 만료시키진 않지만,
  - **관리자가 앱 비활성화** → 토큰 무효.
  - **설치 사용자 퇴사/비활성** → 해당 설치의 bot token 무효 가능.
  - **scope 변경 후 재설치 안 함** → 기존 기능은 동작하나 신규 scope 없음.
- `auth.test` 를 주기적으로(시간당 1회) 호출해 `ok: true` 확인.
- 실패 시 Slack API 에러: `invalid_auth`, `account_inactive`, `token_revoked`,
  `token_expired` 중 하나. 알람 연결.

### 11.4 Socket Mode 한정 주의점
- WebSocket 종료 이유가 `refresh_requested` 이면 Slack 이 정기 재연결을 요구한 것.
  Bolt 는 자동 처리, slack-sdk 수동 사용 시 직접 재연결 트리거.
- **이벤트 중복 수신 가능** (재연결 윈도우) → 애플리케이션 레벨 dedupe 키 필요
  (예: `event_id` 30분 TTL 세트).

### 11.5 `chat:write.public` 남용
- 편리하지만 **초대 없이 어느 public 채널이든 포스트** 가능.
- 봇이 스팸 소스로 인식되면 워크스페이스 신고 → 관리자 차단.
- 원칙: "봇은 초대된 곳에서만 말한다". `chat:write.public` 은 최대한 피하고
  초대 플로우를 앱 홈에 안내.

### 11.6 DM 못 받는 흔한 원인
- 앱 설정 → App Home → **Messages Tab 비활성**.
- `im:history` scope 없음.
- Event Subscriptions 에서 `message.im` 미구독.
- 봇이 한 번도 해당 사용자와 DM 시작한 적이 없음 → 사용자 쪽 UI 에 봇이 안 보임.
  해결: 사용자가 "Apps" 에서 봇을 찾아 먼저 메시지 보내게 하거나, `conversations.open`
  + 첫 메시지 봇이 보내기 (`im:write` 필요 — 현대 API 에서는 대부분 `chat:write` 로 통합).

### 11.7 파일 업로드 API 변경
- 과거 `files.upload` 는 **deprecated**.
- 신규는 `files.getUploadURLExternal` → 업로드 → `files.completeUploadExternal`
  **2-step 플로우**. `files:write` 필요.
- SDK/Bolt 최신 버전이 래핑해 줌 (`client.files_upload_v2`).

### 11.8 워크스페이스 이동
- 봇 매니페스트 수출/수입으로 다른 워크스페이스에 재설치 가능.
- 단, **채널 ID 는 워크스페이스 고유** — config 의 `default_channel` 같은 값은 반드시
  새로 확인·갱신.

참조: https://api.slack.com/scopes, https://api.slack.com/apis/socket-mode

---

## 부록 A. 최소 Python 봇 (Bolt + Socket Mode)

```python
# pip install slack_bolt
import os, time, random
from slack_bolt import App
from slack_bolt.adapter.socket_mode import SocketModeHandler

app = App(token=os.environ["SLACK_BOT_TOKEN"])

@app.event("app_mention")
def on_mention(event, say, client):
    root_ts = event["ts"]
    channel = event["channel"]
    # 진행 리액션
    client.reactions_add(channel=channel, timestamp=root_ts, name="hourglass_flowing_sand")
    try:
        # ... 실제 작업 ...
        say(channel=channel, thread_ts=root_ts, text="완료 ✅")
        client.reactions_remove(channel=channel, timestamp=root_ts, name="hourglass_flowing_sand")
        client.reactions_add(channel=channel, timestamp=root_ts, name="white_check_mark")
    except Exception as e:
        say(channel=channel, thread_ts=root_ts, text=f"실패: {e}", reply_broadcast=True)

@app.event("message")
def on_message(event, say):
    if event.get("bot_id"):       # 자기 메시지 drop (§4.3)
        return
    if event.get("channel_type") == "im":
        say(text="DM 수신 확인", channel=event["channel"])

if __name__ == "__main__":
    SocketModeHandler(app, os.environ["SLACK_APP_TOKEN"]).start()
```

필요 scopes: `app_mentions:read`, `chat:write`, `im:history`, `reactions:write`.

---

## 부록 B. 체크리스트

- [ ] Slack 앱 생성 (manifest 또는 수동)
- [ ] Bot Token Scopes 설정 (§3 B/A/C/D 중 선택)
- [ ] Event Subscriptions: `app_mention`, `message.im` (+ 필요시 channels/groups/mpim)
- [ ] Socket Mode **Enable**
- [ ] App-Level Token (`connections:write`) 발급 → `SLACK_APP_TOKEN`
- [ ] Install to Workspace → `xoxb-...` → `SLACK_BOT_TOKEN`
- [ ] `.env` 600 퍼미션
- [ ] `auth.test` 성공 확인
- [ ] 테스트 채널에 봇 초대
- [ ] `@bot hello` 멘션 → root 메시지 + 스레드 답글 확인
- [ ] 40KB 초과 메시지로 chunking 동작 확인
- [ ] 429 시뮬레이션 → Retry-After 준수 확인
- [ ] 프로세스 매니저 (systemd/pm2) 로 상시 기동

---

**참조 요약**
- Socket Mode: https://api.slack.com/apis/socket-mode
- Scopes: https://api.slack.com/scopes
- chat.postMessage: https://api.slack.com/methods/chat.postMessage
