# 09a. 벡터 RAG — Ollama 임베딩 + Chroma로 C의 knowledge/ 스케일링

> 대상: 한국어 파워유저. C(OpenClaw) 프로젝트의 `knowledge/` 디렉터리가 커지면서 MD 전체 주입이 한계에 달했을 때, 로컬 임베딩 + 벡터 DB로 top-k 회수 파이프라인을 만드는 실전 가이드.
>
> 제약: fetch 불가 환경에서 작성. 각 섹션 하단에 공식 참조 URL을 명시하므로 직접 검증 권장.

---

## 1. ARCHITECTURE의 컨텍스트 주입 사다리 위치 — "md → 요약 → 벡터 RAG → 하드코딩"의 3단계

### 1.1 사다리 전체 그림

C의 OpenClaw 아키텍처(04b2, 04c 문서 참조)에서 "에이전트가 뭘 알고 있어야 하는가"는 4단계 사다리로 정리된다. 각 단계는 **토큰 비용 / 변경 빈도 / 접근 지연**의 트레이드오프가 다르다.

| 단계 | 메커니즘 | 토큰 비용 | 변경 빈도 | 접근 지연 | 적합 데이터 |
|-----|---------|----------|----------|----------|-----------|
| 0 | 하드코딩(system prompt 상수) | 매 호출 고정 소모 | "절대 안 바뀜" | 0ms | 에이전트 정체성, 출력 포맷 규약 |
| 1 | `knowledge/*.md` 전체 주입 | 파일 크기에 비례 | "주 단위" | 파일 읽기 ~1ms | 자주 쓰는 규칙, tool catalog, 스타일 가이드 |
| 2 | **요약본** 주입 + 원본 on-demand | 요약만 상수 | "월 단위 재요약" | 원본 조회 시 ms | 긴 설계 문서, 회의록 |
| 3 | **벡터 RAG** top-k chunk 주입 | 쿼리마다 k×chunk | "실시간 증분" | ~10-50ms (로컬) | 대규모·장기·다중 프로젝트 knowledge |

### 1.2 "언제 3단계로 올라가야 하는가"

다음 중 2개 이상이면 벡터 RAG 도입 시점이다.

- `knowledge/` 합계가 **30KB(~8k 토큰) 초과** — 4o-mini 기준 1회 호출에서 상시 버려지는 양이 커진다.
- 파일이 **20개 초과** — `cat knowledge/*.md` 방식이 context window를 압박.
- 내용의 **70% 이상이 매 질의에 무관** — hit rate가 낮음. 벡터 검색이 S/N을 올려준다.
- **에이전트가 3개 이상** 서로 다른 관점에서 같은 문서를 본다 — agent별 필터링 필요.

### 1.3 사다리의 역방향 원칙 (중요)

**"위로 갈수록 지능적이지만, 아래가 더 빠르고 결정적이다."** 그래서 벡터 RAG는 **마지막 수단**이다. 프로젝트 초기에 벡터 DB부터 까는 건 조기 최적화. 실제 순서:

1. `.md` 한 장으로 버틸 수 있으면 버텨라.
2. 터지면 요약으로 축소.
3. 요약도 한계일 때만 RAG.
4. RAG 결과 중 **매번 top-1로 오는 chunk**는 요약/하드코딩으로 되돌려라 (역방향 최적화).

참조:
- 내부: `study/04b2_openclaw_context_memory.md`, `study/04c_openclaw_config_usecases.md`
- Anthropic context management: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips

---

## 2. Ollama 임베딩 모델 비교

Ollama 0.1.26+부터 `ollama.embeddings()` 및 REST `/api/embed` 엔드포인트로 임베딩 전용 모델을 호출할 수 있다. 로컬에서 돌리므로 외부 API 키 없이 knowledge 자동 인덱싱 가능.

### 2.1 주요 모델 스펙

| 모델 | 파라미터 | 임베딩 차원 | 컨텍스트 | 다국어 | 라이선스 |
|-----|---------|-----------|---------|-------|---------|
| `nomic-embed-text` | 137M | 768 | 8192 | 영어 중심 | Apache-2.0 |
| `mxbai-embed-large` | 334M | 1024 | 512 | 영어 중심 | Apache-2.0 |
| `bge-m3` | 568M | 1024 | 8192 | **100+ 언어 (한국어 포함)** | MIT |
| `snowflake-arctic-embed2` | 568M | 1024 | 8192 | 다국어 (한국어 포함) | Apache-2.0 |
| `all-minilm` (참고) | 23M | 384 | 256 | 영어 | Apache-2.0 |

### 2.2 한국어 성능 / 속도 / 메모리 (정성 평가)

| 항목 | nomic | mxbai | bge-m3 | arctic2 |
|-----|-------|-------|--------|---------|
| 한국어 품질 | 낮음 (영어 학습 편향) | 낮음 | **매우 좋음** | 좋음 |
| 영어 품질 | 좋음 | 매우 좋음 | 좋음 | 좋음 |
| 인덱싱 속도 (상대) | 1.0x | 0.6x | 0.4x | 0.4x |
| VRAM(approx) | ~400MB | ~900MB | ~1.5GB | ~1.5GB |
| 8k 긴 문서 지원 | O | **X (512만)** | O | O |

### 2.3 한국어 파워유저를 위한 추천

- **knowledge가 한국어 중심이면 `bge-m3` 단일 선택.** MTEB 다국어 벤치에서 top tier이며 8k 컨텍스트로 md 파일 통째 embed 가능.
- 영어/코드 위주면 `nomic-embed-text` — 빠르고 가벼움.
- `mxbai-embed-large`의 512 컨텍스트는 한 chunk가 잘리므로 **기술 문서엔 비추**.
- `snowflake-arctic-embed2`는 bge-m3의 대안. retrieval 품질은 유사, 라이선스가 Apache라 상업성 이슈 줄어듦.

### 2.4 호출 예시 (Python)

```python
import ollama

vec = ollama.embeddings(
    model="bge-m3",
    prompt="OpenClaw 게이트웨이 루프 구조는?"
)["embedding"]  # list[float], len == 1024
```

REST:

```bash
curl http://localhost:11434/api/embed -d '{
  "model": "bge-m3",
  "input": "OpenClaw 게이트웨이 루프 구조는?"
}'
```

### 2.5 쿼리 vs 패시지 비대칭 (bge-m3 주의)

bge-m3 계열은 **쿼리용 prefix**를 붙이면 retrieval 성능이 오른다(학습 시 instruction-tuned). chunk 저장 시엔 그대로, **쿼리 시에만** `"query: "` 같은 짧은 접두사를 관행으로 쓰는 경우가 있다. 공식 Model Card 확인 필수.

참조:
- Ollama embedding blog: https://ollama.com/blog/embedding-models
- bge-m3 카드: https://huggingface.co/BAAI/bge-m3
- snowflake-arctic-embed2: https://huggingface.co/Snowflake/snowflake-arctic-embed-l-v2.0
- MTEB 리더보드: https://huggingface.co/spaces/mteb/leaderboard

---

## 3. 벡터 DB 선택

### 3.1 후보 4종 비교

| DB | 언어 | 저장 | 메타데이터 | 필터 | 스케일 | 설치 비용 |
|----|------|------|-----------|------|--------|----------|
| **Chroma** | Python first | SQLite+Parquet | 풍부 | `where` JSON DSL | ~10M vec | `pip install chromadb` |
| **FAISS** | C++/Py 바인딩 | 파일(인덱스 단일) | **없음** (별도 매핑 필요) | 수동 | ~1B vec | `pip install faiss-cpu` |
| **Qdrant** | Rust | 자체 엔진 | 풍부 | 강력 (nested) | ~1B vec | Docker 또는 바이너리 |
| **LanceDB** | Rust/Py | Lance 파일(컬럼) | 풍부 | SQL 유사 | ~100M vec | `pip install lancedb` |

### 3.2 의사결정 트리

```
knowledge/ 규모가 100MB 이하이고 단일 프로세스?
├── YES → Chroma (Python 통합, 즉시 시작)
└── NO  → 여러 서비스가 공유?
         ├── YES → Qdrant (gRPC/REST, 독립 프로세스)
         └── NO  → 초저지연(<1ms) 필요?
                  ├── YES → FAISS (대신 메타데이터 직접 관리)
                  └── NO  → LanceDB (파일 백업 쉬움)
```

### 3.3 C의 OpenClaw knowledge/ 수준이면 **Chroma 추천**

이유:

1. C 데몬이 Python 컴포넌트(`c_rag.py`)를 이미 쓴다 — 언어 일치.
2. knowledge/ 가 MB 단위 — FAISS의 초고속은 과잉.
3. **agentId 필터링**이 필수 — `where={"agent": "nanoclaw"}` 한 줄로 해결.
4. 영구 저장이 `PersistentClient(path="./chroma_db")` 한 줄.
5. upsert 지원 — 같은 md 재인덱싱 시 중복 방지.

### 3.4 Chroma 최소 사용 스니펫

```python
import chromadb
client = chromadb.PersistentClient(path="./knowledge_db")
col = client.get_or_create_collection(
    name="openclaw_knowledge",
    metadata={"hnsw:space": "cosine"},
)
col.upsert(
    ids=["doc1_chunk3"],
    embeddings=[[...1024 floats...]],
    documents=["원본 텍스트"],
    metadatas=[{"agent": "nanoclaw", "file": "tools.md", "h2": "Slack"}],
)
results = col.query(
    query_embeddings=[qvec],
    n_results=5,
    where={"agent": "nanoclaw"},
)
```

### 3.5 FAISS를 굳이 쓴다면

FAISS는 벡터만 저장한다. `id → (chunk_text, metadata)` 매핑은 **SQLite 따로 돌려야** 한다. 이게 C의 기존 SQLite 인프라(04b2의 FTS)와 결합하면 오히려 자연스러울 수 있다. 단, watchdog+upsert 패턴이 복잡해진다.

참조:
- Chroma: https://docs.trychroma.com/
- FAISS: https://github.com/facebookresearch/faiss
- Qdrant: https://qdrant.tech/documentation/
- LanceDB: https://lancedb.github.io/lancedb/

---

## 4. 파이프라인 설계

### 4.1 인덱싱 파이프라인 (오프라인/비동기)

```
knowledge/*.md (새 파일 or mtime 변경)
    ↓ watchdog FileSystemEventHandler
chunk_markdown(text, max_tokens=600, overlap=100)
    ↓ 헤더 기반 분할 + 슬라이딩 윈도
ollama.embeddings(model="bge-m3", prompt=chunk)
    ↓
col.upsert(ids, embeddings, documents, metadatas)
    ↓
SQLite에 file→chunk_ids 인덱스 기록 (삭제 추적용)
```

### 4.2 쿼리 파이프라인 (에이전트 런타임)

```
에이전트가 질의 context 요청
    ↓
ollama.embeddings(model="bge-m3", prompt=question)
    ↓
col.query(query_embeddings=[qvec], n_results=5, where={"agent": aid})
    ↓
상위 5개 chunk를 "## context" 섹션으로 프롬프트에 삽입
    ↓
Claude/LLM 호출
```

### 4.3 chunk 전략 — "헤더 기반 + 슬라이딩 보강"

단순 토큰 슬라이싱은 `## 제목` 경계에서 맥락을 자른다. 권장 2단 전략:

1. **1차: 마크다운 헤더 기반 분할**
   - `##`, `###` 단위로 자른다. 헤더 + 본문을 한 chunk로.
   - 각 chunk 시작에 **상위 헤더 경로** 삽입 (예: `# tools.md > ## Slack > ### send_message`).
   - 이 자체가 메타데이터 컨텍스트 역할.

2. **2차: 토큰 크기 맞춤**
   - chunk > 800 토큰이면 문단 경계(`\n\n`)로 추가 분할.
   - chunk < 100 토큰이면 다음 chunk와 병합.
   - chunk 간 **100 토큰 overlap** 으로 경계 문맥 보강.

### 4.4 크기 수치 근거

- bge-m3 컨텍스트 8192 → 상한.
- 경험칙: 500-800 토큰이 retrieval precision sweet spot (chunk가 크면 벡터가 뭉개지고, 너무 작으면 맥락 소실).
- overlap 10-20% (= 100 / 600).
- top-k = 5 이면 5 × 700 = 3500 토큰 ≈ 프롬프트 한 섹션으로 적절.

### 4.5 재인덱싱 트리거

- mtime 기반 감시 (watchdog).
- 해시 기반 중복 회피: `hashlib.sha256(chunk_text)` → 이미 있는 id면 skip.
- 파일 **삭제** 감지 시 해당 file 소속 모든 chunk_id 삭제 (Chroma `col.delete(where={"file": "..."})`).

참조:
- LangChain text splitters: https://python.langchain.com/docs/concepts/text_splitters/
- MarkdownHeaderTextSplitter: https://python.langchain.com/docs/how_to/markdown_header_metadata_splitter/
- watchdog: https://python-watchdog.readthedocs.io/

---

## 5. C 데몬에 통합

### 5.1 기존 구조 복기

C(OpenClaw) 데몬은 04b1/04b2에서 설명된 대로 gateway 프로세스가 SQLite에 메모리와 FTS 인덱스를 둔다. 여기에 **벡터 인덱스 레이어를 병렬로** 추가한다.

```
openclaw_gateway (Python asyncio)
├── sqlite: memory, runs, fts_knowledge    ← 기존
├── chroma_db/                              ← 신규
└── c_rag.py (embed/query 서비스 모듈)
```

### 5.2 파일 감시 (watchdog)

```python
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

class KnowledgeHandler(FileSystemEventHandler):
    def __init__(self, rag):
        self.rag = rag
    def on_modified(self, event):
        if event.src_path.endswith(".md"):
            self.rag.reindex_file(event.src_path)
    def on_deleted(self, event):
        if event.src_path.endswith(".md"):
            self.rag.remove_file(event.src_path)

obs = Observer()
obs.schedule(KnowledgeHandler(rag), "knowledge/", recursive=True)
obs.start()
```

Linux에선 inotify 기반이라 지연 없음. 에이전트가 `tools.md`를 수정하면 수 초 내 벡터 DB 동기화.

### 5.3 agentId 분리 — FTS 대체

기존 FTS에서 `WHERE agent_id='nanoclaw'`로 필터하던 부분은 Chroma의 `where` 절로 1:1 대체.

```python
# 기존 FTS
cur.execute("SELECT text FROM fts_knowledge WHERE agent_id=? AND fts_knowledge MATCH ?",
            (aid, q))

# 벡터 교체
col.query(query_embeddings=[qvec], n_results=5,
          where={"agent": aid})
```

**FTS를 완전히 버리지는 말 것.** 정확한 키워드(함수명, 에러코드) 검색은 여전히 FTS가 강하다. 섹션 8의 하이브리드 참고.

### 5.4 기동 시 콜드 인덱싱

데몬 시작 시 `knowledge/` 전수 스캔 → mtime vs 마지막 인덱싱 시각 비교 → 신규/변경된 파일만 embed. SQLite에 `indexed_files(path, mtime, chunk_count)` 테이블로 추적.

참조:
- watchdog: https://python-watchdog.readthedocs.io/en/stable/
- Chroma where filter: https://docs.trychroma.com/docs/querying-collections/metadata-filtering

---

## 6. Python 완성 예시 — `c_rag.py` 스켈레톤

OpenClaw 게이트웨이에 드롭인할 수 있는 200줄 수준 모듈. 실제 배포 시 에러처리·로깅 보강 필요.

```python
"""
c_rag.py — OpenClaw 지식베이스를 위한 로컬 벡터 RAG 모듈.

요구: ollama(>=0.1.26), chromadb, watchdog.
모델: bge-m3 (`ollama pull bge-m3`).
"""
from __future__ import annotations
import hashlib
import os
import re
import sqlite3
import time
from dataclasses import dataclass
from pathlib import Path
from typing import Iterable

import chromadb
import ollama
from watchdog.events import FileSystemEventHandler
from watchdog.observers import Observer

EMBED_MODEL = "bge-m3"
CHUNK_TOKENS = 600
CHUNK_OVERLAP = 100
TOP_K = 5

# ---------- 토큰 근사 (한국어/영어 혼용) ----------
def approx_tokens(s: str) -> int:
    # bge-m3 BPE를 정확히 복제할 순 없으므로 문자수/3 로 근사.
    return max(1, len(s) // 3)

# ---------- Markdown 헤더 기반 chunking ----------
HEADER_RE = re.compile(r"^(#{1,6})\s+(.+)$", re.MULTILINE)

@dataclass
class Chunk:
    id: str
    text: str
    file: str
    header_path: str

def chunk_markdown(text: str, file: str) -> list[Chunk]:
    lines = text.splitlines()
    stack: list[str] = []  # level → title
    current: list[str] = []
    header_path = ""
    chunks: list[Chunk] = []

    def flush():
        body = "\n".join(current).strip()
        if not body:
            return
        # 크기 초과 시 문단 단위로 쪼갠 뒤 overlap 붙임
        for sub in split_by_size(body, CHUNK_TOKENS, CHUNK_OVERLAP):
            prefixed = f"{header_path}\n\n{sub}" if header_path else sub
            cid = hashlib.sha256(f"{file}::{prefixed}".encode()).hexdigest()[:16]
            chunks.append(Chunk(cid, prefixed, file, header_path))

    for line in lines:
        m = HEADER_RE.match(line)
        if m:
            flush()
            current = []
            level = len(m.group(1))
            title = m.group(2).strip()
            stack = stack[: level - 1] + [title]
            header_path = " > ".join(stack)
        else:
            current.append(line)
    flush()
    return chunks

def split_by_size(body: str, target: int, overlap: int) -> list[str]:
    paras = [p for p in re.split(r"\n\s*\n", body) if p.strip()]
    out: list[str] = []
    buf: list[str] = []
    cur_tok = 0
    for p in paras:
        t = approx_tokens(p)
        if cur_tok + t > target and buf:
            out.append("\n\n".join(buf))
            # overlap: 뒤쪽 문단 일부를 다음 chunk 앞에 재삽입
            tail = []
            rem = overlap
            for q in reversed(buf):
                rem -= approx_tokens(q)
                tail.insert(0, q)
                if rem <= 0:
                    break
            buf = tail[:]
            cur_tok = sum(approx_tokens(q) for q in buf)
        buf.append(p)
        cur_tok += t
    if buf:
        out.append("\n\n".join(buf))
    return out

# ---------- 임베딩 ----------
def embed(texts: Iterable[str]) -> list[list[float]]:
    out = []
    for t in texts:
        r = ollama.embeddings(model=EMBED_MODEL, prompt=t)
        out.append(r["embedding"])
    return out

# ---------- 메인 RAG 클래스 ----------
class CRag:
    def __init__(self, kb_dir: str = "knowledge", db_dir: str = "chroma_db",
                 state_db: str = "rag_state.sqlite"):
        self.kb_dir = Path(kb_dir)
        self.client = chromadb.PersistentClient(path=db_dir)
        self.col = self.client.get_or_create_collection(
            "openclaw_kb", metadata={"hnsw:space": "cosine"}
        )
        self.state = sqlite3.connect(state_db, check_same_thread=False)
        self.state.execute("""
            CREATE TABLE IF NOT EXISTS indexed(
                path TEXT PRIMARY KEY, mtime REAL, chunk_ids TEXT
            )""")
        self.state.commit()

    # --- 인덱스 관리 ---
    def reindex_file(self, path: str):
        p = Path(path)
        if not p.exists():
            return self.remove_file(path)
        text = p.read_text(encoding="utf-8")
        agent = self._infer_agent(p)
        chunks = chunk_markdown(text, str(p))
        if not chunks:
            return
        vecs = embed(c.text for c in chunks)
        self.col.upsert(
            ids=[c.id for c in chunks],
            embeddings=vecs,
            documents=[c.text for c in chunks],
            metadatas=[{
                "file": c.file,
                "header": c.header_path,
                "agent": agent,
            } for c in chunks],
        )
        # 이전 chunk 중 이번에 사라진 것 삭제
        old = self._get_old_chunks(str(p))
        new_ids = {c.id for c in chunks}
        stale = [i for i in old if i not in new_ids]
        if stale:
            self.col.delete(ids=stale)
        self._save_state(str(p), p.stat().st_mtime, list(new_ids))

    def remove_file(self, path: str):
        ids = self._get_old_chunks(path)
        if ids:
            self.col.delete(ids=ids)
        self.state.execute("DELETE FROM indexed WHERE path=?", (path,))
        self.state.commit()

    def _infer_agent(self, p: Path) -> str:
        # knowledge/<agent>/xxx.md 구조 가정
        parts = p.relative_to(self.kb_dir).parts
        return parts[0] if len(parts) > 1 else "shared"

    def _get_old_chunks(self, path: str) -> list[str]:
        row = self.state.execute(
            "SELECT chunk_ids FROM indexed WHERE path=?", (path,)).fetchone()
        return row[0].split(",") if row and row[0] else []

    def _save_state(self, path: str, mtime: float, ids: list[str]):
        self.state.execute(
            "INSERT OR REPLACE INTO indexed(path, mtime, chunk_ids) VALUES(?,?,?)",
            (path, mtime, ",".join(ids)))
        self.state.commit()

    def cold_scan(self):
        for p in self.kb_dir.rglob("*.md"):
            row = self.state.execute(
                "SELECT mtime FROM indexed WHERE path=?", (str(p),)).fetchone()
            if not row or row[0] < p.stat().st_mtime:
                self.reindex_file(str(p))

    # --- 쿼리 ---
    def retrieve(self, question: str, agent: str | None = None,
                 k: int = TOP_K) -> list[dict]:
        qvec = embed([question])[0]
        where = {"agent": agent} if agent else None
        r = self.col.query(query_embeddings=[qvec], n_results=k, where=where)
        docs = r["documents"][0]
        metas = r["metadatas"][0]
        dists = r["distances"][0]
        return [
            {"text": d, "meta": m, "score": 1 - dist}
            for d, m, dist in zip(docs, metas, dists)
        ]

    def format_context(self, hits: list[dict]) -> str:
        blocks = []
        for h in hits:
            blocks.append(
                f"### {h['meta'].get('header','')} "
                f"(src={h['meta'].get('file','')}, score={h['score']:.2f})\n"
                f"{h['text']}"
            )
        return "\n\n---\n\n".join(blocks)

# ---------- 파일 감시 ----------
class _Handler(FileSystemEventHandler):
    def __init__(self, rag: CRag):
        self.rag = rag
    def on_modified(self, e):
        if not e.is_directory and e.src_path.endswith(".md"):
            self.rag.reindex_file(e.src_path)
    def on_created(self, e):
        if not e.is_directory and e.src_path.endswith(".md"):
            self.rag.reindex_file(e.src_path)
    def on_deleted(self, e):
        if not e.is_directory and e.src_path.endswith(".md"):
            self.rag.remove_file(e.src_path)

def start_watcher(rag: CRag) -> Observer:
    obs = Observer()
    obs.schedule(_Handler(rag), str(rag.kb_dir), recursive=True)
    obs.start()
    return obs

# ---------- 진입점 ----------
if __name__ == "__main__":
    rag = CRag()
    rag.cold_scan()
    obs = start_watcher(rag)
    try:
        while True:
            q = input("query> ").strip()
            if not q:
                continue
            hits = rag.retrieve(q, agent="nanoclaw")
            print(rag.format_context(hits))
    except KeyboardInterrupt:
        obs.stop()
    obs.join()
```

### 6.1 OpenClaw gateway에서 호출

```python
# gateway.py (요지)
from c_rag import CRag
rag = CRag()
rag.cold_scan()
start_watcher(rag)

async def build_prompt(agent_id: str, user_msg: str) -> str:
    hits = rag.retrieve(user_msg, agent=agent_id, k=5)
    return f"""{SYSTEM_PROMPT}

## 참고 지식 (자동 검색)
{rag.format_context(hits)}

## 사용자
{user_msg}
"""
```

참조:
- Chroma Python API: https://docs.trychroma.com/docs/collections/manage-collections
- watchdog 예제: https://python-watchdog.readthedocs.io/en/stable/quickstart.html

---

## 7. 토큰 절감 효과 추정

### 7.1 전 / 후 비교 (800줄 knowledge 기준)

가정:

- `knowledge/` 총 800줄 × 평균 15 토큰/줄 = **~12,000 토큰**.
- top-5 chunk × 평균 700 토큰 = **~3,500 토큰**.
- 하루 에이전트 호출 500회, 월 15,000회.

| 항목 | 전(전체 주입) | 후(top-5 RAG) | 비고 |
|-----|-------------|-------------|------|
| 호출당 context | 12,000 tok | 3,500 tok | -71% |
| 월 context 소비 | 180M tok | 52.5M tok | -127M tok |
| 비용(Sonnet 입력 $3/Mtok) | $540 | $158 | **월 $382 절감** |
| + 임베딩 비용 | $0 | $0 (로컬 Ollama) | - |

### 7.2 지연 비용

- 임베딩 1회(bge-m3, CPU) ≈ 50-150ms.
- Chroma 검색(10만 벡터) ≈ 5-20ms.
- 총 추가 지연 ~100-200ms. LLM 호출 1-5초에 비하면 미미.
- GPU(RTX 3060+)면 임베딩 ~10ms로 떨어짐.

### 7.3 품질 주의

context 감소가 무조건 좋은 건 아니다. retrieval이 **실패**하면 (틀린 chunk 상위) 오히려 오답 유도. 정확도 보전을 위해:

- top-k를 보수적으로 (3→5→7 튜닝).
- 하이브리드 검색(섹션 8).
- `score < 임계값`일 땐 chunk 제외 (Chroma distance 0.3 초과 시 drop 등).

참조:
- Anthropic pricing: https://www.anthropic.com/pricing

---

## 8. 하이브리드 검색 (키워드 + 벡터)

### 8.1 왜 하이브리드인가

벡터 검색은 의미 유사성엔 강하나 **정확한 식별자**(함수명 `send_slack_message`, 에러코드 `E_AUTH_401`, 한글 고유명사)엔 약하다. SQLite FTS 같은 **BM25/키워드** 검색이 보완한다.

### 8.2 RRF (Reciprocal Rank Fusion) 결합

서로 다른 retriever의 랭킹을 합치는 표준 기법. 각 결과의 순위 r에 대해:

```
score(doc) = Σ  1 / (k + r_i(doc))      # k=60 관행
```

```python
def rrf(rankings: list[list[str]], k: int = 60) -> list[tuple[str, float]]:
    scores: dict[str, float] = {}
    for ranks in rankings:
        for r, doc_id in enumerate(ranks, start=1):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + r)
    return sorted(scores.items(), key=lambda x: -x[1])
```

### 8.3 C에서의 실용 조합

```
질의
├── bge-m3 → Chroma top-10  ──┐
└── SQLite FTS5 MATCH  top-10 ─┤→ RRF → top-5 → 프롬프트
```

기존 FTS 테이블(04b2에서 이미 구축)을 **폐기하지 말고** 그대로 두고 병렬 검색 → fusion. 코드 추가량은 40줄 정도.

### 8.4 Chroma 자체 하이브리드 (참고)

Chroma 0.5+부터 `$contains` 필터를 `where_document`에서 지원 → 벡터 + 키워드 동시 절. 단, 완전한 BM25는 아님.

```python
col.query(query_embeddings=[qvec], n_results=5,
          where_document={"$contains": "send_slack_message"})
```

참조:
- RRF 원논문: https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf
- SQLite FTS5: https://www.sqlite.org/fts5.html
- Chroma full-text: https://docs.trychroma.com/docs/querying-collections/full-text-search

---

## 9. 임베딩 모델 업그레이드 전략 (re-index 비용)

### 9.1 임베딩 교체 = DB 재빌드

**다른 모델의 벡터는 같은 공간에 못 산다.** nomic 768 차원과 bge-m3 1024 차원은 애초에 shape부터 다르고, 같은 차원이어도 학습이 다르면 코사인 거리가 무의미.

따라서 모델 교체 = 전 knowledge 재임베딩 = 시간·GPU 재소비.

### 9.2 규모별 재인덱싱 시간 추정

| knowledge 규모 | chunk 수(대략) | CPU 시간(bge-m3) | GPU 시간 |
|--------------|--------------|-----------------|---------|
| 1 MB | ~1,500 | ~3분 | ~30초 |
| 10 MB | ~15,000 | ~30분 | ~5분 |
| 100 MB | ~150,000 | ~5시간 | ~1시간 |

### 9.3 무중단 전환 패턴 (blue-green 인덱스)

1. 기존 컬렉션 `kb_v1` 운영 유지.
2. 새 컬렉션 `kb_v2` 백그라운드 재빌드.
3. 완료 후 쿼리 경로를 `kb_v2`로 atomic switch.
4. 한참 뒤 `kb_v1` 드롭.

Chroma에선 컬렉션명만 바꾸면 되므로 단순.

```python
QUERY_COL = "kb_v1"  # env에서 주입 → 전환 시 restart or hot-reload
```

### 9.4 임베딩 버전 메타데이터 기록

각 chunk에 `embed_model` 메타를 넣어두면, 한 DB에 섞여 들어가도 필터로 구분 가능.

```python
metadatas=[{..., "embed_model": "bge-m3@v1"}]
```

### 9.5 언제 업그레이드 할 가치가 있나

- MTEB 한국어 스코어 +3 포인트 이상 차이.
- 차원 축소로 VRAM 50% 감소 (예: Matryoshka 임베딩의 512차원 컷).
- 컨텍스트 창이 512→8k로 변경 (chunk 상한 완화).

참조:
- Matryoshka embeddings: https://huggingface.co/blog/matryoshka
- MTEB: https://github.com/embeddings-benchmark/mteb

---

## 10. 함정

### 10.1 chunk 경계가 문맥을 끊는다

예:

```
## 인증
Slack 봇은 xoxb 토큰을 쓴다. 단,
━━━ chunk 경계 ━━━
Enterprise Grid 워크스페이스는 xoxa 토큰이 필요하다.
```

질의 "Enterprise Grid 인증"은 두 번째 chunk만 회수 → "왜 xoxa인가" 근거 소실.

**대응**:

- overlap 100 토큰 (상단 문맥 일부 포함).
- 헤더 경로 prefix(`## 인증 >`)를 모든 chunk 앞에 붙임.
- MarkdownHeaderTextSplitter 사용 (LangChain 제공).
- "작은 chunk 회수 → 큰 parent 반환" 패턴 (parent-child retriever).

### 10.2 임베딩 모델 교체 시 DB 재빌드 필요

9.1 참조. 의외로 많이 간과되는 함정 — 모델을 가볍게 바꿔보고 "왜 결과가 엉망이지?" 하게 된다. **혼재 인덱스는 거의 항상 버그다.**

### 10.3 한국어 형태소 불일치

BPE/sentencepiece 토크나이저는 한국어 어미 활용을 부분적으로만 다룬다. "실행한다"와 "실행했다"가 다른 토큰 시퀀스 → 미세한 벡터 차이.

**대응**:

- 쿼리 재작성(LLM으로 "핵심 명사 추출") 후 임베딩.
- 명사 추출 기반 키워드 인덱스를 FTS로 병행 (섹션 8).
- 다국어 학습이 더 많은 bge-m3/arctic2 선호 (섹션 2).

### 10.4 top-k 맹신

top-5가 전부 틀린 chunk면 LLM이 환각으로 답한다. distance 임계값 컷은 필수.

```python
hits = [h for h in rag.retrieve(q) if h["score"] > 0.35]
if not hits:
    # RAG 결과 없음 → LLM에 "지식에 없습니다" 안내
    return fallback_prompt(q)
```

### 10.5 중복 문서 편향

같은 내용이 여러 .md에 복붙되어 있으면 top-5 전부가 동일 문장의 변주 → 다양성 ↓.

**대응**:

- MMR(Maximal Marginal Relevance) 재랭킹.
- chunk 해시 dedupe (같은 sha256이면 한 번만 반환).

### 10.6 watchdog이 에디터의 atomic-save와 충돌

Vim/VSCode 일부 설정은 저장 시 `file.md~` 생성 → 원본 rename. on_deleted + on_created 이벤트 쌍이 튐. debounce(200ms) 래퍼가 필요.

### 10.7 Ollama 서버 down 시 인덱싱 실패

`ollama.embeddings()`가 `ConnectionError`를 던진다. 큐잉/재시도 없으면 한 파일 실패로 전체 스캔 중단.

**대응**: `tenacity.retry` + 실패 파일 DLQ 테이블.

### 10.8 Chroma 컬렉션 마이그레이션 주의

Chroma 0.4 → 0.5 메이저에선 내부 스토리지 포맷이 변했다. 운영 중 버전 업 시 `chroma utils vacuum` 같은 마이그레이션 단계 필요. 프로덕션은 버전 핀 필수.

### 10.9 개인정보/비밀 파일 자동 임베딩

watchdog이 `knowledge/**`를 전수 스캔하므로, 누가 `secrets.md`를 떨어뜨리면 벡터화된 원문이 DB에 남는다.

**대응**: `.ragignore` 파일 규칙 (gitignore 스타일) 도입, 또는 ext 화이트리스트만 허용.

### 10.10 임베딩 **캐시 무효화**

chunk 내용이 동일해도 prefix/헤더 path가 바뀌면 hash가 달라져 재임베딩된다. 비용을 아끼려면 hash 대상을 `chunk 본문만`으로 좁히고 헤더는 메타데이터로 분리하는 설계가 유리.

참조:
- Parent-Document Retriever: https://python.langchain.com/docs/how_to/parent_document_retriever/
- MMR: https://python.langchain.com/docs/how_to/example_selectors_mmr/
- Chroma migration: https://docs.trychroma.com/docs/overview/migration

---

## 부록 A. 최소 설치 스크립트

```bash
# Ollama (이미 설치되어 있다고 가정)
ollama pull bge-m3

# Python 의존성
python -m venv .venv && source .venv/bin/activate
pip install chromadb==0.5.* ollama watchdog tenacity

# 첫 콜드 인덱싱
python c_rag.py   # 대화형 query 모드 진입 전 cold_scan 실행됨
```

## 부록 B. 자가 점검 체크리스트

- [ ] `knowledge/` 크기 측정 — 30KB 초과인가?
- [ ] 에이전트별 필터링 필요한가? (agentId 메타 설계)
- [ ] MD 파일에 `##` 헤더가 잘 구조화되어 있는가? (chunking 품질 전제)
- [ ] Ollama 모델 pull 완료 (`ollama list`에 bge-m3 존재)?
- [ ] Chroma persist 경로가 gitignore에 추가되어 있는가?
- [ ] `secrets.*`, `.env` 같은 파일이 `knowledge/` 밑에 없는가?
- [ ] watchdog debounce 로직이 있는가? (벤더 에디터 대응)
- [ ] distance 임계값 기반 drop 로직이 있는가?
- [ ] FTS 폴백 또는 하이브리드 검색이 있는가?
- [ ] 임베딩 모델 버전을 메타데이터에 기록하는가?

## 부록 C. 참고 링크 모음

- Ollama embeddings 블로그: https://ollama.com/blog/embedding-models
- Ollama API 문서: https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embeddings
- Chroma 공식: https://docs.trychroma.com/
- Chroma where 필터: https://docs.trychroma.com/docs/querying-collections/metadata-filtering
- FAISS: https://github.com/facebookresearch/faiss/wiki
- Qdrant: https://qdrant.tech/documentation/
- LanceDB: https://lancedb.github.io/lancedb/
- LangChain RAG 튜토리얼: https://python.langchain.com/docs/tutorials/rag/
- LangChain MarkdownHeaderTextSplitter: https://python.langchain.com/docs/how_to/markdown_header_metadata_splitter/
- LlamaIndex RAG: https://docs.llamaindex.ai/en/stable/understanding/rag/
- bge-m3: https://huggingface.co/BAAI/bge-m3
- Snowflake Arctic Embed 2: https://huggingface.co/Snowflake/snowflake-arctic-embed-l-v2.0
- MTEB 리더보드: https://huggingface.co/spaces/mteb/leaderboard
- watchdog: https://python-watchdog.readthedocs.io/
- RRF 원논문(Cormack et al.): https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf

---

끝. 다음 문서 `09b_*`에서는 여기서 쌓은 벡터 인덱스 위에 **reranker**(Cohere rerank 또는 로컬 bge-reranker-v2-m3)와 **에이전트 라우팅**(질의 유형에 따라 RAG on/off)을 얹는 패턴을 다룰 예정.
