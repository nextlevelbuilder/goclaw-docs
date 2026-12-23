# Configuration

> How to configure GoClaw with config.json and environment variables.

## Overview

GoClaw uses two layers of configuration: a `config.json` file for structure and environment variables for secrets. The config file supports JSON5 (comments allowed) and is read at startup, so restart the gateway after editing it by hand.

> **Some values move to the database.** At startup, GoClaw copies a set of `config.json` values into the `system_configs` table (keys already there are kept), and the database values then override the file. This covers the default provider, model, `context_window`, and `max_tool_iterations`; the embedding settings; `agents.defaults.allowed_paths`; most `gateway.*` behavior settings (`rate_limit_rpm`, `max_message_chars`, `inbound_debounce_ms`, and similar); `tools.profile`, `tools.rate_limit_per_hour`, `tools.scrub_credentials`, and `tools.browser.*`; the general `tts.*` settings; `cron.default_timezone`; and `channels.pending_compaction`. After the first start, change these from the dashboard (or with the `config.patch` RPC method), not in the file.

## Config File Location

By default, GoClaw looks for `config.json` in the current directory. Override with:

```bash
export GOCLAW_CONFIG=/path/to/config.json
```

## Config Structure

Top-level sections at a glance:

```jsonc
{
  "gateway": { ... },      // HTTP/WS server settings, auth, quotas
  "agents": {              // Agent defaults + default-agent selection
    "defaults": {
      "memory": { ... },         // Semantic memory (embedding, retrieval)
      "compaction": { ... },     // Context compaction thresholds
      "contextPruning": { ... }, // Context pruning policy
      "subagents": { ... },      // Subagent concurrency limits
      "sandbox": { ... }         // Docker sandbox defaults
    },
    "list": { ... }
  },
  "providers": { ... },    // LLM provider settings
  "channels": { ... },     // Channel settings (channels themselves live in the database)
  "tools": { ... },        // Tool policies, MCP servers
  "tts": { ... },          // Text-to-speech
  "sessions": { ... },     // Session scoping
  "cron": { ... },         // Cron settings (jobs live in the database)
  "bindings": [ ... ],     // Agent routing by channel/peer
  "telemetry": { ... },    // OpenTelemetry export
  "tailscale": { ... }     // Tailscale/tsnet networking
}
```

**Important:** Values in `config.json` are used literally — there is no syntax for reading a secret from an environment variable inside the file. Instead, set the matching `GOCLAW_*` environment variable, which overrides the config field:

- `GOCLAW_OPENROUTER_API_KEY` → sets `providers.openrouter.api_key`
- `GOCLAW_TTS_OPENAI_API_KEY` → sets `tts.openai.api_key`

Always keep sensitive values like API keys, tokens, and passwords out of `config.json`: use these environment variables (full list in [Environment Variables](/env-vars)) or enter them in the dashboard.

## Environment Variables

### Required

| Variable | Purpose |
|----------|---------|
| `GOCLAW_GATEWAY_TOKEN` | Bearer token for API/WebSocket auth |
| `GOCLAW_ENCRYPTION_KEY` | AES-256-GCM key for encrypting credentials in DB |
| `GOCLAW_POSTGRES_DSN` | PostgreSQL connection string |

### Provider API Keys

| Variable | Provider |
|----------|----------|
| `GOCLAW_ANTHROPIC_API_KEY` | Anthropic |
| `GOCLAW_OPENAI_API_KEY` | OpenAI |
| `GOCLAW_OPENROUTER_API_KEY` | OpenRouter |
| `GOCLAW_GROQ_API_KEY` | Groq |
| `GOCLAW_GEMINI_API_KEY` | Google Gemini |
| `GOCLAW_DEEPSEEK_API_KEY` | DeepSeek |
| `GOCLAW_MISTRAL_API_KEY` | Mistral |
| `GOCLAW_XAI_API_KEY` | xAI |
| `GOCLAW_MINIMAX_API_KEY` | MiniMax |
| `GOCLAW_COHERE_API_KEY` | Cohere |
| `GOCLAW_PERPLEXITY_API_KEY` | Perplexity |
| `GOCLAW_DASHSCOPE_API_KEY` | DashScope (Alibaba Cloud Model Studio — Qwen API) |
| `GOCLAW_BAILIAN_API_KEY` | Bailian (Alibaba Cloud Model Studio — Coding Plan) |
| `GOCLAW_ZAI_API_KEY` | ZAI |
| `GOCLAW_ZAI_CODING_API_KEY` | ZAI Coding |
| `GOCLAW_OLLAMA_CLOUD_API_KEY` | Ollama Cloud |

### Optional

| Variable | Default | Purpose |
|----------|---------|---------|
| `GOCLAW_CONFIG` | `./config.json` | Config file path |
| `GOCLAW_WORKSPACE` | `~/.goclaw/workspace` | Agent workspace directory |
| `GOCLAW_DATA_DIR` | `~/.goclaw/data` | Data directory |
| `GOCLAW_REDIS_DSN` | — | Redis DSN for the optional cache backend (requires a build with `-tags redis`) |
| `GOCLAW_TSNET_AUTH_KEY` | — | Tailscale auth key |
| `GOCLAW_TRACE_VERBOSE` | `0` | Set to `1` for debug LLM traces |

## Hot Reload

GoClaw does not watch `config.json`: an edit made directly in the file takes effect only after you restart the gateway.

Changes saved from the dashboard (or with the `config.apply` / `config.patch` RPC methods) are written to the file and update the running gateway. Quota limits, the default cron timezone, the web fetch policy, shell deny groups, and TTS settings take effect immediately.

**Exception:** Settings that are read only at startup require a restart. These include the gateway host, port, and rate limit, the sandbox, compaction, and context pruning defaults, MCP servers, and provider credentials defined in `config.json`.

## Gateway Configuration

```jsonc
"gateway": {
  "host": "0.0.0.0",
  "port": 18790,
  // token: set GOCLAW_GATEWAY_TOKEN in the environment
  "owner_ids": ["user123"],
  "max_message_chars": 32000,
  "rate_limit_rpm": 20,
  "allowed_origins": ["https://app.example.com"],
  "injection_action": "warn",
  "inbound_debounce_ms": 0,
  "block_reply": false,
  "tool_status": true,
  "quota": {
    "enabled": true,
    "default": { "hour": 100, "day": 500 },
    "providers": { "anthropic": { "hour": 50 } },
    "channels": { "telegram": { "day": 200 } },
    "groups": { "group_vip": { "hour": 0 } }
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | string | `"0.0.0.0"` | Bind address |
| `port` | int | `18790` | HTTP/WS port |
| `token` | string | — | Bearer token for WS/HTTP auth (set with `GOCLAW_GATEWAY_TOKEN`) |
| `owner_ids` | []string | — | Sender IDs with the "owner" role: full access to sessions, agents, and cron jobs. Quotas and rate limits still apply to owners |
| `max_message_chars` | int | `32000` | Max inbound message length |
| `rate_limit_rpm` | int | `20` | Rate limit in requests per minute, counted per user for WebSocket chat and per token for the HTTP chat API; `0` = disabled |
| `allowed_origins` | []string | — | WebSocket CORS whitelist; empty = allow all |
| `injection_action` | string | `"warn"` | Prompt-injection response: `"log"`, `"warn"`, `"block"`, `"off"` |
| `inbound_debounce_ms` | int | `0` | Merge rapid messages within this window (ms); `0` = disabled for text. Messages with media always get a 1000 ms window when this is `0` or less |
| `block_reply` | bool | `false` | If true, deliver intermediate text to users during tool iterations; `false` keeps it hidden |
| `tool_status` | bool | `true` | Show tool name in streaming preview |
| `task_recovery_interval_sec` | int | `300` | How often (seconds) to check for and recover stalled team tasks |
| `quota` | object | — | Per-user/group request quotas (see below) |

**Quota fields** (`quota.default`, `quota.providers.*`, `quota.channels.*`, `quota.groups.*`):

| Field | Type | Description |
|-------|------|-------------|
| `hour` | int | Max requests per hour; `0` = unlimited |
| `day` | int | Max requests per day |
| `week` | int | Max requests per week |

## Agent Configuration

### Defaults

Agents are stored in the database, and each agent record holds its own provider, model, `max_tokens`, `context_window`, `max_tool_iterations`, and agent type. Change those on the agent itself, in the dashboard. `agents.defaults` supplies the gateway-wide values:

- `contextPruning` and `sandbox` apply to every agent that has no setting of its own.
- `compaction` applies only to agents whose record has no compaction config. Agents created in the dashboard, with the CLI, or over the HTTP API get their own one, so change compaction on the agent.
- `workspace` is the base workspace directory, and `subagents` sets the subagent limits.
- `provider` and `model` are used for agents created over WebSocket without them, for subagents, and as the fallback for background workers.

Agent runs always use a temperature of `0.7`.

```jsonc
"agents": {
  "defaults": {
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "max_tokens": 8192,
    "temperature": 0.7,
    "max_tool_iterations": 30,
    "max_tool_calls": 25,
    "context_window": 200000,
    "workspace": "~/.goclaw/workspace",
    "restrict_to_workspace": true,
    "bootstrapMaxChars": 20000,
    "bootstrapTotalMaxChars": 24000
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider` | string | — | LLM provider ID |
| `model` | string | — | Model name |
| `max_tokens` | int | — | Max output tokens |
| `temperature` | float | `0.7` | Sampling temperature |
| `max_tool_iterations` | int | `30` | Max LLM→tool loops per request |
| `max_tool_calls` | int | `25` | Max total tool calls per request |
| `context_window` | int | — | Context window size in tokens |
| `agent_type` | string | — | Not applied to agents. The type is stored on the agent record, and new agents are created as `predefined` (persistent context: shared identity/soul files + per-user USER.md across sessions) |
| `workspace` | string | `"~/.goclaw/workspace"` | Working directory for file ops |
| `restrict_to_workspace` | bool | `true` | Block file access outside workspace. Agent runs are always restricted, so `false` does not open up file access for agents |
| `bootstrapMaxChars` | int | `20000` | Max chars for a single bootstrap doc |
| `bootstrapTotalMaxChars` | int | `24000` | Max total chars across all bootstrap docs |

> **Note:** `intent_classify` is not a config.json field. It is configured per-agent via the Dashboard (Agent settings → Behavior & UX section) and stored on the agent record in the database.

### Per-Agent Overrides

`agents.list` does not create or configure agents. Create an agent in the dashboard or with `goclaw agent add`, then set its model, tools, skills, workspace, and sandbox on the agent itself. The main use of the list is to choose the default agent. It handles messages that are not already tied to an agent and that no binding matches:

```jsonc
"agents": {
  "list": {
    "code-helper": {
      "max_tool_calls": 40,
      "default": true
    }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| *(entry key)* | string | Key of an agent that already exists in the database |
| `default` | bool | Mark as default agent for unmatched requests. Without a marked entry, the agent with the key `default` is used |
| `displayName` | string | On the entry with the key `default`: bot name used in the "access approved" pairing message |
| `provider` / `model` | string | On the entry with the key `default`: default provider and model for subagents |

## Memory

Semantic memory stores and retrieves conversation context using vector embeddings.

In `config.json`, `agents.defaults.memory` only seeds the embedding settings:

```jsonc
// under agents.defaults
"memory": {
  "embedding_provider": "openai",
  "embedding_model": "text-embedding-3-small",
  "max_chunk_len": 1000
}
```

The other fields below have no effect there. Set them per agent, in the agent's own memory config (dashboard, or `memory_config` in the agent API).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable semantic memory |
| `embedding_provider` | string | auto | Name of a provider added in the dashboard, or `""` to use the first provider with embeddings enabled |
| `embedding_model` | string | `"text-embedding-3-small"` | Embedding model |
| `max_results` | int | `6` | Max memory chunks retrieved per query |
| `max_chunk_len` | int | `1000` | Max characters per memory chunk |
| `vector_weight` | float | `0.7` | Weight for vector similarity score |
| `text_weight` | float | `0.3` | Weight for text (BM25) score |
| `min_score` | float | — | Minimum score threshold for retrieval (no threshold unless set) |

## Compaction

Controls when and how GoClaw compacts long conversation histories to stay within context limits.

```jsonc
// under agents.defaults
"compaction": {
  "reserveTokensFloor": 20000,
  "maxHistoryShare": 0.85,
  "keepLastMessages": 4,
  "memoryFlush": {
    "enabled": true,
    "prompt": "",
    "systemPrompt": ""
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `reserveTokensFloor` | int | `0` | Extra tokens held back from the history budget, on top of the response limit |
| `maxHistoryShare` | float | `0.85` | Max fraction of context window used by history |
| `keepLastMessages` | int | `4` | Always keep the N most recent messages |
| `memoryFlush.enabled` | bool | `true` | Flush content to memory whenever compaction triggers |
| `memoryFlush.prompt` | string | — | Custom user prompt for summarization |
| `memoryFlush.systemPrompt` | string | — | Custom system prompt for summarization |

## Context Pruning

Prunes old tool results from context when approaching limits.

```jsonc
// under agents.defaults
"contextPruning": {
  "mode": "cache-ttl",
  "keepLastAssistants": 3,
  "softTrimRatio": 0.3,
  "hardClearRatio": 0.5,
  "minPrunableToolChars": 50000,
  "softTrim": {
    "maxChars": 6000,
    "headChars": 3000,
    "tailChars": 3000
  },
  "hardClear": {
    "enabled": true,
    "placeholder": "[Old tool result content cleared]"
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mode` | string | `"cache-ttl"` | `"cache-ttl"` (prune by age) or `"off"`. Pruning is on for every agent unless you set `"off"` |
| `keepLastAssistants` | int | `3` | Keep N most recent assistant turns intact |
| `softTrimRatio` | float | `0.3` | Start soft trim when context exceeds this ratio of context window |
| `hardClearRatio` | float | `0.5` | Start hard clear when context exceeds this ratio |
| `minPrunableToolChars` | int | `50000` | Minimum total tool chars before pruning activates |
| `softTrim.maxChars` | int | `6000` | Tool results longer than this are trimmed |
| `softTrim.headChars` | int | `3000` | Chars to keep from the start of a trimmed result |
| `softTrim.tailChars` | int | `3000` | Chars to keep from the end of a trimmed result |
| `hardClear.enabled` | bool | `true` | Enable hard clear of very old tool results |
| `hardClear.placeholder` | string | `"[Old tool result content cleared]"` | Text to replace cleared results |

## Subagents

Controls how agents can spawn child agents.

```jsonc
// under agents.defaults
"subagents": {
  "maxConcurrent": 20,
  "maxSpawnDepth": 1,
  "maxChildrenPerAgent": 5,
  "archiveAfterMinutes": 60,
  "model": "anthropic/claude-haiku-4-5-20251001"
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `maxConcurrent` | int | `20` | Max subagents running simultaneously (code fallback when no config.json: `8`) |
| `maxSpawnDepth` | int | `1` | Max nesting depth (1–5); `1` = only root can spawn |
| `maxChildrenPerAgent` | int | `5` | Max children per parent agent (1–20) |
| `archiveAfterMinutes` | int | `60` | Archive idle subagents after this duration |
| `model` | string | — | Default model for subagents (overrides agent defaults) |

## Sandbox

Docker-based isolation for code execution. Can be set globally or overridden per agent.

```jsonc
// under agents.defaults
"sandbox": {
  "mode": "non-main",
  "image": "goclaw-sandbox:bookworm-slim",
  "workspace_access": "rw",
  "scope": "session",
  "memory_mb": 512,
  "cpus": 1.0,
  "timeout_sec": 300,
  "network_enabled": false,
  "read_only_root": true,
  "setup_command": "",
  "env": { "MY_VAR": "value" },
  "user": "",
  "tmpfs_size_mb": 0,
  "max_output_bytes": 1048576,
  "idle_hours": 24,
  "max_age_days": 7,
  "prune_interval_min": 5
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mode` | string | `"off"` | `"off"`, `"non-main"`, or `"all"`. `"non-main"` and `"all"` both sandbox every agent |
| `image` | string | `"goclaw-sandbox:bookworm-slim"` | Docker image |
| `workspace_access` | string | `"rw"` | Mount workspace: `"none"`, `"ro"`, `"rw"` |
| `scope` | string | `"session"` | `"session"`, `"agent"`, or `"shared"`. Every value gives each session its own container |
| `memory_mb` | int | `512` | Memory limit (MB) |
| `cpus` | float | `1.0` | CPU quota |
| `timeout_sec` | int | `300` | Max execution time per command |
| `network_enabled` | bool | `false` | Allow network access inside container |
| `read_only_root` | bool | `true` | Read-only root filesystem |
| `setup_command` | string | — | Shell command run on container start |
| `env` | map | — | Extra environment variables |
| `max_output_bytes` | int | `1048576` | Max stdout+stderr per command (default 1 MB) |
| `idle_hours` | int | `24` | Prune containers idle longer than this |
| `max_age_days` | int | `7` | Prune containers older than this |
| `prune_interval_min` | int | `5` | How often to run container pruning |

## Providers

API keys come from the environment variables listed under **Provider API Keys** above or from the dashboard. Use this block for the non-secret settings:

```jsonc
"providers": {
  "openai":      { "api_base": "https://openai-proxy.example.com/v1" },
  "ollama":      { "host": "http://localhost:11434" },
  "claude_cli":  {
    "cli_path": "/usr/local/bin/claude",
    "model": "claude-opus-4-5",
    "base_work_dir": "/tmp/claude-work",
    "perm_mode": "bypassPermissions"
  },
  "acp": {
    "binary": "claude",
    "args": [],
    "model": "claude-sonnet-4-5",
    "work_dir": "/tmp/acp-work",
    "idle_ttl": "5m",
    "perm_mode": "approve-all"
  }
}
```

**Notes:**
- Every key-based provider (`anthropic`, `openai`, `openrouter`, `groq`, `gemini`, `deepseek`, `mistral`, `xai`, `minimax`, `cohere`, `perplexity`, `dashscope`, `bailian`, `zai`, `zai_coding`, `ollama_cloud`) accepts `api_key` and `api_base`
- `ollama` — local Ollama; no API key required, only `host`
- `claude_cli` — runs Claude via CLI subprocess; special fields: `cli_path`, `base_work_dir`, `perm_mode`
- `acp` — orchestrates any ACP-compatible agent (Claude Code, Codex CLI, Gemini CLI) as a subprocess over JSON-RPC 2.0 stdio

**ACP provider fields:**

| Field | Type | Description |
|-------|------|-------------|
| `binary` | string | Agent binary name or path (e.g. `"claude"`, `"codex"`) |
| `args` | []string | Extra arguments passed on spawn |
| `model` | string | Default model/agent name |
| `work_dir` | string | Base workspace directory for agent processes |
| `idle_ttl` | string | How long an idle process is kept alive (Go duration, e.g. `"5m"`) |
| `perm_mode` | string | Tool permission mode: `"approve-all"` (default), `"approve-reads"`, `"deny-all"` |

## Channels

Channels run from channel instances stored in the database. Create them, with their tokens, in the dashboard or with `goclaw channels add`. The gateway does not start a channel from the `channels` section of `config.json` or from a token variable such as `GOCLAW_TELEGRAM_TOKEN`. The blocks below show example settings for each channel type, and the tables list the defaults; set them on the channel instance, where the dashboard offers them. The gateway still reads [Pending Compaction](#pending-compaction) and the `stt_*` proxy settings from `config.json`.

### Telegram

```jsonc
"telegram": {
  "enabled": true,
  // token: enter it when you create the channel
  "proxy": "",
  "api_server": "",
  "allow_from": ["123456789"],
  "dm_policy": "pairing",
  "group_policy": "allowlist",
  "require_mention": true,
  "history_limit": 200,
  "dm_stream": false,
  "group_stream": false,
  "draft_transport": true,
  "reasoning_stream": true,
  "reaction_level": "full",
  "media_max_bytes": 20971520,
  "link_preview": true,
  "block_reply": false,
  "stt_proxy_url": "",
  "stt_api_key": "",
  "stt_tenant_id": "",
  "stt_timeout_seconds": 30,
  "voice_agent_id": "",
  "groups": {
    "-100123456789": { "agent_id": "code-helper", "require_mention": false }
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `token` | string | — | Bot token from @BotFather |
| `proxy` | string | — | HTTP/SOCKS5 proxy URL |
| `api_server` | string | — | Custom Telegram Bot API server URL (e.g. `"http://localhost:8081"`) |
| `allow_from` | []string | — | Allowlisted user/chat IDs; empty = allow all |
| `dm_policy` | string | `"pairing"` | DM access: `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `"pairing"` | Group access: `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | bool | `true` | Require @bot mention in groups |
| `history_limit` | int | `200` | Max pending group messages for context; `0` = use the default |
| `dm_stream` | bool | `false` | Stream responses in DMs |
| `group_stream` | bool | `false` | Stream responses in groups |
| `draft_transport` | bool | `true` | Use `sendMessageDraft` for DM streaming (stealth preview — no per-edit notifications) |
| `reasoning_stream` | bool | `true` | Show reasoning as a separate message when the provider emits thinking events |
| `reaction_level` | string | `"off"` | Emoji reactions: `"off"`, `"minimal"`, `"full"` |
| `media_max_bytes` | int | `20971520` | Max media file size (default 20 MB) |
| `link_preview` | bool | `true` | Show link previews |
| `block_reply` | bool | — | Override gateway `block_reply` for this channel (unset = inherit) |
| `stt_*` | — | — | Speech-to-text config (proxy URL, API key, tenant, timeout) |
| `voice_agent_id` | string | — | Agent to handle voice messages |
| `groups` | map | — | Per-group overrides keyed by chat ID |

### Discord

```jsonc
"discord": {
  "enabled": true,
  // token: enter it when you create the channel
  "allow_from": [],
  "dm_policy": "open",
  "group_policy": "open",
  "require_mention": true,
  "history_limit": 200,
  "block_reply": false,
  "media_max_bytes": 26214400,
  "stt_api_key": "",
  "stt_timeout_seconds": 30,
  "voice_agent_id": ""
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `token` | string | — | Discord bot token |
| `allow_from` | []string | — | Allowlisted user IDs |
| `dm_policy` | string | `"pairing"` | DM policy: `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `"pairing"` | Server/channel policy |
| `require_mention` | bool | `true` | Require @mention in channels |
| `history_limit` | int | `200` | Max pending group messages for context; `0` = use the default |
| `media_max_bytes` | int | `26214400` | Max media size (default 25 MB) |
| `block_reply` | bool | — | Override gateway `block_reply` for this channel (unset = inherit) |
| `stt_*` | — | — | Speech-to-text config |
| `voice_agent_id` | string | — | Agent for voice messages |

### Slack

```jsonc
"slack": {
  "enabled": true,
  // tokens: enter them when you create the channel
  "allow_from": [],
  "dm_policy": "pairing",
  "group_policy": "open",
  "require_mention": true,
  "history_limit": 200,
  "dm_stream": false,
  "group_stream": false,
  "native_stream": false,
  "reaction_level": "minimal",
  "block_reply": false,
  "debounce_delay": 300,
  "thread_ttl": 24,
  "media_max_bytes": 20971520
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `bot_token` | string | — | Bot OAuth token (`xoxb-...`) |
| `app_token` | string | — | App-level token for Socket Mode (`xapp-...`) |
| `user_token` | string | — | User OAuth token (`xoxp-...`) |
| `allow_from` | []string | — | Allowlisted user IDs |
| `dm_policy` | string | `"pairing"` | DM access policy |
| `group_policy` | string | `"pairing"` | Channel access policy |
| `require_mention` | bool | `true` | Require @mention in channels |
| `native_stream` | bool | `false` | Use Slack native streaming API |
| `debounce_delay` | int | `300` | Message debounce in milliseconds |
| `thread_ttl` | int | `24` | Hours to maintain thread context; `0` = disabled (always require @mention) |
| `media_max_bytes` | int | `20971520` | Max media size (default 20 MB) |

### WhatsApp

```jsonc
"whatsapp": {
  "enabled": true,
  "allow_from": [],
  "dm_policy": "pairing",
  "group_policy": "pairing",
  "require_mention": false,
  "history_limit": 200,
  "block_reply": false
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `allow_from` | []string | — | Allowlisted phone numbers/JIDs |
| `dm_policy` | string | `"pairing"` | DM access policy |
| `group_policy` | string | `"pairing"` | Group access policy |
| `require_mention` | bool | `false` | Only respond in groups when @mentioned |
| `history_limit` | int | `200` | Max pending group messages for context; `0` = use the default |
| `block_reply` | bool | — | Override gateway `block_reply` for this channel (unset = inherit) |

### Zalo

```jsonc
"zalo": {
  "enabled": true,
  // token: enter it when you create the channel
  "allow_from": [],
  "dm_policy": "pairing",
  "webhook_url": "https://example.com/zalo/webhook",
  "webhook_secret": "your-webhook-secret",
  "media_max_mb": 5,
  "block_reply": false
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `token` | string | — | Zalo OA access token |
| `allow_from` | []string | — | Allowlisted user IDs |
| `dm_policy` | string | `"pairing"` | DM access policy |
| `webhook_url` | string | — | Public webhook URL for Zalo callbacks |
| `webhook_secret` | string | — | Webhook signature secret |
| `media_max_mb` | int | `5` | Max media size (MB) |
| `block_reply` | bool | — | Override gateway `block_reply` for this channel (unset = inherit) |

### Zalo Personal

```jsonc
"zalo_personal": {
  "enabled": true,
  "allow_from": ["1234567890"],
  "dm_policy": "allowlist",
  "group_policy": "allowlist",
  "require_mention": true,
  "history_limit": 200,
  "credentials_path": "./zalo-creds.json",
  "block_reply": false
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `allow_from` | []string | — | Allowlisted user IDs |
| `dm_policy` | string | `"allowlist"` | DM access policy |
| `group_policy` | string | `"allowlist"` | Group access policy |
| `require_mention` | bool | `true` | Require mention in groups |
| `history_limit` | int | `200` | Max pending group messages for context; `0` = use the default |
| `credentials_path` | string | — | Path to Zalo session credentials file |
| `block_reply` | bool | — | Override gateway `block_reply` for this channel (unset = inherit) |

### Larksuite

JSON key: `"feishu"`

```jsonc
"feishu": {
  "enabled": true,
  // credentials: enter them when you create the channel
  "domain": "lark",
  "connection_mode": "websocket",
  "webhook_port": 3000,
  "webhook_path": "/feishu/events",
  "allow_from": [],
  "dm_policy": "pairing",
  "group_policy": "open",
  "group_allow_from": [],
  "require_mention": true,
  "topic_session_mode": "disabled",
  "text_chunk_limit": 4000,
  "media_max_mb": 30,
  "render_mode": "auto",
  "streaming": true,
  "reaction_level": "minimal",
  "history_limit": 200,
  "block_reply": false,
  "stt_api_key": "",
  "stt_timeout_seconds": 30,
  "voice_agent_id": ""
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `app_id` / `app_secret` | string | — | Larksuite app credentials |
| `encrypt_key` | string | — | Event encryption key |
| `verification_token` | string | — | Webhook verification token |
| `domain` | string | `"lark"` | `"lark"`, `"feishu"`, or custom base URL |
| `connection_mode` | string | `"websocket"` | `"websocket"` or `"webhook"` |
| `webhook_port` | int | `3000` | Port for webhook mode |
| `webhook_path` | string | `"/feishu/events"` | Path for webhook events |
| `group_allow_from` | []string | — | Allowlisted group IDs |
| `topic_session_mode` | string | `"disabled"` | Thread/topic session handling |
| `text_chunk_limit` | int | `4000` | Max characters per message chunk |
| `render_mode` | string | `"auto"` | Message rendering: `"auto"`, `"raw"`, `"card"` |
| `streaming` | bool | `true` | Enable streaming responses |
| `media_max_mb` | int | `30` | Max media size (MB) |

### Pending Compaction

Auto-compacts long channel histories.

```jsonc
"channels": {
  "pending_compaction": {
    "threshold": 200,
    "keep_recent": 40,
    "max_tokens": 4096,
    "provider": "openrouter",
    "model": "anthropic/claude-haiku-4-5-20251001"
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `threshold` | int | `200` | Compact when pending messages exceed this count |
| `keep_recent` | int | `40` | Always keep this many recent messages |
| `max_tokens` | int | `4096` | Max tokens for compaction summary |
| `provider` | string | — | Provider for compaction LLM call |
| `model` | string | — | Model for compaction LLM call |

## Tools

```jsonc
"tools": {
  "profile": "coding",
  "allow": ["bash", "read_file"],
  "deny": ["web_search"],
  "alsoAllow": ["special_tool"],
  "rate_limit_per_hour": 150,
  "scrub_credentials": true,
  "execApproval": {
    "security": "allowlist",
    "ask": "on-miss"
  },
  "web_fetch": {
    "policy": "allow_all",
    "allowed_domains": [],
    "blocked_domains": []
  },
  "browser": { "enabled": true, "headless": true },
  "byProvider": {
    "anthropic": { "profile": "full" }
  },
  "mcp_servers": {
    "filesystem": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"],
      "enabled": true,
      "tool_prefix": "fs_",
      "timeout_sec": 60
    },
    "remote-api": {
      "transport": "streamable-http",
      "url": "https://api.example.com/mcp",
      "headers": { "Authorization": "Bearer your-mcp-api-key" },
      "enabled": true
    }
  }
}
```

**Tool policy fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `profile` | string | — | Tool preset: `"minimal"`, `"coding"`, `"messaging"`, `"full"` |
| `allow` | []string | — | Explicitly allowed tool IDs |
| `deny` | []string | — | Explicitly denied tool IDs |
| `alsoAllow` | []string | — | Add tools on top of current profile |
| `rate_limit_per_hour` | int | `150` | Max tool calls per hour, counted per session (`0` = disabled) |
| `scrub_credentials` | bool | `true` | Redact credentials from tool outputs |

**Web fetch policy (`tools.web_fetch`):**

| Field | Type | Description |
|-------|------|-------------|
| `policy` | string | `"allow_all"` or `"allowlist"` |
| `allowed_domains` | []string | Domains allowed when policy is `"allowlist"` |
| `blocked_domains` | []string | Domains always blocked |

Web search providers are not configured in `config.json`. Set their order and API keys in the dashboard, in the `web_search` tool settings.

**MCP server fields (`tools.mcp_servers.*`):**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `transport` | string | — | `"stdio"`, `"sse"`, `"streamable-http"` |
| `command` | string | — | Executable for stdio transport |
| `args` | []string | — | Args for stdio command |
| `env` | map | — | Environment variables for stdio process |
| `url` | string | — | URL for SSE/HTTP transport |
| `headers` | map | — | HTTP headers, sent as written. `env:NAME` works only for a few non-secret variables such as `HOME` or `LANG`; with any other name the server is skipped |
| `enabled` | bool | `true` | Enable/disable this server |
| `tool_prefix` | string | — | Prefix added to all tools from this server |
| `timeout_sec` | int | `60` | Request timeout |

**Per-agent/per-provider tool policy** supports the same fields plus:

| Field | Type | Description |
|-------|------|-------------|
| `toolCallPrefix` | string | Prefix to strip from the model's tool call names (per agent) |
| `wait` | object | `{ "min_ms": 0, "max_ms": 0 }` bounds for the `wait` tool (per agent) |

## Exec Approval

Controls code execution safety:

**`security`** — What commands are allowed:

| Value | Behavior |
|-------|----------|
| `deny` | Block all shell commands |
| `allowlist` | Only execute allowlisted commands |
| `full` | Allow all shell commands |

**`ask`** — When to prompt for approval:

| Value | Behavior |
|-------|----------|
| `off` | Never ask, auto-approve based on security level |
| `on-miss` | Ask when command is not in the allowlist |
| `always` | Ask for every command |

```jsonc
// Restrictive: only allowlisted commands, ask for anything else
"execApproval": { "security": "allowlist", "ask": "on-miss" }

// Permissive: allow all, never ask
"execApproval": { "security": "full", "ask": "off" }

// Locked down: block all execution
"execApproval": { "security": "deny", "ask": "off" }
```

| Scenario | Recommended setting |
|----------|---------------------|
| Learning / Local | `"security": "allowlist", "ask": "on-miss"` |
| Personal Use | `"security": "full", "ask": "always"` |
| Production | `"security": "deny", "ask": "off"` |
| Experimental | `"security": "full", "ask": "off"` |

## TTS

Text-to-speech for voice output on supported channels. Keep the API keys in the environment (`GOCLAW_TTS_OPENAI_API_KEY`, `GOCLAW_TTS_ELEVENLABS_API_KEY`, `GOCLAW_TTS_MINIMAX_API_KEY`) or set them in the dashboard.

```jsonc
"tts": {
  "provider": "openai",
  "auto": "off",
  "mode": "final",
  "max_length": 1500,
  "timeout_ms": 30000,
  "openai": {
    "api_base": "",
    "model": "gpt-4o-mini-tts",
    "voice": "alloy"
  },
  "elevenlabs": {
    "base_url": "",
    "voice_id": "",
    "model_id": "eleven_multilingual_v2"
  },
  "edge": {
    "voice": "en-US-MichelleNeural",
    "rate": ""
  },
  "minimax": {
    "group_id": "",
    "api_base": "",
    "model": "speech-02-hd",
    "voice_id": "Wise_Woman"
  },
  "gemini": {
    "api_base": "",
    "voice": "Kore",
    "model": "gemini-3.1-flash-tts-preview"
  }
}
```

Edge TTS needs no API key and is always available.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider` | string | — | Active TTS provider: `"openai"`, `"elevenlabs"`, `"edge"`, `"minimax"`, `"gemini"` |
| `auto` | string | `"off"` | Auto-speak mode: `"off"`, `"always"`, `"inbound"`, `"tagged"` |
| `mode` | string | `"final"` | Speak `"final"` response only, or `"all"` chunks |
| `max_length` | int | `1500` | Max characters per TTS request |
| `timeout_ms` | int | `30000` | TTS request timeout (ms) |

## Sessions

Session scoping is fixed: each sender gets their own session, and direct messages are separated by channel and peer. The settings below are deprecated; other values are ignored with a warning at startup.

```jsonc
"sessions": {
  "scope": "per-sender",
  "dm_scope": "per-channel-peer"
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `scope` | string | `"per-sender"` | Always `"per-sender"` |
| `dm_scope` | string | `"per-channel-peer"` | Always `"per-channel-peer"` |

> **Note:** Sessions are stored in the database set by `GOCLAW_POSTGRES_DSN`, not by a field in config.json. Redis (`GOCLAW_REDIS_DSN`) is only an optional cache.

## Cron

Settings for scheduled tasks that trigger agent actions. The jobs themselves are stored in the database: create them in the dashboard or ask an agent to schedule one.

```jsonc
"cron": {
  "default_timezone": "America/New_York",
  "job_timeout": "10m"
}
```

**cron fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `default_timezone` | string | — | IANA timezone for cron expressions (e.g. `"America/New_York"`) |
| `job_timeout` | string | `"10m"` | Max duration of one job run |

Failed jobs are retried up to 3 times, with a backoff that starts at 2 seconds and is capped at 30 seconds. The `max_retries`, `retry_base_delay`, and `retry_max_delay` fields are accepted but do not change this.

## Bindings

Routes specific channels/peers to specific agents.

```jsonc
"bindings": [
  {
    "agentId": "code-helper",
    "match": {
      "channel": "telegram",
      "accountId": "",
      "peer": { "kind": "direct", "id": "123456789" }
    }
  },
  {
    "agentId": "support-bot",
    "match": {
      "channel": "discord",
      "guildId": "987654321"
    }
  }
]
```

| Field | Type | Description |
|-------|------|-------------|
| `agentId` | string | Key of the target agent |
| `match.channel` | string | Channel name: `"telegram"`, `"discord"`, `"slack"`, etc. |
| `match.accountId` | string | Specific account/bot ID (for multi-account setups) |
| `match.peer.kind` | string | `"direct"` (DM) or `"group"` |
| `match.peer.id` | string | User ID or group/chat ID |
| `match.guildId` | string | Discord server ID |

## Telemetry

OpenTelemetry export for traces and metrics.

```jsonc
"telemetry": {
  "enabled": false,
  "endpoint": "otel-collector:4317",
  "protocol": "grpc",
  "insecure": true,
  "service_name": "goclaw-gateway",
  "headers": {
    "x-api-key": "your-otel-api-key"
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `false` | Enable OTLP export |
| `endpoint` | string | — | OTLP collector endpoint as `host:port`, without a scheme |
| `protocol` | string | `"grpc"` | `"grpc"` or `"http"` |
| `insecure` | bool | `false` | Connect without TLS; set to `true` for a plaintext collector |
| `service_name` | string | `"goclaw-gateway"` | Service name in traces |
| `headers` | map | — | Additional headers, sent as written |

## Tailscale

Expose GoClaw on a Tailscale network using tsnet.

```jsonc
"tailscale": {
  "hostname": "goclaw",
  "state_dir": "./data/tailscale",
  "ephemeral": false,
  "enable_tls": true
}
```

> **Note:** Auth key must be set via `GOCLAW_TSNET_AUTH_KEY` environment variable — it cannot be set in config.json.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `hostname` | string | — | Hostname on your Tailnet |
| `state_dir` | string | — | Directory for Tailscale state files |
| `ephemeral` | bool | `false` | Register as ephemeral node (removed on disconnect) |
| `enable_tls` | bool | `false` | Enable automatic HTTPS certs via Tailscale |

## Common Issues

| Problem | Solution |
|---------|----------|
| Config not loading | Check `GOCLAW_CONFIG` path; ensure valid JSON5 syntax |
| Edits to `config.json` have no effect | Restart the gateway. If the value is one that moves to the database (see **Overview** above), change it in the dashboard |
| API key not found | Ensure env var is exported in current shell session |
| Quota errors | Check `gateway.quota` settings |
| Sandbox not starting | Ensure Docker is running; verify the block is under `agents.defaults.sandbox` and check its `image` |
| MCP server not connecting | Check `transport` type, `command`/`url`, and server logs |

## What's Next

- [Web Dashboard Tour](/dashboard-tour) — Configure visually instead of editing JSON
- [Agents Explained](/agents-explained) — Deep dive into agent configuration
- [Tools Overview](/tools-overview) — Available tools and categories

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
