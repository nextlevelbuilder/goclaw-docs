# Zalo OA Channel

Zalo Official Account (OA) integration. DM-only with pairing-based access control and image support.

## Setup

**Create Zalo OA:**

1. Go to https://oa.zalo.me
2. Create Official Account (requires Zalo phone number)
3. Set up OA name, avatar, and cover photo
4. In OA settings, go to "Settings" → "API" → "Bot API"
5. Create API key
6. Copy API key for configuration

**Enable Zalo OA:**

Create a channel instance in the dashboard (**Channels → Add Channel**) or with `POST /v1/channels/instances` (see [Channel Instances](/channel-instances)):

```json
{
  "name": "my-zalo-oa",
  "channel_type": "zalo_oa",
  "agent_id": "YOUR_AGENT_UUID",
  "enabled": true,
  "credentials": { "token": "YOUR_API_KEY" },
  "config": {
    "dm_policy": "pairing",
    "allow_from": []
  }
}
```

Channel blocks in `config.json` and channel token environment variables do not start a channel.

## Configuration

`token` goes in the instance's `credentials`; the other keys go in its `config`. `enabled` is a field on the instance itself:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | true | Enable/disable channel |
| `token` | string | required | API key from Zalo OA console |
| `allow_from` | list | -- | User ID allowlist |
| `dm_policy` | string | `"pairing"` | `pairing`, `allowlist`, `open`, `disabled` |
| `media_max_mb` | int | 5 | Accepted but currently has no effect; inbound images are capped at 10 MB |
| `block_reply` | bool | -- | Override gateway block_reply (nil=inherit) |
| `chat_behavior` | object | -- | Override gateway [human-like delivery](/channels-overview#human-like-delivery) for this channel (nil = inherit) |

## Features

### DM-Only

Zalo OA only supports direct messaging. Group functionality is not available. All messages are treated as DMs.

### Long Polling

The bot always long-polls the Zalo API for new messages. No public URL is needed. Server returns messages and marks them read.

- Poll timeout: 30 seconds (default)
- Error backoff: 5 seconds
- Text limit: 2,000 characters per message
- Inbound image limit: 10 MB

### Image Support

Bot can receive and send images (JPG, PNG).

**Receive**: Images are downloaded and stored as temporary files during message processing.

**Send**: Put a `[photo:URL]` marker with a public image URL in the message text. The rest of the text becomes the caption:

```
Here's your image [photo:https://example.com/image.jpg]
```

File attachments (for example from `send_file`) are not delivered on Zalo OA.

### Pairing by Default

Default DM policy is `"pairing"`. New users see pairing code instructions with 60-second debounce (no spam). Owner approves in the dashboard or via:

```bash
goclaw pairing approve CODE
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Invalid API key" | Check token from Zalo OA console. Ensure OA is active and Bot API enabled. |
| No messages received | Verify polling is running (check logs). Ensure OA can accept messages (not suspended). |
| Image upload fails | Verify the `[photo:URL]` image is publicly reachable. Check file format (JPG/PNG). |
| Pairing codes not sent | Check DM policy is `"pairing"`. Verify owner can send messages to OA. |

## What's Next

- [Overview](/channels-overview) — Channel concepts and policies
- [Zalo Personal](/channel-zalo-personal) — Personal Zalo account integration
- [Telegram](/channel-telegram) — Telegram bot setup
- [Browser Pairing](/channel-browser-pairing) — Pairing flow

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
