# Claude Agent SDK 완전 레퍼런스 (파워유저 대상)

> 대상 패키지
> - Python: `claude-agent-sdk` (PyPI) — `pip install claude-agent-sdk`, Python 3.10+
> - TypeScript: `@anthropic-ai/claude-agent-sdk` (npm) — `npm install @anthropic-ai/claude-agent-sdk`, Node.js 18+
>
> 공식 문서: <https://docs.claude.com/en/api/agent-sdk/overview>
>
> 표기 원칙: 공식 리포(`anthropics/claude-agent-sdk-python`, `anthropics/claude-agent-sdk-typescript`) README와 `src/claude_agent_sdk/types.py`에서 확인된 것만 단정 서술한다. 확인 실패 항목은 "확인 필요"로 표기. 문서 11장에 Verify 체크리스트를 따로 둔다.
>
> 교차 참조: `/home/nini/.claude/downloads/study/06_harness_nanoclaw.md` — nanoclaw(1.2.52)가 Agent SDK `0.2.29`(0.x 라인)를 사용한다는 로컬 근거가 있다. 본 문서는 **현재 최신(1.x / TypeScript 0.x 혼재)** 의 field명을 기준으로 한다.

---

## 1. SDK 개요

### 1.1 위치와 공식성
- Anthropic **공식** 라이브러리. 레포 owner가 `anthropics/` 오가니제이션이다.
- 런타임 두 종류:
  - **Python**: `claude-agent-sdk` (async 기반, `anyio`/`asyncio` 호환)
  - **TypeScript/JavaScript**: `@anthropic-ai/claude-agent-sdk` (Node 18+)
- 둘 다 내부적으로 **Claude Code CLI**를 subprocess로 실행한다. SDK는 stdio JSON 프로토콜(Control Protocol)로 CLI와 통신한다.
- 과거 명칭: **Claude Code SDK**. 2025년 중반 rename 되어 `ClaudeCodeOptions → ClaudeAgentOptions`로 바뀌었다. 0.1.0 이전 코드를 이관 중이라면 migration guide 확인 필요.

### 1.2 설치와 CLI 번들링
- Python wheel은 Claude Code CLI를 **번들**한다. `pip install` 만으로 CLI가 같이 온다. 별도 설치를 원하면:
  - `curl -fsSL https://claude.ai/install.sh | bash`
  - `ClaudeAgentOptions(cli_path="/path/to/claude")`로 경로 지정
- TypeScript 쪽 번들 정책: **확인 필요** (README는 `npm install`만 언급). 관행적으로 PATH의 `claude` 바이너리를 찾는다.

### 1.3 인증
- API 키 (Anthropic): 환경변수 `ANTHROPIC_API_KEY` 또는 `ClaudeAgentOptions(env={...})`
- Claude Code OAuth 토큰: `CLAUDE_CODE_OAUTH_TOKEN` — Claude 구독(Max Plan)을 SDK에서 쓸 때
- Bedrock/Vertex: CLI가 지원하는 환경변수를 그대로 전달하면 된다(세부 변수명은 **확인 필요** — docs.claude.com 참조)

### 1.4 Quick Start (Python)
```python
import anyio
from claude_agent_sdk import query

async def main():
    async for message in query(prompt="What is 2 + 2?"):
        print(message)

anyio.run(main)
```

### 1.5 Quick Start (TypeScript)
```ts
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "What is 2 + 2?",
})) {
  console.log(message);
}
```

참조: <https://docs.claude.com/en/api/agent-sdk/overview>

---

## 2. `query()` API — 핵심 옵션

Python 사용자는 `snake_case` 필드, TypeScript 사용자는 `camelCase` 필드를 쓴다. 이하에서 **PY / TS** 로 병기한다. 확인 근거: `claude-agent-sdk-python/src/claude_agent_sdk/types.py`의 `ClaudeAgentOptions` 데이터클래스.

### 2.1 시그니처
- Python: `query(*, prompt: str | AsyncIterable[...], options: ClaudeAgentOptions | None = None) -> AsyncIterator[Message]`
- TypeScript: `query({ prompt, options }): AsyncIterable<SDKMessage>` (실제 시그니처는 **확인 필요** — `docs.claude.com/en/api/agent-sdk/typescript`에서 확정)

### 2.2 공통 옵션 표 (확인된 것만)

| 의미 | Python (`ClaudeAgentOptions`) | TypeScript (관용) |
|---|---|---|
| 모델 | `model: str \| None` | `model?: string` |
| 폴백 모델 | `fallback_model: str \| None` | `fallbackModel?: string` |
| 시스템 프롬프트 | `system_prompt: str \| SystemPromptPreset \| SystemPromptFile \| None` | `systemPrompt?: string \| { type: 'preset', preset: 'claude_code', append?: string } \| { type: 'file', path: string }` |
| 최대 턴 수 | `max_turns: int \| None` | `maxTurns?: number` |
| 허용 툴 allowlist | `allowed_tools: list[str]` | `allowedTools?: string[]` |
| 금지 툴 blocklist | `disallowed_tools: list[str]` | `disallowedTools?: string[]` |
| 퍼미션 모드 | `permission_mode: PermissionMode \| None` | `permissionMode?: ...` |
| MCP 서버 | `mcp_servers: dict[str, McpServerConfig] \| str \| Path` | `mcpServers?: { [name]: McpServerConfig }` |
| 설정 소스 | `setting_sources: list[SettingSource] \| None` | `settingSources?: SettingSource[]` |
| 작업 디렉터리 | `cwd: str \| Path \| None` | `cwd?: string` |
| 추가 디렉터리 | `add_dirs: list[str \| Path]` | `addDirs?: string[]` |
| 환경변수 | `env: dict[str, str]` | `env?: Record<string, string>` |
| 세션 재개 | `resume: str \| None` | `resume?: string` |
| 세션 ID 지정 | `session_id: str \| None` | `sessionId?: string` |
| fork (재개 후 새 세션) | `fork_session: bool = False` | `forkSession?: boolean` |
| 대화 이어가기 | `continue_conversation: bool = False` | `continueConversation?: boolean` |
| CLI 경로 | `cli_path: str \| Path \| None` | `cliPath?: string` |
| 추가 CLI flag | `extra_args: dict[str, str \| None]` | `extraArgs?: Record<string, string \| null>` |
| stderr 콜백 | `stderr: Callable[[str], None] \| None` | `stderr?: (line: string) => void` |
| Hook 매처 | `hooks: dict[HookEvent, list[HookMatcher]] \| None` | `hooks?: ...` |
| 툴 권한 콜백 | `can_use_tool: CanUseTool \| None` | `canUseTool?: ...` |
| 서브에이전트 정의 | `agents: dict[str, AgentDefinition] \| None` | `agents?: ...` |
| 스킬 필터 | `skills: list[str] \| "all" \| None` | `skills?: string[] \| "all"` |
| Thinking | `thinking: ThinkingConfig \| None` / `effort` | `thinking?: ...` / `effort?: ...` |
| 부분 메시지 스트리밍 | `include_partial_messages: bool` | `includePartialMessages?: boolean` |
| 구조화 출력 | `output_format: dict \| None` | `outputFormat?: ...` |
| 최대 비용 | `max_budget_usd: float \| None` | `maxBudgetUsd?: number` |
| 파일 체크포인트 | `enable_file_checkpointing: bool` | `enableFileCheckpointing?: boolean` |
| 태스크 토큰 예산 | `task_budget: TaskBudget \| None` | `taskBudget?: { total: number }` |
| Beta 헤더 | `betas: list[SdkBeta]` (예: `"context-1m-2025-08-07"`) | `betas?: string[]` |

> **`appendSystemPrompt` 주의**: 원문 Claude Code SDK에는 최상위 `appendSystemPrompt` 가 있었으나, **Agent SDK의 Python 구현에서는** `system_prompt=SystemPromptPreset(type="preset", preset="claude_code", append="...추가 문구...")` 로 **preset 안의 `append`** 로 통합되었다. TypeScript 최상위 별칭 존재 여부는 **확인 필요**.

### 2.3 반환값 — `SDKMessage` 타입군
Python 기준 (types.py 확인), TS는 같은 구조의 discriminated union.

```text
Message = UserMessage | AssistantMessage | SystemMessage | ResultMessage | StreamEvent | RateLimitEvent
```

- **`SystemMessage`** — 세션 이벤트. `subtype` 필드로 분기 (`init`, `compact_started`, `compact_completed`, `permission_request` 등). `data: dict[str, Any]`에 원본 페이로드.
- **`AssistantMessage`** — 어시스턴트 턴. `content: list[ContentBlock]` 에 `TextBlock | ToolUseBlock | ThinkingBlock` 이 들어간다.
- **`UserMessage`** — 사용자 턴 + 툴 결과. 툴이 끝나면 CLI가 `ToolResultBlock`을 `UserMessage.content`로 되돌려 준다.
- **`ResultMessage`** — 턴(= 한 query() 호출) 종료 신호. 확인된 필드:
  - `subtype: str`, `duration_ms: int`, `duration_api_ms: int`
  - `is_error: bool`, `num_turns: int`, `session_id: str`
  - `stop_reason: str | None`, `total_cost_usd: float | None`
  - `usage: dict | None`, `result: str | None`, `structured_output: Any`
  - `model_usage: dict | None`, `permission_denials: list | None`, `errors: list[str] | None`
- **`StreamEvent`** — `include_partial_messages=True`일 때 원본 Anthropic API 스트림 이벤트가 그대로 흘러온다.
- **`RateLimitEvent`** — 5시간/7일/Opus 한도 상태 전이 시 emit. `rate_limit_info.status`가 `allowed_warning` / `rejected`로 바뀌는 순간을 잡을 수 있다.

### 2.4 정석 루프 (Python)
```python
from claude_agent_sdk import (
    query, ClaudeAgentOptions,
    AssistantMessage, UserMessage, SystemMessage, ResultMessage,
    TextBlock, ToolUseBlock, ToolResultBlock,
)

async def run(prompt: str):
    opts = ClaudeAgentOptions(
        model="claude-sonnet-4-5",                 # 모델 alias/ID는 확인 필요
        system_prompt="You are an assistant.",
        max_turns=6,
        allowed_tools=["Read", "Grep", "Bash"],
        permission_mode="acceptEdits",
        setting_sources=["project"],
        cwd="/abs/path/to/project",
    )
    async for msg in query(prompt=prompt, options=opts):
        if isinstance(msg, SystemMessage):
            if msg.subtype == "init":
                print("session:", msg.data.get("session_id"))
        elif isinstance(msg, AssistantMessage):
            for block in msg.content:
                if isinstance(block, TextBlock):
                    print(block.text, end="")
                elif isinstance(block, ToolUseBlock):
                    print(f"\n[tool:{block.name}]", block.input)
        elif isinstance(msg, UserMessage):
            for block in msg.content:
                if isinstance(block, ToolResultBlock):
                    pass  # 툴 결과는 assistant가 이어서 해석
        elif isinstance(msg, ResultMessage):
            print(f"\n[done] turns={msg.num_turns} "
                  f"cost=${msg.total_cost_usd} error={msg.is_error}")
```

참조: <https://docs.claude.com/en/api/agent-sdk/python>, <https://docs.claude.com/en/api/agent-sdk/typescript>

---

## 3. `settingSources` — CLAUDE.md/AGENTS.md·settings.json 자동 로드

### 3.1 값
`setting_sources` / `settingSources`의 타입은 `list[SettingSource]` 이며, `SettingSource = Literal["user", "project", "local"]` (types.py 확인).

- `"user"` — `~/.claude/settings.json`, `~/.claude/CLAUDE.md`, `~/.claude/agents/*`, `~/.claude/skills/*` 등 사용자 전역 설정
- `"project"` — 프로젝트 루트(`cwd`)의 `.claude/settings.json`, `.claude/CLAUDE.md`, `.claude/agents/*`, `.claude/skills/*`, 그리고 루트의 `CLAUDE.md`/`AGENTS.md`
- `"local"` — `.claude/settings.local.json` 등 gitignore 대상 (정확한 파일 경로 규약은 **확인 필요**)

### 3.2 기본값과 의미
- **기본값은 `None`** (types.py: `setting_sources: list[SettingSource] | None = None`).
- `None` 상태의 동작: "SDK의 Claude Code 관련 설정을 자동 주입하지 않음"이 기본 동작이다. 즉 `CLAUDE.md`/`AGENTS.md`가 **자동으로 system prompt에 들어가지 않는다**.
- **주의** — 이것이 Agent SDK에서 가장 자주 당하는 함정이다. nanoclaw 같은 구식 0.2.x 하네스에서 넘어온 코드는 "CLAUDE.md가 늘 로드된다"는 가정을 갖기 쉽다.
- 명시적으로 `setting_sources=["project"]`를 주면 프로젝트 CLAUDE.md, `.claude/settings.json`의 `permissions`, 프로젝트 MCP 설정 등이 로드된다.
- `setting_sources=["user", "project"]` 가 "Claude Code CLI와 같은 설정 우선순위"에 가장 가깝다. 단 **merge 순서/충돌 해소 규칙**은 **확인 필요**.

### 3.3 skills와의 상호작용
types.py 주석 원문(확인됨):
> "bundled skills and installed-plugin skills are discovered regardless of `setting_sources`; the `skills` allowlist is the single mechanism that hides them from the model's listing."

즉 스킬 가용 여부는 `setting_sources`가 아니라 `skills` 옵션(`["name1","name2"]` 또는 `"all"`)으로 제어한다. `setting_sources`는 **프롬프트/규칙/에이전트 정의 로딩**을 제어한다.

참조: <https://docs.claude.com/en/api/agent-sdk/settings> (정확한 URL은 확인 필요)

---

## 4. Session Resume

### 4.1 옵션 삼각관계: `resume` vs `continue_conversation` vs `fork_session`

| 필드 (Python) | 의미 | TS 대응 |
|---|---|---|
| `resume: str \| None` | **특정 session_id**를 이어서 시작. CLI가 해당 JSONL을 로드해 history를 시스템 프롬프트에 prepend. | `resume?: string` |
| `session_id: str \| None` | 새 세션을 특정 UUID로 시작 (재개가 아님). | `sessionId?: string` |
| `continue_conversation: bool = False` | "가장 최근" 세션을 이어간다. CLI가 `~/.claude/projects/<slug>/` 에서 마지막 세션을 찾는다. | `continueConversation?: boolean` |
| `fork_session: bool = False` | `resume`과 함께 쓰이면 "재개하되 새 session_id로 포크". 원본 JSONL은 건드리지 않는다. | `forkSession?: boolean` |

### 4.2 세션 JSONL 파일 위치
관행 경로 (확인됨):
```
~/.claude/projects/-<slugified-cwd>/<session-id>.jsonl
```
- `<slugified-cwd>`: `cwd`의 절대경로에서 `/` → `-` 치환한 형태 (첫 `-` 포함). 예: `/home/nini/myapp` → `-home-nini-myapp`. 슬러그 정확 규약은 **확인 필요** (Windows 드라이브 처리 등).
- JSONL 각 라인이 SDK message 하나에 대응. `parent_tool_use_id` 등 서브에이전트 브랜치는 별도 파일 혹은 동일 파일 내 구분 — **확인 필요**.

### 4.3 `/compact` 이후의 session_id 변화
실전에서 가장 중요한 포인트:

1. `/compact` 또는 자동 compact가 트리거되면 CLI가 `SystemMessage(subtype="compact_started")`를 emit (이름은 **확인 필요**, types.py는 `subtype: str`만 강제).
2. Compact 완료 후 **새 세션이 시작**될 수 있고, 이때 `SystemMessage(subtype="init")` 이 다시 나오며 `data["session_id"]`가 **바뀐다**.
3. Orchestrator(호출자)는 **매 `init` 이벤트마다 `session_id`를 기록**해 두어야 한다. 다음 `resume` 호출에서 **구버전 ID를 쓰면 compact 이전 상태**로 되돌아간다.
4. Python SDK의 `ResultMessage.session_id`도 현재 활성 세션 ID를 반영한다 — 턴 종료 시점에 갱신된 ID를 여기서도 확인 가능.

```python
current_session_id: str | None = None
async for msg in query(prompt=p, options=opts):
    if isinstance(msg, SystemMessage) and msg.subtype == "init":
        current_session_id = msg.data.get("session_id") or current_session_id
    elif isinstance(msg, ResultMessage):
        current_session_id = msg.session_id   # 최우선: ResultMessage의 ID
# 다음 호출
opts.resume = current_session_id
```

참조: <https://docs.claude.com/en/api/agent-sdk/sessions> (URL 확인 필요)

---

## 5. Tool Permission 흐름

### 5.1 `permission_mode` 값
types.py 확인:
```python
PermissionMode = Literal[
    "default", "acceptEdits", "plan", "bypassPermissions", "dontAsk", "auto"
]
```
- `"default"` — 사용자에게 물어봄(대화형 CLI와 동일한 거동). SDK에서 `can_use_tool` 콜백을 등록하지 않으면 자동 거부로 빠질 수 있다 — **확인 필요**.
- `"acceptEdits"` — `Edit`/`Write` 계열만 자동 승인, `Bash` 등은 여전히 물어봄.
- `"bypassPermissions"` — 모든 툴 자동 승인. **서버/봇 자동화에서만** 사용. 사용자 머신에서는 치명적.
- `"plan"` — plan 모드(읽기 전용으로 계획만 작성)
- `"dontAsk"`, `"auto"` — 존재는 types.py에서 확인되나 정확한 의미는 **확인 필요** (`docs.claude.com/en/api/agent-sdk/permissions`)

### 5.2 allowlist/blocklist (READMEs 인용)
> "`allowed_tools` is a permission allowlist: listed tools are auto-approved, and unlisted tools fall through to `permission_mode` and `can_use_tool` for a decision. It does not remove tools from Claude's toolset. To block specific tools, use `disallowed_tools`."

요점:
- `allowed_tools`에 넣었다 해서 툴이 "활성화"되는 게 아니다. 기본으로 모든 Claude Code 툴이 이미 노출되어 있고, `allowed_tools`는 **승인 프롬프트를 건너뛸 툴**의 화이트리스트다.
- 툴을 완전히 차단하려면 `disallowed_tools`에 넣는다.
- MCP 툴 이름 포맷: `mcp__<server-name>__<tool-name>` (README `allowed_tools=["mcp__tools__greet"]` 확인).

### 5.3 `can_use_tool` 콜백
```python
from claude_agent_sdk import (
    ClaudeAgentOptions, ClaudeSDKClient,
    ToolPermissionContext, PermissionResultAllow, PermissionResultDeny,
)

async def gate(tool_name: str, tool_input: dict, ctx: ToolPermissionContext):
    if tool_name == "Bash" and "rm -rf" in tool_input.get("command", ""):
        return PermissionResultDeny(message="destructive rm blocked")
    return PermissionResultAllow()

opts = ClaudeAgentOptions(can_use_tool=gate)
async with ClaudeSDKClient(options=opts) as client:
    await client.query("...")
    async for _ in client.receive_response():
        pass
```
- `can_use_tool`은 `ClaudeSDKClient`(= bidirectional client)에서 사용. `query()` 헬퍼에서도 지원되는지는 **확인 필요** — 관행상 stateful client만.
- `PermissionResultAllow` 은 `updated_input`을 넣어 **툴 입력을 수정해 통과**시킬 수 있다.

### 5.4 `--dangerously-skip-permissions` (CLI 한정)
- Claude Code **CLI 플래그**. SDK 옵션이 아니다.
- SDK에서 동일 효과를 원하면 `permission_mode="bypassPermissions"`를 쓴다.
- 혹시 강제로 CLI flag를 꽂고 싶다면 `extra_args={"dangerously-skip-permissions": None}` (None은 flag-only인자 의미; 관행상) — **확인 필요**.

참조: <https://docs.claude.com/en/api/agent-sdk/permissions>

---

## 6. MCP 서버 연결

### 6.1 stdio 서버 (외부 프로세스)
```python
options = ClaudeAgentOptions(
    mcp_servers={
        "calculator": {
            "type": "stdio",
            "command": "python",
            "args": ["-m", "calculator_server"],
            "env": {"LOG_LEVEL": "info"},
        }
    }
)
```
필드: `type: "stdio"`, `command: str`, `args: list[str]`, `env: dict` (README 예시에서 확인).

### 6.2 In-process SDK MCP 서버 (Python 전용 기능)
Claude Code CLI가 별도 subprocess를 띄우지 않고, 같은 Python 프로세스에서 MCP 서버를 구동한다.
```python
from claude_agent_sdk import tool, create_sdk_mcp_server, ClaudeAgentOptions, ClaudeSDKClient

@tool("greet", "Greet a user", {"name": str})
async def greet_user(args):
    return {"content": [{"type": "text", "text": f"Hello, {args['name']}!"}]}

server = create_sdk_mcp_server(name="my-tools", version="1.0.0", tools=[greet_user])

options = ClaudeAgentOptions(
    mcp_servers={"tools": server},
    allowed_tools=["mcp__tools__greet"],
)
```
- `mcp_servers`에 in-process 서버 객체와 외부 stdio 서버 설정을 **섞어서** 넣을 수 있다.
- TypeScript에도 대응 API가 있는지는 **확인 필요** — README에 명시가 없었다.

### 6.3 SSE/HTTP MCP 서버
- 표준 MCP 스펙상 SSE/HTTP 전송은 존재한다.
- Agent SDK `mcp_servers` dict가 `{"type": "sse", "url": "..."}` 또는 `{"type": "http", "url": "..."}`를 받는지는 **확인 필요**. 최신 CLI가 `streamable_http`를 지원하므로 SDK도 통과시킬 가능성이 높지만 본 문서에서는 단정하지 않는다.

### 6.4 MCP 런타임 제어 (Control Protocol)
types.py에 다음 control request가 있다:
- `SDKControlMcpReconnectRequest` — 끊긴 서버 재연결
- `SDKControlMcpToggleRequest` — `enabled` 플래그로 런타임 on/off
- `SDKControlMcpMessageRequest` — 임의 MCP 메시지 주입

`ClaudeSDKClient`에 대응 메서드가 있는지(예: `client.reconnect_mcp(name)`)는 **확인 필요**.

참조: <https://docs.claude.com/en/api/agent-sdk/mcp>

---

## 7. 이벤트 처리 상세

### 7.1 `SystemMessage.subtype` 전형적 값
types.py는 `subtype: str`로 자유형이지만, 관찰되는 subtype 종류 (일부는 **확인 필요**):
- `"init"` — 세션 시작. `data["session_id"]`, `data["cwd"]`, `data["tools"]` 등 초기 정보
- `"compact_started"` / `"compact_completed"` — 자동/수동 compact 이벤트
- `"permission_request"` — 사용자 허용 필요 (CLI가 묻는 순간)
- `"task_notification"` — `TaskNotificationMessage` 서브클래스로 내려옴 (types.py 확인)
- `"mcp_status"` — MCP 연결 상태 변화
- 기타 SDK 버전에 따라 늘어날 수 있으므로 **`match msg.subtype: case _: pass`** 로 forward-compat 처리 권장

### 7.2 `AssistantMessage.content` 블록 종류
- `TextBlock(text: str)` — 자연어 출력
- `ToolUseBlock(id: str, name: str, input: dict)` — 툴 호출
- `ThinkingBlock(thinking: str, signature: str)` — extended thinking (thinking이 켜진 경우)
- 기타 블록은 **확인 필요** (e.g. `RedactedThinkingBlock`)

### 7.3 `UserMessage.content`의 `ToolResultBlock`
- 툴 실행 결과는 **UserMessage**로 돌아온다(Anthropic API 규약).
- `ToolResultBlock`은 `tool_use_id`, `content`(텍스트 or 블록 리스트), `is_error` 필드를 갖는다. 상세는 Anthropic API 문서 동일.

### 7.4 `ResultMessage` 활용 패턴
턴 종료 후 로깅·메트릭:
```python
elif isinstance(msg, ResultMessage):
    telemetry.emit({
        "session": msg.session_id,
        "turns": msg.num_turns,
        "cost_usd": msg.total_cost_usd,
        "duration_ms": msg.duration_ms,
        "api_ms": msg.duration_api_ms,
        "is_error": msg.is_error,
        "stop_reason": msg.stop_reason,
        "denials": msg.permission_denials or [],
    })
```

### 7.5 `StreamEvent` (partial messages)
`include_partial_messages=True` 설정 시 원본 Anthropic API 스트림 이벤트가 `StreamEvent`로 흘러온다 (`event: dict`). 토큰 단위 UI 스트리밍이 필요할 때만 사용. 기본 off.

### 7.6 `RateLimitEvent`
`rate_limit_info.status`가 `"allowed_warning"`이 되면 UI 경고, `"rejected"`면 호출을 멈추고 `resets_at`까지 대기. 5-hour/7-day(Opus/Sonnet 구분) 네 가지 윈도우가 있다(types.py 확인).

참조: <https://docs.claude.com/en/api/agent-sdk/events> (URL 확인 필요)

---

## 8. 에러·재시도

### 8.1 예외 클래스 (Python SDK 확인)
```python
from claude_agent_sdk import (
    ClaudeSDKError,      # 베이스
    CLINotFoundError,    # Claude Code CLI 없음
    CLIConnectionError,  # CLI 연결 문제
    ProcessError,        # CLI 프로세스 실패(exit_code 포함)
    CLIJSONDecodeError,  # JSON 파싱 실패
)
```

### 8.2 `is_error: true` 처리
`ResultMessage.is_error = True`는 **턴 자체가 실패**한 신호(예: max_turns 초과, 툴 연쇄 실패, 모델 에러). 재시도 여부는 `stop_reason`과 `errors`로 판단.

```python
async def run_with_retry(prompt, opts, max_attempts=3):
    for attempt in range(1, max_attempts + 1):
        try:
            last: ResultMessage | None = None
            async for msg in query(prompt=prompt, options=opts):
                if isinstance(msg, ResultMessage):
                    last = msg
            if last and not last.is_error:
                return last
        except (CLIConnectionError, ProcessError) as e:
            if attempt == max_attempts:
                raise
            await anyio.sleep(2 ** attempt)
    raise RuntimeError("all attempts errored")
```

### 8.3 네트워크/rate limit 백오프
`RateLimitEvent`에서 `resets_at`(unix ts)을 받으면 그 시각까지 sleep 후 재개. `status == "rejected"`에서 즉시 재시도하면 계속 반려된다.

참조: <https://docs.claude.com/en/api/agent-sdk/errors> (URL 확인 필요)

---

## 9. 아키텍처 B/A 구현 의사코드 (Python)

> 시나리오: **B**(orchestrator) 프로세스가 **A1**(에이전트 1 — 오늘자 일일 태스크 실행)을 Agent SDK로 호출한다. 통신은 **파일 기반**이다(`shared/tasks/a1-today.md` 읽기, `shared/output/a1-<date>.md` 쓰기). 세션 ID는 JSON으로 따로 기록한다. `<internal>...</internal>` 태그로 감싼 구간은 UI로 흘리지 않는다.

```python
# b_orchestrator.py
# ---------------------------------------------------------------------------
# 역할
# - 매일 A1 호출을 스케줄
# - A1 결과(stdout/assistant 텍스트)를 shared/output에 누적
# - session_id를 B쪽 state.json에 보관해 다음 호출에서 resume
# - <internal>...</internal> 블록은 사용자 로그에서 제거(모델 내부 사고 표시용 태그)
# ---------------------------------------------------------------------------

from __future__ import annotations

import anyio
import json
import re
from datetime import date
from pathlib import Path
from typing import Callable

from claude_agent_sdk import (
    query,
    ClaudeAgentOptions,
    AssistantMessage, UserMessage, SystemMessage, ResultMessage,
    TextBlock, ToolUseBlock, ToolResultBlock,
    CLIConnectionError, ProcessError,
)

ROOT = Path("/abs/path/to/project")
TASKS_DIR = ROOT / "shared" / "tasks"
OUT_DIR = ROOT / "shared" / "output"
STATE_FILE = ROOT / "shared" / "state" / "b_state.json"

INTERNAL_RE = re.compile(r"<internal>.*?</internal>", re.DOTALL)


def strip_internal(text: str) -> str:
    """모델이 자체 사고를 <internal>...</internal>로 감쌌을 때 UI 노출에서 제거."""
    return INTERNAL_RE.sub("", text).strip()


def load_state() -> dict:
    if STATE_FILE.exists():
        return json.loads(STATE_FILE.read_text())
    return {}


def save_state(state: dict) -> None:
    STATE_FILE.parent.mkdir(parents=True, exist_ok=True)
    tmp = STATE_FILE.with_suffix(".json.tmp")
    tmp.write_text(json.dumps(state, indent=2, ensure_ascii=False))
    tmp.replace(STATE_FILE)   # atomic


def build_options(resume_id: str | None, cwd: Path) -> ClaudeAgentOptions:
    return ClaudeAgentOptions(
        model="claude-sonnet-4-5",                  # alias는 확인 필요
        system_prompt=(
            "You are A1, a daily-task execution agent. "
            "Read shared/tasks/a1-today.md. Execute. "
            "Write a concise report to shared/output/a1-<date>.md. "
            "Wrap private reasoning in <internal>...</internal>."
        ),
        max_turns=20,
        allowed_tools=["Read", "Write", "Edit", "Grep", "Glob", "Bash"],
        disallowed_tools=["WebFetch"],              # 자동화 경로라 외부 fetch 금지
        permission_mode="acceptEdits",              # 파일 편집만 자동 승인
        setting_sources=["project"],                # 프로젝트 CLAUDE.md만 로드
        cwd=str(cwd),
        resume=resume_id,                           # 이전 session 이어가기
        fork_session=False,                         # 같은 세션 연속
        stderr=lambda line: print(f"[cli] {line.rstrip()}"),
    )


async def stream_assistant(
    prompt: str,
    opts: ClaudeAgentOptions,
    on_text: Callable[[str], None],
) -> tuple[str | None, ResultMessage | None]:
    """
    한 턴 실행. 반환: (최신 session_id, ResultMessage).
    스트리밍 콜백 on_text(chunk) 에서 <internal> 제거 후 호출한다.
    """
    session_id: str | None = None
    last_result: ResultMessage | None = None
    buffer = ""

    async for msg in query(prompt=prompt, options=opts):
        if isinstance(msg, SystemMessage):
            if msg.subtype == "init":
                session_id = msg.data.get("session_id") or session_id
            elif msg.subtype == "compact_completed":
                # compact 후 새 session_id가 부여될 수 있음 — 다음 init에서 갱신됨
                pass
        elif isinstance(msg, AssistantMessage):
            for block in msg.content:
                if isinstance(block, TextBlock):
                    buffer += block.text
                    # 완결된 <internal>이 존재하면 잘라내고 앞부분만 flush
                    flushable = strip_internal(buffer)
                    if flushable and flushable != buffer:
                        on_text(flushable)
                        buffer = ""
                    elif "<internal>" not in buffer:
                        on_text(buffer)
                        buffer = ""
                elif isinstance(block, ToolUseBlock):
                    # 툴 호출은 UI에 요약만
                    on_text(f"\n[tool:{block.name}]\n")
        elif isinstance(msg, UserMessage):
            for block in msg.content:
                if isinstance(block, ToolResultBlock) and block.is_error:
                    on_text(f"\n[tool-error] {block.content}\n")
        elif isinstance(msg, ResultMessage):
            last_result = msg
            session_id = msg.session_id or session_id
            if buffer.strip():
                on_text(strip_internal(buffer))
                buffer = ""

    return session_id, last_result


async def run_a1_once() -> None:
    today = date.today().isoformat()
    task_file = TASKS_DIR / "a1-today.md"
    out_file = OUT_DIR / f"a1-{today}.md"
    out_file.parent.mkdir(parents=True, exist_ok=True)

    if not task_file.exists():
        print(f"[B] no task file at {task_file}, skip")
        return

    prompt = (
        f"Today is {today}. Read the task spec at {task_file.relative_to(ROOT)}. "
        f"Execute. Write your final report to {out_file.relative_to(ROOT)}. "
        f"Keep internal reasoning in <internal>...</internal>."
    )

    state = load_state()
    resume_id = state.get("a1_session_id")

    opts = build_options(resume_id=resume_id, cwd=ROOT)

    def ui_sink(chunk: str) -> None:
        # 실제로는 로그/채팅/웹훅 등. 여기서는 stdout.
        print(chunk, end="", flush=True)

    for attempt in range(1, 4):
        try:
            new_session_id, result = await stream_assistant(prompt, opts, ui_sink)
            if new_session_id:
                state["a1_session_id"] = new_session_id
                state[f"a1_last_run_{today}"] = {
                    "session": new_session_id,
                    "turns": result.num_turns if result else None,
                    "cost_usd": result.total_cost_usd if result else None,
                    "is_error": result.is_error if result else True,
                }
                save_state(state)
            if result and not result.is_error:
                return
            # is_error=True면 재시도
        except (CLIConnectionError, ProcessError) as e:
            print(f"\n[B] attempt {attempt} failed: {e!r}")
            await anyio.sleep(2 ** attempt)
    print("[B] a1 exhausted retries")


if __name__ == "__main__":
    anyio.run(run_a1_once)
```

핵심 포인트:
1. **session_id 기록 지점이 두 곳**: `SystemMessage(subtype="init").data["session_id"]`와 `ResultMessage.session_id`. 후자가 더 신뢰 가능(턴 종료 후 최종 ID).
2. `<internal>` 스트라이핑은 **완결된 태그**에서만 수행. 여는 태그만 버퍼에 있으면 아직 flush하지 말 것.
3. `resume`이 `None`이면 CLI가 새 세션을 만든다. 다음 호출부터 ID가 이어진다.
4. `setting_sources=["project"]`를 빠뜨리면 프로젝트의 `CLAUDE.md`가 반영되지 않아 A1의 "역할 파일"이 조용히 무시된다.
5. `enable_file_checkpointing=True`를 주면 나중에 `ClaudeSDKClient.rewind_files(user_message_id)` 로 파일 상태를 되감을 수 있다(types.py 확인). 단 `query()` 헬퍼에서도 유효한지는 **확인 필요**.

---

## 10. 알려진 함정

### 10.1 Hanging stdin (B가 끝나지 않음)
- `ClaudeSDKClient`를 `async with` 없이 열었다가 닫지 않으면 내부 subprocess의 stdin이 닫히지 않아 CLI가 영원히 대기한다.
- 항상 `async with ClaudeSDKClient(options=opts) as client:` 또는 `try/finally: await client.close()` 패턴으로 보장.
- `query()` 헬퍼도 async generator이므로, **끝까지 소비하지 않고 break**하면 백그라운드 subprocess가 남는다. `async for ... else: pass` 로 끝까지 돌리거나, 생성자를 `aclose()` 해야 한다.

### 10.2 MCP 서버 프로세스 leak
- 외부 stdio MCP 서버는 CLI subprocess의 자식이 된다. SDK가 CLI를 죽이면 같이 죽지만, **SIGKILL 경로**(예: 컨테이너 OOM)에서는 고아 프로세스가 남을 수 있다.
- 회피: OS 레벨 `prctl(PR_SET_PDEATHSIG)` 래퍼, systemd `Delegate=yes`, 혹은 명시적 `SDKControlMcpToggleRequest(enabled=False)` 로 우아한 종료.
- in-process SDK MCP 서버는 Python 프로세스와 수명이 같아 이 문제가 없다.

### 10.3 `setting_sources` 누락 → CLAUDE.md 미주입
- **기본값 `None` = "자동 주입 안 함"**. 이것이 Claude Code 대화형 CLI와 가장 큰 행동 차이다.
- 증상: 프로젝트에 `CLAUDE.md`를 두었는데 모델이 그 규약을 모른다. 하네스의 system prompt만 반영됨.
- 해결: `setting_sources=["project"]` 또는 `["user", "project"]`. 또는 `system_prompt=SystemPromptPreset(type="preset", preset="claude_code", append=...)`로 Claude Code 프리셋을 명시적으로 불러와 그 안에서 CLAUDE.md 동적 섹션이 로드되도록 함(정확한 상호작용은 **확인 필요**).

### 10.4 `continue_conversation=True`가 세션 JSONL을 덮어쓴다
- `continue_conversation=True`는 "가장 최근 세션을 이어가기"이다. 같은 `cwd`에서 병렬 호출 두 개가 동시에 `continue_conversation=True`를 주면, **둘 다 동일 JSONL에 append**하려다 **race**가 난다(정확한 잠금 정책은 **확인 필요**).
- 권장: **명시적 `resume=<id>`**만 쓰고 `continue_conversation`은 쓰지 말 것. Orchestrator가 session_id를 직접 관리.
- 정말 분기하고 싶으면 `resume=<id>` + `fork_session=True`.

### 10.5 `extra_args`로 주입된 flag가 버전별로 의미가 바뀐다
- SDK가 지원하는 공식 필드가 아니라 CLI를 거쳐 통과되는 flag이므로, CLI 업그레이드 시 silently 깨질 수 있다. `extra_args`는 임시 우회용으로만.

### 10.6 `model` 필드에 alias를 넣었을 때 fallback
- `model="sonnet"` 같은 alias 지원 여부는 SDK 버전에 따라 다르다. 확실히 하려면 full model ID(`claude-sonnet-4-5-20250929` 형식 등)를 쓰고, 안전망으로 `fallback_model`을 지정.

### 10.7 `allowed_tools`가 툴을 "제한"한다고 착각
- README 원문대로 allowlist는 "승인 스킵 리스트"다. 실제 **차단은 `disallowed_tools`**. 이 둘을 헷갈리면 `Bash`를 막을 의도로 `allowed_tools=["Read"]`만 넣었는데도 Bash가 실행되고(권한 프롬프트 뜨지만), `permission_mode="bypassPermissions"` 상태에서는 그대로 통과해버린다.

### 10.8 Node/Python 버전 미스매치
- Python SDK: **Python 3.10+** (README 확인). 3.9는 NotRequired 동작 차이로 지원 안 됨.
- TS SDK: **Node 18+** (README 배지 확인). 16 이하에서 `AsyncIterable` / global `fetch` 이슈.

### 10.9 `debug_stderr` deprecated
types.py 주석 확인: `debug_stderr`는 deprecated. 신규 코드는 `stderr: Callable[[str], None]` 콜백 사용.

### 10.10 nanoclaw 같은 구버전(0.2.x) 가정 이식
- 로컬 study 06번 문서 기준 nanoclaw는 `@anthropic-ai/claude-agent-sdk` **0.2.29**를 쓴다.
- 0.2.x → 1.x / 최신 Python 사이에 바뀐 것으로 알려진 항목(모두 **확인 필요**):
  - `ClaudeCodeOptions` → `ClaudeAgentOptions` 네이밍
  - 시스템 프롬프트 통합 (최상위 `appendSystemPrompt` → `systemPrompt` preset의 `append`)
  - `setting_sources` 기본값이 "auto"에서 `None`(명시 필요)로 바뀜
  - 프로그래밍적 서브에이전트 / session forking 신규 추가
- 이식 시 CHANGELOG.md(둘 다 0.1.0 섹션)를 읽고 옵션 매핑 테이블 먼저 작성 권장.

참조: <https://docs.claude.com/en/api/agent-sdk/migration-guide> (URL 확인 필요), <https://docs.claude.com/en/api/agent-sdk/overview>

---

## 11. Verify 체크리스트 (live docs로 확인할 항목)

> 본 문서에서 단정하지 않고 "확인 필요"로 표시한 항목을 한 번에 모았다. 최신 공식 문서(<https://docs.claude.com/en/api/agent-sdk/overview>)와 GitHub 리포(`anthropics/claude-agent-sdk-python`, `anthropics/claude-agent-sdk-typescript`)에서 크로스체크하라.

### 11.1 옵션/필드
- [ ] TypeScript SDK의 `systemPrompt` 최상위에 `appendSystemPrompt` 별칭이 존재하는지
- [ ] `setting_sources=["user","project"]`일 때 user vs project의 **merge 우선순위**
- [ ] `setting_sources="local"`이 정확히 어느 파일(`.claude/settings.local.json`?)을 로드하는지
- [ ] `permission_mode`의 `"dontAsk"`, `"auto"` 정확한 의미
- [ ] `can_use_tool`이 `query()` 헬퍼에서도 유효한지 (아니면 `ClaudeSDKClient` 전용인지)
- [ ] `mcp_servers`가 SSE (`{type:"sse", url}`) / HTTP (`{type:"http", url}` 또는 `streamable_http`) 를 받는지
- [ ] TypeScript에 `create_sdk_mcp_server` 대응 API(in-process MCP)가 있는지
- [ ] `enable_file_checkpointing=True`가 stateless `query()`에서도 의미가 있는지 (`rewind_files`는 `ClaudeSDKClient`에만 있을 가능성)
- [ ] `extra_args`에서 flag-only 플래그의 값 규약 (None/빈 문자열/`True`?)

### 11.2 세션/파일 규약
- [ ] `~/.claude/projects/-<slug>/` 슬러그 정확 규약 (Windows, 루트 드라이브, 유니코드 cwd)
- [ ] 세션 JSONL의 서브에이전트(사이드체인) 저장 방식 (동일 파일 내 구분자 vs 별도 파일)
- [ ] `/compact` 시 새로 발급되는 session_id가 있는 경우와 없는 경우의 구분 기준
- [ ] 같은 `cwd`에서 `continue_conversation=True` 병렬 호출 시 잠금 정책

### 11.3 이벤트/메시지
- [ ] `SystemMessage.subtype`의 공식 전체 목록 (`init`, `compact_*`, `permission_request`, `mcp_status`, `task_notification`, ...)
- [ ] `ContentBlock` 전체 종류 (`ThinkingBlock`, `RedactedThinkingBlock`, `ImageBlock` 등)
- [ ] `ToolResultBlock.content`가 str 전용인지 블록 리스트도 받는지
- [ ] `StreamEvent.event`의 스키마 (Anthropic API 스트림 이벤트 타입과 완전 동일?)

### 11.4 모델·인증
- [ ] 모델 alias 지원 목록(`"sonnet"`, `"opus"`, `"haiku"`, `"inherit"`)과 각 alias가 가리키는 실제 ID
- [ ] Bedrock/Vertex/Proxy 사용을 위한 환경변수명과 SDK 옵션 연결
- [ ] `betas=["context-1m-2025-08-07"]` 같은 beta 플래그의 전체 목록

### 11.5 릴리스 일관성
- [ ] Python SDK 최신 버전과 번들된 CLI 버전 (`_cli_version.py`)
- [ ] TypeScript SDK 최신 버전과 요구 Node 버전
- [ ] nanoclaw 등 0.2.x 하네스 이식용 공식 migration guide 업데이트 상태

### 11.6 문서 URL 재확인
다음 URL은 본 문서에서 인용했지만 **정확한 경로는 live 확인 필요**:
- <https://docs.claude.com/en/api/agent-sdk/overview> — 엔트리
- <https://docs.claude.com/en/api/agent-sdk/python>
- <https://docs.claude.com/en/api/agent-sdk/typescript>
- <https://docs.claude.com/en/api/agent-sdk/settings>
- <https://docs.claude.com/en/api/agent-sdk/sessions>
- <https://docs.claude.com/en/api/agent-sdk/permissions>
- <https://docs.claude.com/en/api/agent-sdk/mcp>
- <https://docs.claude.com/en/api/agent-sdk/events>
- <https://docs.claude.com/en/api/agent-sdk/errors>
- <https://docs.claude.com/en/api/agent-sdk/migration-guide>
- <https://docs.claude.com/en/docs/claude-code/sdk/migration-guide>
- <https://platform.claude.com/docs/en/agent-sdk/python> (README가 이 경로도 언급 — 표준 경로가 `docs.claude.com`인지 `platform.claude.com`인지 **확인 필요**)

### 11.7 교차 검증 근거 파일
- `/home/nini/.claude/downloads/study/06_harness_nanoclaw.md` — nanoclaw의 SDK 버전(0.2.29) 확인
- 본 문서 작성에 사용된 라이브 근거: `anthropics/claude-agent-sdk-python` 리포의 `README.md` 와 `src/claude_agent_sdk/types.py` (gh API 통해 확인) + `anthropics/claude-agent-sdk-typescript` 리포의 `README.md`

---

> 끝. 본 문서는 **타입 레벨 사실**(types.py에서 확인된 필드명·리터럴)은 단정하고, **행동 규약**(merge 순서·slug 규약·subtype 목록 등)은 보수적으로 "확인 필요"로 남겼다. 실운영 투입 전 11장 체크리스트를 한 번 훑어 live docs와 대조하기를 권장한다.
