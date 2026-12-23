# Personal Assistant

> Single-user AI assistant on Telegram with memory and a custom personality.

## Overview

This recipe walks you from zero to a personal assistant: one gateway, one agent, one Telegram bot. By the end your assistant will remember things across conversations and respond with the personality you give it.

**What you need:**
- GoClaw binary (see [Getting Started](../getting-started/))
- PostgreSQL database with pgvector
- A Telegram bot token from @BotFather
- An API key from any supported LLM provider

## Step 1: Run the setup wizard

```bash
./goclaw onboard
```

The command asks for your PostgreSQL connection, then generates the gateway token and encryption key and runs the migrations.

It saves a `config.json` (no secrets) and a `.env.local` file (secrets only). Start the gateway:

```bash
source .env.local && ./goclaw
```

With the gateway running, open a second terminal and run the setup wizard:

```bash
source .env.local && ./goclaw setup
```

The wizard covers three steps:

1. **Provider** — choose your LLM provider and paste its API key (OpenRouter is recommended for access to many models)
2. **Agent** — name your agent and pick its provider and model
3. **Channel** — select `Telegram`, paste your bot token, and bind it to the agent

You can do the same steps in the dashboard at `http://localhost:18790`.

## Step 2: Understand the default config

After onboarding, `config.json` looks roughly like this:

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.goclaw/workspace",
      "provider": "anthropic",
      "model": "claude-sonnet-4-5-20250929"
    }
  },
  "gateway": {
    "host": "0.0.0.0",
    "port": 18790
  },
  "tools": {
    "browser": {
      "enabled": true,
      "headless": true
    }
  }
}
```

Providers, agents, and channels are stored in the database, not in this file. Your Telegram channel uses `dm_policy: "pairing"` by default: a new user must be approved before the bot responds. This protects your bot from strangers.

## Step 3: Pair your Telegram account

Send any message to your bot on Telegram. It replies with a pairing code. Approve the code on the **Nodes** page of the web dashboard (`http://localhost:18790`), or in the terminal:

```bash
./goclaw pairing approve ABCD1234
```

Once approved, the bot responds to your messages.

Alternatively, use `./goclaw agent chat` to chat directly in the terminal without pairing.

## Step 4: Customize the personality (SOUL.md)

Your agent has a `SOUL.md` file that defines its personality. Edit it in the dashboard:

Go to **Agents → your agent → Files tab → SOUL.md** and edit inline. For example:

```markdown
You are a sharp, direct research partner. You prefer short answers over long explanations
unless the user explicitly asks to dig deeper. You have a dry sense of humor.
You never hedge with "I think" or "I believe" — just state your answer.
```

Click **Save** when done.

<details>
<summary><strong>Via API</strong></summary>

Agent files are edited over WebSocket RPC. Connect to `ws://localhost:18790/ws`, authenticate, and send (`agentId` is your agent's key):

```json
{
  "type": "req",
  "id": "2",
  "method": "agents.files.set",
  "params": {
    "agentId": "assistant",
    "name": "SOUL.md",
    "content": "You are a sharp, direct research partner. You prefer short answers over long explanations unless the user explicitly asks to dig deeper. You have a dry sense of humor. You never hedge with \"I think\" or \"I believe\" — just state your answer."
  }
}
```

</details>

See [Editing Personality](/editing-personality) for full SOUL.md reference.

## Step 5: Enable memory

Memory is on by default for new agents. GoClaw stores it in PostgreSQL and uses pgvector for hybrid search. The agent writes notes to memory files with `write_file` and `edit`, and finds them with `memory_search`. For vector search, enable **Embedding** in the settings of an OpenAI-compatible provider.

To verify memory is active, send your bot: "Remember that I prefer Python over JavaScript." Then in a later session: "What programming language do I prefer?" — the agent recalls from memory.

You can also check memory status in the dashboard: go to **Agents → your agent** and verify the memory config shows as enabled.

## Optional: Personalize your agent

A few extra touches you can configure in the dashboard under **Agents → your agent**:

- **Emoji:** Set an emoji icon via the emoji selector in the agent detail page — this shows in the agent list and chat UI
- **Skill learning:** (Predefined agents only) Toggle **Skill Learning** to let the agent capture reusable workflows as skills after complex tasks. Set the nudge interval to control how often the agent suggests creating skills.

## Common Issues

| Problem | Solution |
|---------|----------|
| Bot doesn't respond in Telegram | Check `dm_policy`. With `"pairing"`, the owner must approve the code the bot sends you. Set `"open"` to skip pairing. |
| Memory not working | Confirm memory is enabled for the agent and that a provider has embedding enabled. Check gateway logs for embedding errors. |
| "No provider configured" error | Add a provider in the dashboard or with `./goclaw setup`, and check that your agent uses it. |
| Bot responds to everyone | Set `dm_policy: "allowlist"` and `allow_from: ["YOUR_NUMERIC_USER_ID"]` in the Telegram channel's config. Usernames do not match. |

## What's Next

- [Editing Personality](/editing-personality) — customize SOUL.md, IDENTITY.md, USER.md
- [Telegram Channel](/channel-telegram) — full Telegram configuration reference
- [Team Chatbot](/recipe-team-chatbot) — add specialist agents for different tasks
- [Multi-Channel Setup](/recipe-multi-channel) — put the same agent on Discord and WebSocket too

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
