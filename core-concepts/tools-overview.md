# Tools Overview

> The 50+ built-in tools agents can use, organized by category.

## Overview

Tools are how agents interact with the world beyond generating text. An agent can search the web, read files, run code, query memory, collaborate via agent teams, and more. GoClaw includes 50+ built-in tools, extensible via MCP servers and skills.

## Tool Categories

| Category | Tools | What They Do |
|----------|-------|-------------|
| **Filesystem** (`group:fs`) | read_file, write_file, edit, list_files | Read, write, edit, and list files in the agent workspace |
| **Runtime** (`group:runtime`) | exec, wait | Run shell commands, including CLI tools with injected credentials; pause execution between tool calls (`wait` — see below) |
| **Web** (`group:web`) | web_search, web_fetch | Search the web (Exa, Tavily, Brave, DuckDuckGo) and fetch pages |
| **Memory** (`group:memory`) | memory_search, memory_get, memory_expand | Query long-term memory (hybrid vector + FTS search); expand full episodic content by ID (L2 retrieval). `memory_expand` is not part of `group:memory` |
| **Knowledge** (no group) | knowledge_graph_search | Search entities and relationships in the knowledge graph |
| **Vault** (`group:vault`) | vault_search, vault_read | Search and read vault documents; governed by the `group:vault` policy group |
| **Sessions** (`group:sessions`) | sessions_list, sessions_history, sessions_send, session_status, spawn | Manage conversation sessions; spawn subagents |
| **Teams** (`group:team`) | team_tasks | Collaborate with agent teams via the shared task board |
| **Automation** (`group:automation`) | cron | Schedule recurring jobs |
| **Delegation** (no group) | delegate | Hand a task to another agent connected by an agent link |
| **Messaging** (`group:messaging`) | message, create_forum_topic, list_group_members | Send messages; create Telegram forum topics; list the members of the current group chat |
| **Media Generation** (no group) | create_image, create_audio, create_video, tts, image_generation | Generate images, audio, video, and text-to-speech; `image_generation` is a native tool for Codex/OpenAI-compat (tri-level gate: provider capability + `other_config.allow_image_generation` + header `x-goclaw-no-image-gen`) — see [Media Generation](/advanced/media-generation) |
| **Browser** (`group:ui`) | browser | Navigate web pages, take screenshots, interact with elements |
| **Media Reading** (no group) | read_image, read_audio, read_document, read_video | Analyze images (file, attachment, or URL), transcribe audio, extract documents (PDF, DOCX, images; optional local-first extraction via pdftotext/pandoc), analyze video (file or URL) — see [Media Generation](/advanced/media-generation) |
| **Skills** (no group) | skill_search, use_skill, publish_skill, skill_manage | Discover, invoke, publish, and manage skills |
| **Other** (no group) | datetime, heartbeat, send_file | Get the current date/time; manage the agent's heartbeat; deliver an existing file as an attachment |

### web_search Providers

`web_search` supports four providers, tried in order:

| Provider | Notes |
|----------|-------|
| **Exa** | Requires an API key (`exa.api_key` in the tool settings) |
| **Tavily** | Requires an API key (`tavily.api_key` in the tool settings) |
| **Brave** | Requires an API key (`brave.api_key` in the tool settings) |
| **DuckDuckGo** | Free fallback — used last if no API keys for the others |

> **Breaking change (v3.2+):** `config.json5 tools.web.*` has been removed. Configuration is now tenant-only. Existing keys are auto-migrated on first startup (data hook 055).

Configure `web_search` via the dashboard (**Config → Tools → Web Search**) or the API:

```bash
# Set provider order and API keys via tenant-config API
PUT /v1/tools/builtin/web_search/tenant-config
{
  "settings": {
    "provider_order": ["exa", "tavily", "brave", "duckduckgo"],
    "brave": { "enabled": true, "max_results": 5, "api_key": "your-brave-key" },
    "exa": { "enabled": false }
  }
}
```

API keys are moved out of the settings into the config secrets store and are not returned by the API. GoClaw does not read search API keys from environment variables.

DuckDuckGo requires no API key and is always available as the final fallback — it cannot be disabled.

### v3 Memory & Vault Tools

**Memory layers** (v3 two-tier retrieval):

| Tool | Layer | Description |
|------|-------|-------------|
| `memory_search` | L1 | BM25 + vector hybrid search; returns abstracts and scores |
| `memory_expand` | L2 | Load full episodic summary by ID from `memory_search` results |

Use `memory_search` first to discover relevant episodic IDs, then `memory_expand` for the complete content. This saves tokens when only a few entries are relevant.

**Vault linking** is now handled automatically by the enrichment pipeline. See [Knowledge Vault](../advanced/knowledge-vault.md).

> `vault_link` and `vault_backlinks` have been removed. Explicit wikilink creation and backlink tracing are no longer needed — the enrichment pipeline manages document relationships automatically.

**BytePlus media generation**: `create_image` and `create_video` can use a configured `byteplus` provider. Image generation uses Seedream; video generation uses Seedance and polls `/text-to-video-pro/status/{id}` until the job completes.

> Additional tools like `mcp_tool_search` and channel-specific tools are registered dynamically. Tool groups can be referenced with `group:` prefix in allow/deny lists (e.g., `group:fs`). An unknown group name matches nothing, so for tools marked "no group" above, list the tool names instead. `group:goclaw` covers most built-in tools, but not `send_file`.

> **Delegation note**: The `delegate` tool hands a task to another agent and requires an agent link from the calling agent to the target. Inside a team, leads delegate by creating tasks on the shared board (`team_tasks`) with an assignee. `spawn` only clones the calling agent and does not accept a target agent. See [Agent Teams](../agent-teams/what-are-teams.md).

### `wait` — Pause Between Tool Calls

The built-in `wait` tool suspends the current agent's tool sequence for a bounded duration. It is useful for rate-limit spacing, polling intervals, or waiting for an external async job to finish before the next tool call.

| Field | Type | Notes |
|------|------|-------|
| `timeMs` | integer (required) | Duration in milliseconds. Default bounds: `100` ≤ `timeMs` ≤ `300000` (5 minutes). |
| `reason` | string (optional) | Free-form reason logged with the wait result; useful in traces and debugging. |

The minimum and maximum bounds can be tuned per-deployment via the tool's runtime config; defaults are 100 ms and 300 000 ms.

> **Not the same as `spawn(action=wait)`:** `wait` is a top-level built-in tool that pauses **the calling agent** for `timeMs` milliseconds. The `spawn(action=wait)` pattern (also called **WaitAll**, see below) is a delegation primitive that blocks the parent **until previously spawned subagents finish**. Use `wait` for time-based pauses; use `spawn(action=wait)` for fan-out/fan-in delegation.

### `read_document` Local-First Extraction

`read_document` analyzes PDF, DOCX, and images of documents. By default it sends the file to a cloud vision provider. You can opt into **local-first extraction** that runs `pdftotext` (PDF) and `pandoc --sandbox` (DOCX) on the host *before* any cloud call, configured via the `document_parser` block:

```json
{
  "local_first": false,
  "max_pages": 200,
  "timeout_sec": 30,
  "min_text_len": 16
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `local_first` | `false` | Enable local extraction (opt-in). Requires `pdftotext`/`pandoc` on PATH — present in the `full` Docker variant or builds with `ENABLE_FULL_SKILLS=true` |
| `max_pages` | `200` | PDF page limit; passed to `pdftotext -l` |
| `timeout_sec` | `30` | Per-extraction timeout; the process group is killed on timeout |
| `min_text_len` | `16` | Minimum characters (after trim) for a successful extraction; shorter output triggers cloud fallback |

Config is captured at startup (not hot-reloaded), but binary availability is re-checked per call so a runtime install is detected without a restart. Any extraction miss — disabled, unsupported MIME, missing binary, timeout, or too-little text (e.g. a scanned image-only PDF) — transparently falls back to the cloud vision chain with no caller-visible difference.

## Tool Execution Flow

When an agent calls a tool:

```mermaid
graph LR
    A[Agent calls tool] --> C[Inject context<br/>channel, user, session]
    C --> R[Rate limit check]
    R --> E[Execute tool]
    E --> S[Scrub credentials]
    S --> L[Return to LLM]
```

1. **Context injection** — Channel, chat ID, user ID, and sandbox key are injected
2. **Rate limit** — Per-session rate limiter prevents abuse
3. **Execute** — The tool runs and produces output
4. **Scrub** — Credentials and sensitive data are removed from output
5. **Return** — Clean result goes back to the LLM for the next iteration

### Parallel vs Sequential Scheduling

When the LLM emits **multiple** tool calls in one turn, GoClaw decides whether to run them concurrently. Only registered **read-only** tools are eligible for bounded-parallel raw I/O. Mutating, async, MCP-bridged (`mcp_*`), `exec`/`bash`, `wait`, unknown/unregistered tools, and batches that exceed the tool-call budget run **sequentially**. A mixed batch containing any ineligible call runs entirely sequentially. `PreToolUse` hooks run before any parallel execution, and results are always processed in the original assistant order. This eligibility is driven by each tool's capability metadata (the side-effect class), so a tool runs sequentially unless it is registered as read-only.

## Tool Profiles

Profiles control which tools an agent can access:

| Profile | Available Tools |
|---------|----------------|
| `full` | All registered tools (no restriction) |
| `coding` | `group:fs`, `group:runtime`, `group:sessions`, `group:memory`, `group:web`, `group:vault`, `read_image`, `create_image`, `skill_search` |
| `messaging` | `group:messaging`, `wait`, `group:web`, `group:vault`, `sessions_list`, `sessions_history`, `sessions_send`, `session_status`, `read_image`, `skill_search` |
| `minimal` | `session_status` only |

Set the profile for all agents in `config.json`, optionally with a different profile per LLM provider:

```jsonc
{
  "tools": {
    "profile": "full",
    "byProvider": {
      "groq": { "profile": "messaging" }
    }
  }
}
```

Profiles apply globally or per provider, not per agent. To restrict a single agent, use its allow and deny lists (see [Example: Restrict an Agent](#example-restrict-an-agent)).

## Tool Aliases

GoClaw registers aliases so agents can reference tools by alternative names. This enables compatibility with Claude Code skills and legacy tool names:

| Alias | Maps to |
|-------|---------|
| `Read` | `read_file` |
| `Write` | `write_file` |
| `Edit` | `edit` |
| `Bash` | `exec` |
| `WebFetch` | `web_fetch` |
| `WebSearch` | `web_search` |
| `edit_file` | `edit` |

Aliases are sent to the LLM provider as additional tool definitions; they are not listed in the system prompt. They are not separate tools — calling an alias invokes the underlying tool.

### Deterministic Ordering

All tool names, aliases, and MCP tool descriptions are sorted lexicographically before being sent to the provider. This ensures identical prompt prefixes across requests, maximizing LLM prompt cache hit rates (Anthropic and OpenAI cache by exact prefix match).

## Policy Engine

Beyond profiles, a 7-step policy engine gives fine-grained control:

1. Global profile (base set)
2. Provider-specific profile override
3. Global allow list (intersection)
4. Provider-specific allow override
5. Per-agent allow list
6. Per-agent per-provider allow
7. Group-level allow

After allow lists, **deny lists** remove tools, then **alsoAllow** adds them back (union). Tool groups (`group:fs`, `group:runtime`, etc.) can be used in any allow/deny list.

### Example: Restrict an Agent

Per-agent tool policy is stored on the agent as `tools_config`. Set it from the agent's settings in the dashboard or via the API:

```bash
PUT /v1/agents/{id}
{
  "tools_config": {
    "deny": ["exec", "write_file"],
    "alsoAllow": ["read_file"]
  }
}
```

`tools_config` accepts `allow`, `deny`, `alsoAllow`, and `byProvider`.

## Filesystem Interceptors

Two special interceptors route file operations to the database:

### Context File Interceptor

When an agent reads/writes context files (SOUL.md, IDENTITY.md, AGENTS.md, USER.md, USER_PREDEFINED.md, BOOTSTRAP.md, HEARTBEAT.md, CAPABILITIES.md), the operation is routed to the database instead of the filesystem. TOOLS.md is explicitly excluded from routing. This enables per-user customization and multi-tenant isolation.

- **Open agents** — every context file is per-user, stored in `user_context_files`.
- **Predefined agents** — USER.md and BOOTSTRAP.md are per-user; the other files are shared by all users and stored in `agent_context_files`. The file tools refuse to read or write the shared files, except HEARTBEAT.md, and SOUL.md and CAPABILITIES.md when `self_evolve` is enabled.

### Memory Interceptor

Writes to `MEMORY.md`, `memory.md`, or `memory/*` are routed to the `memory_documents` table. Files ending in `.md` are automatically chunked and embedded for search.

## Shell Safety

### `credentialed_exec` — Secure CLI Credential Injection

Credentialed execution is built into the `exec` tool; it is not a separate tool the agent calls. When a command starts with a CLI tool registered for secure credentials (gh, gcloud, aws, kubectl, terraform), `exec` runs it with credentials auto-injected as environment variables directly into the child process — no shell, no credential leakage. Security layers: path verification (blocks `./gh` spoofing), shell operator blocking (`;`, `|`, `&&`), per-binary deny patterns (e.g., block `auth\s+`), and output scrubbing.

A registered secure-CLI binary is gated: if the agent has no grant for it, `exec` refuses with `Binary "<name>" requires a secure CLI grant. Ask admin to grant access to this agent.` rather than running it with the host environment. The gate also unwraps shell wrappers (`sh -c`, `bash -c`, `env …`) up to 3 levels deep and fails closed if the grant lookup is unavailable.

**Windows environment inheritance:** On Windows, credentialed exec inherits system environment variables required by native CLIs — `SYSTEMROOT`, `SYSTEMDRIVE`, `WINDIR`, `COMSPEC`, `PATHEXT`, `TEMP`, `TMP`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, and `PROGRAMFILES`. These are non-secret runtime variables that most Win32 programs need to function. Credential values are still injected separately and scrubbed from output.

### `exec` — Shell Safety

The `exec` tool enforces 15 deny groups — all enabled by default:

| Group | Blocked Patterns |
|-------|-----------------|
| `destructive_ops` | `rm -rf`, `del /f`, `mkfs`, `dd`, `shutdown`, fork bombs |
| `data_exfiltration` | `curl\|sh`, `wget\|sh`, DNS exfil, `/dev/tcp/`, curl POST/PUT, localhost access |
| `reverse_shell` | `nc`/`ncat`/`netcat`, `socat`, `openssl s_client`, `telnet`, python/perl/ruby/node sockets, `mkfifo` |
| `code_injection` | `eval $`, `base64 -d\|sh` |
| `privilege_escalation` | `sudo`, `su -`, `nsenter`, `unshare`, `mount`, `capsh`/`setcap` |
| `dangerous_paths` | `chmod` on `/`, `chown` on `/`, `chmod +x` on `/tmp` `/var/tmp` `/dev/shm` |
| `env_injection` | `LD_PRELOAD`, `DYLD_INSERT_LIBRARIES`, `LD_LIBRARY_PATH`, `GIT_EXTERNAL_DIFF`, `BASH_ENV` |
| `container_escape` | `docker.sock`, `/proc/sys/`, `/sys/` |
| `crypto_mining` | `xmrig`, `cpuminer`, `stratum+tcp://` |
| `filter_bypass` | `sed /e`, `sort --compress-program`, `git --upload-pack`, `rg --pre=`, `man --html=` |
| `network_recon` | `nmap`/`masscan`/`zmap`, `ssh/scp@`, `chisel`/`ngrok`/`cloudflared` tunneling |
| `package_install` | `pip install`, `npm install`, `apk add`, `yarn add`, `pnpm add` — not blocked outright: the command waits up to 2 minutes for admin approval and runs if approved |
| `persistence` | `crontab`, writes to `.bashrc`/`.profile`/`.zshrc` |
| `process_control` | `kill -9`, `killall`, `pkill` |
| `env_dump` | `env`, `printenv`, `/proc/*/environ`, `echo $GOCLAW_*` secrets |

### Execution Timeout

The host `exec` tool aborts a command that runs too long. The timeout is a per-tool builtin setting named `timeout_seconds`, stored under the `exec` tool's settings:

```json
{
  "timeout_seconds": 120
}
```

| Property | Value |
|----------|-------|
| Default / fallback | 60 seconds |
| Minimum | 1 second |
| Maximum | 3600 seconds (1 hour) — values above are clamped down |
| Invalid / missing value | Falls back to 60 seconds |

Set it from the dashboard (**Config → Tools → Built-in Tools → exec**) or via the builtin-tool settings API. A tenant-level setting overrides the global one. When the command exceeds the timeout, the process group is killed (SIGTERM, then SIGKILL after a 3-second grace period) and the tool returns `command timed out after <duration>`.

> This setting governs only the host `exec` tool. It is **distinct** from the sandbox `sandbox_config.timeout_sec` — see [Sandbox](/sandbox).

### Command Keyword Allowlist

When an agent runs a credentialed CLI (through the secure-CLI path of `exec`), the per-binary `deny_args` patterns scan argument values for dangerous vocabulary. This can produce false positives: legitimate product or security content passed as an argument (for example, a post body or message that mentions a flagged word) gets blocked even though it is plain data, not a command.

The command keyword allowlist solves this without weakening `deny_args`. Configure scoped rules via `tools.commandKeywordAllowlist`:

```json
{
  "tools": {
    "commandKeywordAllowlist": [
      {
        "id": "social-post-content",
        "command": "zernio",
        "subcommands": ["posts:create"],
        "args": ["--text"],
        "keywords": ["install", "exec"],
        "reason": "marketing copy may mention these words as content",
        "enabled": true
      }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Identifier for the rule (used in audit logs) |
| `command` | string | Binary the rule applies to (case- and path-normalized) |
| `subcommands` | string[] | Optional subcommands that must match (e.g. `"posts:create"`) |
| `args` | string[] | Argument flags whose values are scanned (e.g. `"--text"`) |
| `argPositions` | int[] | Optional 0-based positional args (after the matched subcommand) |
| `keywords` | string[] | Vocabulary that is allowed inside the matched argument values |
| `reason` | string | Free-form note recorded in the audit log |
| `enabled` | bool | Defaults to enabled when omitted |

How it works: before the `deny_args` check runs, the allowlisted keyword is masked (replaced with a placeholder) **only inside the matched argument value**. The deny scan no longer trips on that word, but command-path deny patterns and shell-operator blocking stay fully active — the allowlist never disables `deny_args`, it only exempts specific flagged vocabulary inside specific content arguments. Each match is recorded in a `security.command_keyword_allowlist` audit log with the binary, subcommand, argument, keyword, rule ID, and agent/tenant context.

This config is **reloaded at runtime** via the `TopicConfigChanged` bus — no gateway restart required.

### Global shellDenyGroups (Runtime-Reloadable)

In addition to per-agent overrides, admins can enable or disable deny groups **globally** via `config.tools.shellDenyGroups` (`map[string]bool`):

```json
{
  "tools": {
    "shellDenyGroups": {
      "package_install": true,
      "env_dump": true
    }
  }
}
```

This config is **reloaded at runtime** via the `TopicConfigChanged` bus — no gateway restart required. Per-agent overrides (`shell_deny_groups` on the agent) take precedence per-key over the global setting.

See also: [deployment/security-hardening](/deployment/security-hardening).

### Per-Agent Override

Admins can disable specific groups per agent:

```bash
PUT /v1/agents/{id}
{
  "shell_deny_groups": {
    "package_install": false,
    "process_control": false
  }
}
```

### Hardened Exemption Matching

When a shell command matches a deny pattern, GoClaw checks path exemptions (e.g., `.goclaw/skills-store/`). The exemption logic is strict:

- **All-or-nothing** — Every field in the command that triggers the deny pattern must be individually covered by an exemption. A single unexempted field blocks the entire command
- **Path traversal blocked** — Fields containing `..` are never exempt, preventing exemption escape via `../../etc/passwd`
- **Quote stripping** — Surrounding quotes (`"`, `'`) are stripped before matching, since LLMs often quote paths

This prevents pipe/comment bypass attacks like `cat /app/data/skills-store/tool.py | cat /app/data/secret` — the second field matches deny but has no exemption, so the entire command is blocked.

The `tools.execApproval` setting adds an additional approval layer:

| Key | Values | Default |
|-----|--------|---------|
| `security` | `deny`, `allowlist`, `full` | `full` |
| `ask` | `off`, `on-miss`, `always` | `off` |
| `allowlist` | Glob patterns for allowed commands | — |

See [Exec Approval](/exec-approval).

## spawn — Subagent Orchestration

The `spawn` tool (part of `group:sessions`) creates and runs subagents. Key capabilities:

| Capability | Detail |
|-----------|--------|
| **WaitAll** | `spawn(action=wait, timeout=N)` blocks the parent until all previously spawned children complete. Useful for fan-out/fan-in patterns. Distinct from the built-in `wait` tool above, which pauses for a fixed duration regardless of subagent state. |
| **Auto-retry** | Configurable `MaxRetries` (default `2`) with linear backoff on LLM failures. Transient errors are retried automatically. |
| **Token tracking** | Each subagent accumulates per-call input/output token counts. Totals are included in announce messages so the parent can account for cost. |
| **SubagentDenyAlways** | Tools never available to subagents: `team_tasks`, `cron`, `memory_search`, `memory_get`, `sessions_send`, `session_status`, `gateway`, `agents_list`, `whatsapp_login`. |
| **Nesting limit** | `agents.defaults.subagents.maxSpawnDepth` (default `1`, max `5`) sets how deep subagents can nest. At the maximum depth, a subagent also loses `spawn`, `sessions_list`, and `sessions_history`. |
| **Producer-consumer announce queue** | Staggered subagent results are queued and merged into a single LLM run announcement on the parent side, reducing unnecessary wake-ups. |

```jsonc
// Example: fan-out then wait
spawn(action=spawn, task="Summarize part A")
spawn(action=spawn, task="Summarize part B")
spawn(action=wait, timeout=120)  // blocks until both finish
```

## Session Tool Security

Session tools (`sessions_list`, `sessions_history`, `sessions_send`) are hardened with fail-closed validation:

- **Phantom session prevention**: session lookups use read-only Get, never GetOrCreate, preventing accidental session creation
- **Ownership validation**: session keys must match the calling agent's prefix (`agent:{agentID}:*`)
- **Fail-closed design**: missing agentID or invalid ownership immediately returns an error — never falls through
- **Self-send blocking**: the `message` tool blocks agents from sending text to their own current channel/chat. `MEDIA:` sends to the current chat are allowed for files that have not been delivered yet, preventing duplicate media delivery

## Adaptive Tool Timing

GoClaw tracks execution time per tool in each session. A tool call is considered slow when it takes longer than 2× its historical maximum (with at least 3 prior samples), but never less than 120 seconds. Tools without enough history use 120 seconds. The slow-tool notification is sent only when the team enables `notifications.slow_tool` in its settings (off by default).

## Custom Tools & MCP

Beyond built-in tools, you can extend agents with:

- **Skills** — Package instructions and scripts that agents run with the built-in tools
- **MCP Servers** — Connect Model Context Protocol servers for dynamic tool registration

See [Custom Tools](/custom-tools), [Skills](/skills), and [MCP Integration](/mcp-integration) for details.

## Common Issues

| Problem | Solution |
|---------|----------|
| Agent can't use a tool | Check the global `tools.profile` and the agent's `tools_config` allow/deny lists; verify the tool exists for the profile |
| Shell command blocked | Review deny patterns; adjust `shell_deny_groups` or `tools.execApproval` |
| Tool results too large | `exec` output is capped at 30,000 characters, and old large results are trimmed under [context pressure](../advanced/context-pruning.md); consider more specific queries |

### Browser Automation

The `browser` tool lets agents control a headless browser (Chrome/Chromium). It is enabled by default in headless mode; set `tools.browser.enabled: false` to turn it off.

**Safety mechanisms:**

| Parameter | Default | Config Key | Description |
|-----------|---------|------------|-------------|
| Action timeout | 30 s | `tools.browser.action_timeout_ms` | Max time per browser action |
| Idle timeout | 10 min | `tools.browser.idle_timeout_ms` | Auto-close pages after idle (0 = default, negative = disabled) |
| Max pages | 5 | `tools.browser.max_pages` | Max open pages per tenant |

All parameters are optional — defaults apply when not configured.

## What's Next

- [Memory System](../core-concepts/memory-system.md) — How long-term memory and search work
- [Multi-Tenancy](/multi-tenancy) — Per-user tool access and isolation
- [Custom Tools](/custom-tools) — Ways to add your own tools

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
