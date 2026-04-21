# 08b. MCP 서버 — C 에이전트를 위한 커스텀 서버 설계

> 대상: 한국어 파워유저. 목표: 500-750줄. 추측 금지 원칙 — 공식 문서에 없는 사항은 "미명시"로 표기.
> 주요 소스:
> - https://modelcontextprotocol.io/introduction
> - https://modelcontextprotocol.io/docs/concepts/architecture
> - https://github.com/modelcontextprotocol/python-sdk (README)

---

## 1. MCP 개요 (프로토콜 목적, JSON-RPC, stdio/HTTP 전송)

### 1.1 프로토콜 목적

MCP(Model Context Protocol)는 AI 애플리케이션을 외부 시스템(데이터 소스, 도구, 워크플로우)에 연결하기
위한 **오픈소스 표준**이다. 공식 문서의 비유를 빌리면 "AI 애플리케이션을 위한 USB-C 포트" —
한 번 서버를 만들면 MCP를 지원하는 모든 클라이언트(Claude Code, Claude Desktop, ChatGPT, VS Code,
Cursor 등)에서 재사용할 수 있다.

> "MCP (Model Context Protocol) is an open-source standard for connecting AI applications
> to external systems."
> — https://modelcontextprotocol.io/introduction

MCP는 **프로토콜만** 정의한다. LLM이 어떻게 컨텍스트를 사용할지, 어떻게 추론할지는 규정하지
않는다("MCP focuses solely on the protocol for context exchange").

### 1.2 참여자(Participants)

MCP는 **클라이언트-서버 아키텍처**를 따르며, 세 가지 참여자가 있다.

| 참여자 | 역할 |
|---|---|
| **MCP Host** | AI 애플리케이션 본체. 여러 MCP Client를 조정·관리 (예: Claude Code, Claude Desktop) |
| **MCP Client** | Host 내부에서 각 Server와 전용 연결을 유지 (서버당 하나) |
| **MCP Server** | 컨텍스트를 제공하는 프로그램 (로컬 또는 원격) |

Host는 연결하려는 각 Server마다 **독립된 Client 인스턴스**를 만든다. 즉, VS Code가 Sentry MCP와
filesystem MCP에 모두 연결하면 Client 객체 두 개가 존재한다.

### 1.3 두 개의 레이어

MCP는 개념적으로 두 레이어로 나뉜다.

- **Data layer (내부)**: JSON-RPC 2.0 기반 프로토콜. 라이프사이클, primitives(tools/resources/prompts),
  notifications를 정의.
- **Transport layer (외부)**: 실제 통신 채널과 프레이밍, 인증을 담당.

> "The transport layer abstracts communication details from the protocol layer, enabling the
> same JSON-RPC 2.0 message format across all transport mechanisms."

### 1.4 전송(Transport) 방식 — 두 가지

MCP 스펙은 **두 개의 전송 메커니즘**을 지원한다.

1. **Stdio transport**: 표준 입출력(stdin/stdout)을 사용한 같은 머신의 프로세스 간 통신.
   네트워크 오버헤드 없음. 로컬 서버의 기본값.
2. **Streamable HTTP transport**: HTTP POST로 client→server 메시지 전송, 스트리밍이 필요하면
   Server-Sent Events(SSE) 사용. 원격 서버에 적합하며 Bearer token/API key/OAuth 등 표준 HTTP
   인증을 사용.

> "MCP recommends using OAuth to obtain authentication tokens." (HTTP 전송 시)

C 에이전트처럼 **로컬 머신에서만 동작**하는 오케스트레이션 툴은 **stdio 전송**이 자연스럽다.

### 1.5 JSON-RPC 2.0

메시지 형식은 모두 JSON-RPC 2.0이다. 세 가지 메시지 타입이 있다.

- **Request**: `id`, `method`, `params` 포함 → 응답 기대
- **Response**: `id`로 Request와 매칭, `result` 또는 `error` 포함
- **Notification**: `id` 없음 → 응답 없음 (단방향 통지)

예시(공식 문서 발췌):

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "weather_current",
    "arguments": {"location": "San Francisco", "units": "imperial"}
  }
}
```

참조: https://modelcontextprotocol.io/docs/concepts/architecture

---

## 2. MCP 서버 기본 구조 (Python SDK)

Python SDK는 두 가지 API 레벨을 제공한다.

### 2.1 FastMCP (고수준 API) — 권장

대부분의 사용 사례에서 적합. 타입 힌트와 docstring으로 스키마·설명을 자동 생성한다.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Demo", json_response=True)

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

@mcp.resource("greeting://{name}")
def get_greeting(name: str) -> str:
    """Get a personalized greeting"""
    return f"Hello, {name}!"

@mcp.prompt()
def greet_user(name: str, style: str = "friendly") -> str:
    """Generate a greeting prompt"""
    return f"Please write a {style} greeting for {name}."

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

기본 전송은 stdio. 위 예시는 HTTP로 전환한 형태.

### 2.2 저수준 Server (세밀 제어)

입력 스키마를 수동으로 정의하거나, 복잡한 초기화/라이프사이클을 다룰 때 사용.

```python
import asyncio
import mcp.server.stdio
import mcp.types as types
from mcp.server.lowlevel import NotificationOptions, Server
from mcp.server.models import InitializationOptions

server = Server("example-server")

@server.list_tools()
async def handle_list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="query_db",
            description="Query the database",
            inputSchema={
                "type": "object",
                "properties": {"query": {"type": "string"}},
                "required": ["query"],
            },
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    if name != "query_db":
        raise ValueError(f"Unknown tool: {name}")
    return [types.TextContent(type="text", text="Query results...")]

async def run():
    async with mcp.server.stdio.stdio_server() as (read_stream, write_stream):
        await server.run(
            read_stream,
            write_stream,
            InitializationOptions(
                server_name="example-server",
                server_version="0.1.0",
                capabilities=server.get_capabilities(
                    notification_options=NotificationOptions(),
                    experimental_capabilities={},
                ),
            ),
        )

if __name__ == "__main__":
    asyncio.run(run())
```

핵심 데코레이터:

- `@server.list_tools()` → 클라이언트의 `tools/list` 요청에 응답
- `@server.call_tool()` → 클라이언트의 `tools/call` 요청에 응답
- `@server.list_resources()`, `@server.read_resource()` → resources용 (미명시 구현 세부는 SDK 문서 참조)
- `@server.list_prompts()`, `@server.get_prompt()` → prompts용 (동일)

참조: https://github.com/modelcontextprotocol/python-sdk

### 2.3 Context 주입

FastMCP는 툴 함수에 `Context` 파라미터를 허용한다. 로깅, 진행률 보고, 리소스 읽기 등에 사용.

```python
from mcp.server.fastmcp import Context, FastMCP
from mcp.server.session import ServerSession

mcp = FastMCP(name="Progress Example")

@mcp.tool()
async def long_task(task_name: str, ctx: Context[ServerSession, None],
                   steps: int = 5) -> str:
    await ctx.info(f"Starting: {task_name}")
    for i in range(steps):
        progress = (i + 1) / steps
        await ctx.report_progress(
            progress=progress, total=1.0,
            message=f"Step {i + 1}/{steps}",
        )
    return f"Task '{task_name}' completed"
```

---

## 3. Resources, Prompts, Tools 차이

공식 문서(Architecture)에 따르면 MCP는 **세 가지 서버 primitive**를 정의한다.

| Primitive | 목적 | 예시 | 부작용 |
|---|---|---|---|
| **Tools** | AI가 실행하는 **동작** (함수 호출) | 파일 쓰기, API 호출, DB 쿼리 | 있음 — 상태 변경 가능 |
| **Resources** | AI에 제공되는 **컨텍스트 데이터** | 파일 내용, DB 스키마, API 응답 | 없음 — 읽기 전용 성격 |
| **Prompts** | 상호작용을 구조화하는 **재사용 템플릿** | 시스템 프롬프트, few-shot 예시 | 없음 — 템플릿 |

각 primitive에는 발견(`*/list`), 조회(`*/get` 또는 `*/read`), 실행(`tools/call`)용 메서드가 있다.

> "MCP clients will use the `*/list` methods to discover available primitives."

### 3.1 의사결정 가이드

- **읽기/조회만 하는가?** → Resource (예: `openclaw://agents/alpha/knowledge`)
- **실행/변경하는가?** → Tool (예: `commit_config`, `rollback_config`)
- **고정 포맷의 프롬프트 템플릿인가?** → Prompt (예: "코드 리뷰 프롬프트")

### 3.2 Client primitives (참고)

서버 쪽뿐 아니라 클라이언트도 primitive를 노출할 수 있다.

- **Sampling**: 서버가 클라이언트의 LLM에게 completion 요청 (`sampling/complete`)
- **Elicitation**: 서버가 사용자에게 추가 정보 요청 (`elicitation/request`)
- **Logging**: 서버→클라이언트 로그 메시지

C 에이전트 서버는 주로 tools를 노출하므로 client primitive는 선택적이다.

참조: https://modelcontextprotocol.io/docs/concepts/architecture#primitives

---

## 4. stdio 통신 방식 (stdin/stdout JSON-RPC 프레임)

### 4.1 동작 원리

Host가 서버 프로세스를 **자식 프로세스로 spawn**한다. 이 자식 프로세스의 stdin/stdout이
JSON-RPC 메시지 채널이 된다.

```
[Host/Client]  ──stdin──>  [MCP Server]
[Host/Client]  <──stdout──  [MCP Server]
                            [MCP Server] ──stderr──> (로그, 디버그용)
```

- **stderr**: 서버 로그 출력 채널. 프로토콜 메시지에 섞이지 않음.
- **stdout**: JSON-RPC 메시지 전용. `print()` 실수로 stdout에 출력하면 **프로토콜이 깨진다.**

### 4.2 프레이밍

공식 Architecture 문서에서는 "message framing"을 transport layer의 책임으로만 설명하고
stdio의 구체적 프레임 규칙은 스펙 문서(`/specification/latest/basic/transports`)에 위임한다.
일반적으로 알려진 규칙(SDK 구현 기준):

- 각 JSON-RPC 메시지는 **한 줄(newline-delimited)** 로 전송됨 — 미명시(이 페이지 한정). 정확한 규칙은
  스펙 문서를 참조.
- 메시지 내부에는 개행이 없어야 함(직렬화된 JSON).

Python SDK의 `mcp.server.stdio.stdio_server()`가 이 프레이밍을 **자동 처리**하므로 사용자는
`read_stream`/`write_stream` 추상화만 다루면 된다.

### 4.3 라이프사이클

1. **Initialize**: 클라이언트가 `initialize` request → 서버가 capabilities 응답
2. 클라이언트가 `notifications/initialized` 통지 → 정상 동작 시작
3. 이후 `tools/list`, `tools/call`, `resources/read` 등 임의의 요청 교환
4. 서버 프로세스 종료(stdin EOF 또는 kill) → 연결 종료

예시 initialize 요청(공식 문서):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {"elicitation": {}},
    "clientInfo": {"name": "example-client", "version": "1.0.0"}
  }
}
```

응답:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "tools": {"listChanged": true},
      "resources": {}
    },
    "serverInfo": {"name": "example-server", "version": "1.0.0"}
  }
}
```

---

## 5. C 에이전트를 위한 커스텀 MCP 서버 설계

C 에이전트(`c_tools_mcp`)는 OpenClaw 오케스트레이터 역할의 C 에이전트가 다른 에이전트(alpha, beta…)
를 관리·감사할 때 호출할 툴 세트를 제공한다.

> 참고: OpenClaw / nanoclaw / AGENTS.md / openclaw.json 등은 **이 프롬프트에서 명시된 용어**로,
> 공식 MCP 문서에는 미명시. 파일 경로·스키마는 프로젝트 규약에 따라 조정 필요.

### 5.1 제공 툴 요약

| 툴 이름 | 동작 | 부작용 |
|---|---|---|
| `read_session_usage` | 세션 JSONL 파싱 → 토큰 사용량 집계 | 읽기 전용 |
| `propose_downgrade` | AGENTS.md에 다운그레이드 제안 기록 | 파일 쓰기 |
| `commit_config` | openclaw.json을 git commit | git 상태 변경 |
| `rollback_config` | 최근 n개 커밋 revert | git 상태 변경 |
| `health_check` | openclaw health 파싱 | 읽기 전용 |
| `compact_knowledge` | knowledge/ 디렉터리 요약 | 파일 쓰기 |

### 5.2 툴별 input schema + 예시 응답

#### 5.2.1 `read_session_usage`

```json
{
  "name": "read_session_usage",
  "description": "Parse session JSONL and return token usage aggregates for an agent on a date.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "agentId": {"type": "string", "description": "Agent identifier (e.g. 'alpha')"},
      "date":    {"type": "string", "description": "ISO-8601 date, e.g. '2026-04-19'"}
    },
    "required": ["agentId", "date"]
  }
}
```

응답 예시:

```json
{
  "content": [{
    "type": "text",
    "text": "{\"agentId\":\"alpha\",\"date\":\"2026-04-19\",\"input_tokens\":12450,\"output_tokens\":3820,\"cache_read\":9800,\"cache_write\":1500,\"cost_usd\":0.42}"
  }]
}
```

#### 5.2.2 `propose_downgrade`

```json
{
  "name": "propose_downgrade",
  "description": "Append a downgrade proposal entry to AGENTS.md.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "agentId":  {"type": "string"},
      "newModel": {"type": "string", "description": "e.g. 'claude-haiku-4-5'"},
      "reason":   {"type": "string", "description": "Optional justification"}
    },
    "required": ["agentId", "newModel"]
  }
}
```

응답:

```json
{"content":[{"type":"text","text":"Proposal appended: agent=alpha -> claude-haiku-4-5 (line 142)"}]}
```

#### 5.2.3 `commit_config`

```json
{
  "name": "commit_config",
  "description": "Stage openclaw.json and create a git commit.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "message": {"type": "string", "minLength": 1}
    },
    "required": ["message"]
  }
}
```

응답:

```json
{"content":[{"type":"text","text":"Committed 9f3a1b2: 'bump alpha to haiku'"}]}
```

#### 5.2.4 `rollback_config`

```json
{
  "name": "rollback_config",
  "description": "Revert the last N commits that touched openclaw.json.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "n": {"type": "integer", "minimum": 1, "maximum": 20, "default": 1}
    },
    "required": ["n"]
  }
}
```

응답:

```json
{"content":[{"type":"text","text":"Reverted 1 commit(s). HEAD now at 7c22d0f"}]}
```

#### 5.2.5 `health_check`

```json
{
  "name": "health_check",
  "description": "Run 'openclaw health' and return parsed JSON.",
  "inputSchema": {"type": "object", "properties": {}}
}
```

응답:

```json
{"content":[{"type":"text","text":"{\"status\":\"ok\",\"agents\":{\"alpha\":\"healthy\",\"beta\":\"degraded\"}}"}]}
```

#### 5.2.6 `compact_knowledge`

```json
{
  "name": "compact_knowledge",
  "description": "Summarize the agent's knowledge/ directory into a compact snapshot.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "agentId":      {"type": "string"},
      "maxBytes":     {"type": "integer", "default": 8192}
    },
    "required": ["agentId"]
  }
}
```

응답:

```json
{"content":[{"type":"text","text":"Compacted 14 files -> knowledge/.compact-2026-04-19.md (7.8 KB)"}]}
```

### 5.3 설계 팁

- **순수 읽기 툴**은 idempotent하게 — 같은 입력 → 같은 출력 (테스트 용이)
- **쓰기 툴**은 dry-run 옵션을 고려 (예: `propose_downgrade`에 `dryRun: bool`)
- **에러 응답**: JSON-RPC error 객체로 반환하되, 툴 실행 중 예외는 `isError: true`로 content
  배열 안에 서술하는 패턴도 SDK가 지원 (미명시 — 구체적 필드는 SDK 문서 참조)

---

## 6. 에이전트에 MCP 서버 연결

### 6.1 Claude Code / Claude Desktop config

Claude Code는 `mcpServers` 필드로 stdio 서버를 선언한다. 대표적 위치: 프로젝트 루트 `.mcp.json`
또는 `~/.claude/config.json` (정확한 경로·파일명은 제품 문서 참조 — 공식 MCP 사양에는 미명시).

```json
{
  "mcpServers": {
    "c_tools": {
      "command": "python",
      "args": ["-m", "c_tools_mcp"],
      "env": {
        "OPENCLAW_HOME": "/home/nini/.openclaw",
        "LOG_LEVEL": "info"
      }
    }
  }
}
```

Host는 이 설정을 읽어 서버 프로세스를 spawn하고 stdio로 JSON-RPC 교환.

### 6.2 OpenClaw 오케스트레이터의 `mcpServers`

OpenClaw가 에이전트별로 MCP 서버를 바인딩하는 방식(가정):

```json
{
  "agents": {
    "alpha": {
      "model": "claude-sonnet-4-5",
      "mcpServers": {
        "c_tools": {
          "command": "uv",
          "args": ["run", "python", "-m", "c_tools_mcp"],
          "cwd": "/home/nini/workspace/openclaw"
        }
      }
    }
  }
}
```

> OpenClaw의 정확한 스키마는 **미명시**. 위는 Claude Code `mcpServers` 형식을 참고한 합리적 추정.

### 6.3 nanoclaw 컨테이너에서 실행

컨테이너 실행 시 고려사항:

- MCP 서버 바이너리/스크립트를 이미지에 포함하거나 bind mount
- git 작업을 수행하므로 **.git 디렉터리 bind mount** 필요
- stdout에 다른 로그가 섞이지 않도록 `LOG_TO_STDERR=1` 등 환경변수 설정
- (nanoclaw 구체 설정 포맷은 미명시)

### 6.4 연결 확인

클라이언트가 초기화에 성공하면 서버의 `serverInfo`와 `capabilities`가 반환된다. `tools/list`로
등록된 툴이 보이는지 확인.

---

## 7. 권한·샌드박스 (파일시스템·git 접근)

MCP 스펙은 툴이 "어떤" 동작을 하는지 정의하지 않는다. 권한 경계는 **Host + Server 구현**의
책임. C 에이전트 서버처럼 git·파일시스템을 건드리는 경우 다음 원칙을 권장.

### 7.1 Host 측 — 사용자 승인

- Claude Code 등 Host는 통상 **툴 호출 시 사용자 확인 프롬프트**를 띄운다 (동작 방식은 Host 제품 문서 참조 — MCP 스펙엔 미명시).
- allowlist/denylist로 특정 툴만 자동 승인 가능한 경우가 있음.

### 7.2 Server 측 — 방어적 구현

- **경로 화이트리스트**: 쓰기 툴은 `OPENCLAW_HOME` 하위만 허용
  ```python
  def _guard_path(p: Path):
      base = Path(os.environ["OPENCLAW_HOME"]).resolve()
      if not p.resolve().is_relative_to(base):
          raise ValueError(f"path escapes sandbox: {p}")
  ```
- **git 작업 범위 제한**: `git -C <OPENCLAW_HOME>` 으로만 실행, `--all` 금지
- **커밋 메시지 검증**: 사용자 입력을 셸에 직접 넣지 말 것 (`subprocess.run(..., shell=False)`)
- **revert 횟수 상한**: `rollback_config`의 `n`을 1-20으로 제한 (스키마에 `maximum: 20` 명시)

### 7.3 샌드박스 실행 옵션

- **컨테이너**: nanoclaw 컨테이너 내에서 서버 실행 (파일시스템 격리)
- **전용 OS 유저**: 서버 프로세스를 별도 unix user로 실행, git repo만 접근 가능하도록 권한 설정
- **읽기 전용 마운트**: 세션 로그는 `ro` 마운트, 쓰기 대상은 최소 경로만 `rw`

### 7.4 민감 데이터 배제

- 세션 JSONL에 API 키·PII가 있을 수 있음 → `read_session_usage` 결과에서 원문 content 배제, 토큰
  집계만 반환
- 에러 메시지에 절대 경로 전체를 노출하지 말 것

---

## 8. 디버깅

### 8.1 MCP Inspector

공식 개발 도구. 서버를 띄우고 UI에서 툴을 수동으로 호출 가능.

```bash
uv run mcp dev c_tools_mcp.py
# 또는
npx @modelcontextprotocol/inspector python -m c_tools_mcp
```

- 초기화 응답, `tools/list`, `tools/call` 결과 확인
- input schema 검증

참조: https://github.com/modelcontextprotocol/inspector

### 8.2 로그는 stderr로

```python
import logging, sys
logging.basicConfig(
    level=logging.INFO,
    stream=sys.stderr,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
log = logging.getLogger("c_tools")
```

**절대 `print()`을 쓰지 말 것** — stdout으로 나가면 JSON-RPC 프레임을 깨뜨린다.

### 8.3 Host 로그

- Claude Code / Claude Desktop은 MCP 서버 stderr를 자체 로그로 수집 (위치는 제품 문서 참조 — 미명시).
- 연결 실패 시 대부분 (a) `command`가 PATH에서 안 찾아짐, (b) 서버가 stdout에 로그를 흘림,
  (c) initialize 응답이 지연/누락 — 세 가지 중 하나.

### 8.4 수동 JSON-RPC 테스트

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"cli","version":"0"}}}' \
  | python -m c_tools_mcp
```

응답이 줄 단위 JSON으로 나오면 기본 통신 OK.

---

## 9. 완성 예시 — `c_tools_mcp.py` 스켈레톤

아래는 **저수준 Server API**를 사용한 약 150줄 스켈레톤. `git`/파일 접근 실제 구현은 주석으로
표시 (프로젝트별 경로 규약에 맞게 채울 것).

```python
"""c_tools_mcp.py — MCP server for the C (control) agent.

Exposes tools for managing OpenClaw agents: usage inspection, downgrade proposals,
git commit/rollback, health check, knowledge compaction.

Run via stdio:
    python -m c_tools_mcp
"""
import asyncio
import json
import logging
import os
import subprocess
import sys
from pathlib import Path

import mcp.server.stdio
import mcp.types as types
from mcp.server.lowlevel import NotificationOptions, Server
from mcp.server.models import InitializationOptions

logging.basicConfig(level=logging.INFO, stream=sys.stderr,
                    format="%(asctime)s [%(levelname)s] %(message)s")
log = logging.getLogger("c_tools")

OPENCLAW_HOME = Path(os.environ.get("OPENCLAW_HOME", "/home/nini/.openclaw")).resolve()

server = Server("c-tools")


def _guard(path: Path) -> Path:
    p = path.resolve()
    if not p.is_relative_to(OPENCLAW_HOME):
        raise ValueError(f"path escapes sandbox: {p}")
    return p


def _git(*args: str) -> str:
    r = subprocess.run(["git", "-C", str(OPENCLAW_HOME), *args],
                       capture_output=True, text=True, check=False)
    if r.returncode != 0:
        raise RuntimeError(f"git {args} failed: {r.stderr.strip()}")
    return r.stdout.strip()


# ---- tool registry ---------------------------------------------------------

@server.list_tools()
async def list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="read_session_usage",
            description="Parse session JSONL and return token usage for an agent on a date.",
            inputSchema={
                "type": "object",
                "properties": {
                    "agentId": {"type": "string"},
                    "date":    {"type": "string"},
                },
                "required": ["agentId", "date"],
            },
        ),
        types.Tool(
            name="propose_downgrade",
            description="Append a downgrade proposal to AGENTS.md.",
            inputSchema={
                "type": "object",
                "properties": {
                    "agentId":  {"type": "string"},
                    "newModel": {"type": "string"},
                    "reason":   {"type": "string"},
                },
                "required": ["agentId", "newModel"],
            },
        ),
        types.Tool(
            name="commit_config",
            description="Stage openclaw.json and create a git commit.",
            inputSchema={
                "type": "object",
                "properties": {"message": {"type": "string", "minLength": 1}},
                "required": ["message"],
            },
        ),
        types.Tool(
            name="rollback_config",
            description="Revert the last N commits that touched openclaw.json.",
            inputSchema={
                "type": "object",
                "properties": {
                    "n": {"type": "integer", "minimum": 1, "maximum": 20, "default": 1},
                },
                "required": ["n"],
            },
        ),
        types.Tool(
            name="health_check",
            description="Run 'openclaw health' and return parsed JSON.",
            inputSchema={"type": "object", "properties": {}},
        ),
        types.Tool(
            name="compact_knowledge",
            description="Summarize the agent's knowledge/ directory into a compact snapshot.",
            inputSchema={
                "type": "object",
                "properties": {
                    "agentId":  {"type": "string"},
                    "maxBytes": {"type": "integer", "default": 8192},
                },
                "required": ["agentId"],
            },
        ),
    ]


# ---- dispatch --------------------------------------------------------------

@server.call_tool()
async def call_tool(name: str, args: dict) -> list[types.TextContent]:
    log.info("call_tool name=%s", name)
    try:
        if name == "read_session_usage":
            out = _read_session_usage(args["agentId"], args["date"])
        elif name == "propose_downgrade":
            out = _propose_downgrade(args["agentId"], args["newModel"],
                                     args.get("reason"))
        elif name == "commit_config":
            out = _commit_config(args["message"])
        elif name == "rollback_config":
            out = _rollback_config(int(args.get("n", 1)))
        elif name == "health_check":
            out = _health_check()
        elif name == "compact_knowledge":
            out = _compact_knowledge(args["agentId"], int(args.get("maxBytes", 8192)))
        else:
            raise ValueError(f"unknown tool: {name}")
    except Exception as e:
        log.exception("tool failed")
        return [types.TextContent(type="text", text=f"ERROR: {e}")]
    payload = out if isinstance(out, str) else json.dumps(out, ensure_ascii=False)
    return [types.TextContent(type="text", text=payload)]


# ---- implementations (skeletons — fill in per project convention) ----------

def _read_session_usage(agent_id: str, date: str) -> dict:
    path = _guard(OPENCLAW_HOME / "sessions" / agent_id / f"{date}.jsonl")
    totals = {"agentId": agent_id, "date": date,
              "input_tokens": 0, "output_tokens": 0,
              "cache_read": 0, "cache_write": 0}
    if path.exists():
        for line in path.read_text().splitlines():
            try:
                ev = json.loads(line)
            except json.JSONDecodeError:
                continue
            u = ev.get("usage", {})
            totals["input_tokens"]  += u.get("input_tokens", 0)
            totals["output_tokens"] += u.get("output_tokens", 0)
            totals["cache_read"]    += u.get("cache_read_input_tokens", 0)
            totals["cache_write"]   += u.get("cache_creation_input_tokens", 0)
    return totals


def _propose_downgrade(agent_id: str, new_model: str, reason: str | None) -> str:
    md = _guard(OPENCLAW_HOME / "AGENTS.md")
    line = f"\n- [proposal] {agent_id} -> {new_model}"
    if reason:
        line += f" ({reason})"
    with md.open("a") as f:
        f.write(line)
    return f"Proposal appended to {md.name}"


def _commit_config(message: str) -> str:
    _git("add", "openclaw.json")
    _git("commit", "-m", message)
    sha = _git("rev-parse", "--short", "HEAD")
    return f"Committed {sha}: '{message}'"


def _rollback_config(n: int) -> str:
    _git("revert", "--no-edit", f"HEAD~{n-1}..HEAD" if n > 1 else "HEAD")
    head = _git("rev-parse", "--short", "HEAD")
    return f"Reverted {n} commit(s). HEAD now at {head}"


def _health_check() -> dict:
    r = subprocess.run(["openclaw", "health", "--json"],
                       capture_output=True, text=True, check=False)
    if r.returncode != 0:
        return {"status": "error", "stderr": r.stderr.strip()}
    return json.loads(r.stdout)


def _compact_knowledge(agent_id: str, max_bytes: int) -> str:
    kdir = _guard(OPENCLAW_HOME / "agents" / agent_id / "knowledge")
    chunks = []
    total = 0
    if kdir.exists():
        for f in sorted(kdir.glob("*.md")):
            txt = f.read_text()[:max_bytes]
            chunks.append(f"## {f.name}\n{txt}")
            total += len(txt)
            if total >= max_bytes:
                break
    out = kdir.parent / f".compact-{agent_id}.md"
    out.write_text("\n\n".join(chunks))
    return f"Compacted {len(chunks)} file(s) -> {out.name} ({total} B)"


# ---- entry point -----------------------------------------------------------

async def main() -> None:
    async with mcp.server.stdio.stdio_server() as (reader, writer):
        await server.run(
            reader, writer,
            InitializationOptions(
                server_name="c-tools",
                server_version="0.1.0",
                capabilities=server.get_capabilities(
                    notification_options=NotificationOptions(),
                    experimental_capabilities={},
                ),
            ),
        )


if __name__ == "__main__":
    asyncio.run(main())
```

### 실행 & 검증

1. **로컬 smoke test**
   ```bash
   uv run mcp dev c_tools_mcp.py
   ```
   Inspector UI에서 `tools/list` 6개 확인 → `health_check` 호출 테스트.

2. **Claude Code에 연결**
   `.mcp.json`에 5.1.의 설정 추가 → Claude Code 재시작.

3. **권한 경계 테스트**
   `OPENCLAW_HOME` 밖 경로를 유도하는 입력을 넣어 `_guard`가 예외를 던지는지 확인.

---

## 참고 링크 요약

- MCP 개요: https://modelcontextprotocol.io/introduction
- 아키텍처·Primitives·라이프사이클: https://modelcontextprotocol.io/docs/concepts/architecture
- Python SDK: https://github.com/modelcontextprotocol/python-sdk
- Inspector: https://github.com/modelcontextprotocol/inspector
- 스펙 (전송 프레이밍 등 세부): https://modelcontextprotocol.io/specification/latest
- 레퍼런스 서버 구현: https://github.com/modelcontextprotocol/servers

> 본 문서에서 "미명시"로 표기된 항목(정확한 파일 경로, 제품별 로그 위치, nanoclaw·OpenClaw 스키마
> 등)은 해당 제품/프로젝트 내부 문서에서 확인 후 갱신할 것.
