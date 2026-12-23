# Multi-Channel Setup

> Put the same agent on Telegram, Discord, and WebSocket simultaneously.

## Overview

GoClaw runs multiple channels from one gateway process. A single agent can receive messages from Telegram, Discord, and direct WebSocket clients at the same time — each channel has its own session scope, so conversations stay isolated per channel and user.

**What you need:**
- A working gateway with at least one agent created
- Web dashboard access at `http://localhost:18790`
- Bot tokens for each messaging platform

## Step 1: Gather your tokens

You need a bot token for each messaging platform:

**Telegram:** Message [@BotFather](https://t.me/BotFather) → `/newbot` → copy token
**Discord:** [discord.com/developers](https://discord.com/developers/applications) → New Application → Bot → Add Bot → copy token. Enable **Message Content Intent** under Privileged Gateway Intents.

WebSocket needs no external token — clients authenticate with your gateway token.

## Step 2: Create channel instances

Open the web dashboard and go to **Channels → Create Instance**. Create one instance per platform:

**Telegram:**
- **Channel type:** Telegram
- **Name:** `main-telegram`
- **Agent:** Select your agent
- **Credentials:** Paste the bot token from @BotFather
- **Config:** Set `dm_policy` to `pairing` (recommended) or `open`

Click **Save**.

**Discord:**
- **Channel type:** Discord
- **Name:** `main-discord`
- **Agent:** Select the same agent
- **Credentials:** Paste the Discord bot token
- **Config:** Set `dm_policy` to `open`, `require_mention` to `true`

Click **Save**.

Both channels are immediately active — no gateway restart needed. WebSocket is built into the gateway and needs no instance creation.

On startup you should see log lines like:
```
INFO telegram bot connected username=YourBotName
INFO discord bot connected username=YourBotName id=...
INFO goclaw gateway starting ...
```

<details>
<summary><strong>Via API</strong></summary>

Send one request per channel. `agent_id` is your agent's UUID, from `GET /v1/agents/{agent_key}`:

```bash
curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "main-telegram",
    "channel_type": "telegram",
    "agent_id": "YOUR_AGENT_UUID",
    "credentials": { "token": "YOUR_TELEGRAM_BOT_TOKEN" },
    "config": {
      "dm_policy": "pairing",
      "require_mention": true,
      "reaction_level": "minimal"
    }
  }'

curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "main-discord",
    "channel_type": "discord",
    "agent_id": "YOUR_AGENT_UUID",
    "credentials": { "token": "YOUR_DISCORD_BOT_TOKEN" },
    "config": {
      "dm_policy": "open",
      "require_mention": true,
      "history_limit": 50
    }
  }'
```

Channel blocks and `bindings` in `config.json`, and channel token environment variables, do not start or route channels. See [Channel Instances](/channel-instances) for the full API.

</details>

## Step 3: Connect a WebSocket client

WebSocket is built into the gateway — no extra setup needed. Connect and authenticate:

```javascript
const ws = new WebSocket('ws://localhost:18790/ws');

// First frame must be connect
ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'req',
    id: '1',
    method: 'connect',
    params: {
      token: 'your-gateway-token',
      user_id: 'web-user-alice'
    }
  }));
};

// Send a chat message
let chatId;
function chat(message) {
  chatId = String(Date.now());
  ws.send(JSON.stringify({
    type: 'req',
    id: chatId,
    method: 'chat.send',
    params: {
      agentId: 'my-assistant',
      message: message,
      stream: true
    }
  }));
}

// Listen for responses and streaming chunks
ws.onmessage = (e) => {
  const frame = JSON.parse(e.data);
  if (frame.type === 'event' && frame.event === 'agent' && frame.payload.type === 'chunk') {
    process.stdout.write(frame.payload.payload.content);
  }
  // Responses carry the request id, not the method
  if (frame.type === 'res' && frame.id === chatId) {
    console.log('\n[done]');
  }
};
```

See [WebSocket Channel](/channel-websocket) for the full protocol reference.

## Step 4: Verify cross-channel isolation

Direct-message sessions are always isolated by channel and user. This means:
- Alice on Telegram and Alice on Discord have **separate** conversation histories
- The agent treats them as different users

Verify isolation in the dashboard: go to **Sessions** and filter by agent — you should see separate sessions for each channel.

This scope is fixed. The older `sessions.dm_scope` setting in `config.json` is ignored, and the gateway logs a warning if you set it to another value.

## Telegram message handling

Telegram has a 4096-character message limit. GoClaw handles long responses automatically:

- Long messages are split into multiple parts at natural boundaries (paragraphs, code blocks)
- HTML formatting is attempted first for rich output
- If HTML parsing fails, the message falls back to plain text
- No configuration needed — this is fully automatic

## Channel comparison

| Feature | Telegram | Discord | WebSocket |
|---------|----------|---------|-----------|
| Setup | @BotFather token | Developer Portal token | None (use gateway token) |
| DM policy default | `pairing` | `pairing` | Auth via gateway token |
| Group/server support | Yes | Yes | N/A |
| Streaming | Optional (`dm_stream`) | No (final answer only) | Native (chunk events) |
| Mention required in groups | Yes (default) | Yes (default) | N/A |
| Custom client | No | No | Yes |

## Restrict tools per channel

You can allow different tool sets per channel. Go to **Agents → your agent → Config tab** and configure per-channel tool policies.

<details>
<summary><strong>Via config.json</strong></summary>

```json
{
  "agents": {
    "list": {
      "my-assistant": {
        "tools": {
          "byProvider": {
            "telegram": { "deny": ["exec", "write_file"] },
            "discord":  { "deny": ["exec", "write_file"] }
          }
        }
      }
    }
  }
}
```

</details>

WebSocket clients (usually developers or internal tools) can keep full tool access.

## File attachments

When the agent uses `write_file` to generate a file, it is automatically delivered as a channel attachment. This works across Telegram, Discord, and other supported channels — no extra configuration needed.

## Common Issues

| Problem | Solution |
|---------|----------|
| Telegram bot not responding | Check `dm_policy`. Default is `"pairing"` — approve the code the bot replies with (dashboard or `goclaw pairing approve <code>`), or set `"open"` for testing. |
| Discord bot offline in server | Verify the bot has been added to the server via OAuth2 URL Generator with `bot` scope and `Send Messages` permission. |
| WebSocket connect rejected | Ensure `token` in your connect frame matches `GOCLAW_GATEWAY_TOKEN`. An empty token starts [browser pairing](/channel-browser-pairing) and stays unauthenticated until approved; a wrong token is rejected with `UNAUTHORIZED`. |
| Messages routing to wrong agent | Check channel instance agent assignment in Dashboard → Channels. |
| Same user gets different sessions on Telegram vs Discord | Expected. Sessions are always separate per channel. |

## What's Next

- [Telegram Channel](/channel-telegram) — full Telegram config reference including groups, topics, and STT
- [Discord Channel](/channel-discord) — Discord gateway intents and setup
- [WebSocket Channel](/channel-websocket) — full RPC protocol reference
- [Personal Assistant](/recipe-personal-assistant) — single-channel starting point

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
