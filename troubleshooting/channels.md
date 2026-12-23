# Channel Issues

> Per-channel troubleshooting for Telegram, Discord, Feishu, Zalo, and WhatsApp.

## Overview

Each channel has its own connection mode, permission model, and message format quirks. This page covers the most common failure patterns for each channel. For gateway-level issues (startup, WebSocket, rate limiting) see [Common Issues](/troubleshoot-common).

## General Channel Tips

- Channel errors appear in the gateway log with the channel name as context (e.g., `"feishu bot probe failed"`, `"zalo getUpdates error"`).
- All channels reconnect automatically after transient failures. A warning log does not mean the channel is permanently broken.
- Check channel status via the dashboard or `channels.status` RPC method.

---

## Telegram

Telegram uses **long polling** — no public webhook URL required.

| Problem | Cause | Solution |
|---------|-------|----------|
| `create telegram bot: ...` on startup | Invalid bot token | Verify the instance's `token` with `@BotFather` |
| `start long polling: ...` | Network issue or token revoked | Check connectivity to `api.telegram.org`; reissue token if needed |
| Bot not responding in groups | Group not paired, bot not mentioned, or privacy mode on | Approve the group's pairing code (`group_policy` defaults to `pairing`); @mention the bot (`require_mention` defaults to true); disable privacy mode via `@BotFather` → `/setprivacy` |
| Menu commands not syncing | `setMyCommands` rate limited | Retried automatically; restart gateway after a few seconds |
| Proxy not connecting | Invalid proxy URL | Use `http://user:pass@host:port` format in `proxy` config field |
| Tables look broken | Telegram HTML has no table support | Expected — GoClaw renders tables as ASCII inside `<pre>` blocks |
| Reasoning bubbles never appear | `reasoning_delivery` unset/`off`, or streaming off | Set `reasoning_delivery: "always_bubbles"` to show reasoning as bubble messages even when `dm_stream`/`group_stream` are off |

**Required credential:** `token`, set on the [channel instance](/channel-instances). Channel token environment variables do not start a channel.

---

## Discord

Discord uses a persistent **gateway WebSocket** connection.

| Problem | Cause | Solution |
|---------|-------|----------|
| `create discord session: ...` on startup | Invalid bot token | Verify the instance's `token` in Discord developer portal |
| `open discord session: ...` | Cannot reach Discord gateway | Check network; see [status.discord.com](https://status.discord.com) |
| Bot not receiving messages | Missing Gateway Intents | Enable **Message Content Intent** in Discord developer portal → Bot |
| Messages truncated | Discord 2000-char limit | GoClaw chunks automatically; check for large code blocks near the limit |
| Pairing reply not sent | DM permissions not granted | Bot must share a server with the user and have DM permissions |

**Required credential:** `token`, set on the [channel instance](/channel-instances).

**Intents checklist** (Discord developer portal → Bot → Privileged Gateway Intents):
- [x] Message Content Intent

---

## Feishu / Lark

Feishu supports two modes: **WebSocket** (default, no public URL needed) and **Webhook** (requires public HTTPS endpoint).

| Problem | Cause | Solution |
|---------|-------|----------|
| `feishu app_id and app_secret are required` | Missing credentials | Set `app_id` and `app_secret` in the instance's credentials |
| `feishu bot probe failed` (warning only) | Bot info fetch failed; channel still starts | Check app permissions in Feishu console; non-fatal |
| `feishu websocket error` (reconnects) | WS connection dropped | Reconnects automatically; persistent errors suggest firewall blocking `*.larksuite.com` |
| Webhook signature verification fails | Wrong token or encrypt key | Verify the instance's `verification_token` and `encrypt_key` match app config |
| Events not delivered in webhook mode | Feishu cannot reach your server | Ensure public HTTPS endpoint; Feishu requires SSL |
| `feishu send media failed` | File missing or unreadable, or the upload was rejected | GoClaw uploads the local file to Feishu, so no public URL is needed; check that the file exists and that the app has the `im:resource` scope |

**Required credentials** on the [channel instance](/channel-instances):

```jsonc
{
  "app_id": "cli_xxxx",
  "app_secret": "your_secret",
  // Webhook mode only:
  "encrypt_key": "your_encrypt_key",
  "verification_token": "your_token"
}
```

Set `connection_mode: "websocket"` (default) or `"webhook"` in the instance `config`.

---

## Zalo

Zalo OA Bot is **DM only** (no group chats) with a 2000-character text limit per message. GoClaw chunks longer responses automatically. Runs in polling mode.

| Problem | Cause | Solution |
|---------|-------|----------|
| `zalo token is required` | Missing OA token | Set `token` in the instance's credentials to your Zalo OA access token |
| `zalo getMe failed` | Token invalid or expired | Refresh token in Zalo Developer Console; OA tokens expire periodically |
| Bot not responding | DM policy misconfigured | Check `dm_policy` in channel config |
| `zalo getUpdates error` in logs | Polling error (excluding HTTP 408) | HTTP 408 is normal (timeout, no updates); other errors retry after 5s |
| Group messages ignored | Platform limitation | Zalo OA only supports DMs — this is by design |

**Required credential:** `token`, set on the [channel instance](/channel-instances).

---

## WhatsApp

WhatsApp connects **directly** via native multi-device protocol. No external bridge service required. Auth state is stored in the database (PostgreSQL/SQLite).

| Problem | Cause | Solution |
|---------|-------|----------|
| No QR code appears | Server can't reach WhatsApp | Check network connectivity (ports 443, 5222) |
| QR scanned but no auth | Auth state corrupted | Use "Re-authenticate" in UI or restart channel |
| `whatsapp: bridge_url is no longer supported` | Old config still present | Remove `bridge_url` from config/credentials — no longer needed |
| `whatsapp not connected` on send | Not yet authenticated | Scan QR code via UI wizard first |
| `logged out` in logs | WhatsApp revoked session | Use "Re-authenticate" button to scan new QR |
| Group messages ignored | Policy or mention gate | Check `group_policy` and `require_mention` settings |
| Media download failed | Network or file issue | Check logs; verify temp dir writable; max 20 MB per file |

Authentication is done via QR scan in the GoClaw UI (Channels > WhatsApp > Re-authenticate).

---

## Bitrix24

| Problem | Cause | Solution |
|---------|-------|----------|
| Self-hosted domain rejected | SSRF-safe validation | The portal FQDN must resolve to a public IP. Loopback/private/metadata IP ranges and `localhost` / `.local` / `.localhost` names are blocked; any port must be in the range 1–65535. Cloud `*.bitrix24.*` domains skip this check. |

---

## Human-like Delivery & Passive Memory

These features are **disabled by default**. If you expect them but see nothing, check the config.

| Problem | Cause | Solution |
|---------|-------|----------|
| Quick-ack / progress replies not appearing | `gateway.chat_behavior` disabled (default) | Enable `chat_behavior` (and its `quick_ack` / `intermediate_replies` sub-blocks); verify the sidecar `provider`/`model` resolve. See [Human-like Delivery](/channels-overview#human-like-delivery). |
| Behavior differs per channel | Override resolution | Order is **Channel > Agent > Workspace** — a channel-level `chat_behavior` wins over the agent and workspace base. |
| Passive channel memory not extracting | `passive_memory.enabled` off, not a group, or `min_messages` not met | Enable `passive_memory`; note it is group-only in v1. See [Memory System › Passive Channel Memory Extraction](/memory-system#passive-channel-memory-extraction). |

---

## Channel Health States

GoClaw v3 tracks each channel's runtime state. The dashboard and `channels.status` RPC reflect these states:

| State | Meaning |
|-------|---------|
| `registered` | Channel configured but not yet started |
| `starting` | Channel startup in progress |
| `healthy` | Connected and receiving messages |
| `degraded` | Connected but experiencing errors |
| `failed` | Channel stopped due to unrecoverable error |
| `stopped` | Channel was shut down cleanly |

When a channel enters `failed`, the dashboard shows a remediation hint (e.g., "Review channel credentials" or "Check upstream reachability"). `failed` with `failure_kind: auth` requires credential update — the channel will not auto-recover. `failed` with `failure_kind: network` is retryable and the channel reconnects automatically.

## What's Next

- [Provider-specific issues](/troubleshoot-providers)
- [Database issues](/troubleshoot-database)
- [Common Issues](/troubleshoot-common)

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
