# Agent Hooks

> Intercept, observe, or inject behavior at defined points in the agent loop — block unsafe tool calls, auto-audit after writes, inject session context, or notify on stop.

## Overview

GoClaw's hook system attaches lifecycle handlers to agent sessions. Each hook targets a specific **event**, runs a **handler** (shell command, HTTP webhook, LLM evaluator, or sandboxed script), and returns an **allow/block** decision for blocking events.

Hooks are stored in the `hooks` DB table and managed via the `hooks.*` WebSocket methods or the **Hooks** panel in the Web UI.

---

## Concepts

### Events

Seven lifecycle events fire during an agent session:

| Event | Blocking | When it fires |
|---|---|---|
| `session_start` | no | At the start of every agent run, that is, for each incoming message |
| `user_prompt_submit` | **yes** | Before the user's message enters the pipeline |
| `pre_tool_use` | **yes** | Before any tool call executes |
| `post_tool_use` | no | After a tool call completes |
| `stop` | no | The agent session terminates normally |
| `subagent_start` | **yes** | A sub-agent is spawned |
| `subagent_stop` | no | A sub-agent finishes |

**Blocking** events wait for the full hook chain to return an allow/block decision before the pipeline continues. Non-blocking events fire asynchronously for observation only.

### Handler Types

| Handler | Editions | Notes |
|---|---|---|
| `command` | Lite only | Local shell command; exit 2 → block, exit 0 → allow |
| `http` | Lite + Standard | POST to endpoint; JSON body → decision. SSRF-protected |
| `prompt` | Lite + Standard | LLM-based evaluation with structured tool-call output. Budget-bounded, requires `matcher` or `if_expr` |
| `script` | Lite + Standard | Sandboxed ES5.1 JavaScript that runs inside the gateway |

### Scopes

- **global** — applies to all tenants. Master scope required to create.
- **tenant** — applies to one tenant (any agent).
- **agent** — applies to a specific agent within a tenant.

`tenant` and `agent` hooks are rejected in the master tenant, which is the tenant a single-tenant install uses. Use `global` there.

Hooks resolve in priority order (highest first). A single `block` decision short-circuits the chain.

---

## Execution Flow

```mermaid
flowchart TD
    EVENT["Lifecycle event fires\ne.g. pre_tool_use"] --> RESOLVE["Dispatcher resolves hooks\nby scope + event + priority"]
    RESOLVE --> MATCH{"Matcher / if_expr\ncheck"}
    MATCH -->|no match| SKIP["Skip hook"]
    MATCH -->|matches| HANDLER["Run handler\n(command / http / prompt / script)"]
    HANDLER -->|allow| NEXT["Continue chain"]
    HANDLER -->|block| BLOCKED["Block operation\nFail-closed"]
    HANDLER -->|timeout| TIMEOUT_DECISION{"OnTimeout\npolicy"}
    TIMEOUT_DECISION -->|block| BLOCKED
    TIMEOUT_DECISION -->|allow| NEXT
    NEXT --> AUDIT["Write hook_executions row"]
```

---

## Handler Reference

### command

```json
{
  "handler_type": "command",
  "event": "pre_tool_use",
  "scope": "tenant",
  "config": {
    "command": "bash /path/to/script.sh",
    "allowed_env_vars": ["MY_VAR"]
  }
}
```

- **Stdin**: JSON-encoded event payload.
- **Exit 0**: allow (optional `{"continue": false}` → block).
- **Exit 2**: block.
- **Other non-zero**: error → fail-closed for blocking events.
- **Env allowlist**: only keys listed in `allowed_env_vars` are passed; prevents secret leakage.

### http

```json
{
  "handler_type": "http",
  "event": "user_prompt_submit",
  "scope": "tenant",
  "config": {
    "url": "https://example.com/webhook",
    "headers": { "Authorization": "<AES-encrypted>" }
  }
}
```

- Method: POST, body = event JSON.
- Authorization header values stored AES-256-GCM encrypted; decrypted at dispatch.
- 1 MiB response cap. Any failure (network error, 4xx, or 5xx) is retried once after 1 s; if the retry also fails, blocking events fail closed.
- Expected response body:
  ```json
  { "decision": "allow", "continue": true }
  ```
- `decision: "block"` blocks. Without a `decision`, `continue: false` blocks. Other fields are ignored, so an HTTP hook cannot change the input.
- Non-JSON 2xx → allow.

### prompt

```json
{
  "handler_type": "prompt",
  "event": "pre_tool_use",
  "scope": "tenant",
  "matcher": "^(exec|shell|write_file)$",
  "config": {
    "prompt_template": "Evaluate safety of this tool call.",
    "model": "haiku",
    "max_invocations_per_turn": 5
  }
}
```

- `prompt_template` — system-level instruction the evaluator receives.
- `matcher` or `if_expr` — required; prevents firing the LLM on every event.
- Evaluator MUST call a `decide(decision, reason, injection_detected, updated_input)` tool. Free-text responses fail-closed. `updated_input` is not applied: a prompt hook cannot change the input.
- Only `tool_input` reaches the evaluator (anti-injection sandboxing); raw user message is never included.

### script

```json
{
  "handler_type": "script",
  "event": "pre_tool_use",
  "scope": "tenant",
  "matcher": "^exec$",
  "config": {
    "source": "function handle(event) { if (/rm -rf/.test(event.toolInput.command || '')) { return { decision: 'block', reason: 'destructive command' }; } return { decision: 'allow' }; }"
  }
}
```

- `source` must define a `handle(event)` function that returns an object with a `decision`.
- Write ES5.1 JavaScript; newer syntax may not work. Modules, timers, network, and file access are not available.
- Only built-in script hooks can change the input. An `updatedInput` returned by your own script is dropped.

GoClaw ships one built-in script hook, `pii-redactor`, which masks email addresses and phone numbers in user messages and common tool inputs. It is disabled by default; turn it on from the **Hooks** panel.

---

## Matchers

| Field | Description |
|---|---|
| `matcher` | POSIX-ish regex applied to `tool_name`. Example: `^(exec|shell|write_file)$` |
| `if_expr` | [cel-go](https://github.com/google/cel-go) expression over `{tool_name, tool_input, depth}`. Example: `tool_name == "exec" && size(tool_input.command) > 80` |

Both optional for `command`/`http`/`script`. At least one required for `prompt`.

---

## Config Fields Reference

| Field | Type | Required | Description |
|---|---|---|---|
| `event` | string | yes | Lifecycle event name |
| `handler_type` | string | yes | `command`, `http`, `prompt`, or `script` |
| `scope` | string | yes | `global`, `tenant`, or `agent` |
| `name` | string | no | Human-readable label |
| `matcher` | string | no | Tool name regex filter |
| `if_expr` | string | no | CEL expression filter |
| `timeout_ms` | int | no | Per-hook timeout (default 5000, max 10000) |
| `on_timeout` | string | no | `block` (default) or `allow` |
| `priority` | int | no | Higher = runs first (default 0) |
| `enabled` | bool | no | Default false. Set `true` on `hooks.create`, or the hook is created disabled |
| `config` | object | yes | Handler-specific sub-config |
| `agent_ids` | array | no | Restrict to specific agent UUIDs (scope=agent) |

---

## Security Model

- **Edition gating**: `command` handler blocked on Standard at both config-time and dispatch-time (defense in depth).
- **Tenant isolation**: all reads/writes scope by `tenant_id` unless caller is in master scope. Global hooks use a sentinel tenant id.
- **SSRF protection**: HTTP handler validates URLs before request, pins resolved IP, blocks loopback/link-local/private ranges.
- **PII redaction**: audit rows mask emails and API tokens in error text and truncate it to 256 chars.
- **Fail-closed**: any unhandled error in a blocking event yields `block`. Timeouts respect `on_timeout` (default `block` for blocking events).
- **Circuit breaker**: 5 blocks/timeouts in a 1-minute rolling window (they need not be consecutive) auto-disable the hook (`enabled=false`).
- **Loop detection**: sub-agent hook chains bounded at depth 3.

---

## Safeguards Summary

| Safeguard | Default | Overridable per hook |
|---|---|---|
| Per-hook timeout | 5 s | yes (`timeout_ms`, max 10 s) |
| Chain budget | 10 s | no |
| Circuit threshold | 5 blocks/timeouts in 1 minute | no |
| Prompt per-turn cap | 5 invocations | yes (`max_invocations_per_turn`) |
| Prompt decision cache TTL | 60 s | no |
| Tenant monthly token budget | 1,000,000 tokens | seeded per tenant in `tenant_hook_budget` |

---

## Managing Hooks via WebSocket

All CRUD is available over the `hooks.*` WS methods (see [WebSocket Protocol](/websocket-protocol#hooks)).

**Create a hook:**
```json
{
  "type": "req", "id": "1", "method": "hooks.create",
  "params": {
    "event": "pre_tool_use",
    "handler_type": "http",
    "scope": "tenant",
    "name": "Safety webhook",
    "matcher": "^exec$",
    "enabled": true,
    "config": { "url": "https://safety.example.com/check" }
  }
}
```

Response:
```json
{ "type": "res", "id": "1", "ok": true, "payload": { "hookId": "uuid..." } }
```

**Toggle a hook on/off:**
```json
{ "type": "req", "id": "2", "method": "hooks.toggle",
  "params": { "hookId": "uuid...", "enabled": false } }
```

**Dry-run test (no audit row written):**
```json
{
  "type": "req", "id": "3", "method": "hooks.test",
  "params": {
    "config": { "event": "pre_tool_use", "handler_type": "command",
                "scope": "tenant", "config": { "command": "cat" } },
    "sampleEvent": { "toolName": "exec", "toolInput": { "command": "ls" } }
  }
}
```

---

## Web UI Walkthrough

Navigate to **Hooks** in the sidebar.

1. **Create** — pick event, handler type (`command` greyed out on Standard edition), scope, matcher, then fill the handler-specific sub-form.
2. **Test panel** — fires the hook with a sample event (`dryRun=true`, no audit row written). Shows the decision badge, duration, and any error.
3. **History tab** — currently always empty: `hooks.history` does not return executions yet. Query the `hook_executions` table directly to see past runs.
4. **Overview tab** — summary card with event, type, scope, matcher.

---

## Database Schema

Four tables store hooks and their activity:

**`hooks`** — hook definitions:

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | — |
| `tenant_id` | UUID FK | sentinel UUID for global scope |
| `event` | VARCHAR(32) | one of the 7 event names |
| `handler_type` | VARCHAR(16) | `command`, `http`, `prompt`, `script` |
| `scope` | VARCHAR(16) | `global`, `tenant`, `agent` |
| `config` | JSONB | handler sub-config |
| `matcher` | TEXT | tool name regex (optional) |
| `if_expr` | TEXT | CEL expression (optional) |
| `timeout_ms` | INT | default 5000 |
| `on_timeout` | VARCHAR(16) | `block` or `allow` |
| `priority` | INT | higher fires first |
| `enabled` | BOOL | circuit breaker writes false here |
| `version` | INT | increments on update; busts prompt cache |
| `source` | VARCHAR(16) | `ui`, `api`, `seed`, or `builtin` (only `enabled` can be changed) |

**`hook_agents`** — which agents an agent-scoped hook applies to: one row per `hook_id` and `agent_id` pair.

**`hook_executions`** — audit log:

| Column | Notes |
|---|---|
| `hook_id` | `ON DELETE SET NULL` — executions preserved after hook deletion |
| `dedup_key` | Unique index prevents double rows on retry |
| `error` | Truncated to 256 chars |
| `error_detail` | BYTEA, currently always empty |
| `metadata` | JSONB, currently always `{}` |

**`tenant_hook_budget`** — per-tenant monthly token limits (prompt handler only).

---

## Observability

Every hook execution writes a row to `hook_executions`. Hook executions do not appear as trace spans yet.

Slog keys:
- `security.hook.circuit_breaker` — breaker tripped.
- `security.hook.audit_write_failed` — audit row write error.
- `security.hook.loop_depth_exceeded` — `MaxLoopDepth` violation.
- `security.hook.prompt_parse_error` — evaluator returned malformed structured output.
- `security.hook.budget_deduct_failed` / `budget_precheck_failed` — budget store error.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| HTTP hook always returns `error` | SSRF block: the host resolves to a loopback, link-local, or private (RFC 1918) address | Use a URL that resolves to a public address |
| Prompt hook blocks everything | Evaluator returning free-text (no tool call) | Review `prompt_template`; keep it short + imperative |
| Hook stopped firing | Circuit breaker tripped (5 blocks/min) | Fix upstream cause, restart the gateway, then re-enable: `hooks.toggle { enabled: true }`. Without the restart, a re-enabled hook blocks every event of its type in its scope, even those its `matcher` would skip |
| UI `command` radio greyed out | Standard edition | Use `http` or `prompt`, or upgrade to Lite |
| Per-turn cap hit | `max_invocations_per_turn` too low | Raise in hook config; tighten `matcher` to reduce LLM calls |
| Budget exceeded | Tenant spent monthly token budget | Raise `tenant_hook_budget.budget_total` or wait for rollover |
| `handler_type, event, and scope are required` | Missing fields in create payload | Include all three required fields |

---

## Migration from Old Quality Gates

Prior to the hooks system, delegation quality gates were configured inline in the source agent's `other_config.quality_gates` array. That system supported only `delegation.completed` events and two handler types (`command`, `agent`).

The new hooks system replaces it with:

| Old | New |
|---|---|
| `other_config.quality_gates[].event: "delegation.completed"` | `subagent_stop` (non-blocking) or `subagent_start` (blocking) |
| `other_config.quality_gates[].type: "command"` | `handler_type: "command"` (Lite) or `handler_type: "http"` (Standard) |
| `other_config.quality_gates[].type: "agent"` | `handler_type: "prompt"` with an LLM evaluator |
| `block_on_failure: true` + `max_retries` | Built-in blocking semantics; no retry loop needed (block is immediate) |

No data migration required when upgrading from a pre-hooks release. The database migrations create all hook tables.

---

## What's Next

- [WebSocket Protocol](/websocket-protocol) — full `hooks.*` method reference
- [Exec Approval](/exec-approval) — human-in-the-loop approval for shell commands
- [Extended Thinking](/extended-thinking) — deeper reasoning before producing output

<!-- goclaw-source: hooks-rewrite | updated: 2026-04-17 -->
