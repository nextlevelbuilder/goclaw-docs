# Config Reference

> Full `config.json` schema — every field, type, and default value.

## Overview

GoClaw uses a JSON5 config file (supports comments, trailing commas). The file path resolves as:

1. `--config <path>` CLI flag
2. `$GOCLAW_CONFIG` environment variable
3. `config.json` in the working directory (default)

**Secrets are never stored in `config.json`.** API keys, tokens, and the database DSN go in `.env.local` (or environment variables). The `onboard` wizard generates both files automatically.

---

## Top-level Structure

```json
{
  "agents":    { ... },
  "channels":  { ... },
  "providers": { ... },
  "gateway":   { ... },
  "tools":     { ... },
  "skills":    { ... },
  "sessions":  { ... },
  "database":  { ... },
  "tts":       { ... },
  "cron":      { ... },
  "telemetry": { ... },
  "tailscale": { ... },
  "bindings":  [ ... ]
}
```

---

## `agents`

Gateway-wide agent defaults and default-agent selection. Agents themselves are stored in the database.

```json
{
  "agents": {
    "defaults": { ... },
    "list": {
      "researcher": { ... }
    }
  }
}
```

### `agents.defaults`

Each agent record in the database holds its own `max_tokens`, `context_window`, `max_tool_iterations`, and agent type; set those on the agent in the dashboard. From this block, every agent without its own setting uses `contextPruning` and `sandbox`. `compaction` applies only to agents whose record has no compaction config; agents created in the dashboard, with the CLI, or over the HTTP API get their own one, so change compaction on the agent. `provider` and `model` are used for agents created over WebSocket without them, for subagents, and as the fallback for background workers. Agent runs always use a temperature of `0.7`.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `workspace` | string | `~/.goclaw/workspace` | Absolute or `~`-relative workspace path |
| `restrict_to_workspace` | boolean | `true` | Prevent file tools from escaping workspace. Agent runs are always restricted, so `false` does not open up file access for agents |
| `provider` | string | `anthropic` | Default LLM provider name |
| `model` | string | `claude-sonnet-4-5-20250929` | Default model ID |
| `max_tokens` | integer | `8192` | Max output tokens per LLM call |
| `temperature` | float | `0.7` | Sampling temperature |
| `max_tool_iterations` | integer | `30` | Max tool call rounds per run |
| `max_tool_calls` | integer | `25` | Max total tool calls per run (0 = unlimited) |
| `context_window` | integer | `200000` | Model context window in tokens |
| `agent_type` | string | — | Not applied to agents. The type is stored on the agent record, and new agents are created as `predefined` |
| `bootstrapMaxChars` | integer | `20000` | Max chars per bootstrap file before truncation |
| `bootstrapTotalMaxChars` | integer | `24000` | Total char budget across all bootstrap files |
| `subagents` | object | see below | Subagent concurrency limits |
| `sandbox` | object | `null` | Docker sandbox config (see Sandbox) |
| `memory` | object | `null` | Memory system config (see Memory) |
| `compaction` | object | `null` | Session compaction config (see Compaction) |
| `contextPruning` | object | on | Context pruning config (see Context Pruning) |

### `agents.defaults.subagents`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `maxConcurrent` | integer | `20` | Max concurrent subagent sessions across the gateway |
| `maxSpawnDepth` | integer | `1` | Max nesting depth (1–5) |
| `maxChildrenPerAgent` | integer | `5` | Max subagents per parent (1–20) |
| `archiveAfterMinutes` | integer | `60` | Auto-archive idle subagent sessions |
| `model` | string | — | Model override for subagents |

### `agents.defaults.memory`

`embedding_provider`, `embedding_model`, and `max_chunk_len` seed the gateway's embedding settings. The other fields have no effect here: set them in each agent's own memory config (dashboard, or `memory_config` in the agent API).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable memory (PostgreSQL-backed) |
| `embedding_provider` | string | auto | Name of a provider added in the dashboard, or `""` to use the first provider with embeddings enabled |
| `embedding_model` | string | `text-embedding-3-small` | Embedding model ID |
| `max_results` | integer | `6` | Max memory search results |
| `max_chunk_len` | integer | `1000` | Max chars per memory chunk |
| `vector_weight` | float | `0.7` | Hybrid search vector weight |
| `text_weight` | float | `0.3` | Hybrid search FTS weight |
| `min_score` | float | — | Minimum relevance score to return (no minimum unless set) |

### `agents.defaults.compaction`

Compaction triggers when session history exceeds `maxHistoryShare` of the context window.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `reserveTokensFloor` | integer | `0` | Extra tokens held back from the history budget, on top of the response limit |
| `maxHistoryShare` | float | `0.85` | Trigger when history > this fraction of context window |
| `keepLastMessages` | integer | `4` | Messages to keep after compaction |
| `memoryFlush` | object | — | Pre-compaction memory flush config |

### `agents.defaults.compaction.memoryFlush`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | Flush memory whenever compaction triggers |
| `prompt` | string | — | User prompt for the flush turn |
| `systemPrompt` | string | — | System prompt for the flush turn |

### `agents.defaults.contextPruning`

Prunes old tool results to free context space. On by default for every agent and provider; set `mode` to `"off"` to disable it.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mode` | string | `cache-ttl` | `"off"` or `"cache-ttl"` |
| `keepLastAssistants` | integer | `3` | Protect last N assistant messages from pruning |
| `softTrimRatio` | float | `0.3` | Start soft trim at this fraction of context window |
| `hardClearRatio` | float | `0.5` | Start hard clear at this fraction |
| `minPrunableToolChars` | integer | `50000` | Min prunable tool chars before acting |
| `softTrim.maxChars` | integer | `6000` | Trim tool results longer than this |
| `softTrim.headChars` | integer | `3000` | Keep first N chars of trimmed results |
| `softTrim.tailChars` | integer | `3000` | Keep last N chars of trimmed results |
| `hardClear.enabled` | boolean | `true` | Replace old tool results with placeholder |
| `hardClear.placeholder` | string | `[Old tool result content cleared]` | Replacement text |

### `agents.defaults.sandbox`

Docker-based code sandbox. Requires Docker and building with sandbox support.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mode` | string | `off` | `"off"`, `"non-main"`, or `"all"`. `"non-main"` and `"all"` both sandbox every agent |
| `image` | string | `goclaw-sandbox:bookworm-slim` | Docker image |
| `workspace_access` | string | `rw` | `"none"`, `"ro"`, `"rw"` |
| `scope` | string | `session` | `"session"`, `"agent"`, or `"shared"`. Every value gives each session its own container |
| `memory_mb` | integer | `512` | Memory limit in MB |
| `cpus` | float | `1.0` | CPU limit |
| `timeout_sec` | integer | `300` | Exec timeout in seconds |
| `network_enabled` | boolean | `false` | Enable container network access |
| `read_only_root` | boolean | `true` | Read-only root filesystem |
| `setup_command` | string | — | Command run once after container creation |
| `user` | string | — | Container user (e.g. `"1000:1000"`, `"nobody"`) |
| `tmpfs_size_mb` | integer | `0` | tmpfs size in MB (0 = Docker default) |
| `max_output_bytes` | integer | `1048576` | Max exec output capture (1 MB default) |
| `idle_hours` | integer | `24` | Prune containers idle > N hours |
| `max_age_days` | integer | `7` | Prune containers older than N days |
| `prune_interval_min` | integer | `5` | Prune check interval in minutes |

### `agents.defaults` — Evolution

Agent evolution settings are stored in their own columns on the agent record (set via the dashboard, or as top-level fields in the agent API) rather than in `config.json`. They are documented here for completeness.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `self_evolve` | boolean | `false` | Allow the agent to rewrite its own `SOUL.md` (style/tone evolution). Only works for `predefined` agents with write access to agent-level context files |
| `skill_evolve` | boolean | `false` | Enable the `skill_manage` tool — agent can create, patch, and delete skills during runs |
| `skill_nudge_interval` | integer | `15` | Minimum tool-call count before the skill nudge prompt fires (`0` = use the default; to stop the nudges, turn off `skill_evolve`). Encourages skill creation after complex runs |

### `agents.list`

Selects the default agent, which handles messages that are not already tied to an agent and that no binding matches. Entries do not create or configure agents: create an agent in the dashboard or with `goclaw agent add`, and set its model, tools, skills, workspace, and sandbox on the agent itself.

```json
{
  "agents": {
    "list": {
      "researcher": {
        "default": true
      }
    }
  }
}
```

The entry key is the key of an agent that already exists in the database.

| Field | Type | Description |
|-------|------|-------------|
| `displayName` | string | On the entry with the key `default`: bot name used in the "access approved" pairing message |
| `provider` | string | On the entry with the key `default`: default provider for subagents |
| `model` | string | On the entry with the key `default`: default model for subagents |
| `max_tool_calls` | integer | Total tool call limit override |
| `default` | boolean | Mark as the default agent. Without a marked entry, the agent with the key `default` is used |

---

## `channels`

Messaging channel settings. Channels run from channel instances stored in the database: create them, with their tokens, in the dashboard or with `goclaw channels add`. The gateway does not start a channel from this section of `config.json` or from a token variable such as `GOCLAW_TELEGRAM_TOKEN`. The tables below list the settings of each channel type and their defaults; set them on the channel instance, where the dashboard offers them. The gateway still reads `channels.pending_compaction` and the `stt_*` proxy settings from `config.json`.

### `channels.telegram`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Telegram channel |
| `token` | string | — | Bot token (keep in env) |
| `proxy` | string | — | HTTP proxy URL |
| `allow_from` | string[] | — | Allowlist of user IDs |
| `dm_policy` | string | `pairing` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Require @bot mention in groups |
| `history_limit` | integer | `200` | Max pending group messages for context (`0` = use the default) |
| `dm_stream` | boolean | `false` | Progressive streaming for DMs |
| `group_stream` | boolean | `false` | Progressive streaming for groups |
| `draft_transport` | boolean | `true` | Use draft message API for DM streaming (stealth preview, no per-edit notifications) |
| `reasoning_stream` | boolean | `true` | Show extended thinking as a separate message when the provider emits thinking events |
| `reaction_level` | string | `off` | `"off"`, `"minimal"`, `"full"` — status emoji reactions |
| `media_max_bytes` | integer | `20971520` | Max media download size (20 MB default) |
| `link_preview` | boolean | `true` | Enable URL previews |
| `force_ipv4` | boolean | `false` | Force IPv4 for all Telegram API requests (use when IPv6 routing is broken) |
| `stt_proxy_url` | string | — | Speech-to-text proxy URL for voice messages |
| `voice_agent_id` | string | — | Route voice messages to this agent |
| `groups` | object | — | Per-group overrides keyed by chat ID |

### `channels.discord`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Discord channel |
| `token` | string | — | Bot token (keep in env) |
| `dm_policy` | string | `pairing` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Require @bot mention |
| `history_limit` | integer | `200` | Max pending messages for context (`0` = use the default) |

### `channels.zalo`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Zalo OA channel |
| `token` | string | — | Zalo OA access token |
| `dm_policy` | string | `pairing` | `"pairing"`, `"open"`, `"disabled"` |

### `channels.feishu`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Feishu/Lark channel |
| `app_id` | string | — | App ID |
| `app_secret` | string | — | App secret (keep in env) |
| `domain` | string | `lark` | `"lark"` (international) or `"feishu"` (China) |
| `connection_mode` | string | `websocket` | `"websocket"` or `"webhook"` |
| `encrypt_key` | string | — | Event encryption key |
| `verification_token` | string | — | Event verification token |

### `channels.whatsapp`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable WhatsApp channel |
| `allow_from` | string[] | — | Allowlist of user/group JIDs |
| `dm_policy` | string | `"pairing"` | `"pairing"`, `"open"`, `"allowlist"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `false` | Only respond in groups when @mentioned |
| `history_limit` | int | `200` | Max pending group messages for context (`0` = use the default) |
| `block_reply` | boolean | — | Override gateway block_reply (nil=inherit) |

### `channels.slack`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Slack channel |
| `bot_token` | string | — | Bot User OAuth Token (`xoxb-...`) |
| `app_token` | string | — | App-Level Token for Socket Mode (`xapp-...`) |
| `user_token` | string | — | Optional User OAuth Token (`xoxp-...`) for custom bot identity |
| `allow_from` | string[] | — | Allowlist of user IDs |
| `dm_policy` | string | `pairing` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Require @bot mention in channels |
| `history_limit` | integer | `200` | Max pending messages for context (`0` = use the default) |
| `dm_stream` | boolean | `false` | Progressive streaming for DMs |
| `group_stream` | boolean | `false` | Progressive streaming for groups |
| `native_stream` | boolean | `false` | Use Slack ChatStreamer API if available |
| `reaction_level` | string | `off` | `"off"`, `"minimal"`, `"full"` — status emoji reactions |
| `block_reply` | boolean | — | Override gateway `block_reply` (unset = inherit) |
| `debounce_delay` | integer | `300` | Ms delay before dispatching rapid messages (0 = disabled) |
| `thread_ttl` | integer | `24` | Hours before thread participation expires (0 = always require @mention) |
| `media_max_bytes` | integer | `20971520` | Max file download size (20 MB default) |

### `channels.zalo_personal`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Zalo Personal channel |
| `allow_from` | string[] | — | Allowlist of user IDs |
| `dm_policy` | string | `allowlist` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `allowlist` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Require @bot mention in groups |
| `history_limit` | integer | `200` | Max pending group messages for context (`0` = use the default) |
| `credentials_path` | string | — | Path to saved session cookies JSON |
| `block_reply` | boolean | — | Override gateway `block_reply` (unset = inherit) |

### `channels.pending_compaction`

When a group accumulates more pending messages than `threshold`, older messages are summarized by an LLM before being sent to the agent, keeping `keep_recent` raw messages at the end.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `threshold` | integer | `200` | Trigger compaction when pending message count exceeds this |
| `keep_recent` | integer | `40` | Number of recent raw messages to keep after compaction |
| `max_tokens` | integer | `4096` | Max output tokens for the LLM summarization call |
| `provider` | string | — | LLM provider for summarization (empty = use agent's provider) |
| `model` | string | — | Model for summarization (empty = use agent's model) |

---

## `gateway`

Most values here are copied into the `system_configs` database table at startup (keys already there are kept), and the database value then overrides `config.json`. This applies to `rate_limit_rpm`, `max_message_chars`, `injection_action`, `inbound_debounce_ms`, `block_reply`, `tool_status`, `task_recovery_interval_sec`, `background_provider`, and `background_model`, and to a few keys in other sections: the default provider, model, `context_window`, and `max_tool_iterations`; the embedding settings; `agents.defaults.allowed_paths`; `tools.profile`, `tools.rate_limit_per_hour`, `tools.scrub_credentials`, and `tools.browser.*`; the general `tts.*` settings; `cron.default_timezone`; and `channels.pending_compaction`. After the first start, change them from the dashboard or with the `config.patch` RPC method.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | string | `0.0.0.0` | Listen host |
| `port` | integer | `18790` | Listen port |
| `token` | string | — | Bearer token for auth (keep in env) |
| `owner_ids` | string[] | — | User IDs with admin/owner access |
| `allowed_origins` | string[] | `[]` | Allowed WebSocket CORS origins (empty = allow all) |
| `max_message_chars` | integer | `32000` | Max incoming message length |
| `inbound_debounce_ms` | integer | `0` | Silence-window in ms that merges rapid channel/Web Chat messages from the same sender/session. `0` disables debouncing for text, but media-bearing messages still honor a built-in media floor so multi-attachment bursts coalesce into one run. Agents may override via per-agent `agent_config.inbound_debounce_ms` |
| `rate_limit_rpm` | integer | `20` | Rate limit in requests per minute, counted per user for WebSocket chat and per token for the HTTP chat API (0 = disabled) |
| `injection_action` | string | `warn` | `"off"`, `"log"`, `"warn"`, `"block"` — prompt injection response |
| `block_reply` | boolean | `false` | Deliver intermediate text to users during tool iterations |
| `tool_status` | boolean | `true` | Show tool name in streaming preview during tool execution |
| `task_recovery_interval_sec` | integer | `300` | Team task recovery check interval |
| `quota` | object | — | Per-user request quota config |

---

## `tools`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `profile` | string | — | Tool profile preset: `"minimal"`, `"coding"`, `"messaging"`, `"full"` |
| `allow` | string[] | — | Explicit tool allowlist (tool names or `"group:xxx"`) |
| `deny` | string[] | — | Explicit tool denylist |
| `alsoAllow` | string[] | — | Additive allowlist — merged with profile without removing existing tools |
| `byProvider` | object | — | Per-provider tool policy overrides (keyed by provider name) |
| `rate_limit_per_hour` | integer | `150` | Max tool calls per session per hour |
| `scrub_credentials` | boolean | `true` | Scrub secrets from tool outputs |

### `tools.shellDenyGroups`

Turn individual shell deny-groups on or off at the global level. All groups are on (their commands are blocked) by default. This setting is runtime-reloadable — changes saved from the dashboard or with `config.patch` take effect immediately, without restarting the gateway. Per-agent overrides take precedence over this global value.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `tools.shellDenyGroups` | `map[string]bool` | `{}` (all groups denied) | Overrides by group name: `false` allows a group, `true` denies it. Example: `{"package_install": false}` allows package install commands and keeps every other group blocked |

**Common deny-groups:**

| Group name | Commands blocked |
|------------|-----------------|
| `package_install` | pip, npm, apt, brew, etc. |
| `env_dump` | printenv, env, export -p, etc. |

> See also: [Security Hardening](/deployment/security-hardening) for combining with per-agent shell policy.

### `tools.commandKeywordAllowlist`

A list of scoped rules that allow product/security vocabulary to appear in credentialed CLI content arguments without disabling the command-path deny patterns. Each rule narrows the bypass to a specific command (and optionally subcommands, argument positions, and keywords).

```json
{
  "tools": {
    "commandKeywordAllowlist": [
      {
        "id": "gh-issue-secret",
        "command": "gh",
        "subcommands": ["issue", "create"],
        "keywords": ["password", "token"],
        "reason": "security issue titles legitimately mention credentials"
      }
    ]
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | string | — | Optional rule identifier |
| `command` | string | — | Command the rule applies to (e.g. `"gh"`) |
| `subcommands` | string[] | — | Subcommands the rule scopes to |
| `args` | string[] | — | Specific argument values the rule matches |
| `argPositions` | integer[] | — | 0-based argument positions (after matched subcommand) |
| `keywords` | string[] | — | Vocabulary allowed within the matched args |
| `reason` | string | — | Human note explaining why the bypass exists |
| `enabled` | boolean | `true` | Disable the rule by setting `false` (omit = enabled) |

---

### `tools.web_search`

Web search is not configured in `config.json`. Its settings belong to the built-in `web_search` tool and are stored in the database: a global setting, and an optional tenant override that wins over it. Edit them in the dashboard, or with `PUT /v1/tools/builtin/web_search` (global) and `PUT /v1/tools/builtin/web_search/tenant-config` (tenant).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider_order` | string[] | — | Priority-ordered list of search providers. GoClaw tries each in order and falls back to the next on failure. Example: `["exa", "tavily", "brave", "duckduckgo"]` |
| `<provider>.enabled` | boolean | `true` | Set to `false` to skip `exa`, `tavily`, or `brave` |
| `<provider>.max_results` | integer | `5` | Max search results from that provider |
| `<provider>.api_key` | string | — | API key for `exa`, `tavily`, or `brave`. Moved to the `config_secrets` table when the settings are saved |

**Available providers:**

| Provider | API key required | Notes |
|----------|-----------------|-------|
| `exa` | Yes | Exa AI neural search |
| `tavily` | Yes | Tavily search API |
| `brave` | Yes | Brave Search API |
| `duckduckgo` | No | Free fallback, always last resort |

> **DuckDuckGo fallback:** `duckduckgo` is always tried last if no other provider in `provider_order` succeeds, even if not listed explicitly. No API key is required for DuckDuckGo.

### `tools.web_fetch`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `policy` | string | `allow_all` | `"allow_all"` or `"allowlist"` (only `allowed_domains`) |
| `allowed_domains` | string[] | — | Domains allowed when `policy` is `"allowlist"`, e.g. `["github.com", "*.example.com"]` |
| `blocked_domains` | string[] | — | Domains always blocked, whatever the policy |

### `tools.browser`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable browser automation tool |
| `headless` | boolean | `true` | Run browser in headless mode |
| `remote_url` | string | — | Connect to remote browser (Chrome DevTools Protocol URL) |

### `tools.execApproval`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `security` | string | `full` | `"deny"`, `"allowlist"` (uses the patterns in `allowlist`), or `"full"` |
| `ask` | string | `off` | `"off"`, `"on-miss"` (ask when a command is not in the allowlist), or `"always"` |
| `allowlist` | string[] | — | Glob patterns for allowed commands |

### `tools.mcp_servers`

Object of MCP server configs, keyed by a unique server name (for example `{"filesystem": { ... }}`). Each entry:

| Field | Type | Description |
|-------|------|-------------|
| `transport` | string | `"stdio"`, `"sse"`, `"streamable-http"` |
| `command` | string | Stdio: command to spawn |
| `args` | string[] | Stdio: command arguments |
| `url` | string | SSE/HTTP: server URL |
| `headers` | object | SSE/HTTP: extra HTTP headers, sent as written |
| `env` | object | Stdio: extra environment variables |
| `tool_prefix` | string | Optional prefix for tool names |
| `timeout_sec` | integer | Request timeout (default 60) |
| `enabled` | boolean | Enable/disable the server |

---

## `skills`

Skills storage system configuration.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `storage_dir` | string | `{dataDir}/skills-store/` | Not applied: skill content is always stored in `{dataDir}/skills-store/` |
| `max_upload_size_mb` | integer | `20` | Per-file skill ZIP upload limit in MB. Clamped to the range 1–500; values outside the range snap to the nearest bound. Also settable via `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` or the `skills.max_upload_size_mb` system config key |

### `skills.slash_commands`

Controls explicit slash-command skill activation.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | — | Enable slash-command skill activation |
| `suggest_not_found` | boolean | — | Suggest similar skills when a slash command has no match |
| `partial_matching` | boolean | `false` | Match skills on partial command names |
| `prefix` | string | `/` | Slash-command prefix |

---

## `providers`

Static provider configuration. For most providers the API key can also be set via an environment variable (e.g. `GOCLAW_OPENAI_API_KEY`) — see [Environment Variables](/env-vars). Novita has no environment variable: set its key here or add the provider in the dashboard.

### `providers.novita`

Novita AI — OpenAI-compatible endpoint.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | string | — | Novita AI API key |
| `api_base` | string | `https://api.novita.ai/openai` | API base URL |

```json
{
  "providers": {
    "novita": {
      "api_key": "your-novita-api-key"
    }
  }
}
```

---

## `sessions`

Session scoping is fixed. These settings are deprecated; other values are ignored with a warning at startup.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `scope` | string | `per-sender` | Always `"per-sender"` (each user gets their own session) |
| `dm_scope` | string | `per-channel-peer` | Always `"per-channel-peer"` (direct messages are separated by channel and peer) |

### Per-session queue concurrency

Each session runs through a per-session queue, which limits how many agent runs can execute simultaneously for a single session. The limits for channel messages are fixed and cannot be configured:

| Session | Max simultaneous runs |
|---------|-----------------------|
| DM | `1` (serial, no overlap) |
| Group | `3` (several members can chat at the same time) |

---

## `tts`

Text-to-speech output. Configure a provider and optionally enable auto-TTS.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider` | string | — | TTS provider: `"openai"`, `"elevenlabs"`, `"edge"`, `"minimax"`, `"gemini"` |
| `auto` | string | `off` | When to auto-speak: `"off"`, `"always"`, `"inbound"` (only reply to voice), `"tagged"` |
| `mode` | string | `final` | Which responses to speak: `"final"` (complete reply only) or `"all"` (each streamed chunk) |
| `max_length` | integer | `1500` | Max text length before truncation |
| `timeout_ms` | integer | `30000` | TTS API timeout in milliseconds |

### `tts.openai`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | string | — | OpenAI API key (keep in env: `GOCLAW_TTS_OPENAI_API_KEY`) |
| `api_base` | string | — | Custom endpoint URL |
| `model` | string | `gpt-4o-mini-tts` | TTS model |
| `voice` | string | `alloy` | Voice name |

### `tts.elevenlabs`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | string | — | ElevenLabs API key (keep in env: `GOCLAW_TTS_ELEVENLABS_API_KEY`) |
| `base_url` | string | — | Custom base URL |
| `voice_id` | string | `pMsXgVXv3BLzUgSXRplE` | Voice ID |
| `model_id` | string | `eleven_multilingual_v2` | Model ID |

### `tts.edge`

Microsoft Edge TTS — free, no API key required, and always available.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `voice` | string | `en-US-MichelleNeural` | Voice name (SSML-compatible) |
| `rate` | string | `+0%` | Speech rate adjustment (e.g. `"+10%"`, `"-5%"`) |

### `tts.minimax`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | string | — | MiniMax API key (keep in env: `GOCLAW_TTS_MINIMAX_API_KEY`) |
| `group_id` | string | — | MiniMax GroupId (required; keep in env: `GOCLAW_TTS_MINIMAX_GROUP_ID`) |
| `api_base` | string | `https://api.minimax.io/v1` | API base URL |
| `model` | string | `speech-02-hd` | TTS model |
| `voice_id` | string | `Wise_Woman` | Voice ID |

### `tts.gemini`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | string | — | Google Gemini API key |
| `api_base` | string | — | Custom endpoint URL |
| `voice` | string | `Kore` | Voice name |
| `model` | string | `gemini-3.1-flash-tts-preview` | TTS model |
| `speakers` | string | — | JSON-encoded speaker list for multi-speaker output |

---

## `cron`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `default_timezone` | string | — | IANA timezone for cron expressions when not set per-job (e.g. `"Asia/Ho_Chi_Minh"`, `"America/New_York"`) |
| `job_timeout` | string | `10m` | Max duration of one job run (Go duration) |

Failed jobs are retried up to 3 times, with a backoff that starts at 2 seconds and is capped at 30 seconds. The `max_retries`, `retry_base_delay`, and `retry_max_delay` fields are accepted but do not change this.

---

## `telemetry`

OpenTelemetry OTLP export. Requires build tag `otel` (`go build -tags otel`).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable OTLP export |
| `endpoint` | string | — | OTLP endpoint (e.g. `"localhost:4317"`) |
| `protocol` | string | `grpc` | `"grpc"` or `"http"` |
| `insecure` | boolean | `false` | Skip TLS verification (local dev) |
| `service_name` | string | `goclaw-gateway` | OTEL service name |
| `headers` | object | — | Extra headers (auth tokens for cloud backends) |

---

## `tailscale`

Tailscale tsnet listener. Requires build tag `tsnet` (`go build -tags tsnet`).

| Field | Type | Description |
|-------|------|-------------|
| `hostname` | string | Tailscale machine name (e.g. `"goclaw-gateway"`) |
| `state_dir` | string | Persistent state directory (default: `os.UserConfigDir/tsnet-goclaw`) |
| `ephemeral` | boolean | Remove Tailscale node on exit (default false) |
| `enable_tls` | boolean | Use `ListenTLS` for auto HTTPS certs |

> Auth key is never in config.json — set via `GOCLAW_TSNET_AUTH_KEY` env var only.

---

## `bindings`

Route specific channels/users to a specific agent. Each entry:

```json
{
  "bindings": [
    {
      "agentId": "researcher",
      "match": {
        "channel": "telegram",
        "peer": { "kind": "direct", "id": "123456789" }
      }
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `agentId` | string | Key of the target agent |
| `match.channel` | string | Channel name: `"telegram"`, `"discord"`, `"slack"`, etc. |
| `match.accountId` | string | Bot account ID (optional) |
| `match.peer.kind` | string | `"direct"` or `"group"` |
| `match.peer.id` | string | Chat or group ID |
| `match.guildId` | string | Discord guild ID (optional) |

---

## Team Settings (JSONB)

Team settings are stored in `agent_teams.settings` JSONB and configured via the dashboard, not `config.json`. Key fields:

### `blocker_escalation`

Controls whether `"blocker"` comments on team tasks trigger auto-fail and leader escalation.

```json
{
  "blocker_escalation": {
    "enabled": true
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `blocker_escalation.enabled` | boolean | `true` | When true, a task comment with `comment_type = "blocker"` automatically fails the task and escalates to the team lead |

### `escalation_mode`

Controls how escalation messages are delivered to the team lead.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `escalation_mode` | string | — | Delivery mode for escalation events: `"notify"` (post to lead's session) or `""` (silent) |
| `escalation_actions` | string[] | — | Additional actions to take on escalation (e.g. `["notify"]`) |

---

## v3 Config Keys

The following configuration areas were added or formalized in v3. Most are managed via the dashboard rather than `config.json` directly.

### Knowledge Vault

The vault has no per-agent switches. Async enrichment (auto-summary + semantic linking) runs for the whole gateway, with a fixed similarity threshold of `0.7` for auto-linking. You can choose the LLM it uses in the `gateway` section:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `gateway.background_provider` | string | — | LLM provider for background workers, including vault enrichment (empty = default agent provider) |
| `gateway.background_model` | string | — | Model for background workers |

### Evolution

Agent evolution settings are per-agent. The two `self_evolution_*` flags are stored in the agent's `other_config`; the others are fields of the agent record itself.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `self_evolution_metrics` | boolean | `false` | Record evolution metrics for this agent |
| `self_evolution_suggestions` | boolean | `false` | Run the evolution cron for this agent (analysis + eval). Also needs `self_evolution_metrics` |
| `self_evolve` | boolean | `false` | Allow agent to rewrite its own `SOUL.md` |
| `skill_evolve` | boolean | `false` | Enable `skill_manage` tool for skill creation/patching |
| `skill_nudge_interval` | integer | `15` | Tool-call count before skill nudge fires (`0` = use the default) |

### Edition (Multi-Tenant)

The edition is a preset for the whole gateway process, `standard` or `lite`, not a `config.json` or per-tenant setting. Choose it with the `GOCLAW_EDITION` environment variable; without it, GoClaw uses `standard` with PostgreSQL and `lite` with SQLite. Among other limits, it sets:

| Limit | `standard` | `lite` |
|-------|------------|--------|
| Max concurrent subagent sessions | No edition limit | `2` |
| Max subagent nesting depth | No edition limit | `1` |

---

## Minimal Working Example

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.goclaw/workspace",
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4-5-20250929",
      "max_tool_iterations": 30
    }
  },
  "gateway": {
    "host": "0.0.0.0",
    "port": 18790
  }
}
```

Secrets (`GOCLAW_GATEWAY_TOKEN`, `GOCLAW_OPENROUTER_API_KEY`, `GOCLAW_POSTGRES_DSN`) go in `.env.local`.

---

## What's Next

- [Environment Variables](/env-vars) — full env var reference
- [CLI Commands](/cli-commands) — `goclaw onboard` to generate this file interactively
- [Database Schema](/database-schema) — how agents and providers are stored in PostgreSQL

<!-- goclaw-source: d85bf171 | updated: 2026-06-07 -->
