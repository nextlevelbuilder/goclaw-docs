# WebSocket Protocol

> Protocol v3 specification for the GoClaw gateway WebSocket RPC interface.

## Overview

GoClaw exposes a WebSocket endpoint at `/ws`. All client-gateway communication uses JSON frames with three types: `req` (request), `res` (response), and `event` (server-push). The first request on any connection must be `connect` to authenticate and negotiate protocol version.

**Connection URL:** `ws://<host>:<port>/ws`

**Protocol version:** `3`

---

## Connection Limits

| Parameter | Value | Description |
|-----------|-------|-------------|
| Read limit | 512 KB | Connection auto-closed if a single message exceeds this |
| Send buffer | 256 messages | Messages dropped when the buffer is full |
| Read deadline | 60 s | Reset on each message or pong; triggers disconnect on timeout |
| Write deadline | 10 s | Per-write timeout for individual frames |
| Ping interval | 30 s | Server-initiated keepalive pings |
| Rate limit | configurable | `rate_limit_rpm` in gateway config (0 = disabled, >0 = requests per minute, burst size 5) |

### CORS & Origin Control

- **`allowed_origins`** — string array in gateway config. Empty = all origins allowed (dev mode). Supports `"*"` wildcard. Non-browser clients (empty `Origin` header) always allowed.
- **Desktop mode** — set `GOCLAW_DESKTOP=1` env var for permissive CORS (`Access-Control-Allow-Origin: *`). Adds custom headers: `X-GoClaw-Tenant-Id`, `X-GoClaw-User-Id`.

---

## Frame Types

### Request Frame (`req`)

Sent by the client to invoke an RPC method.

```json
{
  "type": "req",
  "id": "unique-client-id",
  "method": "chat.send",
  "params": { "message": "Hello", "sessionKey": "user:demo" }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Always `"req"` |
| `id` | string | Client-generated unique ID, matched in response |
| `method` | string | RPC method name |
| `params` | object | Method parameters (optional) |

### Response Frame (`res`)

Sent by the server in reply to a request.

```json
{
  "type": "res",
  "id": "unique-client-id",
  "ok": true,
  "payload": { ... }
}
```

Error response:

```json
{
  "type": "res",
  "id": "unique-client-id",
  "ok": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "invalid token",
    "retryable": false
  }
}
```

**Error shape:**

| Field | Type | Description |
|-------|------|-------------|
| `code` | string | Machine-readable error code |
| `message` | string | Human-readable description |
| `details` | any | Optional extra context |
| `retryable` | boolean | Whether retrying may succeed |
| `retryAfterMs` | integer | Suggested retry delay in milliseconds |

### Event Frame (`event`)

Server-pushed without a preceding request.

```json
{
  "type": "event",
  "event": "agent",
  "payload": {
    "type": "chunk",
    "agentId": "default",
    "runId": "5f0c2b9e-7f0d-4c55-9d5e-0a3a8a8f6c11",
    "sessionKey": "agent:default:ws:direct:demo",
    "payload": { "content": "Hello" }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Always `"event"` |
| `event` | string | Event name |
| `payload` | any | Event-specific data |
| `seq` | integer | Reserved. Not currently set, so do not use it for ordering or gap detection |
| `stateVersion` | object | Reserved. Not currently set |

---

## Connection Handshake

The first request must be `connect`. The gateway rejects any other method until authenticated.

```json
// Request
{
  "type": "req",
  "id": "init",
  "method": "connect",
  "params": {
    "token": "YOUR_GATEWAY_TOKEN",
    "user_id": "user-123"
  }
}

// Success response
{
  "type": "res",
  "id": "init",
  "ok": true,
  "payload": {
    "protocol": 3,
    "role": "admin",
    "user_id": "user-123",
    "tenant_id": "0193a5b0-7000-7000-8000-000000000001",
    "is_owner": false,
    "is_master_scope": true,
    "edition": "standard",
    "server": { "name": "goclaw", "version": "v3.11.0" }
  }
}
```

`tenant_name` and `tenant_slug` are included when the tenant can be looked up. An invalid token returns `ok: false` immediately. The client's protocol version is not checked; compare the `protocol` value in the response instead.

> Without a token, the response can be `ok: true` with `status: "pending_pairing"`, a `pairing_code`, and a `sender_id`. That connection is **not authenticated** yet: it can only call `browser.pairing.status` until an admin approves the pairing.

**`user_id` requirement:** The `user_id` parameter in `connect` is required for per-user session scoping. It is an opaque VARCHAR(255). For multi-tenant deployments, use the compound format `tenant.{tenantId}.user.{userId}` — GoClaw uses identity propagation and trusts the upstream service to supply the correct identity.

---

## RPC Methods

### Core

| Method | Params | Description |
|--------|--------|-------------|
| `connect` | `{token, user_id, sender_id?, locale?}` | Authenticate. Must be first request |
| `health` | — | Ping / health check |
| `status` | — | Gateway status |
| `agent` | `{agentId?}` | Get runtime status of a single agent (defaults to `"default"`) |
| `send` | `{channel, to, message}` | Route an outbound message to an external channel |

### Chat

> **Session ownership (v3):** All five `chat.*` methods enforce session ownership. Non-admin callers can only access sessions they own (matched by `user_id`). Attempting to access another user's session returns `UNAUTHORIZED`. Admins and gateway-owner connections bypass this check. This is implemented via the `requireSessionOwner` helper in `internal/gateway/methods/access.go`.

| Method | Params | Description |
|--------|--------|-------------|
| `chat.send` | `{message, sessionKey?, agentId?, stream?, media?}` | Send a message; output arrives via `agent` events. Set `stream: true` for incremental chunks; by default each model reply arrives as one `chunk` event |
| `chat.history` | `{sessionKey}` | Retrieve message history |
| `chat.abort` | `{sessionKey}` | Abort an in-progress run |
| `chat.inject` | `{sessionKey, message, label?}` | Inject a message without triggering a run |
| `chat.session.status` | `{sessionKey}` | Get live run state + activity phase of a session |

### Agents Management

| Method | Params | Description |
|--------|--------|-------------|
| `agents.list` | — | List all agents |
| `agent.wait` | `{agentId}` | Look up an agent. Does not wait: returns immediately, always with `status: "idle"` |
| `agents.create` | agent object | Create an agent |
| `agents.update` | `{agentId, name?, provider?, model?, model_fallback?, avatar?, status?, workspace?, frontmatter?, context_window?, max_tool_iterations?, is_default?, budget_monthly_cents?, tools_config?, subagents_config?, sandbox_config?, memory_config?, compaction_config?, context_pruning?, other_config?, emoji?, agent_description?, thinking_level?, max_tokens?, self_evolve?, skill_evolve?, skill_nudge_interval?, reasoning_config?, workspace_sharing?, chatgpt_oauth_routing?, shell_deny_groups?, kg_dedup_config?}` | Update an agent |
| `agents.delete` | `{agentId, deleteFiles?}` | Delete an agent by its key. `deleteFiles` defaults to `true`, which also removes the agent's workspace files; send `false` to keep them |
| `agents.files.list` | `{agentId}` | List context files |
| `agents.files.get` | `{agentId, name}` | Get a context file. Only the agent's known context files are accepted |
| `agents.files.set` | `{agentId, name, content, propagate?}` | Create or update a context file. `propagate: true` also pushes it to existing user instances |
| `agent.identity.get` | `{agentId}` | Get agent persona info |
| `agents.links.list` | `{agentId, direction?}` | List delegation links (`"from"`, `"to"`, `"all"`) |
| `agents.links.create` | `{sourceAgent, targetAgent, direction?, description?, maxConcurrent?, settings?}` | Create a delegation link between agents |
| `agents.links.update` | `{linkId, direction?, description?, maxConcurrent?, settings?, status?}` | Update a delegation link |
| `agents.links.delete` | `{linkId}` | Delete a delegation link |

### Sessions

| Method | Params | Description |
|--------|--------|-------------|
| `sessions.list` | `{agentId?}` | List sessions, optionally filtered by agent |
| `sessions.preview` | `{key}` | Get session messages and summary |
| `sessions.patch` | `{key, label?, model?, metadata?}` | Patch session metadata |
| `sessions.delete` | `{key}` | Delete a session |
| `sessions.reset` | `{key}` | Clear session history |
| `sessions.compact` | `{key, keepLast?}` | Truncate history to last N messages (default 4); no-op if history < 6 |
| `run.timeline.get` | `{runId?, sessionKey?, limit?, offset?}` | Fetch display-safe archived run/session timeline items |

#### `run.timeline.get`

Fetch display-safe timeline entries captured during agent runs. Pass `runId` for a single run, or `sessionKey` for the session archive panel — **at least one is required**. `limit` defaults to `200` and is capped at `500`; `offset` paginates. Viewer role can read this method; non-admin callers only receive entries whose `user_id` matches their connected user.

**Request:**

```json
{
  "type": "req",
  "id": "tl-1",
  "method": "run.timeline.get",
  "params": { "runId": "run-123", "sessionKey": "agent:demo:direct:user-1", "limit": 100, "offset": 0 }
}
```

**Response payload:**

```json
{
  "runId": "run-123",
  "sessionKey": "agent:demo:direct:user-1",
  "items": [{
    "id": "019e...",
    "run_id": "run-123",
    "session_key": "agent:demo:direct:user-1",
    "seq": 1,
    "item_type": "assistant.message",
    "status": "completed",
    "title": "assistant",
    "preview": "I will check that now.",
    "created_at": "2026-05-29T10:00:00Z"
  }],
  "limit": 100,
  "offset": 0
}
```

Timeline `item_type` values include `activity`, `assistant.message`, `tool.call`, `tool.result`, and `run.status`. Tool entries store bounded previews only; raw reasoning/thinking is not persisted.

### Config

| Method | Description |
|--------|-------------|
| `config.get` | Get current config (secrets redacted; owner only) |
| `config.apply` | Replace config entirely (owner only) |
| `config.patch` | Patch specific config fields (owner only) |
| `config.schema` | Get JSON schema for config (owner only) |
| `config.defaults` | Get compiled-in defaults + agents.defaults overlay (read-only, master scope) |
| `config.permissions.list` | `{agentId, configType?}` | List permissions for an agent |
| `config.permissions.check` | `{agentId, scope, configType, userId}` | Evaluate the effective decision (`allow` / `deny`) without mutating |
| `config.permissions.grant` | `{agentId, scope, configType, userId, permission, grantedBy?, metadata?}` | Grant a permission |
| `config.permissions.revoke` | `{agentId, scope, configType, userId}` | Revoke a permission |
| `chat_behavior.preview` | Preview resolved channel delivery behavior without sending a message (owner, master scope) |

#### `chat_behavior.preview`

This live WebSocket RPC powers the dashboard preview for channel chat behavior. It does not send a message or mutate configuration.

**Access:** the connection must be the gateway **owner** and must be in **master scope**. Otherwise the method returns `UNAUTHORIZED`.

| Param | Type | Description |
|-------|------|-------------|
| `channel` | string | Channel name used for override lookup when `config` is omitted |
| `content` | string | Sample final content used to preview message splitting |
| `isStreaming` | boolean | Whether the sample delivery is streaming |
| `hasToolCalls` | boolean | Whether the sample run contains tool calls |
| `config` | object | Optional `ChatBehaviorConfig` to resolve directly |

Resolution order:

- If `config` is supplied, GoClaw resolves it directly against built-in chat-behavior defaults; channel lookup and gateway configuration are not applied.
- If `config` is omitted and a channel manager is available, GoClaw applies the named channel's override on top of `gateway.chat_behavior` defaults.
- If no channel manager is available, GoClaw falls back to `gateway.chat_behavior` only.

The response payload always contains `resolved`, `ack`, and `split`. `resolved` is the effective behavior, `ack` describes whether and how a quick acknowledgement would be sent, and `split.parts` contains the resulting final-message parts.

> **Serialization note:** `resolved` currently uses exported Go field names such as `Enabled`, `QuickAck`, and `FinalSplit`. Its `Timeout` values are `time.Duration` integers serialized in nanoseconds. The `ack` and `split` fields use the camelCase names shown below.

**Request:**

```json
{
  "type": "req",
  "id": "behavior-preview-1",
  "method": "chat_behavior.preview",
  "params": {
    "channel": "telegram",
    "content": "First update is ready.\n\nSecond update is ready.",
    "isStreaming": false,
    "hasToolCalls": true,
    "config": {
      "enabled": true,
      "quick_ack": {
        "enabled": true,
        "mode": "fixed_template",
        "templates": ["Working."]
      },
      "final_split": {
        "enabled": true,
        "min_chars": 10,
        "max_messages": 3,
        "delay_ms": 500
      }
    }
  }
}
```

**Success response:**

```json
{
  "type": "res",
  "id": "behavior-preview-1",
  "ok": true,
  "payload": {
    "resolved": {
      "Enabled": true,
      "IntermediateReplies": {
        "Enabled": false,
        "Mode": "sidecar_generated",
        "Provider": "",
        "Model": "",
        "Timeout": 2500000000,
        "MaxTokens": 60,
        "MaxChars": 180
      },
      "QuickAck": {
        "Enabled": true,
        "Mode": "fixed_template",
        "MinDelayMs": 1000,
        "Provider": "",
        "Model": "",
        "Timeout": 2500000000,
        "MaxTokens": 40,
        "MaxChars": 120,
        "Templates": ["Working."]
      },
      "FinalSplit": {
        "Enabled": true,
        "MinChars": 10,
        "MaxMessages": 3,
        "DelayMs": 500
      }
    },
    "ack": {
      "shouldSend": true,
      "content": "Working.",
      "mode": "fixed_template",
      "source": "template"
    },
    "split": {
      "parts": ["First update is ready.", "Second update is ready."]
    }
  }
}
```

### Cron

| Method | Params | Description |
|--------|--------|-------------|
| `cron.list` | `{includeDisabled?}` | List cron jobs |
| `cron.create` | cron job object | Create a cron job |
| `cron.update` | `{jobId, patch: {...}}` | Update a cron job. Changed fields go inside `patch`; top-level fields are ignored |
| `cron.delete` | `{jobId}` | Delete a cron job |
| `cron.toggle` | `{jobId, enabled}` | Enable or disable a job |
| `cron.run` | `{jobId}` | Trigger immediate run |
| `cron.runs` | `{jobId}` | List run history |
| `cron.status` | — | Get the scheduler status (not a single job's) |

### Skills

| Method | Params | Description |
|--------|--------|-------------|
| `skills.list` | — | List skills |
| `skills.get` | `{name}` | Get skill details |
| `skills.update` | `{id, updates: {...}}` | Update skill metadata. `id` is the skill UUID; changed fields go inside `updates` |

### Hooks

Manage lifecycle hooks stored in `agent_hooks`. See [Agent Hooks](/hooks-quality-gates) for full concepts and examples.

**Required roles:** `viewer` for list/history; `operator` for test; `admin` for create/update/delete/toggle.

| Method | Params | Description |
|--------|--------|-------------|
| `hooks.list` | `{event?, scope?, agentId?, enabled?}` | List hooks visible to the caller's scope |
| `hooks.create` | hook config object | Create a hook; returns `{hookId}` |
| `hooks.update` | `{hookId, updates}` | Patch a hook's fields; re-validates merged config |
| `hooks.delete` | `{hookId}` | Delete a hook (builtin hooks return error) |
| `hooks.toggle` | `{hookId, enabled}` | Enable or disable a hook |
| `hooks.test` | `{config, sampleEvent?}` | Dry-run a hook config; no audit row written |
| `hooks.history` | — | Not available yet: always returns an empty `executions` list and a `note` |

**`hooks.list` — filter params:**

| Param | Type | Description |
|-------|------|-------------|
| `event` | string | Filter by event name (e.g. `pre_tool_use`) |
| `scope` | string | Filter by scope: `global`, `tenant`, `agent` |
| `agentId` | string (UUID) | Filter to a specific agent |
| `enabled` | boolean | Filter by enabled state |

**`hooks.list` response:**
```json
{ "hooks": [ { "id": "uuid", "event": "pre_tool_use", "handler_type": "http",
               "scope": "tenant", "enabled": true, "priority": 0, ... } ] }
```

**`hooks.create` request params** (all fields are the `HookConfig` schema):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `event` | string | yes | Lifecycle event name |
| `handler_type` | string | yes | `command`, `http`, `prompt`, or `script` |
| `scope` | string | yes | `global`, `tenant`, or `agent` |
| `name` | string | no | Human-readable label |
| `matcher` | string | no | Tool name regex. Prompt hooks need `matcher` or `if_expr`; optional for the other handlers |
| `if_expr` | string | no | CEL expression alternative to matcher |
| `timeout_ms` | int | no | Per-hook timeout ms (default 5000, max 10000) |
| `on_timeout` | string | no | `block` or `allow`. Defaults to `block` for blocking events (`user_prompt_submit`, `pre_tool_use`, `subagent_start`) and `allow` for the others |
| `priority` | int | no | Higher runs first |
| `enabled` | bool | no | Send `true` to activate the hook; when omitted, it is created disabled |
| `config` | object | yes | Handler-specific sub-config |
| `agent_ids` | array | no | UUID list for scope=agent |

**`hooks.test` — `sampleEvent` fields:**

| Field | Type | Description |
|-------|------|-------------|
| `toolName` | string | Tool name for pre/post_tool_use events |
| `toolInput` | object | Tool arguments map |
| `rawInput` | string | Raw user message (for user_prompt_submit) |

**`hooks.test` response:**
```json
{
  "result": {
    "decision": "allow",
    "reason": "...",
    "durationMs": 42,
    "stdout": "...",
    "stderr": "...",
    "statusCode": 200,
    "updatedInput": {}
  }
}
```

### Channels

| Method | Description |
|--------|-------------|
| `channels.list` | List active channels |
| `channels.status` | Get channel health |
| `channels.toggle` | Not implemented: always returns `NOT_FOUND`. Use `channels.instances.update` with `enabled` instead |
| `channels.instances.list` | List DB channel instances |
| `channels.instances.get` | Get a channel instance |
| `channels.instances.create` | Create a channel instance |
| `channels.instances.update` | Update a channel instance |
| `channels.instances.delete` | Delete a channel instance |

### Pairing

| Method | Params | Description |
|--------|--------|-------------|
| `device.pair.request` | `{senderId, channel, chatId?, accountId?}` | Request pairing code |
| `device.pair.approve` | `{code, approvedBy}` | Approve a pairing request |
| `device.pair.deny` | `{code}` | Deny a pairing request |
| `device.pair.list` | — | List pending and approved pairings |
| `device.pair.revoke` | `{channel, senderId}` | Revoke a pairing |
| `browser.pairing.status` | `{sender_id}` | Poll pairing approval status (unauthenticated, rate-limited) |

### Exec Approvals

| Method | Description |
|--------|-------------|
| `exec.approval.list` | List pending shell command approvals |
| `exec.approval.approve` | Approve a command |
| `exec.approval.deny` | Deny a command |

### Teams

| Method | Description |
|--------|-------------|
| `teams.list` | List all teams |
| `teams.create` | Create team (admin only) |
| `teams.get` | Get team with members |
| `teams.update` | Update team properties |
| `teams.delete` | Delete team |
| `teams.members.add` | Add agent to team |
| `teams.members.remove` | Remove agent from team |
| `teams.tasks.list` | List team tasks (filterable) |
| `teams.tasks.get` | Get task with comments/events |
| `teams.tasks.create` | Create task |
| `teams.tasks.assign` | Assign task to member |
| `teams.tasks.approve` | Approve completed task |
| `teams.tasks.reject` | Reject task submission |
| `teams.tasks.comment` | Add comment to task |
| `teams.tasks.comments` | List task comments |
| `teams.tasks.events` | List task event history |
| `teams.tasks.get-light` | Get task without comments/events/attachments |
| `teams.tasks.delete` | Delete task |
| `teams.tasks.delete-bulk` | `{teamId, taskIds}` | Bulk-delete terminal-status tasks |
| `teams.tasks.active-by-session` | Get active tasks for a session (used to restore state on session switch) |
| `teams.workspace.list` | List team workspace files |
| `teams.workspace.read` | Read workspace file |
| `teams.workspace.delete` | Delete workspace file |
| `teams.events.list` | List team event history (paginated) |
| `teams.known_users` | Get known user IDs in team |
| `teams.scopes` | Get channel/chat scopes for task routing |

### Usage & Quota

| Method | Description |
|--------|-------------|
| `usage.get` | Token usage stats |
| `usage.summary` | Usage summary cards |
| `quota.usage` | Quota consumption for current user |

### Logs

| Method | Params | Description |
|--------|--------|-------------|
| `logs.tail` | `{action: "start"\|"stop", level?}` | Start or stop live log streaming; log entries arrive as server-push events while active |

### Heartbeat

| Method | Params | Description |
|--------|--------|-------------|
| `heartbeat.get` | `{agentId}` | Get heartbeat config for an agent |
| `heartbeat.set` | `{agentId, enabled?, intervalSec?, prompt?, providerName?, model?, ...}` | Upsert heartbeat config (intervalSec min 300) |
| `heartbeat.toggle` | `{agentId, enabled}` | Enable or disable heartbeat |
| `heartbeat.test` | `{agentId}` | Trigger an immediate heartbeat run |
| `heartbeat.logs` | `{agentId, limit?, offset?}` | List heartbeat execution logs |
| `heartbeat.checklist.get` | `{agentId}` | Read the HEARTBEAT.md context file |
| `heartbeat.checklist.set` | `{agentId, content}` | Write/replace the HEARTBEAT.md context file |
| `heartbeat.targets` | `{agentId}` | List delivery targets for heartbeat notifications |

### API Keys

| Method | Params | Description |
|--------|--------|-------------|
| `api_keys.list` | — | List API keys (admin only) |
| `api_keys.create` | `{name, scopes, expires_in?, owner_id?, tenant_id?}` | Create an API key; returns raw key once (admin only) |
| `api_keys.revoke` | `{id}` | Revoke an API key (admin only) |

### Voices (TTS)

| Method | Params | Description |
|--------|--------|-------------|
| `voices.list` | — | List ElevenLabs voices for current tenant (cached) |
| `voices.refresh` | — | Invalidate cache and refetch voices from provider |

### Workstations

> **Standard edition only.** Methods are not registered when the gateway runs in Lite edition; calls return `INVALID_REQUEST` with an "unknown method" message. Admin role required for every method.

| Method | Params | Description |
|--------|--------|-------------|
| `workstations.list` | — | List workstations for the current tenant |
| `workstations.get` | `{id}` | Get a workstation |
| `workstations.create` | `{workstationKey, name, backendType, metadata, defaultCwd?, defaultEnv?}` | Create a workstation (`backendType` is `ssh` or `docker`) |
| `workstations.update` | `{id, updates: {...}}` | Update a workstation. Keys inside `updates` are snake_case, such as `name`, `default_cwd`, or `active` |
| `workstations.delete` | `{id}` | Delete a workstation |
| `workstations.testConnection` | `{id}` | Not implemented: always returns `NOT_IMPLEMENTED` |
| `workstations.linkAgent` | `{workstationId, agentId, isDefault?}` | Link an agent to a workstation |
| `workstations.unlinkAgent` | `{workstationId, agentId}` | Remove the link |
| `workstations.permissions.list` | `{workstationId}` | List allowlist patterns |
| `workstations.permissions.add` | `{workstationId, pattern}` | Append an allowlist pattern (created enabled) |
| `workstations.permissions.remove` | `{id}` | Remove a pattern (`id` is the permission ID) |
| `workstations.permissions.toggle` | `{id, enabled}` | Enable/disable a pattern (`id` is the permission ID) |
| `workstations.activity.list` | `{workstationId, limit?, before?, action?}` | Paginated activity audit log; `action` filter accepts `exec` or `deny` |

### Tenants

| Method | Params | Description |
|--------|--------|-------------|
| `tenants.list` | — | List all tenants (owner only) |
| `tenants.get` | `{id}` | Get a tenant by ID |
| `tenants.create` | `{name, slug}` | Create a tenant and its workspace. Set `settings` afterwards with `tenants.update` |
| `tenants.update` | `{id, name?, status?, settings?}` | Update tenant properties |
| `tenants.users.list` | `{tenant_id}` | List users in a tenant |
| `tenants.users.add` | `{tenant_id, user_id, role?}` | Add user (roles: owner/admin/operator/member/viewer) |
| `tenants.users.remove` | `{tenant_id, user_id}` | Remove user and broadcast access-revoked event |
| `tenants.mine` | — | Get current user's tenant memberships |

### Messaging

| Method | Params | Description |
|--------|--------|-------------|
| `whatsapp.qr.start` | `{instance_id}` | Start WhatsApp QR login flow for direct WhatsApp channel |
| `zalo.personal.qr.start` | `{instance_id}` | Start Zalo Personal QR login flow |
| `zalo.personal.contacts` | `{instance_id}` | Fetch Zalo friends and groups |

### Bitrix Portals

Self-service management of Bitrix24 portal connections. All methods are tenant-scoped (resolved from the connection, never from caller params). `list` and `get_install_url` are open to any authenticated tenant member; `create` and `delete` require **admin role**. Credentials are never returned in any response.

| Method | Params | Description |
|--------|--------|-------------|
| `bitrix.portals.list` | — | List portals for the current tenant (credentials masked) |
| `bitrix.portals.create` | `{name, domain, client_id, client_secret}` | Provision a portal; returns `{name, domain, install_url}` |
| `bitrix.portals.get_install_url` | `{name}` | Re-build the install URL for an existing portal → `{install_url}` |
| `bitrix.portals.delete` | `{name}` | Delete a portal → `{status: "deleted"}` |

**`bitrix.portals.create` params:**

| Param | Type | Description |
|-------|------|-------------|
| `name` | string | Portal slug — lowercase letters, digits, hyphen, underscore (2–64 chars) |
| `domain` | string | Portal host — `*.bitrix24.{com,eu,ru,…}`, `*.bitrix.info`, or a self-hosted hostname with optional port (checked against the SSRF policy) |
| `client_id` | string | Bitrix OAuth client ID |
| `client_secret` | string | Bitrix OAuth client secret |

> `create` fails with `FAILED_PRECONDITION` if the gateway has not yet observed its public URL — open the UI through the gateway's external URL first so the install URL can be built. `delete` is blocked (`FAILED_PRECONDITION`) while any channel instance still references the portal.

---

## Server-Push Events

### Agent Events (`"agent"`)

Emitted during agent runs. Check `payload.type`; the event's data is in the nested `payload.payload`:

| `payload.type` | Description |
|----------------|-------------|
| `run.started` | Agent run begins |
| `run.completed` | Run finished successfully |
| `run.failed` | Run encountered an error |
| `run.cancelled` | Run was cancelled before completion |
| `run.retrying` | Run is being retried |
| `tool.call` | Tool was invoked |
| `tool.result` | Tool returned a result |
| `block.reply` | Intermediate assistant message (progress text or a tool announcement) sent during the run |
| `activity` | Agent activity update |

### Chat Events (`"chat"`)

Chat output does not use an event name of its own. These types also arrive as `agent` events, with the text in `payload.payload.content`:

| `payload.type` | Description |
|----------------|-------------|
| `chunk` | Answer text: incremental with `stream: true`, otherwise one event per model reply (a run that uses tools can send several) |
| `thinking` | Extended thinking / reasoning output |

### System & Other Events

| Event | Description |
|-------|-------------|
| `shutdown` | Gateway shutting down |
| `cron` | Cron job status change |
| `device.pair.requested` | New pairing request from channel user |
| `device.pair.resolved` | Pairing approved or denied |
| `agent.summoning` | Predefined agent persona generation in progress |
| `session.updated` | Chat session metadata updated |
| `trace.updated` | Agent trace updated |
| `heartbeat` | Heartbeat execution event |
| `workspace.file.changed` | Team workspace file changed |
| `agent_link.created` | Delegation link created |
| `agent_link.updated` | Delegation link updated |
| `agent_link.deleted` | Delegation link deleted |
| `tenant.access.revoked` | Tenant access revoked for a user |
| `whatsapp.qr.code` | WhatsApp QR code generated |
| `whatsapp.qr.done` | WhatsApp QR login completed |
| `zalo.personal.qr.code` | Zalo QR code generated |
| `zalo.personal.qr.done` | Zalo QR login completed |

### Skill Events

| Event | Description |
|-------|-------------|
| `skill.deps.checked` | Skill dependencies check started |
| `skill.deps.complete` | All skill dependencies resolved |
| `skill.deps.installing` | Skill dependency installation started |
| `skill.deps.installed` | Skill dependency installation completed |
| `skill.dep.item.installing` | Individual dependency item installing |
| `skill.dep.item.installed` | Individual dependency item installed |

### Team Events

| Event | Description |
|-------|-------------|
| `team.created` | Team created |
| `team.updated` | Team updated |
| `team.deleted` | Team deleted |
| `team.member.added` | Member added to team |
| `team.member.removed` | Member removed from team |
| `team.leader.processing` | Team leader processing request |
| `team.task.created` | Task created |
| `team.task.completed` | Task completed |
| `team.task.claimed` | Task claimed |
| `team.task.cancelled` | Task cancelled |
| `team.task.failed` | Task failed |
| `team.task.reviewed` | Task reviewed |
| `team.task.approved` | Task approved |
| `team.task.rejected` | Task rejected |
| `team.task.progress` | Task progress update |
| `team.task.commented` | Comment added to task |
| `team.task.assigned` | Task assigned to member |
| `team.task.dispatched` | Task dispatched |
| `team.task.updated` | Task updated |
| `team.task.deleted` | Task deleted |
| `team.task.stale` | Task marked stale |
| `team.task.attachment_added` | Attachment added to task |

---

## Example Session

```javascript
const ws = new WebSocket("ws://localhost:18790/ws");

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: "req", id: "1", method: "connect",
    params: { token: "YOUR_TOKEN", user_id: "user-123" }
  }));
};

ws.onmessage = (e) => {
  const frame = JSON.parse(e.data);

  // After connect succeeds, send a chat message
  if (frame.type === "res" && frame.id === "1" && frame.ok) {
    ws.send(JSON.stringify({
      type: "req", id: "2", method: "chat.send",
      params: { message: "Hello!", sessionKey: "agent:default:ws:direct:demo", stream: true }
    }));
  }

  // Stream response tokens
  if (frame.type === "event" && frame.event === "agent") {
    if (frame.payload?.type === "chunk") {
      process.stdout.write(frame.payload.payload?.content ?? "");
    }
  }
};
```

---

## What's Next

- [REST API](/rest-api) — HTTP endpoints for agent CRUD, skill uploads, traces
- [CLI Commands](/cli-commands) — pairing and session management from the terminal
- [Glossary](/glossary) — Session, Lane, Compaction, and other key terms

<!-- goclaw-source: cc510d92 | updated: 2026-08-09 -->
