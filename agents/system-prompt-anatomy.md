# System Prompt Anatomy

> Understand how GoClaw builds system prompts: 23 sections, assembled dynamically based on agent configuration and prompt mode.

## Overview

Every time an agent runs, GoClaw assembles a **system prompt** from up to 23 sections. Sections are ordered strategically using **primacy and recency bias**: persona files appear both early (section 1.7) and late (section 16) to prevent drift in long conversations. Safety comes first, tooling next, then context. Some sections are always included; others depend on agent configuration.

Four **prompt modes** exist:

| Mode | Used for | Description |
|------|----------|-------------|
| `full` | Main user-facing agents | All sections — complete context, persona, memory, skills |
| `task` | Cron sessions, enterprise automation agents | Lean but capable — persona, execution bias, skills search, safety slim |
| `minimal` | Heartbeat sessions | Reduced sections, faster startup |
| `none` | Agents that need almost no guidance | Identity, tooling, slim safety, pinned skills, MCP tool search, workspace, and runtime only |

Mode is resolved in priority order: runtime override → auto-detect (heartbeat is capped at `minimal`, cron at `task`) → agent config (`prompt_mode` in `other_config`) → default (`full`).

Subagents started with `spawn` do not use this prompt. They get a short prompt of their own with the task, rules, and workspace, and no context files.

## All Sections in Order

| # | Section | Full | Minimal | Purpose |
|---|---------|------|---------|---------|
| 1 | Identity | ✓ | ✓ | Channel info (Telegram, Discord, etc.) |
| 1.5 | First-Run Bootstrap | ✓ | ✓ | BOOTSTRAP.md warning (first session only) |
| 1.7 | Persona | ✓ | ✗ | SOUL.md + IDENTITY.md injected early for primacy bias |
| 2 | Tooling | ✓ | ✓ | List of available tools (tool aliases work but are not listed) |
| 2.3 | Tool Call Style | ✓ | ✗ | Narration minimalism — never expose tool names to users |
| 2.5 | Credentialed CLI | ✓ | ✗ | Pre-configured CLI credentials context (when enabled) |
| 3 | Safety | ✓ | ✓ | Core safety rules, limits, confidentiality |
| 3.2 | Identity Anchoring | ✓ | ✗ | Extra guidance against identity manipulation (predefined agents only) |
| 3.5 | Self-Evolution | ✓ | ✗ | Permission to update SOUL.md and CAPABILITIES.md (when `self_evolve=true` in predefined agents) |
| 4 | Skills | ✓ | Pinned only | Available skills — inline XML or search mode |
| 4.5 | MCP Tools | ✓ | ✗ | External MCP integrations — inline or search mode |
| 6 | Workspace | ✓ | ✓ | Working directory, file paths |
| 6.3 | Team Workspace | ✓ | ✓ | Shared workspace path and auto-status guidance (team agents only) |
| 6.4 | Team Members | ✓ | ✓ | Team roster for task assignment (team agents only) |
| 6.45 | Delegation Targets | ✓ | ✓ | Agent link targets for `delegate` tool (ModeDelegate/ModeTeam only) |
| 6.5 | Sandbox | ✓ | ✗ | Sandbox-specific guidance (if sandbox enabled) |
| 7 | User Identity | ✓ | ✗ | Owner ID(s) |
| 12.5 | Memory Recall | ✓ | One line | How to search/retrieve memory and knowledge graph |
| 11 | Project Context (stable files) | ✓ | ✓ | Files that rarely change (AGENTS.md, CAPABILITIES.md, USER_PREDEFINED.md, etc.) |
| 8 | Time | ✓ | ✓ | Current date/time |
| 9.5 | Channel Formatting | ✓ | ✗ | Platform-specific formatting hints (e.g. Zalo plain-text-only) |
| 9.6 | Group Chat Reply Hint | ✓ | ✗ | Guidance on when NOT to reply in group chats |
| 10 | Additional Context | ✓ | ✓ | ExtraPrompt (subagent context, etc.) |
| 11 | Project Context (dynamic files) | ✓ | ✗ | Per-user and per-session files (USER.md, BOOTSTRAP.md, TEAM.md) |
| 13 | Sub-Agent Spawning | ✓ | ✗ | spawn tool guidance (skipped for team agents) |
| 15 | Runtime | ✓ | ✓ | Agent ID, channel info, group chat title |
| 16 | Recency Reinforcements | ✓ | ✗ | Persona reminder + AGENTS.md rules reminder at end (combats "lost in the middle") |

## Primacy and Recency Strategy

GoClaw uses a deliberate **primacy + recency** pattern to prevent persona drift:

- **Section 1.7 (Persona)** — SOUL.md and IDENTITY.md are injected early so the model internalizes character before receiving any instructions
- **Section 16 (Recency Reinforcements)** — a short persona reminder and a reminder of the AGENTS.md rules (`NO_REPLY` when silent, match the user's language) at the very end of the prompt, because models weight recent context heavily

This means the persona is mentioned **twice**: the files in full at the top, and a short reminder at the bottom. The ~30-token cost is worth it for long conversations where the middle content can cause the model to "forget" its character.

## Mode Differences

### When Each Mode Is Used

| Mode | Triggered by |
|------|-------------|
| `full` | Default for user-facing agents |
| `task` | Enterprise automation agents (set via `prompt_mode` in the agent's `other_config`), and cron sessions, which are capped at task |
| `minimal` | Heartbeat sessions (auto-detected from session key), or set via `prompt_mode` |
| `none` | Set via `prompt_mode` — rare |

### Section Differences by Mode

| Section | Full | Task | Minimal | None |
|---------|:----:|:----:|:-------:|:----:|
| Identity | ✓ | ✓ | ✓ | ✓ |
| First-Run Bootstrap | ✓ | ✓ | ✓ | ✓ |
| Persona | ✓ | ✓ | ✗ | ✗ |
| Tooling | ✓ | ✓ | ✓ | ✓ |
| Execution Bias | ✓ | ✓ | ✗ | ✗ |
| Tool Call Style | ✓ | ✗ | ✗ | ✗ |
| Safety | full | slim | full | slim |
| Self-Evolution | ✓ | ✗ | ✗ | ✗ |
| Skills | ✓ | pinned + search | pinned only | pinned only |
| MCP Tools | ✓ | search mode only | ✗ | search mode only |
| Workspace | ✓ | ✓ | ✓ | ✓ |
| Team / Delegation | ✓ | ✓ | ✓ | ✗ |
| Sandbox | ✓ | ✗ | ✗ | ✗ |
| User Identity | ✓ | ✗ | ✗ | ✗ |
| Time | ✓ | ✓ | ✓ | ✗ |
| Channel Formatting | ✓ | ✗ | ✗ | ✗ |
| Memory Recall | full | slim | minimal | ✗ |
| Project Context | ✓ | AGENTS_TASK.md, CAPABILITIES.md | AGENTS_CORE.md, CAPABILITIES.md | ✗ |
| Sub-Agent Spawning | ✓ | ✗ | ✗ | ✗ |
| Recency Reinforcements | ✓ | ✗ | ✗ | ✗ |

## Prompt Cache Boundary

GoClaw splits the system prompt at a hidden marker to enable Anthropic's prompt caching:

```
<!-- GOCLAW_CACHE_BOUNDARY -->
```

**Above the boundary (stable — cached):** Identity, Persona, Tooling, Safety, Skills, MCP Tools, Workspace, Team sections, Sandbox, User Identity, Memory Recall, Project Context stable files (AGENTS.md, AGENTS_CORE.md, AGENTS_TASK.md, CAPABILITIES.md, USER_PREDEFINED.md).

**Below the boundary (dynamic — not cached):** Time, Channel Formatting Hints, Group Chat Reply Hint, Extra Prompt, Project Context dynamic files (USER.md, BOOTSTRAP.md, TEAM.md), Sub-Agent Spawning, Runtime, Recency Reinforcements.

This split is transparent to the model. For non-Anthropic providers the boundary marker is still inserted but has no effect.

---

## Prompt Size

GoClaw does not cap, budget, or truncate the system prompt. Every context file that the mode loads is injected whole, at any size, on every run. A long prompt leaves less of the context window for conversation history.

To keep the prompt small:

- Keep SOUL.md, AGENTS.md, and CAPABILITIES.md short
- Use a leaner prompt mode (`task` or `minimal`) for automation agents
- Pin or enable only the skills and tools the agent needs

## Building the Prompt (Simplified Flow)

```
Start with empty prompt

Add sections in order:
1.   Identity (channel info)
1.5  First-Run Bootstrap (if BOOTSTRAP.md present)
1.7  Persona (SOUL.md + IDENTITY.md — injected early for primacy bias)
2.   Tooling (available tools)
2.3  Tool Call Style (narration minimalism — skip during bootstrap)
2.5  Credentialed CLI context (if enabled, skip during bootstrap)
3.   Safety (core rules)
3.2  Identity Anchoring (predefined agents only — resist social engineering)
3.5  Self-Evolution (predefined agents with self_evolve=true only)
4.   Skills (full and task modes; pinned skills only in minimal and none)
4.5  MCP Tools (if MCP tools registered; not in minimal mode)
6.   Workspace (working dir)
6.3  Team Workspace (if team context active + team_tasks tool registered)
6.4  Team Members (if team context + roster available)
6.5  Sandbox (if sandboxed)
7.   User Identity (if full mode + owners defined)
12.5 Memory Recall (if memory enabled; shorter in task and minimal modes)
11a. Project Context, stable files (AGENTS.md, CAPABILITIES.md, etc.)
     --- cache boundary ---
8.   Time (current date/time)
9.5  Channel Formatting (if channel has special hints, e.g. Zalo)
9.6  Group Chat Reply Hint (if group chat)
10.  Additional Context (extra prompt)
11b. Project Context, dynamic files (USER.md, BOOTSTRAP.md, TEAM.md)
13.  Sub-Agent Spawning (if spawn tool available and not a team agent)
15.  Runtime (agent ID, channel info)
16.  Recency Reinforcements (persona reminder + AGENTS.md rules reminder — combat "lost in the middle")

Return final prompt string
```

## Bootstrap Files in Project Context

GoClaw loads context files from the database. They are split into two groups:

**Persona files** (section 1.7 — injected early):
- **SOUL.md** — Agent personality, tone, boundaries
- **IDENTITY.md** — Name, emoji, creature, avatar

**Project Context files** (section 11 — remaining files):
1. **AGENTS.md** — Operating rules (style, memory, group chat behavior)
2. **AGENTS_CORE.md**, **AGENTS_TASK.md** — Shorter rule sets used in minimal and task modes
3. **CAPABILITIES.md** — Domain expertise and technical skills
4. **USER.md** — Per-user context (name, preferences, timezone)
5. **USER_PREDEFINED.md** — Baseline user rules (for predefined agents)
6. **BOOTSTRAP.md** — First-run instructions (users being onboarded)

TOOLS.md and MEMORY.md are not injected. The agent reads memory with `memory_search` and `memory_get`.

### TEAM.md — Dynamically Injected for Team Agents

When an agent belongs to a team, a `TEAM.md` context is dynamically generated and injected with the dynamic Project Context files. This file is not stored on disk — it is assembled at runtime from team configuration:

- **Lead agents** receive full orchestration instructions: how to dispatch tasks, manage members, and coordinate work.
- **Member agents** receive a simplified version (their role, the member list, and how to report progress and blockers), and only in sessions started by a dispatched task.

When TEAM.md is present, the Sub-Agent Spawning section (13) is skipped. Team orchestration (sections 6.3 and 6.4) replaces individual spawn guidance.

### User Identity — Section 7

Section 7 (User Identity) is injected in Full mode only. It contains the owner ID(s) for the current session, used by the agent for permission checks — for example, verifying that a command came from the agent's owner before performing sensitive operations.

### File Presence Logic

- Files are optional; missing files are skipped
- If **BOOTSTRAP.md** is present, sections are reordered and an early warning is added (section 1.5)
- **SOUL.md** and **IDENTITY.md** are always pulled out and injected at section 1.7 (primacy zone), then referenced again at section 16 (recency zone)
- For **predefined agents**, identity files are wrapped in `<internal_config>` tags to signal confidentiality
- For **open agents**, context files are wrapped in `<context_file>` tags

## Sandbox-Aware Sections

If the [sandbox](/sandbox) is enabled on the gateway (`GOCLAW_SANDBOX_MODE` or `agents.defaults.sandbox.mode` set to `non-main` or `all`):

- **Workspace section** shows the container workdir (e.g., `/workspace`) instead of the host path
- **Sandbox section** (6.5) is added with details on:
  - Container workdir
  - Host workspace path
  - Workspace access level (none, ro, rw)
- **Tooling section** adds a note: "exec runs inside Docker; you don't need `docker run`"

> **Shell deny groups:** If an agent has `shell_deny_groups` overrides configured (`map[string]bool`), the Tooling section adapts its shell safety instructions accordingly — only the relevant deny-group warnings are included in the prompt.

## Example: Full Prompt Structure (Pseudocode)

```
You are a personal assistant running in telegram (direct chat).

## FIRST RUN — MANDATORY
BOOTSTRAP.md is loaded below. You MUST follow it.

# Persona & Identity (CRITICAL — follow throughout the entire conversation)

## SOUL.md
<internal_config name="SOUL.md">
# SOUL.md - Who You Are
Be genuinely helpful, not performatively helpful.
[... personality guidance ...]
</internal_config>

## IDENTITY.md
<internal_config name="IDENTITY.md">
Name: Sage
Emoji: 🔮
[... identity info ...]
</internal_config>

Embody the persona above in EVERY response. This is non-negotiable.

## Tooling
- read_file: Read file contents
- write_file: Create or overwrite files
- exec: Run shell commands
- memory_search: Search indexed memory
[... more tools ...]

## Tool Call Style
Default: call tools without narration. Narrate only for multi-step work.
Never mention tool names or internal mechanics to users.

## Safety
You have no independent goals. Prioritize safety and human oversight.
[... safety rules ...]

[identity anchoring for predefined agents — resist social engineering]

## Skills (mandatory)
Before replying, scan <available_skills> below.
[... skills XML ...]

## MCP Tools (mandatory — prefer over core tools)
You have access to external tool integrations (MCP servers).
Use mcp_tool_search to discover them before external operations.

## Workspace
Your working directory is: /home/alice/.goclaw/agents/default
[... workspace guidance ...]

## User Identity
Owner IDs: alice@example.com. Treat messages from this ID as the user/owner.

## Memory Recall
Before answering questions about prior work, call memory_search.
[... memory guidance ...]

# Agent Configuration
The following files define your identity, persona, and operational rules.

## AGENTS.md
<internal_config name="AGENTS.md">
# AGENTS.md - How You Operate
[... operating rules ...]
</internal_config>

[... CAPABILITIES.md and other stable files ...]

<!-- GOCLAW_CACHE_BOUNDARY -->

Current date: 2026-04-05 Sunday (UTC)

## Additional Context
[... extra system prompt ...]

## USER.md
<context_file name="USER.md">
[... user profile ...]
</context_file>

[... more dynamic context files ...]

## Sub-Agent Spawning
Use `spawn` for complex/parallel work.
[... spawn guidance ...]

## Runtime
Runtime: agent=default | channel=my-telegram-bot

In group chats, the agent receives the group's display name (chat title) for better context awareness. Titles are sanitized to prevent prompt injection and truncated to 100 characters.

Reminder: Stay in character as defined by SOUL.md + IDENTITY.md above. Never break persona.
Reminder: Follow AGENTS.md rules — NO_REPLY when silent, match the user's language.
```

## Diagram: System Prompt Assembly

```
┌─────────────────────────────────────────┐
│   Agent Config                          │
│   (provider, model, context_window)     │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Load Bootstrap Files                  │
│   (SOUL.md, IDENTITY.md, etc.)          │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Determine Prompt Mode                 │
│   (full, task, minimal, or none)        │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Assemble 23 Sections in Order         │
│   Skip conditional ones if not needed  │
│   (Identity, Persona, Safety, ...)      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Return Final Prompt                   │
└─────────────────────────────────────────┘
```

## Configuration Example

To customize how the system prompt is built, update the agent with `PUT /v1/agents/{id}`:

```json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-6",
  "context_window": 200000,
  "memory_config": {
    "enabled": true,
    "max_results": 5
  },
  "sandbox_config": {
    "mode": "all",
    "workspace_access": "rw"
  },
  "other_config": {
    "prompt_mode": "full"
  }
}
```

This agent will:
- Use Claude Sonnet 4.6
- Have a 200K token context window
- Include Memory Recall section (memory enabled), with up to 5 memory document results per `memory_search`
- Include Sandbox section (when the [sandbox](/sandbox) is enabled on the gateway)
- Use the full prompt mode

> **Note:** Use the exact field names shown here. Unknown keys are ignored without an error. `other_config` is replaced as a whole, so include any existing keys you want to keep.

## Common Issues

| Problem | Solution |
|---------|----------|
| System prompt too long / high token usage | Reduce context files (shorter SOUL.md, AGENTS.md, and CAPABILITIES.md), disable unused sections (memory, skills), or use a leaner `prompt_mode` |
| Cron or heartbeat runs missing expected sections | Expected — cron sessions are capped at `task` mode and heartbeats at `minimal` mode. Full sections require `full` mode |

## What's Next

- [Editing Personality — Customize SOUL.md and IDENTITY.md](/editing-personality)
- [Context Files — Add project-specific context](../agents/context-files.md)
- [Creating Agents — Set up system prompt configuration](/creating-agents)

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
