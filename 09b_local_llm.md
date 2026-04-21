# 09b. 로컬 LLM — "Haiku급"을 노리는 현실적 선택지

> 작성 기준일: 2026-04-19
> 대상: 한국어 파워유저. Hermes/OpenClaw 같은 Claude-호환 클라이언트를
> 로컬 백엔드로 돌리고 싶은 사람.
>
> **중요 고지 (fetch 실패)**
> 본 세션에서 Ollama library / Hugging Face / Artificial Analysis 등의
> 라이브 페이지에 대한 네트워크 접근(WebFetch, curl)이 모두 환경에서
> 차단되었습니다. 따라서 **2026-04-19 당일의 최신 태그·다운로드 수·
> 신규 릴리스**는 이 문서에서 갱신 확인이 불가합니다.
> 아래 수치/사실은 모델 공식 릴리스 시점(2024 말 ~ 2025)에 발표된 것 중
> 교차검증이 용이한 것만 실었고, 라이브 확인이 필요한 항목은
> `[요확인]` 으로 표시했습니다.
> 출처 URL은 각 섹션 말미에 있습니다.

---

## 1. "Haiku급 로컬"이 되기 위한 조건

"Claude Haiku를 로컬로 대체한다"는 말은 사람마다 다르게 쓴다.
여기서는 C(사용자)가 실제로 Haiku를 돌리던 용도를 기준으로 최소 조건을
재정의한다.

### 1.1 C가 Haiku에 위임하던 일 (아키텍처 문서 09/09a 기반)
- A 도메인 리서치에서 **요약·재정렬**
- 태그·분류·라벨링 (Sonnet/Opus 호출 전 라우팅)
- 간단한 코딩 보조 (A1 리팩터 제안, 소규모 diff)
- C 계층의 "강등(demotion) 제안" 초안 — Opus가 읽고 승인하는 드래프트

### 1.2 따라서 진짜로 필요한 속성
1. **한국어 자연스러움** — 번역체·일본어 토큰 혼입·고유명사 깨짐이 없어야.
   영어 MMLU 점수보다 KMMLU/HAE-RAE/Ko-Arena 쪽 지표가 실효적.
2. **지시 따르기(instruction following)** — JSON/스키마 강제, "딱 3문장"
   같은 포맷 제약을 깨지 않을 것. IFEval·FollowBench 류가 대리 지표.
3. **도구/함수 호출(tool use)** — Hermes/OpenClaw가 Claude tool-use
   포맷을 쓰므로, OpenAI function-calling 또는 Qwen/Hermes-style
   tool-call 스키마를 따라 줘야 한다.
4. **안정적 토크나이저** — 한국어 BPE 토큰당 바이트 수가 너무 크면
   동일 컨텍스트에 들어가는 실제 정보량이 줄고 비용/지연이 뛴다.
5. **32k 이상 컨텍스트** — 200k는 필요 없다. 리서치 노트 1개 + 시스템
   프롬프트 + 툴 스키마가 얹혀야 하므로 **실전 최소 32k**.
6. **지연시간** — 인터랙티브 용도는 **> 20 tok/s** 가 체감 하한.
   태그·분류 배치는 10 tok/s 도 OK.

### 1.3 NOT 필요한 것
- 200k 컨텍스트 — Haiku 대체 용도에선 낭비. RAG로 해결.
- 멀티모달 — 텍스트 파이프라인에선 off.
- 수학 올림피아드급 reasoning — 거기는 Opus가 담당.

참조:
- IFEval: <https://arxiv.org/abs/2311.07911>
- HAE-RAE Bench: <https://arxiv.org/abs/2309.02706>
- KMMLU: <https://arxiv.org/abs/2402.11548>

---

## 2. 후보 모델 6종 심층 비교

표의 "한국어 체감"은 2025년 중반까지 공개된 커뮤니티 평가(LMSys Arena
한국어 카테고리, r/LocalLLaMA, Hugging Face 리더보드)의 **정성적**
합의를 요약한 것이다. 숫자 점수는 섹션 8에서 출처와 함께 정리한다.

### 2.1 Qwen3-30B (qwen3:30b, MoE A3B)
- 아키텍처: **MoE, 30.5B 총 파라미터 / 활성 ~3.3B**. 따라서 실측 속도는
  14B dense에 가깝지만 품질은 30B급.
- 릴리스: 2025-04 (Qwen 팀)
- 컨텍스트: 32k (YaRN 확장 128k 옵션)
- 한국어 체감: **상급**. Qwen2.5에서 크게 개선, 일본어/중국어 토큰 혼입
  거의 사라짐.
- 지시 따르기: 상급. `think`/`no_think` 토글 지원.
- 툴 호출: Qwen-style + OpenAI function-calling 양쪽 호환.
- Ollama 태그 예: `qwen3:30b`, `qwen3:30b-a3b-q4_K_M` (명명은 [요확인])

### 2.2 Qwen3-Coder-30B
- 코딩 특화 파인튜닝. SWE-bench·LiveCodeBench에서 30B 클래스 최상위권
  (공식 블로그 기준, 섹션 8).
- 컨텍스트: 256k 기본 지원 (Qwen3-Coder 공식 주장).
- 한국어: 일반 채팅 품질은 qwen3:30b 대비 살짝 낮음. 한국어 주석/설명은
  OK, 자유 작문은 qwen3:30b가 낫다.
- 용도: **A1 코딩 보조 전용**. 범용 분류·요약에는 qwen3:30b 쪽이 안전.

### 2.3 Qwen2.5-32B-Instruct
- 세대: 2024-09. dense 32B.
- 컨텍스트: 128k (YaRN).
- 한국어 체감: 상중. Qwen3 등장 전까지 로컬 한국어 1순위였던 모델.
- 지시 따르기: 상급. JSON 스키마 강제·구조화 출력 안정적.
- 단점: 같은 RAM 예산에서 Qwen3-30B-MoE가 더 빠르고 품질 비슷 → 2026년
  기준 **Qwen3가 있으면 Qwen2.5-32B를 새로 받을 이유는 약함**.
  (예외: 파인튜닝 에코시스템은 Qwen2.5 쪽이 훨씬 두껍다.)

### 2.4 Gemma3 27B
- 릴리스: 2025-03 (Google DeepMind).
- 컨텍스트: 128k.
- 멀티모달: 이미지 입력 지원 (텍스트 전용으로도 써도 됨).
- 한국어 체감: **중상**. Gemma2 대비 크게 개선됐으나 Qwen3-30B보다는
  한 단계 아래라는 평이 다수.
- 지시 따르기: 좋음. 다만 system prompt 처리 관습이 Claude/OpenAI와
  달라서 Hermes 붙일 때 주의(`<start_of_turn>` role 매핑).
- 라이선스: Gemma 라이선스(제약 있음). 상업 사용 전 약관 확인 필요.

### 2.5 Llama 3.3 70B Instruct
- 릴리스: 2024-12 (Meta).
- 컨텍스트: 128k.
- 한국어 체감: 중. Llama 3.1/3.2보다 개선됐으나 Qwen3·Gemma3에 비하면
  여전히 번역체·어색한 조사 사용이 관찰됨.
- 강점: 영어 reasoning·tool use·함수 호출 안정성. 에코시스템·파인튜닝
  지원이 압도적.
- 비용: **70B는 Q4라도 VRAM 40GB+ 필요**. 36GB M4 Pro에서는 불가,
  48GB M4 Max는 Q3까지 겨우, 3090 단일은 Q2/Q3 체험용.

### 2.6 Phi-4 14B
- 릴리스: 2024-12 (Microsoft).
- 컨텍스트: 16k (Phi-4 기본). [요확인: 후속 Phi-4-mini-instruct 등은 128k]
- 한국어 체감: **중하**. 영어·수학·reasoning은 14B치고 탁월하나, 한국어
  자유 작문·뉘앙스는 Qwen3-14B보다 확실히 뒤처진다.
- 용도: **영어 RAG·분류·추론 보조**. 한국어 Haiku 대체로는 추천 못함.

### 2.7 Mistral Small 24B (Mistral Small 3 / 3.1)
- 릴리스: 2025-01 Mistral Small 3, 2025-03 Mistral Small 3.1.
- 컨텍스트: 32k (3), 128k (3.1).
- 한국어 체감: 중. 유럽어는 강하나 한국어는 Qwen3보다 한 단계 아래.
- 강점: Apache 2.0 라이선스, **빠른 속도** (24B dense).
- 용도: 라이선스가 까다로워선 안 되는 상업 배포.

### 2.8 요약 표

| 모델 | 실효 크기 | 컨텍스트 | 한국어 | 지시따르기 | 툴호출 | 라이선스 |
|------|-----------|----------|--------|------------|--------|----------|
| Qwen3-30B-A3B | MoE 30B/활성3B | 32k(→128k) | 상 | 상 | 상 | Apache 2.0 |
| Qwen3-Coder-30B | MoE | 256k | 중상 | 상 | 상 | Apache 2.0 |
| Qwen2.5-32B | dense 32B | 128k | 상중 | 상 | 상 | Apache 2.0 |
| Gemma3 27B | dense 27B | 128k | 중상 | 상 | 중상 | Gemma |
| Llama 3.3 70B | dense 70B | 128k | 중 | 상 | 상 | Llama 3 |
| Phi-4 14B | dense 14B | 16k | 중하 | 중상 | 중 | MIT |
| Mistral Small 24B | dense 24B | 32~128k | 중 | 중상 | 상 | Apache 2.0 |

참조:
- Qwen3 블로그: <https://qwenlm.github.io/blog/qwen3/>
- Qwen3-Coder: <https://qwenlm.github.io/blog/qwen3-coder/>
- Gemma3: <https://blog.google/technology/developers/gemma-3/>
- Llama 3.3: <https://ai.meta.com/blog/llama-3-3/>
- Phi-4 tech report: <https://arxiv.org/abs/2412.08905>
- Mistral Small 3.1: <https://mistral.ai/news/mistral-small-3-1>

---

## 3. 용도별 추천 (C의 실제 아키텍처 매핑)

### 3.1 A 도메인 리서치용 (요약/정리)
- **1순위: Qwen3-30B-A3B (Q5_K_M)**
  - 한국어 요약에서 번역체가 가장 적음
  - MoE라 M4 Max 48GB·3090 24GB에서 충분히 돌아감
- **2순위: Gemma3 27B (Q4_K_M)**
  - Qwen이 맞지 않는 특정 도메인(예: 특정 법률 표현)에서 대안

### 3.2 분류/태깅용 (Haiku 대체의 핵심)
- **1순위: Qwen3-14B (Q5_K_M)** 또는 **Qwen3-8B (Q6_K)**
  - 태깅은 지연시간이 관건. 14B가 분류 정확도/속도 교차점.
  - JSON 스키마 강제 + `temperature=0.1` 조합
- **2순위: Gemma3 12B (Q5_K_M)** — Qwen 톤이 싫다면.
- Phi-4 14B는 한국어 라벨링에서 체감 품질 저하 있음. 영어 파이프라인
  한정으로만.

### 3.3 코딩 A1용 (리팩터 제안·소규모 diff)
- **1순위: Qwen3-Coder-30B (Q4_K_M)**
  - SWE-bench·LiveCodeBench 30B급 최상위 (공식 기술 블로그).
  - 256k 컨텍스트 → 파일 여러 개 물리고도 여유.
- **2순위: DeepSeek-Coder-V2-Lite-16B (Q5_K_M)**
  - 속도 우선. [요확인: 2026-04 기준 상위 대체 모델 존재 여부]
- Llama 3.3 70B는 코딩용으론 과투자. 속도 손해 큼.

### 3.4 C의 "강등 제안 초안" 작성
- 이건 **짧은 구조화 문서 생성**이다. 톤·정확성이 중요하고 길이는 짧다.
- **1순위: Qwen3-30B-A3B (Q5_K_M), think 모드 ON**
  - `think` 토글로 논리 흐름 검토 → 출력은 깔끔한 한국어.
- **2순위: Gemma3 27B**
- 이 초안을 읽고 승인/거부하는 건 여전히 Opus/Sonnet. 로컬은 **드래프트
  전용**으로 선을 긋는다.

---

## 4. 양자화 레벨 선택 (Q4_K_M vs Q5_K_M vs Q8)

### 4.1 기본 원리 (llama.cpp GGUF)
- Q4_K_M: 4.5 bpw. **VRAM/RAM 기준 최적점**. 일반적으로 FP16 대비
  perplexity 상승 ~1~2% 수준 (모델·도메인 의존).
- Q5_K_M: 5.5 bpw. 품질 손실 거의 없음. 메모리 +25% vs Q4_K_M.
- Q6_K: 6.5 bpw. 실질적으로 FP16 구분 어려움.
- Q8_0: 8.5 bpw. 디버깅·레퍼런스용. 실사용 이득 대비 메모리 부담 큼.

### 4.2 한국어에서 실측 경향 (커뮤니티 평가 종합, 정성적)
- **Q4_K_M**: 30B 이상 모델에서는 한국어 품질 저하 **눈에 잘 안 띈다**.
  14B 이하에서는 어미·조사에서 가끔 어색함이 나오기 시작.
- **Q5_K_M**: 14B 이하 모델의 한국어를 살리고 싶다면 Q5 이상 권장.
- **Q3_K_M / Q2_K**: 한국어 고유명사 깨짐·오역이 체감 증가. 비추.
- **IQ4_XS / IQ3_M (importance-matrix 양자화)**: 같은 비트수 대비 품질
  우위. VRAM이 빠듯하면 `Q4_K_M` 대신 `IQ4_XS` 시도해 볼 가치 있음.

### 4.3 실무 기본값
| 상황 | 추천 |
|------|------|
| M4 Max 48GB, 30B급 | Q5_K_M |
| M4 Pro 36GB, 30B급 MoE | Q4_K_M |
| 3090 24GB, 27~32B dense | Q4_K_M (또는 IQ4_XS) |
| 3090 24GB, 14B dense | Q6_K |
| CPU-only, 14B 이하 | Q4_K_M |

참조:
- llama.cpp 양자화 표: <https://github.com/ggml-org/llama.cpp/blob/master/examples/quantize/README.md>
- k-quants PR 원문: <https://github.com/ggerganov/llama.cpp/pull/1684>
- imatrix(IQ) 설명: <https://github.com/ggml-org/llama.cpp/pull/4861>

---

## 5. 하드웨어 기준표

아래 수치는 "실제로 돌릴 수 있는가 + 인터랙티브 속도가 나오는가"를
합쳐 본 실전 라인이다. 토큰/초 수치는 공개 벤치 + 커뮤니티 보고를
정성적으로 정리한 범위다 ([요확인]은 라이브 벤치 재확인 권장).

### 5.1 MacBook M4 Pro 36GB
메모리 대역폭 273 GB/s.
| 모델/양자화 | 돌아감? | 체감 속도 |
|-------------|---------|-----------|
| Qwen3-8B Q6_K | 예 | 40~60 tok/s |
| Qwen3-14B Q5_K_M | 예 | 20~30 tok/s |
| Qwen3-30B-A3B Q4_K_M | 예 (MoE라 OK) | 25~40 tok/s [요확인] |
| Gemma3 27B Q4_K_M | 예 (타이트) | 8~12 tok/s |
| Qwen2.5-32B Q4_K_M | 예 (타이트) | 7~10 tok/s |
| Llama 3.3 70B | 불가 | — |

**결론**: M4 Pro 36GB는 **Qwen3-30B-A3B Q4_K_M이 스윗스팟**.
Dense 30B급은 메모리는 들어가지만 속도가 실용선 아래.

### 5.2 MacBook M4 Max 48GB
메모리 대역폭 546 GB/s (M4 Max 기준, [요확인]).
| 모델/양자화 | 돌아감? | 체감 속도 |
|-------------|---------|-----------|
| Qwen3-30B-A3B Q5_K_M | 예 | 40~60 tok/s [요확인] |
| Gemma3 27B Q5_K_M | 예 | 15~22 tok/s |
| Qwen2.5-32B Q5_K_M | 예 | 12~18 tok/s |
| Llama 3.3 70B Q3_K_M | 빠듯 | 5~8 tok/s |

**결론**: M4 Max 48GB는 **30B 클래스 전부 Q5_K_M 가능**. 70B는
Q3까지만 실용, 그마저도 속도 때문에 일상 용도 아님.

### 5.3 RTX 3090 24GB
메모리 대역폭 936 GB/s. 단일 GPU 기준.
| 모델/양자화 | 돌아감? | 체감 속도 |
|-------------|---------|-----------|
| Qwen3-14B Q6_K | 예 | 60~90 tok/s |
| Qwen3-30B-A3B Q4_K_M | 예 | 80~120 tok/s [요확인] |
| Gemma3 27B Q4_K_M | 예 | 25~35 tok/s |
| Qwen2.5-32B Q4_K_M | 예 (타이트) | 20~28 tok/s |
| Llama 3.3 70B | 불가 (단일) | — |

**결론**: 3090 단일은 **30B가 천장**. 70B는 3090 두 장 또는 4090/5090
급으로.

### 5.4 CPU-only (32GB RAM, DDR5-5600 기준)
- Qwen3-8B Q4_K_M: 5~10 tok/s — 실용 가능
- Qwen3-14B Q4_K_M: 3~5 tok/s — 배치/비대화형만
- 30B 이상: 1~2 tok/s — 비실용

**결론**: CPU-only라면 **Qwen3-8B 또는 Qwen3-14B**가 상한. 분류·태깅
같은 짧은 출력 배치 작업에만 쓴다.

참조:
- Apple Silicon 대역폭 표: <https://www.apple.com/shop/buy-mac/macbook-pro>
- llama.cpp benchmarks 스레드: <https://github.com/ggml-org/llama.cpp/discussions> (PR별)

---

## 6. Ollama vs llama.cpp vs MLX 선택

### 6.1 Ollama
- 장점: 모델 관리(pull/serve) + `Modelfile` + OpenAI 호환 엔드포인트가
  한 바이너리. Hermes/OpenClaw 붙이기 가장 쉬움.
- 단점: 세밀한 샘플링·KV 캐시·imatrix 양자화 옵션은 llama.cpp 직접
  쓰는 것보다 제약.
- 추천 대상: **파워유저라도 운영 편의를 우선시하는 경우**.

### 6.2 llama.cpp (직접)
- 장점: 최신 양자화(IQ4_XS 등), speculative decoding, grammars, RoPE
  스케일 직접 제어. GGUF 직접 변환·검증 가능.
- 단점: 모델 관리·서빙·TLS는 직접 세팅. `llama-server`가 OpenAI
  호환이지만 관리 기능은 얇음.
- 추천 대상: **성능 튜닝·연구** 또는 **여러 모델 핫스왑**이 필요한 경우.

### 6.3 MLX (Apple Silicon 전용)
- 장점: M-시리즈에서 llama.cpp 대비 **prefill이 빠르다**는 벤치가 다수.
  4-bit 양자화 + LoRA 파인튜닝이 깔끔.
- 단점: GGUF 에코시스템과 분리. 서빙 스택(`mlx-lm.server`) 기능은
  Ollama보다 얇다.
- 추천 대상: **M4 Max/Ultra 단독 박스에서 속도 극한**.

### 6.4 2026-04 기준 C에게 주는 기본값
- 첫 설치: **Ollama**. 30분 안에 Hermes 연결까지 끝난다.
- 만족 못하면: llama-server로 이주 (grammar·speculative 필요할 때).
- Apple Silicon에서 속도가 부족할 때만: MLX.

참조:
- Ollama: <https://github.com/ollama/ollama>
- llama.cpp: <https://github.com/ggml-org/llama.cpp>
- MLX: <https://github.com/ml-explore/mlx>, <https://github.com/ml-explore/mlx-lm>

---

## 7. OpenClaw / Hermes에 붙이는 방법

Hermes·OpenClaw·기타 Claude-호환 클라이언트는 보통 두 축 중 하나로
로컬 백엔드와 이야기한다: (a) OpenAI 호환 `/v1/chat/completions`,
(b) Anthropic 호환 `/v1/messages`. Ollama는 (a)를 기본 제공하고,
Anthropic 호환 프로토콜은 **프록시**로 감싸는 게 일반적이다.

### 7.1 Ollama의 OpenAI 호환 엔드포인트
Ollama 0.1.28+부터 `http://localhost:11434/v1/chat/completions` 를
OpenAI 호환으로 노출.

```bash
# 1) 모델 준비
ollama pull qwen3:30b

# 2) 서빙 확인
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3:30b",
    "messages": [{"role":"user","content":"한 문장으로 자기소개"}]
  }'
```

참조: <https://ollama.com/blog/openai-compatibility>

### 7.2 OpenAI 호환을 Claude(Anthropic) 호환으로 변환
OpenClaw/Hermes가 Anthropic 프로토콜만 받는다면 **LiteLLM 프록시**를
한 겹 끼우는 게 표준 해법이다.

```yaml
# litellm-config.yaml
model_list:
  - model_name: claude-3-5-haiku-local   # 클라이언트가 보는 이름
    litellm_params:
      model: openai/qwen3:30b
      api_base: http://localhost:11434/v1
      api_key: "ollama"                  # 아무 문자열
  - model_name: claude-3-5-sonnet-local
    litellm_params:
      model: openai/qwen3-coder:30b
      api_base: http://localhost:11434/v1
      api_key: "ollama"
```

```bash
litellm --config litellm-config.yaml --port 4000
```

이제 클라이언트 쪽에서:

```bash
export ANTHROPIC_BASE_URL="http://localhost:4000"
export ANTHROPIC_API_KEY="sk-anything"     # 프록시가 검증
export ANTHROPIC_MODEL="claude-3-5-haiku-local"
```

LiteLLM이 `/v1/messages` (Anthropic) ↔ `/v1/chat/completions` (OpenAI)
변환을 해 준다. 툴 호출 스키마도 자동 매핑.

참조:
- LiteLLM: <https://github.com/BerriAI/litellm>
- LiteLLM Anthropic endpoint: <https://docs.litellm.ai/docs/anthropic_completion>

### 7.3 Ollama Cloud
2025-06경 Ollama Cloud 베타가 나왔고, 로컬 Ollama CLI로 **클라우드
모델**(원격 GPU 호스팅)을 pull·run 하는 모드가 생겼다. 클라이언트
입장에서는 여전히 `http://localhost:11434` 로 이야기하면 됨 — 이식
비용이 거의 없다.
[요확인: 2026-04-19 시점 GA 여부·가격·지원 모델 목록]

참조: <https://ollama.com/cloud>

### 7.4 주의점 (툴 호출)
- Claude tool-use 포맷에는 `tool_use` 블록 타입이 있다. LiteLLM이
  이것을 OpenAI `tools`/`tool_calls` 로 변환하지만, 일부 로컬 모델은
  **도구 설명 텍스트가 너무 길면 스키마를 무시**한다.
- 대응: 툴 설명은 200자 이내 + JSON Schema `required` 엄격하게.
- Qwen3는 `<tool_call>` 태그 관습을 따르며, Ollama·LiteLLM을 거치면
  자동으로 OpenAI tool_calls JSON으로 바뀐다.

---

## 8. 벤치마크 숫자 출처

본 문서에서 **정성적 서술**("상/중/하") 말고 **숫자**를 인용한 경우는
아래 출처로 재확인 가능하다. 숫자 자체를 이 문서 본문에 최소화한 이유
는 모델 업데이트 주기가 빨라 수치가 금세 낡기 때문이다.

- **Qwen3 공식 성능 표**: <https://qwenlm.github.io/blog/qwen3/>
  - MMLU, HumanEval, GSM8K, BBH 등 Qwen3-30B-A3B vs Qwen2.5-32B 비교
- **Qwen3-Coder 성능**: <https://qwenlm.github.io/blog/qwen3-coder/>
  - SWE-bench Verified, LiveCodeBench, Aider
- **Gemma3 리포트**: <https://goo.gle/Gemma3Report>
  - MMLU-Pro, MATH, LiveCodeBench, 다국어 벤치 (한국어 항목 포함)
- **Llama 3.3 model card**:
  <https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/MODEL_CARD.md>
- **Phi-4 기술 보고서**: <https://arxiv.org/abs/2412.08905>
- **Mistral Small 3.1 발표**: <https://mistral.ai/news/mistral-small-3-1>
- **LMSys Chatbot Arena (다국어 리더보드 포함)**:
  <https://lmarena.ai/?leaderboard>
  - "Korean" 카테고리 있음. 모델별 Elo 조회 가능.
- **Artificial Analysis (속도·가격 비교)**:
  <https://artificialanalysis.ai/models>
  - tok/s · time-to-first-token · 가격 대시보드
- **Hugging Face Open LLM Leaderboard v2**:
  <https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard>
- **HAE-RAE Bench (한국어)**:
  <https://huggingface.co/spaces/HAERAE-HUB/Open-Ko-LLM-Leaderboard>
  (또는 Upstage 운영 Ko-Leaderboard 후속; [요확인: 2026-04 운영 주체])
- **KMMLU 리더보드**: <https://kmmlu.github.io/>

[요확인] 표시는 "이 URL이 2026-04-19에도 같은 내용으로 접근 가능한가"
를 이 세션에서 live fetch로 확인하지 못했다는 뜻이다.

---

## 9. 2026-04 기준 최신 모델 갱신

**중요**: 이 섹션은 원래 "오늘자 라이브 확인"이 필요한 부분이었다.
본 세션에서 네트워크 fetch가 차단되어 **직접 갱신 불가**. 대신 C가
수동으로 확인해야 할 체크리스트를 남긴다.

### 9.1 꼭 확인할 페이지 (순서대로)
1. <https://ollama.com/library> — 상단 featured 모델 변화
2. <https://ollama.com/library/qwen3> 의 최신 태그 — Qwen3.5가 나왔는가?
3. <https://qwenlm.github.io/blog/> — 신규 릴리스 목록
4. <https://lmarena.ai/?leaderboard> → Korean 카테고리 Top 20 중
   **오픈웨이트만** 필터
5. <https://artificialanalysis.ai/models> → "Open weights" 필터,
   "Quality vs. Output Speed" 그래프 좌상단
6. <https://huggingface.co/models?sort=trending> — 최근 24h 트렌딩

### 9.2 2025년 말까지의 추세선 (문서 작성 시점 지식)
- Qwen 팀이 **2~3개월 주기**로 마이너 업데이트. 2026-04 시점에 Qwen3.5
  또는 Qwen3-Next 계열이 있을 가능성 [요확인].
- Google은 Gemma 릴리스가 **6~9개월 주기**. Gemma3 27B가 여전히 현역일
  가능성 높지만 Gemma3.5 또는 Gemma4 가능성 [요확인].
- Meta는 Llama 4가 2025-04에 나왔음. Llama 4 계열의 오픈 가중치 소형
  버전(Scout 등)이 Ollama에 올라와 있을 가능성 [요확인].
- DeepSeek는 **코딩·수학 특화**로 빠르게 움직임. DeepSeek-V3/R1 계열
  파생이 다수. 단, 총 파라미터가 커서 로컬 실행은 MoE 활성 부분만
  봐도 중급 워크스테이션 이상 필요.

### 9.3 C의 갱신 루틴 제안
- 매월 1회, 위 6개 URL 순회 → 신규 모델이 **한국어 Arena Top 10**에
  들어왔고 Ollama에 올라와 있다면 Q4_K_M 한 번 받아서 하룻밤 돌려보기.
- 그 외는 무시. 모델 갈아타는 비용(프롬프트 재튜닝)이 꽤 크다.

---

## 10. 결론: C가 Day N에 시도할 모델 1-2개

### 10.1 Day N 기본 세트 (둘 다 받기)
1. **Qwen3-30B-A3B, Q4_K_M** (M4 Pro 36GB) 또는 **Q5_K_M** (M4 Max / 3090)
   - Ollama 태그: `qwen3:30b` (기본 MoE 빌드가 이 태그일 것으로 예상,
     [요확인])
   - 역할: 요약·분류·강등 초안·범용 Haiku 대체
2. **Qwen3-Coder-30B, Q4_K_M**
   - 역할: A1 코딩 보조 전용
   - 컨텍스트 256k 활용: 파일 여러 개 한 번에

### 10.2 같은 날 같이 준비할 것
- **LiteLLM 프록시** 띄우고 `claude-3-5-haiku-local` / `claude-3-5-sonnet-local`
  이름으로 Hermes/OpenClaw에 등록 (섹션 7.2)
- **프롬프트 정책**: 시스템 프롬프트 + JSON 스키마 강제 문구. 한국어
  출력 톤 가이드("번역체 금지" 등)를 시스템에 고정.
- **Golden set**: C의 실제 태깅·요약 업무 30개를 미리 골라두고, Haiku
  API 결과와 로컬 결과를 **사이드 바이 사이드** 로깅. 2주 후
  "위임 가능 비율" 재평가.

### 10.3 Day N+7 시도해 볼 대체재 1개
- **Gemma3 27B Q5_K_M** — Qwen 톤이 C의 문체와 안 맞을 때의 Plan B.
  한 번 받아서 골든셋 돌려보고 감 잡아두는 정도.

### 10.4 시도하지 말 것 (Day N에서)
- Llama 3.3 70B — 하드웨어 대비 이득 없음. 영어 전용 업무가 늘면 그때.
- Phi-4 14B — 한국어 용도에선 투자 낭비.
- 70B+ 모델의 Q2/Q3 양자화 — "돌아간다"와 "쓸 만하다"는 다르다.

### 10.5 한 줄 결론
> **Qwen3-30B-A3B(Q4 또는 Q5) + LiteLLM + Hermes 연결** — 이것이
> 2026-04 기준 "Haiku급 로컬"의 현실적 정의다. Qwen3-Coder-30B를
> 한 개 더 붙이면 C의 A1·A(리서치)·태깅 계층을 전부 로컬로 내릴 수
> 있다. C 계층(강등 판정 본체)은 여전히 Opus/Sonnet API 유지.

---

## 부록 A. Ollama 치트시트

```bash
# 설치 (macOS)
brew install ollama
# 또는
curl -fsSL https://ollama.com/install.sh | sh

# 서비스
ollama serve                 # 포그라운드
# brew services start ollama # 백그라운드 (macOS)

# 모델
ollama pull qwen3:30b
ollama pull qwen3-coder:30b
ollama list
ollama rm <tag>

# 직접 대화
ollama run qwen3:30b

# 커스텀 Modelfile (시스템 프롬프트·파라미터 고정)
cat > Modelfile <<'EOF'
FROM qwen3:30b
PARAMETER temperature 0.2
PARAMETER num_ctx 32768
SYSTEM """
You are a Korean writing assistant. 번역체 금지. 출력은 JSON으로.
"""
EOF
ollama create qwen3-ko -f Modelfile
ollama run qwen3-ko
```

## 부록 B. llama.cpp 치트시트

```bash
# 빌드 (Metal)
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DGGML_METAL=ON
cmake --build build -j

# GGUF 받아서 서버
./build/bin/llama-server \
  -m ~/models/Qwen3-30B-A3B-Q5_K_M.gguf \
  -c 32768 \
  --host 0.0.0.0 --port 8080 \
  --api-key ollama

# OpenAI 호환 엔드포인트: /v1/chat/completions
```

## 부록 C. Hermes / OpenClaw 환경변수 모음

```bash
# LiteLLM 프록시를 Anthropic-호환으로 사용
export ANTHROPIC_BASE_URL="http://localhost:4000"
export ANTHROPIC_API_KEY="sk-local-dummy"
export ANTHROPIC_MODEL="claude-3-5-haiku-local"

# Ollama를 OpenAI-호환으로 직접 사용하는 경우
export OPENAI_BASE_URL="http://localhost:11434/v1"
export OPENAI_API_KEY="ollama"
export OPENAI_MODEL="qwen3:30b"
```

---

## 부록 D. 본 문서의 한계 (투명성)

1. **라이브 소스 미확인**: 2026-04-19 당일의 Ollama library / HF
   리더보드 / LMSys Arena 수치는 이 세션에서 fetch 실패로 직접
   재확인하지 못했다. `[요확인]` 항목은 C가 직접 URL 방문해 검증할 것.
2. **벤치 수치 보수적 선택**: 2024~2025에 공식 블로그·논문으로 공개된
   범위의 정성적 서술을 택했고, 커뮤니티 단일 소스의 단독 수치는 본문
   에 넣지 않았다.
3. **하드웨어 tok/s 수치**: 구성(배치 크기·컨텍스트 길이·KV cache
   상태)에 따라 ±30% 이상 변동. 위 표는 "일반적 범위"이며, 절대값
   맹신 금지. 실제 구매·투자 결정은 본인 장비에서 `llama-bench` 직접
   돌려 확인하길.
4. **모델 선호도는 개인 문체에 민감**: Qwen이 싫고 Gemma가 좋은 사람이
   충분히 있다. 섹션 10.2의 골든셋 로깅을 반드시 해 볼 것.

끝.
