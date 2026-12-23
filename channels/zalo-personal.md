# Zalo Personal Channel

Unofficial personal Zalo account integration using reverse-engineered protocol (zcago). Supports DMs and groups with restrictive access control.

## Warning: Use at Your Own Risk

Zalo Personal uses an **unofficial, reverse-engineered protocol**. Your account may be locked, banned, or restricted by Zalo at any time. This is NOT recommended for production bots. Use [Zalo OA](/channel-zalo-oa) for official integrations.

A security warning is logged on startup: `security.unofficial_api`.

## Setup

**Prerequisites:**
- Personal Zalo account
- The Zalo app on your phone, to scan the login QR code

**Enable Zalo Personal:**

1. In the dashboard, go to **Channels → Add Channel** and choose Zalo Personal
2. Choose an agent and create the instance
3. Scan the QR code with the Zalo app

GoClaw saves the login session as the instance's credentials (`imei`, `cookie`, `userAgent`, and an optional `language`) and starts the channel. You never enter your phone number or password.

Example instance `config`:

```json
{
  "dm_policy": "allowlist",
  "group_policy": "allowlist",
  "allow_from": ["friend_zalo_id", "group_chat_id"]
}
```

A `channels.zalo_personal` block in `config.json` does not start a channel.

## Configuration

These keys go in the channel instance's `config`. `enabled` is a field on the instance itself:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | true | Enable/disable channel |
| `allow_from` | list | -- | User/group ID allowlist |
| `dm_policy` | string | `"allowlist"` | `pairing`, `allowlist`, `open`, `disabled` (restrictive default) |
| `group_policy` | string | `"allowlist"` | `open`, `allowlist`, `disabled` (restrictive default) |
| `require_mention` | bool | true | Require bot mention in groups |
| `block_reply` | bool | -- | Override gateway block_reply (nil=inherit) |
| `chat_behavior` | object | -- | Override gateway [human-like delivery](/channels-overview#human-like-delivery) for this channel (nil = inherit) |

## Features

### Comparison with Zalo OA

| Aspect | Zalo OA | Zalo Personal |
|--------|---------|---------------|
| Protocol | Official Bot API | Reverse-engineered (zcago) |
| Account type | Official Account | Personal account |
| DM support | Yes | Yes |
| Group support | No | Yes |
| Default DM policy | `pairing` | `allowlist` (restrictive) |
| Default group policy | N/A | `allowlist` (restrictive) |
| Auth method | API key | QR code login |
| Risk level | None | High (account may be banned) |
| Recommended for | Official bots | Development/testing only |

### DM & Group Support

Unlike Zalo OA, Personal supports both DMs and groups:

- DMs: Direct conversations with individual users
- Groups: Group chats (Zalo chat groups)
- Default policies are **restrictive**: `allowlist` for both DM and group

Explicitly allow users/groups via `allow_from`:

```json
{
  "allow_from": [
    "user_zalo_id_1",
    "user_zalo_id_2",
    "group_chat_id_3"
  ]
}
```

### Authentication

Log in by scanning a QR code with the Zalo app. GoClaw stores the resulting session and reuses it on restart.

**QR re-authentication**: When re-authenticating via QR scan (e.g., after session expiry), GoClaw safely cancels the previous session before starting a new QR flow. This race-safe cancel prevents duplicate sessions from running simultaneously and avoids conflicting login attempts.

### Media Handling

Media sending includes post-write verification — files are confirmed written to disk before being sent to the Zalo API.

### Resilience

On connection failure:
- Max 10 restart attempts
- Exponential backoff: 2s → 60s max
- Special handling for error code 3000: 60s initial delay (duplicate session — the account is connected elsewhere)
- Typing controller per thread (local key)

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Account locked" | Your account was restricted by Zalo. This happens frequently with bot integrations. Use Zalo OA instead. |
| "Invalid credentials" | The saved session has expired or was revoked. Log in again with the QR code from the dashboard. |
| No messages received | Check `allow_from` includes the sender. Verify DM/group policy is not `disabled`. |
| Bot keeps disconnecting | Check logs for code 3000 (duplicate session). Close other sessions that use the same account, such as Zalo Web or another GoClaw instance. |
| "Unofficial API" warning | This is expected. Acknowledge the risk and use only for development/testing. |

## What's Next

- [Overview](/channels-overview) — Channel concepts and policies
- [Zalo OA](/channel-zalo-oa) — Official Zalo integration (recommended)
- [Telegram](/channel-telegram) — Telegram bot setup
- [Browser Pairing](/channel-browser-pairing) — Pairing flow

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
