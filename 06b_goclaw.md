# GoClaw — OpenClaw Go 포팅 (보안·성능 중심 게이트웨이)

> 출처: GeekNews 요약 `https://news.hada.io/topic?id=28310` (2026-04-08경 작성) + 공식 `https://goclaw.sh`
> GitHub: `https://github.com/nextlevelbuilder/goclaw`
> 포지셔닝: "AI를 쓰는 앱"이 아니라 **"AI 팀을 운영하는 인프라"** — 에이전트 운영 레이어
> 이 문서의 모든 수치·주장은 벤더 자체 주장. 실측·검증 필요 표시 함.

---

## 0. 한 줄 요약

**OpenClaw(Node/Python 기반 멀티 에이전트 게이트웨이)를 Go로 재작성**해서,
- 단일 바이너리 ~25MB, 시작 <1초, 런타임 의존성 없음
- 5계층 보안 + PostgreSQL Row-Level Security(RLS) 멀티테넌시
- Anthropic 프롬프트 캐싱 최대 90% 절감 주장
- 20+ LLM provider / 7 채널 / MCP / OpenTelemetry 지원

B/A/C/D 아키텍처 관점에서: **Day 1~30에 OpenClaw로 시작 → 운영 안정 후 GoClaw로 마이그레이션 검토**가 자연스러운 경로.

---

## 1. 생태계에서의 위치 (GeekNews 프레이밍)

에이전트 생태계 3단계:
1. **단일 LLM 앱** — ChatGPT, Claude 데스크톱
2. **에이전트 프레임워크** — AutoGPT, **OpenClaw**
3. **에이전트 운영 인프라** — **GoClaw** ← 이 계층

즉 OpenClaw가 "프레임워크"라면 GoClaw는 "운영 레이어"라는 주장.

---

## 2. 설치 및 기본 실행

### 2.1 설치
```bash
go install github.com/nextlevelbuilder/goclaw@latest
# 또는 릴리스에서 바이너리 다운로드 (Go 런타임 불필요)
```

### 2.2 CLI 두 개
```bash
# 서버(게이트웨이) 기동
goclaw server --config goclaw.yaml

# 에이전트 팀 배포
goclaw agent deploy --team research-squad.yaml
```

OpenClaw의 `openclaw gateway` + `openclaw agents add`와 대응.

### 2.3 기대 시작/크기
- 바이너리: ~25MB
- 콜드 스타트: <1s
- 동시 에이전트: 수천 개 수준 (벤더 주장, 검증 필요)

---

## 3. 5계층 보안 (Security Stack)

OpenClaw에서 CVE-2026-25253 같은 이슈가 있었는데 GoClaw는 "patched" 상태로 명시.

| 계층 | 설명 | 왜 중요 |
|---|---|---|
| 1. Rate limiting | 채널/테넌트별 요청 제한 | 봇·남용·비용 폭주 차단 |
| 2. SQL/Prompt injection 탐지 | 패턴·허용 리스트 | 쿼리 변조, 시스템 프롬프트 탈옥 |
| 3. SSRF 보호 | 내부망 URL 차단 | 에이전트가 169.254, 10.x 접근 방지 |
| 4. Shell pattern matching | 위험 명령 차단 | `rm -rf /`, fork bomb 등 |
| 5. AES-256-GCM 암호화 | 저장·전송 민감정보 | API key, OAuth token, 대화 내역 |

B/A/C/D 관점 연결:
- **A4 코딩 담당**이 쉘 도구를 직접 쓰게 할 때 계층 4가 유용
- **C(감시자)** 가 계층 1·2 로그를 읽어서 일일 리포트에 포함

---

## 4. 멀티테넌시 — PostgreSQL RLS

```sql
-- RLS 활성화 예시
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON conversations
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

"Zero data leakage between organizations, guaranteed" (벤더 주장).

유즈케이스:
- 가족·지인용으로 여러 계정을 하나의 GoClaw에 태우는 경우
- 유료 서비스로 확장할 때 고객사별 격리
- **개인 1인 운영이면 RLS는 과잉**. 계속 OpenClaw로도 충분.

---

## 5. 멀티 에이전트 기능

| 기능 | 의미 | OpenClaw 대비 |
|---|---|---|
| Shared task boards | 에이전트 간 공유 보드 | OpenClaw의 bindings·그룹 확장 |
| Conversation handoff | 대화 넘기기 | OpenClaw sessions_spawn에 handoff UX 얹음 |
| Evaluate loops | 품질 검증 루프 | judge 에이전트 패턴 내장 |
| Quality gates | 특정 조건 전 메시지 차단 | OpenClaw hook 비슷 |

**handoff vs spawn**:
- spawn: 새 세션 생성 (OpenClaw 기본)
- handoff: 기존 세션 소유권을 다른 에이전트에게 넘김 (GoClaw 특화)

---

## 6. 지원 범위

### 6.1 LLM Provider (20+)
Anthropic, OpenAI, Google Gemini, Groq, Mistral, DeepSeek, xAI, Cohere, **Ollama**, 기타 OpenAI 호환 엔드포인트.

→ ARCHITECTURE "졸업 사다리" 관점: Ollama 지원이 공식이라 **로컬 LLM 전환 시 설정만 바꾸면 됨**.

### 6.2 채널 (7)
Telegram, Discord, Slack, **Zalo**, **Feishu/Lark**, WhatsApp, WebSocket

→ 한국·아시아 기본 채널(KakaoTalk)은 공식 미지원. 커스텀 어댑터 필요.

### 6.3 MCP 통합
- MCP 프로토콜 클라이언트로 동작
- 40+ built-in tools (벤더 주장, 목록 미공개 상태 — 확인 필요)

### 6.4 관측
- OpenTelemetry 트레이싱 기본 내장 (OTLP exporter)
- PostgreSQL **벡터 저장소** (pgvector 추정)

---

## 7. 프롬프트 캐싱 — 90% 절감 주장 검증

### 7.1 벤더 주장
"Anthropic prompt caching을 자동 적용해서 최대 90% 비용 절감"

### 7.2 실제 계산 (Sonnet 4.6 기준)
- Input $3/M → cache read $0.30/M (0.1x)
- **100% 캐시 read 가정 시 최대 절감율**:
  (3 - 0.3) / 3 = **90%** ← 이게 "90%"의 근거
- 현실적 캐시 히트율 60-75% 가정 시: 실제 절감 **54-68%**

### 7.3 우리 study 08c_prompt_caching.md와 연결
- breakpoint 4개 활용
- TTL 5분 주의
- team_dna·SOUL·AGENTS 순서 고정해야 히트율 유지

---

## 8. OpenClaw vs GoClaw 결정 매트릭스

| 상황 | 권장 |
|---|---|
| Day 1~30, B·A·C·D 실험 | **OpenClaw** (개발 속도, 커뮤니티 자료) |
| 운영 안정, 여러 사용자 | **GoClaw** 마이그레이션 검토 |
| 메모리·CPU 빡빡한 VPS | **GoClaw** (~25MB) |
| Node/Python 생태계 플러그인 많이 씀 | **OpenClaw** 잔류 |
| 멀티 테넌트 SaaS 확장 | **GoClaw** 필수 |
| Ollama·로컬 LLM 전환 시점 | 둘 다 가능, GoClaw 설정이 더 명시적 |
| CVE 우려 큼 | **GoClaw** (patched 주장) |
| KakaoTalk 필수 | 둘 다 커스텀 어댑터 필요 |

---

## 9. 마이그레이션 경로 (가상)

OpenClaw → GoClaw를 생각한다면:

### 9.1 대응되는 개념
| OpenClaw | GoClaw | 비고 |
|---|---|---|
| `openclaw gateway` | `goclaw server` | 설정 포맷은 YAML 호환 여부 확인 필요 |
| `agents add` | `agent deploy --team *.yaml` | 팀 단위 정의 |
| bindings[] | shared task boards | 의미론 약간 다름 |
| sessions_spawn | spawn + handoff | handoff가 추가 |
| contextPruning: cache-ttl | (기본 내장) | GoClaw는 default on |
| hooks | quality gates | 이름만 다른 유사 개념 |

### 9.2 마이그레이션 체크리스트
1. [ ] team_dna.md·SOUL.md·AGENTS.md **그대로 이식 가능** (Agent SDK 기반이면)
2. [ ] 세션 JSONL 포맷 호환 여부 확인 (`~/.openclaw/agents/*/sessions/*.jsonl`)
3. [ ] 설정 YAML 키 명 변환 작업
4. [ ] 채널 OAuth/토큰 재발급 (보안 계층 바뀌어서 암호화 방식 차이)
5. [ ] MCP 서버 엔드포인트 재등록
6. [ ] 프롬프트 캐시 히트율 측정 재시작 (C가 추적)
7. [ ] 1주 병행 운영 후 컷오버

---

## 10. 리스크 및 유의점

### 10.1 벤더 주장 검증 필요 항목
- [ ] "동시 에이전트 수천 개" — 실측 벤치마크 미공개
- [ ] "90% 비용 절감" — 100% 캐시 히트 가정, 현실은 50-70%
- [ ] "40+ built-in tools" — 목록 미공개
- [ ] CVE-2026-25253 — 해당 CVE가 OpenClaw에 실존했는지 공식 확인 필요

### 10.2 Go 생태계 특성
- Python/Node의 동적 플러그인 문화 없음 → 확장은 fork + 재컴파일
- 디버깅 편의는 Node 진영이 아직 우세
- 로그·trace 툴은 OpenTelemetry 덕에 표준적

### 10.3 한국 환경에서의 갭
- KakaoTalk 미지원 (OpenClaw도 마찬가지)
- Naver Clova·KoGPT 계열 provider 설정 직접 작성 필요
- 한글 토크나이저 최적화 유무 불명

---

## 11. 관련 자료

GeekNews 아카이브에서 관련 글:
- `https://news.hada.io/topic?id=27459` — OpenAI의 에이전트 구축 실용 가이드
- `https://news.hada.io/topic?id=26883` — "새로운 계층으로서의 Claws"
- `https://news.hada.io/topic?id=26549` — OpenClaw 기반 Discord 에이전트 브리지
- `https://news.hada.io/topic?id=28294` — AI 코딩 에이전트용 엔지니어링 스킬
- `https://news.hada.io/topic?id=26532` — OpenClaw 사용 경험담

study 내부 연결:
- `04a_openclaw_cli_slash.md` — OpenClaw CLI/슬래시 명령어 비교
- `04b1_openclaw_gateway_loop.md` — Gateway 이벤트 루프 비교
- `04b2_openclaw_context_memory.md` — 컨텍스트 엔진 비교
- `08c_prompt_caching.md` — 캐싱 계산 근거
- `09b_local_llm.md` — Ollama 연결
- `10c_security_audit.md` — 5계층 보안 위협 모델

---

## 12. 자기점검 질문 (15_self_check.md에 추가용)

1. GoClaw가 OpenClaw 대비 제공하는 **운영 레이어** 기능 4가지는?
   → shared task boards / conversation handoff / evaluate loops / quality gates
2. 5계층 보안에서 SSRF 차단이 왜 에이전트 시스템에 특히 중요한가?
   → 에이전트가 임의 URL fetch 권한을 가지므로 내부망(169.254, 10.x) 탈취 위험
3. "90% 비용 절감" 주장의 수학적 상한은 어떻게 도출되는가?
   → Sonnet input $3 vs cache read $0.30, (3-0.3)/3 = 90%. 단, **100% 캐시 히트 전제**
4. OpenClaw → GoClaw 마이그레이션 시 **가장 안전한 순서**는?
   → team_dna/SOUL/AGENTS 이식 → 1주 병행 운영 → 세션 JSONL 마이그레이션 → 컷오버
5. 한국 환경에서 GoClaw 채택 시 추가 작업 2가지는?
   → KakaoTalk 어댑터 직접 작성, 한국 LLM provider 설정 직접 작성
6. PostgreSQL RLS가 1인 운영자에게도 의미 있는 경우는?
   → 가족/지인에게 계정 분리 제공, 또는 유료 서비스화 전제 시

---

## 13. 결론 — ARCHITECTURE에 어떻게 반영할 것인가

**즉시 할 일**: 없음. Day 1은 OpenClaw로 진행.

**Day 30 회고 시 검토**:
- 만약 메모리·CPU 부담 큼 → GoClaw 바이너리 테스트
- 만약 가족 공용으로 확장 욕구 → RLS 멀티테넌시 매력
- 만약 OpenClaw 업데이트에서 CVE 대응 늦음 → GoClaw 이주

**C(감시자)에게 지시할 모니터링 포인트**:
- OpenClaw 공식 repo의 CVE·보안 패치 공지 주간 수집
- GoClaw 릴리스 노트 주간 수집
- 두 프로젝트 활동성 지표(commit 빈도, 이슈 응답 시간) 비교

**판단 기준**: 기능 동등성이 아니라 **운영 피로도**가 결정적. OpenClaw로도 무리 없으면 그대로.
