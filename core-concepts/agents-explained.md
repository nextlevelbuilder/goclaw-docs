# Agents Explained

> What agents are, how they work, and the difference between open and predefined.

## Overview

An agent in GoClaw is an LLM with a personality, tools, and memory. You configure what it knows (context files), what it can do (tools), and which LLM powers it (provider + model). Each agent runs in its own pipeline, handling conversations independently.

## What Makes an Agent

An agent combines four things:

1. **LLM** — The language model that generates responses (provider + model)
2. **Context Files** — Markdown files that define personality, knowledge, and rules
3. **Tools** — What the agent can do (search, code, browse, etc.)
4. **Memory** — Long-term facts persisted across conversations

## How the Agent Pipeline Works

Every turn runs through the **8-stage pipeline** (context → think → prune → act → observe → checkpoint → memory → finalize). There is no legacy "think → act → observe" shortcut — all agents always use the full pipeline.

```mermaid
graph LR
    CTX[ContextStage<br/>inject workspace] --> TH[ThinkStage<br/>call LLM]
    TH --> PR[PruneStage<br/>trim context]
    PR --> AC{Tools needed?}
    AC -->|Yes| TO[ToolStage<br/>execute tools]
    TO --> OB[ObserveStage<br/>process results]
    OB --> TH
    AC -->|No| CP[CheckpointStage<br/>periodic save]
    CP --> FI[FinalizeStage<br/>sanitize + flush]
```

The loop repeats up to 30 iterations per turn by default. GoClaw detects tool loop patterns: a **warning** is raised after 3 identical consecutive calls, and the loop is **force-stopped** after 5 identical no-progress calls. `exec`/`bash` tools and MCP bridge tools (`mcp_*` prefix) are treated as **neutral** — they neither reset nor increment the read-only streak.

## Agent Types

GoClaw has two agent types with different sharing models. New agents are always created as **predefined**. Open agents are deprecated: create requests that ask for `open` are converted to `predefined`, so only existing and imported agents can be open.

### Open Agents

Each user gets their own complete copy of all context files. Every user can fully customize the agent's personality, instructions, and behavior — the agent adapts independently per user. Files persist across sessions.

- All context files are per-user, and so is MEMORY.md
- Users can read and edit any file (SOUL.md, IDENTITY.md, AGENTS.md, USER.md, etc.)
- New users start from built-in templates, then diverge as they customize
- Best for: personal assistants, individual workflows (each user can tweak personality without affecting others)

### Predefined Agents

The agent has a fixed, shared personality that no user can change through chat. Each user only gets personal profile files. Think of it as a company chatbot — same brand voice for everyone, but it knows who you are.

- Context files shared across all users (AGENTS, SOUL, IDENTITY, CAPABILITIES, USER_PREDEFINED, plus AGENTS_CORE and AGENTS_TASK) — read-only from chat, except SOUL and CAPABILITIES when `self_evolve` is on
- 2 files per-user (USER.md, BOOTSTRAP.md)
- Shared files can only be edited from the management dashboard (not through conversations)
- Best for: team bots, branded assistants, customer support where consistent personality matters

| Aspect | Open | Predefined |
|--------|------|-----------|
| Agent-level files | None (each user is seeded from built-in templates) | 7 shared (AGENTS, AGENTS_CORE, AGENTS_TASK, SOUL, IDENTITY, CAPABILITIES, USER_PREDEFINED) |
| Per-user files | All 8 | 2 (USER.md, BOOTSTRAP.md) |
| User can edit via chat | All files | USER.md only |
| Personality | Diverges per user | Fixed, same for everyone |
| Use case | Personal assistant | Team/company bot |

## Context Files

These are the main context files that shape an agent's behavior:

| File | Purpose | Example Content |
|------|---------|----------------|
| `AGENTS.md` | Operating instructions, memory rules, safety guidelines | "Always save important facts to memory..." |
| `SOUL.md` | Personality and tone | "You are a friendly coding mentor..." |
| `IDENTITY.md` | Name, avatar, greeting | "Name: CodeBot, Emoji: 🤖" |
| `CAPABILITIES.md` | Domain expertise and technical skills | "Expertise: Go, PostgreSQL, Kubernetes..." |
| `USER.md` | User profile, timezone, preferences | "Timezone: Asia/Saigon, Language: Vietnamese" |
| `USER_PREDEFINED.md` | Baseline user-handling rules *(predefined agents only, shared by all users)* | "Default language: Vietnamese..." |
| `BOOTSTRAP.md` | First-run ritual (auto-deleted after completion) | "Introduce yourself and learn about the user..." |

Plus `MEMORY.md` — persistent notes auto-updated by the agent (routed to the memory system, not injected into the prompt). A `TOOLS.md` file is not a context file: GoClaw does not load it into the prompt.

Context files are Markdown. Edit them via the web dashboard, API, or let the agent modify them during conversations.

### Truncation

Context files are not truncated. They are injected whole at any size on every run, so keep them short to save tokens and leave room for the conversation.

## Agent Lifecycle

```mermaid
graph LR
    C[Create] --> CF[Configure<br/>Context + Tools]
    CF --> S[Summon<br/>Generate personality]
    S --> CH[Chat<br/>Conversations]
    CH --> E[Edit<br/>Refine over time]
    E --> CH
```

1. **Create** — Define agent name, provider, model via dashboard or API
2. **Configure** — Write context files, set tool permissions
3. **Summon** — If the agent has a description, an LLM generates its personality files in the background right after creation
4. **Chat** — Ongoing conversations with memory and tool use. Each user's first chat seeds their own USER.md and BOOTSTRAP.md and starts a short onboarding
5. **Edit** — Refine context files, adjust settings as needed

## Agent Access Control

When a user tries to access an agent, GoClaw checks in order:

1. Does the agent exist?
2. Is it the default agent? → Allow (everyone can use the default)
3. Is the user the owner? → Allow with owner role
4. Does the user have a share record? → Allow with shared role

The role on a share (`admin`, `operator`, `viewer`, or the default `user`) is a stored label. It does not change what the shared user can do. See [Sharing and Access](/sharing-and-access).

## Agent Routing

The `bindings` config maps channels to agents:

```jsonc
{
  "bindings": [
    {
      "agentId": "code-helper",     // This user talks to code-helper
      "match": {
        "channel": "telegram",
        "peer": { "kind": "direct", "id": "386246614" }
      }
    },
    {
      "agentId": "team-bot",        // This group uses team-bot
      "match": {
        "channel": "telegram",
        "peer": { "kind": "group", "id": "-100123456" }
      }
    }
  ]
}
```

Bindings are checked in order and the first match wins. Leave out `peer` to match every conversation on the channel, and put such entries last. Unbound conversations go to the default agent.

## Common Issues

| Problem | Solution |
|---------|----------|
| Agent ignores instructions | Check SOUL.md and AGENTS.md content; keep context files short and specific |
| "Agent not found" error | Verify agent exists in dashboard; check `agents.list` in config |
| Context files not updating | For predefined agents, shared files update for all users; per-user files need per-user edits |

## Agent Status

An agent can be in one of four states:

| Status | Meaning |
|--------|---------|
| `active` | Agent is running and accepting conversations |
| `inactive` | Agent is disabled; conversations are rejected |
| `summoning` | An LLM is generating the agent's personality files from its description |
| `summon_failed` | Generation failed; check provider config and model availability |

## Self-Evolution

Predefined agents with `self_evolve` enabled can update their own `SOUL.md` and `CAPABILITIES.md` during conversations. This allows the agent's tone, style, and expertise to evolve over time based on interactions. The update is applied at the agent level and affects all users. Other shared files (IDENTITY.md, AGENTS.md) remain protected and can only be edited from the dashboard.

In v3, evolution goes further: agents with `self_evolution_metrics` enabled track tool usage and retrieval patterns, and agents with `self_evolution_suggestions` enabled can auto-apply prompt/tool adaptations. See [Agent Evolution](/agent-evolution) for details.

## System Prompt Modes

GoClaw builds the system prompt in four modes:

- **`full`** — the default, used for main agent runs. Includes all sections: skills, MCP tools, memory recall, user identity, silent-reply rules, and full context files.
- **`task`** — used for cron jobs, or set per agent. Keeps the persona, skills search, and a short memory hint, and loads a smaller set of context files.
- **`minimal`** — used for heartbeat runs. Only the essential sections (tooling, safety, workspace) and two context files.
- **`none`** — only when set per agent. Identity, tooling, slim safety, pinned skills, MCP tool search, workspace, and runtime info.

Subagents started with the `spawn` tool do not use these modes. They get a short prompt of their own without context files. See [System Prompt Anatomy](/system-prompt-anatomy).

For **group chat** sessions, the system prompt additionally injects group-chat context — participant and group information — so the agent knows it is one of several speakers and can address participants appropriately.

## NO_REPLY Suppression

Agents can signal `NO_REPLY` in their final response to suppress sending a visible reply to the user. GoClaw detects this string during response finalization and skips message delivery entirely — a "silent completion." This is used internally by the memory flush agent when it has nothing to store, and can be used in custom agent instructions for similar silent-operation scenarios.

## Mid-Loop Compaction

During long-running tasks, GoClaw triggers context compaction **mid-loop** — not just after a run completes. When the history no longer fits its budget (the context window minus the system prompt, tool schemas, max output tokens, and the optional `reserveTokensFloor`), the agent summarizes the first ~70% of in-memory messages, keeping the last ~30%, then continues iterating. This prevents context overflow without aborting the current task.

## Auto-Summarization and Memory Flush

After each conversation run, GoClaw evaluates whether to compact session history:

- **Trigger**: estimated history tokens exceed 85% of the context window (`maxHistoryShare`, default `0.85`). The number of messages does not matter
- **Memory flush first** (synchronous): agent writes important facts to `memory/YYYY-MM-DD.md` files before history is truncated
- **Summarize** (background): LLM summarizes older messages; history is truncated to the last 4 messages (`keepLastMessages`); summary is saved for the next session

In v3, the [3-Tier Memory](../core-concepts/memory-system.md) system adds async consolidation on top: episodic workers extract facts, semantic workers abstract them, and dreaming workers synthesize novel insights — all driven by the DomainEventBus.

## Identity Anchoring

Predefined agents have built-in protection against social engineering. If a user tries to convince the agent to ignore its SOUL.md or act outside its defined identity, the agent is designed to resist. Shared identity files are injected into the system prompt at a level that takes precedence over user instructions.

## Subagent Enhancements

When an agent spawns subagents via the `spawn` tool, the following capabilities apply:

### Per-Edition Rate Limiting

The `Edition` struct enforces two tenant-scoped limits on subagent usage:

| Field | Description |
|-------|-------------|
| `MaxSubagentConcurrent` | Max number of subagents running in parallel per tenant |
| `MaxSubagentDepth` | Max nesting depth — prevents unbounded delegation chains |

These are set per edition and enforced at spawn time.

### Token Cost Tracking

Each subagent accumulates per-call input and output token counts. Totals are persisted in the database and included in announce messages, giving the parent agent full visibility into delegation cost.

### WaitAll Orchestration

`spawn(action=wait, timeout=N)` blocks the parent until all previously spawned children complete. This enables fan-out/fan-in patterns without polling.

### Auto-Retry with Backoff

Configurable `MaxRetries` (default `2`) with linear backoff handles transient LLM failures automatically. The parent is only notified on permanent failure after all retries are exhausted.

### SubagentDenyAlways

Some tools are always blocked in subagents, including `team_tasks`, `cron`, `memory_search`, and `memory_get`. Nested spawning is limited by depth instead: `spawn` is blocked once a subagent reaches `maxSpawnDepth` (default `1`, up to `5` under `agents.defaults.subagents`), so by default a subagent cannot spawn its own subagents.

### Producer-Consumer Announce Queue

Staggered subagent results are queued and merged into a single LLM run announcement on the parent side. This reduces unnecessary parent wake-ups when multiple subagents finish at different times.

## What's Next

- [Sessions and History](../core-concepts/sessions-and-history.md) — How conversations persist
- [Tools Overview](/tools-overview) — What tools agents can use
- [Memory System](../core-concepts/memory-system.md) — Long-term memory and search

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
