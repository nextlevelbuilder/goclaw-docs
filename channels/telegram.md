# Telegram Channel

Telegram bot integration via long polling (Bot API). Supports DMs, groups, forum topics, speech-to-text, and streaming responses.

## Setup

**Create a Telegram Bot:**
1. Message @BotFather on Telegram
2. `/newbot` → choose name and username
3. Copy the token (format: `123456:ABCDEFGHIJKLMNOPQRSTUVWxyz...`)

> **Important — Group Privacy Mode:** By default, Telegram bots run in **privacy mode** and can only see commands (`/`) and @mentions in groups. To let the bot read all group messages (required for history buffer, `require_mention: false`, and group context), message **@BotFather** → `/setprivacy` → select your bot → **Disable**. Without this, the bot will silently ignore most group messages.

**Enable Telegram:**

Create a channel instance in the dashboard (**Channels → Add Channel**), with `goclaw channels add`, or with `POST /v1/channels/instances` (see [Channel Instances](/channel-instances)):

```json
{
  "name": "my-telegram-bot",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "enabled": true,
  "credentials": { "token": "YOUR_BOT_TOKEN" },
  "config": {
    "dm_policy": "pairing",
    "group_policy": "pairing",
    "allow_from": ["123456789", "987654321"]
  }
}
```

Channel blocks in `config.json` and channel token environment variables do not start a channel.

## Configuration

`token` goes in the instance's `credentials`; the other keys go in its `config`. `enabled` is a field on the instance itself:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | true | Enable/disable channel |
| `token` | string | required | Bot API token from BotFather |
| `proxy` | string | -- | HTTP proxy (e.g., `http://proxy:8080`) |
| `allow_from` | list | -- | Numeric user ID allowlist (usernames do not match) |
| `dm_policy` | string | `"pairing"` | `pairing`, `allowlist`, `open`, `disabled` |
| `group_policy` | string | `"pairing"` | `pairing`, `open`, `allowlist`, `disabled` |
| `require_mention` | bool | true | Require @bot mention in groups |
| `mention_mode` | string | `"strict"` | `strict` = only respond when @mentioned; `yield` = respond unless another bot is @mentioned (multi-bot groups) |
| `history_limit` | int | 200 | Pending messages per group (0 = default, negative = disabled). The dashboard form pre-fills 50. |
| `dm_stream` | bool | false | Enable streaming for DMs (sends a message at the first chunk, then edits it) |
| `group_stream` | bool | false | Enable streaming for groups (new message) |
| `draft_transport` | bool | false | Use `sendMessageDraft` for DM streaming (stealth preview, no per-edit notifications) |
| `reasoning_delivery` | string | -- | How reasoning is surfaced: `off`, `streaming_only`, `always_bubbles`. See [Reasoning Delivery](#reasoning-delivery). |
| `reasoning_stream` | bool | true | **Legacy.** Show reasoning tokens as a separate message before the answer. Used only when `reasoning_delivery` is unset. |
| `block_reply` | bool | -- | Override gateway `block_reply` setting for this channel (nil = inherit) |
| `chat_behavior` | object | -- | Override gateway [human-like delivery](/channels-overview#human-like-delivery) for this channel (nil = inherit) |
| `reaction_level` | string | `"off"` | `off`, `minimal` (done/error only), `full` (all statuses). See [Reactions](#reactions). |
| `media_max_mb` | int | 20 | Max size of inbound files in MB (default 200 with a custom `api_server`) |
| `link_preview` | bool | true | Show URL previews |
| `force_ipv4` | bool | false | Force IPv4 for all Telegram API connections |
| `api_server` | string | -- | Custom Telegram Bot API server URL (e.g. `http://localhost:8081`) |

**Media download size**: The `media_max_mb` field limits files that GoClaw downloads from users (default 20 MB). When a file exceeds the limit, the bot replies that the file is too large and skips it. Files the agent sends have a separate limit — see [Media Handling](#media-handling).

## Group Configuration

Override per-group (and per-topic) settings using the `groups` object.

```json
{
  "groups": {
    "-100123456789": {
      "group_policy": "allowlist",
      "allow_from": ["123456789", "987654321"],
      "require_mention": false,
      "topics": {
        "42": {
          "require_mention": true,
          "tools": ["web_search", "read_file"],
          "system_prompt": "You are a research assistant."
        }
      }
    },
    "*": {
      "system_prompt": "Global system prompt for all groups."
    }
  }
}
```

Group config keys:

- `group_policy` — Override group-level policy
- `allow_from` — Override allowlist
- `require_mention` — Override mention requirement
- `mention_mode` — Override mention mode (`strict` or `yield`)
- `skills` — Whitelist skills (nil=all, []=none)
- `tools` — Whitelist tools (supports `group:xxx` syntax)
- `system_prompt` — Extra system prompt for this group
- `topics` — Per-topic overrides (key: topic/thread ID)

## Features

### Mention Gating

In groups, bot responds only to messages that mention it (default `require_mention: true`). When not mentioned, messages are stored in a pending history buffer (default 200 messages) and included as context when the bot is mentioned. Replying to a bot message counts as mentioning it.

#### Mention Modes

| Mode | Behavior | Use case |
|------|----------|----------|
| `strict` (default) | Only respond when @mentioned or replied to | Single-bot groups |
| `yield` | Respond to all messages UNLESS another bot/user is @mentioned | Multi-bot shared groups |

**Yield mode** enables multiple bots to coexist in one group without conflicts:
- Bot responds to all messages where no specific @mention targets another bot
- If a user @mentions a different bot, this bot stays silent (yields)
- Messages from other bots are automatically skipped to prevent infinite cross-bot loops
- Cross-bot @commands still work (e.g., `@my_bot help` sent by another bot)

```json
{
  "mention_mode": "yield",
  "require_mention": false
}
```

```mermaid
flowchart TD
    MSG["User posts in group"] --> MODE{"mention_mode?"}
    MODE -->|strict| MENTION{"Bot @mentioned<br/>or reply?"}
    MODE -->|yield| OTHER{"Another bot/user<br/>@mentioned?"}
    OTHER -->|Yes| YIELD["Yield — stay silent"]
    OTHER -->|No| PROCESS
    MENTION -->|No| BUFFER["Add to pending history<br/>(max 200 messages)"]
    MENTION -->|Yes| PROCESS["Process now<br/>Include history as context"]
    BUFFER --> NEXT["Next mention:<br/>history included"]
```

### Bot Self-Identity in System Prompt

On startup, GoClaw resolves the bot's Telegram username and display name, then injects a short self-identity snippet into the agent system prompt:

```
You are @mybot (My Bot) on this Telegram channel.
```

This tells the agent its own handle so it can correctly interpret @mentions in group conversations — particularly useful in multi-bot groups where other bots' mentions are preserved in the message content after mention stripping.

### Own @Mention Stripping

Before passing message content to the agent, GoClaw strips the bot's own `@username` from the text. This means the agent receives clean input without its own handle. For example, a user message `"@mybot what's the weather?"` is delivered to the agent as `"what's the weather?"`.

Other bots' @mentions are intentionally preserved so the agent can detect cross-bot interactions.

### Group Message Annotation

In group chats, each message is prefixed with a `[From:]` annotation so the agent knows who is speaking:

```
[From: @username (Display Name)]
Message content here
```

The label format depends on available user data:
- Username + display name: `@username (Display Name)`
- Username only: `@username`
- Display name only: `Display Name`

This annotation is also added to DM messages for consistent sender identification.

### Group Concurrency

Group sessions support up to **3 concurrent agent runs**. When this limit is reached, additional messages are queued. This applies to all group and forum topic contexts.

### Forum Topics

Configure bot behavior per forum topic:

| Aspect | Key | Example |
|--------|-----|---------|
| Topic ID | Chat ID + topic ID | `-12345:topic:99` |
| Config lookup | Layered merge | Global → Wildcard → Group → Topic |
| Tool restrict | `tools: ["web_search"]` | Only web search in topic |
| Extra prompt | `system_prompt` | Topic-specific instructions |

### Message Formatting

Markdown output is converted to Telegram HTML with proper escaping:

```
LLM output (Markdown)
  → Extract tables/code → Convert Markdown to HTML
  → Restore placeholders → Chunk at 4,000 chars
  → Send as HTML (fallback: plain text)
```

Tables render as ASCII in `<pre>` tags. CJK characters counted as 2-column width.

### Speech-to-Text (STT)

Voice and audio messages are transcribed when an STT provider is available. Either set an ElevenLabs API key (`tts.elevenlabs.api_key` or `GOCLAW_TTS_ELEVENLABS_API_KEY`), or point GoClaw at an STT proxy in `config.json`:

```json
{
  "channels": {
    "telegram": {
      "stt_proxy_url": "https://stt.example.com",
      "stt_api_key": "sk-..."
    }
  }
}
```

The proxy keys are legacy settings read only from `config.json` at startup. They have no effect in a channel instance's `config`.

When a user sends a voice message:
1. File is downloaded from Telegram
2. Sent to the STT provider (10-second limit)
3. Transcript added to the message as a `<media:voice>` or `<media:audio>` tag followed by `<transcript>text</transcript>`
4. Routed to the agent bound to the channel instance

Transcription runs through GoClaw's unified STT chain, which tries providers in order — `elevenlabs`, then `proxy`. (These are the current provider names; older releases called them `elevenlabs_scribe` and `proxy_stt`.) Telegram preserves the original voice MIME type when forwarding audio to the chain, and the legacy STT-proxy bridge override is keyed by the platform type `telegram`.

### Streaming

Enable live response updates:

- **DMs** (`dm_stream`): Sends a message at the first chunk, then edits it as more chunks arrive. Uses `sendMessage+editMessageText` by default; set `draft_transport: true` to use `sendMessageDraft` (stealth preview, no per-edit notifications, but may cause "reply to deleted message" artifacts on some clients).
- **Groups** (`group_stream`): Sends a new message at the first chunk, then edits it as more chunks arrive

Disabled by default.

### Reasoning Delivery

When the model emits reasoning ("thinking") tokens, `reasoning_delivery` controls how — or whether — that reasoning shows up in the chat:

| `reasoning_delivery` | Behavior |
|----------------------|----------|
| `streaming_only` | Reasoning appears only in the live streaming lane (the legacy behavior). |
| `always_bubbles` | Forces provider streaming internally and sends reasoning as bounded normal "bubble" messages — even when `dm_stream` / `group_stream` are off. The final answer is still delivered non-streaming. |
| `off` | Reasoning is suppressed in the channel. Traces and usage accounting are unaffected. |

**Backward compatibility.** When `reasoning_delivery` is unset, the legacy `reasoning_stream` boolean is honored: `reasoning_stream: false` resolves to `off`, otherwise to `streaming_only`. An explicit `reasoning_delivery` value always wins over the legacy boolean.

Reasoning bubbles are delivery-only — they are not added to assistant/session history. Telegram is currently the only channel that implements this control (`ReasoningDeliveryChannel`).

### Media Handling

**Albums / multi-attachment coalescing.** When a user sends an album (several photos or files grouped on the client), Telegram delivers it as N separate updates that share one `MediaGroupID`. GoClaw buffers album members at the channel layer (500 ms silence window) and synthesizes them into **one** inbound message, so the agent replies once instead of once per attachment. The buffer key is `(chatID, MediaGroupID)`; the sender is pinned on the first member, and a member arriving with a mismatched sender is dropped as a defensive measure.

**Outbound album batching.** When the agent sends several files at once — via the `send_file` tool's `attachments: [{path, caption?}, ...]` form — Telegram groups compatible outbound media into `sendMediaGroup` album chunks of **2–10** items. Photos and videos can share a chunk; documents group only with documents and audio only with audio. Voice-mode audio, singleton chunks, oversized images that fall back to being sent as documents, and otherwise-incompatible runs degrade gracefully to ordered single-send. File order, MIME type, filename, and captions are preserved.

**Outbound upload limit.** Outbound media is validated against the upload ceiling before sending — files over the limit are rejected with a clear "outbound media too large" error rather than failing mid-upload. The ceiling is 50 MB on the official Bot API and 200 MB when a local Bot API server (`api_server`) is configured (or higher if `media_max_mb` is raised above that).

**Archive path preservation.** Inbound files keep their original extension when persisted (e.g. a `codex.zip` upload stays `.zip` rather than being rewritten to a generic name), so skills and document tools can detect and extract archives correctly downstream.

### Reactions

Show emoji status on user messages. Set `reaction_level`:

- `off` — No reactions (default)
- `minimal` — Only terminal states (done/error)
- `full` — All status transitions with debouncing and stall detection

**Status → Emoji mapping** (use `/reactions` in chat to see this legend):

| Status | Emoji | Description |
|--------|-------|-------------|
| queued | 👀 | Waiting to process |
| thinking | 🤔 | Processing your request |
| tool | ✍ | Executing a tool |
| coding | 👨‍💻 | Running code |
| web | ⚡ | Browsing / API call |
| done | 👍 | Completed |
| error | 💔 | Something went wrong |
| stallSoft | 🥱 | No activity for 10s |
| stallHard | 😨 | No activity for 30s |

Each status has fallback emoji variants in case the primary emoji is restricted by the chat's allowed reactions. Intermediate states (thinking, tool, etc.) are debounced at 700ms to avoid reaction spam.

> **No placeholder tool-status text.** Deterministic tool-status updates are surfaced through reactions only — they no longer emit a separate "tool" text message in the channel. Platform reactions and explicit reasoning delivery remain independent behaviors.

### Bot Commands

Commands processed before message enrichment:

| Command | Behavior | Restricted |
|---------|----------|-----------|
| `/help` | Show command list | -- |
| `/start` | Passthrough to agent | -- |
| `/stop` | Cancel current run | -- |
| `/stopall` | Cancel all runs | -- |
| `/reset` | Clear session history | Writers only |
| `/status` | Bot status + username | -- |
| `/tasks` | Team task list | -- |
| `/task_detail <id>` | View task | -- |
| `/subagents` | List all active subagent tasks with status | -- |
| `/subagent <id>` | Show detailed view of a subagent task (DB-backed) | -- |
| `/reactions` | Show reaction emoji legend (status → emoji mapping) | -- |
| `/addwriter` | Add group file writer | Writers only |
| `/removewriter` | Remove group file writer | Writers only |
| `/writers` | List group writers | -- |

Writers are group members allowed to run sensitive commands (`/reset`, file writes). Manage via `/addwriter` and `/removewriter` (reply to target user).

## Networking Isolation

Each Telegram instance maintains an isolated HTTP transport — no shared connection pools between bots. This prevents cross-bot contention and enables per-account network routing.

| Option | Default | Description |
|--------|---------|-------------|
| `force_ipv4` | false | Force IPv4 for all connections. Useful for sticky routing or when IPv6 is broken/blocked. |
| `proxy` | -- | HTTP proxy URL for this specific bot instance (e.g. `http://proxy:8080`). |
| `api_server` | -- | Custom Telegram Bot API server. Useful with local Bot API server or private deployments. |

**Sticky IPv4 fallback**: When `force_ipv4: true`, the dialer is locked to `tcp4` at startup, ensuring consistent source IP across all requests to Telegram. This helps with rate limit management in environments with unstable IPv6.

```json
{
  "force_ipv4": true,
  "proxy": "http://proxy.example.com:8080",
  "api_server": "http://localhost:8081"
}
```

## Group-to-Supergroup Migration

When a Telegram group is upgraded to a supergroup, the chat ID changes. GoClaw handles this automatically:

- **Inbound detection** — When a `MigrateToChatID` message arrives, GoClaw updates all DB references (paired_devices, sessions, channel_contacts) atomically and invalidates in-memory caches
- **Send-path retry** — If a send fails because the group was migrated, GoClaw detects the new chat ID from the Telegram API error, updates DB, and retries the send automatically
- **Idempotent** — Safe to trigger multiple times; duplicate migrations are no-ops

No configuration needed. Check logs for `telegram: migrating group chat` entries if troubleshooting.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Bot not responding in groups | Ensure privacy mode is disabled via @BotFather (`/setprivacy` → Disable). Then check `require_mention=true` (default) — mention bot or reply to its message. For multi-bot groups, try `mention_mode: "yield"`. |
| Media downloads fail | Verify bot has `Can read all group messages` in @BotFather (`/setprivacy` → Disable). Check `media_max_mb` limit. |
| STT transcription missing | Verify the ElevenLabs key or the STT proxy URL and API key. Check logs for timeout (10 seconds). |
| Streaming not working | Enable `dm_stream` or `group_stream`. Ensure provider supports streaming. |
| Topic routing fails | Check topic ID in config keys (integer thread ID). Generic topic (ID=1) stripped in Telegram API. |

## What's Next

- [Overview](/channels-overview) — Channel concepts, policies, and [inbound debounce](/channels-overview#inbound-debounce)
- [Discord](/channel-discord) — Discord bot setup
- [Browser Pairing](/channel-browser-pairing) — Pairing flow
- [Sessions & History](../core-concepts/sessions-and-history.md) — Conversation history

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
