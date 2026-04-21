# 11b. Honcho — peer 기반 장기 기억 + dialectic user modeling 레이어

> **목적**: Honcho(plastic-labs)가 **무엇**이고, Hermes가 **어떻게** 붙여 쓰는지, 내(nini) ARCHITECTURE(B/A/C/D)에 넣을 때 **어디에 얹는 게 맞는지** 판단하기 위한 참조 문서.
> **조사일**: 2026-04-19.
> **소스 제약**: 이 세션에서 `raw.githubusercontent.com/plastic-labs/honcho`·`honcho.dev`·`NousResearch/hermes-agent` 원본은 **fetch 거부**로 직접 확인 실패. 확실한 근거는 **로컬 `05_hermes_harness.md`(Hermes 측에서 본 Honcho 통합 서술)**. Honcho 서버 측 내부 구현(엔드포인트 경로·DB 스키마 등)은 **미명시**로 표기한다.
> **원칙**: 추측 금지. "Hermes가 이렇게 부른다"는 확정, "Honcho가 내부적으로 이렇게 저장한다"는 로컬 문서에 쓰인 만큼만.

---

## 1. Honcho 개요 — plastic-labs가 만든 "LLM을 위한 장기 기억 + 사회적 인지" 레이어

Honcho는 Plastic Labs(plastic-labs.com)에서 개발한 **dialectic user modeling** 서비스다. 한 줄 요약:

> LLM 앱이 "이 사용자는 어떤 사람인가"를 세션 간에 **지속**시키고, 상대(사용자·다른 에이전트)에 대한 **표상(representation)**을 dialectic하게 쌓아올릴 수 있게 해주는 peer 중심 메모리 서버.

"dialectic"이라는 단어는 여기서 "메시지를 쌓아두기만 하는 로그"가 아니라, **상대방 모델을 계속 갱신·질의**할 수 있다는 의미로 쓰인다. 로컬 문서(`05_hermes_harness.md` §8.1)는 다음과 같이 요약한다:

> Honcho = Plastic Labs의 "dialectic user modeling" 서비스. peer 단위로 메시지 이력을 받아 **user / AI 양쪽의 representation**을 생성해줌. Hermes는 이걸 cross-session user model로 씀.

핵심은 **"peer 단위"**, **"양쪽의 representation"**, **"cross-session"** — 이 세 키워드다.

Honcho가 경쟁하는 지점:
- LangChain `ConversationBufferMemory` 같은 **세션 내부 메모리** → Honcho는 세션 간에 살아남음.
- Chroma/Qdrant 같은 **벡터 스토어** → Honcho는 벡터 검색 자체보다 "peer 관계 + ToM" 레이어를 얹음.
- 파일 기반 `USER.md`/`MEMORY.md` → Honcho는 서버에서 구조화해 관리.

중요한 구분: Honcho는 "RAG 문서 저장소"가 아니라 **"peer 관계 모델"**이다. 지식 문서 검색은 별 도구에 맡기고, Honcho는 **"지금 이 peer는 누구인가 / 어떻게 말해야 하나"**에 집중한다.

---

## 2. 핵심 개념

### 2.1 Peer

Honcho의 1차 엔티티. **사람이든 에이전트든 모두 peer**. 즉 "user는 peer", "AI는 peer" — 대등하게 취급한다.

Hermes 측 세팅(`05_hermes_harness.md` §8.3)에서 확인된 peer 필드·옵션:

```yaml
User peer:
  name: owner           # 실제는 하드코딩이 아니라 사용자 지정
  observeMe: True

AI peer:
  name: agentPeer
  observeMe: True
  observeOthers: True
```

- `observeMe=True` — 이 peer에 대한 표상(representation)을 Honcho가 빌드하도록 허용.
- `observeOthers=True` — 이 peer가 **다른 peer**를 관찰해서 자기 내부 표상을 빌드.
  - 이게 AI peer에서만 켜지는 이유: AI는 "user에 대한 이해"를 갖고 응답해야 하니까.
  - Hermes 문서 주석상 openclaw-honcho 쪽은 `observeOthers=false`였다 — 즉 "AI가 user를 모델링"하는 기능을 Hermes가 **일부러 켠** 것.

> 주의: 위 필드명(`observeMe`/`observeOthers`)이 Honcho SDK의 실제 키명인지는 Hermes 측 문서에 나온 **표현**이다. 서버 API 스펙에서의 정확한 camelCase/snake_case 변환은 **미명시**.

### 2.2 Session

**peer 간 대화의 그릇**. 한 세션에 여러 peer가 참여할 수 있음(최소: user peer + AI peer).

세션에 메시지를 기록하면, Honcho는 그 세션을 참조해 각 peer의 representation을 업데이트한다.

Hermes에서 확인된 사용 패턴:
- **디렉토리 → 세션 매핑**: `hermes honcho map <name>`로 "현재 작업 디렉토리"를 Honcho 세션 이름에 묶는다. 즉 프로젝트별로 세션이 따로 살아남음.
- `hermes honcho sessions`로 매핑 목록 확인.

세션 내부에서 할 수 있는 대표 호출 2가지(Hermes가 실제로 쓰는):
1. `session.context()` — **이 세션의 요약/컨텍스트**를 가져온다(문자열 또는 token 캡 지정). Hermes는 이것을 system prompt 초기 주입에 1회 쓴다.
2. `peer.chat()` — **이 peer에 대한 자연어 질의**(dialectic query). "이 peer는 X에 대해 뭘 아나?" 같은 자연어를 던지면, Honcho가 해당 peer의 representation을 근거로 답을 합성해준다.

세션 필드(`id`, `metadata`, `created_at` 등)의 정확한 스키마는 **미명시**.

### 2.3 Dialectic model — 상대방에 대한 Theory of Mind

Honcho의 **간판 기능**. 단순히 "과거 메시지 벡터 검색"이 아니라, peer에 대해 쌓인 관찰을 기반으로 **자연어 질의**를 받는다.

예시(의미적 형태, 실제 문법은 SDK 확인 필요):

```
honcho.peer("owner").chat("이 사람이 선호하는 답변 스타일은?")
→ "길고 구조화된 한국어, 코드 블록 선호, 추측보다 '미명시' 표기를 좋아함"
```

즉 Honcho 내부에서 **LLM을 호출**해 "이 peer의 누적 메시지들로 보아…"를 합성한다. 그래서:
- 비용 발생 — dialectic 쿼리 1회 = LLM 호출 1회 이상.
- 지연 발생 — Hermes가 "다음 턴에 쓸 dialectic 결과를 **미리** 백그라운드로 fetch"하는 이유가 이것(§6.1 참고).

### 2.4 Representations — peer가 다른 peer를 어떻게 이해하는지

핵심 대칭: A peer 입장에서 "B는 이런 사람"이라는 표상이 존재하고, **A와 B가 각각 다른 표상을 가질 수 있다**.

예:
- User peer(`owner`)의 AI peer(`agentPeer`)에 대한 표상 = "이 AI는 꼼꼼하고 출처 표기를 한다"
- AI peer의 User peer에 대한 표상 = "이 user는 긴 한국어 응답, 실증적 근거를 선호"

Hermes의 `hermes honcho identity` 명령이 바로 **현재 AI peer의 표상을 보여주는** 창구:
```bash
hermes honcho identity                 # 표시
hermes honcho identity <FILE>          # 파일(SOUL.md)로 seed
```

표상은 **seed** 가능: `seed_ai_identity(SOUL.md content)`로 `<ai_identity_seed>` 태그로 래핑한 assistant 메시지를 세션에 삽입해 초기 페르소나를 심는다(`05_hermes_harness.md` §8.3).

---

## 3. 아키텍처

### 3.1 구성 요소

- **Honcho core (서버)** — HTTP API 서버. REST 또는 유사 인터페이스 추정. 정확한 엔드포인트 경로는 **미명시**(이 세션에서 README·docs 원문 fetch 실패).
- **클라이언트 SDK** — Python / TypeScript 제공(plastic-labs 공식). Hermes는 Python SDK를 사용한다고 문서상 추정되지만 import 경로까지는 이 로컬 자료에 **미명시**.
- **백엔드** — 일반적으로 PostgreSQL + pgvector가 쓰인다는 맥락 이해이지만, Honcho 레포의 `docker-compose.yml` 실제 구성은 이 세션에서 **미확인**. "미명시"로 둔다.
- **LLM 프로바이더** — OpenAI / Anthropic 등 dialectic 합성용 LLM이 플러그 가능(이것도 레포 설정 기반, 본 세션 직접 확인 못함 → **미명시**).

### 3.2 데이터 흐름(추정·부분 확인)

```
[클라이언트(Hermes 등)]
    │  SDK
    ▼
[Honcho 서버]
    ├── 메시지 저장(세션 단위)
    ├── 표상 업데이트(background job일 가능성 — 미명시)
    ├── dialectic 합성(LLM 호출)
    └── context 요약(LLM 호출 가능)
         │
         ▼
    [DB (pgvector 추정 — 미명시)]
```

확실한 것은 **비동기 백그라운드로 표상을 빌드할 수 있다**는 설계 의도. Hermes 쪽도 "prefetch thread"로 보완하는 걸 보면 HTTP 지연이 200~800ms 수준은 나온다는 경험이 있다(§6.1).

---

## 4. 설치·운영

### 4.1 두 가지 배포 경로

1. **Self-host** — Docker compose로 로컬 기동. 레포 루트의 docker-compose 파일 이용. 컴포즈에 포함되는 서비스 목록 정확히는 **미명시**(예상: honcho API + postgres).
2. **Cloud** — `honcho.dev`에서 관리형 서비스 제공. API 키 발급 → SDK에 주입.

### 4.2 환경변수 / 설정

Hermes 관점에서 확인된 설정 지점:

```bash
# API 키
HONCHO_API_KEY=...

# 또는 config 파일
~/.honcho/config.json   # { "enabled": true, "api_key": "..." } 형태(정확한 필드는 미명시)
```

`~/.honcho/config.json`이 `enabled=true`여야 Hermes가 붙는다(`05_hermes_harness.md` §8.6).

### 4.3 Hermes 측 CLI (참고)

Hermes는 아예 `hermes honcho` 서브커맨드 트리를 제공:

```bash
hermes honcho setup                          # 대화형 토큰/peer 이름
hermes honcho status
hermes honcho sessions                       # dir → session 맵
hermes honcho map <name>                     # 현재 dir를 session 이름에 매핑
hermes honcho peer                           # peer 이름·dialectic 설정
hermes honcho peer --user NAME
hermes honcho peer --ai NAME
hermes honcho peer --reasoning LEVEL         # minimal|low|medium|high|max
hermes honcho mode [hybrid|honcho|local]
hermes honcho tokens --context N             # session.context() 토큰 캡
hermes honcho tokens --dialectic N           # dialectic 결과 char 캡
hermes honcho identity                       # 현재 AI peer 표상 표시
hermes honcho identity <FILE>                # 파일(SOUL.md)로 seed
hermes honcho migrate                        # OpenClaw-native → Hermes+Honcho
```

이 CLI 구조 자체가 "Honcho를 쓸 때 조작해야 하는 노브"의 체크리스트로 쓸만하다. 자체 도구를 만들 때도 이 수준은 건드리게 된다.

---

## 5. API 핵심 엔드포인트(개념 수준)

원문 README·docs의 **정확한 URL 경로는 이 세션에서 미확인** — 따라서 **개념 단위**로만 정리한다.

### 5.1 필수 기본 동작(개념)

| 동작 | 설명 |
|---|---|
| peers 생성 | `name` + 관찰 플래그(`observeMe`·`observeOthers` 상당)로 peer 리소스 생성 |
| sessions 생성 | 참여 peer 목록 지정, 세션 id 반환 |
| 메시지 저장 | (session_id, peer_id, role, content) 추가 |
| 메시지 검색 | 벡터 검색 또는 키워드 검색(벡터 여부는 미명시) |
| session.context() | 세션 컨텍스트 요약/발췌 반환 (Hermes 확정) |
| dialectic query (peer.chat) | "이 peer는 X에 대해 뭘 안다고 생각하나?" 자연어 질의 (Hermes 확정) |
| representation 조회 | peer에 대한 현재 표상 표시 (Hermes `identity` 명령이 이걸 래핑) |

### 5.2 Hermes가 실제로 호출하는 2개 (확인)

1. `session.context()` → 세션 시작 시 1회, system prompt 조립용. **토큰 캡** 존재(`hermes honcho tokens --context N`).
2. `peer.chat(질의)` → 턴 직후 background thread에서 prefetch. **문자 캡** 존재(`hermes honcho tokens --dialectic N`).

이 둘이 Hermes가 실제로 비싸게 쓰는 **호출 핫패스**. 이 외의 엔드포인트(예: admin·bulk export 등)의 존재는 본 세션에서 **미확인**.

---

## 6. Hermes 통합 (`docs/honcho-integration-spec.md`)

이 섹션은 `05_hermes_harness.md` §8 전체를 축약·재구성한 것. 원본 스펙 문서 `docs/honcho-integration-spec.md`는 본 세션에서 직접 읽지 못했으므로, **로컬 요약본에 실린 범위까지만** 인용한다.

### 6.1 Baked-in 통합

- `AIAgent.__init__`에 **직접 박혀 있다**. 플러그인 경계 없음 — Hermes의 agent 객체가 Honcho client를 필드로 갖고 산다.
- 세션 시작 시 1회:
  - `session.context()` + `peer.chat()` 결과를 `_cached_system_prompt`에 **한 번** 주입.
  - 이후 mid-session에서 **재-fetch 하지 않음**. prefix cache hit을 극대화하려는 설계.

### 6.2 Turn flow (핵심 다이어그램)

```
user msg
  → _honcho_prefetch()        (읽기 only: 이미 준비된 캐시를 pop, HTTP 없음)
  → _build_system_prompt()    (첫 턴만 조립, 이후 캐싱)
  → LLM 호출
  → response
  → _honcho_fire_prefetch()   (턴 끝에서 daemon thread 기동)
       ├─ prefetch_context()   thread  ┐
       └─ prefetch_dialectic() thread  ┴→ _context_cache / _dialectic_cache
```

**교훈**: HTTP 왕복 지연(200~800ms)을 **다음 턴에 이미 준비**시켜 숨긴다. OpenClaw-native honcho 통합(hook 기반)이 매 턴 블로킹이었던 것과의 결정적 차이라고 Hermes 문서가 직접 대조한다.

### 6.3 Peer 설정(재확인)

```yaml
User peer:
  name: owner
  observeMe: True

AI peer:
  name: agentPeer
  observeMe: True
  observeOthers: True   # openclaw 쪽은 False였음
```

### 6.4 Memory mode (per-peer)

Hermes는 로컬 파일 메모리(`USER.md`, `MEMORY.md`)와 Honcho를 **중첩**해서 쓴다:

```yaml
user_memory_mode: hybrid | honcho | local
agent_memory_mode: hybrid | honcho | local
memoryMode: hybrid   # shorthand fallback
```

| mode | 효과 |
|---|---|
| `hybrid` | 로컬 파일 + Honcho **모두** 기록(기본) |
| `honcho` | Honcho only — 해당 로컬 파일 비활성 |
| `local` | 로컬 only — Honcho sync skip |

스위치: `hermes honcho mode [hybrid|honcho|local]` (shorthand만 제공).

### 6.5 Dynamic reasoning level

Hermes는 **사용자 메시지 길이**에 따라 dialectic reasoning level을 동적으로 상향:
- 짧은 메시지 → low
- 400자 넘으면 → high까지 자동 상승
- 사용자는 **floor**만 지정: `hermes honcho peer --reasoning LEVEL`
- `max`는 절대 auto 상승 대상이 아님.

---

## 7. OpenClaw QMD와의 차이·보완

전제: OpenClaw의 QMD(Query Markdown Database)는 **파일 기반·키워드 검색·에이전트별 격리**가 설계.

### 7.1 축별 비교

| 축 | OpenClaw QMD | Honcho |
|---|---|---|
| 저장 | 파일(.md 등) | 서버 + DB(pgvector 추정, 미명시) |
| 검색 | 키워드·grep | 벡터 + dialectic 자연어 질의 |
| 단위 | 에이전트별 격리 파일 | peer 단위 글로벌 + session 속함 |
| 관계 모델링 | 없음(플랫) | peer ↔ peer representation |
| cross-session | 파일이면 자동이지만 수동 관리 | 네이티브(세션 간 peer 지속) |
| LLM 호출 | 없음(검색만) | dialectic 쿼리마다 LLM 호출 |
| 운영 부담 | 파일시스템만 | 서버·DB·LLM 키 |

### 7.2 B/A/C/D 축에서 각자 사용 지점(내 ARCHITECTURE 관점)

- **A (도메인 전문가 에이전트들)**: 문서·근거 검색은 QMD가 여전히 적합(파일 기반, 감사 쉬움, 에이전트별 격리).
- **B (판별자)**: peer 관계 모델이 필요할 때(= "A1은 지금 유저한테 어떤 스타일이어야 하나?") Honcho의 dialectic이 유리.
- **C (일상·루틴)**: 단순 alert/cron은 Honcho 불필요. "사용자 컨디션·선호 기억"이 필요해지면 고려.
- **D (집필·성찰)**: 장기 자기표상(AI identity)이 의미 있을 때 Honcho의 `identity` 모델이 가치 있음. 단, 일회성 집필엔 과함.

---

## 8. ARCHITECTURE에 Honcho를 넣는다면

### 8.1 peer 매핑 초안

- `owner` peer = 나(사람). `observeMe=True`.
- `B` peer = 판별자 에이전트. `observeMe=True, observeOthers=True`. (A들을 관찰)
- `A1`, `A2`, … peer = 각 도메인 전문가.
  - `A*.observeMe=True` — 자기 스타일·실력 표상 쌓기.
  - `A*.observeOthers`는 **사용자만** 관찰하게 True, 다른 A는 False(에이전트 간 간섭 최소화).
- `C` peer, `D` peer는 필요 시 추가.

### 8.2 어디에 제일 잘 맞나

1. **A1의 "사용자 프로필 기억"** — A1이 "이 user는 ___한 사람"을 유지해야 반복 응답 품질이 올라감. 지금은 QMD로 대체 가능하지만, 관계 뉘앙스(톤·선호)는 Honcho가 더 자연스러움.
2. **B의 "A1은 현재 어떤 스타일이 잘 맞나" 추론** — B는 A 선택뿐 아니라 **prompt 조율**도 한다. "owner peer는 지금 짧은 답을 원할까?" 같은 dialectic 질의가 B의 의사결정에 직접 input.
3. **cross-session 지속** — 프로젝트 디렉토리를 세션에 매핑(Hermes 방식 차용)해서, 프로젝트별 사용자 모델을 분리.

### 8.3 구체 시나리오

```
# 세션 시작 (프로젝트 X 디렉토리)
B._init():
    ctx = session.context(tokens=2000)
    owner_style = peer("owner").chat("현재 선호 답변 스타일과 금기?")
    system_prompt = base + ctx + owner_style

# 유저 요청 들어옴
B.route(user_msg):
    if "코드" in user_msg:
        target = A_engineer
    else:
        target = A_domain

    # A에게 보낼 prompt에 owner 표상 injection
    a_prompt = user_msg + "\n\n[사용자 선호]\n" + owner_style

# 턴 종료
B._fire_prefetch():
    # 다음 턴 준비 — Hermes식 pattern
    background(session.context)
    background(peer("owner").chat("이 대화 흐름에서 짜증 신호?"))
```

요점: **블로킹 경로에 dialectic 넣지 말 것**. Hermes가 prefetch thread로 숨기는 이유가 곧 내가 따를 규칙.

### 8.4 주의점

- **seed**는 신중하게. `<ai_identity_seed>` 한번 넣으면 표상이 그 방향으로 끌려감. 초기 SOUL.md는 실험 세션에서 시험 후 확정.
- **토큰 캡** 반드시 설정. `session.context()`가 무한정 커지면 system prompt가 cache 깨뜨림.

---

## 9. 비용·성능

### 9.1 PostgreSQL 운영 부담

- Self-host 시 Postgres 운영 필요. pgvector 인덱스 튜닝(추정) → 1인 운영 레벨에선 작지 않은 숙제.
- Cloud(`honcho.dev`) → 운영 부담은 외주, 대신 요금·데이터 주권 이슈.
- 정확한 스토리지 스키마·인덱스 타입은 이 세션에서 **미명시**.

### 9.2 LLM 호출 빈도

- dialectic 쿼리 = LLM 호출. 턴마다 1~N회 추가.
- `session.context()`도 합성형이면 LLM 호출 포함(미명시, 그러나 요약이 LLM인 게 일반적).
- Hermes가 **turn당 1회로 제한 + prefetch로 숨김**하는 패턴이 비용·지연 둘 다 막는 기본기.

### 9.3 대체 방안(직접 임베딩 + Chroma)

Honcho를 안 쓰고 비슷한 걸 꾸리려면:

| 기능 | 대체 |
|---|---|
| 메시지 벡터 저장 | Chroma / Qdrant / pgvector 직접 |
| session 개념 | 로컬 sqlite 테이블 |
| dialectic 쿼리 | LLM + 프롬프트 직접 작성 ("아래 메시지들로 보아…") |
| representation 지속 | 자체 요약 파일(`USER.md` 스타일) |
| peer 관계 | 직접 테이블 설계 |

→ **가능은 하지만**, dialectic의 "표상 자동 업데이트" 부분을 직접 만들면 그게 곧 Honcho 재구현이다. 진입점은 "Chroma + 수동 요약 파일"로 시작해, 관계 모델이 절실해질 때 Honcho로 옮기는 게 현실적.

---

## 10. 결정 가이드

### 10.1 Honcho 도입이 "맞는" 조건

- peer 수가 **5개 이상**(다에이전트 오케스트레이션).
- **장기 관계 모델**이 필요 — 사용자 선호·컨디션·말투가 주·월 단위로 변하고 그걸 반영해야 함.
- **에이전트끼리 서로의 표상**을 갖는 구조가 실제로 쓰임(예: B가 A를 평가, A가 user를 읽음).
- 운영 레이어(Postgres 또는 cloud)를 감당할 수 있음.
- LLM 호출 1~2회/턴 추가 비용 허용.

### 10.2 Honcho 없이도 되는 경우

- 단순 **knowledge RAG**면 충분 → Chroma + 파일 메모리로 족함.
- 에이전트가 1~2개고 세션이 짧음 → 로컬 파일 메모리로 족함.
- 비용·지연 민감 — dialectic이 매 턴 LLM 호출을 더한다는 점을 용납 못함.
- 운영 최소화가 우선(1인, Day 1 데몬 수준).

### 10.3 내 기준(잠정)

- **Day 1**: Honcho 없이 시작. 파일 메모리(QMD 스타일) + Chroma로 RAG만. B는 표상 없이 규칙 기반 라우팅.
- **Day N(필요 신호 뜨면)**: B의 "A 선택·스타일 조율" 품질이 사용자 피드백으로 막힐 때 Honcho 도입. 그때 Hermes의 통합 spec을 거의 그대로 베껴 prefetch 패턴 먼저 박기.
- **절대 하지 말 것**: 블로킹 경로에 dialectic 쿼리 직결. 초기 seed를 테스트 없이 확정. Postgres를 계획 없이 self-host.

---

## 부록 A. 이 문서에서 "미명시"로 남긴 항목

- Honcho 서버의 정확한 REST 엔드포인트 경로(`/peers`, `/sessions/{id}/messages` 등 예상은 되지만 본 세션 원문 미확인).
- Honcho 레포 `docker-compose.yml`의 정확한 서비스 구성과 이미지 태그.
- PostgreSQL + pgvector 사용 여부의 공식 명시(일반적 관례로 추정).
- Python/TS SDK 패키지명·정확한 import path.
- `peer.chat`/`session.context`의 응답 스키마 필드.
- `~/.honcho/config.json`의 전체 필드 집합.
- `peer`의 `observeMe`·`observeOthers`가 SDK에서 정확히 어떤 키명(camelCase vs snake_case)인지.
- dialectic 쿼리의 내부 구현(어떤 모델, 어떤 프롬프트 체인).

이들은 **Honcho 레포·docs 원문을 다음 세션에서 직접 fetch**해 확정할 것.

## 부록 B. 확인된 참고 파일

- `/home/nini/.claude/downloads/study/05_hermes_harness.md` — Hermes Agent 하네스 해부. §8 전체가 Honcho 통합.
- Hermes 레포 내부의 `docs/honcho-integration-spec.md` — **원문 미확인**, §6 서술은 위 로컬 문서를 경유.
- plastic-labs/honcho 레포 README — **원문 미확인**.
- honcho.dev docs — **원문 미확인**.
