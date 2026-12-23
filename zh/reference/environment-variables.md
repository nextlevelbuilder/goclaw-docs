> 翻译自 [English version](/env-vars)

# 环境变量

> GoClaw 识别的环境变量，按类别组织。

## 概览

GoClaw 在启动时读取环境变量，并将其叠加在 `config.json` 之上。环境变量优先于文件中的值，但 `GOCLAW_PROVIDER` 和 `GOCLAW_MODEL` 除外，它们只填补空值。密钥（API key、token、DSN）不应放在 `config.json` 中——请将其放在 `.env.local` 中或在部署时作为环境变量注入。

```bash
# 加载密钥并启动
source .env.local && ./goclaw

# 或直接传入
GOCLAW_POSTGRES_DSN="postgres://..." GOCLAW_GATEWAY_TOKEN="..." ./goclaw
```

---

## Gateway

| 变量 | 必填 | 说明 |
|----------|----------|-------------|
| `GOCLAW_GATEWAY_TOKEN` | 是 | WebSocket 和 HTTP API 认证的 Bearer token |
| `GOCLAW_ENCRYPTION_KEY` | 是 | AES-256-GCM 密钥（base64 编码的 32 字节 / 44 字符），用于加密数据库中的 secrets——LLM provider API key、MCP API key、webhook secret、workstation credential 以及已同步的 browser cookie。用 `openssl rand -base64 32` 生成。**`/v1/webhooks/*` 端点必须设置**——若未设置，webhook 子系统在启动时被禁用。没有该密钥时 gateway 的其余部分仍会启动，但 secrets 将以**未加密**形式存储在数据库中，因此请务必设置。browser cookie 存储也需要此密钥；缺少它则无法进行 cookie 同步。集群中所有 gateway 实例必须使用相同密钥。不要存储在 `config.json` 中。 |
| `GOCLAW_CONFIG` | 否 | `config.json` 路径。默认：`./config.json` |
| `GOCLAW_HOST` | 否 | Gateway 监听主机。默认：`0.0.0.0` |
| `GOCLAW_PORT` | 否 | Gateway 监听端口。默认：`18790` |
| `GOCLAW_OWNER_IDS` | 否 | 具有管理员/所有者权限的用户 ID（逗号分隔，如 `user1,user2`）|
| `GOCLAW_AUTO_UPGRADE` | 否 | 设为 `true` 时，gateway 启动时自动运行 DB 迁移 |
| `GOCLAW_DATA_DIR` | 否 | Gateway 状态数据目录。默认：`~/.goclaw/data` |
| `GOCLAW_MIGRATIONS_DIR` | 否 | 迁移目录路径。默认：`goclaw` 可执行文件旁的 `migrations` 目录 |
| `GOCLAW_SERVER` | 否 | 与 gateway 通信的 CLI 命令使用的完整 gateway URL（如 `http://localhost:18790`）|
| `GOCLAW_GATEWAY_URL` | 否 | 与 `GOCLAW_SERVER` 相同，在后者未设置时使用 |
| `GOCLAW_ALLOWED_ORIGINS` | 否 | 逗号分隔的 CORS 允许来源（覆盖配置文件）。示例：`https://app.example.com,https://admin.example.com` |
| `GOCLAW_EDITION` | 否 | `standard` 或 `lite`。默认：使用 PostgreSQL 时为 `standard`，使用 SQLite 时为 `lite` |
| `GOCLAW_ALLOW_INSECURE_NO_AUTH` | 否 | 设为 `1` 时，允许 gateway 在非 loopback 主机上无 token 启动。仅用于本地开发 |

---

## 数据库

| 变量 | 必填 | 说明 |
|----------|----------|-------------|
| `GOCLAW_POSTGRES_DSN` | 是 | PostgreSQL 连接字符串。示例：`postgres://user:pass@localhost:5432/goclaw?sslmode=disable` |
| `GOCLAW_STORAGE_BACKEND` | 否 | `postgres`（默认）或 `sqlite`。仅由使用 `-tags sqlite` 构建的二进制读取 |
| `GOCLAW_SQLITE_PATH` | 否 | SQLite 数据库文件。默认：`{dataDir}/goclaw.db` |

> DSN 有意不包含在 `config.json` 中——它是密钥，只能通过环境变量设置。

---

## LLM Provider

环境变量中的 API key 会覆盖 `config.json` 中的值。设置 key 同时也会自动启用该 provider。

| 变量 | Provider |
|----------|----------|
| `GOCLAW_ANTHROPIC_API_KEY` | Anthropic（Claude）|
| `GOCLAW_ANTHROPIC_BASE_URL` | Anthropic 自定义端点 |
| `GOCLAW_OPENAI_API_KEY` | OpenAI（GPT）|
| `GOCLAW_OPENAI_BASE_URL` | OpenAI 兼容自定义端点 |
| `GOCLAW_OPENROUTER_API_KEY` | OpenRouter |
| `GOCLAW_GROQ_API_KEY` | Groq |
| `GOCLAW_DEEPSEEK_API_KEY` | DeepSeek |
| `GOCLAW_GEMINI_API_KEY` | Google Gemini |
| `GOCLAW_MISTRAL_API_KEY` | Mistral AI |
| `GOCLAW_XAI_API_KEY` | xAI（Grok）|
| `GOCLAW_MINIMAX_API_KEY` | MiniMax |
| `GOCLAW_COHERE_API_KEY` | Cohere |
| `GOCLAW_PERPLEXITY_API_KEY` | Perplexity |
| `GOCLAW_DASHSCOPE_API_KEY` | 阿里云 DashScope |
| `GOCLAW_BAILIAN_API_KEY` | 阿里云百炼 |
| `GOCLAW_ZAI_API_KEY` | ZAI |
| `GOCLAW_ZAI_CODING_API_KEY` | ZAI Coding |
| `GOCLAW_OLLAMA_HOST` | Ollama 服务器 URL（如 `http://localhost:11434`）|
| `GOCLAW_OLLAMA_CLOUD_API_KEY` | Ollama Cloud API key |
| `GOCLAW_OLLAMA_CLOUD_API_BASE` | Ollama Cloud 自定义 base URL |

### Google Cloud Vertex AI

同时设置 project ID 和 region 时注册。

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_VERTEX_PROJECT_ID` | Google Cloud project ID |
| `GOCLAW_VERTEX_REGION` | Vertex AI region |
| `GOCLAW_VERTEX_CREDENTIALS_FILE` | service account JSON 文件路径 |
| `GOCLAW_VERTEX_API_KEY` | 直接写入的 service account JSON（优先于文件）。两者都为空时使用 Application Default Credentials |
| `GOCLAW_VERTEX_MODEL` | 默认模型 |

### Provider 与模型默认值

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_PROVIDER` | 默认 LLM provider 名称。仅当 `config.json` 中的 `agents.defaults.provider` 为空字符串时使用；若缺少该字段，则采用内置默认值 `anthropic` |
| `GOCLAW_MODEL` | 默认模型 ID。仅当 `config.json` 中的 `agents.defaults.model` 为空字符串时使用；若缺少该字段，则采用内置默认值 |
| `GOCLAW_ALLOW_PRIVATE_PROVIDER_URLS` | 设为 `1` 时，允许 provider base URL 指向私有或 loopback 地址 |

---

## Claude CLI Provider

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_CLAUDE_CLI_PATH` | `claude` 二进制路径。默认：`claude`（从 PATH 查找）|
| `GOCLAW_CLAUDE_CLI_MODEL` | Claude CLI 的模型别名（如 `sonnet`、`opus`、`haiku`）|
| `GOCLAW_CLAUDE_CLI_WORK_DIR` | Claude CLI 会话的基础工作目录 |

---

## Channel

这些变量会填充配置中的 `channels` 部分，但 gateway 只启动存储在数据库中的 channel 实例。在此设置 token 不会启动 channel：请在仪表盘中或使用 `goclaw channels add` 添加 channel。

| 变量 | Channel | 说明 |
|----------|---------|-------------|
| `GOCLAW_TELEGRAM_TOKEN` | Telegram | 来自 @BotFather 的 Bot token |
| `GOCLAW_DISCORD_TOKEN` | Discord | Bot token |
| `GOCLAW_ZALO_TOKEN` | Zalo OA | Zalo OA 访问 token |
| `GOCLAW_LARK_APP_ID` | Feishu/Lark | App ID |
| `GOCLAW_LARK_APP_SECRET` | Feishu/Lark | App secret |
| `GOCLAW_LARK_ENCRYPT_KEY` | Feishu/Lark | 事件加密密钥 |
| `GOCLAW_LARK_VERIFICATION_TOKEN` | Feishu/Lark | 事件验证 token |
| `GOCLAW_SLACK_BOT_TOKEN` | Slack | Bot User OAuth Token（`xoxb-...`） |
| `GOCLAW_SLACK_APP_TOKEN` | Slack | Socket Mode 的 App-Level Token（`xapp-...`） |
| `GOCLAW_SLACK_USER_TOKEN` | Slack | 可选的 User OAuth Token（`xoxp-...`） |

WhatsApp 没有对应的环境变量。

---

## 文字转语音（TTS）

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_TTS_OPENAI_API_KEY` | OpenAI TTS API key |
| `GOCLAW_TTS_ELEVENLABS_API_KEY` | ElevenLabs TTS API key |
| `GOCLAW_TTS_MINIMAX_API_KEY` | MiniMax TTS API key |
| `GOCLAW_TTS_MINIMAX_GROUP_ID` | MiniMax group ID |

---

## 工作区与 Skill

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_WORKSPACE` | 默认 agent 工作区目录。默认：`~/.goclaw/workspace` |
| `GOCLAW_SKILLS_DIR` | 全局 skill 目录。默认：`{dataDir}/skills`（`~/.goclaw/data/skills`）|
| `GOCLAW_BUILTIN_SKILLS_DIR` | 内置 skill 定义路径。默认：`/app/bundled-skills` |
| `GOCLAW_BUNDLED_SKILLS_DIR` | 捆绑 skill 包路径。默认：`bundled-skills`、`/app/bundled-skills` 和 `skills` 中第一个存在的目录 |
| `GOCLAW_DISABLE_PERSONAL_SKILLS` | 设为 `1` 时，跳过 `~/.agents/skills` 中的个人 skill |
| `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` | 每个技能 ZIP 上传的大小上限（MB）。默认：`20`。限制在 1–500 范围内。覆盖 `config.json` 中的 `skills.max_upload_size_mb` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_ENABLED` | 通过 slash-command 激活 skill（`true`/`false`）。默认：`true` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_SUGGEST_NOT_FOUND` | slash command 无匹配时建议相似 skill。默认：`true` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_PARTIAL_MATCHING` | 按命令名部分匹配 skill。默认：`false` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_PREFIX` | slash-command 前缀（一个字符）。默认：`/` |

---

## 运行时包（Docker v3）

这些变量配置容器内按需运行时包（pip/npm）的安装位置。由 Docker 入口点自动设置——仅在自定义安装布局时覆盖。

| 变量 | 默认值（Docker） | 描述 |
|----------|-----------------|-------------|
| `PIP_TARGET` | `/app/data/.runtime/pip` | pip 在运行时安装 Python 包的目录 |
| `PYTHONPATH` | `/app/data/.runtime/pip` | Python 模块搜索路径——必须包含 `PIP_TARGET`，已安装的包才可导入 |
| `NPM_CONFIG_PREFIX` | `/app/data/.runtime/npm-global` | 运行时 Node.js 包安装的 npm 全局前缀 |

> 这些目录挂载在数据卷上，容器重建后包依然存在。`pkg-helper` 二进制文件（以 root 运行）管理系统包（`apk`）；pip/npm 安装以 `goclaw` 用户运行。

从 GitHub release 安装的包使用以下变量：

| 变量 | 默认值 | 描述 |
|----------|---------|-------------|
| `GOCLAW_PACKAGES_GITHUB_TOKEN` | — | GitHub token，用于更高的速率限制和访问私有仓库 |
| `GOCLAW_PACKAGES_GITHUB_ALLOWED_ORGS` | — | 逗号分隔的 GitHub org 白名单（空 = 全部允许） |
| `GOCLAW_PACKAGES_GITHUB_BIN_DIR` | `/app/data/.runtime/bin` | 二进制文件的安装位置 |
| `GOCLAW_PACKAGES_GITHUB_MANIFEST` | `/app/data/.runtime/github-packages.json` | 已安装包的清单文件 |
| `GOCLAW_PACKAGES_MAX_ASSET_SIZE_MB` | `200` | 单个 release asset 的最大大小（MB） |

---

## 沙箱（Docker）

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_SANDBOX_MODE` | `"off"`、`"non-main"` 或 `"all"`。`"non-main"` 和 `"all"` 都会对所有 agent 启用沙箱 |
| `GOCLAW_SANDBOX_IMAGE` | 沙箱容器的 Docker 镜像 |
| `GOCLAW_SANDBOX_WORKSPACE_ACCESS` | `"none"`、`"ro"` 或 `"rw"` |
| `GOCLAW_SANDBOX_SCOPE` | `"session"`、`"agent"` 或 `"shared"`。无论取哪个值，每个会话都有自己的容器 |
| `GOCLAW_SANDBOX_MEMORY_MB` | 内存限制（MB）|
| `GOCLAW_SANDBOX_CPUS` | CPU 限制（浮点数，如 `"1.5"`）|
| `GOCLAW_SANDBOX_TIMEOUT_SEC` | 执行超时（秒）|
| `GOCLAW_SANDBOX_NETWORK` | 设为 `"true"` 启用容器网络访问 |

---

## 并发 / 调度器

基于 lane 的并发 agent 运行限制。

| 变量 | 默认值 | 说明 |
|----------|---------|-------------|
| `GOCLAW_LANE_MAIN` | `30` | 最大并发主 agent 运行数 |
| `GOCLAW_LANE_SUBAGENT` | `50` | 最大并发子 agent 运行数 |
| `GOCLAW_LANE_TEAM` | `100` | 最大并发团队运行数（分派给团队成员的任务）。仅当未设置此变量时才读取旧名称 `GOCLAW_LANE_DELEGATE` |
| `GOCLAW_LANE_CRON` | `30` | 最大并发 cron 任务运行数 |

---

## 遥测（OpenTelemetry）

需要构建标签 `otel`（`go build -tags otel`）。

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_TELEMETRY_ENABLED` | 设为 `"true"` 启用 OTLP 导出 |
| `GOCLAW_TELEMETRY_ENDPOINT` | OTLP 端点（如 `localhost:4317`）|
| `GOCLAW_TELEMETRY_PROTOCOL` | `"grpc"`（默认）或 `"http"` |
| `GOCLAW_TELEMETRY_INSECURE` | 设为 `"true"` 跳过 TLS 验证 |
| `GOCLAW_TELEMETRY_SERVICE_NAME` | OTEL 服务名。默认：`goclaw-gateway` |

---

## Tailscale

需要构建标签 `tsnet`（`go build -tags tsnet`）。

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_TSNET_HOSTNAME` | Tailscale 机器名（如 `goclaw-gateway`）。必填：未设置时 Tailscale 监听器不会启动 |
| `GOCLAW_TSNET_AUTH_KEY` | Tailscale auth key——永远不存储在 config.json 中 |
| `GOCLAW_TSNET_DIR` | 持久化状态目录 |

---

## 调试与追踪

| 变量 | 说明 |
|----------|-------------|
| `GOCLAW_LOG_LEVEL` | `debug`、`info`（默认）、`warn` 或 `error` |
| `GOCLAW_LOG_FILE` | 同时将日志写入此文件。默认：`/var/log/goclaw` 存在时为 `/var/log/goclaw/goclaw.log`，否则仅输出到 stdout |
| `GOCLAW_TRACE_VERBOSE` | 设为 `1` 在 trace span 中记录完整的 LLM 输入 |
| `GOCLAW_BROWSER_REMOTE_URL` | 通过 Chrome DevTools Protocol URL 连接远程浏览器。自动启用浏览器工具 |
| `GOCLAW_REDIS_DSN` | Redis 连接字符串（如 `redis://redis:6379/0`）。需要 `-tags redis` 构建 |

---

## 最小 `.env.local`

`goclaw onboard` 会生成此文件并写入三个必填值；可选行请自行添加。每一行都需要 `export`，这样 `source .env.local` 才能把值传递给 `goclaw`。请将此文件排除在版本控制之外。

```bash
# 必填
export GOCLAW_POSTGRES_DSN=postgres://user:pass@localhost:5432/goclaw?sslmode=disable
export GOCLAW_GATEWAY_TOKEN=your-gateway-token
export GOCLAW_ENCRYPTION_KEY=your-base64-32-byte-key   # openssl rand -base64 32

# LLM provider（可选；也可以在仪表盘中添加）
# export GOCLAW_OPENROUTER_API_KEY=sk-or-...
# export GOCLAW_ANTHROPIC_API_KEY=sk-ant-...
# export GOCLAW_OPENAI_API_KEY=sk-...

# 调试（可选）
# export GOCLAW_TRACE_VERBOSE=1
```

---

## 下一步

- [配置参考](/config-reference) — 各类别对应的 `config.json` 字段
- [CLI 命令](/cli-commands) — `goclaw onboard` 自动生成 `.env.local`
- [数据库 Schema](/database-schema) — 密钥如何加密存储在 PostgreSQL 中

<!-- goclaw-source: d85bf171 | 更新: 2026-06-07 -->
