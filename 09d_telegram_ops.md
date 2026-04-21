# 09d. Telegram 봇 운용 가이드 — 파워유저용

> 주의: 본 문서는 공식 문서 3개(`core.telegram.org/bots/api`, `/bots/features`, `/bots/faq`)의 내용 위주로
> 작성되었습니다. 본 세션에서는 네트워크 페치가 차단되어 실시간 검증을 못 했으므로,
> 수치가 중요한 결정에 쓰이기 전에는 각 섹션 말미의 **참조 URL**을 한 번씩 재확인할 것.
> (Telegram은 수치 정책을 가끔 변경하며, FAQ 쪽이 가장 자주 개정됨)

---

## 0. 이 문서가 답하는 것

- Claw 계열(OpenClaw / Hermes / nanoclaw)을 Telegram 채널에 붙일 때 반드시 알아야 하는
  Bot API의 "운영 상식"만 모음.
- **B/A 구성**(Backend Agent = Claw 에이전트, Frontend = Telegram) 관점에서
  privacy mode, 여러 봇 분리, 레이트 리밋, 파일 크기 등을 실제로 걸려 넘어지는 지점 위주로 정리.
- "무엇이 가능/불가능한가"만 보고, "코드 샘플"은 각 섹션 끝에 최소한만.

---

## 1. BotFather 기본 — 봇 생성, 토큰, 메타데이터

### 1.1 봇 생성의 표준 흐름

1. 텔레그램 클라이언트에서 `@BotFather` 검색 → `/start`.
2. `/newbot` → 표시 이름(Display Name) 입력 → `@handle` (반드시 `bot`으로 끝나야 함, 예: `my_claw_bot`).
3. BotFather가 **HTTP API 토큰**을 1회 출력.
   - 형식: `123456789:AAH...` (앞은 봇 user_id, 뒤는 비밀키).
   - 이 토큰 = 봇의 모든 권한. 절대 Git에 커밋 금지. `.env` 또는 secret manager에.

### 1.2 메타데이터 설정 명령 (BotFather 대화창에서 입력)

| 명령 | 대상 | 효과 |
|---|---|---|
| `/setname` | display name | 프로필 상단 굵은 글씨. 한글 OK. 64자 이내. |
| `/setdescription` | description (512자) | `/start` 전에 빈 채팅창에 크게 뜸. |
| `/setabouttext` | about text (120자) | 프로필 카드 짧은 소개. |
| `/setuserpic` | profile picture | 1장. 정사각 권장, 512×512. |
| `/setcommands` | slash commands 목록 | `command - description` 한 줄씩. UI 자동완성에 노출. |
| `/setprivacy` | group privacy mode | §3 참조. |
| `/setjoingroups` | 그룹 초대 허용 여부 | off면 그룹에 못 들어감. |
| `/setinline` | inline mode | §4 참조. |
| `/setinlinefeedback` | inline usage 피드백 | 어떤 결과를 유저가 고르는지 봇이 알 수 있게. |
| `/mybots` | 내 봇 목록 | 여기서 하나 선택 후 Edit/Revoke/Delete. |

### 1.3 토큰 회수(Revoke)와 교체

- `/mybots` → 봇 선택 → **API Token** → **Revoke current token**.
- 새 토큰이 즉시 발급되고, **구 토큰은 무효화됨**.
- 서비스 중단 없이 바꾸려면: 새 토큰으로 운영 환경 배포 → 헬스체크 → 그 뒤에 Revoke (과거 토큰이 여전히 남의 손에 있을 때만).
- 유출 사고 시: **먼저 Revoke → 유출 경로 조사.** 순서를 거꾸로 하면 피해 확산.

### 1.4 봇 삭제

- `/deletebot` → 봇 `@handle`을 90일간 reserved 상태로 둠(즉시 재사용 불가).

### 1.5 참조 URL

- https://core.telegram.org/bots/features (BotFather 섹션)
- https://core.telegram.org/bots/faq (토큰/회수 관련 Q)

---

## 2. 계정당 봇 상한

### 2.1 현행 수치

- **한 Telegram 계정(=한 전화번호)당 봇 개수에 상한**이 존재한다는 것이 공식 FAQ의 취지.
  역사적으로 오래 "20개" 제한이 문서화되어 있었으며, FAQ의 "How many bots can I have?" 항목을 그대로 따른다.
- **이 수치는 변경될 수 있으므로** 대규모 스웜을 계획하기 전에 반드시 `bots/faq` 를 재확인할 것.
- 상한을 초과하면 `/newbot` 시 BotFather가 에러 메시지로 거부.

### 2.2 초과 대응 — 여러 전화번호로 분산

- 두 번째 계정은 **별도 전화번호**가 필요(가상번호/듀얼심/가족번호 등).
- 봇 토큰은 소유 계정과 무관하게 **API 동작은 동일** → 운영 관점에선 토큰만 모아두면 됨.
- 주의: BotFather 관리(이름 변경, privacy 토글 등)는 **해당 봇을 만든 계정**에서만 가능.
  → 대규모 운영이면 "봇 ↔ 소유 계정" 매핑을 Vault 등에 함께 저장.

### 2.3 참조 URL

- https://core.telegram.org/bots/faq#how-many-bots-can-i-have

---

## 3. Group Privacy Mode — 가장 자주 실수하는 지점

### 3.1 기본 동작 (Privacy = ON, default)

봇을 그룹에 추가하면 기본적으로 **privacy mode ON** 상태이며, 봇은 다음만 수신:

1. `/command@botusername` 또는 `/command` 형태의 **슬래시 커맨드**.
2. 봇이 **직접 언급**된 메시지 (`@botusername ...`).
3. 봇이 보낸 메시지에 대한 **reply**.
4. 서비스 메시지(멤버 입장/퇴장 등) — 항상 수신.

즉 일반 평문 대화는 봇이 **볼 수 없음**. 이게 기본값이어서 스팸 봇 난립이 억제된다.

### 3.2 Privacy = OFF로 토글

- BotFather → `/setprivacy` → 봇 선택 → **Disable**.
- 이후 봇은 그룹 내 **모든 메시지**를 update로 수신.
- 사용 사례:
  - 채팅 요약/번역 봇 (문맥 수집 필요).
  - 게이트키퍼/모더레이션 봇.
  - Claw 에이전트가 **자연어 전체를 context**로 보고 싶을 때.

### 3.3 핵심 함정 — **토글 후 기존 그룹에 반영 안 됨**

- privacy mode 설정은 **새로 그룹에 추가되는 시점**에 고정된다.
- 이미 속한 그룹에서는 **예전 설정이 그대로 유지**.
- 해결:
  1. BotFather에서 privacy off.
  2. 해당 그룹에서 봇을 **kick**.
  3. 그룹에 봇을 **다시 초대**.
- 큰 실수 방지: 그룹 여러 개에 이미 배포했다면, off로 바꾸는 즉시 각 그룹 운영자에게 "재초대 필요" 공지.

### 3.4 B/A 구성에서 off가 필요한 경우

| 시나리오 | privacy |
|---|---|
| 사용자가 `/claw <prompt>` 처럼 **명시적 호출만** 처리 | ON (기본) |
| 자유대화를 듣고 문맥으로 응답 (예: 회의 요약) | OFF |
| 다중 봇 스웜에서 **언급된 봇만 응답** (§6) | ON (언급 기반 라우팅이면 ON이 더 안전) |
| 전체 로그를 다른 시스템에 릴레이 | OFF + 명시 동의 |

### 3.5 참조 URL

- https://core.telegram.org/bots/features#privacy-mode
- https://core.telegram.org/bots/faq#what-messages-will-my-bot-get

---

## 4. Inline Mode와 Callback Query — B/A에 필요한가?

### 4.1 Inline Mode

- 유저가 **아무 채팅창**에서 `@botusername <쿼리>` 입력 → 봇이 결과 리스트 반환 → 유저가 하나 골라 상대에게 전송.
- 봇 자체가 채팅에 들어갈 필요 없음. "검색 위젯"처럼 작동.
- BotFather `/setinline`로 활성화 필요(placeholder 문자열 지정).
- **Claw B/A에 필요한가?** 보통 **불필요**. B/A는 전용 채팅이나 그룹에서 동작하는 게 일반적이라
  inline은 오버스펙. "팀 위키 검색 봇"처럼 콘텐츠 조회용일 때만 의미.

### 4.2 Callback Query (inline keyboard 버튼)

- `sendMessage`에 `reply_markup: inline_keyboard`로 버튼 부착.
- 유저가 버튼 누르면 → **`callback_query` update**가 봇으로 옴 (`data` 필드 최대 64바이트).
- 반드시 `answerCallbackQuery`로 응답해야 클라이언트 로딩 스피너가 꺼짐(2초 안에 하지 않으면 UX 깨짐).
- **Claw B/A에 매우 유용**:
  - "Approve / Reject" 승인 플로우.
  - "Rerun / Cancel / Show diff" 작업 제어.
  - 멀티턴 분기 (ReAct 중 다음 액션 선택).
- `data`가 64바이트라 **세션ID만 실어 보내고 실제 페이로드는 서버 측 store에 보관**하는 패턴이 표준.

### 4.3 참조 URL

- https://core.telegram.org/bots/features#inline-requests
- https://core.telegram.org/bots/features#keyboards
- https://core.telegram.org/bots/api#callbackquery

---

## 5. 메시지 길이 4096자 & MarkdownV2 이스케이프

### 5.1 길이

- `sendMessage`의 `text` 최대 **4096 UTF-8 문자** (정확히는 4096 "문자"; 이모지는 코드포인트 기준으로 센다).
- 캡션(`sendPhoto` 등) 최대 **1024 문자**.
- 초과 시 `Bad Request: message is too long`. 분할 전송 책임은 클라이언트에.
- 분할 전략:
  - 코드블록을 자르지 말고 ```` ``` ```` 경계에서 분할.
  - Markdown 링크/포맷 경계 내부에서 자르면 렌더 깨짐 → 토큰 단위 sliding window가 안전.

### 5.2 parse_mode = `MarkdownV2`에서 **반드시 이스케이프해야 하는 문자**

공식 Bot API 문서가 지정하는 예약문자:

```
_  *  [  ]  (  )  ~  `  >  #  +  -  =  |  {  }  .  !
```

- 즉 본문에 이 문자들을 **리터럴로** 넣으려면 **`\`를 앞에 붙인다**.
- 코드블록 안(`` ` ``, ``` ``` ```)에서는 `` ` ``와 `\`만 이스케이프하면 됨.
- 링크 URL 안에서는 `)`와 `\`만.
- 구 `Markdown`(V1)은 deprecated. 새 코드에서는 `MarkdownV2` 또는 `HTML` 사용.

### 5.3 실전 팁

- `HTML` parse mode가 보통 **덜 실수난다**. 이스케이프해야 하는 건 `<`, `>`, `&` 3개.
- Claude/LLM이 만든 응답을 그대로 보낼 때 **MarkdownV2 강제는 위험** — 한 글자라도 이스케이프 누락되면 전송 실패.
  - 방어적 전략: LLM 출력을 **plain text**로 보내거나, HTML로 감싼다.
- 에러 시 Telegram은 `Bad Request: can't parse entities` — 어느 오프셋에서 깨졌는지 오프셋 표시.

### 5.4 참조 URL

- https://core.telegram.org/bots/api#formatting-options
- https://core.telegram.org/bots/api#sendmessage

---

## 6. 봇 여러 개로 A1~A4 분리 (nanoclaw telegram-swarm 패턴)

### 6.1 왜 봇을 나누는가

- 한 봇 = 한 "페르소나/도메인". 스웜에서 각 에이전트를 시각적으로 구분.
- 서로 다른 **privacy 설정**을 가질 수 있다 (예: A1은 off로 문맥 수집, A4는 on으로 슬래시만).
- **토큰 회수**가 에이전트 단위로 가능 (유출 시 해당 A만 끄기).
- 에이전트별 레이트 리밋을 독립적으로 소진 (§8).

### 6.2 한 그룹에 여러 봇 초대

- 한 그룹 채팅에 **여러 봇을 동시에 추가 가능**.
- 각 봇은 자기 앞으로 온 업데이트만 받음(privacy on 기준).
- 유저 발화 예: `@claw_A1_bot 이 테이블 요약해줘`.

### 6.3 라우팅: 언급된 봇이 응답

- 클라이언트(백엔드)에서 **봇 토큰 N개**를 각각 long poll/webhook.
- 유저가 `@botA` 로 언급 → botA의 `getUpdates`에만 잡힘.
- 장점: 라우팅 로직이 Telegram 레이어에서 저절로 됨.
- 단점: 각 봇을 **개별 초대**해야 함. `/setjoingroups` on 필수.

### 6.4 공유 상태

- 봇 간 상태 공유는 **백엔드에서**(Redis / SQLite / Hermes session store).
- Telegram 자체는 봇 간 통신 기능이 없음 — 같은 `chat_id`를 공유할 뿐.

### 6.5 참조 URL

- https://core.telegram.org/bots/features#privacy-mode
- https://core.telegram.org/bots/faq (그룹 추가 관련 Q)

---

## 7. Long Polling vs Webhook

### 7.1 Long Polling (`getUpdates`)

- 봇이 주기적으로 `GET /getUpdates?timeout=30&offset=<next_id>` 호출.
- Telegram 서버가 **새 이벤트가 있거나 timeout**까지 hold → 응답.
- 장점:
  - **서버 공인 IP/HTTPS 필요 없음**. 사설 환경, 노트북, Tailscale 뒤 모두 OK.
  - 방화벽 구멍 없이 가능.
- 단점:
  - 동시 인스턴스 1개만 가능 (두 곳에서 동시에 `getUpdates` 하면 충돌, 409).
  - 스케일 아웃 시 라우터 필요.
- 라이브러리: `python-telegram-bot`, `grammY`(Node/Deno), `aiogram`.

### 7.2 Webhook (`setWebhook`)

- Telegram이 **당신 서버의 HTTPS 엔드포인트**로 업데이트를 POST.
- 요구사항:
  - **공인 HTTPS** (또는 self-signed cert 업로드).
  - 포트 443 / 80 / 88 / 8443 중 하나.
  - TLS cert가 체인 완결.
- 장점: **push 방식, 지연 ~즉시**, 서버 CPU 낭비 없음.
- 단점: **공인 endpoint 필요**(Cloudflare Tunnel, ngrok, Fly.io 등으로 우회 가능).
- `setWebhook` 옵션:
  - `allowed_updates`: 받을 업데이트 종류 제한 (불필요한 이벤트 컷).
  - `drop_pending_updates`: 기존 큐 버림 (재배포 시 유용).
  - `secret_token`: Telegram이 요청 시 `X-Telegram-Bot-Api-Secret-Token` 헤더에 실어줌 → **위조 방지에 필수**.

### 7.3 어느 쪽을 쓸까

| 상황 | 권장 |
|---|---|
| 로컬 개발 / 노트북 | long polling |
| 단일 VPS, 안정 배포 | webhook |
| 여러 인스턴스 HA | webhook + 로드밸런서 |
| 일시적 실험 / 해커톤 | ngrok + webhook 또는 long polling |
| Cloudflare Worker 같은 edge | webhook |

### 7.4 참조 URL

- https://core.telegram.org/bots/api#getupdates
- https://core.telegram.org/bots/api#setwebhook

---

## 8. 레이트 리밋 — 무시하면 반드시 걸린다

### 8.1 공식 수치 (Bots FAQ "My bot is hitting limits")

- **한 채팅(chat)에 초당 1 메시지**가 암묵적 가이드.
- **동일 그룹에 대량 bulk**는 분당 약 20 메시지 이하로 유지.
- **봇 전체(글로벌)는 초당 약 30 메시지**.
- 이 수치를 넘으면 `429 Too Many Requests` + `Retry-After: <초>` 헤더.

### 8.2 실제 동작

- Telegram은 **소프트 제한**(슬라이딩 윈도우). 순간 스파이크는 약간 용인 → 하지만 지속되면 차단 길어짐.
- 429 받으면 **반드시 `Retry-After` 만큼 대기**한 뒤 재전송. 즉시 재시도하면 backoff가 exponential로 늘어남.

### 8.3 실전 전략

- 클라이언트 라이브러리에 이미 **global throttler + per-chat throttler**가 붙어 있음:
  - grammY: `@grammyjs/transformer-throttler`.
  - python-telegram-bot: `AIORateLimiter`.
- 대량 전송(방송):
  - 30 msg/sec 글로벌을 못 넘기므로 **N명 × 1초/30** 으로 소요시간 계산.
  - 10,000명 → 최소 ~5분 이상.
- **채팅방에 편집(editMessageText)**은 send와 별개지만 역시 "편집 폭주"하면 제한됨.

### 8.4 참조 URL

- https://core.telegram.org/bots/faq#my-bot-is-hitting-limits-how-do-i-avoid-this

---

## 9. 파일 업/다운로드 크기 제한

### 9.1 Bot API (HTTPS)

- **Upload**: 봇이 파일을 보낼 때 **최대 50 MB** (문서 기준).
- 단 **공식 api.telegram.org** 경로로는 Bot API가 역사적으로 사진/비디오 등 포맷별 개별 제한이 있음.
- **Download**: `getFile`로 받은 `file_path`를 당길 때 **최대 20 MB** (Bot API의 대표적 제약).
- 초과 시 `Bad Request: file is too big`.

### 9.2 Local Bot API Server

- Telegram이 공식 오픈소스로 제공하는 **`telegram-bot-api` 바이너리**를 **자체 호스팅**하면:
  - **Upload 최대 2 GB, Download 최대 2 GB**로 확대.
  - 로컬 경로로 파일 직접 read — 다운로드 속도 ↑.
- 셋업: `telegram-bot-api --api-id=... --api-hash=... --local` (api_id/hash는 https://my.telegram.org 에서 발급).
- Claw가 영상/대용량 첨부를 다룬다면 **로컬 서버 사실상 필수**.

### 9.3 MTProto 직접

- 2 GB 상한은 Telegram 전체 프로토콜(MTProto)의 클라이언트 파일 크기 한계.
- MTProto를 직접 말하는 건 정상 봇 개발 범위가 아님(유저봇/커스텀 클라이언트 영역).

### 9.4 참조 URL

- https://core.telegram.org/bots/api#sending-files
- https://core.telegram.org/bots/api#using-a-local-bot-api-server

---

## 10. 음성/이미지 처리 (nanoclaw `/add-voice-transcription` 관점)

### 10.1 음성 메시지 (Voice note)

- Telegram voice note는 **OGG Opus** 컨테이너 (`voice.mime_type = "audio/ogg"`).
- 업데이트 수신 흐름:
  1. `message.voice.file_id` 확보.
  2. `getFile(file_id)` → `file_path` 리턴.
  3. `https://api.telegram.org/file/bot<TOKEN>/<file_path>` 로 GET → OGG 바이트.
  4. Whisper/AssemblyAI/로컬 whisper.cpp에 투입.
- **제한: 20 MB 다운로드 상한** → 긴 음성(수십 분)은 Local Bot API 서버 없으면 잘림.

### 10.2 일반 오디오 파일

- `message.audio` — 유저가 "파일로" 보낸 음악/긴 녹음. 메타(title/performer) 포함.
- `message.document` — MIME sniff 안 된 일반 파일. 여기에 WAV/FLAC가 올 수 있음.
- 파이프라인은 **세 필드를 모두 검사**하고 우선순위 `voice → audio → document(audio/*)` 순.

### 10.3 이미지

- `message.photo`는 **해상도별 썸네일 배열**. 마지막 요소가 원본(보통).
  ```json
  "photo": [{"file_id":"...small"}, {"file_id":"...medium"}, {"file_id":"...full"}]
  ```
- 고해상도가 필요하면 배열 마지막 `file_id`의 `getFile`. 여전히 20 MB 상한 주의.
- `message.document`로 사진 올라올 수도 있음(압축 안 하고 보낸 경우) — `mime_type`이 `image/*`.

### 10.4 Transcription 봇 권장 흐름

1. privacy OFF는 **불필요** — 유저가 봇에게 직접 보낸 음성만 처리하면 되므로 기본 ON으로.
2. 받은 즉시 "처리 중..." 메시지 보내고 (`reply_to_message_id` 사용), 결과 나오면 `editMessageText`로 교체.
3. 실패 시 error report에 `file_unique_id`만 로깅(개인정보 회피).

### 10.5 참조 URL

- https://core.telegram.org/bots/api#voice
- https://core.telegram.org/bots/api#getfile

---

## 11. OpenClaw / Hermes / nanoclaw에서 Telegram 연결

> 이 섹션은 프로젝트 내부 규약이며, 실제 키 이름은 각 리포의 최신 README를 한 번 더 확인할 것.
> (본 세션에서 소스 조회가 제한되어, 아래는 학습 메모 상의 통상 명명 기준.)

### 11.1 OpenClaw — `channels.telegram.*`

- 선언형 설정 트리에서 Telegram 채널을 여는 표준 패턴:

  ```yaml
  channels:
    telegram:
      enabled: true
      token: ${TELEGRAM_BOT_TOKEN}
      mode: long_polling          # or webhook
      webhook:
        url: https://my.tld/tg
        secret: ${TG_WEBHOOK_SECRET}
      allowed_chats: [-1001234567890]   # 제한 없으면 생략
      route_to: agent_A1
  ```
- `route_to`는 어느 에이전트에게 업데이트를 던질지. 여러 채널을 선언해 봇 N개를 각 A에 매핑.
- privacy mode는 OpenClaw 쪽에서 제어 못 함 — BotFather에서 설정.

### 11.2 nanoclaw — `/add-telegram` 스킬

- 대화형 셋업: `/add-telegram` 실행 → 토큰 입력 요청 → `.env`에 기록 + 어댑터 핸들러 자동 등록.
- 음성 지원 원하면 이어서 `/add-voice-transcription`.
- 스웜 구성: 봇을 여러 개 추가하려면 `/add-telegram`을 여러 번 (각기 다른 토큰/라벨).

### 11.3 Hermes — 환경변수 `TELEGRAM_BOT_TOKEN`

- 가장 얇은 수준. 기본값으로 단일 봇 long polling.
- 여러 봇이면 `TELEGRAM_BOT_TOKEN_A1`, `_A2` 식으로 나열 + 런타임에서 Launcher가 각각 프로세스/태스크 기동.
- webhook 전환은 `TELEGRAM_WEBHOOK_URL` 추가 시 자동.

### 11.4 공통 체크리스트

- [ ] BotFather에서 `/setjoingroups` on.
- [ ] 필요하면 `/setprivacy` off (그리고 기존 그룹 재초대).
- [ ] 토큰 `.env`/secret manager.
- [ ] 헬스체크: 봇을 자기와 1:1로 `/start` 해보고 echo 확인.
- [ ] 그룹 테스트: 별도 테스트 그룹에 초대 후 privacy 동작 확인.

### 11.5 참조 URL

- (프로젝트 리포 README — OpenClaw / Hermes / nanoclaw)
- https://core.telegram.org/bots/features

---

## 12. 함정 모음 — 실전 트러블슈팅

### 12.1 그룹 추가 전 admin 권한

- 봇을 그룹에 초대해도 **admin 권한이 없으면 못 하는 것**:
  - 다른 메시지 **삭제**.
  - 멤버 **ban/restrict**.
  - 핀 메시지.
  - **슈퍼그룹 topic** 조작.
- `promoteChatMember`는 **유저**(사람)를 admin으로 올릴 때 쓰는 것. 봇 자신을 admin으로 만들려면
  **그룹 운영자가 클라이언트에서 수동으로** 권한 체크해줘야 함.
- 봇이 `sendMessage`조차 실패한다면 그룹 설정에서 "Send Messages" 권한이 꺼져 있을 가능성.

### 12.2 privacy 토글 후 기존 그룹 무반응 (§3.3 재강조)

- 증상: `/setprivacy`를 disable로 바꾸고 배포했는데 일반 대화 업데이트가 안 들어옴.
- 원인: 이미 속한 그룹에 **서버 측 캐시된 privacy flag**가 남아 있음.
- 해결: 해당 그룹에서 봇 kick → 다시 add. **재부팅/재배포로는 안 됨** — 서버 상태 문제.

### 12.3 숨은 `@mention` 탐지 실패

- 유저가 "@claw_bot help me" 라고 **타이핑만** 한 경우 vs 유저가 **자동완성으로 선택**해서 보낸 경우 구분:
  - 자동완성 선택 시: `message.entities`에 `type: "mention"` + offset/length 포함.
  - 타이핑만: `entities` 없이 **텍스트로만** 존재 → 파서가 놓치기 쉬움.
- 또한 `type: "text_mention"`은 **공개 @handle이 없는 유저**를 멘션한 경우(entity 안에 `user` 객체가 들어있고 `@`가 없음).
- 봇 언급 라우팅을 만든다면 **entities 순회 + 텍스트 정규식 둘 다** 체크하는 것이 안전.

### 12.4 `getUpdates` 409 Conflict

- "terminated by other getUpdates request" — 다른 프로세스가 동일 토큰으로 돌고 있음.
- 구 배포를 내리지 않고 새 배포를 띄우면 양쪽이 싸움.
- 해결: 구 프로세스 확실히 종료 / 또는 webhook으로 전환(둘이 공존 불가하므로 자동으로 한쪽만 살아남음).

### 12.5 webhook으로 바꿨는데 업데이트가 안 옴

- 체크:
  1. `getWebhookInfo` → `last_error_date`, `last_error_message` 확인.
  2. 인증서 체인(intermediate 누락이 흔함). `openssl s_client -connect host:443 -showcerts` 로 검증.
  3. `allowed_updates` 필터에서 원하는 타입을 빼먹었는지.
  4. 응답 코드가 **200이 아니면** Telegram이 재시도, 반복 실패 시 일시 중단.

### 12.6 MarkdownV2 이스케이프 깜빡 (§5)

- LLM이 생성한 텍스트엔 `.`, `-`, `!`, `(`, `)`가 반드시 나옴 → 미이스케이프 시 **전체 메시지 전송 실패**.
- 대응: **"plain" 또는 HTML** 모드를 기본값으로 두고, MarkdownV2는 명시적 포맷된 짧은 블록에만 쓰기.

### 12.7 파일 20MB 다운로드 벽 (§9)

- 유저가 올린 긴 음성/비디오에 대해 `getFile` 시 `file is too big`.
- 해결: Local Bot API 서버 배포(2GB까지) 또는 유저에게 분할 안내.

### 12.8 `callback_query` 응답 누락

- `answerCallbackQuery` 안 부르면 클라이언트가 로딩 스피너를 계속 돌림 → UX 버그로 체감.
- 서버가 긴 작업을 해야 한다면 **먼저 `answerCallbackQuery`로 ack**하고, 후속 결과는 `editMessageText`로 덮기.

### 12.9 참조 URL

- https://core.telegram.org/bots/api#getwebhookinfo
- https://core.telegram.org/bots/api#messageentity
- https://core.telegram.org/bots/faq

---

## 13. 체크리스트: Claw + Telegram 프로덕션 런

- [ ] BotFather에서 토큰 발급, `.env`에 저장, git-ignore.
- [ ] `/setcommands`로 슬래시 커맨드 목록 등록(유저 UX 크게 개선).
- [ ] `/setdescription`, `/setabouttext` 작성 — 빈 봇은 스팸으로 보임.
- [ ] privacy 모드 의도에 맞게 설정 (§3). 이미 배포된 그룹이라면 재초대.
- [ ] Webhook이면 `secret_token` 검증 로직, HTTPS 체인 체크.
- [ ] Long polling이면 단일 인스턴스 보장(락 or HA에선 webhook).
- [ ] Rate limiter 라이브러리 활성화 (§8).
- [ ] MarkdownV2 대신 HTML 또는 plain 기본.
- [ ] 20MB 초과 파일 시나리오 고민 (§9, Local Bot API).
- [ ] 다봇 스웜이면 토큰↔계정 매핑 저장 (§2).
- [ ] 429 수신 시 `Retry-After` 준수.
- [ ] 로그에 `chat_id`, `message_id`만; 유저 평문은 별도 보호 저장소.
- [ ] 주기적 헬스: `getMe`를 1분마다 ping → 토큰 회수 / 네트워크 장애 조기 감지.

---

## 14. 빠른 레퍼런스 (치트시트)

| 항목 | 값 |
|---|---|
| 메시지 텍스트 최대 | 4096 문자 |
| 캡션 최대 | 1024 문자 |
| callback_query.data | 64 bytes |
| Bot API 업로드 | ~50 MB |
| Bot API 다운로드 (`getFile`) | 20 MB |
| Local Bot API 업/다운로드 | 2 GB |
| 채팅당 송신 레이트 | ~1 msg/sec |
| 그룹 대량 전송 | ~20 msg/min |
| 글로벌 송신 레이트 | ~30 msg/sec |
| MarkdownV2 예약문자 | `_ * [ ] ( ) ~ \` > # + - = \| { } . !` |
| 봇 handle 접미사 | 반드시 `bot` |
| 계정당 봇 수 | 제한 있음 — FAQ 재확인 |
| Long polling 동시 인스턴스 | 1 |
| Webhook 지원 포트 | 443 / 80 / 88 / 8443 |

---

## 15. 종합 참조

- **Bot API 레퍼런스 (메서드/타입)**: https://core.telegram.org/bots/api
- **봇 기능 개요 (privacy / inline / keyboards / payments)**: https://core.telegram.org/bots/features
- **FAQ (제한/레이트/운영)**: https://core.telegram.org/bots/faq
- **Local Bot API Server**: https://github.com/tdlib/telegram-bot-api
- **(참고) grammY 문서**: https://grammy.dev
- **(참고) python-telegram-bot**: https://docs.python-telegram-bot.org

---

> 문서 끝. 수치·정책이 보이면 공식 3문서(api/features/faq)를 **반드시 교차 확인**.
> Telegram은 예고 없이 리밋을 조정한다. 특히 파일 크기와 레이트는 분기별로 재검증할 것.
