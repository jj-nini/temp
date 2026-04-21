# 04c · OpenClaw `openclaw.json` 설정 대전 — 섹션별 의미·기본값·유즈케이스

> 대상: 한국어 파워유저 · 설정 키는 영어 원문
> 소스:
> - `openclaw/docs` → `docs/gateway/configuration.md`, `configuration-reference.md`, `configuration-examples.md`
> - `openclaw/docs` → `docs/concepts/session-pruning.md`
> - `openclaw/docs` → `docs/tools/acp-agents.md` (ACP 전용 블록 + `plugins.entries.acpx`)
> - `openclaw/docs` → `docs/reference/memory-config.md` (memorySearch / qmd.extraCollections)
> - `openclaw/docs` → `docs/help/environment.md` (env var 표)
> - 로컬 `/home/nini/.claude/downloads/study/01_openclaw_core.md`
>
> 규칙:
> - 명시되지 않은 값은 **"미명시"**라고 표기. docs에 근거가 없는 추측 금지.
> - 예제 JSON5는 docs에 등장하는 스니펫을 조합/발췌. **그대로 전부 붙여넣지 말고 필요한 섹션만 취사선택**할 것(OpenClaw는 strict validation이라 오탈자 1개면 부팅 실패).
> - OpenClaw는 **strict validation**: 모르는 키·잘못된 타입 → 게이트웨이 부팅 거부. 진단 커맨드(`openclaw doctor`, `logs`, `health`, `status`)만 동작.

---

## 0. 먼저 읽는 규칙 (절대 까먹지 말 것)

1. **파일 위치**: `~/.openclaw/openclaw.json` (JSON5, 주석 + trailing comma 허용). `OPENCLAW_CONFIG_PATH` 환경변수로 override.
2. **루트 허용 키만 루트에 쓴다**. 예외적으로 `$schema` (string) 만 편집기 스키마 메타용으로 허용.
3. **수정 전 `git commit`** — 01_openclaw_core.md §5 규칙. 스키마 위반이면 hot reload가 취소되고 이전 값 유지되지만, 잘못된 상태로 게이트웨이를 재시작하면 완전 다운.
4. **핫리로드 vs 재시작** — `gateway.reload.mode: "hybrid"` (기본) 이 대부분 자동 처리. 단 `gateway.*`, `discovery`, `canvasHost`, `plugins.*` 변경은 **재시작 필수**. 예외: `gateway.reload`, `gateway.remote` 는 재시작 안 걸림.
5. **Config 쓰는 도구 3가지**: 대화형 `openclaw configure`, 한 줄 `openclaw config set/get/unset`, 직접 편집 + watcher. RPC: `config.apply` / `config.patch` / `config.schema.lookup` (60초당 3회 제한).

---

## 1. 설정 트리 개요 (ASCII)

```
openclaw.json  (JSON5)
├── $schema                (선택, 편집기용)
├── identity.*             (전역 identity; per-agent는 agents.list[].identity)
├── env.*                  (inline env vars + shellEnv)
├── auth.*                 (profile 메타데이터; secrets는 auth-profiles.json)
├── secrets.*              (provider: env/file/exec)
├── logging.*              (level, file, consoleStyle, redact)
├── diagnostics.*          (otel, cacheTrace, flags)
├── update.*               (release channel, auto update)
│
├── agents.                ─── 메인 에이전트 설정 ──────────────
│   ├── defaults.*         (모든 에이전트 공통)
│   │   ├── workspace, repoRoot, skills
│   │   ├── model, imageModel, imageGenerationModel, videoGenerationModel,
│   │   │   musicGenerationModel, pdfModel, models{}, params, embeddedHarness
│   │   ├── imageMaxDimensionPx, userTimezone, timeFormat
│   │   ├── bootstrapMaxChars, bootstrapTotalMaxChars, bootstrapPromptTruncationWarning
│   │   ├── contextInjection (always|continuation-skip)
│   │   ├── startupContext.*, contextLimits.*
│   │   ├── contextPruning.* ─── cache-ttl pruning ──
│   │   ├── compaction.*, compaction.memoryFlush.*
│   │   ├── heartbeat.*, sandbox.*, subagents.*
│   │   ├── blockStreaming*, humanDelay, typingMode, typingIntervalSeconds
│   │   ├── thinkingDefault, verboseDefault, elevatedDefault
│   │   ├── cliBackends.*, systemPromptOverride
│   │   ├── memorySearch.*  (deep: reference/memory-config.md)
│   │   ├── timeoutSeconds, maxConcurrent, mediaMaxMb, contextTokens
│   │   ├── pdfMaxBytesMb, pdfMaxPages
│   │   └── skipBootstrap
│   └── list[].*           (per-agent override)
│       ├── id, default, name, workspace, agentDir
│       ├── model, params, skills, identity, groupChat.*
│       ├── thinkingDefault, reasoningDefault, fastModeDefault, embeddedHarness
│       ├── tools.{profile, allow, deny, elevated, loopDetection, exec, web, media, sessions, sessions_spawn, agentToAgent, experimental}
│       ├── sandbox.{mode, scope, workspaceAccess, docker.*, ssh.*, browser.*, prune.*}
│       ├── subagents.{allowAgents, requireAgentId, maxConcurrent, maxChildrenPerAgent,
│       │              maxSpawnDepth, archiveAfterMinutes, runTimeoutSeconds, model, thinking}
│       ├── contextLimits.*, skillsLimits.maxSkillsPromptChars
│       ├── heartbeat.* (override)
│       ├── runtime.{type:"acp", acp:{agent, backend, mode, cwd}}
│       └── memorySearch.qmd.extraCollections[]
│
├── acp.                   ─── ACP 외부 하네스 런타임 ─────────
│   ├── enabled, backend, defaultAgent, allowedAgents[]
│   ├── dispatch.enabled
│   ├── maxConcurrentSessions
│   ├── stream.{coalesceIdleMs, maxChunkChars, repeatSuppression,
│   │           deliveryMode, hiddenBoundarySeparator,
│   │           maxOutputChars, maxSessionUpdateChars, tagVisibility}
│   └── runtime.{ttlMinutes, installCommand}
│
├── session.               ─── 세션 스코프·리셋·유지관리 ──────
│   ├── scope, dmScope, identityLinks{}
│   ├── reset.{mode, atHour, idleMinutes}
│   ├── resetByType.{direct|group|thread}
│   ├── resetByChannel.{discord|...}
│   ├── resetTriggers[]
│   ├── store (path)
│   ├── parentForkMaxTokens
│   ├── threadBindings.{enabled, idleHours, maxAgeHours}
│   ├── mainKey, typingMode, typingIntervalSeconds
│   ├── agentToAgent.maxPingPongTurns
│   ├── sendPolicy.{rules[], default}
│   └── maintenance.{mode, pruneAfter, maxEntries, rotateBytes,
│                    resetArchiveRetention, maxDiskBytes, highWaterBytes, visibility}
│
├── messages.              (responsePrefix, ackReaction, queue, inbound, tts, statusReactions)
├── talk.*                 (Talk mode providers, voiceId)
├── tools.*                (전역; agents.list[].tools 가 더 좁게만 가능)
│
├── gateway.               ─── 서버·인증·네트워크 ────────────
│   ├── mode, port, bind, customBindHost
│   ├── auth.{mode, token, password, allowTailscale, rateLimit.*, trustedProxy.*}
│   ├── trustedProxies[], allowRealIpFallback
│   ├── tailscale.{mode, resetOnExit}
│   ├── controlUi.{enabled, basePath, root, embedSandbox, allowExternalEmbedUrls,
│   │              allowedOrigins[], dangerouslyAllowHostHeaderOriginFallback,
│   │              allowInsecureAuth, dangerouslyDisableDeviceAuth}
│   ├── remote.{url, transport, token, password}
│   ├── tls.{enabled, autoGenerate, certPath, keyPath, caPath}
│   ├── reload.{mode, debounceMs, deferralTimeoutMs}
│   ├── tools.{allow, deny}   (HTTP /tools/invoke만)
│   ├── http.endpoints.{chatCompletions.enabled, responses.*, securityHeaders.*}
│   ├── push.apns.relay.{baseUrl, timeoutMs}
│   ├── channelHealthCheckMinutes
│   ├── channelStaleEventThresholdMinutes
│   └── channelMaxRestartsPerHour
│
├── bindings[].            ─── 라우팅 + ACP 바인딩 ───────────
│   ├── type: "route" | "acp"   (omit=route)
│   ├── agentId
│   ├── match.{channel, accountId, peer.{kind,id}, guildId, teamId}
│   └── acp?.{mode, label, cwd, backend}  (type="acp" 전용)
│
├── channels.              ─── 플랫폼별 ────────────────────
│   ├── defaults.{groupPolicy, contextVisibility, heartbeat.*}
│   ├── modelByChannel.{discord|slack|telegram|...}.{chatId: "provider/model"}
│   ├── whatsapp.*, telegram.*, discord.*, slack.*, googlechat.*
│   ├── signal.*, imessage.*, bluebubbles.*, matrix.*, msteams.*, irc.*, mattermost.*
│   └── (각 채널) accounts.{<id>}.*  + healthMonitor.enabled 등
│
├── commands.              (slash 명령 허용/금지, ownerAllowFrom, allowFrom)
├── cron.{enabled, maxConcurrentRuns, sessionRetention, runLog.*, retry.*, failureAlert.*, failureDestination.*}
├── hooks.{enabled, token, path, maxBodyBytes, mappings[], gmail.*}
├── canvasHost.*
├── discovery.{mdns.mode, wideArea.enabled}
├── browser.{enabled, profiles.*, ssrfPolicy.*}
├── web.*                  (WhatsApp 웹 채널 공용)
├── skills.{allowBundled, load.extraDirs, install.*, entries.*}
├── memory.{backend, qmd.*, citations}  (deep: reference/memory-config.md)
├── mcp.servers.*          (/mcp 로 관리 가능)
├── credentials.*          (경로/파일 참조 — secrets는 secrets.providers 쪽이 정식)
├── models.                (커스텀 provider, provider/model 카탈로그)
│   ├── mode ("merge" | "replace")
│   └── providers.{<id>}.{baseUrl, apiKey, api, authHeader, headers, models[], request.*}
│
├── plugins.               ─── 플러그인 ─────────────────────
│   ├── enabled, allow[], deny[]
│   ├── load.paths[]
│   ├── slots.{memory, contextEngine}
│   ├── installs.{*}       (CLI 관리 상태)
│   └── entries.{<id>}.{enabled, apiKey, env, hooks.allowPromptInjection,
│                       subagent.{allowModelOverride, allowedModels}, config.*}
│       - 특히 plugins.entries.acpx.config.{command, expectedVersion,
│                              pluginToolsMcpBridge, timeoutSeconds,
│                              permissionMode, nonInteractivePermissions}
│
├── ui.{seamColor, assistant.*}
├── cli.banner.taglineMode
├── wizard.{lastRunAt, lastRunVersion, ...}  (메타; 직접 편집 X)
└── $include                (다중 파일 분할)
```

---

## 2. 루트 섹션별 상세

각 항목은 **[키] · 의미 · 기본값 · 언제 건드리나 · 함정** 순서.

### 2.1 `agents.defaults` — 모든 에이전트의 공통 기본값

#### 2.1.1 워크스페이스/부트스트랩

- **`agents.defaults.workspace`**
  - 의미: 에이전트 워크스페이스 디렉터리 (AGENTS.md·SOUL.md·USER.md 등이 부트스트랩으로 주입되는 루트).
  - 기본값: `~/.openclaw/workspace`.
  - 언제: 에이전트를 별도 폴더로 격리하거나 repo 안에 두고 싶을 때.
  - 함정: `agents.list[].workspace` 로 overrride 할 때 **각 에이전트마다 다른 디렉터리**를 쓰는 게 충돌 방지의 정석. 같은 디렉터리를 공유하면 세션 스토어·인증 프로필이 섞인다.

- **`agents.defaults.repoRoot`**
  - 의미: 시스템 프롬프트의 "Runtime" 라인에 표시할 repo 루트 (표시용).
  - 기본값: 미설정 시 workspace에서 상위로 탐색하여 자동 감지.
  - 언제: repo 루트가 workspace 바깥에 있을 때 명시.

- **`agents.defaults.skills`**
  - 의미: `agents.list[].skills`가 없는 에이전트의 default skill allowlist.
  - 기본값: 미지정 시 제한 없음.
  - 함정: `agents.list[].skills` 는 **merge가 아니라 replace**. `[]` = 스킬 없음.

- **`agents.defaults.skipBootstrap`** (bool)
  - 의미: AGENTS.md/SOUL.md/TOOLS.md/IDENTITY.md/USER.md/HEARTBEAT.md/BOOTSTRAP.md 자동 생성 비활성화.
  - 기본값: `false`.

- **`agents.defaults.contextInjection`** — `"always" | "continuation-skip"`
  - 의미: continuation-skip 은 이어지는 턴에서 workspace bootstrap 재주입을 생략 → 프롬프트 감소. Heartbeat · post-compaction 은 여전히 재주입.
  - 기본값: `"always"`.

- **`agents.defaults.bootstrapMaxChars`** / **`bootstrapTotalMaxChars`**
  - 의미: 파일당 / 총합 bootstrap 주입 한도.
  - 기본값: 12000 / 60000.
  - 함정: 초과 시 잘림. 잘림 경고는 `bootstrapPromptTruncationWarning`(off|once|always, 기본 `once`) 로 제어.

- **`agents.defaults.contextLimits.*`** — 런타임 발췌 상한
  - `memoryGetMaxChars` (12000), `memoryGetDefaultLines` (120), `toolResultMaxChars` (16000), `postCompactionMaxChars` (1800).
  - per-agent override: `agents.list[].contextLimits.*`.

- **`agents.defaults.startupContext.*`** — `/new` / `/reset` 직후 prelude
  - `enabled` (true), `applyOn: ["new","reset"]`, `dailyMemoryDays: 2`, `maxFileBytes: 16384`, `maxFileChars: 1200`, `maxTotalChars: 2800`.

#### 2.1.2 모델·미디어·하네스

- **`agents.defaults.model`** — 문자열 `"provider/model"` 또는 `{ primary, fallbacks: [] }`.
  - `primary`가 실패하면 fallbacks 순서대로. 빈 `fallbacks: []` 는 전역 fallback 명시적 비활성.
- **`agents.defaults.models`** — 카탈로그 + `/model` allowlist. 각 엔트리: `{ alias, params }`.
  - `params`는 provider별: `temperature`, `maxTokens`, `cacheRetention`, `context1m` 등.
- **`agents.defaults.imageModel`, `imageGenerationModel`, `videoGenerationModel`, `musicGenerationModel`, `pdfModel`** — 각 미디어 경로별 모델 (string 또는 `{primary, fallbacks}`).
- **`agents.defaults.params`** — 전역 provider 파라미터 default. 병합 순서: defaults.params → defaults.models[x].params → agents.list[].params (key 단위 override).
- **`agents.defaults.embeddedHarness`** — `{ runtime: "auto"|"pi"|<plugin-id>, fallback: "pi"|"none" }`. 대부분 `auto/pi` 유지.
- **`agents.defaults.pdfMaxBytesMb`** (10), **`pdfMaxPages`** (20).
- **`agents.defaults.imageMaxDimensionPx`** — 이미지 최장변 px. 기본 1200. **토큰 비용 대폭 영향** — 비용 최적화 1순위.
- **`agents.defaults.userTimezone`** (host fallback), **`timeFormat`** `"auto"|"12"|"24"` (auto).
- **`agents.defaults.contextTokens`**, **`maxConcurrent`** (에이전트 단위 동시 실행 상한, 기본 4), **`timeoutSeconds`** (600), **`mediaMaxMb`** (5).
- **`agents.defaults.thinkingDefault`**, **`verboseDefault`**, **`elevatedDefault`** — 전역 기본 레벨.
- **`agents.defaults.cliBackends.*`** — 텍스트-only 폴백 CLI (예: Codex CLI). `command/args/output/modelArg/sessionArg/sessionMode/systemPromptArg/imageArg/imageMode`.
- **`agents.defaults.systemPromptOverride`** — 시스템 프롬프트 전체 덮어쓰기 (실험용).

#### 2.1.3 `agents.defaults.subagents` (서브 에이전트 기본)

- **`allowAgents: string[]`** — 요청자가 자기 `subagents.allowAgents`를 안 둘 때 default. `["*"]` = 전부.
- **`requireAgentId: bool`** — `sessions_spawn`에 agentId 없으면 거부.
- **`maxConcurrent`** — 전체 동시 spawn 상한. 기본 8.
- **`maxChildrenPerAgent`** — 한 부모가 보유 가능한 active 자식. 기본 5.
- **`maxSpawnDepth`** — 중첩 깊이. 기본 1 (최대 5). `depth 2`면 B → A → worker.
- **`archiveAfterMinutes`** — 완료·실패 세션을 archived로 옮기기까지 시간. 기본 60.
- **`runTimeoutSeconds`** — spawn 호출에 runTimeoutSeconds 안 쓰면 사용되는 default. 0=무제한. 예: 900.
- **`model`** — 서브 default 모델 (e.g. `"anthropic/claude-haiku"`). **토큰 사다리의 핵심 knob**.
- **`thinking`** — 서브 기본 thinking 레벨.

> 01_core §3 참고: 서브 에이전트는 `acp.runtime.ttlMinutes`를 안 쓴다. 타임아웃은 `archiveAfterMinutes` + `runTimeoutSeconds` 두 축.

#### 2.1.4 `agents.defaults.contextPruning` (cache-ttl pruning)

- **`mode`** — `"off" | "cache-ttl"`. Anthropic OAuth/token·API-key 는 자동 ON. 타 provider 는 명시 필요.
- **`ttl`** — 다음 프루닝까지 대기 시간. duration string (`1h`, `5m`). 기본 unit minutes.
- **`keepLastAssistants`** — 보존할 최근 어시스턴트 메시지 수. 기본 3.
- **`softTrimRatio`, `hardClearRatio`, `minPrunableToolChars`** — 임계비율/최소치.
- **`softTrim: { maxChars, headChars, tailChars }`** — 앞/뒤만 남기고 `…` 삽입.
- **`hardClear: { enabled, placeholder }`** — 플레이스홀더로 완전 치환.
- **`tools.deny: string[]`** — 프루닝 대상에서 제외할 도구.

> 참고: docs/concepts/session-pruning — pruning은 **in-memory only**. 디스크 transcript 불변. 이미지 블록은 절대 트림/클리어 안 됨. Anthropic prompt cache 재기록 비용 감소용.

#### 2.1.5 `agents.defaults.compaction` (장기 세션 요약)

- **`mode`** — `"default" | "safeguard"`. safeguard = 청크별 요약 (긴 히스토리 대응).
- **`provider`** — registered compaction plugin id. 설정 시 mode 강제 safeguard.
- **`timeoutSeconds`** (900).
- **`reserveTokensFloor`** (24000).
- **`identifierPolicy`** — `"strict" | "off" | "custom"`. strict = built-in "ID 그대로 보존" 지침 prepend.
- **`identifierInstructions`** — `custom`일 때 사용자 지침.
- **`postCompactionSections`** — AGENTS.md 재주입 섹션 (default: `["Session Startup","Red Lines"]`). `[]` = 재주입 없음.
- **`model`** — 요약 전용 모델 override.
- **`notifyUser`** — 시작 시 알림 send. 기본 false.
- **`memoryFlush.{enabled, softThresholdTokens, systemPrompt, prompt}`** — auto-compaction 직전 silent "메모리 저장" 턴.

#### 2.1.6 `agents.defaults.heartbeat`

- **`every`** — `"30m"`, `"2h"`, `"0m"`. API-key auth 는 30m, OAuth 는 1h default.
- **`model`** — heartbeat 전용 모델 (비용 절감).
- **`includeReasoning`** (false), **`includeSystemPromptSection`** (true).
- **`lightContext`** — true면 workspace bootstrap에서 HEARTBEAT.md만 유지.
- **`isolatedSession`** — true면 매번 fresh 세션. ~100K → ~2-5K 토큰.
- **`session`** — heartbeat가 write할 session key.
- **`to`** — 전달 대상 (phone/user id).
- **`directPolicy`** — `"allow" | "block"`.
- **`target`** — `"none" | "last" | "<channel-id>"`.
- **`prompt`**, **`ackMaxChars`** (300), **`suppressToolErrorWarnings`**, **`timeoutSeconds`** (45).

> per-agent override 가능. `agents.list[]`에 하나라도 heartbeat 있으면 **그 에이전트만 heartbeat 돈다**.

#### 2.1.7 `agents.defaults.sandbox`

- **`mode`** — `"off" | "non-main" | "all"`. non-main = default agent만 호스트에서, 나머지 전부 sandbox.
- **`backend`** — `"docker" | "ssh" | "openshell"`. 기본 docker.
- **`scope`** — `"session" | "agent" | "shared"`. agent-scope 가 default 권장.
- **`workspaceAccess`** — `"none" | "ro" | "rw"`. ro면 sandbox 내 `/agent` 에 read-only 마운트.
- **`workspaceRoot`** — `~/.openclaw/sandboxes`.
- **`docker.*`** — `image`(openclaw-sandbox:bookworm-slim), `containerPrefix`, `workdir`, `readOnlyRoot`, `tmpfs[]`, `network`("none"|"bridge"), `user`, `capDrop`, `env`, `setupCommand`, `pidsLimit`, `memory`, `memorySwap`, `cpus`, `ulimits.{nofile,nproc}`, `seccompProfile`, `apparmorProfile`, `dns[]`, `extraHosts[]`, `binds[]`.
- **`ssh.*`** — `target`, `command`, `workspaceRoot`, `strictHostKeyChecking`, `updateHostKeys`, `identityFile/Data`, `certificateFile/Data`, `knownHostsFile/Data`.
- **`browser.*`** — `enabled`, `image`(openclaw-sandbox-browser:bookworm-slim), `network`(openclaw-sandbox-browser), `cdpPort`(9222), `cdpSourceRange`, `vncPort`(5900), `noVncPort`(6080), `headless`, `enableNoVnc`, `allowHostControl`, `autoStart`, `autoStartTimeoutMs`(12000).
- **`prune.{idleHours, maxAgeDays}`** — 24 / 7.

> 이미지 빌드 필요: `scripts/sandbox-setup.sh`, `scripts/sandbox-browser-setup.sh`.

### 2.2 `agents.list[]` — per-agent override

- **`id`** — stable 식별자 (필수).
- **`default: bool`** — 라우팅 기본 에이전트. 여러 개면 첫 것 사용 + warn. 미지정 시 리스트 첫 항목.
- **`name`**, **`workspace`**, **`agentDir`** (기본: `~/.openclaw/agents/<id>/agent`).
- **`model`** — string은 primary만, `{primary, fallbacks}` 는 둘 다.
- **`thinkingDefault`**, **`reasoningDefault`**, **`fastModeDefault`**, **`embeddedHarness`**.
- **`params`** — 위 defaults.params / defaults.models[x].params 위에 key-merge.
- **`skills`** — replace (merge 아님). `[]` = 없음.
- **`identity.{name, theme, emoji, avatar}`** — avatar 는 workspace-relative path / `http(s)` URL / `data:` URI.
- **`groupChat.mentionPatterns: string[]`** — 그룹 멘션 regex.
- **`sandbox.{ ... }`** — defaults.sandbox 덮어쓰기.
- **`subagents.{ allowAgents[], requireAgentId, maxConcurrent, maxChildrenPerAgent, maxSpawnDepth, archiveAfterMinutes, runTimeoutSeconds, model, thinking }`**.
- **`tools.{profile, allow, deny, elevated, loopDetection, exec, web, media, sessions, sessions_spawn, agentToAgent, experimental, byProvider, subagents.tools.allow/deny}`** — per-agent는 **더 좁게만** 가능.
- **`contextLimits.*`**, **`skillsLimits.maxSkillsPromptChars`**.
- **`heartbeat.*`** (override).
- **`memorySearch.*`** — provider/model override + `qmd.extraCollections[]` (에이전트별 cross-agent transcript collection 공유).
- **`runtime.{type: "acp", acp: {agent, backend, mode, cwd}}`** — 에이전트 default를 ACP 하네스로 고정.

### 2.3 `acp.*` (외부 하네스: Codex / Claude Code / Gemini CLI / …)

> 01_core §1 강조: 공식 ACP = **Agent Client Protocol**. **웨비나의 "ACP"(에이전트 간 통신 일반)와 다른 개념**.

- **`acp.enabled: bool`** — ACP feature gate. 기본 false.
- **`acp.dispatch.enabled: bool`** — `/acp` 커맨드는 살려두되 실행만 멈출 때 false.
- **`acp.backend`** — 기본 `"acpx"` (plugin id).
- **`acp.defaultAgent`** — spawn 시 agentId 생략하면 사용. 예: `"codex"`.
- **`acp.allowedAgents: string[]`** — 허용 하네스 id 화이트리스트. acpx 내장: `claude, codex, copilot, cursor, droid, gemini, iflow, kilocode, kimi, kiro, openclaw, opencode, pi, qwen`.
- **`acp.maxConcurrentSessions`** — ACP 세션 상한 (기본 8). **서브 에이전트 상한(`subagents.maxConcurrent`)과 별도** — 01_core §3 충돌 주의.
- **`acp.stream.*`**:
  - `coalesceIdleMs` (50ms), `maxChunkChars` (1000), `repeatSuppression` (true), `deliveryMode: "live"|"final_only"`, `hiddenBoundarySeparator: "none"|"space"|"newline"|"paragraph"`, `maxOutputChars` (50000), `maxSessionUpdateChars` (500), `tagVisibility: {<tagName>: bool}`.
- **`acp.runtime.ttlMinutes`** — ACP 세션 idle TTL (기본 120 = 2h). 웨비나에서 "설정하라"던 게 이것.
- **`acp.runtime.installCommand`** — 부트스트랩 install command.

#### `plugins.entries.acpx.config.*` (ACP 하네스 백엔드 플러그인)

- **`command`** — acpx 실행 파일. 기본 plugin-local pinned binary. 절대/상대 경로, 커맨드 이름 모두 OK.
- **`expectedVersion`** — extension pinned. `"any"` 로 끄기.
- **`pluginToolsMcpBridge: bool`** — ACPX 세션이 OpenClaw plugin tools를 호출 가능 (memory store/recall 등). 기본 false.
- **`timeoutSeconds`** — embedded turn timeout. 기본 120. Gemini CLI 등 느린 하네스는 180+.
- **`permissionMode`** — `"approve-all" | "approve-reads" | "deny-all"`. docs 기본 `approve-reads`.
- **`nonInteractivePermissions`** — `"fail" | "deny"`. 기본 `fail` → **write/exec 권한 프롬프트 뜨면 세션 크래시**. 자동화는 반드시 `deny`.
- **주의**: 이 두 값은 **ACPX 하네스 수준**. OpenClaw exec approval / CLI backend vendor bypass 와 다름.

### 2.4 `session.*`

- **`scope`** — `"per-sender" | "global"`. 기본 per-sender.
- **`dmScope`** — `"main" | "per-peer" | "per-channel-peer" | "per-account-channel-peer"`. multi-user inbox면 `per-channel-peer` 권장. multi-account면 `per-account-channel-peer`.
- **`identityLinks: { <canonical>: ["telegram:123", "discord:xxx"] }`** — 크로스채널 세션 공유.
- **`reset.{mode, atHour, idleMinutes}`** — `"daily"` or `"idle"`. atHour 는 local hour.
- **`resetByType.{direct, group, thread}`** — 타입별 override. legacy `dm` alias 허용.
- **`resetByChannel.<id>`** — 예: `discord: { mode: "idle", idleMinutes: 10080 }`.
- **`resetTriggers: string[]`** — `["/new", "/reset"]`.
- **`store`** — session 저장 경로. `"~/.openclaw/agents/{agentId}/sessions/sessions.json"`.
- **`parentForkMaxTokens`** — parent totalTokens 이 값 초과면 thread spawn 시 fork 않고 fresh 시작. 기본 100000. `0` = 항상 fork.
- **`threadBindings.{enabled, idleHours, maxAgeHours}`** — thread-bound 세션 기본값 (Discord/Telegram 에서 provider별 override).
- **`mainKey`** — legacy (runtime은 `"main"` 사용).
- **`agentToAgent.maxPingPongTurns`** — 에이전트↔에이전트 ping-pong 최대 턴. 0~5, 기본 미명시 (위 허용 범위).
- **`sendPolicy.{rules: [{action, match}], default}`** — 송신 정책. `first deny wins`. match: `{channel, chatType, keyPrefix, rawKeyPrefix}`.

#### `session.maintenance.*` — 세션 스토어 유지관리

- **`mode`** — `"warn" | "enforce"`. enforce면 실제로 삭제.
- **`pruneAfter`** — stale cutoff (`"30d"`).
- **`maxEntries`** — sessions.json 최대 엔트리 수 (500).
- **`rotateBytes`** — 로테이트 임계치 (`"10mb"`).
- **`resetArchiveRetention`** — `*.reset.<ts>` transcript 보관 기간. `false` 로 끄기. default = pruneAfter.
- **`maxDiskBytes`** — 세션 디렉터리 디스크 budget. warn에선 경고, enforce 면 oldest 부터 제거.
- **`highWaterBytes`** — 정리 타겟. default 80% of maxDiskBytes.
- **`visibility`** — (docs 원문에 "maintenance.visibility" 직접 명시는 없음) — **미명시**. sessions 도구의 visibility 는 `tools.sessions.visibility: "self"|"tree"|"agent"|"all"` 로 별도 제어.

### 2.5 `messages.*`

- **`responsePrefix`** — `"🦞"`, `""`, `"auto"` (자동 `[{identity.name}]`). 템플릿 변수: `{model}`, `{modelFull}`, `{provider}`, `{thinkingLevel}`, `{identity.name}`.
- **`ackReaction`** — 기본 `"👀"` (identity.emoji 있으면 그것).
- **`ackReactionScope`** — `"group-mentions" | "group-all" | "direct" | "all"`.
- **`removeAckAfterReply`** (Slack/Discord/Telegram).
- **`statusReactions.enabled`** — lifecycle 상태 이모지.
- **`queue.{mode, debounceMs, cap, drop, byChannel}`** — mode: `"steer" | "followup" | "collect" | "steer-backlog" | "steer+backlog" | "queue" | "interrupt"`. drop: `"old" | "new" | "summarize"`.
- **`inbound.{debounceMs, byChannel}`** — rapid 메시지 배치.
- **`tts.*`** — auto (`"off"|"always"|"inbound"|"tagged"`), mode, provider, summaryModel, modelOverrides, elevenlabs/openai 세팅.
- **`groupChat.historyLimit`** — 전역 그룹챗 히스토리 limit (채널별 override 가능).

### 2.6 `tools.*` (전역)

- **`profile`** — `"minimal" | "coding" | "messaging" | "full"`. 로컬 onboarding default = `coding`.
- **`allow: string[]`, `deny: string[]`** — **deny wins**. 와일드카드 `*`. 그룹도 사용 가능.
- **`byProvider.{<provider|provider/model>}.{profile, allow, deny}`** — provider 별 추가 제한.
- **`elevated.{enabled, allowFrom.<channel>: string[]}`** — host shell 접근.
- **`exec.{backgroundMs, timeoutSec, cleanupMs, notifyOnExit, notifyOnExitEmptySuccess, applyPatch.{enabled, allowModels}}`**.
- **`loopDetection.{enabled, historySize, warningThreshold, criticalThreshold, globalCircuitBreakerThreshold, detectors.{genericRepeat, knownPollNoProgress, pingPong}}`**. 기본 off.
- **`web.{search.{enabled, apiKey, maxResults, timeoutSeconds, cacheTtlMinutes}, fetch.{enabled, provider, maxChars, maxCharsCap, maxResponseBytes, timeoutSeconds, cacheTtlMinutes, maxRedirects, readability, userAgent}}`**.
- **`media.{concurrency, asyncCompletion.directSend, audio.*, video.*}`**.
- **`agentToAgent.{enabled, allow: string[]}`** — agent-to-agent 호출.
- **`sessions.visibility`** — `"self" | "tree" | "agent" | "all"`. 기본 `"tree"`.
- **`sessions_spawn.attachments.{enabled, maxTotalBytes, maxFiles, maxFileBytes, retainOnSessionKeep}`** — 첨부 subagent에만 지원.
- **`experimental.planTool`** — `update_plan` tool. 기본 off.
- **`sandbox.tools.{allow, deny}`** — sandboxed 세션의 기본 도구 세트 (위 `agents.defaults.sandbox` 블록 아래서 예제).

### 2.7 `gateway.*`

- **`mode`** — `"local" | "remote"`. local만 gateway 구동.
- **`port`** — 18789 기본. 우선순위: CLI `--port` > `OPENCLAW_GATEWAY_PORT` > `gateway.port` > 18789.
- **`bind`** — `"auto" | "loopback" | "lan" | "tailnet" | "custom"`. 기본 loopback. **Docker bridge 사용 시 loopback이면 외부 접근 불가** → `lan` 또는 `custom`.
- **`auth.mode`** — `"none" | "token" | "password" | "trusted-proxy"`.
  - token / password / trusted-proxy 는 상황 따라 exclusively 설정. 둘 다 세팅 + mode 미지정 → 부팅 실패.
- **`auth.token`**, **`auth.password`** (SecretRef 가능), **`auth.allowTailscale`**.
- **`auth.rateLimit.{maxAttempts, windowMs, lockoutMs, exemptLoopback}`** (10/60000/300000/true).
- **`auth.trustedProxy.{userHeader}`** — mode=trusted-proxy.
- **`trustedProxies: string[]`**, **`allowRealIpFallback`** (false).
- **`tailscale.{mode, resetOnExit}`** — `"off"|"serve"|"funnel"`.
- **`controlUi.{enabled, basePath, root, embedSandbox, allowExternalEmbedUrls, allowedOrigins[], dangerouslyAllowHostHeaderOriginFallback, allowInsecureAuth, dangerouslyDisableDeviceAuth}`**.
- **`remote.{url, transport: "ssh"|"direct", token, password}`** — mode=remote 전용.
- **`tls.{enabled, autoGenerate, certPath, keyPath, caPath}`**.
- **`reload.{mode: "off"|"restart"|"hot"|"hybrid", debounceMs, deferralTimeoutMs}`** — hybrid default. debounceMs 300~500 권장. deferralTimeoutMs 300000.
- **`tools.{allow, deny}`** — HTTP `POST /tools/invoke` 전용.
- **`http.endpoints.chatCompletions.enabled`** (default false), **`http.endpoints.responses.*`** (URL hardening).
- **`http.securityHeaders.strictTransportSecurity`** (HTTPS only).
- **`push.apns.relay.{baseUrl, timeoutMs}`** — iOS 공식 빌드용 relay-backed push.
- **채널 헬스 모니터 3종** (뒤에서 샘플):
  - `channelHealthCheckMinutes` — 체크 주기 (분). 5 default. 0=비활성.
  - `channelStaleEventThresholdMinutes` — stale 임계 (분). 30 default. **checkMinutes 이상 유지**.
  - `channelMaxRestartsPerHour` — 시간당 채널·계정당 최대 재시작 수. 10 default.
  - per-channel opt-out: `channels.<provider>.healthMonitor.enabled`, `.accounts.<id>.healthMonitor.enabled`.

### 2.8 `bindings[]` (라우팅 + ACP 바인딩)

- **`type`** — `"route"` (default, 생략 가능) | `"acp"`.
- **`agentId`**.
- **`match.channel`** — 필수 (`whatsapp`, `telegram`, `discord`, `slack`, `imessage`, `matrix`, …).
- **`match.accountId`** — 선택. `"*"` = any, 생략 = default account.
- **`match.peer.{kind, id}`** — `kind: "direct"|"group"|"channel"`. ACP 바인딩 시 `peer.id` 예시:
  - Discord: `<channelId>` or `<threadId>`
  - Telegram 포럼 토픽: `<chatId>:topic:<topicId>`
  - iMessage: `chat_id:...` 등.
- **`match.guildId`**, **`match.teamId`**.
- **`acp` (type="acp" 만)**: `{ mode: "persistent"|"oneshot", label, cwd, backend }`.

Route 바인딩 해결 순서 (deterministic):
1. match.peer → 2. guildId → 3. teamId → 4. accountId exact → 5. accountId `"*"` → 6. 기본 에이전트. 각 티어 내 첫 매치가 이김.

ACP 타입은 대화-ID 기반으로 정확히 해결되며 route 순서를 안 씀.

### 2.9 `channels.*`

#### 2.9.1 공통

- **`channels.defaults.{groupPolicy, contextVisibility, heartbeat.*}`** — provider 레벨 `groupPolicy` 미설정 시 fallback.
- **`channels.modelByChannel.{<provider>}.{<chatId>: "provider/model"}`** — 채널 단위 모델 핀.
- **공통 DM policy**: `"pairing" | "allowlist" | "open" | "disabled"`. pairing 기본 (미등록 발신자는 1회성 pairing code).
- **공통 group policy**: `"allowlist" | "open" | "disabled"`. provider block 이 아예 없으면 runtime은 allowlist로 fail-closed.

#### 2.9.2 채널별 필드 요약

- **`channels.whatsapp.{dmPolicy, allowFrom, textChunkLimit, chunkMode, mediaMaxMb, sendReadReceipts, groups.{*.requireMention}, groupPolicy, groupAllowFrom, accounts.{<id>.{authDir, sendReadReceipts, dmPolicy, allowFrom}}, defaultAccount}`** + `web.{enabled, heartbeatSeconds, reconnect.*}`.
- **`channels.telegram.{enabled, botToken|tokenFile, dmPolicy, allowFrom[], groups.{*|<chatId>.{requireMention, allowFrom, systemPrompt, topics.{<id>.{requireMention, skills, systemPrompt}}}}, customCommands[], historyLimit, replyToMode, linkPreview, streaming, actions, reactionNotifications, mediaMaxMb, retry.*, network.*, proxy, webhookUrl/Secret/Path, accounts.*, defaultAccount, threadBindings.spawnAcpSessions}`**.
- **`channels.discord.{enabled, token, mediaMaxMb, allowBots, actions.*, replyToMode, dmPolicy, allowFrom, dm.*, guilds.{<id>.{slug, requireMention, ignoreOtherMentions, reactionNotifications, users, channels.{<slug-or-id>.{allow, requireMention, users, skills, systemPrompt}}}}, historyLimit, textChunkLimit, chunkMode, streaming, maxLinesPerMessage, ui.components.accentColor, threadBindings.{enabled, idleHours, maxAgeHours, spawnSubagentSessions, spawnAcpSessions}, voice.{enabled, autoJoin[], daveEncryption, decryptionFailureTolerance, tts}, execApprovals.{enabled,approvers,agentFilter,sessionFilter,target,cleanupAfterResolve}, retry.*, autoPresence, dangerouslyAllowNameMatching}`**.
- **`channels.slack.{enabled, botToken, appToken, signingSecret, userToken, dmPolicy, allowFrom, dm.*, channels.{<id>.{allow, requireMention, allowBots, users, skills, systemPrompt}}, historyLimit, allowBots, reactionNotifications, reactionAllowlist, replyToMode, thread.{historyScope, inheritParent}, actions.*, slashCommand.{enabled, name, sessionPrefix, ephemeral}, typingReaction, textChunkLimit, chunkMode, streaming.{mode, nativeTransport}, mediaMaxMb, execApprovals.*, accounts.*, defaultAccount, configWrites}`**.
- **`channels.googlechat.{enabled, serviceAccountFile|serviceAccount|serviceAccountRef, audienceType, audience, webhookPath, botUser, dm.*, groupPolicy, groups.*, actions, typingIndicator, mediaMaxMb, dangerouslyAllowNameMatching}`**.
- **`channels.signal.{enabled, account, dmPolicy, allowFrom, configWrites, reactionNotifications, reactionAllowlist, historyLimit, accounts.*, defaultAccount}`**.
- **`channels.imessage.{enabled, cliPath, dbPath, remoteHost, dmPolicy, allowFrom, historyLimit, includeAttachments, attachmentRoots, remoteAttachmentRoots, mediaMaxMb, service, region, configWrites, accounts.*, defaultAccount}`**.
- **`channels.bluebubbles.*`** — serverUrl/password/webhookPath 등. 상세: `/channels/bluebubbles`.
- **`channels.matrix.{enabled, homeserver, accessToken, proxy, encryption, initialSyncLimit, defaultAccount, accounts.{<id>.{name, userId, accessToken|password, proxy}}, network.dangerouslyAllowPrivateNetwork, autoJoin, autoJoinAllowlist, execApprovals.*, dm.sessionScope}`**.
- **`channels.msteams.*`** — appId/appPassword/tenantId/webhook 등. 상세: `/channels/msteams`.
- **`channels.mattermost.{enabled, botToken, baseUrl, dmPolicy, chatmode, oncharPrefixes, groups, commands.{native, nativeSkills, callbackPath, callbackUrl}, textChunkLimit, chunkMode, requireMention, configWrites, accounts.*, defaultAccount}`**.
- **`channels.irc.{enabled, dmPolicy, configWrites, nickserv.{enabled, service, password, register, registerEmail}, accounts.*, defaultAccount}`** (+ host/port/TLS/channels 상세는 `/channels/irc`).

#### 2.9.3 Multi-account 규칙

- `accounts.default` 있으면 default, 아니면 sorted id 중 첫 번째.
- env-var 토큰은 **default account 전용**.
- base-level 채널 값은 모든 계정에 적용 (계정별 override 가능).
- `bindings[].match.accountId` 로 계정별 에이전트 라우팅.

### 2.10 `plugins.*`

- **`enabled: bool`** (true), **`allow[]`** (화이트리스트), **`deny[]`** (블랙리스트, deny wins).
- **`load.paths[]`** — 추가 로드 디렉터리.
- **`slots.memory`** — 활성 memory plugin id (`"none"` 으로 끄기).
- **`slots.contextEngine`** — default `"legacy"`.
- **`installs.{...}`** — CLI 관리 상태 (직접 수정 금지).
- **`entries.{<id>}.{enabled, apiKey, env, hooks.allowPromptInjection, subagent.{allowModelOverride, allowedModels}, config.*}`**.
- **플러그인 config 변경은 게이트웨이 재시작 필요** (핫리로드 목록 밖).

### 2.11 `credentials.*`

- docs 상 `credentials.*` 이 별도 정식 섹션으로 configuration-reference 에 있지는 않다. 실무상으로는 다음 경로 파일들:
  - `~/.openclaw/credentials/<channel>/<account>/...` — 채널 토큰/session 상태 (WhatsApp Baileys auth 등).
  - `~/.openclaw/agents/<id>/agent/auth-profiles.json` — OAuth/API key 프로필.
- **설정 파일에서 참조**할 때:
  - `auth.profiles.{<id>}.{provider, mode: "api_key"|"token"|"oauth"}` + `auth.order.<provider>: string[]` — 프로필 메타만 config에, 실제 secret은 auth-profiles.json / `${ENV}` / SecretRef 로.
  - 채널별 `serviceAccountFile`, `tokenFile`, `identityFile` 등 파일 경로 필드는 규약대로 (symlink 거부되는 경우 다수 — Telegram tokenFile 등).
- SecretRef 형상: `{ source: "env"|"file"|"exec", provider: <alias>, id: <ref> }`.
  - env id: `[A-Z][A-Z0-9_]{0,127}`.
  - file id: 절대 JSON pointer (`"/providers/openai/apiKey"`).
  - exec id: `[A-Za-z0-9][A-Za-z0-9._:/-]{0,255}`, `.`/`..` 경로 금지.
  - SecretRef surface 전체 매트릭스: `/reference/secretref-credential-surface` 참조.
- `secrets.providers.{<alias>}.{source, path/command, mode, timeoutMs, passEnv, allowSymlinkCommand, trustedDirs}` + `secrets.defaults.{env, file, exec}`.

> 01_core §5 규칙: **auth-profiles.json 과 `~/.openclaw/credentials/` 는 git commit 금지**.

### 2.12 기타 루트 섹션 (요약만)

- **`identity.{name, theme, emoji}`** — 전역 identity. per-agent 로 덮을 수 있음 (`agents.list[].identity`).
- **`logging.{level, file, consoleLevel, consoleStyle: "pretty"|"compact"|"json", redactSensitive: "off"|"tools", redactPatterns[], maxFileBytes}`**.
- **`diagnostics.{enabled, flags[], stuckSessionWarnMs, otel.*, cacheTrace.*}`**.
- **`update.{channel, checkOnStart, auto.{enabled, stableDelayHours, stableJitterHours, betaCheckIntervalHours}}`**.
- **`commands.{native, nativeSkills, text, bash, bashForegroundMs, config, mcp, plugins, debug, restart, ownerAllowFrom[], ownerDisplay, ownerDisplaySecret, allowFrom.{*|<channel>: [...]}, useAccessGroups}`**.
- **`cron.{enabled, store, maxConcurrentRuns, webhook, webhookToken, sessionRetention, runLog.{maxBytes, keepLines}, retry.{maxAttempts, backoffMs[], retryOn[]}, failureAlert.*, failureDestination.*}`**.
- **`hooks.{enabled, token, path, maxBodyBytes, defaultSessionKey, allowRequestSessionKey, allowedSessionKeyPrefixes[], allowedAgentIds[], presets[], transformsDir, mappings[], gmail.*}`**.
- **`canvasHost.{enabled, root, liveReload}`**.
- **`discovery.{mdns.mode, wideArea.enabled}`**.
- **`browser.{enabled, evaluateEnabled, defaultProfile, profiles.*, ssrfPolicy.*, color, headless, noSandbox, extraArgs, executablePath, attachOnly}`**.
- **`skills.{allowBundled[], load.extraDirs[], install.{preferBrew, nodeManager}, entries.{<key>.{enabled, apiKey, env}}}`**.
- **`ui.{seamColor, assistant.{name, avatar}}`** · **`talk.{provider, providers.*, silenceTimeoutMs, interruptOnSpeech}`** · **`cli.banner.taglineMode`** · **`wizard.*`** (읽기 전용).
- **`models.{mode: "merge"|"replace", providers.{<id>.{baseUrl, apiKey, api, authHeader, headers, models[], request.{headers, auth, proxy, tls, allowPrivateNetwork}, injectNumCtxForOpenAICompat}}}`** + 모델별 `{id, name, reasoning, input, cost, contextWindow, contextTokens, maxTokens, compat.*}`.
- **`memory.{backend, qmd.*, citations}`** (deep: `/reference/memory-config`).

---

## 3. 환경 변수 (docs `help/environment.md`)

### 3.1 로딩 우선순위 (높→낮, **기존 값은 절대 override 안 됨**)

1. 프로세스 env (shell/systemd)
2. CWD `.env`
3. `~/.openclaw/.env` (`$OPENCLAW_STATE_DIR/.env`)
   - Ubuntu fresh install은 `~/.config/openclaw/gateway.env` 도 fallback (둘 다 있으면 `~/.openclaw/.env` 우선 + warn).
4. `openclaw.json`의 `env` block (키 없을 때만)
5. 선택: login-shell import (`env.shellEnv.enabled` 또는 `OPENCLAW_LOAD_SHELL_ENV=1`)

### 3.2 OpenClaw가 명시적으로 사용하는 env vars

| 변수 | 용도 |
|---|---|
| `OPENCLAW_HOME` | 홈 디렉터리 override. `$HOME` 보다 우선. `~/svc` 등 tilde 허용 |
| `OPENCLAW_STATE_DIR` | 상태 디렉터리 override (기본 `~/.openclaw`) |
| `OPENCLAW_CONFIG_PATH` | `openclaw.json` 경로 override |
| `OPENCLAW_LOG_LEVEL` | 로그 레벨 (logging.level / consoleLevel 보다 우선) |
| `OPENCLAW_GATEWAY_PORT` | 포트 (`gateway.port` 보다 우선) |
| `OPENCLAW_GATEWAY_TOKEN` | `gateway.auth.token` 기본값 경로 (`${}` 대입 시) |
| `OPENCLAW_GATEWAY_PASSWORD` | `gateway.auth.password` |
| `OPENCLAW_LOAD_SHELL_ENV` | `1` 이면 `env.shellEnv.enabled: true` 대체 |
| `OPENCLAW_SHELL_ENV_TIMEOUT_MS` | shellEnv import timeout |
| `OPENCLAW_THEME` | `light`/`dark` — TUI 팔레트 강제 |
| `COLORFGBG` | 터미널 배경 색 힌트 (auto 팔레트) |
| `OPENCLAW_SHELL` (runtime injected) | `"exec"|"acp"|"acp-client"|"tui-local"` — spawned child 컨텍스트 마커 |
| `OPENCLAW_APNS_RELAY_BASE_URL` | `gateway.push.apns.relay.baseUrl` 임시 override |
| `OPENCLAW_APNS_RELAY_TIMEOUT_MS` | 위 timeout 임시 override |
| `OPENCLAW_APNS_RELAY_ALLOW_HTTP` | dev-only. 평소 HTTPS 강제 |
| `OPENCLAW_ALLOW_INSECURE_PRIVATE_WS` | client-side break-glass. 평소 loopback-only |
| `OPENCLAW_AGENT_RUNTIME` | embeddedHarness.runtime override |
| `OPENCLAW_AGENT_HARNESS_FALLBACK` | `"none"` 이면 PI fallback 끔 |
| `OPENCLAW_SKIP_GMAIL_WATCHER` | `1` 이면 Gateway boot 시 gog gmail watch 자동 기동 skip |
| `OPENCLAW_SKIP_CANVAS_HOST` | `1` 이면 canvasHost 비활성 |
| `OPENCLAW_HIDE_BANNER` | banner 완전 숨김 |
| `OPENCLAW_MDNS_HOSTNAME` | mDNS 호스트네임 override (default `openclaw`) |
| `OPENCLAW_BROWSER_CDP_PORT` | sandbox browser CDP port |
| `OPENCLAW_BROWSER_DISABLE_EXTENSIONS` | `0` 이면 확장 허용 |
| `OPENCLAW_BROWSER_DISABLE_GRAPHICS_FLAGS` | `0` 이면 `--disable-gpu` 계열 끔 |
| `OPENCLAW_BROWSER_RENDERER_PROCESS_LIMIT` | `0` = Chromium default |
| `NODE_EXTRA_CA_CERTS` | nvm-installed Node에서 `web_fetch` TLS 실패 대처 (`/etc/ssl/certs/ca-certificates.crt` 등) |

### 3.3 `${VAR}` 대입 규칙

- 문자열 값 안에서만. 이름은 `[A-Z_][A-Z0-9_]*`.
- 값이 비거나 없으면 **config load 에러** (즉 부팅 실패).
- 리터럴 `${X}` 는 `$${X}` 로 escape.
- `$include` 파일 안에서도 작동.
- 부분 치환 가능: `"${BASE}/v1"` → `"https://...com/v1"`.

### 3.4 SecretRef vs `${ENV}`

둘 다 activation 타임에 프로세스 env에서 resolve. SecretRef 는 객체 형태로 `provider` 를 태깅할 수 있고 **auth-profiles.json 루트 필드들**에서 사용. 단순 inline API key는 `${}`로, 자동화 파이프라인/secret manager 연계는 SecretRef 로.

---

## 4. 유즈케이스별 완성 샘플

**주의**: 각 샘플은 그대로 붙여넣지 말고 **필요한 섹션만** 합치세요. 샘플은 `configuration-examples.md`와 `configuration-reference.md`의 공식 스니펫 기반입니다.

---

### 4.1 유즈케이스 1 — 혼자 쓰는 1인 개발자 (Slack + Anthropic OAuth, 독립 에이전트 2개)

목표:
- `main` 에이전트: 메인 DM + 코딩
- `docs` 에이전트: 문서 작성 (다른 워크스페이스)
- Slack 채널 하나로 둘 다 소통, 채널별 pinning 없이 메인만 default
- Anthropic OAuth (Claude CLI 재사용) — prompt caching + pruning 자동 ON
- Heartbeat 1h (OAuth default)

```json5
// ~/.openclaw/openclaw.json
{
  $schema: "./schema.json",

  identity: {
    name: "Clawd",
    theme: "helpful assistant",
    emoji: "🦞",
  },

  auth: {
    profiles: {
      "anthropic:default": { provider: "anthropic", mode: "oauth" },
    },
    order: {
      anthropic: ["anthropic:default"],
    },
  },

  logging: {
    level: "info",
    consoleStyle: "pretty",
    redactSensitive: "tools",
  },

  session: {
    dmScope: "per-channel-peer",   // 미래의 추가 사용자 대비
    reset: { mode: "daily", atHour: 4, idleMinutes: 120 },
    resetTriggers: ["/new", "/reset"],
    maintenance: {
      mode: "enforce",
      pruneAfter: "30d",
      maxEntries: 500,
      rotateBytes: "10mb",
      resetArchiveRetention: "30d",
    },
  },

  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace-main",
      userTimezone: "Asia/Seoul",
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["anthropic/claude-opus-4-6"],
      },
      models: {
        "anthropic/claude-opus-4-6":   { alias: "opus" },
        "anthropic/claude-sonnet-4-6": { alias: "sonnet" },
      },
      imageMaxDimensionPx: 1200,
      thinkingDefault: "low",
      heartbeat: {
        every: "1h",           // OAuth default
        target: "last",
        directPolicy: "allow",
        includeReasoning: false,
      },
      // Anthropic은 cache-ttl 프루닝 기본 ON (docs/concepts/session-pruning) — 명시 생략
      subagents: {
        maxConcurrent: 4,
        maxChildrenPerAgent: 3,
        maxSpawnDepth: 2,
        archiveAfterMinutes: 60,
        runTimeoutSeconds: 900,
      },
    },
    list: [
      {
        id: "main",
        default: true,
        workspace: "~/.openclaw/workspace-main",
        subagents: { allowAgents: ["docs"] },
      },
      {
        id: "docs",
        workspace: "~/.openclaw/workspace-docs",
        skills: ["docs-search"],
        subagents: { allowAgents: [] },
      },
    ],
  },

  channels: {
    slack: {
      enabled: true,
      botToken: "${SLACK_BOT_TOKEN}",
      appToken: "${SLACK_APP_TOKEN}",
      dmPolicy: "allowlist",
      allowFrom: ["U123MYSELF"],
      dm: { enabled: true },
      channels: {
        "#openclaw": { allow: true, requireMention: false },
      },
      streaming: { mode: "partial", nativeTransport: true },
      typingReaction: "hourglass_flowing_sand",
    },
  },

  bindings: [
    { agentId: "main", match: { channel: "slack" } },
  ],

  gateway: {
    mode: "local",
    port: 18789,
    bind: "loopback",
    auth: {
      mode: "token",
      token: "${OPENCLAW_GATEWAY_TOKEN}",
      allowTailscale: false,
    },
    controlUi: { enabled: true, basePath: "/openclaw" },
    reload: { mode: "hybrid", debounceMs: 300 },
    channelHealthCheckMinutes: 5,
    channelStaleEventThresholdMinutes: 30,
    channelMaxRestartsPerHour: 10,
  },
}
```

해설:
- `agents.defaults.skipBootstrap` 은 생략 → AGENTS.md 등 자동 부트스트랩 유지.
- `docs` 는 default 아님 + `allowAgents: []` — 외부에서 docs를 안 부름.
- `main.subagents.allowAgents: ["docs"]` — main이 `sessions_spawn({agentId:"docs", ...})` 가능.
- Slack native streaming + typing reaction 만 써서 최소한의 시각 피드백.
- gateway token 은 env var로만 — git 커밋 안전.

---

### 4.2 유즈케이스 2 — 팀장(B) + 도메인 실무(A1~A4), 각 A를 다른 Telegram 봇에 고정

목표:
- B는 Slack 하나, A1~A4는 각자 다른 Telegram 봇 (multi-account)
- B → A 과제 spawn (`sessions_spawn`)
- 공유 파일시스템 `~/.openclaw/shared/` — 01_core §4 패턴
- depth=2, B가 A를 호출하고 A가 필요시 자기 worker 를 한 번 더 spawn

```json5
// ~/.openclaw/openclaw.json (요지만)
{
  auth: {
    profiles: {
      "anthropic:default": { provider: "anthropic", mode: "api_key" },
    },
    order: { anthropic: ["anthropic:default"] },
  },

  session: {
    dmScope: "per-account-channel-peer",   // multi-account 권장
    maintenance: { mode: "enforce", pruneAfter: "30d", maxEntries: 500 },
    agentToAgent: { maxPingPongTurns: 5 },
  },

  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace-b",
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["anthropic/claude-opus-4-6"],
      },
      models: {
        "anthropic/claude-opus-4-6":   { alias: "opus" },
        "anthropic/claude-sonnet-4-6": { alias: "sonnet" },
        "anthropic/claude-haiku":      { alias: "haiku" },
      },
      subagents: {
        maxConcurrent: 8,
        maxChildrenPerAgent: 4,
        maxSpawnDepth: 2,
        archiveAfterMinutes: 60,
        runTimeoutSeconds: 1200,
        model: "anthropic/claude-haiku",   // 서브는 기본 Haiku
      },
      imageMaxDimensionPx: 900,
      heartbeat: { every: "30m", target: "last" },
    },
    list: [
      {
        id: "b", default: true,
        workspace: "~/.openclaw/workspace-b",
        subagents: { allowAgents: ["a1","a2","a3","a4"] },
      },
      { id: "a1", workspace: "~/.openclaw/workspace-a1",
        model: "anthropic/claude-sonnet-4-6",
        subagents: { allowAgents: ["a1"] } },       // 자기 worker spawn 허용
      { id: "a2", workspace: "~/.openclaw/workspace-a2",
        subagents: { allowAgents: ["a2"] } },
      { id: "a3", workspace: "~/.openclaw/workspace-a3",
        subagents: { allowAgents: ["a3"] } },
      { id: "a4", workspace: "~/.openclaw/workspace-a4",
        subagents: { allowAgents: ["a4"] } },
    ],
  },

  channels: {
    slack: {
      enabled: true,
      botToken: "${SLACK_BOT_TOKEN}",
      appToken: "${SLACK_APP_TOKEN}",
      allowFrom: ["U_TEAMLEAD"],
      dm: { enabled: true },
    },
    telegram: {
      enabled: true,
      defaultAccount: "a1_bot",     // default 라우팅 대상
      accounts: {
        a1_bot: { name: "A1 Bot", botToken: "${TG_A1_TOKEN}" },
        a2_bot: { name: "A2 Bot", botToken: "${TG_A2_TOKEN}" },
        a3_bot: { name: "A3 Bot", botToken: "${TG_A3_TOKEN}" },
        a4_bot: { name: "A4 Bot", botToken: "${TG_A4_TOKEN}" },
      },
    },
  },

  bindings: [
    { agentId: "b",  match: { channel: "slack" } },
    { agentId: "a1", match: { channel: "telegram", accountId: "a1_bot" } },
    { agentId: "a2", match: { channel: "telegram", accountId: "a2_bot" } },
    { agentId: "a3", match: { channel: "telegram", accountId: "a3_bot" } },
    { agentId: "a4", match: { channel: "telegram", accountId: "a4_bot" } },
  ],

  gateway: {
    mode: "local", port: 18789, bind: "loopback",
    auth: { mode: "token", token: "${OPENCLAW_GATEWAY_TOKEN}" },
    channelHealthCheckMinutes: 5,
    channelStaleEventThresholdMinutes: 30,
    channelMaxRestartsPerHour: 10,
  },
}
```

해설:
- `bindings[]` 에서 **accountId 단위로 에이전트 매핑** — 01_core §3 ARCHITECTURE 매핑 표 구현체.
- `allowAgents: ["a1"]` 자기 자신 지정 → A1 내부에서 worker 1단 더 spawn 가능 (depth 2).
- 서브 default 모델 Haiku 로 강등해 토큰 사다리.
- Slack `allowFrom` 은 팀장 U ID 하나만 → 다른 사람 DM 차단.

---

### 4.3 유즈케이스 3 — 비용 최적 (메인 Sonnet, 서브 Haiku, 이미지 축소, 세션 압축 공격적)

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["anthropic/claude-haiku"],
      },
      models: {
        "anthropic/claude-sonnet-4-6": { alias: "sonnet",
          params: { cacheRetention: "long" } },
        "anthropic/claude-haiku":      { alias: "haiku",
          params: { cacheRetention: "long" } },
      },
      imageMaxDimensionPx: 800,               // 기본 1200 → 800 (vision token 감소)
      thinkingDefault: "off",                  // 메인도 thinking 기본 off
      verboseDefault: "off",
      contextInjection: "continuation-skip",   // 이어지는 턴 bootstrap 재주입 skip
      contextLimits: {
        memoryGetMaxChars: 8000,
        toolResultMaxChars: 8000,
        postCompactionMaxChars: 1200,
      },
      startupContext: {
        enabled: true,
        dailyMemoryDays: 1,
        maxFileChars: 800,
        maxTotalChars: 1600,
      },
      heartbeat: {
        every: "2h",            // API-key면 30m default → 강제 연장
        isolatedSession: true,  // 100K → 2-5K 토큰
        lightContext: true,
        model: "anthropic/claude-haiku",
        ackMaxChars: 200,
      },
      contextPruning: {
        mode: "cache-ttl",
        ttl: "5m",
        keepLastAssistants: 2,
        softTrimRatio: 0.25,
        hardClearRatio: 0.4,
        minPrunableToolChars: 30000,
        softTrim: { maxChars: 3000, headChars: 1200, tailChars: 1200 },
        hardClear: { enabled: true },
      },
      compaction: {
        mode: "safeguard",
        reserveTokensFloor: 20000,
        model: "anthropic/claude-haiku",       // 요약도 Haiku로
        notifyUser: false,
        memoryFlush: { enabled: true, softThresholdTokens: 5000 },
      },
      subagents: {
        maxConcurrent: 4,
        maxChildrenPerAgent: 2,
        maxSpawnDepth: 1,
        archiveAfterMinutes: 30,
        runTimeoutSeconds: 600,
        model: "anthropic/claude-haiku",
        thinking: "off",
      },
    },
  },

  session: {
    dmScope: "per-channel-peer",
    reset: { mode: "daily", atHour: 4, idleMinutes: 90 },
    maintenance: {
      mode: "enforce",
      pruneAfter: "14d",                       // 30d → 14d
      maxEntries: 200,                         // 500 → 200
      rotateBytes: "5mb",
      resetArchiveRetention: false,            // archive 자체를 끔
      maxDiskBytes: "200mb",
      highWaterBytes: "150mb",
    },
  },

  messages: {
    queue: { mode: "collect", debounceMs: 1500, cap: 10, drop: "summarize" },
    inbound: { debounceMs: 3000 },             // rapid 메시지 배치 강하게
  },
}
```

해설:
- `imageMaxDimensionPx: 800` — 가장 큰 비용 절감 지점. 01_core §6 토큰 사다리.
- `subagents.model: "anthropic/claude-haiku"` — **실제 토큰 사다리 구현 지점**.
- `contextInjection: "continuation-skip"` + `startupContext` 축소 — 매 턴 재주입 줄이기.
- `compaction.model` 까지 Haiku — 요약 자체 비용도 절약.
- `maintenance.pruneAfter: "14d"` + `resetArchiveRetention: false` — 디스크/DB 가뜬하게.

---

### 4.4 유즈케이스 4 — ACP로 Codex 붙이기 (permissionMode approve-all, Discord thread 바인딩)

```json5
{
  acp: {
    enabled: true,
    dispatch: { enabled: true },
    backend: "acpx",
    defaultAgent: "codex",
    allowedAgents: ["codex", "claude", "gemini"],
    maxConcurrentSessions: 6,
    stream: {
      coalesceIdleMs: 300,
      maxChunkChars: 1200,
      deliveryMode: "live",
    },
    runtime: {
      ttlMinutes: 60,           // idle 1h 후 워커 정리
    },
  },

  plugins: {
    enabled: true,
    entries: {
      acpx: {
        enabled: true,
        config: {
          // command / expectedVersion 은 기본(plugin-local pinned) 유지
          timeoutSeconds: 180,                   // Gemini CLI 대비 길게
          permissionMode: "approve-all",         // 자동화용
          nonInteractivePermissions: "deny",     // fail → deny (crash 방지)
          pluginToolsMcpBridge: false,           // 기본값 유지
        },
      },
    },
  },

  session: {
    threadBindings: { enabled: true, idleHours: 24, maxAgeHours: 0 },
  },

  agents: {
    list: [
      {
        id: "codex",
        workspace: "~/.openclaw/workspace-codex",
        runtime: {
          type: "acp",
          acp: {
            agent: "codex",
            backend: "acpx",
            mode: "persistent",
            cwd: "/home/nini/Projects/main-repo",
          },
        },
      },
    ],
  },

  channels: {
    discord: {
      enabled: true,
      token: "${DISCORD_BOT_TOKEN}",
      threadBindings: {
        enabled: true,
        idleHours: 24,
        maxAgeHours: 0,
        spawnAcpSessions: true,           // thread 자동 생성/바인딩 허용
      },
    },
  },

  bindings: [
    // 특정 채널을 Codex 에 persistent 바인딩
    {
      type: "acp",
      agentId: "codex",
      match: {
        channel: "discord",
        accountId: "default",
        peer: { kind: "channel", id: "222222222222222222" },
      },
      acp: { mode: "persistent", label: "codex-main",
             cwd: "/home/nini/Projects/main-repo" },
    },
    // 나머지는 보통 라우팅
    { type: "route", agentId: "main", match: { channel: "discord", accountId: "default" } },
  ],
}
```

해설:
- **`permissionMode: "approve-all"` + `nonInteractivePermissions: "deny"`** — 01_core §6, ACP docs 원문 경고 그대로. 자동화에 필수.
- `channels.discord.threadBindings.spawnAcpSessions: true` — 스레드 spawn 필수 플래그.
- `runtime.ttlMinutes: 60` — idle 1h로 짧게 유지 (기본 120).
- Route 바인딩은 `type: "route"` 로 명시해두는 편이 디버깅 쉬움 (type 생략 시 route).

---

### 4.5 유즈케이스 5 — 고보안 (per-agent sandbox all, workspaceAccess none, 최소 도구, shallow spawn)

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      sandbox: {
        mode: "all",
        backend: "docker",
        scope: "agent",
        workspaceAccess: "none",
        workspaceRoot: "~/.openclaw/sandboxes",
        docker: {
          image: "openclaw-sandbox:bookworm-slim",
          workdir: "/workspace",
          readOnlyRoot: true,
          tmpfs: ["/tmp", "/var/tmp", "/run"],
          network: "none",                   // 기본 egress 차단
          user: "1000:1000",
          capDrop: ["ALL"],
          pidsLimit: 128,
          memory: "512m",
          memorySwap: "1g",
          cpus: 1,
          ulimits: { nofile: { soft: 512, hard: 1024 }, nproc: 128 },
        },
        browser: { enabled: false },
        prune: { idleHours: 12, maxAgeDays: 3 },
      },
      subagents: {
        maxConcurrent: 3,
        maxChildrenPerAgent: 2,
        maxSpawnDepth: 1,          // 최소
        archiveAfterMinutes: 30,
        runTimeoutSeconds: 300,
      },
    },
    list: [
      {
        id: "public",
        default: true,
        workspace: "~/.openclaw/workspace-public",
        tools: {
          profile: "messaging",
          allow: [
            "sessions_list", "sessions_history", "sessions_send",
            "sessions_spawn", "session_status",
          ],
          deny: [
            "read", "write", "edit", "apply_patch",
            "exec", "process", "browser", "canvas",
            "nodes", "cron", "gateway", "image",
          ],
          elevated: { enabled: false },
        },
        sandbox: {
          mode: "all",
          scope: "agent",
          workspaceAccess: "none",
        },
      },
    ],
  },

  tools: {
    profile: "minimal",
    deny: ["browser", "canvas", "nodes", "gateway"],
    elevated: { enabled: false },
    loopDetection: {
      enabled: true,
      historySize: 30,
      warningThreshold: 10,
      criticalThreshold: 20,
      globalCircuitBreakerThreshold: 30,
    },
    sandbox: {
      tools: {
        allow: ["sessions_list","sessions_history","sessions_send","session_status"],
        deny:  ["browser","canvas","nodes","cron","gateway"],
      },
    },
  },

  gateway: {
    mode: "local",
    port: 18789,
    bind: "loopback",
    auth: {
      mode: "token",
      token: "${OPENCLAW_GATEWAY_TOKEN}",
      rateLimit: {
        maxAttempts: 5,
        windowMs: 60000,
        lockoutMs: 600000,
        exemptLoopback: false,   // localhost 도 브루트 포스 감시
      },
      allowTailscale: false,
    },
    controlUi: {
      enabled: true,
      basePath: "/openclaw",
      allowInsecureAuth: false,
    },
    tools: {
      deny: ["browser","canvas","exec","process","write","edit","apply_patch"],
    },
  },

  commands: {
    native: "auto",
    text: true,
    bash: false,          // ! 쉘 차단
    config: false,        // /config 차단 (채팅에서 config 못 건드림)
    mcp: false,
    plugins: false,
    debug: false,
    restart: false,
    ownerAllowFrom: ["slack:UADMIN"],
    useAccessGroups: true,
  },
}
```

해설:
- `sandbox.mode: "all"` + `scope: "agent"` + `workspaceAccess: "none"` = **메시지만 가능**한 고립 에이전트.
- Docker `network: "none"` — 외부 egress 차단.
- `maxSpawnDepth: 1` — 체인 제한.
- `tools.elevated.enabled: false` — host shell escape 원천 차단.
- `commands.bash/config/mcp/plugins/debug/restart: false` — 채팅에서 위험 명령 전부 차단.
- `gateway.auth.rateLimit.exemptLoopback: false` — 로컬 브루트 포스도 감시.

---

### 4.6 유즈케이스 6 — 다채널 팀 (Slack + Telegram + Discord 동시, accountId 분리, 채널별 모델 핀)

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace-shared",
      model: { primary: "anthropic/claude-sonnet-4-6" },
      models: {
        "anthropic/claude-opus-4-6":   { alias: "opus" },
        "anthropic/claude-sonnet-4-6": { alias: "sonnet" },
        "openai/gpt-5.4":              { alias: "gpt" },
        "openai/gpt-5.4-mini":         { alias: "gpt-mini" },
      },
    },
    list: [
      { id: "personal", default: true, workspace: "~/.openclaw/workspace-personal" },
      { id: "work",     workspace: "~/.openclaw/workspace-work" },
      { id: "ops",      workspace: "~/.openclaw/workspace-ops" },
    ],
  },

  channels: {
    defaults: {
      groupPolicy: "allowlist",
      contextVisibility: "allowlist_quote",
    },
    modelByChannel: {
      // Discord의 운영 채널은 Sonnet, 사내 일반채널은 GPT mini로
      discord: {
        "333333333333333333": "anthropic/claude-sonnet-4-6",
        "444444444444444444": "openai/gpt-5.4-mini",
      },
    },
    slack: {
      enabled: true,
      botToken: "${SLACK_BOT_TOKEN}",
      appToken: "${SLACK_APP_TOKEN}",
      accounts: {
        work:  { botToken: "${SLACK_WORK_BOT_TOKEN}", appToken: "${SLACK_WORK_APP_TOKEN}" },
      },
      dm: { enabled: true },
      channels: {
        "#team-work": { allow: true, requireMention: true },
      },
      slashCommand: { enabled: true, name: "openclaw", sessionPrefix: "slack:slash", ephemeral: true },
    },
    telegram: {
      enabled: true,
      accounts: {
        personal: { botToken: "${TG_PERSONAL_TOKEN}" },
        ops:      { botToken: "${TG_OPS_TOKEN}" },
      },
      defaultAccount: "personal",
    },
    discord: {
      enabled: true,
      token: "${DISCORD_BOT_TOKEN}",
      guilds: {
        "111111111111111111": {
          slug: "work-guild",
          requireMention: true,
          channels: {
            "333333333333333333": { allow: true, requireMention: true },
            "444444444444444444": { allow: true, requireMention: false },
          },
        },
      },
    },
  },

  bindings: [
    // Slack 기본 = personal
    { agentId: "personal", match: { channel: "slack", accountId: "default" } },
    // Slack work account = work agent
    { agentId: "work",     match: { channel: "slack", accountId: "work" } },

    // Telegram 기본(personal account) = personal agent
    { agentId: "personal", match: { channel: "telegram", accountId: "personal" } },
    // Telegram ops account = ops agent
    { agentId: "ops",      match: { channel: "telegram", accountId: "ops" } },

    // Discord guild 단위는 peer 매칭으로 세분화 가능; 여기선 default=personal
    { agentId: "personal", match: { channel: "discord" } },
  ],

  session: {
    dmScope: "per-account-channel-peer",        // multi-account 권장
    threadBindings: { enabled: true, idleHours: 24, maxAgeHours: 0 },
  },

  gateway: {
    mode: "local",
    port: 18789,
    bind: "loopback",
    auth: { mode: "token", token: "${OPENCLAW_GATEWAY_TOKEN}" },
    channelHealthCheckMinutes: 5,
    channelStaleEventThresholdMinutes: 30,
    channelMaxRestartsPerHour: 10,
  },
}
```

해설:
- `channels.<x>.accounts.<id>` 로 account-scoped credential.
- `bindings[].match.accountId` 로 account → agent 매핑.
- `channels.modelByChannel.discord.<channelId>` 로 **채널 단위 모델 핀** (세션이 `/model` 로 override 안 해둔 동안만 적용).
- `dmScope: "per-account-channel-peer"` — 같은 사람이 Slack work/personal, Telegram personal/ops 에서 동시에 써도 세션 안 섞임.

---

## 5. 설정 변경 절차 (git → doctor → hot reload / restart)

### 5.1 표준 절차

```bash
# 1) 수정 전 반드시 현 상태 스냅샷
cd ~/.openclaw
git add -A && git commit -m "pre-change snapshot"

# 2) 설정 편집
${EDITOR:-vi} ~/.openclaw/openclaw.json
# 또는 한 줄 수정:
openclaw config set agents.defaults.heartbeat.every "2h"

# 3) 스키마 검증
openclaw doctor
# 필요시:
openclaw doctor --fix   # 자동 수리 (unknown keys 삭제 등)

# 4) hot reload 자동 적용을 기다리거나, 재시작 카테고리 변경이면 직접:
openclaw gateway restart
# 또는 RPC (제한: 60s 내 3회)
openclaw gateway call config.patch --params '{ "raw": "...", "baseHash": "<hash>" }'

# 5) 헬스 체크
openclaw health --json
openclaw status --deep

# 6) 정상이면 커밋, 아니면 revert
git commit -am "config: heartbeat 2h"
#  — or —
git revert --no-edit HEAD && openclaw gateway restart
```

### 5.2 hot reload vs restart 판별표 (docs 기반)

Hot reload 로 반영:
- `channels.*`, `web`, `agent`/`agents`/`models`/`routing`
- `hooks`, `cron`, `agent.heartbeat`
- `session`, `messages`
- `tools`, `browser`, `skills`, `audio`, `talk`
- `ui`, `logging`, `identity`, `bindings`

Restart 필요:
- `gateway.*` (port, bind, auth, tailscale, TLS, HTTP)
- `discovery`, `canvasHost`, `plugins`

예외: `gateway.reload`, `gateway.remote` 는 restart 안 걸림.

### 5.3 RPC 경로

- `config.schema.lookup` — 특정 경로의 shallow schema + 직계 자식 요약. patch 전 검증용.
- `config.get` — 현재 스냅샷 + `hash`.
- `config.patch` — JSON merge patch (null=삭제, 배열=replace). `baseHash` 필수.
- `config.apply` — 전체 교체. `baseHash` (config 존재 시 필수). 위험하니 거의 쓰지 말 것.
- `update.run` — self-update + restart.

모두 `deviceId+clientIp` 당 60초에 3회 제한. 초과 시 `UNAVAILABLE` + `retryAfterMs`. Restart 요청은 pending 중이면 coalesce + restart 사이클 간 30초 쿨다운.

### 5.4 부팅 실패 복구

- 부팅 실패 시 **진단 커맨드만** 동작: `openclaw doctor`, `logs`, `health`, `status`.
- `openclaw doctor --fix` 로 unknown keys 제거 등 자동 수리 시도.
- 그래도 안 되면 `git revert HEAD && openclaw gateway restart`.

### 5.5 주의사항 요약

- **auth-profiles.json, `~/.openclaw/credentials/`** — git 커밋 금지.
- `gateway.auth.token` 과 `hooks.token` 은 **다른 값** 필수.
- `hooks.path` 는 `/` 불가 — `/hooks` 등 서브패스.
- `sandbox.docker.network: "host"` 는 금지, `"container:<id>"` 는 `dangerouslyAllowContainerNamespaceJoin: true` 명시 필요.
- `${VAR}` 이 빈 값이면 **config load 실패** = 게이트웨이 부팅 실패.
- Non-loopback bind (`lan`/`tailnet`/`custom`) 이면 **auth 필수** — onboarding 이 token 자동 생성.
- Telegram `tokenFile` 은 **symlink 거부** (regular file only).
- Multi-account 에서 account 추가 시 기존 single-account 설정은 `openclaw doctor --fix` 가 promote.
- ACP 자동화: `permissionMode=approve-all` + `nonInteractivePermissions=deny` **둘 다 필요**. 기본 `approve-reads`/`fail` 은 write/exec 권한 프롬프트에서 세션 크래시 유발.
- `contextPruning` 은 Anthropic 은 자동 ON. 명시적 값 설정 시 OpenClaw가 덮어쓰지 않음 — 끄고 싶으면 `mode: "off"` 명시.
- Plugin config 변경 → restart.
- `$include` 경로는 top-level config dir 안에 있어야 함. `../` 로 바깥 접근 금지 (resolve 결과 기준).

---

_끝._
