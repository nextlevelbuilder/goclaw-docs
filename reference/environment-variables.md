# Environment Variables

> The environment variables recognized by GoClaw, organized by category.

## Overview

GoClaw reads environment variables at startup and applies them on top of `config.json`. Environment variables take precedence over file values, except `GOCLAW_PROVIDER` and `GOCLAW_MODEL`, which only fill in empty values. Secrets (API keys, tokens, DSN) should never go in `config.json` — put them in `.env.local` or inject them as environment variables in your deployment.

```bash
# Load secrets and start
source .env.local && ./goclaw

# Or pass inline
GOCLAW_POSTGRES_DSN="postgres://..." GOCLAW_GATEWAY_TOKEN="..." ./goclaw
```

---

## Gateway

| Variable | Required | Description |
|----------|----------|-------------|
| `GOCLAW_GATEWAY_TOKEN` | Yes | Bearer token for WebSocket and HTTP API authentication |
| `GOCLAW_ENCRYPTION_KEY` | Yes | AES-256-GCM key (base64-encoded 32 bytes / 44 chars) for encrypting secrets in the database — LLM provider API keys, MCP API keys, webhook secrets, workstation credentials, and synced browser cookies. Generate with `openssl rand -base64 32`. **Required for `/v1/webhooks/*` endpoints** — if unset, the webhook subsystem is disabled at startup. The rest of the gateway still starts without the key, but secrets are then stored in the database **unencrypted**, so always set it. The browser cookie store also requires this key; cookie sync is unavailable without it. Must be identical across all gateway instances in a cluster. Never store in `config.json`. |
| `GOCLAW_CONFIG` | No | Path to `config.json`. Default: `./config.json` |
| `GOCLAW_HOST` | No | Gateway listen host. Default: `0.0.0.0` |
| `GOCLAW_PORT` | No | Gateway listen port. Default: `18790` |
| `GOCLAW_OWNER_IDS` | No | Comma-separated user IDs with admin/owner access (e.g. `user1,user2`) |
| `GOCLAW_AUTO_UPGRADE` | No | Set to `true` to auto-run DB migrations on gateway startup |
| `GOCLAW_DATA_DIR` | No | Data directory for gateway state. Default: `~/.goclaw/data` |
| `GOCLAW_MIGRATIONS_DIR` | No | Path to migrations directory. Default: the `migrations` directory next to the `goclaw` executable |
| `GOCLAW_SERVER` | No | Full gateway URL for CLI commands that talk to the gateway (e.g. `http://localhost:18790`) |
| `GOCLAW_GATEWAY_URL` | No | Same as `GOCLAW_SERVER`, used when that is not set |
| `GOCLAW_ALLOWED_ORIGINS` | No | Comma-separated CORS allowed origins (overrides config file). Example: `https://app.example.com,https://admin.example.com` |
| `GOCLAW_EDITION` | No | `standard` or `lite`. Default: `standard` with PostgreSQL, `lite` with SQLite |
| `GOCLAW_ALLOW_INSECURE_NO_AUTH` | No | Set to `1` to let the gateway start without a token on a non-loopback host. Local development only |

---

## Database

| Variable | Required | Description |
|----------|----------|-------------|
| `GOCLAW_POSTGRES_DSN` | Yes | PostgreSQL connection string. Example: `postgres://user:pass@localhost:5432/goclaw?sslmode=disable` |
| `GOCLAW_STORAGE_BACKEND` | No | `postgres` (default) or `sqlite`. Only read by binaries built with `-tags sqlite` |
| `GOCLAW_SQLITE_PATH` | No | SQLite database file. Default: `{dataDir}/goclaw.db` |

> The DSN is intentionally excluded from `config.json` — it is a secret. Set it via environment only.

---

## LLM Providers

API keys from environment override any values in `config.json`. Setting a key here also auto-enables the provider.

| Variable | Provider |
|----------|----------|
| `GOCLAW_ANTHROPIC_API_KEY` | Anthropic (Claude) |
| `GOCLAW_ANTHROPIC_BASE_URL` | Anthropic custom endpoint |
| `GOCLAW_OPENAI_API_KEY` | OpenAI (GPT) |
| `GOCLAW_OPENAI_BASE_URL` | OpenAI-compatible custom endpoint |
| `GOCLAW_OPENROUTER_API_KEY` | OpenRouter |
| `GOCLAW_GROQ_API_KEY` | Groq |
| `GOCLAW_DEEPSEEK_API_KEY` | DeepSeek |
| `GOCLAW_GEMINI_API_KEY` | Google Gemini |
| `GOCLAW_MISTRAL_API_KEY` | Mistral AI |
| `GOCLAW_XAI_API_KEY` | xAI (Grok) |
| `GOCLAW_MINIMAX_API_KEY` | MiniMax |
| `GOCLAW_COHERE_API_KEY` | Cohere |
| `GOCLAW_PERPLEXITY_API_KEY` | Perplexity |
| `GOCLAW_DASHSCOPE_API_KEY` | Alibaba DashScope |
| `GOCLAW_BAILIAN_API_KEY` | Alibaba Bailian |
| `GOCLAW_ZAI_API_KEY` | ZAI |
| `GOCLAW_ZAI_CODING_API_KEY` | ZAI Coding |
| `GOCLAW_OLLAMA_HOST` | Ollama server URL (e.g. `http://localhost:11434`) |
| `GOCLAW_OLLAMA_CLOUD_API_KEY` | Ollama Cloud API key |
| `GOCLAW_OLLAMA_CLOUD_API_BASE` | Ollama Cloud custom base URL |

### Google Cloud Vertex AI

Registered when both the project ID and region are set.

| Variable | Description |
|----------|-------------|
| `GOCLAW_VERTEX_PROJECT_ID` | Google Cloud project ID |
| `GOCLAW_VERTEX_REGION` | Vertex AI region |
| `GOCLAW_VERTEX_CREDENTIALS_FILE` | Path to a service account JSON file |
| `GOCLAW_VERTEX_API_KEY` | Service account JSON inline (takes priority over the file). If both are empty, Application Default Credentials are used |
| `GOCLAW_VERTEX_MODEL` | Default model |

### Provider & Model Defaults

| Variable | Description |
|----------|-------------|
| `GOCLAW_PROVIDER` | Default LLM provider name. Used only when `agents.defaults.provider` is an empty string in `config.json`; if the field is missing, the built-in default `anthropic` applies |
| `GOCLAW_MODEL` | Default model ID. Used only when `agents.defaults.model` is an empty string in `config.json`; if the field is missing, the built-in default applies |
| `GOCLAW_ALLOW_PRIVATE_PROVIDER_URLS` | Set to `1` to allow provider base URLs that point to private or loopback addresses |

---

## Claude CLI Provider

| Variable | Description |
|----------|-------------|
| `GOCLAW_CLAUDE_CLI_PATH` | Path to the `claude` binary. Default: `claude` (from PATH) |
| `GOCLAW_CLAUDE_CLI_MODEL` | Model alias for Claude CLI (e.g. `sonnet`, `opus`, `haiku`) |
| `GOCLAW_CLAUDE_CLI_WORK_DIR` | Base working directory for Claude CLI sessions |

---

## Channels

These variables fill in the `channels` section of the configuration, but the gateway only starts channel instances stored in the database. Setting a token here does not start a channel: add the channel in the dashboard or with `goclaw channels add`.

| Variable | Channel | Description |
|----------|---------|-------------|
| `GOCLAW_TELEGRAM_TOKEN` | Telegram | Bot token from @BotFather |
| `GOCLAW_DISCORD_TOKEN` | Discord | Bot token |
| `GOCLAW_ZALO_TOKEN` | Zalo OA | Zalo OA access token |
| `GOCLAW_LARK_APP_ID` | Feishu/Lark | App ID |
| `GOCLAW_LARK_APP_SECRET` | Feishu/Lark | App secret |
| `GOCLAW_LARK_ENCRYPT_KEY` | Feishu/Lark | Event encryption key |
| `GOCLAW_LARK_VERIFICATION_TOKEN` | Feishu/Lark | Event verification token |
| `GOCLAW_SLACK_BOT_TOKEN` | Slack | Bot User OAuth Token (`xoxb-...`) |
| `GOCLAW_SLACK_APP_TOKEN` | Slack | App-Level Token for Socket Mode (`xapp-...`) |
| `GOCLAW_SLACK_USER_TOKEN` | Slack | Optional User OAuth Token (`xoxp-...`) |

WhatsApp has no environment variable.

---

## Text-to-Speech (TTS)

| Variable | Description |
|----------|-------------|
| `GOCLAW_TTS_OPENAI_API_KEY` | OpenAI TTS API key |
| `GOCLAW_TTS_ELEVENLABS_API_KEY` | ElevenLabs TTS API key |
| `GOCLAW_TTS_MINIMAX_API_KEY` | MiniMax TTS API key |
| `GOCLAW_TTS_MINIMAX_GROUP_ID` | MiniMax group ID |

---

## Workspace & Skills

| Variable | Description |
|----------|-------------|
| `GOCLAW_WORKSPACE` | Default agent workspace directory. Default: `~/.goclaw/workspace` |
| `GOCLAW_SKILLS_DIR` | Global skills directory. Default: `{dataDir}/skills` (`~/.goclaw/data/skills`) |
| `GOCLAW_BUILTIN_SKILLS_DIR` | Path to built-in skill definitions. Default: `/app/bundled-skills` |
| `GOCLAW_BUNDLED_SKILLS_DIR` | Path to bundled skill packages. Default: the first of `bundled-skills`, `/app/bundled-skills`, and `skills` that exists |
| `GOCLAW_DISABLE_PERSONAL_SKILLS` | Set to `1` to skip personal skills in `~/.agents/skills` |
| `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` | Per-file skill ZIP upload limit in MB. Default: `20`. Clamped to the range 1–500. Overrides `skills.max_upload_size_mb` in `config.json` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_ENABLED` | Slash-command skill activation (`true`/`false`). Default: `true` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_SUGGEST_NOT_FOUND` | Suggest similar skills when a slash command has no match. Default: `true` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_PARTIAL_MATCHING` | Match skills on partial command names. Default: `false` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_PREFIX` | Slash-command prefix (one character). Default: `/` |

## Runtime Packages (Docker v3)

These variables configure where on-demand runtime packages (pip/npm) are installed inside the container. Set automatically by the Docker entrypoint — only override if you have a custom install layout.

| Variable | Default (Docker) | Description |
|----------|-----------------|-------------|
| `PIP_TARGET` | `/app/data/.runtime/pip` | Directory where pip installs Python packages at runtime |
| `PYTHONPATH` | `/app/data/.runtime/pip` | Python module search path — must include `PIP_TARGET` so installed packages are importable |
| `NPM_CONFIG_PREFIX` | `/app/data/.runtime/npm-global` | npm global prefix for runtime Node.js package installs |

> These directories are mounted on the data volume so packages survive container recreation. The `pkg-helper` binary (runs as root) manages system (`apk`) packages; pip/npm installs run as the `goclaw` user.

Packages installed from GitHub releases use these variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `GOCLAW_PACKAGES_GITHUB_TOKEN` | — | GitHub token for higher rate limits and private repos |
| `GOCLAW_PACKAGES_GITHUB_ALLOWED_ORGS` | — | Comma-separated allowlist of GitHub orgs (empty = all allowed) |
| `GOCLAW_PACKAGES_GITHUB_BIN_DIR` | `/app/data/.runtime/bin` | Where binaries are installed |
| `GOCLAW_PACKAGES_GITHUB_MANIFEST` | `/app/data/.runtime/github-packages.json` | Manifest of installed packages |
| `GOCLAW_PACKAGES_MAX_ASSET_SIZE_MB` | `200` | Max size of a release asset in MB |

---

## Sandbox (Docker)

| Variable | Description |
|----------|-------------|
| `GOCLAW_SANDBOX_MODE` | `"off"`, `"non-main"`, or `"all"`. `"non-main"` and `"all"` both sandbox every agent |
| `GOCLAW_SANDBOX_IMAGE` | Docker image for sandbox containers |
| `GOCLAW_SANDBOX_WORKSPACE_ACCESS` | `"none"`, `"ro"`, or `"rw"` |
| `GOCLAW_SANDBOX_SCOPE` | `"session"`, `"agent"`, or `"shared"`. Every value gives each session its own container |
| `GOCLAW_SANDBOX_MEMORY_MB` | Memory limit in MB |
| `GOCLAW_SANDBOX_CPUS` | CPU limit (float, e.g. `"1.5"`) |
| `GOCLAW_SANDBOX_TIMEOUT_SEC` | Exec timeout in seconds |
| `GOCLAW_SANDBOX_NETWORK` | `"true"` to enable container network access |

---

## Concurrency / Scheduler

Lane-based limits for concurrent agent runs.

| Variable | Default | Description |
|----------|---------|-------------|
| `GOCLAW_LANE_MAIN` | `30` | Max concurrent main agent runs |
| `GOCLAW_LANE_SUBAGENT` | `50` | Max concurrent subagent runs |
| `GOCLAW_LANE_TEAM` | `100` | Max concurrent team runs (tasks dispatched to team members). The older name `GOCLAW_LANE_DELEGATE` is read only when this is not set |
| `GOCLAW_LANE_CRON` | `30` | Max concurrent cron job runs |

---

## Telemetry (OpenTelemetry)

Requires build tag `otel` (`go build -tags otel`).

| Variable | Description |
|----------|-------------|
| `GOCLAW_TELEMETRY_ENABLED` | `"true"` to enable OTLP export |
| `GOCLAW_TELEMETRY_ENDPOINT` | OTLP endpoint (e.g. `localhost:4317`) |
| `GOCLAW_TELEMETRY_PROTOCOL` | `"grpc"` (default) or `"http"` |
| `GOCLAW_TELEMETRY_INSECURE` | `"true"` to skip TLS verification |
| `GOCLAW_TELEMETRY_SERVICE_NAME` | OTEL service name. Default: `goclaw-gateway` |

---

## Tailscale

Requires build tag `tsnet` (`go build -tags tsnet`).

| Variable | Description |
|----------|-------------|
| `GOCLAW_TSNET_HOSTNAME` | Tailscale machine name (e.g. `goclaw-gateway`). Required: without it the Tailscale listener does not start |
| `GOCLAW_TSNET_AUTH_KEY` | Tailscale auth key — never stored in config.json |
| `GOCLAW_TSNET_DIR` | Persistent state directory |

---

## Debugging & Tracing

| Variable | Description |
|----------|-------------|
| `GOCLAW_LOG_LEVEL` | `debug`, `info` (default), `warn`, or `error` |
| `GOCLAW_LOG_FILE` | Also write logs to this file. Default: `/var/log/goclaw/goclaw.log` when `/var/log/goclaw` exists, otherwise stdout only |
| `GOCLAW_TRACE_VERBOSE` | Set to `1` to log full LLM input in trace spans |
| `GOCLAW_BROWSER_REMOTE_URL` | Connect to a remote browser via Chrome DevTools Protocol URL. Auto-enables browser tool |
| `GOCLAW_REDIS_DSN` | Redis connection string (e.g. `redis://redis:6379/0`). Requires build with `-tags redis` |

---

## Minimal `.env.local`

`goclaw onboard` generates this file with the three required values; add any optional lines yourself. Every line needs `export`, so that `source .env.local` passes the values on to `goclaw`. Keep this file out of version control.

```bash
# Required
export GOCLAW_POSTGRES_DSN=postgres://user:pass@localhost:5432/goclaw?sslmode=disable
export GOCLAW_GATEWAY_TOKEN=your-gateway-token
export GOCLAW_ENCRYPTION_KEY=your-base64-32-byte-key   # openssl rand -base64 32

# LLM provider (optional; you can also add one in the dashboard)
# export GOCLAW_OPENROUTER_API_KEY=sk-or-...
# export GOCLAW_ANTHROPIC_API_KEY=sk-ant-...
# export GOCLAW_OPENAI_API_KEY=sk-...

# Debug (optional)
# export GOCLAW_TRACE_VERBOSE=1
```

---

## What's Next

- [Config Reference](/config-reference) — corresponding `config.json` fields for each category
- [CLI Commands](/cli-commands) — `goclaw onboard` generates `.env.local` automatically
- [Database Schema](/database-schema) — how secrets are stored encrypted in PostgreSQL

<!-- goclaw-source: d85bf171 | updated: 2026-06-07 -->
