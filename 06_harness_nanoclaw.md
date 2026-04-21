# nanoclaw 하네스 완전 레퍼런스

> 대상 저장소: `jj-nini/nanoclaw` (`qwibitai/nanoclaw`의 fork, `v1.2.52`, default branch `main`)
> 표기 원칙: 명령·설정 키·파일명은 원문 그대로. 추측 금지 — 소스에 근거가 없는 항목은 "미명시(소스 확인 불가)" 표기.

---

## 1. 설치·부팅

### 1.1 요구 사항 (README / docs/REQUIREMENTS.md)
- OS: macOS, Linux, 또는 Windows (WSL2 경유)
- Node.js 20 이상 (`package.json`의 `engines.node: ">=20"`)
- Claude Code CLI (`claude.ai/download`)
- 컨테이너 런타임:
  - macOS: Apple Container 또는 Docker
  - Linux/WSL2: Docker
- Python 3.8 이상 (`claw` CLI 사용 시)
- 주요 npm 의존성:
  - `@onecli-sh/sdk ^0.2.0` — OneCLI Agent Vault SDK
  - `better-sqlite3 11.10.0` — SQLite 바인딩
  - `cron-parser 5.5.0` — 스케줄러
- devDependencies: `typescript ^5.7.0`, `tsx ^4.19.0`, `vitest ^4.0.18`, `eslint ^9.35.0`, `prettier ^3.8.1`, `husky ^9.1.7`

### 1.2 최초 클론·실행 (README Quick Start)
```bash
gh repo fork qwibitai/nanoclaw --clone
cd nanoclaw
claude
```
Claude Code CLI 안에서 `/setup` 실행 (일반 터미널 X).

### 1.3 `/setup` 대화형 플로우 (`.claude/skills/setup/SKILL.md`)

**단계 0. Git & Fork 구성**
- `git remote -v`로 확인
- Case A: `origin`이 `qwibitai/nanoclaw` → fork 권장 AskUserQuestion. Fork 선택 시:
  ```bash
  git remote rename origin upstream
  git remote add origin https://github.com/<user>/nanoclaw.git
  git push --force origin main
  ```
- Case B: `origin`=fork, `upstream` 없음 → `git remote add upstream https://github.com/qwibitai/nanoclaw.git`
- Case C: 둘 다 존재 → 진행

**단계 1. Bootstrap** (`bash setup.sh`)
- Node.js 20+ 확인(`NODE_OK`), `npm ci` (실패 시 `node_modules` 삭제 재시도)
- `better-sqlite3` 네이티브 로드 검증(`NATIVE_OK`)
- 빌드 도구 확인(`HAS_BUILD_TOOLS`): macOS `xcode-select -p`, Linux `gcc`+`make`
- `PLATFORM`(macos/linux), `IS_WSL`, `IS_ROOT` 감지

**단계 2. Environment** (`npx tsx setup/index.ts --step environment`)
- 기존 인증(`store/auth/`)·등록 그룹 감지
- OpenClaw 설치 검색(`~/.openclaw`, `~/.clawdbot`) → 발견 시 `/migrate-from-openclaw` 제안

**단계 2a. Timezone** (`--step timezone`)
- IANA TZ 자동 감지, 실패 시 AskUserQuestion

**단계 3. Container Runtime**
- 3a: Docker vs Apple Container (macOS) 선택
- 3b: Apple Container 선택 시 `grep -q "CONTAINER_RUNTIME_BIN = 'container'" src/container-runtime.ts` → 필요하면 `/convert-to-apple-container`
- 3c: `--step container -- --runtime <chosen>`으로 빌드·테스트

**단계 4. Credential System**
- 4a (Docker): OneCLI 설치
  ```bash
  curl -fsSL onecli.sh/install | sh
  curl -fsSL onecli.sh/cli/install | sh
  ```
  PATH에 `~/.local/bin` 추가, `onecli config set api-host ${ONECLI_URL}`, `.env`에 `ONECLI_URL` 기록, `onecli secrets create --name Anthropic --type anthropic --value <token> --host-pattern api.anthropic.com`
- 4b (Apple Container): `.env`에 `CLAUDE_CODE_OAUTH_TOKEN` 또는 `ANTHROPIC_API_KEY` 직접. `apple-container` 브랜치는 네이티브 credential proxy 포함 — `/use-native-credential-proxy` 호출 금지

**단계 5. Channels** — 멀티셀렉트 후 각 스킬 위임:
`/add-whatsapp`, `/add-telegram`, `/add-slack`, `/add-discord`. 각 스킬이 병합·인증·등록 → `npm install && npm run build`

**단계 6. Mount Allowlist** (`--step mounts`)
- `--empty`: 빈 allowlist
- `--json '<json>'`: 경로·권한 포함 JSON
- stdin 입력 가능

**단계 7. Start Service** (`--step service`)
- 구동 중이면 unload 먼저
- macOS launchd, Linux systemd(user), WSL 비 systemd fallback(`start-nanoclaw.sh`)
- `DOCKER_GROUP_STALE=true` 대응: `sudo setfacl -m u:$(whoami):rw /var/run/docker.sock` + systemd drop-in

**단계 8. Verify** — SERVICE, CREDENTIALS, CHANNEL_AUTH, REGISTERED_GROUPS, MOUNT_ALLOWLIST

**단계 9. Diagnostics** — `.claude/skills/setup/diagnostics.md` 읽고 점검

### 1.4 최초 컨테이너 빌드 (`container/build.sh`)
```bash
IMAGE_NAME="nanoclaw-agent"
TAG="${1:-latest}"
CONTAINER_RUNTIME="${CONTAINER_RUNTIME:-docker}"
${CONTAINER_RUNTIME} build -t "${IMAGE_NAME}:${TAG}" .
```
Dockerfile(`node:22-slim` 기반) 내용:
- Chromium + 폰트(libnss3, libgbm1, liberation, noto-cjk, noto-color-emoji)
- `agent-browser`, `@anthropic-ai/claude-code` 글로벌 설치
- `/app`에 `agent-runner/` COPY → `npm install` + `npm run build`
- 워크스페이스: `/workspace/{group,global,extra,ipc/{messages,tasks,input}}`
- entrypoint: stdin JSON 받아 `node /tmp/dist/index.js < /tmp/input.json`
- `USER node` (uid 1000), `WORKDIR /workspace/group`
- `ENV AGENT_BROWSER_EXECUTABLE_PATH=/usr/bin/chromium`, `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH=/usr/bin/chromium`

### 1.5 디렉토리 구조 생성 순서 (`src/index.ts` + SPEC.md)
1. `initDatabase()` — `store/messages.db` 생성/마이그레이션
2. `loadState()` — `registered_groups`, `sessions`, `router_state` 로드
3. 채널 연결 루프 — 등록된 팩토리 중 자격증명 있는 것만 인스턴스화 후 `connect()`
4. `ensureContainerRuntimeRunning()` + `cleanupOrphans()`
5. 스케줄러 루프, IPC 워처, `GroupQueue` + `processGroupMessages`
6. 메시지 폴링 루프
7. 그룹 등록 시 `groups/<folder>/logs/` + CLAUDE.md 템플릿 복사 (main: `groups/main/CLAUDE.md`, 외: `groups/global/CLAUDE.md`, `# Andy` → `# ${ASSISTANT_NAME}` 치환)

### 1.6 OneCLI Agent Vault 초기화
- `/setup` 4a에서 수행 또는 `/init-onecli` 단독
- `/init-onecli`: 기존 설치·시크릿 확인 → 네이티브 proxy 사용 중이면 경고 → `package.json` `@onecli-sh/sdk` 검증 → 설치·설정·시크릿 마이그레이션
- `src/index.ts`에서 `new OneCLI({ url: ONECLI_URL })`. 그룹 등록 시 `ensureOneCLIAgent(jid, group)`이 `{name, identifier: group.folder.toLowerCase().replace(/_/g, '-')}`로 best-effort 에이전트 생성

**참조**: `README.md`, `docs/{REQUIREMENTS,SPEC}.md`, `.claude/skills/setup/{SKILL,diagnostics}.md`, `.claude/skills/init-onecli/SKILL.md`, `setup.sh`, `setup/*.ts`, `container/{Dockerfile,build.sh,agent-runner/src/*}`

---

## 2. CLI 명령어

### 2.1 `claw` (Python CLI, `.claude/skills/claw/scripts/claw`)

Python 3.8+. `/claw` 스킬 실행으로 설치 — `scripts/claw` 복사 후 `~/bin/claw` 심볼릭 링크 + PATH 추가.

**사용법**: `claw [옵션] [PROMPT]`

| 플래그 | 설명 |
|---|---|
| `prompt` (positional) | 전송할 프롬프트 |
| `-g, --group NAME` | 그룹 이름/폴더 퍼지 매칭 |
| `-j, --jid JID` | chat JID 정확 매칭 |
| `-s, --session ID` | 재개할 세션 ID |
| `-p, --pipe` | stdin에서 프롬프트 읽기 (positional prefix 결합 가능) |
| `--runtime {docker,container}` | 런타임 강제 |
| `--image IMG` | 컨테이너 이미지 (기본 `nanoclaw-agent:latest`) |
| `--list-groups` | 등록 그룹 표시 후 종료 |
| `--raw` | 원시 JSON 출력 |
| `--timeout SECS` | 응답 대기 초 (기본 300) |
| `-v, --verbose` | cmd·payload(redact)·stdout·rc 출력 |

**동작**:
1. `NANOCLAW_DIR` env 또는 스크립트 위치로 install 디렉토리 자동 감지
2. `store/messages.db`의 `registered_groups`에서 그룹 조회
3. `.env`에서 5개 시크릿만 추출: `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, `OLLAMA_HOST`
4. 런타임 자동 감지: `container` → `docker`
5. 마운트 구성 (`build_mounts`):
   - main 그룹이면 `${NANOCLAW_DIR}:/workspace/project` (ro)
   - `groups/<folder>:/workspace/group` (rw)
   - `data/sessions/<folder>/.claude:/home/node/.claude` (rw)
   - `data/ipc/<folder>:/workspace/ipc` (rw)
   - `data/sessions/<folder>/agent-runner-src:/app/src` (존재 시, rw) — 호스트 코드 핫 스왑
6. stdin JSON: `{prompt, chatJid, isMain, secrets, groupFolder?, sessionId?, resumeAt:"latest"}`
7. stdout 센티넬 `---NANOCLAW_OUTPUT_START---\n...\n---NANOCLAW_OUTPUT_END---` 파싱

**종료**: 센티넬 수신 시 즉시 `proc.terminate()` + 5초 후 `kill`. 타임아웃 시 강제 종료.

### 2.2 npm scripts (`package.json`)
| script | 명령 |
|---|---|
| `build` | `tsc` |
| `start` | `node dist/index.js` |
| `dev` | `tsx src/index.ts` |
| `typecheck` | `tsc --noEmit` |
| `format` / `format:fix` / `format:check` | `prettier --write/check "src/**/*.ts"` |
| `prepare` | `husky` |
| `setup` | `tsx setup/index.ts` |
| `auth` | `tsx src/whatsapp-auth.ts` |
| `lint` / `lint:fix` | `eslint src/` |
| `test` / `test:watch` | `vitest run` / `vitest` |

`"bin"` 엔트리는 **미명시**. `"main": "dist/index.js"`, `"type": "module"`.

### 2.3 `src/index.ts` 엔트리 인자
Node 프로세스는 CLI 인자를 직접 파싱하지 않음 — 환경변수·`.env`로 구동. `container/agent-runner/src/index.ts`는 stdin JSON 받아 실행되는 컨테이너 엔트리.

### 2.4 `setup/index.ts`
```
npx tsx setup/index.ts --step <step> [-- <args>]
```
step: `timezone | environment | container | groups | register | mounts | service | verify`

**참조**: `.claude/skills/claw/{SKILL.md,scripts/claw}`, `package.json`, `src/index.ts`, `setup/index.ts`

---

## 3. 슬래시 커맨드 — 전체 (32 파일 스킬 + 4 컨테이너 스킬)

저장소 `.claude/skills/` 하위 **32개** 디렉토리. 각 `SKILL.md` frontmatter(`name`, `description`, 때로 `triggers`/`allowed-tools`).

### 3.1 채널 추가 (feature, 브랜치 머지형)

#### `/add-whatsapp`
- 기존 채널 병행 가능
- Phase 1: `store/auth/` 존재/HEADLESS 감지. 인증 방식 AskUserQuestion (pairing / browser QR / 터미널 QR)
- Phase 2: `git remote add whatsapp https://github.com/qwibitai/nanoclaw-whatsapp.git` → `git fetch whatsapp main` → `git merge whatsapp/main` (충돌 시 `package-lock.json`은 `--theirs`)
- 변경: `src/channels/whatsapp.ts`(+테스트), `src/channels/index.ts` barrel `import './whatsapp.js'`, `@whiskeysockets/baileys`, `.env.example`
- Phase 3: `npm run auth` 또는 QR/pairing. 이후 그룹 등록
- 결과물: `src/channels/whatsapp.ts`, `store/auth/creds.json`

#### `/add-telegram`
- Bot token 수집 → `git remote add telegram https://github.com/qwibitai/nanoclaw-telegram.git` → merge `telegram/main`
- 변경: `src/channels/telegram.ts`(+grammy mock 테스트), barrel, `grammy`, `TELEGRAM_BOT_TOKEN`

#### `/add-telegram-swarm`
- 사전: `/add-telegram`. `src/telegram.ts` 존재 필수
- Agent Swarm — 서브에이전트별 Telegram bot identity 배정
- @BotFather로 3-5 bot 생성 (예: `myproject_swarm_1_bot`), Group Privacy `Off`
- MCP `send_message`의 `sender` 파라미터로 역할 지정 → 라운드로빈 봇 배정, `setMyName`으로 이름 변경

#### `/add-slack`
- Socket Mode. `git remote add slack https://github.com/qwibitai/nanoclaw-slack.git` → merge
- 변경: `src/channels/slack.ts`(+46 테스트), `@slack/bolt`, `SLACK_BOT_TOKEN`·`SLACK_APP_TOKEN`

#### `/add-discord`
- `git remote add discord https://github.com/qwibitai/nanoclaw-discord.git` → merge
- 변경: `src/channels/discord.ts`(+discord.js mock 테스트), `discord.js`, `DISCORD_BOT_TOKEN`

#### `/add-gmail`
- 두 모드: Tool-only(읽기/보내기/검색/초안) 또는 Full channel
- GCP OAuth → `git remote add gmail https://github.com/qwibitai/nanoclaw-gmail.git` → merge
- 변경: `src/channels/gmail.ts`, `@gongrzhe/server-gmail-autoauth-mcp` MCP 서버, `~/.gmail-mcp` 마운트, `googleapis`

#### `/add-emacs`
- Emacs (Doom/Spacemacs/vanilla 27.1+) 채널. 로컬 HTTP bridge — bot token 불필요
- `nanoclaw-chat` 버퍼 (`C-c n c` / `SPC N c`), `nanoclaw-org-send` org-mode
- `skill/emacs` 브랜치 머지. 변경: `src/channels/emacs.ts`

#### `/add-signal`
- **`.claude/skills/`에 존재하지 않음** — RFS(Request for Skills) 대기. 컨트리뷰션 필요

### 3.2 채널 확장 (WhatsApp 기반)

#### `/add-voice-transcription`
- 사전: `/add-whatsapp`. OpenAI Whisper API
- `whatsapp/skill/voice-transcription` 병합. 변경: `src/transcription.ts`, WhatsApp 음성 자동 전사 `[Voice: <transcript>]`, `openai`, `OPENAI_API_KEY`

#### `/use-local-whisper`
- 전제: `/add-voice-transcription` 적용
- OpenAI → 로컬 `whisper-cpp` (Homebrew `whisper-cpp`, 바이너리 `whisper-cli`) + `ffmpeg`
- GGML 모델: `data/models/ggml-base.bin`(148MB) ~ `ggml-medium.bin`(1.5GB)
- macOS Apple Silicon 권장. WhatsApp 전용

#### `/add-image-vision`
- 전제: WhatsApp. `sharp` 리사이즈 → base64 multimodal
- `whatsapp/skill/image-vision` 병합. 변경: `src/image.ts`(+8 테스트), `sharp`, `container/agent-runner/src/index.ts` 이미지 블록 지원

#### `/add-pdf-reader`
- 전제: WhatsApp. `poppler-utils`(`pdftotext`, `pdfinfo`)
- 첨부 PDF 자동 다운로드. 변경: `container/skills/pdf-reader/` + CLI 스크립트, Dockerfile `poppler-utils`, WhatsApp handler

#### `/add-reactions`
- 전제: WhatsApp. 이모지 리액션 수/저/송
- 변경: `src/status-tracker.ts` (전진 전용 이모지 상태머신 + 재시도·영속화), `scripts/migrate-reactions.ts` (DB 마이그레이션, `reactions` 테이블 composite PK+index), `react_to_message` MCP tool, `container/skills/reactions/SKILL.md`

### 3.3 모델·기능 추가

#### `/add-ollama-tool`
- 로컬 Ollama를 컨테이너 MCP 도구로 노출
- 기본: `ollama_list_models`, `ollama_generate`
- `OLLAMA_ADMIN_TOOLS=true`로 관리 도구: `ollama_pull_model`, `ollama_delete_model`, `ollama_show_model`, `ollama_list_running`
- 사전: `ollama list` 가능, 모델 1+ (`gemma3:1b` / `llama3.2` / `qwen3-coder:30b` 추천)
- `upstream/skill/ollama-tool` 병합 → `container/agent-runner/src/ollama-mcp-stdio.ts`

#### `/add-parallel`
- Parallel AI (platform.parallel.ai) MCP
- Quick Search(무료) / Deep Research(권한 요청) / Non-blocking 스케줄러 폴링
- `.env` `PARALLEL_API_KEY`. SKILL.md frontmatter 없음 — 첫 줄 "# Add Parallel AI Integration"

#### `/add-compact`
- Claude Agent SDK `/compact` 세션 명령 포워딩 → 장기 세션 컨텍스트 압축
- main 그룹 또는 신뢰 sender 전용 (`src/session-commands.ts` 권한 체크)
- `upstream/skill/compact` 병합. 세션 ID는 SDK `init` 메시지에서 신규 발급 → orchestrator에 `newSessionId` 전달

#### `/add-karpathy-llm-wiki`
- Karpathy LLM Wiki 패턴을 그룹 워크스페이스에 설치
- 3-layer: `sources/`(원본), `wiki/`(편집된 지식), 스키마
- 3 operations: ingest / query / lint
- `${CLAUDE_SKILL_DIR}/llm-wiki.md` 먼저 읽기
- 그룹 선택 → 디렉토리 생성 → `container/skills/wiki/SKILL.md` 맞춤 작성 → 그룹 CLAUDE.md에 wiki 섹션
- 소스 종류에 따라 `/add-image-vision`, `/add-pdf-reader`, `/add-voice-transcription` 요구 판단

#### `/add-macos-statusbar`
- macOS 메뉴바 상태 인디케이터 (AppKit, Swift). 볼트 아이콘 + 녹/적 점 + Start/Stop/Restart
- 사전: `which swiftc`. macOS 전용
- `swiftc -O -o dist/statusbar "${CLAUDE_SKILL_DIR}/add/src/statusbar.swift"`, `launchctl com.nanoclaw.statusbar`
- macOS Sequoia+ quarantine 제거

### 3.4 운영(Operational) 스킬 (main 상주, 지시서 전용)

#### `/customize`
- 인터랙티브 기능 추가/변경. AskUserQuestion으로 의도 파악
- 매핑: 채널 추가 → `/add-*`, MCP 통합 → `src/container-runner.ts`, 트리거 변경 → `src/config.ts`
- 참고: `src/index.ts`, `src/channels/whatsapp.ts`, `src/ipc.ts`, `src/router.ts`, `src/types.ts`, `src/config.ts`, `src/db.ts`, `src/whatsapp-auth.ts`, `groups/CLAUDE.md`

#### `/debug`
- 컨테이너/인증/마운트 진단
- 로그 위치: `logs/nanoclaw.log`, `logs/nanoclaw.error.log`, `groups/<folder>/logs/container-*.log`, `~/.claude/projects/`
- `LOG_LEVEL=debug`
- 체크리스트: 종료 코드 1(인증 누락/루트 실행), env 누락(`-i` stdin 모드에서 `-e` 무효), 마운트(Docker `-v` vs Apple Container `--mount`), 세션 경로 `/home/node/.claude/` 일관성

#### `/update-nanoclaw`
- upstream 업데이트 병합. 프리플라이트: 깨끗한 트리 + `upstream` 리모트
- 백업: `backup/pre-update-<hash>-<timestamp>` 브랜치+태그
- preview: `git log`, `git diff` → 변경 분류
- paths: `merge` / `cherry-pick` / `rebase` / `abort`
- dry-run conflict, 충돌 해결, `npm run build` + `npm test`
- CHANGELOG의 `[BREAKING]` 탐지 → 마이그레이션 스킬 호출
- 롤백: `git reset --hard <tag>`

#### `/update-skills`
- 이전 병합 `skill/*` 브랜치 새 커밋 탐지
- `git merge-base`로 HEAD ↔ `upstream/skill/<name>` 비교
- 선택적 재병합 + build + test

#### `/migrate-nanoclaw`
- 사용자 커스터마이즈를 재연 가능 마이그레이션 가이드로 추출 → upstream clean checkout 재적용
- Phase 1 Extract / Phase 2 Upgrade. Tier 1 lightweight → `/update-nanoclaw` 권장
- 원칙: dirty tree 금지, 백업 브랜치+태그, 워크트리 검증, `groups/`·`store/`·`data/`·`.env` 건드리지 않음
- 하위 haiku 에이전트로 exploration 병렬화, 절대 경로 강제 (`cd /absolute/.upgrade-worktree && ...`)

#### `/migrate-from-openclaw`
- OpenClaw(Clawdbot) 감지(`~/.openclaw`, `~/.clawdbot`) → identity/자격증명/크론/설정 이전
- `migration-state.md`를 재시작·컴팩션 방어용 single source of truth
- Phase 0 Discovery → Phase 7. 자격증명 첫 4 + `...` + 마지막 4자 마스킹
- 도우미: `scripts/discover-openclaw.ts`, `extract-channel-credentials.ts`, `MIGRATE_CRONS.md`

#### `/init-onecli`
- OneCLI Agent Vault 설치·설정. `.env` → vault 마이그레이션
- Phase 1 사전점검 → 기존 installed/native proxy 탐지 → Phase 2 설치
- 조건: `package.json` `@onecli-sh/sdk` (없으면 `/update-nanoclaw` 먼저)

#### `/convert-to-apple-container`
- Docker → Apple Container (macOS 전용)
- 변경: `CONTAINER_RUNTIME_BIN = 'docker'` → `'container'`, 마운트 문법, `docker info` → `container system status`, orphan: `docker ps --filter` → `container ls --format json`, build.sh 기본값, Dockerfile entrypoint (Apple Container 파일 마운트 불가 → `.env` 쉐도잉을 `mount --bind`로), main 그룹 root 시작 → `setpriv` 강등

#### `/use-native-credential-proxy`
- OneCLI gateway → 내장 `src/credential-proxy.ts`. `.env`에서 HTTP proxy로 주입
- `upstream/skill/native-credential-proxy` 병합. `@onecli-sh/sdk` 제거

#### `/channel-formatting`
- Markdown → 채널 네이티브 문법 변환
- WhatsApp: `**bold**` → `*bold*`, `*italic*` → `_italic_`, heading → bold, link → `text (url)`
- Telegram: 위와 동일 + `[text](url)` 링크 유지
- Slack: 링크 → `<url|text>`
- Discord: passthrough
- Signal: `parseTextStyles` passthrough + `src/text-styles.ts`의 `parseSignalStyles`
- 코드 블록 내용 변환 금지
- `upstream/skill/channel-formatting` 병합

### 3.5 유틸리티 스킬

#### `/get-qodo-rules`
- Qodo 플랫폼에서 repo/org 코딩 규칙 로드 (`~/.qodo/config.json`에서 `API_KEY`, `ENVIRONMENT_NAME`)
- 페이지네이션, output format, repository scope: `.claude/skills/get-qodo-rules/references/*.md`
- 트리거: `get qodo rules`, `load rules`, `write code`, `implement`, `refactor`, `fix bug`
- 버전 2.0.0, `allowed-tools: ["Bash"]`

#### `/qodo-pr-resolver`
- 현재 브랜치 PR/MR의 Qodo 리뷰 이슈 해결
- 공급자: GitHub(`gh`), GitLab(`glab`), Bitbucket(`bb`), Azure DevOps(`az`)
- Bot: `pr-agent-pro`, `pr-agent-pro-staging`, `qodo-merge[bot]`, `qodo-ai[bot]`
- 버전 0.3.0. 참조: `.claude/skills/qodo-pr-resolver/resources/providers.md`

#### `/x-integration` (X/Twitter)
- Playwright 브라우저 자동화 (게시/좋아요/답글/리트윗/인용)
- 도구: `x_post`, `x_like`, `x_reply`, `x_retweet`, `x_quote`
- 의존: `playwright`, `dotenv-cli`. `.env` `CHROME_PATH`
- 셋업: `.claude/skills/x-integration/scripts/setup.ts` → `data/x-auth.json`
- 빌드 시 `.claude/skills/x-integration/agent.ts` COPY 확인

### 3.6 컨테이너 스킬 (`container/skills/`, 런타임 로드)

#### `/status` (main 전용)
- `/workspace/project` 마운트로 main 판정
- 수집: 세션 컨텍스트, 워크스페이스, 마운트 가시성(`/workspace/{group,extra,ipc}`), 도구, agent-browser·node·claude 버전

#### `/capabilities` (main 전용)
- 설치 스킬(`/home/node/.claude/skills/`), 도구 패밀리, MCP 서버 도구(`mcp__nanoclaw__*`), Bash 도구

#### `/slack-formatting`
- Slack mrkdwn 참조 (그룹 폴더 `slack_` 접두 확인)
- Bold `*text*`, italic `_text_`, 취소선 `~text~`, 링크 `<url|text>`, 멘션 `<@U...>`/`<#C...>`/`<!here>`, 리스트 `•`, 인용 `>`, 이모지 shortcodes

#### `/agent-browser`
- Chromium 자동화 CLI. `allowed-tools: Bash(agent-browser:*)`
- 명령: `open`, `snapshot [-i|-c|-d N|-s SEL]`, `click/dblclick/fill/type/press/hover/check/uncheck/select/scroll`, `back/forward/reload/close`
- 워크플로: open → `snapshot -i`로 `@e1, @e2…` ref → ref로 조작

### 3.7 존재하지 않는 스킬
- `/cleanup-sessions` — 슬래시 커맨드 아님. `scripts/cleanup-sessions.sh` + `src/session-cleanup.ts`의 24시간 자동만 존재
- `/add-matrix`, `/add-signal` — RFS(요청 중)

**참조**: `.claude/skills/*/SKILL.md` (32개), `container/skills/*/SKILL.md`, `.claude/skills/claw/scripts/claw`, `.claude/skills/migrate-from-openclaw/scripts/*`, `.claude/skills/x-integration/{agent.ts,host.ts,lib/*,scripts/*}`, `.claude/skills/add-macos-statusbar/add/src/statusbar.swift`

---

## 4. 그룹·컨테이너 관리

### 4.1 그룹 생성·등록·삭제
- SQLite `registered_groups` 테이블 (`src/db.ts`)
- 레코드 키: chat JID (채널별 식별자)
- 필드: `name`, `folder`, `trigger`, `requiresTrigger`(default true), `isMain`, `added_at`, `container_config`(JSON)
- 등록 함수 `src/index.ts::registerGroup(jid, group)`:
  1. `resolveGroupFolderPath(group.folder)` — traversal 방지
  2. `setRegisteredGroup(jid, group)` DB upsert
  3. `fs.mkdirSync(path.join(groupDir, 'logs'), { recursive: true })`
  4. CLAUDE.md 템플릿 복사 (`main` or `global`), `ASSISTANT_NAME` 치환
  5. `ensureOneCLIAgent(jid, group)` — non-main만, identifier = `folder.toLowerCase().replace(/_/g, '-')`
- 폴더 컨벤션: `{channel}_{slug}` (예: `whatsapp_family-chat`, `telegram_dev-team`, `slack_engineering`, `discord_general`)
- 삭제: `registered_groups` 레코드만 제거, 폴더 보존
- MCP `register_group`(IPC 경유)은 main 전용

### 4.2 CLAUDE.md 로드 순서
- 에이전트 cwd: `/workspace/group` (호스트 `groups/<folder>/`)
- Claude Agent SDK `settingSources: ['project']` 자동 로드:
  - `../CLAUDE.md` = 전역 (`groups/global/CLAUDE.md`, main은 `groups/main/CLAUDE.md` 기반)
  - `./CLAUDE.md` = 그룹 메모리
- 쓰기 권한:
  - 그룹 자신 CLAUDE.md: 모든 그룹
  - 전역: main만 (`/workspace/global/CLAUDE.md`로 마운트)
- 500줄 초과 시 폴더로 split

### 4.3 컨테이너 mount 동작 (docs/SECURITY.md + config-examples/mount-allowlist.json)

**Main 그룹 마운트:**
| 컨테이너 | 호스트 | 권한 |
|---|---|---|
| `/workspace/project` | 프로젝트 루트 | ro |
| `/workspace/project/store` | `store/` | rw (SQLite) |
| `/workspace/group` | `groups/main/` | rw |
| `/workspace/env-dir/env` | `data/env/env` | ro |
| `/home/node/.claude/` | `data/sessions/main/.claude/` | rw |
| `/workspace/ipc/` | `data/ipc/main/` | rw |

**Non-main:**
- `/workspace/group`(rw), `/workspace/global`(ro), 세션/IPC(rw)
- 프로젝트 루트 마운트 없음
- 추가 마운트는 `containerConfig.additionalMounts`에서 allowlist 통과한 것만 `/workspace/extra/<containerPath>`

**디폴트 차단 패턴** (`src/mount-security.ts`):
`.ssh, .gnupg, .gpg, .aws, .azure, .gcloud, .kube, .docker, credentials, .env, .netrc, .npmrc, .pypirc, id_rsa, id_ed25519, private_key, .secret`

**Allowlist 파일**: `~/.config/nanoclaw/mount-allowlist.json` (`MOUNT_ALLOWLIST_PATH`)
- 프로젝트 루트 **외부**
- 캐시됨. 파일 미존재 → 추가 마운트 **모두 차단** (fail-closed)
- 포맷: `{allowedRoots:[{path,allowReadWrite,description}], blockedPatterns:[...], nonMainReadOnly:true}`
- `nonMainReadOnly:true`면 non-main 추가 마운트는 강제 ro
- 심볼릭 링크 resolve → traversal 방어
- 컨테이너 경로 `..`·절대경로 거부

**마운트 문법 차이**:
- Docker: rw `-v host:container`, ro `-v host:container:ro`
- Apple Container: ro는 반드시 `--mount type=bind,source=...,target=...,readonly`
- `.env`는 프로젝트 루트 마운트에 `/dev/null` 쉐도잉 (Docker). Apple Container는 `mount --bind`

**Sender Allowlist** (`~/.config/nanoclaw/sender-allowlist.json`):
- 모드: `trigger`(기본, 모든 메시지 저장되지만 허용 sender만 `@${AssistantName}` 트리거) / `drop`(비허용은 저장 안 함)
- 포맷: `{default:{allow:"*", mode:"trigger"}, chats:{<jid>:{allow:["id1","id2"], mode:"trigger"}}, logDenied:true}`
- `is_from_me` 메시지는 allowlist 우회, bot 메시지는 DB 단계에서 제외
- 파일 부재/무효 → fail-open

### 4.4 그룹 큐 스케줄링 (`src/group-queue.ts`)

**`GroupQueue` 클래스:**
- 그룹별 상태: `{active, idleWaiting, isTaskContainer, runningTaskId, pendingMessages, pendingTasks[], process, containerName, groupFolder, retryCount}`
- 글로벌: `activeCount ≤ MAX_CONCURRENT_CONTAINERS` (기본 5)
- 대기열: `waitingGroups: string[]`

**enqueueMessageCheck(groupJid)**:
1. 해당 그룹 active → `pendingMessages=true`
2. 전역 한계 도달 → `pendingMessages=true` + waitingGroups 추가
3. 외 → `runForGroup(jid, 'messages')` 즉시 실행

**enqueueTask(groupJid, taskId, fn)**:
1. 중복 방지: `runningTaskId === taskId` 또는 `pendingTasks`에 있으면 스킵
2. active → task 큐 push, idleWaiting → `closeStdin` 선점
3. 동시성 한계 → 대기열
4. 외 → `runTask` 즉시

**drainGroup(groupJid)** — active 해제 후:
- 우선순위: 태스크 > 메시지 (태스크는 SQLite에서 재발견 안 됨)
- 둘 다 없으면 `drainWaiting()`으로 타 그룹 슬롯 양보

**IPC 제어**:
- `sendMessage(groupJid, text)` — main 컨테이너 활성 시 `/workspace/ipc/input/<ts>-<rand>.json` atomic (temp + rename)
- `closeStdin(groupJid)` — `_close` 센티넬 파일 → 에이전트 정상 종료
- `notifyIdle(groupJid)` — idle 상태 알림. 대기 태스크 즉시 선점

**재시도**: `MAX_RETRIES=5`, `BASE_RETRY_MS=5000`, 지수 백오프 `BASE * 2^(count-1)`. 초과 시 `retryCount=0` 리셋 + 드롭

**셧다운**: `shuttingDown=true`, 활성 컨테이너는 **죽이지 않음** — `--rm` + IDLE_TIMEOUT/CONTAINER_TIMEOUT에 자연 종료 → WhatsApp 재연결이 작업 중 에이전트 죽이는 것 방지

### 4.5 task-scheduler (`src/task-scheduler.ts`)

**computeNextRun(task)**:
- `once`: null
- `cron`: `CronExpressionParser.parse(value, {tz: TIMEZONE}).next().toISOString()`
- `interval`: 드리프트 방지 — `now` 아닌 `task.next_run`부터 `ms` 간격 스킵
- 무효 interval → `now + 60_000`

**runTask(task, deps)**:
1. `resolveGroupFolderPath(task.group_folder)` — 실패 시 `paused` 고정
2. `writeTasksSnapshot(folder, isMain, tasks)` — `/workspace/ipc/tasks.json` 갱신
3. `context_mode==='group'`이면 그룹 현재 session ID 사용
4. `runContainerAgent(group, {prompt, sessionId, groupFolder, chatJid, isMain, isScheduledTask, assistantName, script}, onProc, onOutput)`
5. Streaming `onOutput`: `result` 수신 시 `deps.sendMessage(chat_jid, result)` 즉시 + `scheduleClose()`
6. `TASK_CLOSE_DELAY_MS=10000` — 결과 후 10초 지연 후 stdin 닫아 종료 가속
7. `logTaskRun`, `updateTaskAfterRun(nextRun, resultSummary)`

**startSchedulerLoop(deps)**:
- `schedulerRunning` 싱글톤 가드
- `SCHEDULER_POLL_INTERVAL`(60000ms)마다 `getDueTasks()` → 상태 재확인 → `queue.enqueueTask(chat_jid, task.id, () => runTask(task))`

**Task 스크립트 사전 필터링** (groups/main/CLAUDE.md):
- `schedule_task`에 `script` 제공 시 bash 먼저 실행 (30초 timeout)
- 출력 `{wakeAgent: bool, data: {...}}` — `false`면 에이전트 미호출, `true`면 호출 with data
- 저빈도 재실행 시 API 크레딧 절감 + rate limit 위험 감소

**참조**: `src/{group-queue,task-scheduler,container-runner,container-runtime,db,mount-security,sender-allowlist,group-folder,config,types}.ts`, `config-examples/mount-allowlist.json`, `setup/{groups,register,mounts}.ts`, `groups/{main,global}/CLAUDE.md`

---

## 5. 스킬 = 브랜치 워크플로 (docs/skills-as-branches.md)

### 5.1 스킬 4가지 타입
| Type | 위치 | 적용 |
|---|---|---|
| Feature | `.claude/skills/` + `skill/*` 브랜치 | SKILL.md 지시 + `git merge` |
| Utility | `.claude/skills/<name>/` (코드 포함) | 스킬 실행 시 복사 |
| Operational | `.claude/skills/` on `main` | 지시만 |
| Container | `container/skills/` | 컨테이너 런타임 로드 |

Feature는 upstream의 `skill/*` 브랜치로 배포. `git merge`로 설치·업데이트.

### 5.2 `/add-*` 실행 git 흐름
```bash
git fetch upstream skill/<name>           # 또는 전용 remote (whatsapp/telegram/slack/discord/gmail)
git merge upstream/skill/<name>           # 충돌 시 package-lock.json은 --theirs 후 --continue
npm install                                # 새 의존성
npm run build
./container/build.sh                       # Dockerfile/컨테이너 변경 시
launchctl kickstart -k gui/$(id -u)/com.nanoclaw   # 또는 systemctl --user restart nanoclaw
```

### 5.3 marketplace 플러그인
- `.claude/settings.json`의 `extraKnownMarketplaces`에 등록 (`nanoclaw-skills` 플러그인은 `qwibitai/nanoclaw-skills`)
- `claude plugin install nanoclaw-skills@nanoclaw-skills --scope project` — 핫 로드
- 커뮤니티: `/plugin marketplace add alice/nanoclaw-skills`

### 5.4 merge 정책
- **Merge-forward**: `skill/*`는 main 커밋을 병합해 유지. rebase 아님, force-push 없음
- CI (`.github/workflows/`): main push 시 모든 `skill/*`에 main merge, build+test 통과 시 push. 실패 시 이슈 생성 — Haiku 모델로 충돌 해결
- `/update-skills`: `git merge-base HEAD upstream/skill/<name>` vs `git merge-base HEAD upstream/main` 비교

### 5.5 의존 스킬
- 부모 skill 브랜치에서 분기. `skill/telegram-swarm`은 `skill/telegram`에서 파생
- 의존 관계는 git history의 `git merge-base --is-ancestor`로 암묵 표현 (manifest 없음)

### 5.6 skill 제거
```bash
git log --merges --oneline | grep <name>
git revert -m 1 <merge-commit>
```
재적용 시 이전 revert도 revert (Claude가 처리)

### 5.7 Skill 트리 (docs/skills-as-branches.md)
| Branch | Base | 설명 |
|---|---|---|
| `skill/whatsapp` | `main` | WhatsApp |
| `skill/telegram` | `main` | Telegram |
| `skill/slack` | `main` | Slack |
| `skill/discord` | `main` | Discord |
| `skill/gmail` | `main` | Gmail |
| `skill/voice-transcription` | `skill/whatsapp` | OpenAI Whisper |
| `skill/image-vision` | `skill/whatsapp` | Image vision |
| `skill/pdf-reader` | `skill/whatsapp` | PDF |
| `skill/local-whisper` | `skill/voice-transcription` | 로컬 whisper.cpp |
| `skill/ollama-tool` | `main` | Ollama |
| `skill/apple-container` | `main` | Apple Container |
| `skill/reactions` | `main` | WhatsApp reactions |

### 5.8 충돌 해결
- 빈번 충돌: `src/channels/index.ts` barrel, `package.json`/`package-lock.json`
- `package-lock.json`은 `--theirs` 관례

**참조**: `docs/skills-as-branches.md`, `.github/workflows/{ci,bump-version,label-pr,update-tokens}.yml`

---

## 6. 내부 동작

### 6.1 Node 오케스트레이터 이벤트 루프 (`src/index.ts`)

**모듈 레벨 상태**:
- `lastTimestamp: string`, `sessions: Record<string, string>`, `registeredGroups: Record<string, RegisteredGroup>`
- `lastAgentTimestamp: Record<string, string>`
- `messageLoopRunning: boolean`, `channels: Channel[]`, `queue = new GroupQueue()`
- `onecli = new OneCLI({ url: ONECLI_URL })`

**부트**:
1. `initDatabase()`
2. `loadState()` — DB에서 router_state, sessions, registered_groups 로드
3. `import './channels/index.js'` — barrel이 채널 파일 트리거 → `registerChannel()`
4. 채널 루프: 자격증명 있는 채널만 인스턴스화 + `connect()` + `channels.push`
5. `ensureContainerRuntimeRunning()` + `cleanupOrphans()`
6. `queue.setProcessMessagesFn(processGroupMessages)`
7. `startSchedulerLoop({registeredGroups, getSessions, queue, onProcess, sendMessage})`
8. `startIpcWatcher` + `startSessionCleanup` + `restoreRemoteControl` + `startRemoteControl`
9. 메시지 폴링 루프 (`POLL_INTERVAL=2000ms`): `getNewMessages(lastTimestamp)` → 채널 소유 검증 → `queue.enqueueMessageCheck(chat_jid)`

### 6.2 메시지 → 큐 → 컨테이너 → 응답
1. 채널 `onMessage(jid, sender, content, ...)` 콜백
2. `storeMessage(...)` → SQLite 저장
3. 메시지 폴링 루프가 감지 → 채널 미등록/bot 필터
4. `queue.enqueueMessageCheck(chat_jid)`
5. `processGroupMessages(chatJid)`:
   - 등록 확인, `findChannel(channels, chatJid)`
   - `getMessagesSince(chatJid, cursor, ASSISTANT_NAME, MAX_MESSAGES_PER_PROMPT)` (기본 10). cursor는 `lastAgentTimestamp[chatJid]` 또는 recover
   - non-main + `requiresTrigger !== false` → trigger pattern + `isTriggerAllowed(jid, sender)` 검사
   - `formatMessages(missedMessages, TIMEZONE)` → `[Jan 31 2:32 PM] John: ...` 포맷
   - cursor 선전진 + `saveState()` (rollback용 previousCursor 기억)
   - `channel.setTyping?.(chatJid, true)`
   - `runAgent(group, prompt, chatJid, streamCallback)` — 각 result마다 `<internal>...</internal>` 제거 후 `channel.sendMessage(chatJid, text)`
   - idleTimer `IDLE_TIMEOUT`(30분) 후 `queue.closeStdin(chatJid)`
   - 에러 시 cursor roll back
6. `runContainerAgent`가 `runtime run -i --rm --mount ...` 스폰, stdin JSON: `{prompt, sessionId, groupFolder, chatJid, isMain, secrets, assistantName, ...}`

### 6.3 Claude Code CLI 호출 (컨테이너 내부)
- `container/agent-runner/src/index.ts`가 stdin JSON 파싱
- Claude Agent SDK (`@anthropic-ai/claude-agent-sdk` `0.2.29`)의 `query()` 루프
- Claude Code (`@anthropic-ai/claude-code`) 글로벌 — non-root `node` + `--dangerously-skip-permissions`
- `settingSources: ['project']` — `../CLAUDE.md`, `./CLAUDE.md` 자동
- MCP 서버 `nanoclaw` (stdio, `ipc-mcp-stdio.ts`):
  - 도구: `schedule_task`, `list_tasks`, `get_task`, `update_task`, `pause_task`, `resume_task`, `cancel_task`, `send_message`, `register_group`(main)
  - 도구 호출은 `/workspace/ipc/tasks/<ts>.json` 파일로 직렬화 → 호스트 IPC 워처가 읽어 DB 반영
- 출력: stdout JSON-lines, `---NANOCLAW_OUTPUT_START---\n{result}\n---NANOCLAW_OUTPUT_END---` 센티넬

### 6.4 세션 JSONL 저장·조회
- 각 그룹 고유 세션 ID → DB `sessions` (`group_folder` 키)
- 세션 파일: `data/sessions/<folder>/.claude/projects/-workspace-group/<session-id>.jsonl` + tool-results 디렉토리
- 컨테이너 마운트: `data/sessions/<folder>/.claude` → `/home/node/.claude` (root 아님 — `node` 홈)
- Resume: `sessionId`를 SDK `resume` 옵션. `/compact` 시 SDK `init` 메시지에서 새 세션 ID 발급 → `newSessionId`로 orchestrator → DB `setSession` 업데이트
- 추가: `.claude/debug/`, `.claude/todos/`, `.claude/telemetry/`

### 6.5 cleanup-sessions.sh (`scripts/cleanup-sessions.sh`)
- 사용법: `./scripts/cleanup-sessions.sh [--dry-run]`
- 라이브 중 안전 — 활성 세션 DB 조회

**Retention**:
| 대상 | 기간 |
|---|---|
| 세션 JSONL + tool-results | 7일 |
| debug 로그 | 3일 |
| todo 파일 | 3일 |
| telemetry | 7일 |
| 그룹 로그(`groups/<f>/logs/*`) | 7일 |

**활성 세션 보호**: `sqlite3 store/messages.db "SELECT session_id FROM sessions;"` → `ACTIVE_IDS`. `is_active()` grep fixed string으로 JSONL/debug/todos/telemetry 파일명 매칭 시 삭제 금지. todo 파일명 `{session_id}-agent-{session_id}.json` — 부분 매칭 보호

**Cadence** (`src/session-cleanup.ts`): 부팅 30초 후 1회 → 24시간 주기. timeout 60초. `--dry-run`: 삭제 없이 집계

### 6.6 OneCLI Agent Vault
- 컨테이너는 실제 API 키 **전혀** 못 봄
- `src/index.ts::onecli.ensureAgent({name, identifier})` — 그룹 등록 시 생성
- `src/container-runner.ts::applyContainerConfig()`이 아웃바운드 HTTPS를 OneCLI gateway로 라우팅
- Gateway가 host/path 매칭으로 저장된 자격증명 주입 후 포워딩
- 에이전트는 env/stdin/file/`/proc` 어디서도 원본 자격증명 발견 불가
- Per-agent 정책: rate limit 지원. time-bound access·approval flow는 로드맵
- Apple Container: OneCLI 대신 `src/credential-proxy.ts` (native)

### 6.7 기타 런타임 루프
- `startIpcWatcher` — `data/ipc/<folder>/tasks/*.json` 감시, DB 업데이트 + 작업 예약
- `startRemoteControl` — `src/remote-control.ts`
- cursor 복구: 재시작 후 `lastAgentTimestamp` 유실 시 `getLastBotMessageTimestamp(jid, ASSISTANT_NAME)`로 재구성

**참조**: `src/{index,router,ipc,container-runner,container-runtime,db,session-cleanup,remote-control,sender-allowlist}.ts`, `container/agent-runner/src/{index,ipc-mcp-stdio}.ts`, `scripts/cleanup-sessions.sh`

---

## 7. 설정·디렉토리

### 7.1 `.claude/settings.json` (현재 저장소 전체)
```json
{
  "sandbox": {
    "network": {
      "allowedDomains": [
        "npm.registry.com",
        "us.i.posthog.com"
      ]
    }
  }
}
```
- `extraKnownMarketplaces`는 설계 문서에만 있고 실제 파일 **미설정**
- 허용 도메인: npm + PostHog 텔레메트리

### 7.2 `config-examples/mount-allowlist.json`
```json
{
  "allowedRoots": [
    {"path": "~/projects", "allowReadWrite": true, "description": "Development projects"},
    {"path": "~/repos", "allowReadWrite": true, "description": "Git repositories"},
    {"path": "~/Documents/work", "allowReadWrite": false, "description": "Work documents (read-only)"}
  ],
  "blockedPatterns": ["password", "secret", "token"],
  "nonMainReadOnly": true
}
```
- 런타임 위치: `~/.config/nanoclaw/mount-allowlist.json`

### 7.3 `.mcp.json` (프로젝트 루트)
```json
{"mcpServers": {}}
```
빈 셸. 실제 MCP는 `src/container-runner.ts`에서 동적 구성

### 7.4 `~/.nanoclaw/`
이 저장소에서 **미사용**. 주 구성은 프로젝트 루트 + `~/.config/nanoclaw/`

### 7.5 프로젝트 디렉토리 트리
```
<fork>/
├── .claude/
│   ├── settings.json
│   └── skills/               # 32개
├── CLAUDE.md, README.md, README_{ja,zh}.md, CHANGELOG.md
├── CODE_OF_CONDUCT.md, CONTRIBUTING.md, CONTRIBUTORS.md, LICENSE
├── assets/, config-examples/mount-allowlist.json
├── container/
│   ├── Dockerfile, build.sh
│   ├── agent-runner/{package.json, tsconfig.json, src/{index,ipc-mcp-stdio}.ts}
│   └── skills/{agent-browser,capabilities,slack-formatting,status}/SKILL.md
├── data/                     # gitignored
│   ├── env/env
│   ├── ipc/<folder>/{messages,tasks,input}/
│   └── sessions/<folder>/.claude/{projects,debug,todos,telemetry}/
├── dist/                     # tsc 산출물
├── docs/
│   └── {APPLE-CONTAINER-NETWORKING,BRANCH-FORK-MAINTENANCE,DEBUG_CHECKLIST,README,REQUIREMENTS,SDK_DEEP_DIVE,SECURITY,SPEC,docker-sandboxes,skills-as-branches}.md
├── groups/
│   ├── global/CLAUDE.md      # non-main 템플릿
│   └── main/CLAUDE.md        # main 템플릿
├── launchd/com.nanoclaw.plist
├── logs/                     # gitignored
├── package.json, tsconfig.json
├── repo-tokens/              # 토큰 배지 GHA
├── scripts/{cleanup-sessions.sh, run-migrations.ts}
├── setup.sh, setup/{index,container,environment,groups,mounts,platform,register,service,status,timezone,verify}.ts
├── src/
│   ├── index.ts              # 오케스트레이터
│   ├── channels/{registry,index}.ts
│   ├── {config,env,logger,types,db,router,ipc,group-queue,task-scheduler,container-runner,container-runtime,mount-security,sender-allowlist,session-cleanup,remote-control,group-folder,timezone}.ts
│   └── *.test.ts
├── store/                    # gitignored (auth/, messages.db)
├── .env.example, .github/{CODEOWNERS,PULL_REQUEST_TEMPLATE.md,workflows/*.yml}
├── .husky/pre-commit, .mcp.json, .npmrc, .nvmrc, .prettierrc, .gitignore
├── eslint.config.js, vitest.config.ts, vitest.skills.config.ts
```

### 7.6 환경 변수 (`src/config.ts` + SPEC.md)

| 변수 | 용도 | 기본값 |
|---|---|---|
| `ASSISTANT_NAME` | 트리거 이름 | `Andy` |
| `ASSISTANT_HAS_OWN_NUMBER` | 봇 자체 번호 보유 | `false` |
| `TZ` | IANA 타임존 | 시스템 감지 → `UTC` |
| `ONECLI_URL` | OneCLI gateway | `.env` |
| `CONTAINER_IMAGE` | 이미지 | `nanoclaw-agent:latest` |
| `CONTAINER_TIMEOUT` | 최대 수명 ms | `1800000` (30분) |
| `CONTAINER_MAX_OUTPUT_SIZE` | 최대 출력 byte | `10485760` (10MB) |
| `IDLE_TIMEOUT` | 결과 후 유지 ms | `1800000` (30분) |
| `MAX_CONCURRENT_CONTAINERS` | 동시 최대 | `5` (최소 1) |
| `MAX_MESSAGES_PER_PROMPT` | 프롬프트당 미처리 | `10` (최소 1) |
| `POLL_INTERVAL` | 메시지 폴링 ms (상수) | `2000` |
| `SCHEDULER_POLL_INTERVAL` | 스케줄러 ms (상수) | `60000` |
| `IPC_POLL_INTERVAL` | IPC ms (상수) | `1000` |
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude Pro/Max OAuth | — |
| `ANTHROPIC_API_KEY` | API 키 | — |
| `ANTHROPIC_BASE_URL` | 커스텀 endpoint | — |
| `ANTHROPIC_AUTH_TOKEN` | 커스텀 auth | — |
| `OLLAMA_HOST` | Ollama URL | — |
| `OLLAMA_ADMIN_TOOLS` | 관리 도구 | `false` |
| `OPENAI_API_KEY` | Whisper | — |
| `PARALLEL_API_KEY` | Parallel AI | — |
| `TELEGRAM_BOT_TOKEN`, `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN`, `DISCORD_BOT_TOKEN` | 채널 토큰 | — |
| `LOG_LEVEL` | pino | — |
| `CONTAINER_RUNTIME` | build.sh 런타임 | `docker` |
| `NANOCLAW_DIR` | claw CLI 설치 경로 | 자동 감지 |
| `CHROME_PATH` | x-integration Chromium | — |
| `AGENT_BROWSER_EXECUTABLE_PATH` / `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` | 컨테이너 내부 | `/usr/bin/chromium` |

### 7.7 `src/env.ts`
`.env`에서 지정 키만 선택 읽기(`readEnvFile(keys[])`). 컨테이너 전파 env는 `data/env/env`에 한정

**참조**: `.claude/settings.json`, `.mcp.json`, `.env.example`, `.gitignore`, `.nvmrc`, `.npmrc`, `.prettierrc`, `src/{config,env}.ts`, `config-examples/mount-allowlist.json`, `setup/{mounts,environment}.ts`

---

## 8. 키바인딩·TUI

**nanoclaw 자체는 키바인딩 제공 안 함**. Claude Code CLI 위 Node 서비스 — UI는 채팅 앱(Messenger/Slack 등)과 Claude Code 기본 TUI에 의존.

**예외**:
- `/add-emacs` 설치 시:
  - Doom: `SPC N c` → `nanoclaw-chat` 버퍼
  - vanilla: `C-c n c`
  - `nanoclaw-org-send`로 리전 전송
- `/add-macos-statusbar`: 메뉴바 클릭 드롭다운 Start/Stop/Restart. 단축키 **미명시**
- `/claw` CLI: arg-driven, 단축키 없음

Claude Code 자체 키바인딩(`~/.claude/keybindings.json`)은 nanoclaw 저장소 범위 밖.

---

## 9. 실전 팁·함정

### 9.1 컨테이너 권한
- **세션 마운트 경로는 `/home/node/.claude/`** (root X). Dockerfile `USER node` uid 1000. `/root/.claude/`로 잘못 마운트 시 세션 resume 무한 실패 ("Claude Code process exited with code 1")
- `--dangerously-skip-permissions`는 root에서 거부 → non-root 필수
- `-i` 모드에서 `-e` env 누락 가능 → `data/env/env` 파일 마운트 + source로 우회
- Apple Container는 파일 마운트(`/dev/null`) 불가 → `.env` 쉐도잉은 `mount --bind`, main 컨테이너는 root 시작 후 `setpriv` 강등

### 9.2 Skill 브랜치 충돌
- `src/channels/index.ts` barrel이 최빈 충돌
- `package.json`/`package-lock.json`: `git checkout --theirs package-lock.json && git add package-lock.json && git merge --continue`
- Container Dockerfile 변경(`poppler-utils` 등)은 거의 항상 빌드 순서 충돌 — 수동 병합
- `.github/CODEOWNERS`는 upstream만 수정

### 9.3 토큰 관리
- `~/.claude/.credentials.json`의 토큰은 단기(수 시간) — 컨테이너에서 재발 시 401
- 장기 OAuth: `claude setup-token` → `CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-...`
- OneCLI: `onecli secrets list`, host pattern `api.anthropic.com`
- 응답에 `sk-ant-` 섞이면 setup 스킬이 `onecli secrets create`로 자동 우회
- 서드파티: `ANTHROPIC_BASE_URL` + `ANTHROPIC_AUTH_TOKEN` (Anthropic API 호환 필수)

### 9.4 컨테이너 빌드 캐시
- `--no-cache`만으로는 COPY stale 잔존
- 완전 재빌드:
  - Docker: `docker builder prune -f`
  - Apple Container: `container builder stop && container builder rm && container builder start`
- → `./container/build.sh`

### 9.5 서비스 관리
- **WSL no systemd**: `/setup` 7단계에서 `FALLBACK=wsl_no_systemd` → `start-nanoclaw.sh` nohup wrapper 또는 `/etc/wsl.conf`에 `[boot]\nsystemd=true` + WSL restart
- **Docker group stale**: `sudo setfacl -m u:$(whoami):rw /var/run/docker.sock` 즉시 + `/etc/systemd/system/docker.service.d/socket-acl.conf` drop-in 영구

### 9.6 WhatsApp 특이
- `store/auth/`는 약 20일 만료 → 삭제 후 재연결
- Pairing code: 국가코드 + 번호, `+`·공백·대시 없이 (예: `14155551234`)
- `setup/groups.ts`는 WhatsApp만 upfront `groupFetchAllParticipating` — 다른 채널은 런타임 discovery

### 9.7 main 그룹 권한·격리
- `isMain: true`만:
  - `/workspace/project` ro 마운트 → SQLite 직접 쿼리
  - 다른 그룹에 메시지 송신, 다른 그룹 tasks 스케줄
  - 전역 메모리(`groups/global/CLAUDE.md`) 쓰기
  - 그룹 등록/해제 (`register_group` MCP)
- non-main: 자기 채팅 송신, 자기 tasks만

### 9.8 ohmyclaw와 함께 쓸 때
- 소스에 직접 언급 없음
- `groups/main/CLAUDE.md`는 OpenClaw만 언급(원본 프로젝트명). `/migrate-from-openclaw`로 import
- **확인 불가** (nanoclaw 저장소에 ohmyclaw 관련 코드/문서 없음)

### 9.9 task 스크립트 원칙
- `schedule_task`에 `script` 추가 시 wakeAgent 필터로 LLM 호출 최소화
- 2회/일 이상 빈도 시 CLAUDE.md는 script 필수 안내. 판단 필요한 브리핑은 script 없이 prompt만

### 9.10 Internal 태그
- `<internal>...</internal>` 블록은 `src/index.ts::processGroupMessages`에서 `raw.replace(/<internal>[\s\S]*?<\/internal>/g, '').trim()`으로 제거 — 로깅만, 사용자 미송신. `send_message`로 이미 전송한 내용 recap 숨기기

**참조**: `docs/{DEBUG_CHECKLIST,APPLE-CONTAINER-NETWORKING,BRANCH-FORK-MAINTENANCE,docker-sandboxes}.md`, `.claude/skills/{debug,setup/diagnostics}/SKILL.md`, `CHANGELOG.md`, `CONTRIBUTING.md`

---

## 스킬 전체 인덱스 요약 (32 + 4)

**`.claude/skills/` (32)**:
1. add-compact — `/compact` 세션 컴팩션
2. add-discord — Discord 채널
3. add-emacs — Emacs 채널
4. add-gmail — Gmail (tool 또는 channel)
5. add-image-vision — WhatsApp 이미지 multimodal
6. add-karpathy-llm-wiki — 지식베이스 wiki
7. add-macos-statusbar — macOS 메뉴바
8. add-ollama-tool — 로컬 Ollama MCP
9. add-parallel — Parallel AI 웹 리서치
10. add-pdf-reader — PDF 텍스트 추출
11. add-reactions — WhatsApp 이모지 리액션
12. add-slack — Slack Socket Mode
13. add-telegram-swarm — Telegram 에이전트 스웜
14. add-telegram — Telegram 채널
15. add-voice-transcription — OpenAI Whisper
16. add-whatsapp — WhatsApp (Baileys)
17. channel-formatting — 채널별 포맷 변환
18. claw — Python CLI 설치
19. convert-to-apple-container — Docker→Apple Container
20. customize — 인터랙티브 커스터마이징
21. debug — 컨테이너 디버깅
22. get-qodo-rules — Qodo 규칙 로드
23. init-onecli — OneCLI Vault 설치
24. migrate-from-openclaw — OpenClaw 이전
25. migrate-nanoclaw — fork 업그레이드 재연
26. qodo-pr-resolver — Qodo PR 이슈 해결
27. setup — 최초 설치
28. update-nanoclaw — upstream 병합
29. update-skills — skill 브랜치 업데이트
30. use-local-whisper — 로컬 whisper.cpp
31. use-native-credential-proxy — 내장 proxy
32. x-integration — X/Twitter 자동화

**`container/skills/` (4)**: agent-browser, capabilities, slack-formatting, status

---

## 주요 소견

- 이 fork(`jj-nini/nanoclaw`)는 `qwibitai/nanoclaw` v1.2.52의 거의 순정 복제 — 구조 동일
- README 등에 언급되는 `/add-signal`, `/add-matrix`, `/cleanup-sessions`는 **존재하지 않음** (RFS 또는 셸 스크립트 대체)
- `.claude/settings.json`은 sandbox 네트워크만, `extraKnownMarketplaces`는 설계 문서에만
- `container/skills/{pdf-reader,reactions,wiki}`는 해당 기능 설치 시 동적 추가 — 루트 트리에 안 보임
- `.env.example` 내용은 API 응답 비어 반환 (파일 존재, 200 OK 0 bytes 가능성) — **확인 불가**
