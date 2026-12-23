# Glossary

> Definitions for GoClaw-specific terms used throughout the documentation.

## Agent

An AI assistant instance with its own identity, LLM configuration, workspace, and context files. Every agent has a unique `agent_key` (e.g. `researcher`), a display name, a provider/model pair, and a type (`open` or `predefined`).

Agents are stored in the `agents` table. At runtime, the gateway builds each agent from its database row; `agents.defaults` in `config.json` supplies fallbacks for settings the row leaves empty, such as compaction and context pruning. Entries in `agents.list` do not define or override these agents.

See: [Open vs Predefined Agents](/open-vs-predefined)

---

## Open Agent

An agent whose context is **per-user**. Each user who chats with an open agent gets their own private session history and their own copy of every context file, including SOUL.md and IDENTITY.md. A file the user has no copy of falls back to the agent-level one.

This type (`agent_type: "open"`) is deprecated: existing open agents keep working, but creating an agent with an empty or `open` type gives you a predefined agent.

---

## Predefined Agent

An agent whose **core context is shared** across all users. All users interact with the same SOUL.md, IDENTITY.md, and system prompt. Only USER.md and BOOTSTRAP.md are per-user; USER_PREDEFINED.md holds user-handling rules that all users share. Predefined agents are designed for purpose-built bots (e.g. an FAQ bot or a coding assistant) where consistent persona is more important than per-user isolation.

This is the default agent type (`agent_type: "predefined"`).

---

## Summon / Summoning

The process of using an LLM to **auto-generate** an agent's personality files (SOUL.md, IDENTITY.md, USER_PREDEFINED.md) from a plain-text description. When you create a predefined agent with a `description` field, the gateway triggers summoning in the background. The agent status shows `summoning` until generation is complete, then transitions to `active`.

Summoning only runs once per agent, or when you trigger `POST /v1/agents/{id}/resummon`.

See: [Summoning & Bootstrap](/summoning-bootstrap)

---

## Bootstrap

The set of **context files loaded into the system prompt** at the start of every agent run. Bootstrap files include SOUL.md (personality), IDENTITY.md (capabilities), and optionally USER.md (user-specific context) or USER_PREDEFINED.md (user-handling rules shared by all users).

For open agents, bootstrap files are stored per-agent in `agent_context_files` and per-user in `user_context_files`. The gateway loads and concatenates them, applying character limits (`bootstrapMaxChars`, `bootstrapTotalMaxChars`) before inserting them into the LLM's system prompt.

---

## Compaction

**Automatic session history summarization** that fires when a session's token usage exceeds a threshold (default: 85% of the context window). During compaction, the gateway:

1. Optionally flushes recent conversation to memory (Memory Flush).
2. Summarizes the existing history using the LLM.
3. Replaces the full history with the summary, keeping the last few messages intact.

Compaction keeps sessions alive indefinitely without hitting context limits. Tracked by `compaction_count` on the `sessions` table.

Configured via `agents.defaults.compaction` in `config.json`.

---

## Context Pruning

An in-memory optimization that **trims old tool results** to reclaim context space before compaction is needed. Two modes:

- **Soft trim** — truncates oversized tool results to `headChars + tailChars`.
- **Hard clear** — replaces very old tool results with a placeholder string.

Pruning activates when the context exceeds `softTrimRatio` or `hardClearRatio` of the context window. Enabled by default for every provider (mode: `cache-ttl`); set `mode` to `"off"` to disable it.

Configured via `agents.defaults.contextPruning` in `config.json`.

---

## Delegation

When one agent **hands off a task to another agent** and gets the result back. The calling (parent) agent invokes the `delegate` tool with the target's `agent_key`. By default (`mode: "async"`) the parent continues and the result is announced to it later; with `mode: "sync"` it waits for the result.

Delegation requires an **Agent Link** between the two agents. The `spawn` tool needs no link, because it runs a copy of the calling agent as a [subagent](#subagent). The `traces` table records delegations via `parent_trace_id`.

---

## Handoff

GoClaw has no way to **transfer a conversation permanently** from one agent to another: there is no handoff tool or event. To involve another agent, use [Delegation](#delegation), which returns the result to the calling agent, or connect the channel instance to a different agent.

---

## Evaluate Loop

The **think → act → observe** cycle that the agent loop runs repeatedly:

1. **Think** — LLM processes the current context and decides what to do.
2. **Act** — If the LLM emits a tool call, the gateway executes it.
3. **Observe** — The tool result is added to context, and the loop continues.

The loop stops when the LLM produces a final text response (no pending tool calls), or when `max_tool_iterations` is reached.

---

## Lane

A **named execution queue** in the scheduler. GoClaw uses four built-in lanes:

| Lane | Purpose |
|------|---------|
| `main` | User-initiated chat messages from channels |
| `subagent` | Parent-agent runs that process results announced by subagents and teammates |
| `team` | Agent team task runs |
| `cron` | Scheduled cron job and heartbeat runs |

Lanes provide **backpressure** and **adaptive throttling** — when a session approaches the summarization threshold, per-session concurrency is reduced to prevent races between concurrent runs and compaction.

---

## Pairing

A **trust establishment flow** for channel users. When a Telegram (or other channel) user messages the bot for the first time and `dm_policy` is set to `"pairing"`, the bot asks them to send a pairing code. The gateway generates an 8-character code, and an operator approves it via `goclaw pairing approve` or the web dashboard.

Once paired, the user's `sender_id + channel` is stored in `paired_devices` and they can chat freely. Pairings can be revoked at any time.

---

## Provider

An **LLM backend** registered with the gateway. Providers are stored in the `llm_providers` table with an encrypted API key. At runtime the gateway resolves each agent's effective provider and makes authenticated API calls.

Common `provider_type` values:
- `openai_compat` — any OpenAI-compatible API (OpenAI, Groq, DeepSeek, Mistral, OpenRouter, xAI, etc.)
- `anthropic_native` — Anthropic native API with streaming SSE
- `claude_cli` — local `claude` CLI binary (no API key required)

Other values cover specific vendors, for example `gemini_native`, `openrouter`, `chatgpt_oauth`, `ollama`, and `vertex`.

Providers can also be added via the web dashboard or `POST /v1/providers`.

---

## Session

A **persistent conversation thread** between a user and an agent. The session key uniquely identifies the thread, typically composed of channel and user identifiers (e.g. `telegram:123456789`).

Sessions store the full message history as JSONB, cumulative token counts, the active model and provider, and compaction metadata. They persist in the `sessions` table and survive gateway restarts.

---

## Skill

A **reusable instruction package** — typically a Markdown file with a `## SKILL` frontmatter block — that agents can discover and apply. Skills teach agents new workflows, personas, or domain knowledge without modifying their core system prompt.

Skills are uploaded as `.zip` files via `POST /v1/skills/upload`, stored in the `skills` table, and indexed for both BM25 full-text and semantic (embedding) search. Access is controlled via `skill_agent_grants` and `skill_user_grants`.

At runtime, agents search for relevant skills using the `skill_search` tool and read their content with `read_file`.

---

## Workspace

The **filesystem directory** where an agent reads and writes files. Tools like `read_file`, `write_file`, `list_files`, and `exec` operate relative to the workspace. When `restrict_to_workspace` is `true` (the default), agents cannot escape this directory.

Each agent has its own workspace path, stored on the agent. When you do not set one, it is a folder for that agent under `agents.defaults.workspace`. The path supports `~` expansion.

---

## Subagent

An agent session **spawned by another agent** to handle a parallel or delegated subtask. Subagents are created via the `spawn` tool and run in the background. They report results back to the parent via the `AnnounceQueue`, which batches and debounces notifications; the parent then handles them in a run on the `subagent` lane.

Subagent concurrency is controlled by `agents.defaults.subagents` (`maxConcurrent`, `maxSpawnDepth`, `maxChildrenPerAgent`).

---

## Agent Team

A **named group of agents** that collaborate on a shared task list. One agent is designated the `lead`; others are `members`. Teams use:

- **Task list** — a shared `team_tasks` table where agents claim, work on, and complete tasks.
- **Task comments and attachments** — where members share progress, blockers, and files on a task.

Team members work through the task list and need no agent links for it. To let members call `delegate` on each other, create the [agent links](#agent-link) yourself.

Teams emit `team.*` WebSocket events for real-time visibility into collaboration.

---

## Agent Link

A **permission record** authorizing one agent to delegate tasks to another. Links are stored in `agent_links` with `source_agent_id` → `target_agent_id`. Create them in the web dashboard or with the WebSocket method `agents.links.create`. Forming a team does not create them.

Without a link, agents cannot delegate to each other — even if they share a team.

---

## MCP (Model Context Protocol)

An open protocol for **connecting external tool servers** to LLM agents. GoClaw can connect to MCP servers via `stdio` (subprocess), `sse`, or `streamable-http` transports. Each server exposes a set of tools that are transparently registered alongside built-in tools.

MCP servers are managed via the `mcp_servers` table and `POST /v1/mcp/servers`. Access is granted per-agent or per-user via `mcp_agent_grants` and `mcp_user_grants`.

---

## What's Next

- [Config Reference](/config-reference) — configure agents, compaction, context pruning, sandbox
- [WebSocket Protocol](/websocket-protocol) — event names for delegation and team activity
- [Database Schema](/database-schema) — table definitions for sessions, traces, teams, and more

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
