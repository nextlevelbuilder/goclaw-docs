# API Keys & RBAC

> Manage API keys with role-based access control for multi-user and programmatic access deployments.

## Overview

GoClaw uses a **5-layer permission system**. API keys and roles sit at layer 1 — gateway authentication. When a request arrives, GoClaw checks the `Authorization: Bearer <token>` header, resolves the token to a role, and enforces that role against the method being called.

> API keys and tenant RBAC are only the first layer. Agent-config permissions, group/channel scopes, and channel-context credentials are documented in the [Permission Matrix](/permission-matrix).

API keys resolve to one of three roles:

| Role | Level | Description |
|------|-------|-------------|
| `admin` | 3 | Full management access — can manage API keys, agents, teams, pairing, and everything below |
| `operator` | 2 | Read + write — can chat, manage sessions, crons, approvals, and request device pairing |
| `viewer` | 1 | Read-only — can list/get resources but cannot modify anything |

A fourth role, `owner`, sits above `admin`. Reading and changing the gateway config (`config.get`, `config.apply`, `config.patch`, `config.schema`) requires it. You get it by connecting with the gateway token and a user ID listed in `gateway.owner_ids` (`GOCLAW_OWNER_IDS`); when that list is empty, only the user ID `system` is an owner. An API key never resolves to `owner`.

Roles are **not set directly on an API key**. Instead, you assign **scopes** and GoClaw derives the effective role from those scopes at runtime.

---

## Scopes

| Scope | Grants |
|-------|--------|
| `operator.admin` | `admin` role — full management access including key management (not the owner-only `config.*` methods) |
| `operator.write` | `operator` role — write operations (chat, sessions, crons) |
| `operator.approvals` | `operator` role — exec approval accept/deny |
| `operator.pairing` | `operator` role — device pairing operations |
| `operator.read` | `viewer` role — read-only listing and fetching |
| `operator.provision` | `viewer` role — valid scope for tenant-provisioning integrations; combine it with `operator.admin` to call `tenants.create` and `tenants.users.add` |

**Role derivation (highest-privilege-wins)** via `RoleFromScopes()` in `permissions/policy.go`:

```
admin scope present              → RoleAdmin
write / approvals / pairing      → RoleOperator
read scope only                  → RoleViewer
default (no scopes)              → RoleViewer
```

A key can hold multiple scopes — the highest-privilege scope wins.

---

## Method Permissions

| Methods | Required role |
|---------|---------------|
| `config.get`, `config.apply`, `config.patch`, `config.schema`, `chat_behavior.preview` | owner |
| `tenants.*`, except `tenants.mine` | owner (`tenants.create` and `tenants.users.add` also accept an admin key that has `operator.provision`) |
| `api_keys.list`, `api_keys.create`, `api_keys.revoke` | admin |
| `config.permissions.*`, `config.defaults` | admin |
| `bitrix.portals.create`, `bitrix.portals.delete` | admin |
| `agents.create`, `agents.update`, `agents.delete` | admin |
| `agents.links.create`, `agents.links.update`, `agents.links.delete` | admin |
| `channels.instances.create`, `channels.instances.update`, `channels.instances.delete` | admin |
| `teams.create`, `teams.update`, `teams.delete`, `teams.members.*`, `teams.tasks.delete`, `teams.tasks.delete-bulk` | admin |
| `device.pair.approve`, `device.pair.deny`, `device.pair.list`, `device.pair.revoke` | admin |
| `skills.update`, `voices.refresh`, `logs.tail` | admin |
| `heartbeat.set`, `heartbeat.toggle`, `heartbeat.test`, `heartbeat.checklist.set` | admin |
| `hooks.create`, `hooks.update`, `hooks.delete`, `hooks.toggle` | admin |
| `workstations.*` | admin |
| `chat.send`, `chat.abort`, `chat.inject` | operator |
| `sessions.delete`, `sessions.reset`, `sessions.patch`, `sessions.compact` | operator |
| `cron.create`, `cron.update`, `cron.delete`, `cron.toggle`, `cron.run` | operator |
| `agents.files.set`, `hooks.test` | operator |
| `teams.tasks.create`, `teams.tasks.assign`, `teams.tasks.approve`, `teams.tasks.reject`, `teams.tasks.comment`, `teams.workspace.delete` | operator |
| `approvals.*`, `exec.approval.*` | operator |
| `device.pair.request` | operator |
| `send` | operator |
| Other read methods, such as `agents.list`, `sessions.list`, `teams.list` (non-admins see only teams they belong to), `cron.list` | viewer |

A method with no role assigned in the policy is refused for every role.

---

## Backward Compatibility

If `gateway.token` is empty (no gateway token configured), the gateway starts only when it is bound to a loopback host such as `127.0.0.1`, or when `GOCLAW_ALLOW_INSECURE_NO_AUTH=1` is set. In that local/dev mode, HTTP requests without credentials get `admin` access and WebSocket clients get `operator`. In any other setup the gateway refuses to start without a token. Once a token is set, all requests must provide valid credentials or they receive `401 Unauthorized`.

---

## Authentication

All API requests use HTTP Bearer token authentication:

```
Authorization: Bearer <your-api-key>
```

The gateway also accepts the static gateway token, set with `GOCLAW_GATEWAY_TOKEN` or `gateway.token`. That token gives the `admin` role, or `owner` when the request also carries a user ID listed in `gateway.owner_ids`. API keys are the recommended way to grant scoped, revocable access to external systems.

---

## Key Format

API keys follow the format `goclaw_` + 32 lowercase hex characters (16 random bytes, 128-bit entropy):

```
goclaw_a1b2c3d4e5f67890123456789abcdef0
```

The **display prefix** shown in list responses is the first 8 hex chars of the random part, without `goclaw_` (e.g., `a1b2c3d4`). This lets you identify a key in the UI without storing the secret.

**Show-once pattern:** the raw `key` field is returned only in the create response. All subsequent list/get calls return only `prefix`. Copy the key immediately after creation — it cannot be retrieved again.

---

## Creating an API Key

**Requires: admin role**

```bash
curl -X POST http://localhost:18790/v1/api-keys \
  -H "Authorization: Bearer <admin-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ci-pipeline",
    "scopes": ["operator.read", "operator.write"],
    "expires_in": 2592000
  }'
```

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Display name, max 100 characters |
| `scopes` | yes | One or more valid scope strings |
| `expires_in` | no | TTL in seconds; omit or set `null` for a non-expiring key |

Response (HTTP 201):

```json
{
  "id": "01944f3a-1234-7abc-8def-000000000001",
  "name": "ci-pipeline",
  "prefix": "a1b2c3d4",
  "key": "goclaw_a1b2c3d4e5f67890123456789abcdef0",
  "scopes": ["operator.read", "operator.write"],
  "expires_at": "2026-04-15T00:00:00Z",
  "created_at": "2026-03-16T10:00:00Z"
}
```

**The `key` field is shown only once.** Store it immediately — it cannot be retrieved again. Only the SHA-256 hash is kept in the database.

---

## Listing API Keys

**Requires: admin role**

```bash
curl http://localhost:18790/v1/api-keys \
  -H "Authorization: Bearer <admin-token>"
```

Response (HTTP 200):

```json
[
  {
    "id": "01944f3a-1234-7abc-8def-000000000001",
    "name": "ci-pipeline",
    "prefix": "a1b2c3d4",
    "scopes": ["operator.read", "operator.write"],
    "expires_at": "2026-04-15T00:00:00Z",
    "last_used_at": "2026-03-16T09:55:00Z",
    "revoked": false,
    "created_at": "2026-03-16T10:00:00Z"
  }
]
```

The `prefix` field (first 8 hex characters after `goclaw_`) lets you identify a key without storing the secret. The raw key is never returned after creation.

---

## Revoking an API Key

**Requires: admin role**

```bash
curl -X POST http://localhost:18790/v1/api-keys/<id>/revoke \
  -H "Authorization: Bearer <admin-token>"
```

Response (HTTP 200):

```json
{ "status": "revoked" }
```

Revocation takes effect immediately — the key is marked revoked in the database and the in-process cache is cleared via pubsub.

---

## WebSocket RPC Methods

API key management is also available over the WebSocket connection. All three methods require `operator.admin` scope.

### List keys

```json
{ "type": "req", "id": "1", "method": "api_keys.list" }
```

### Create a key

```json
{
  "type": "req",
  "id": "2",
  "method": "api_keys.create",
  "params": {
    "name": "dashboard-readonly",
    "scopes": ["operator.read"]
  }
}
```

### Revoke a key

```json
{
  "type": "req",
  "id": "3",
  "method": "api_keys.revoke",
  "params": { "id": "01944f3a-1234-7abc-8def-000000000001" }
}
```

---

## Security Details

### SHA-256 hashing

Raw API keys are never stored. On creation, GoClaw generates a random key, stores only its `SHA-256` hex digest, and returns the raw value once. Every inbound request is hashed before the database lookup.

### In-process cache with TTL

After the first lookup, the resolved key data and role are cached in memory for **5 minutes**. This eliminates repeated database round-trips on busy endpoints. The cache is keyed by hash — not the raw token.

### Negative cache

If an unknown token is presented (e.g., a typo or a revoked key that has since been evicted), GoClaw caches the miss as a **negative entry** to avoid hammering the database. The negative cache is capped at **10,000 entries** to prevent memory exhaustion from token-spraying attacks.

### Cache invalidation

When a key is created or revoked, a `cache.invalidate` event is broadcast on the internal message bus. All active HTTP handlers clear their caches immediately — no stale entries survive a revocation.

---

## Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| `403 Forbidden` on key management endpoints | Caller is authenticated but does not have the admin role | Use the gateway token or a key with `operator.admin` scope |
| `400 invalid scope: X` | Scope string is not recognised | Use only: `operator.admin`, `operator.read`, `operator.write`, `operator.approvals`, `operator.pairing`, `operator.provision` |
| `400 name is required` | `name` field missing or empty | Add `"name": "..."` to the request body |
| `400 scopes is required` | `scopes` array is empty or missing | Include at least one scope |
| Raw key lost after creation | Raw key is only returned once by design | Revoke the key and create a new one |
| `404` on revoke | Key ID is wrong or already revoked | Double-check the UUID from the list endpoint |

---

## What's Next

- [Permission Matrix](/permission-matrix) — agent-config permissions, group/channel scopes, and the full authorization-layer table
- [Authentication & OAuth](/authentication) — gateway token and OAuth flow
- [Exec Approval](/exec-approval) — require `operator.approvals` scope
- [Security Hardening](/deploy-security) — full 5-layer permission overview
- [CLI Credentials](./cli-credentials.md) — SecureCLI: inject credentials into CLI tools (gh, aws, gcloud) without exposing secrets to the agent

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
