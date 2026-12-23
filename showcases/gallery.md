# Gallery

> Real-world examples and deployment scenarios for GoClaw.

## Overview

This page showcases how GoClaw can be deployed in different scenarios — from a personal Telegram bot to a multi-tenant team platform. Use these as starting points for your own setup.

GoClaw stores agents and channels in the database. Each scenario shows the API request bodies; you can enter the same values in the dashboard. A channel's `agent_id` is the agent's UUID, returned when you create it.

## Deployment Scenarios

### Personal AI Assistant

A single agent on Telegram for personal use.

**Agent** (`POST /v1/agents`):

```jsonc
{
  "agent_key": "assistant",
  "display_name": "Assistant",
  "agent_type": "predefined",
  "provider": "openrouter",
  "model": "anthropic/claude-sonnet-4-5-20250929"
}
```

**Channel** (`POST /v1/channels/instances`):

```jsonc
{
  "name": "my-telegram",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // from @BotFather
}
```

**What you get:** A personal assistant that remembers your preferences, searches the web, runs code, and manages files — all through Telegram.

### Team Coding Bot

A predefined agent shared across a development team on Discord.

**Agent** (`POST /v1/agents`):

```jsonc
{
  "agent_key": "code-bot",
  "display_name": "Code Bot",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-opus-4-6",
  "tools_config": {
    "allow": ["read_file", "write_file", "list_files", "edit", "exec", "web_search", "web_fetch", "memory_search", "memory_get", "skill_search", "use_skill"]
  },
  "max_tool_iterations": 50
}
```

**Channel** (`POST /v1/channels/instances`):

```jsonc
{
  "name": "team-discord",
  "channel_type": "discord",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // from Discord Developer Portal
}
```

**What you get:** A shared coding assistant with consistent personality (predefined), a tool list focused on coding, and extended tool iterations for complex tasks. Each team member gets personal context via USER.md.

### Multi-Channel Support Bot

One agent available on Telegram, Discord, and WebSocket simultaneously.

**Agent** (`POST /v1/agents`):

```jsonc
{
  "agent_key": "support-bot",
  "display_name": "Support Bot",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-sonnet-4-5-20250929",
  "tools_config": {
    "allow": ["message", "web_search", "web_fetch", "memory_search", "memory_get", "skill_search", "use_skill"]
  }
}
```

**Channels** (`POST /v1/channels/instances`, one request each):

```jsonc
{
  "name": "support-telegram",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // Telegram bot token
}
```

```jsonc
{
  "name": "support-discord",
  "channel_type": "discord",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // Discord bot token
}
```

**What you get:** Consistent support experience across channels. Users on Telegram and Discord talk to the same agent with the same knowledge base.

### Agent Team with Delegation

A lead agent that delegates specialized tasks to other agents.

**Agents** (`POST /v1/agents`, one request each):

```jsonc
{
  "agent_key": "lead",
  "display_name": "Lead",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-opus-4-6"
}
```

```jsonc
{
  "agent_key": "researcher",
  "display_name": "Researcher",
  "agent_type": "predefined",
  "provider": "openrouter",
  "model": "google/gemini-2.5-pro",
  "tools_config": {
    "allow": ["read_file", "write_file", "list_files", "web_search", "web_fetch", "memory_search", "memory_get", "team_tasks"]
  }
}
```

```jsonc
{
  "agent_key": "writer",
  "display_name": "Writer",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-sonnet-4-5-20250929",
  "tools_config": {
    "allow": ["read_file", "write_file", "list_files", "edit", "web_search", "web_fetch", "team_tasks"]
  }
}
```

Then create a team on the dashboard's **Agent Link & Team** page, with `lead` as the lead and the other two as members.

**What you get:** The lead agent coordinates work, delegating research to a Gemini-powered agent and writing tasks to a Claude-powered agent. Each uses the best model for its role.

## Community

Have a GoClaw deployment you'd like to showcase? Open a pull request to add it here.

## What's Next

- [What Is GoClaw](/what-is-goclaw) — Start from the beginning
- [Quick Start](/quick-start) — Get running in 5 minutes
- [Configuration](/configuration) — Full config reference

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
