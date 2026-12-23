# Feishu Channel

[Feishu](https://www.feishu.cn/) (飞书) messaging integration for China users — supporting DMs, groups, and message cards via WebSocket or webhook.

## Setup

**Create Feishu App:**

1. Go to https://open.feishu.cn
2. Create custom app → fill Basic Information
3. Under "Bots" → enable "Bot" capability
4. Set bot name and avatar
5. Copy `App ID` and `App Secret`
6. Grant permissions: `im:message`, `im:message.p2p_msg:send`, `im:message.group_msg:send`, `contact:user.id:readonly`

**Enable Feishu:**

Create a channel instance in the dashboard (**Channels → Add Channel**) or with `POST /v1/channels/instances` (see [Channel Instances](/channel-instances)):

```json
{
  "name": "my-feishu-bot",
  "channel_type": "feishu",
  "agent_id": "YOUR_AGENT_UUID",
  "enabled": true,
  "credentials": {
    "app_id": "YOUR_APP_ID",
    "app_secret": "YOUR_APP_SECRET"
  },
  "config": {
    "connection_mode": "websocket",
    "domain": "feishu",
    "dm_policy": "pairing",
    "group_policy": "pairing"
  }
}
```

Channel blocks in `config.json` and channel token environment variables do not start a channel.

## Configuration

`app_id`, `app_secret`, `encrypt_key`, and `verification_token` go in the instance's `credentials`; the other keys go in its `config`. `enabled` is a field on the instance itself:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | true | Enable/disable channel |
| `app_id` | string | required | App ID from Feishu Developer Console |
| `app_secret` | string | required | App Secret from Feishu Developer Console |
| `encrypt_key` | string | -- | Optional message encryption key |
| `verification_token` | string | -- | Optional webhook verification token |
| `domain` | string | `"lark"` | `"feishu"` for China (must be set explicitly), `"lark"` for Larksuite |
| `connection_mode` | string | `"websocket"` | `"websocket"` or `"webhook"` |
| `webhook_port` | int | 0 | Port for a separate webhook server (0 = share the gateway port) |
| `webhook_path` | string | `"/feishu/events"` | Webhook endpoint path |
| `allow_from` | list | -- | User ID allowlist (DMs) |
| `dm_policy` | string | `"pairing"` | `pairing`, `allowlist`, `open`, `disabled` |
| `group_policy` | string | `"pairing"` | `pairing`, `open`, `allowlist`, `disabled` |
| `group_allow_from` | list | -- | Group ID allowlist |
| `require_mention` | bool | true | Require bot mention in groups |
| `topic_session_mode` | string | `"disabled"` | `"disabled"` or `"enabled"` for thread isolation |
| `text_chunk_limit` | int | 4000 | Max text characters per message |
| `media_max_mb` | int | 30 | Max media file size (MB) |
| `render_mode` | string | `"auto"` | `"auto"` (detect), `"card"`, `"raw"` |
| `streaming` | bool | true | Accepted but currently has no effect |
| `reaction_level` | string | -- | `off` disables reactions. `full` or unset shows a Typing reaction while the agent works. `minimal` shows nothing. The dashboard form pre-fills `off` |
| `history_limit` | int | 200 | Max pending group messages for context (0 = default, negative = disabled) |
| `block_reply` | bool | -- | Override gateway block_reply (nil=inherit) |
| `chat_behavior` | object | -- | Override gateway [human-like delivery](/channels-overview#human-like-delivery) for this channel (nil = inherit) |
| `voice_agent_id` | string | -- | Key of the agent that handles voice messages |

## Transport Modes

### WebSocket (Default)

Persistent connection with auto-reconnect. Recommended for low latency.

```json
{
  "connection_mode": "websocket"
}
```

### Webhook

Feishu sends events via HTTP POST. Choose:

1. **Mount on gateway mux** (`webhook_port: 0`, default): Handler shares main gateway port
2. **Separate server** (`webhook_port: 3000`): Dedicated webhook listener

```json
{
  "connection_mode": "webhook",
  "webhook_port": 0,
  "webhook_path": "/feishu/events"
}
```

Then configure the webhook URL in Feishu Developer Console:
- Gateway mux: `https://your-gateway.com/feishu/events`
- Separate server: `https://your-webhook-host:3000/feishu/events`

In gateway mux mode, the route is mounted when the gateway starts. If you create a webhook-mode instance while the gateway is running, restart the gateway so that the URL exists.

## Features

### Streaming Cards

Replies are not streamed. GoClaw sends each reply once it is complete, and `render_mode` decides the format:

- `auto` (default) — An interactive card when the reply has a code block or a table, otherwise a text message
- `card` — Always an interactive card
- `raw` — Always a text message

### Media Handling

**Inbound**: Images, files, audio, video, stickers auto-downloaded and saved:

| Type | Extension |
|------|-----------|
| Image | `.png` |
| File | Original extension |
| Audio | `.opus` |
| Video | `.mp4` |
| Sticker | `.png` |

Max 30 MB by default (`media_max_mb`).

**Outbound**: Files auto-detected and uploaded with correct type (opus, mp4, pdf, doc, xls, ppt, or stream).

**Rich post messages**: GoClaw also extracts images embedded in Feishu rich-text `post` messages (not only standalone image messages). Images within a post body are downloaded and included alongside other media in the inbound message context.

### @Mention Support

The bot sends native Feishu @mentions in group messages. When the agent response contains `@open_id` patterns (e.g. `@ou_abc123`), they are automatically converted to native Lark `at` elements that trigger real notifications to the mentioned user. This works in both `post` text messages and interactive card messages.

### Mention Resolution

Feishu sends placeholder tokens (e.g., `@_user_1`). Bot parses mention list and resolves to `@DisplayName`.

### Thread Session Isolation

When `topic_session_mode: "enabled"`, each thread gets isolated conversation:

```
Session key: "{chatID}:topic:{rootMessageID}"
```

Different threads in same group maintain separate histories.

### Slash Commands (File Writer Management)

In group chats, group members can manage file-write permissions using slash commands:

| Command | Description |
|---------|-------------|
| `/addwriter <@mention or reply>` | Grant file-write permission to a user in the group |
| `/removewriter <@mention or reply>` | Revoke file-write permission from a user |
| `/writers` | List all users with file-write permissions in the group |

**How to specify the target user:** Reply to the user's message and send the command, or @mention them in the same message. Self-grant is supported by @mentioning yourself.

**Authorization:** Only existing file writers can manage the list. When the list is empty, the first caller can seed it by specifying an explicit target.

> These commands work in group chats only. DMs are rejected.

### Lark Docx Auto-Fetch

When a Lark docx URL is pasted in chat, GoClaw automatically detects and fetches the document content via the Lark API and inlines it into the agent's prompt — no tool call required.

**Supported URL formats:**
- `https://*.feishu.cn/docx/<id>`
- `https://*.larksuite.com/docx/<id>`

**Required app permission scope:** `docx:document:readonly` — add this in your Feishu Developer Console under Permissions & Scopes.

**Implementation details:**
- LRU cache: 128 entries, 5-minute TTL (repeated links in the same session are served from cache)
- Content truncated at 8,000 runes to fit the agent's context window
- Duplicate doc IDs in the same message are collapsed — each doc is fetched only once

> Only `/docx/` URLs are supported. Sheets, Base, Wiki, and other Lark document types are out of scope.

### list_group_members Tool

When connected to a Feishu channel, agents have access to the `list_group_members` tool. It returns all members of the current group chat with their `open_id` and display name.

```
list_group_members(channel?, chat_id?) → { count, members: [{ member_id, name }] }
```

Use cases: checking who is in a group, identifying members before mentioning them, attendance tracking. To @mention a member in a reply, use `@member_id` (e.g. `@ou_abc123`) — the bot converts it to a native Feishu mention with notification.

> This tool is only available on Feishu/Lark channels. It will not appear in the tool list for other channel types.

### Speech-to-Text

Voice messages are transcribed with ElevenLabs when an ElevenLabs API key is configured (`tts.elevenlabs.api_key` or `GOCLAW_TTS_ELEVENLABS_API_KEY`). Transcription has a 10-second limit per message.

Set `voice_agent_id` in the instance `config` to route voice messages to a specific agent.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Invalid app credentials" | Check app_id and app_secret. Ensure app is published. |
| Webhook not receiving events | Verify webhook URL is publicly accessible. Check Feishu Developer Console event subscriptions. |
| WebSocket keeps disconnecting | Check network. Verify app has `im:message` permission. |
| Reply not shown as a card | Check `render_mode`. With `auto`, only replies with code blocks or tables use a card. |
| Media upload fails | Verify file type matches. Check file size under `media_max_mb`. |
| Mention not parsed | Ensure bot is mentioned. Check mention list in webhook payload. |
| Wrong domain | China users must set `domain: "feishu"`. International users use `domain: "lark"`. |

## What's Next

- [Overview](/channels-overview) — Channel concepts and policies
- [Larksuite](/channel-larksuite) — Larksuite (international) setup
- [Telegram](/channel-telegram) — Telegram bot setup
- [Browser Pairing](/channel-browser-pairing) — Pairing flow

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
