# REST API

> All `/v1` HTTP endpoints for agent management, providers, skills, traces, and more.

## Overview

> **Looking for a complete index?** See [API Endpoint Catalog](api-endpoints-catalog.md) for an auto-generated list of all REST endpoints.

GoClaw's HTTP API is served on the same port as the WebSocket gateway. Except for a few public endpoints (`/health`, `/v1/edition`, `/v1/openapi.json`, `/docs`) and webhook receivers, requests need a `Bearer` token in the `Authorization` header: the gateway token (`GOCLAW_GATEWAY_TOKEN`) or an [API key](/api-keys-rbac).

Interactive documentation: `/docs` (Swagger UI) · raw spec: `/v1/openapi.json`

**Base URL:** `http://<host>:<port>`

**Auth header:**
```
Authorization: Bearer YOUR_GATEWAY_TOKEN
```

**User identity header** (optional, for per-user scoping):
```
X-GoClaw-User-Id: user123
```

Some endpoints below require a **system owner**. To call them, use the gateway token and send a user ID listed in `gateway.owner_ids` in the `X-GoClaw-User-Id` header. See [API Keys & RBAC](/api-keys-rbac#overview).

### Common Headers

| Header | Purpose |
|--------|---------|
| `Authorization` | Bearer token |
| `X-GoClaw-User-Id` | External user ID for multi-tenant context |
| `X-GoClaw-Agent-Id` | Agent identifier for scoped operations |
| `X-GoClaw-Tenant-Id` | Tenant scope — UUID or slug |
| `Accept-Language` | Locale (`en`, `vi`, `zh`) for i18n error messages |

**Input validation:** All string inputs are sanitized — SQL special characters are escaped in ILIKE queries, request bodies are limited to 1 MB, and agent/provider/tool names are validated against allowlist patterns (`[a-zA-Z0-9_-]`).

---

## Chat Completions

OpenAI-compatible chat API for programmatic access to agents. Only the last `user` message in `messages` is passed to the agent; system messages and earlier turns in the request are ignored. Conversation history comes from the agent's session instead.

### `POST /v1/chat/completions`

```bash
curl -X POST http://localhost:18790/v1/chat/completions \
  -H "Authorization: Bearer TOKEN" \
  -H "X-GoClaw-User-Id: user123" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "goclaw:agent-id-or-key",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": false
  }'
```

**Response** (non-streaming):

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "choices": [{
    "index": 0,
    "message": {"role": "assistant", "content": "..."},
    "finish_reason": "stop"
  }],
  "usage": {"prompt_tokens": 10, "completion_tokens": 20, "total_tokens": 30}
}
```

Set `"stream": true` for SSE chunks terminated by `data: [DONE]`. The full answer is sent as one content chunk after the run finishes, not token by token.

`X-GoClaw-User-Id` also controls Chat Completions session identity. Requests resolved to the same user ID and agent reuse a stable session, preserving conversation context across calls. If no user identity is resolved (no header and no API-key owner binding), the request is rejected with `400`.

---

## OpenResponses Protocol

### `POST /v1/responses`

Alternative response-based protocol. Accepts the same auth and returns structured response objects. It is not a drop-in replacement for the OpenAI Responses API:

- The body takes `model`, `messages` (required; there is no `input` field), and `stream`. Only the last `user` message is passed to the agent.
- With `"stream": true`, it emits GoClaw's own SSE events: `response.started`, one `response.delta` with the full answer, then `response.done`.
- Every call starts a new session.

---

## Sessions

Read-only session discovery and branching over HTTP, for automation that cannot hold a WebSocket connection. Non-admin callers only see their own sessions (matched by `X-GoClaw-User-Id`); admins and gateway-owner tokens see all sessions.

> Full session lifecycle (preview, patch, delete, reset, compact) is available via [WebSocket RPC](/websocket-protocol#sessions). These HTTP routes cover discovery, branching, and incremental history reads.

### `GET /v1/sessions`

List sessions with pagination.

```bash
curl "http://localhost:18790/v1/sessions?agent_id=AGENT_UUID&limit=20&offset=0" \
  -H "Authorization: Bearer TOKEN" \
  -H "X-GoClaw-User-Id: user123"
```

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `agent_id` | string | Filter by agent (alias: `agentId`) |
| `channel` | string | Filter by channel |
| `limit` | integer | Page size (default 20) |
| `offset` | integer | Page offset (default 0) |

**Response:** `{ "sessions": [...], "total": N, "limit": 20, "offset": 0 }`

### `POST /v1/chat/sessions/{key}/branch`

Branch a new session from an existing one, copying messages up to a given index. The `{key}` path segment is the **source** session key; the branch reuses the same agent key.

```bash
curl -X POST http://localhost:18790/v1/chat/sessions/{key}/branch \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "up_to_index": 8,
    "new_session_key": "",
    "label": "what-if branch",
    "metadata": {}
  }'
```

| Field | Type | Description |
|-------|------|-------------|
| `up_to_index` | integer | Required. Copy messages `[0, up_to_index)` into the branch |
| `new_session_key` | string | Optional. Must use the same agent key as the source. Auto-generated when omitted |
| `label` | string | Optional human-readable branch label |
| `metadata` | object | Optional string key-value metadata |

**Response** (`201 Created`):

```json
{
  "ok": true,
  "source_key": "agent:researcher:direct:...",
  "session_key": "agent:researcher:branch:direct:...",
  "copied_messages": 8,
  "total_messages": 20,
  "label": "what-if branch"
}
```

Returns `409` if the target key already exists, `400` if `up_to_index` is out of range.

### `GET /v1/chat/sessions/{key}/history/follow`

Cursor-based incremental history read — poll for new messages without re-fetching the whole transcript. File and media references in returned messages are signed.

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `cursor` | integer | Index to start reading from (default 0) |
| `limit` | integer | Max messages to return (default 50, max 200) |

**Response:**

```json
{
  "session_key": "agent:researcher:direct:...",
  "cursor": 0,
  "next_cursor": 50,
  "total": 120,
  "messages": [ ... ],
  "reset": false,
  "updated": "2026-06-07T08:00:00Z"
}
```

Pass `next_cursor` as the next `cursor` to continue. `reset: true` (with an empty `messages` array) signals the cursor ran past the current history length — restart from `0`.

---

## Agents

CRUD operations for agent management. Requires `X-GoClaw-User-Id` header for multi-tenant context.

### `GET /v1/agents`

List all agents.

```bash
curl http://localhost:18790/v1/agents \
  -H "Authorization: Bearer TOKEN"
```

### `POST /v1/agents`

Create a new agent.

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "researcher",
    "display_name": "Research Assistant",
    "agent_type": "predefined",
    "provider": "anthropic",
    "model": "claude-sonnet-4-5-20250929",
    "context_window": 200000,
    "max_tool_iterations": 20,
    "workspace": "~/.goclaw/workspace-researcher"
  }'
```

New agents are always `predefined`: sending `"agent_type": "open"` also creates a `predefined` agent.

### `GET /v1/agents/{id}`

Get a single agent by ID.

### `PUT /v1/agents/{id}`

Update an agent. Send only the fields to change.

### `DELETE /v1/agents/{id}`

Delete an agent.

### `POST /v1/agents/{id}/regenerate`

Regenerate agent context files with an LLM. The body must contain `prompt`, which describes the change you want:

```json
{ "prompt": "Make the tone more formal" }
```

Returns `202 Accepted` with `{"ok": "true", "status": "summoning"}` while the work runs in the background. A missing `prompt` returns `400`.

### `POST /v1/agents/{id}/resummon`

Re-trigger LLM-based summoning for predefined agents.

### `POST /v1/agents/{id}/cancel-summon`

Force-abort a stuck summoning process. Transitions a `summoning` agent to `summon_failed` so it can be reconfigured or re-triggered. Returns `409` if the agent is not currently in `summoning` state.

### `POST /v1/agents/sync-workspace`

Update every agent in the current tenant to use a new workspace root. Requires **admin role**.

```json
{ "workspace": "~/goclaw-workspaces" }
```

`workspace` is required and must not contain `..`. GoClaw expands `~`, then sets each agent workspace to `{expanded workspace}/{agent_key}`. Agents already using that path are skipped; individual update failures are also skipped and not counted.

**Response** (`200 OK`):

```json
{ "ok": true, "updated": 4 }
```

Invalid JSON, an empty `workspace`, or a path containing `..` returns `400`.

### Agent Shares

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{id}/shares` | List shares for an agent |
| `POST` | `/v1/agents/{id}/shares` | Share agent with a user |
| `DELETE` | `/v1/agents/{id}/shares/{userID}` | Revoke a share |

### Predefined Agent Instances

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{id}/instances` | List user instances |
| `GET` | `/v1/agents/{id}/instances/{userID}/files` | List user context files, including their content |
| `PUT` | `/v1/agents/{id}/instances/{userID}/files/{fileName}` | Update a user's `USER.md` (admin). Any other file name returns `400` |
| `PATCH` | `/v1/agents/{id}/instances/{userID}/metadata` | Update instance metadata (admin) |
| `GET` | `/v1/agents/{id}/system-prompt-preview` | Preview rendered system prompt (admin) |

> To read file content, call `GET /v1/agents/{id}/instances/{userID}/files`: each entry in `files` includes its `content`. There is no single-file GET for instance files.

### Agent Export / Import

Export and import agent configurations and data as a tar.gz archive. Supports selective section export.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{id}/export/preview` | Preview export counts per section (no archive built) |
| `GET` | `/v1/agents/{id}/export` | Download agent archive directly (tar.gz) |
| `GET` | `/v1/agents/{id}/export/download/{token}` | Download a previously prepared archive via short-lived token (valid 5 min) |
| `POST` | `/v1/agents/import` | Import archive as a **new** agent (multipart `file` field) |
| `POST` | `/v1/agents/import/preview` | Parse archive and return manifest without importing |
| `POST` | `/v1/agents/{id}/import` | **Merge** archive data into an existing agent |

Import and import preview require a **system owner**. Merge import requires the agent's owner or a system owner.

**Export query params:**

| Param | Type | Description |
|-------|------|-------------|
| `sections` | string | Comma-separated list of sections to include. Defaults to `config,context_files`. Available: `config`, `context_files`, `memory`, `knowledge_graph`, `cron`, `user_profiles`, `user_overrides`, `workspace`, `team`, `episodic`, `evolution`, `vault` |
| `stream` | `bool` | When `true`, returns SSE progress events then a `complete` event with `download_url` for token-based download |

**Import query params (`POST /v1/agents/import`):**

| Param | Type | Description |
|-------|------|-------------|
| `agent_key` | string | Override agent key (falls back to archive value) |
| `display_name` | string | Override display name |
| `stream` | `bool` | Stream import progress via SSE |

**Merge import query params (`POST /v1/agents/{id}/import`):**

| Param | Type | Description |
|-------|------|-------------|
| `include` | string | Comma-separated sections to merge. Defaults to all sections |
| `stream` | `bool` | Stream merge progress via SSE |

**Archive format** (`agent-{key}-YYYYMMDD.tar.gz`):

```
manifest.json                              — archive manifest (version, sections summary)
agent.json                                 — agent config (sensitive fields stripped)
context_files/{filename}                   — agent-level context files
user_context_files/{user_id}/{filename}    — per-user context files
memory/global.jsonl                        — global memory documents
memory/users/{user_id}.jsonl               — per-user memory documents
knowledge_graph/entities.jsonl             — KG entities (portable external IDs)
knowledge_graph/relations.jsonl            — KG relations
cron/jobs.jsonl                            — cron job definitions
user_profiles.jsonl                        — user profile records
user_overrides.jsonl                       — per-user model overrides
workspace/                                 — workspace directory files
```

**Import response** (`201 Created`):

```json
{
  "agent_id": "uuid",
  "agent_key": "researcher",
  "context_files": 3,
  "memory_docs": 12,
  "kg_entities": 50,
  "kg_relations": 30
}
```

> Cron jobs are always imported as **disabled**. Duplicate jobs (same name) are skipped. Max archive size: 500 MB.

---

### `GET /v1/agents/{id}/codex-pool-activity`

Returns routing activity and per-account health for agents using a [Codex OAuth pool](/provider-codex). Requires the agent's provider to be `chatgpt_oauth` type with a pool configured.

**Auth:** Bearer token required. The requesting user must have access to the agent.

**Query parameters:**

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `limit` | integer | `18` | Number of recent requests to return (max 50) |

**`strategy` values in response:**

| Value | Description |
|-------|-------------|
| `round_robin` | Even distribution across accounts |
| `priority_order` | Prefer providers in configured order (default) |

> **BREAKING (clients):** Codex pool API responses now return `priority_order` in place of legacy `primary_first` / `manual` for the same routing config. Request bodies still accept legacy values for backward compatibility. Update consumers comparing strategy strings literally.

**Response:**

```json
{
  "strategy": "priority_order",
  "pool_providers": ["openai-codex", "codex-work"],
  "stats_sample_size": 24,
  "provider_counts": [
    {
      "provider_name": "openai-codex",
      "request_count": 14,
      "direct_selection_count": 10,
      "failover_serve_count": 4,
      "success_count": 13,
      "failure_count": 1,
      "consecutive_failures": 0,
      "success_rate": 92,
      "health_score": 88,
      "health_state": "healthy",
      "last_used_at": "2026-03-27T08:00:00Z"
    }
  ],
  "recent_requests": [
    {
      "span_id": "uuid",
      "trace_id": "uuid",
      "started_at": "2026-03-27T08:00:00Z",
      "status": "success",
      "duration_ms": 1240,
      "provider_name": "openai-codex",
      "selected_provider": "openai-codex",
      "model": "gpt-5.4",
      "attempt_count": 1,
      "used_failover": false
    }
  ]
}
```

If the agent does not use a `chatgpt_oauth` provider or the pool is not configured, `pool_providers` is an empty array and `provider_counts`/`recent_requests` are empty.

Returns `503` if the tracing store is unavailable.

---

### Wake (External Trigger)

```
POST /v1/agents/{id}/wake
```

```json
{
  "message": "Process new data",
  "session_key": "optional-session",
  "user_id": "optional-user",
  "metadata": {}
}
```

Response: `{content, run_id, usage?}`. Used by orchestrators (n8n, Paperclip) to trigger agent runs externally.

---

## Providers

### `GET /v1/providers`

List all LLM providers.

### `POST /v1/providers`

Create an LLM provider.

```bash
curl -X POST http://localhost:18790/v1/providers \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-openrouter",
    "display_name": "OpenRouter",
    "provider_type": "openai_compat",
    "api_base": "https://openrouter.ai/api/v1",
    "api_key": "sk-or-...",
    "enabled": true
  }'
```

**Supported types:** `anthropic_native`, `openai_compat`, `chatgpt_oauth`, `gemini_native`, `openrouter`, `groq`, `deepseek`, `mistral`, `xai`, `minimax_native`, `cohere`, `perplexity`, `dashscope`, `bailian`, `claude_cli`, `yescale`, `zai`, `zai_coding`, `ollama`, `ollama_cloud`, `acp`, `novita`, `byteplus`, `byteplus_coding`, `vertex`, `kimi_coding`. Any other value returns `400`.

### `GET /v1/providers/{id}`

Get a provider by ID.

### `PUT /v1/providers/{id}`

Update a provider.

### `DELETE /v1/providers/{id}`

Delete a provider.

### `GET /v1/providers/{id}/models`

List models available from the provider (proxied to the upstream API).

### `POST /v1/providers/{id}/verify`

Verify provider connectivity or a specific model. Request body is optional (`requestBody.required: false`).

**Ping mode** — omit body (or send `{}`). Returns `{"valid": true}` if the provider is registered in the gateway. No network call is made, so a wrong URL or API key is not detected; pass a `model` to test the connection.

```bash
curl -X POST http://localhost:18790/v1/providers/{id}/verify \
  -H "Authorization: Bearer TOKEN"
```

**Chat-verify mode** — include `model` to perform an actual chat completion against a specific model alias.

```bash
curl -X POST http://localhost:18790/v1/providers/{id}/verify \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"model": "anthropic/claude-sonnet-4"}'
```

**Response shape** — `{"valid": true}` on success, `{"valid": false, "error": "<msg>"}` on failure. The legacy `{success, models}` shape is no longer returned.

### `POST /v1/providers/{id}/verify-embedding`

Verify embedding model connectivity for a provider.

### `POST /v1/providers/{id}/reconnect`

Re-establish the in-memory connection for a provider — unregisters it from the runtime registry and re-registers from the stored config. Use after editing credentials or when a provider drops out of the live registry. Does **not** perform a verify; call `/verify` separately for that.

```bash
curl -X POST http://localhost:18790/v1/providers/{id}/reconnect \
  -H "Authorization: Bearer TOKEN"
```

The request body is optional. Sending `{"verify": true}` is rejected with `400` — reconnect and verify are separate operations.

**Response:**

```json
{
  "status": "reconnected",
  "provider": { "id": "uuid", "name": "my-openrouter", "...": "..." },
  "registry_updated": true,
  "cache_invalidated": true
}
```

`status` is `reconnected` (re-registered in memory), `not_registered` (enabled but registration failed), or `disabled` (provider is disabled). A `cache.invalidate` event is emitted so connected agents pick up the change.

### `GET /v1/providers/{id}/codex-pool-activity`

Returns Codex OAuth pool routing activity at the provider level (see also agent-level endpoint above).

### `GET /v1/embedding/status`

Check if embedding is configured and available across providers.

### `GET /v1/providers/claude-cli/auth-status`

Check Claude CLI authentication status (global, not per-provider).

---

## Skills

### `GET /v1/skills`

List all skills.

### `POST /v1/skills/upload`

Upload a skill as a `.zip` file. The default size limit is 20 MB; set `skills.max_upload_size_mb` to change it (1–500).

```bash
curl -X POST http://localhost:18790/v1/skills/upload \
  -H "Authorization: Bearer TOKEN" \
  -F "file=@my-skill.zip"
```

### `GET /v1/skills/{id}`

Get skill metadata.

### `PUT /v1/skills/{id}`

Update skill metadata.

### `DELETE /v1/skills/{id}`

Delete a skill.

### `POST /v1/skills/{id}/toggle`

Toggle skill enabled/disabled state.

### `PUT /v1/skills/{id}/tenant-config`

Set a per-tenant override for a skill (e.g., enable/disable for the current tenant). Admin only.

### `DELETE /v1/skills/{id}/tenant-config`

Remove per-tenant override (revert to default). Admin only.

### Skills Export / Import

Export and import custom skills as a tar.gz archive.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/skills/export/preview` | Preview counts before export (no archive built) |
| `GET` | `/v1/skills/export` | Download skills archive directly (tar.gz) |
| `POST` | `/v1/skills/import` | Import skills archive (multipart `file` field) |

**Query params for export:**

| Param | Type | Description |
|-------|------|-------------|
| `stream` | `bool` | When `true`, returns SSE progress events then a `complete` event with `download_url` |
| `format` | string | Archive format — `tar.gz` (default), `tgz` (alias for gzip tar), or `zip`. ZIP is export/download only; import still expects the skills bundle format |
| `id` | string | Select one skill by ID. Repeat the param to select several |
| `ids` | string | Select multiple skill IDs as a comma-separated list |
| `include_system` | `bool` | Include system skills in a full export when no IDs are selected |

> `GET /v1/skills/export` supports both **direct download** (the archive is streamed in the response) and the SSE token flow (`stream=true` → `download_url`). Without `id`/`ids`, the export stays backward-compatible and includes tenant custom skills by default.

**Archive format** (`skills-YYYYMMDD.tar.gz`):

```
skills/{slug}/metadata.json   — skill metadata (name, slug, visibility, tags)
skills/{slug}/SKILL.md        — skill file content
skills/{slug}/grants.jsonl    — agent grants (agent_key + pinned version)
```

**Import response** (`201 Created`):

```json
{
  "skills_imported": 3,
  "skills_skipped": 1,
  "grants_applied": 5
}
```

> Skills are skipped (not overwritten) if the slug already exists in the tenant. Grants reference agents by `agent_key` — unmatched keys are silently skipped.

---

### Skill Grants

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/grants/agent` | List agent grants for a skill (admin+) |
| `POST` | `/v1/skills/{id}/grants/agent` | Grant skill to an agent (body supports `can_manage` flag, migration 66) |
| `DELETE` | `/v1/skills/{id}/grants/agent/{agentID}` | Revoke agent grant |
| `POST` | `/v1/skills/{id}/grants/user` | Grant skill to a user |
| `DELETE` | `/v1/skills/{id}/grants/user/{userID}` | Revoke user grant |
| `GET` | `/v1/agents/{agentID}/skills` | List skills accessible to an agent |

### Skill Files & Dependencies

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/versions` | List available versions |
| `GET` | `/v1/skills/{id}/files` | List files in skill |
| `GET` | `/v1/skills/{id}/files/{path...}` | Read file content |
| `POST` | `/v1/skills/rescan-deps` | Rescan runtime dependencies |
| `POST` | `/v1/skills/install-deps` | Install all missing dependencies |
| `POST` | `/v1/skills/install-dep` | Install a single dependency |
| `GET` | `/v1/skills/runtimes` | Check runtime availability |

---

### Skill Self-Evolution & Metrics

Skills can collect usage metrics and propose their own improvements. Self-evolution is tenant-scoped and **off by default per skill**. Usage metrics are written only by trusted runtime paths (e.g. the `use_skill` tool and slash-command activation) — there is no public usage-write endpoint.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/evolution` | Read self-evolution settings for a skill |
| `PATCH` | `/v1/skills/{id}/evolution` | Update enabled state or mode (tenant-admin) |
| `GET` | `/v1/skills/{id}/metrics` | Aggregate usage metrics + status counts |
| `GET` | `/v1/skills/{id}/activity` | Admin-only evolution activity log |
| `GET` | `/v1/skills/{id}/evolution/suggestions` | List skill-scoped improvement suggestions |
| `POST` | `/v1/skills/{id}/evolution/suggestions` | Create a suggestion with evidence + draft patch (tenant-admin) |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{suggestionID}/approve` | Approve a suggestion (tenant-admin) |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{suggestionID}/reject` | Reject a suggestion (tenant-admin) |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{suggestionID}/apply` | Apply an approved suggestion → new skill version (tenant-admin) |

**Evolution modes (`PATCH .../evolution`, field `mode`):**

| Mode | Behavior |
|------|----------|
| `suggest_only` | Collect metrics and manage suggestions; no automatic patching |
| `auto_analyze` | Reserved for analysis automation. **Patch application always requires explicit approval** |

> Viewer/operator callers can read aggregate metrics. Raw activity, actor IDs, failure evidence, draft patches, and the apply action are admin-only. System skills can't be mutated; applying a custom-skill suggestion writes a new versioned directory and a `skill_versions` record.

### Skill Access Control & Grants (batch)

Read and manage who can use a skill. The plural `grants/agents` and `grants/users` routes are aliases of the singular routes documented under [Skill Grants](#skill-grants). Each `POST` grants access to one agent or one user. All routes require **admin role**.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/access` | Read access config (visibility + agent/user grants) |
| `PATCH` | `/v1/skills/{id}/access` | Update access config (e.g. `visibility`) |
| `GET` | `/v1/skills/{id}/access/effective` | Effective access to this skill for `?agent_id=` (UUID, required) and `?user_id=` |
| `GET` | `/v1/skills/access/effective` | Effective access across all skills for `?agent_id=` (UUID, required) and `?user_id=` |
| `GET` | `/v1/skills/{id}/grants/agents` | List agent grants |
| `POST` | `/v1/skills/{id}/grants/agents` | Grant one agent access (`agent_id`, optional `version`/`pinned_version`, `can_manage`) |
| `DELETE` | `/v1/skills/{id}/grants/agents/{agentID}` | Remove an agent grant |
| `GET` | `/v1/skills/{id}/grants/users` | List user grants |
| `POST` | `/v1/skills/{id}/grants/users` | Grant one user access (`user_id`) |
| `DELETE` | `/v1/skills/{id}/grants/users/{userID}` | Remove a user grant |

**Effective-access response** includes `accessible`, `reason`, `can_manage`, and optional `pinned_version` per skill.

### Skill Dependencies

Inspect and resolve a skill's runtime dependencies. Requires **admin role** in **master scope**; admins of other tenants get `403`.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/dependencies` | List the skill's dependencies and their status |
| `POST` | `/v1/skills/{id}/dependencies/scan` | Same read-only status as the `GET` route |
| `POST` | `/v1/skills/{id}/dependencies/check` | Same read-only status as the `GET` route |
| `POST` | `/v1/skills/{id}/dependencies/install` | Install missing dependencies for the skill |

---

## Tools

### Direct Invocation

```
POST /v1/tools/invoke
```

```json
{
  "tool": "web_fetch",
  "action": "fetch",
  "args": {"url": "https://example.com"},
  "dryRun": false,
  "agentId": "optional",
  "channel": "optional",
  "chatId": "optional",
  "peerKind": "direct"
}
```

Set `"dryRun": true` to return tool schema without execution.

### Built-in Tools

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/tools/builtin` | List all built-in tools |
| `GET` | `/v1/tools/builtin/{name}` | Get tool definition |
| `GET` | `/v1/tools/builtin/{name}/tenant-config` | Get tenant-specific configuration for a built-in tool |
| `PUT` | `/v1/tools/builtin/{name}` | Update enabled/settings for the whole gateway (admin, master scope). Other tenants use the `tenant-config` route |
| `PUT` | `/v1/tools/builtin/{name}/tenant-config` | Set per-tenant override (admin) |
| `DELETE` | `/v1/tools/builtin/{name}/tenant-config` | Remove per-tenant override (admin) |

> **Note:** Custom tools via REST API are not currently implemented. MCP servers and skills provide the recommended extension mechanism.

---

## Memory

Per-agent vector memory using pgvector.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/memory/documents` | List all documents globally |
| `GET` | `/v1/agents/{agentID}/memory/documents` | List documents for agent |
| `GET` | `/v1/agents/{agentID}/memory/documents/{path...}` | Get document details |
| `PUT` | `/v1/agents/{agentID}/memory/documents/{path...}` | Put/update document |
| `DELETE` | `/v1/agents/{agentID}/memory/documents/{path...}` | Delete document |
| `GET` | `/v1/agents/{agentID}/memory/chunks` | List chunks for a document |
| `POST` | `/v1/agents/{agentID}/memory/index` | Index a single document |
| `POST` | `/v1/agents/{agentID}/memory/index-all` | Index all documents |
| `POST` | `/v1/agents/{agentID}/memory/search` | Semantic search |

For per-user scoping, pass `user_id`. `GET` and `DELETE` read it from the query string (`?user_id=`). `PUT`, `index`, `index-all`, and `search` read it from the JSON body and ignore the query parameter.

---

## V3 Agent Capabilities

> New in v3. Enable per-agent via [V3 Feature Flags](#v3-feature-flags).

### Evolution

Track tool-usage metrics and receive automated improvement suggestions.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/evolution/metrics` | List raw or aggregated evolution metrics |
| `GET` | `/v1/agents/{agentID}/evolution/suggestions` | List evolution suggestions |
| `PATCH` | `/v1/agents/{agentID}/evolution/suggestions/{suggestionID}` | Update suggestion status (`pending` → `approved`/`rejected`/`rolled_back`). See the note below on approval |

> **Approving applies the change at once.** Depending on the suggestion type, it creates a skill, changes the agent's retrieval threshold, or disables a tool for the whole tenant. The suggestion's final status is then `applied`.

**`GET /v1/agents/{agentID}/evolution/metrics` query params:**

| Param | Type | Description |
|-------|------|-------------|
| `type` | string | Filter: `tool`, `retrieval`, `feedback` |
| `aggregate` | boolean | Return aggregated metrics grouped by tool/metric (default: `false`) |
| `since` | ISO 8601 | Start timestamp (default: 7 days ago) |
| `limit` | integer | Max results (default: 100, max: 500) |

**`GET /v1/agents/{agentID}/evolution/suggestions` query params:** `status` (filter: `pending`/`approved`/`applied`/`rejected`/`rolled_back`), `limit`

---

### Episodic Memory

Conversation summaries per user session for long-term context continuity.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/episodic` | List episodic summaries |
| `POST` | `/v1/agents/{agentID}/episodic/search` | Hybrid BM25+vector search over episodic summaries |

**`GET /v1/agents/{agentID}/episodic` query params:** `user_id`, `limit` (default: 20, max: 500), `offset`

**`POST /v1/agents/{agentID}/episodic/search` body:**

```json
{ "query": "Docker optimization", "user_id": "optional", "max_results": 10, "min_score": 0.5 }
```

---

### Knowledge Vault

Persistent document store with vector embeddings and graph link connections.

#### Global Vault Endpoints

Admin-scoped endpoints for cross-agent vault operations.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/vault/documents/{docID}` | Get one cross-agent vault document by ID |
| `POST` | `/v1/vault/documents` | Create a global vault document |
| `PUT` | `/v1/vault/documents/{docID}` | Update a global vault document |
| `DELETE` | `/v1/vault/documents/{docID}` | Delete a global vault document |
| `GET` | `/v1/vault/documents/{docID}/links` | Get outgoing links, backlinks, and target document names |
| `POST` | `/v1/vault/links` | Create a global document link |
| `DELETE` | `/v1/vault/links/{linkID}` | Delete a global document link |
| `POST` | `/v1/vault/links/batch` | Batch get document links |
| `POST` | `/v1/vault/upload` | Upload file to vault |
| `POST` | `/v1/vault/rescan` | Trigger vault rescan |
| `POST` | `/v1/vault/search` | Global vault semantic search |
| `GET` | `/v1/vault/enrichment/status` | Check enrichment worker status |
| `POST` | `/v1/vault/enrichment/stop` | Stop the enrichment worker for the current agent |
| `GET` | `/v1/vault/documents` | List documents across all agents |
| `GET` | `/v1/vault/tree` | Returns hierarchical tree view of vault document structure |
| `GET` | `/v1/vault/graph` | Returns vault document graph visualization data for the current tenant (`limit` defaults to 2000 nodes, max 10000) |

#### Agent-Scoped Vault Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/vault/documents` | List documents for a specific agent |
| `GET` | `/v1/agents/{agentID}/vault/documents/{docID}` | Get a single document (full content) |
| `POST` | `/v1/agents/{agentID}/vault/documents` | Create a vault document for an agent |
| `PUT` | `/v1/agents/{agentID}/vault/documents/{docID}` | Update a vault document |
| `DELETE` | `/v1/agents/{agentID}/vault/documents/{docID}` | Delete a vault document |
| `POST` | `/v1/agents/{agentID}/vault/links` | Create a document link |
| `DELETE` | `/v1/agents/{agentID}/vault/links/{linkID}` | Delete a document link |
| `POST` | `/v1/agents/{agentID}/vault/search` | Hybrid FTS+vector search |
| `GET` | `/v1/agents/{agentID}/vault/documents/{docID}/links` | Get outlinks and backlinks for a document |

**List query params:** `scope`, `doc_type` (comma-separated), `limit`, `offset`, `agent_id` (cross-agent only)

**Response shape** (list):

```json
{ "documents": [...], "total": 42 }
```

Document objects include a `chat_id` field (nullable string, added in v3.11.0): the specific chat scope — `null` means no chat scope. `GET /v1/vault/documents/{docID}` returns one of these tenant-scoped document objects; team documents also require team membership for non-owner callers.

**Links response** (`GET /v1/vault/documents/{docID}/links`):

```json
{
  "outlinks": [
    {
      "id": "link-uuid",
      "from_doc_id": "source-doc-uuid",
      "to_doc_id": "target-doc-uuid",
      "link_type": "reference",
      "context": "See the deployment guide",
      "metadata": {"source": "manual"},
      "created_at": "2026-08-09T10:00:00Z"
    }
  ],
  "backlinks": [
    {
      "from_doc_id": "other-doc-uuid",
      "context": "Referenced by the runbook",
      "title": "Operations runbook",
      "path": "docs/runbook.md",
      "team_id": "team-uuid"
    }
  ],
  "doc_names": {
    "target-doc-uuid": "Deployment guide"
  }
}
```

`outlinks` contain full link records. `backlinks` contain source document metadata (`from_doc_id`, `context`, `title`, `path`, and optional `team_id`). `doc_names` maps each outlink target ID to its title, falling back to the path basename. Empty results are returned as empty arrays; non-owner backlinks are filtered to the target document's team boundary.

**Search body:** `{ "query": "...", "scope": "team", "doc_types": ["note"], "max_results": 10 }`. Document types are `context`, `memory`, `note`, `skill`, `episodic`, and `media`.

---

### Orchestration

Controls how an agent routes requests (standalone, delegation, or team-based).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/orchestration` | Get current orchestration mode and targets |

**Response:**

```json
{
  "mode": "delegate",
  "delegate_targets": [{"agent_key": "research-agent", "display_name": "Research Specialist"}],
  "team": null
}
```

**Mode values:** `standalone` (direct), `delegate` (routes to agent links), `team` (routes via team task system)

---

### V3 Feature Flags

Per-agent flags controlling v3 subsystems.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/v3-flags` | Get all v3 flags for an agent |
| `PATCH` | `/v1/agents/{agentID}/v3-flags` | Update flags (partial update accepted) |

**Flag keys:** `self_evolution_metrics`, `self_evolution_suggestions`. The keys `v3_pipeline_enabled`, `v3_memory_enabled`, and `v3_retrieval_enabled` are still accepted but deprecated: those subsystems are always on. Any other key returns `400`.

---

## Knowledge Graph

Per-agent entity-relation graph.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/kg/entities` | List/search entities (BM25) |
| `GET` | `/v1/agents/{agentID}/kg/entities/{entityID}` | Get entity with relations |
| `POST` | `/v1/agents/{agentID}/kg/entities` | Upsert entity |
| `DELETE` | `/v1/agents/{agentID}/kg/entities/{entityID}` | Delete entity |
| `POST` | `/v1/agents/{agentID}/kg/traverse` | Traverse graph from `entity_id` (`max_depth` defaults to 2, max 5) |
| `POST` | `/v1/agents/{agentID}/kg/extract` | LLM-powered entity extraction |
| `GET` | `/v1/agents/{agentID}/kg/stats` | Knowledge graph statistics |
| `GET` | `/v1/agents/{agentID}/kg/graph` | Full graph for visualization |
| `GET` | `/v1/agents/{agentID}/kg/graph/compact` | Compact graph representation (lighter payload than full graph) |
| `POST` | `/v1/agents/{agentID}/kg/dedup/scan` | Scan for duplicate entities |
| `GET` | `/v1/agents/{agentID}/kg/dedup` | List dedup candidates |
| `POST` | `/v1/agents/{agentID}/kg/merge` | Merge duplicate entities |
| `POST` | `/v1/agents/{agentID}/kg/dedup/dismiss` | Dismiss a dedup candidate |

---

## Traces

### `GET /v1/traces`

List LLM traces.

```bash
curl "http://localhost:18790/v1/traces?agent_id=UUID&q=timeout&min_input_tokens=1000&limit=50" \
  -H "Authorization: Bearer TOKEN"
```

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `agent_id` | UUID | Filter by agent |
| `user_id` | string | Filter by user |
| `status` | string | Filter by status |
| `channel` | string | Filter by channel |
| `q` | string | Broad contains-search across trace/span fields |
| `min_input_tokens` / `max_input_tokens` | integer | Filter by input-token range |
| `min_output_tokens` / `max_output_tokens` | integer | Filter by output-token range |
| `tool_name` | string | Filter traces that used a given tool |
| `min_tool_calls` / `max_tool_calls` | integer | Filter by tool-call count range |
| `limit` | integer | Page size |
| `offset` | integer | Page offset |

### `GET /v1/traces/follow`

Poll for trace updates scoped to a single session or agent — designed for live "tail" views. Requires `session_key` **or** `agent_id`. Non-admin callers are restricted to their own traces.

```bash
curl "http://localhost:18790/v1/traces/follow?agent_id=AGENT_UUID&since=2026-06-07T08:00:00Z" \
  -H "Authorization: Bearer TOKEN"
```

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `session_key` | string | Session to follow (required if `agent_id` omitted) |
| `agent_id` | string | Agent to follow (required if `session_key` omitted) |
| `status` | string | Filter by status |
| `channel` | string | Filter by channel |
| `since` | RFC 3339 | Only return traces changed after this time |
| `limit` | integer | Max traces (default 50, max 200) |
| `include_spans` | boolean | Include span details (default `false`) |

### `GET /v1/traces/{traceID}`

Get a single trace with all its spans.

### `GET /v1/traces/{traceID}/export`

Export trace tree as gzipped JSON.

### `GET /v1/runs/{runID}/timeline`

Return the persisted, display-safe archive timeline for a single run — the same entries surfaced in the run/session timeline panel. Tool entries store bounded previews only; raw reasoning is not persisted. Non-admin callers are restricted to their own entries.

### Costs

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/costs/summary` | Cost summary by agent/time range |

---

## Usage & Analytics

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/usage/timeseries` | Time-series usage points |
| `GET` | `/v1/usage/breakdown` | Breakdown by provider/model/channel |
| `GET` | `/v1/usage/summary` | Summary with period comparison |
| `GET` | `/v1/usage/events/timeseries` | Event-based time-series (computed from raw usage events) |
| `GET` | `/v1/usage/events/breakdown` | Event-based breakdown by provider/model/channel |
| `GET` | `/v1/usage/events/summary` | Event-based summary for the requested range |

**Query params:** `from`, `to` (RFC 3339), `agent_id`, `provider`, `model`, `channel`, `group_by`. `from` and `to` are required; a request without them returns `400`.

`/v1/usage/summary` is the exception: it ignores `from` and `to` and takes `period` instead (`24h` by default, or `today`, `7d`, `30d`).

> The `/v1/usage/events/*` variants compute the same shapes from the raw usage-event store rather than precomputed snapshots — useful for exact, up-to-the-event figures.

---

## Usage Caps

Spend-cap policies that limit token usage and cost per window, optionally scoped to a specific agent, provider, or model. All endpoints require **admin role**; write operations additionally require **tenant-admin**. Policies marked as *managed* (provisioned by the platform) cannot be edited or deleted (`409`).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/usage-caps/policies` | List spend-cap policies for the current tenant |
| `POST` | `/v1/usage-caps/policies` | Create a policy |
| `PATCH` | `/v1/usage-caps/policies/{id}` | Partial update (all fields optional) |
| `DELETE` | `/v1/usage-caps/policies/{id}` | Delete a policy (`204`) |
| `GET` | `/v1/usage-caps/utilization` | Current utilization per policy |
| `GET` | `/v1/usage-caps/events` | Recent cap events (throttles, breaches) |

### `POST /v1/usage-caps/policies`

```bash
curl -X POST http://localhost:18790/v1/usage-caps/policies \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "window": "day",
    "max_tokens": 1000000,
    "max_cost_usd": 25.0,
    "agent_id": null,
    "provider_id": null,
    "priority": 100,
    "enabled": true
  }'
```

| Field | Type | Description |
|-------|------|-------------|
| `window` | string | Reset window — e.g. `day` (default). Required |
| `max_tokens` | integer | Token cap per window (optional) |
| `max_cost_usd` | float | Cost cap in USD (optional; converted to micros) |
| `max_cost_micros` | integer | Cost cap in micro-dollars — takes precedence over `max_cost_usd` (optional) |
| `agent_id` | UUID | Scope to one agent (optional) |
| `provider_id` | UUID | Scope to one provider (optional) |
| `provider_type` | string | Scope to a provider type (optional) |
| `model_id` | string | Scope to one model (optional) |
| `priority` | integer | Evaluation priority, higher first (default 100) |
| `enabled` | boolean | Default `true` |

Returns `201` with the created policy. `PATCH` accepts the same fields, all optional — send `null` for `max_tokens` / `max_cost_*` to clear a cap.

**`GET /v1/usage-caps/events`** accepts `?limit=` and returns `{ "events": [...] }`. Utilization returns `{ "rows": [...] }`.

---

## Model Pricing

Per-model pricing catalog plus per-tenant overrides, used to compute usage cost. Read endpoints require **admin role**; override writes require **tenant-admin**; the OpenRouter sync requires **master scope**.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/model-pricing` | List the pricing catalog |
| `GET` | `/v1/model-pricing/overrides` | List tenant pricing overrides |
| `PUT` | `/v1/model-pricing/overrides` | Upsert a pricing override |
| `DELETE` | `/v1/model-pricing/overrides/{id}` | Remove an override |
| `POST` | `/v1/model-pricing/sync-openrouter` | Refresh the catalog from OpenRouter (master scope) |

**`GET /v1/model-pricing`** query params: `model` (filter by model ID), `limit` (default 100). Response `{ "models": [...] }`.

**`GET /v1/model-pricing/overrides`** query param: `provider_id` (optional UUID filter). Response `{ "overrides": [...] }`.

### `PUT /v1/model-pricing/overrides`

```bash
curl -X PUT http://localhost:18790/v1/model-pricing/overrides \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_id": "PROVIDER_UUID",
    "provider_type": "openai_compat",
    "model_id": "gpt-4o",
    "pricing": { "...": "..." },
    "enabled": true
  }'
```

| Field | Type | Description |
|-------|------|-------------|
| `provider_id` | UUID | Required |
| `provider_type` | string | Provider type |
| `model_id` | string | Required |
| `pricing` | object | Pricing fields (input/output rates, etc.) |
| `enabled` | boolean | Default `true` |

**`POST /v1/model-pricing/sync-openrouter`** fetches the OpenRouter catalog and upserts it. Response `{ "count": N }`. Returns `502` if the upstream fetch fails.

---

## Browser Cookie Sync

Store selected browser cookies so server-side browser sessions (e.g. the browser tool) can reuse a signed-in state. All endpoints require **operator role**. Cookies are scoped to tenant + user + agent and encrypted at rest — `GOCLAW_ENCRYPTION_KEY` must be set, otherwise sync returns `503`.

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/browser/cookies/sync` | Upsert cookies for the current scope |
| `GET` | `/v1/browser/cookies` | List stored cookie metadata (values never returned) |
| `DELETE` | `/v1/browser/cookies` | Delete stored cookies in the current scope |

### `POST /v1/browser/cookies/sync`

```bash
curl -X POST http://localhost:18790/v1/browser/cookies/sync \
  -H "Authorization: Bearer TOKEN" \
  -H "X-GoClaw-User-Id: user123" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "AGENT_UUID",
    "source": "chrome-extension",
    "cookies": [
      {
        "domain": "example.com",
        "name": "session",
        "path": "/",
        "value": "abc123",
        "secure": true,
        "httpOnly": true,
        "sameSite": "Lax",
        "expiresAt": "2026-12-31T00:00:00Z"
      }
    ]
  }'
```

| Field | Type | Description |
|-------|------|-------------|
| `agent_id` | string | Required. Agent scope (alias: `agent`) |
| `source` | string | Origin label (default `chrome-extension`) |
| `cookies` | array | Cookie items. Required, non-empty, max 200 |

**Cookie item fields:** `domain` (or `url` to derive it), `name`, `path`, `value` (≤ 16 KB), `secure`, `httpOnly` (alias `http_only`), `sameSite` (alias `same_site`), and one of `expiresAt` / `expires_at` / `expirationDate` / `expiration_date`. Total request body is capped at 1 MB.

**Response:** `{ "synced": N }`.

### `GET /v1/browser/cookies`

Returns cookie **metadata** only — values are never exposed. The `agent_id` query param is required (`400` without it). Optional query filters: `domain`, `name`, `path`. Response `{ "items": [ { "domain", "name", "path", "secure", "httpOnly", "sameSite", "expiresAt", "source", "updatedAt" } ] }`.

### `DELETE /v1/browser/cookies`

Delete cookies in the current scope. Same query params as the list endpoint, including the required `agent_id`. Response `{ "deleted": N }`.

---

## MCP Servers

### `GET /v1/mcp/servers`

List all MCP server configurations.

### `POST /v1/mcp/servers`

Register an MCP server.

```bash
curl -X POST http://localhost:18790/v1/mcp/servers \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "filesystem",
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
    "enabled": true
  }'
```

Transport options: `"stdio"`, `"sse"`, `"streamable-http"`.

### `GET /v1/mcp/servers/{id}`

Get an MCP server.

### `PUT /v1/mcp/servers/{id}`

Update an MCP server. Updatable fields:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Server name. Lowercase letters, digits, and hyphens only (`400` otherwise) |
| `transport` | string | `"stdio"`, `"sse"`, `"streamable-http"` |
| `command` | string | Command to run (stdio) |
| `args` | string[] | Command arguments |
| `url` | string | Server URL (sse/streamable-http) |
| `api_key` | string | API key for the server |
| `env` | object | Environment variables |
| `headers` | object | HTTP headers |
| `enabled` | boolean | Enable/disable |
| `tool_prefix` | string | Prefix for tool names |
| `timeout_sec` | integer | Request timeout in seconds |
| `settings` | object | Server settings |

To give an agent access to a server, use an agent grant rather than a server field.

### `DELETE /v1/mcp/servers/{id}`

Delete an MCP server.

### `POST /v1/mcp/servers/test`

Test connectivity to an MCP server before saving.

### `POST /v1/mcp/servers/{id}/reconnect`

Force reconnect a running MCP server.

### `GET /v1/mcp/servers/{id}/tools`

List tools discovered from a running MCP server.

### MCP Grants

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/mcp/servers/{id}/grants` | List grants for a server |
| `POST` | `/v1/mcp/servers/{id}/grants/agent` | Grant server to an agent |
| `DELETE` | `/v1/mcp/servers/{id}/grants/agent/{agentID}` | Revoke agent grant |
| `GET` | `/v1/mcp/grants/agent/{agentID}` | List all grants for an agent |
| `POST` | `/v1/mcp/servers/{id}/grants/user` | Grant server to a user |
| `DELETE` | `/v1/mcp/servers/{id}/grants/user/{userID}` | Revoke user grant |

### MCP Access Requests

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/mcp/requests` | Submit an access request |
| `GET` | `/v1/mcp/requests` | List pending requests |
| `POST` | `/v1/mcp/requests/{id}/review` | Approve or reject a request |

### MCP Export / Import

Export and import MCP server configurations and agent grants as a tar.gz archive.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/mcp/export/preview` | Preview export counts (no archive built) |
| `GET` | `/v1/mcp/export` | Download MCP archive directly (tar.gz) |
| `POST` | `/v1/mcp/import` | Import MCP archive (multipart `file` field) |

### MCP User Credentials

Per-user credential storage for MCP servers that require individual authentication. An authenticated user context is required. Optional `?user_id=` defaults to the caller; targeting another user requires system admin or tenant admin/owner permission, and tenant admins/owners may target only users in the same tenant.

| Method | Path | Description |
|--------|------|-------------|
| `PUT` | `/v1/mcp/servers/{id}/user-credentials` | Set or replace the user's credentials |
| `GET` | `/v1/mcp/servers/{id}/user-credentials` | Get credential-presence metadata only |
| `DELETE` | `/v1/mcp/servers/{id}/user-credentials` | Delete the user's credentials |

**PUT body** (maximum 64 KiB):

```json
{
  "api_key": "secret",
  "headers": {"Authorization": "Bearer secret"},
  "env": {"MCP_TOKEN": "secret"}
}
```

`GET` never returns credential values. Its complete response contract is:

```json
{
  "user_id": "user123",
  "has_credentials": true,
  "has_api_key": true,
  "has_headers": true,
  "has_env": true
}
```

If no credential record exists, all four `has_*` fields are `false`. `PUT` returns `{ "status": "updated" }`; `DELETE` returns `{ "status": "deleted" }`.

Both `PUT` and `DELETE` evict that user's pooled MCP connection. The next MCP request reconnects with the newly stored credentials (or without the deleted credentials), so no gateway restart is required.

**Query params for export:**

| Param | Type | Description |
|-------|------|-------------|
| `stream` | `bool` | When `true`, returns SSE progress events then a `complete` event with `download_url` |

**Archive format** (`mcp-servers-YYYYMMDD.tar.gz`):

```
servers.jsonl   — MCP server definitions
grants.jsonl    — agent grants (server_name + agent_key)
```

**Import response** (`201 Created`):

```json
{
  "servers_imported": 2,
  "servers_skipped": 0,
  "grants_applied": 4
}
```

---

## Channel Instances

### `GET /v1/channels/instances`

List all channel instances from the database.

### `POST /v1/channels/instances`

Create a channel instance.

```bash
curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-telegram-bot",
    "channel_type": "telegram",
    "agent_id": "AGENT_UUID",
    "credentials": { "token": "BOT_TOKEN" },
    "enabled": true
  }'
```

**Supported channels:** `telegram`, `discord`, `slack`, `whatsapp`, `zalo_oa`, `zalo_personal`, `feishu`, `facebook`, `pancake`, `bitrix24`

### `GET /v1/channels/instances/{id}`

Get a channel instance.

### `PUT /v1/channels/instances/{id}`

Update a channel instance. Updatable fields:

| Field | Type | Description |
|-------|------|-------------|
| `channel_type` | string | Channel type |
| `credentials` | object | Channel credentials |
| `agent_id` | string | Bound agent UUID |
| `enabled` | boolean | Enable/disable |
| `display_name` | string | Human-readable name |
| `config` | object | Channel-specific settings, such as `group_policy` and `allow_from` |

### `DELETE /v1/channels/instances/{id}`

Delete a channel instance.

### Group Writers

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/channels/instances/{id}/writers/groups` | List groups with write permissions |
| `GET` | `/v1/channels/instances/{id}/writers` | List authorized writers |
| `POST` | `/v1/channels/instances/{id}/writers/test` | Test whether a user would be allowed to write to a group (no mutation) |
| `POST` | `/v1/channels/instances/{id}/writers` | Add a writer |
| `DELETE` | `/v1/channels/instances/{id}/writers/{userId}` | Remove a writer |

**`POST .../writers/test`** — dry-run a writer check before persisting one. Body `{ "group_id": "...", "user_id": "..." }` (both required). `group_id` has the form `group:<channel instance name>:<chatId>`; any other form, or another instance's name, gives `invalid_group`. Always returns `200` with the evaluation:

```json
{
  "allowed": true,
  "reason": "writer",
  "instance_id": "uuid",
  "agent_id": "uuid",
  "group_id": "group:my-telegram-bot:-100123",
  "user_id": "user123",
  "writer_count": 3
}
```

`reason` is one of `writer`, `not_writer`, `no_writers_configured`, or `invalid_group`.

### Passive Memory Extraction

Per-channel-instance passive memory extraction — mine recent conversations into review-queued memory candidates, then approve them into episodic memory. Read endpoints are viewer-accessible; settings and item transitions require **tenant-admin**.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/channels/instances/{id}/memory-extraction` | Config + latest run + pending count + recent items |
| `PUT` | `/v1/channels/instances/{id}/memory-extraction/settings` | Replace the normalized `passive_memory` config block |
| `POST` | `/v1/channels/instances/{id}/memory-extraction/run` | Trigger a manual extraction run |
| `GET` | `/v1/channels/instances/{id}/memory-extraction/items` | List review-queue items (optional `status` filter) |
| `POST` | `/v1/channels/instances/{id}/memory-extraction/items/{itemID}/approve` | Write candidate to episodic memory + publish KG event |
| `POST` | `/v1/channels/instances/{id}/memory-extraction/items/{itemID}/reject` | Reject candidate |
| `DELETE` | `/v1/channels/instances/{id}/memory-extraction/items/{itemID}` | Delete candidate (and any linked episodic summary) |

**`passive_memory` config fields:** `enabled`, `review_mode`, `interval_minutes`, `message_cap`, `retention_hours`, `allowed_types`, `exclude_users`, `exclude_patterns`, `min_messages`, `group_only`. Defaults: disabled, review-mode on, group-only, 360-minute interval, 100-message cap, 168-hour retention, and durable types (people, projects, decisions, todos, preferences, events).

### Context Capability Administration

Manage per-context (per scope) tool access for a channel instance. A context is identified by `{scopeType}/{scopeKey}` (e.g. a group or DM). Grant/credential routes require **admin role** plus tenant-admin access (a system owner, or a user ID with the `owner` or `admin` role in the tenant); list/capabilities reads are viewer-accessible.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/channels/instances/{id}/contexts` | List contexts for the instance |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/members` | List members of a context |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/capabilities` | Effective capabilities resolved for the context |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-grants` | List MCP server grants |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-grants/{serverID}` | Set an MCP grant |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-grants/{serverID}` | Remove an MCP grant |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-credentials` | List MCP credentials |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-credentials/{serverID}` | Set an MCP credential |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-credentials/{serverID}` | Remove an MCP credential |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-grants` | List CLI binary grants |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-grants/{binaryID}` | Set a CLI grant |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-grants/{binaryID}` | Remove a CLI grant |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-credentials` | List CLI credentials |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-credentials/{binaryID}` | Set a CLI credential |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-credentials/{binaryID}` | Remove a CLI credential |

---

## Contacts

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/contacts` | List contacts (paginated) |
| `GET` | `/v1/contacts/resolve` | Resolve contacts by sender IDs (one comma-separated `ids=` value, e.g. `?ids=123,456`; max 100) |
| `POST` | `/v1/contacts/merge` | Merge duplicate contact records |
| `POST` | `/v1/contacts/unmerge` | Unmerge previously merged contacts |
| `GET` | `/v1/contacts/merged/{tenantUserId}` | List merged contacts for a tenant user |

### Tenant Users

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/tenant-users` | List tenant users |
| `GET` | `/v1/users/search` | Search users across channels |

---

## Team Events

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/teams/{id}/events` | List team events (paginated) |

### Team Workspace

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/teams/{teamId}/workspace/upload` | Upload file to team workspace |
| `PUT` | `/v1/teams/{teamId}/workspace/move` | Move/rename file in team workspace |

### Team Attachments

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/teams/{teamId}/attachments/{attachmentId}/download` | Download task attachment |

---

## Team Export / Import

Export and import a complete team (team metadata + all member agents) as a tar.gz archive.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/teams/{id}/export/preview` | Preview export counts (members, tasks, agent_links) without building archive |
| `GET` | `/v1/teams/{id}/export` | Download team archive directly (tar.gz) |
| `POST` | `/v1/teams/import` | Import team archive, creating new agents and wiring the team (multipart `file` field) |

**Export query params:**

| Param | Type | Description |
|-------|------|-------------|
| `stream` | `bool` | When `true`, returns SSE progress events then a `complete` event with `download_url` |

**Archive format** (`team-{name}-YYYYMMDD.tar.gz`):

```
manifest.json                          — archive manifest (team_name, agent_keys, sections)
team/team.json                         — team metadata
team/members.jsonl                     — team member records
team/tasks.jsonl                       — team task records
team/comments.jsonl                    — task comments
team/events.jsonl                      — task events
team/links.jsonl                       — agent link records
team/workspace/                        — team workspace files
agents/{agent_key}/agent.json          — per-agent config
agents/{agent_key}/context_files/      — per-agent context files
agents/{agent_key}/memory/             — per-agent memory documents
agents/{agent_key}/knowledge_graph/    — per-agent KG entities + relations
agents/{agent_key}/cron/               — per-agent cron jobs
agents/{agent_key}/workspace/          — per-agent workspace files
```

**Import response** (`201 Created`):

```json
{
  "team_name": "research-team",
  "agents_added": 3,
  "agent_keys": ["researcher", "writer", "reviewer"]
}
```

> Import requires **admin role**. Agent keys are deduplicated if they already exist (suffixed `-2`, `-3`, …). Cron jobs are always imported as disabled.

Also available as a shared download endpoint (shared with agent export tokens):

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/export/download/{token}` | Download a prepared archive by short-lived token (valid 5 min, any export type) |

---

## Pending Messages

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/pending-messages` | List all groups with titles |
| `GET` | `/v1/pending-messages/messages` | List messages by channel+key |
| `DELETE` | `/v1/pending-messages` | Delete message group |
| `POST` | `/v1/pending-messages/compact` | LLM-based summarization (async, 202) |

> **Data loss:** if no usable LLM provider is available, `compact` **deletes the whole message group** instead of summarizing it, and returns `200` with `{"status": "ok", "method": "deleted"}`.

---

## Secure CLI Credentials

Requires **admin role** (gateway token, API key with `operator.admin`, or no token in local/dev mode; see [Backward Compatibility](/api-keys-rbac#backward-compatibility)).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials` | List all credentials |
| `POST` | `/v1/cli-credentials` | Create new credential |
| `GET` | `/v1/cli-credentials/{id}` | Get credential details |
| `PUT` | `/v1/cli-credentials/{id}` | Update credential |
| `DELETE` | `/v1/cli-credentials/{id}` | Delete credential |
| `GET` | `/v1/cli-credentials/presets` | Get preset credential templates |
| `POST` | `/v1/cli-credentials/{id}/test` | Check commands against the credential's deny patterns. Body: `{"test_commands": ["gh repo list"]}`; each result has `command`, `allowed`, and `matched_deny`. Does not run anything or test the credential |
| `POST` | `/v1/cli-credentials/check-binary` | Validate a binary path for CLI credential use |

### Per-User CLI Credentials

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials/{id}/user-credentials` | List user credentials for a CLI config |
| `GET` | `/v1/cli-credentials/{id}/user-credentials/{userId}` | Get user-specific credentials |
| `PUT` | `/v1/cli-credentials/{id}/user-credentials/{userId}` | Set user-specific credentials |
| `DELETE` | `/v1/cli-credentials/{id}/user-credentials/{userId}` | Delete user-specific credentials |

### Per-Agent CLI Credentials

Agent-scoped credential storage for a CLI config — store the credential values an individual agent should use. This is **distinct from [CLI Credential Agent Grants](#cli-credential-agent-grants)** below: grants control *whether* an agent may use a binary (with arg/timeout restrictions), while these endpoints store the agent's actual credential payload.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials/{id}/agent-credentials` | List agent-scoped credentials for a CLI config |
| `GET` | `/v1/cli-credentials/{id}/agent-credentials/{agentId}` | Get agent credential metadata |
| `PUT` | `/v1/cli-credentials/{id}/agent-credentials/{agentId}` | Create or replace an agent credential |
| `DELETE` | `/v1/cli-credentials/{id}/agent-credentials/{agentId}` | Delete an agent credential |

### CLI Credential Agent Grants

Per-agent binary grants — control which agents can use a specific CLI credential binary, with optional restrictions on arguments, verbosity, and timeout. Requires **admin role** plus tenant-admin access (a system owner, or a user ID with the `owner` or `admin` role in the tenant).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials/{id}/agent-grants` | List all agent grants for a credential |
| `POST` | `/v1/cli-credentials/{id}/agent-grants` | Create an agent grant |
| `GET` | `/v1/cli-credentials/{id}/agent-grants/{grantId}` | Get a specific grant |
| `PUT` | `/v1/cli-credentials/{id}/agent-grants/{grantId}` | Update a grant |
| `DELETE` | `/v1/cli-credentials/{id}/agent-grants/{grantId}` | Delete a grant |
| `POST` | `/v1/cli-credentials/{id}/agent-grants/{grantId}/env:reveal` | Reveal decrypted env vars for a grant (rate-limited; never cacheable — POST chosen over GET for CSRF safety) |

**Create/update grant fields:**

| Field | Type | Description |
|-------|------|-------------|
| `agent_id` | UUID | Agent to grant access (required on create) |
| `env_vars` | object | Per-grant env-var overrides (plaintext on input; encrypted at rest via `GOCLAW_ENCRYPTION_KEY`; only key names ever returned in list/get responses) |
| `deny_args` | JSON | Argument restrictions (optional) |
| `deny_verbose` | JSON | Verbose output restrictions (optional) |
| `timeout_seconds` | integer | Per-agent execution timeout override (optional) |
| `tips` | string | Usage hints for the agent (optional) |
| `enabled` | boolean | Enable/disable the grant (default: `true`) |

**Create response** (`201 Created`): the created grant object (no plaintext env values — only `env_keys` + `env_set`).

> **`env:reveal`** returns the decrypted plaintext for the grant's env vars. The endpoint is audited and rate-limited per calling user (10 requests per minute, burst 3; not configurable). It always returns `403` in the master tenant scope, so it is not usable on a single-tenant install. Grant env vars require `GOCLAW_ENCRYPTION_KEY`: without it, both saving and reading them fail.

Changes to grants emit a `cache.invalidate` event on the message bus so connected agents pick up the update immediately.

---

## Text-to-Speech (TTS)

Per-tenant TTS synthesis and configuration. Requires `RoleOperator` for synthesis/test endpoints and `RoleAdmin` plus tenant-admin access (a system owner, or a user ID with the `owner` or `admin` role in the tenant) for config endpoints.

### `POST /v1/tts/synthesize`

Convert text to audio using the configured TTS provider.

**Request body:**

```json
{
  "text": "Hello, world!",
  "provider": "openai",
  "voice_id": "alloy",
  "model_id": "tts-1"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `text` | string | Text to synthesize. Required. Max 500 characters. |
| `provider` | string | Override provider (`openai`, `elevenlabs`, `minimax`, `edge`, `gemini`). Optional — defaults to tenant-configured provider. |
| `voice_id` | string | Voice identifier. Optional. |
| `model_id` | string | Model identifier. Optional. |

**Response:** Raw audio bytes with `Content-Type` matching the provider's MIME type (e.g., `audio/mpeg`).

**Errors:** `400` text empty or exceeds limit · `404` no provider configured · `422` invalid model or params · `429` rate limited · `504` synthesis timeout

### `POST /v1/tts/test-connection`

Test connectivity to a TTS provider using supplied credentials (does not persist config). Supports the same provider set as synthesize. Pass `"***"` as `api_key` to re-test a previously saved key without retyping it.

**Request body:**

```json
{
  "provider": "openai",
  "api_key": "sk-...",
  "api_base": "",
  "voice_id": "alloy",
  "model_id": "tts-1",
  "group_id": "",
  "timeout_ms": 10000
}
```

| Field | Type | Description |
|-------|------|-------------|
| `provider` | string | Required. One of `openai`, `elevenlabs`, `minimax`, `edge`, `gemini`. |
| `api_key` | string | API key. Required for all providers except `edge`. Pass `"***"` to reuse a stored key. |
| `api_base` | string | Custom API base URL. Optional. |
| `voice_id` | string | Voice identifier. Optional. |
| `model_id` | string | Model identifier. Optional. |
| `group_id` | string | MiniMax group ID. Required for `minimax`. |
| `rate` | string | Speech rate (Edge TTS only). Optional. |
| `timeout_ms` | integer | Request timeout in ms. Optional (default: the tenant's `tts.timeout_ms`, otherwise 120 000). |
| `params` | object | Provider-specific params blob. Optional. |

**Response:**

```json
{
  "success": true,
  "provider": "openai",
  "latency_ms": 312
}
```

On failure: `{"success": false, "error": "..."}`

**Errors:** `400` missing required fields · `422` invalid voice/model/params · `504` test timeout · `502` upstream error

### `GET /v1/tts/capabilities`

Return the static capability catalog for every known TTS provider — independent of which providers are configured at runtime. Use this to render per-provider param editors before saving credentials.

**Response:**

```json
{
  "providers": [
    {
      "provider": "openai",
      "models": ["tts-1", "tts-1-hd"],
      "params": [
        { "key": "speed", "type": "range", "label": "Speed", "min": 0.25, "max": 4.0, "default": 1.0 }
      ]
    },
    ...
  ]
}
```

Each entry in `params` has: `key`, `label`, `type` (`range`|`number`|`integer`|`enum`|`boolean`|`string`|`text`), optional `min`/`max`/`step`/`default`, `enum` (list of `{value, label}` options, for `enum` params), and optional `depends_on` conditions.

**Auth:** `RoleOperator`

### `GET /v1/tts/config`

Return the current tenant's TTS configuration. API keys are masked as `"***"`. Requires `RoleAdmin`, tenant-admin access, and a valid tenant context.

**Response:**

```json
{
  "provider": "openai",
  "auto": "off",
  "mode": "final",
  "max_length": 1500,
  "timeout_ms": 30000,
  "openai": { "api_key": "***", "api_base": "", "voice": "alloy", "model": "tts-1" },
  "elevenlabs": { "api_key": "***", "voice_id": "", "model_id": "" },
  "edge": { "voice_id": "", "rate": "" },
  "minimax": { "api_key": "***", "group_id": "", "voice_id": "", "model_id": "" },
  "gemini": { "api_key": "***", "voice_id": "", "model_id": "" }
}
```

### `POST /v1/tts/config`

Save TTS configuration for the current tenant. Requires `RoleAdmin` and tenant-admin access.

**Request body:**

```json
{
  "provider": "openai",
  "auto": "off",
  "mode": "final",
  "max_length": 1500,
  "timeout_ms": 30000,
  "openai": {
    "api_key": "sk-...",
    "api_base": "",
    "voice": "alloy",
    "model": "tts-1",
    "params": {}
  },
  "gemini": {
    "api_key": "...",
    "voice_id": "Aoede",
    "model_id": "gemini-2.5-flash-preview-tts",
    "speakers": "[{\"speaker\":\"Speaker1\",\"voiceId\":\"Aoede\"}]"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `provider` | string | Active TTS provider slug. |
| `auto` | string | When replies are spoken: `off`, `always`, `inbound` (only when the user sent voice), or `tagged` (only replies containing `[[tts]]`). Not validated on save. |
| `mode` | string | Which replies are eligible: `final` (final replies only) or `all` (tool and block replies too). Not validated on save. |
| `max_length` | integer | Max characters per synthesis call. |
| `timeout_ms` | integer | Provider request timeout in ms. |
| `{provider}` | object | Per-provider config. `api_key: "***"` leaves stored key unchanged. |
| `{provider}.params` | object | Provider-specific params blob (validated against capability schema). |
| `gemini.speakers` | string | JSON-encoded list of `{speaker, voiceId}` objects for Gemini multi-speaker mode. |

**Response:** `{ "ok": true }`

---

## Voices

Voice list discovery for TTS providers with tenant-scoped caching. Supports ElevenLabs and MiniMax. Requires a configured API key for the requested provider in TTS config.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/voices` | List available voices (served from cache; fetches live on cache miss) |
| `POST` | `/v1/voices/refresh` | Invalidate the voice cache and re-fetch live voices. Requires admin role. |

**Query params (`GET /v1/voices`):**

| Param | Type | Description |
|-------|------|-------------|
| `provider` | string | Voice provider: `elevenlabs` (default) or `minimax`. |

> The cache is per tenant, not per provider. While one provider's voices are cached, a request for the other provider returns the cached list. To switch, call `POST /v1/voices/refresh?provider=...` first.

**`GET /v1/voices` response:**

```json
{
  "voices": [
    { "voice_id": "21m00Tcm4TlvDq8ikWAM", "name": "Rachel", "preview_url": "https://..." },
    ...
  ]
}
```

Returns `404` when no API key is configured for the requested provider. Returns `502` when the provider API call fails.

---

## Runtime & Packages

Manage system (apk), Python (pip), and Node (npm) packages. Requires authentication.

### `GET /v1/packages`

List all installed packages grouped by category (system, pip, npm).

### `POST /v1/packages/install`

Install a package. Requires **admin role** in **master scope**; so does uninstall.

```json
{ "package": "github-cli" }
```

Use prefix `"pip:pandas"` or `"npm:typescript"` to target a specific manager. Without prefix, defaults to system (apk).

### `POST /v1/packages/uninstall`

Same format as install.

### `GET /v1/packages/runtimes`

Check if Python and Node runtimes are available.

```json
{
  "runtimes": [
    { "name": "python3", "available": true, "version": "Python 3.12.8" },
    { "name": "pip3", "available": true, "version": "pip 24.3.1" },
    { "name": "node", "available": true, "version": "v22.12.0" },
    { "name": "npm", "available": false },
    { "name": "pkg-helper", "available": true, "version": "socket" },
    { "name": "github-bin", "available": false }
  ],
  "ready": true
}
```

`ready` is `true` when `python3` and `pip3` are both available.

### `GET /v1/packages/github-releases`

List GitHub releases for a repository (used by the package picker UI). Auth: viewer+.

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `repo` | string | Repository in `owner/repo` format. Required. |
| `limit` | integer | Max releases to return (1–50, default 10). |

**Response:**

```json
{
  "releases": [
    {
      "tag": "v2.40.1",
      "name": "GitHub CLI 2.40.1",
      "published_at": "2024-01-15T12:00:00Z",
      "prerelease": false,
      "matching_assets": [{ "name": "gh_2.40.1_linux_amd64.tar.gz", "size_bytes": 10485760 }],
      "all_assets_count": 12
    }
  ]
}
```

`matching_assets` contains the asset matching the server's OS/arch (empty if no match). Draft releases are excluded.

### `GET /v1/shell-deny-groups`

List shell command deny groups (security policy).

### Package Updates

Watch and apply package updates across system / pip / npm registries. Read access requires viewer+; writes require admin role in master scope (admins of other tenants get `403`).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/packages/updates` | List pending updates discovered from each registry |
| `POST` | `/v1/packages/updates/refresh` | Force-refresh the update registry cache |
| `POST` | `/v1/packages/update` | Apply a single update — body `{ "package": "pip:pandas" }` |
| `POST` | `/v1/packages/updates/apply-all` | Apply every pending update, or only those listed in the optional `packages` array. Blocks until done, then returns `{succeeded, failed, durationMs}` |

Updates emit `package.update.checked`, `package.update.started`, `package.update.succeeded`, and `package.update.failed` events on the bus.

---

## Storage

Workspace file management.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/storage/files` | List files with depth limiting |
| `GET` | `/v1/storage/files/{path...}` | Read file (JSON or raw) |
| `POST` | `/v1/storage/files` | Upload file to workspace (admin) |
| `DELETE` | `/v1/storage/files/{path...}` | Delete file/directory |
| `PUT` | `/v1/storage/move` | Move/rename a file or directory (admin) |
| `GET` | `/v1/storage/size` | Stream storage size (SSE, cached 60 min) |

`?raw=true` — serve native MIME type. `?depth=N` — limit traversal depth.

---

## Media

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/media/upload` | Upload file (multipart, 50 MB limit) |
| `GET` | `/v1/media/{id}` | Serve media by ID with caching |

Auth via Bearer token, or a short-lived signed file token in the `?ft=` query param (for `<img>` and `<audio>` tags). GoClaw adds `?ft=` to the media URLs it returns; never put the gateway token in a URL.

---

## Files

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/files/{path...}` | Serve workspace file by path |
| `POST` | `/v1/files/sign` | Generate signed URL for file access |

**Query parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `download` | `bool` | When `true`, forces `Content-Disposition: attachment` (browser download instead of inline display) |

---

## API Keys

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/api-keys` | List all API keys (masked) |
| `POST` | `/v1/api-keys` | Create API key (returns raw key once) |
| `POST` | `/v1/api-keys/{id}/revoke` | Revoke API key |

### Create Request

```json
{
  "name": "ci-deploy",
  "scopes": ["operator.read", "operator.write"],
  "expires_in": 2592000
}
```

The `key` field is only returned in the create response. Subsequent calls show only the `prefix`.

---

## OAuth

### Per-Provider ChatGPT/Codex OAuth

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/auth/chatgpt/{provider}/status` | Check OAuth status for a provider |
| `GET` | `/v1/auth/chatgpt/{provider}/quota` | Fetch Codex/OpenAI quota state |
| `POST` | `/v1/auth/chatgpt/{provider}/start` | Start OAuth flow for a provider |
| `POST` | `/v1/auth/chatgpt/{provider}/callback` | Manual callback handler |
| `POST` | `/v1/auth/chatgpt/{provider}/logout` | Revoke OAuth token for a provider |

### Legacy OpenAI Aliases

Compatibility aliases for the default `openai-codex` provider:

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/auth/openai/status` | Check OpenAI OAuth status |
| `GET` | `/v1/auth/openai/quota` | Fetch quota state |
| `POST` | `/v1/auth/openai/start` | Initiate OAuth flow |
| `POST` | `/v1/auth/openai/callback` | Handle OAuth callback manually |
| `POST` | `/v1/auth/openai/logout` | Remove stored OAuth tokens |

---

## Tenants

Multi-tenant management. Every endpoint requires a **system owner**; other admins get `403`.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/tenants` | List tenants |
| `POST` | `/v1/tenants` | Create tenant |
| `GET` | `/v1/tenants/{id}` | Get tenant |
| `PATCH` | `/v1/tenants/{id}` | Update tenant |
| `GET` | `/v1/tenants/{id}/users` | List tenant users |
| `POST` | `/v1/tenants/{id}/users` | Add user to tenant |
| `DELETE` | `/v1/tenants/{id}/users/{userId}` | Remove user from tenant |

---

## Backup & Restore

### System Backup (Admin)

Full system backup for disaster recovery. Requires a **system owner**. Preflight needs only the admin role.

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/system/backup` | Trigger system backup. Streams SSE progress; the `complete` event has the `download_url` for the archive |
| `GET` | `/v1/system/backup/preflight` | Check backup preconditions |
| `GET` | `/v1/system/backup/download/{token}` | Download backup archive by short-lived token |

### System Restore (Admin)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/system/restore` | Restore the system from a backup archive. Requires a system owner. |

### System Backup S3

Requires a system owner.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/system/backup/s3/config` | Get S3 backup configuration |
| `PUT` | `/v1/system/backup/s3/config` | Update S3 backup configuration |
| `GET` | `/v1/system/backup/s3/list` | List available S3 backup archives |
| `POST` | `/v1/system/backup/s3/upload` | Upload local backup to S3 |
| `POST` | `/v1/system/backup/s3/backup` | Trigger backup directly to S3 |

### Tenant Backup

Per-tenant backup and restore. Admin role required. Creating a backup also requires a system owner, or a user ID with the `owner` or `admin` role in that tenant; restore requires a system owner. Backup, preflight, and restore need a `tenant_id` or `tenant_slug` query param (`400` without one); restore with `mode=new` accepts only `tenant_slug`.

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/tenant/backup` | Trigger tenant backup. Streams SSE progress; the `complete` event has the `download_url` for the archive |
| `GET` | `/v1/tenant/backup/preflight` | Check tenant backup preconditions |
| `GET` | `/v1/tenant/backup/download/{token}` | Download tenant backup archive by short-lived token |
| `POST` | `/v1/tenant/restore` | Restore tenant from a backup archive |

---

## Activity & Audit

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/activity` | List activity audit logs (filterable) |
| `GET` | `/v1/activity/aggregate` | Aggregated activity counts grouped by a dimension |

### `GET /v1/activity/aggregate`

Return activity counts grouped by a dimension instead of raw rows. Non-admin callers are scoped to their own actor ID; grouping by `actor_id` requires admin role.

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `group_by` | string | Grouping dimension — e.g. `action`, `entity_type`, `actor_type`, `actor_id` (admin only) |
| `actor_type` | string | Filter by actor type |
| `actor_id` | string | Filter by actor ID |
| `action` | string | Filter by action |
| `entity_type` | string | Filter by entity type |
| `entity_id` | string | Filter by entity ID |
| `from` | RFC 3339 | Start of time window |
| `to` | RFC 3339 | End of time window (must be after `from`) |
| `limit` | integer | Max groups returned |

---

## Runtime Logs

Aggregated view of the in-memory runtime log buffer. Requires **admin role**.

### `GET /v1/logs/runtime/aggregate`

Return runtime log counts grouped by `level` or `source`.

```bash
curl "http://localhost:18790/v1/logs/runtime/aggregate?group_by=level" \
  -H "Authorization: Bearer TOKEN"
```

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `group_by` | string | `level` (default) or `source` |
| `level` | string | Filter by log level |
| `source` | string | Filter by log source |
| `from` | RFC 3339 | Only count entries after this time |

> Live tailing of server logs is available over WebSocket via `logs.tail` — see [WebSocket Protocol](/websocket-protocol#logs).

---

## System Configs

Per-tenant key-value configuration store. Read access for all authenticated users; write access requires admin role.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/system-configs` | List all config entries for current tenant |
| `GET` | `/v1/system-configs/{key}` | Get a single config value by key |
| `PUT` | `/v1/system-configs/{key}` | Set a config value (admin only) |
| `DELETE` | `/v1/system-configs/{key}` | Delete a config entry (admin only) |

---

## Edition

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/edition` | Get current edition info and feature limits |

---

## MCP Bridge

Exposes GoClaw tools to Claude CLI via streamable HTTP at `/mcp/bridge`. Only listens on localhost. Protected by gateway token with HMAC-signed context headers.

| Header | Purpose |
|--------|---------|
| `X-Agent-ID` | Agent context for tool execution |
| `X-User-ID` | User context |
| `X-Channel` | Channel routing |
| `X-Chat-ID` | Chat routing |
| `X-Peer-Kind` | `direct` or `group` |
| `X-Bridge-Sig` | HMAC signature over all context fields |

---

## Workstations

> **Standard edition only.** The routes are not registered on Lite, so requests return `404`. Requires admin role plus tenant-admin access (a system owner, or a user ID with the `owner` or `admin` role in the tenant).

Workstations are remote execution endpoints (SSH or Docker) that agents can target for sandboxed command execution. Each workstation has an allowlist of permitted command patterns and a tamper-evident activity audit log.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/workstations` | List workstations for the current tenant |
| `POST` | `/v1/workstations` | Create a workstation |
| `GET` | `/v1/workstations/{id}` | Get a workstation by ID |
| `PUT` | `/v1/workstations/{id}` | Update a workstation. Body fields are snake_case here, such as `name`, `default_cwd`, or `active` |
| `DELETE` | `/v1/workstations/{id}` | Delete a workstation |
| `POST` | `/v1/workstations/{id}/test` | Not implemented: always returns `501` |
| `GET` | `/v1/workstations/{id}/permissions` | List allowlist patterns |
| `POST` | `/v1/workstations/{id}/permissions` | Add an allowlist pattern |
| `DELETE` | `/v1/workstations/{id}/permissions/{permId}` | Remove a pattern |
| `PUT` | `/v1/workstations/{id}/permissions/{permId}/toggle` | Enable/disable a pattern without deleting |
| `GET` | `/v1/workstations/{id}/activity` | List activity audit entries (filterable, paginated) |

**Create body:**

```json
{
  "workstationKey": "build-host",
  "name": "Build host",
  "backendType": "ssh",
  "metadata": {
    "host": "build.internal",
    "port": 22,
    "user": "claw",
    "privateKey": "-----BEGIN OPENSSH PRIVATE KEY-----\n..."
  },
  "defaultCwd": "/srv/builds",
  "defaultEnv": {"PATH": "/usr/local/bin:/usr/bin"}
}
```

| Field | Type | Description |
|-------|------|-------------|
| `workstationKey` | string | Stable client-facing key — unique per tenant |
| `name` | string | Display name |
| `backendType` | enum | `ssh` or `docker` (DB CHECK constraint) |
| `metadata` | object | Backend-specific connection config — encrypted at rest. For `ssh`: `host`, `user`, optional `port`, and either `privateKey` (inline PEM) or `password` |
| `defaultCwd` | string | Default working directory for exec calls |
| `defaultEnv` | object | Env vars merged into every exec — encrypted at rest |

New workstations are always created active.

**Activity log entries:**

| Field | Type | Description |
|-------|------|-------------|
| `action` | enum | `exec` (ran) or `deny` (rejected by allowlist) |
| `cmd_hash` | string | SHA-256 of the full command line |
| `cmd_preview` | string | First 200 bytes of the command (truncated, no secrets) |
| `exit_code` | integer | Process exit code (nullable for `deny`) |
| `duration_ms` | integer | Wall time (nullable for `deny`) |
| `agent_id` | UUID | Agent that initiated the call |

> Within a tenant, each workstation allows 30 commands per minute per agent and 300 commands per hour in total. Workstation backends also obey the global shell deny-groups list.

---

## Webhooks

Two surfaces:

1. **Inbound webhook endpoints** — receive requests from external systems and route them through agents or channels. They do not use the gateway token. Callers authenticate with the webhook's own secret, either as `Authorization: Bearer wh_...` (rejected when `require_hmac` is `true`) or by signing the request with `X-GoClaw-Signature` (HMAC-SHA256). An IP allowlist and a `localhost_only` gate are optional.
2. **Webhook administration** — CRUD over the webhook registry. Requires admin role plus tenant-admin access.

> Inbound webhooks require `GOCLAW_ENCRYPTION_KEY` to be set so secrets can be stored encrypted at rest. See [Environment Variables](environment-variables.md#secrets).

### Inbound Receivers

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/webhooks/llm` | LLM-kind webhook entrypoint (runs the configured agent). Body: `input` (string or `[{role, content}]` array, required), `session_key`, `user_id`, `model`, `mode`, `callback_url`, `metadata` |
| `POST` | `/v1/webhooks/message` | Message-kind webhook entrypoint (delivers to a channel/chat) |

HMAC-signed requests to either receiver use these headers:

| Header | Purpose |
|--------|---------|
| `X-Webhook-Id` | Webhook UUID |
| `X-GoClaw-Signature` | `t=<unix_seconds>,v1=<hex>`, where `v1` is the HMAC-SHA256 of `{unix_seconds}.{raw body}` using the webhook's signing key (≤ 5 min skew) |
| `Idempotency-Key` | Optional — dedupes repeated deliveries (TTL stored in `webhook_calls`) |

For `llm`, `mode` in the JSON body selects `sync` (default) or `async`; supplying `callback_url` also makes the call async. `message` calls are always synchronous. See [Webhooks](/webhooks) for signing examples.

### Webhook Administration

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/webhooks` | List webhooks for the current tenant |
| `POST` | `/v1/webhooks` | Create a webhook — response includes one-time `secret` + `hmac_signing_key` |
| `GET` | `/v1/webhooks/{id}` | Get a webhook (`secret` is never returned again after creation) |
| `PATCH` | `/v1/webhooks/{id}` | Update mutable fields (scopes, rate limits, allowlist, flags) |
| `POST` | `/v1/webhooks/{id}/rotate` | Rotate signing key — returns the new secret once |
| `DELETE` | `/v1/webhooks/{id}` | Revoke a webhook (soft-delete; sets `revoked=true`) |

**Create body:**

```json
{
  "name": "Datadog incidents",
  "kind": "message",
  "agent_id": "uuid (used by kind=llm)",
  "channel_id": "uuid (optional, used by kind=message)",
  "scopes": ["chat.send"],
  "rate_limit_per_min": 60,
  "ip_allowlist": ["10.0.0.0/8", "203.0.113.42"],
  "require_hmac": true,
  "localhost_only": false
}
```

| Field | Type | Description |
|-------|------|-------------|
| `kind` | enum | `llm` or `message` (DB CHECK constraint) |
| `agent_id` | UUID | Agent that an `llm` webhook runs. Not checked at creation, but calls to an `llm` webhook without it return `400`; ignored for `message` |
| `channel_id` | UUID | Optional. Pins a `message` webhook to one channel instance; without it, each request names the channel in `channel_name`. Ignored for `llm` |
| `scopes` | string[] | Permission scopes the inbound request can exercise (default minimal) |
| `rate_limit_per_min` | integer | Per-webhook rate limit (default tenant-wide cap) |
| `ip_allowlist` | string[] | CIDR or single-IP entries; empty = no IP restriction |
| `require_hmac` | boolean | Enforce HMAC signature and reject bearer auth (default `false`) |
| `localhost_only` | boolean | Reject non-loopback callers (Lite edition forces `true`) |

**Create response** (`201 Created`):

```json
{
  "id": "uuid",
  "secret": "wh_...",
  "hmac_signing_key": "wh_... (same string as secret)",
  "secret_prefix": "wh_xxxxx",
  "kind": "message",
  "...": "..."
}
```

> `secret` and `hmac_signing_key` are returned **only on create and rotate**. Subsequent GETs expose only `secret_prefix` (the first 8 characters of the secret). The `webhook_calls` table records every delivery with `attempts`, `status` (`queued|running|done|failed|dead`), `mode` (`sync|async`), `delivery_id`, and an optional `lease_token` for async lease-based dispatch.

---

## Gateway Self-Upgrade

Admin-only self-upgrade flow that downloads a signed release archive and restarts the gateway process in-place.

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/system/gateway/upgrade` | Trigger an upgrade — body `{ "tag": "v3.12.0" }` or `{ "tag": "latest" }`. `tag` is required |
| `GET` | `/v1/system/gateway/upgrade/status` | Poll upgrade progress (`idle | downloading | verifying | applying | restarting | done | failed`) |

Both endpoints require admin role in master scope and an `X-GoClaw-Upgrade-Token` header that matches the gateway's `GOCLAW_UPGRADE_TRIGGER_TOKEN` environment variable. If that variable is not set, they return `503`.

> Upgrade is a one-way operation; restore from backup if a release proves bad. The endpoint refuses to run when the gateway is launched without write access to its own binary.

---

## System

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check (no auth) |
| `GET` | `/v1/openapi.json` | OpenAPI 3.0 spec |
| `GET` | `/docs` | Swagger UI |

---

## Common Response Shapes

**Success:**
```json
{ "id": "uuid", "name": "...", ... }
```

**Error:**
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "agent not found: researcher"
  }
}
```

Some endpoints return this structured envelope with `code` (machine-readable error type, such as `INVALID_REQUEST`, `UNAUTHORIZED`, `NOT_FOUND`, `ALREADY_EXISTS`, or `INTERNAL`) and `message` (human-readable, i18n-translated).

Many others, including authentication failures and the provider, skill, trace, MCP, package, and TTS endpoints, return a plain string instead:

```json
{ "error": "unauthorized" }
```

Rely on the HTTP status code first, and check whether `error` is an object or a string before reading `error.code`.

| Code | Meaning |
|------|---------|
| `200` | OK |
| `201` | Created |
| `400` | Bad request (invalid JSON, missing fields) |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not found |
| `409` | Conflict (duplicate name) |
| `429` | Rate limited |
| `500` | Internal server error |

Error messages are localized based on the `Accept-Language` header.

---

## WebSocket-Only Endpoints

The following are **only available via WebSocket RPC**, not HTTP:

- **Sessions:** Preview, patch, delete, reset, compact (`sessions.*`); listing, branching, and history reads are [available over HTTP](#sessions)
- **Cron jobs:** List, create, update, delete, toggle, status, run, runs (`cron.*`)
- **Config management:** Get, apply, patch, schema (`config.*`)
- **Config permissions:** List, check, grant, revoke (`config.permissions.*`)
- **Workstation links:** Link and unlink agents (`workstations.linkAgent`, `workstations.unlinkAgent`); everything else is [available over HTTP](#workstations)
- **Send messages:** Send to channels (`send`)
- **Chat:** Send, history, abort, inject, session status (`chat.*`)
- **Heartbeat:** Get, set, toggle, test, logs, checklist, targets (`heartbeat.*`)
- **Device pairing:** Request, approve, deny, list, revoke (`device.pair.*`)
- **Exec approvals:** List, approve, deny (`exec.approval.*`)
- **Logs:** Tail server logs (`logs.tail`)

> See [WebSocket Protocol](/websocket-protocol) for full method reference and frame format.

---

## What's Next

- [WebSocket Protocol](/websocket-protocol) — real-time RPC for chat and agent events
- [Config Reference](/config-reference) — full `config.json` schema
- [Database Schema](/database-schema) — table definitions and relationships

<!-- goclaw-source: cc510d92 | updated: 2026-08-09 -->
