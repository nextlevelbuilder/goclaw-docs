# Creating Agents

> Set up a new AI agent via CLI, dashboard, or managed API.

## Overview

You can create agents three ways: interactively with the CLI, through the web dashboard, or programmatically via HTTP. Each agent needs a unique key. You normally also set a display name, LLM provider, and model. Optional fields include context window, max tool iterations, workspace location, and tools configuration.

## Agent Status Lifecycle

When a predefined agent with a description is created, it goes through these statuses:

| Status | Description |
|--------|-------------|
| `summoning` | LLM is generating personality files (SOUL.md, IDENTITY.md, CAPABILITIES.md, and optionally USER_PREDEFINED.md) |
| `active` | Agent is ready to use |
| `summon_failed` | LLM generation failed; template files are used as fallback |

Agents without a description are created with `active` status immediately — no summoning step.

> **Agent type:** New agents are always created as `predefined`. Open agents are deprecated: the HTTP and WebSocket create calls turn `"open"` (or an empty type) into `predefined`, and the CLI creates agents through HTTP. Open agents that already exist keep working, and importing an agent keeps its type.

## CLI: Interactive Wizard

The easiest way to get started:

```bash
./goclaw agent add
```

This launches a step-by-step wizard. You'll be asked for:

1. **Agent key** — a lowercase slug (letters, numbers, hyphens). Example: `coder`
2. **Display name** — shown in dashboards. Can be "Code Assistant" for the same `coder` agent
3. **Agent type** — "Open" or "Predefined". Both create a predefined agent (see the note above)
4. **Provider** — chosen from the providers configured on the gateway. Add one first with `./goclaw providers add` if the list is empty
5. **Model** — chosen from the provider's model list, or typed in if the provider does not list models

The wizard needs a running gateway, because it creates the agent through the gateway's HTTP API. The agent is ready right away — no restart is needed:

```bash
./goclaw agent list          # see your agents
```

## Dashboard: Web UI

From the agents page in the web dashboard:

1. Click **"Create Agent"** or **"+"**
2. Fill in the form:
   - **Agent key** — lowercase slug (letters, numbers, hyphens only)
   - **Display name** — human-readable name
   - **Description** — what the agent should be like (used for summoning)
   - **Provider** — LLM provider
   - **Model** — specific model
   - **Other fields** — context window, max iterations, etc.
3. Click **Save**

If you're creating a **predefined agent with a description**, the system automatically starts LLM-powered "summoning" — it generates SOUL.md, IDENTITY.md, CAPABILITIES.md, and optionally USER_PREDEFINED.md from your description.

## HTTP API

You can also create agents via the HTTP API:

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: user123" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "research",
    "display_name": "Research Assistant",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "context_window": 200000,
    "max_tool_iterations": 30,
    "workspace": "~/.goclaw/research-workspace",
    "model_fallback": {
      "enabled": true,
      "candidates": [
        { "provider": "openai", "model": "gpt-4o-mini" }
      ]
    }
  }'
```

**Required fields:**
- `agent_key` — unique identifier (slug format)

The `X-GoClaw-User-Id` header is required too; it sets the agent's owner.

**Optional fields:**
- `display_name` — human-readable name
- `provider` — LLM provider name (recommended; see the note below)
- `model` — model identifier (recommended)
- `agent_description` — description of the agent; starts summoning
- `agent_type` — `"predefined"` (default). `"open"` is accepted but converted to `"predefined"`
- `context_window` — max context tokens (default: 200,000)
- `max_tool_iterations` — max tool calls per run (default: 30)
- `workspace` — file path for agent files (default: `{default workspace}/{agent_key}`, e.g. `~/.goclaw/workspace/research`)
- `other_config` — JSON object with custom fields (e.g., `{"prompt_mode": "task"}`)

**Response:** Returns the created agent object with a unique ID and status.

## Required Fields Reference

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `agent_key` | string | Unique slug (lowercase, alphanumeric, hyphens) | `code-bot`, `faq-helper` |

## Optional Fields Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `display_name` | string | — | Human-readable name shown in UI, e.g. `Code Assistant` |
| `provider` | string | — | LLM provider, e.g. `anthropic`, `openrouter` |
| `model` | string | — | Model identifier, e.g. `claude-sonnet-4-6` |
| `agent_description` | string | — | Description used for summoning |
| `agent_type` | string | `predefined` | New agents are always `predefined` (shared context, per-user `USER.md`) |
| `context_window` | integer | 200,000 | Max tokens in context |
| `max_tool_iterations` | integer | 30 | Max tool calls per request |
| `workspace` | string | `{default workspace}/{agent_key}` | Working directory for the agent's files. Agents created over WebSocket (`agents.create`) use `{default workspace}/agents/{id}` |
| `other_config` | JSON | `{}` | Custom fields (e.g., `prompt_mode`) |
| `model_fallback` | JSON | `{}` | Ordered fallback provider/model list. See [Model Fallback](../advanced/model-steering.md#model-fallback). |

### `model_fallback` — Provider Fallback on Error

The `model_fallback` field lets the agent automatically retry failed LLM calls against a prioritized list of backup providers and models. It only activates when `enabled` is `true` and at least one candidate is provided.

```json
{
  "model_fallback": {
    "enabled": true,
    "strategy": "priority_order",
    "candidates": [
      { "provider": "openai", "model": "gpt-4o-mini" },
      { "provider": "openrouter", "model": "google/gemini-flash-1.5" }
    ],
    "max_attempts": 0,
    "cooldown_enabled": true
  }
}
```

| Sub-field | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | boolean | `false` | Activate fallback. `false` or absent → feature disabled. |
| `strategy` | string | `"priority_order"` | Only `"priority_order"` supported. |
| `candidates` | array | `[]` | Ordered `{provider, model}` pairs to try after the primary fails. |
| `max_attempts` | integer | `0` | Total attempt cap (primary + fallbacks). `0` = no cap. |
| `cooldown_enabled` | boolean | `true` | Skip recently-failed providers during their cooldown window. |

Fallback is triggered by retryable errors (rate-limit, overloaded, timeout) and permanent errors (billing, model not found). Context overflow errors are **not** retried. See [Model Fallback](../advanced/model-steering.md#model-fallback) for the full trigger table and cooldown durations.

### `other_config` — Workspace Sharing

The `other_config` field also accepts workspace sharing settings that control cross-user data isolation:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `share_memory` | boolean | `false` | Share memory store across all users of this agent |
| `share_knowledge_graph` | boolean | `false` | Share knowledge graph across all users of this agent |
| `share_sessions` | boolean | `false` | Allow cron jobs of a group-scoped agent to read sessions from other groups. Disabled by default to prevent cross-group session data leaks during cron job execution |

> **frontmatter field:** After summoning, GoClaw stores a short expertise summary (written by the LLM during summoning) in the agent's `frontmatter` field. This is used for agent discovery and delegation — it is not something you set directly.

## Examples

### CLI: Add a Research Agent

```bash
$ ./goclaw agent add

── Add New Agent ──

Agent key (slug): researcher
Display name: Research Assistant
Agent type: Predefined (shared context)
Provider: anthropic (anthropic_native)
Model: claude-sonnet-4-6

Agent "researcher" created successfully.
  Type:     predefined
  Model:    claude-sonnet-4-6
```

### API: Create a Predefined FAQ Bot with Summoning

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer token123" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "faq-bot",
    "display_name": "FAQ Assistant",
    "agent_type": "predefined",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "agent_description": "A friendly FAQ bot that answers common questions about our product. Organized, helpful, patient. Answers in the user'\''s language."
  }'
```

The system will trigger background LLM summoning to generate personality files. Poll the agent status to see when it transitions from `summoning` to `active`. If summoning fails, status is set to `summon_failed` and template files are kept as fallback.

> **Note:** The `provider` and `model` fields set the LLM this agent uses, both for chats and for summoning. Global defaults in `GOCLAW_CONFIG` do not override them. If the named provider does not exist on the gateway, GoClaw falls back to another available provider.
>
> **Summoner service:** Predefined agent summoning requires the summoner service to be enabled. If it is not running, the agent is created with `active` status using template files directly (no LLM generation).

## Common Issues

| Problem | Solution |
|---------|----------|
| "Agent key must be a valid slug" | Use lowercase letters, numbers, and hyphens only. No spaces or special characters. |
| "An agent with key already exists" | Choose a unique key. Use `./goclaw agent list` to see existing agents. |
| "Agent created but not showing up" | Refresh the list with `./goclaw agent list`. New agents are available without a restart; check that the create call succeeded and that you are using the same gateway. |
| Summoning takes a long time or fails | Check LLM provider connectivity and model availability. Failed summoning keeps template files as fallback. |
| Provider or model not recognized | Ensure the provider is configured on the gateway (`./goclaw providers list`). Check provider docs for correct model names. |

## Bootstrap Templates

When an agent is created, GoClaw seeds context files from built-in templates. The set of files seeded depends on agent type:

**Open agents (first user chat):**

| File | Template | Purpose |
|------|----------|---------|
| `SOUL.md` | `SOUL.md` template | Personality, tone, boundaries |
| `IDENTITY.md` | `IDENTITY.md` template | Name, creature, emoji |
| `USER.md` | `USER.md` template | User-specific context (name, language, timezone) |
| `BOOTSTRAP.md` | `BOOTSTRAP.md` template | First-run conversation script |
| `AGENTS.md` | `AGENTS.md` template | Operating rules (style, memory, group chats) |
| `AGENTS_CORE.md` | `AGENTS_CORE.md` template | Core operating rules (language matching, internal messages) |
| `AGENTS_TASK.md` | `AGENTS_TASK.md` template | Task/automation rules (memory, scheduling) |
| `CAPABILITIES.md` | `CAPABILITIES.md` template | Domain expertise placeholder |

**Predefined agents (at creation):**

Same files seeded to `agent_context_files` (agent-level, shared across users), minus `USER.md` and `BOOTSTRAP.md` which are per-user, plus `USER_PREDEFINED.md` (baseline user-handling rules). Users get `USER.md` + `BOOTSTRAP_PREDEFINED.md` on first chat.

**Key templates added in v3:**
- **`AGENTS_CORE.md`** — core operating rules (language matching, internal system messages, write-tool requirement for saves)
- **`AGENTS_TASK.md`** — supplements core rules with task/automation guidance (memory, scheduling)
- **`CAPABILITIES.md`** — separates domain expertise from persona (SOUL.md covers who the agent is; CAPABILITIES.md covers what it knows)

These files are placed in the stable portion of the system prompt (above the cache boundary) because they rarely change between users.

---

## What's Next

- [Open vs. Predefined](/open-vs-predefined) — understand context isolation differences
- [Context Files](../agents/context-files.md) — learn about SOUL.md, IDENTITY.md, and other system files
- [Summoning & Bootstrap](/summoning-bootstrap) — how LLM generates personality files on first use

<!-- goclaw-source: 392f0fda | updated: 2026-05-21 -->
