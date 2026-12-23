# GoClaw Channels Documentation Index

Complete documentation for all messaging platform integrations in GoClaw.

## Quick Start

1. **[Overview](./overview.md)** — Concepts, policies, message flow diagram
2. **[Telegram](./telegram.md)** — Long polling, forum topics, STT, streaming
3. **[Bitrix24](./bitrix24.md)** — imbot OAuth portal install, per-user MCP, dedup
4. **[Discord](./discord.md)** — Gateway API, placeholder editing, threads
5. **[Slack](./slack.md)** — Socket Mode, threads, streaming, reactions, debounce
6. **[Larksuite](./larksuite.md)** — WebSocket/Webhook, message cards, media
7. **[Zalo OA](./zalo-oa.md)** — Official Account, DM-only, pairing, images
8. **[Zalo Personal](./zalo-personal.md)** — Personal account (unofficial), DM + groups
9. **[WhatsApp](./whatsapp.md)** — Direct connection, QR auth, media, typing indicators, pairing
10. **[WebSocket](./websocket.md)** — Direct RPC, custom clients, streaming events
11. **[Browser Pairing](./browser-pairing.md)** — 8-char code auth, device approval

## Channel Comparison Table

| Feature | Telegram | Discord | Slack | Larksuite | Zalo OA | Zalo Pers | WhatsApp | WebSocket |
|---------|----------|---------|-------|--------|---------|-----------|----------|-----------|
| **Setup Complexity** | Easy | Easy | Easy | Medium | Medium | Hard | Medium | Very Easy |
| **Transport** | Polling | Gateway | Socket Mode | WS/Webhook | Polling | Protocol | Direct connection | WebSocket |
| **DM Support** | Yes | Yes | Yes | Yes | Yes | Yes | Yes | N/A |
| **Group Support** | Yes | Yes | Yes | Yes | No | Yes | Yes | N/A |
| **Streaming** | Yes | No | Yes | No | No | No | No | Yes |
| **Rich Format** | HTML | Markdown | mrkdwn | Cards | Plain | Plain | WA native | JSON |
| **Reactions** | Yes | -- | Yes | Yes | -- | -- | -- | -- |
| **Media** | Photos, Voice, Files | Files, Embeds | Files (20MB) | Images, Files | Images | Images, Files | Images, Video, Audio, Docs | N/A |
| **Auth Method** | Token | Token | 2 Tokens | App ID + Secret | API Key | QR Code | QR Code | Token + Pairing |
| **Risk Level** | Low | Low | Low | Low | Low | High | Medium | Low |

## Configuration Files

Channels run as **channel instances** stored in the database, not from `config.json`. Create one in the dashboard (**Channels > Add Channel**), with `goclaw channels add` (Telegram, Discord), or with `POST /v1/channels/instances`:

```json
{
  "name": "my-telegram-bot",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "enabled": true,
  "credentials": { "token": "YOUR_BOT_TOKEN" },
  "config": { "dm_policy": "pairing" }
}
```

Secret values (tokens, API keys) go in `credentials`, everything else in `config`. Channel blocks in `config.json` and channel token environment variables do not start a channel. See [Channel Instances](/channel-instances) for the full API.

## Common Patterns

### DM Policies

All channels support DM access control:

- `pairing` — Require 8-char code approval (default for Telegram, Discord, Slack, Larksuite, Zalo OA, WhatsApp)
- `allowlist` — Only listed users (restrict to team members)
- `open` — Accept all DMs (public bots)
- `disabled` — No DMs (groups only)

### Group Policies

For channels supporting groups:

- `pairing` — Require approval per group (default for Telegram, Discord, Slack, Larksuite, WhatsApp)
- `open` — Accept all groups
- `allowlist` — Only listed groups
- `disabled` — No group messages

### Message Handling

All channels:
1. Listen for platform events
2. Build `InboundMessage` (sender, chat ID, content, media)
3. Publish to message bus
4. Agent processes and responds
5. Manager routes to channel
6. Channel formats and delivers (respecting 2K-4K char limits)

### Allowlist Format

List platform user IDs:

```json
{
  "allow_from": ["123456789", "987654321"]
}
```

Use the platform's IDs. Usernames such as `@alice` do not match.

## Setup Checklist

### Telegram

- [ ] Create bot with @BotFather
- [ ] Copy token
- [ ] Create a Telegram channel instance with the token
- [ ] Optionally: Configure per-group overrides, STT proxy, streaming

### Discord

- [ ] Create app at developer portal
- [ ] Enable "Message Content Intent"
- [ ] Copy bot token
- [ ] Add bot to servers with correct permissions
- [ ] Create a Discord channel instance with the token

### Slack

- [ ] Create Slack app at api.slack.com
- [ ] Enable Socket Mode, copy App-Level Token (`xapp-`)
- [ ] Add Bot Token Scopes, install to workspace
- [ ] Copy Bot User OAuth Token (`xoxb-`)
- [ ] Create a Slack channel instance with both tokens
- [ ] Invite bot to channels

### Larksuite

- [ ] Create custom app
- [ ] Copy App ID + Secret
- [ ] Choose transport: WebSocket (default) or Webhook
- [ ] If webhook: Set URL in Larksuite console
- [ ] Create a Feishu/Lark channel instance

### Zalo OA

- [ ] Create Official Account at oa.zalo.me
- [ ] Enable Bot API
- [ ] Copy API key
- [ ] Create a Zalo OA channel instance (long polling)

### Zalo Personal

- [ ] **Acknowledge account ban risk**
- [ ] Create a Zalo Personal channel instance in the dashboard
- [ ] Scan the QR code with the Zalo app

### WhatsApp

- [ ] Create channel in UI: Channels > Add Channel > WhatsApp
- [ ] Scan QR code with WhatsApp (You > Linked Devices > Link a Device)
- [ ] Configure DM/group policies as needed

### WebSocket

- [ ] Nothing to set up — built-in!
- [ ] Clients can request pairing codes
- [ ] Or connect with gateway token

## Testing Channels

### Manual Test (CLI)

Send the bot a message from the platform itself. With the `pairing` policy it replies with a code, which you approve:

```bash
goclaw pairing approve ABCD1234
```

For WebSocket, see the gateway protocol docs.

### Check Status

```bash
goclaw channels list
# Lists channel instances and whether each one is enabled
```

For live health, use the dashboard or the `channels.status` WebSocket method.

### View Logs

The gateway logs to stdout. It also writes to the file named in `GOCLAW_LOG_FILE`, or to `/var/log/goclaw/goclaw.log` when the `/var/log/goclaw` directory exists.

```bash
grep -i telegram /var/log/goclaw/goclaw.log
grep -i discord /var/log/goclaw/goclaw.log
```

## Troubleshooting

### Bot Not Responding

1. Check the channel instance is enabled
2. Check policy settings (DM policy, group policy)
3. Check allowlist (if applicable)
4. Check logs for errors

### Media Not Sent

1. Verify file type is supported
2. Check file size under platform limits
3. Ensure temp file exists
4. Check channel has permission to send media

### Connection Drops

1. Check network connectivity
2. Verify auth credentials
3. Check service rate limits
4. Restart channel

## What's Next

- **[Development Rules](../../core-concepts/how-goclaw-works.md)** — Code style for channels
- **[System Architecture](../../core-concepts/how-goclaw-works.md)** — How channels fit in
- **[Gateway Protocol](../../reference/websocket-protocol.md)** — WebSocket protocol details
