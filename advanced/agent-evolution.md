# Agent Evolution

> Let predefined agents refine their communication style and build reusable skills over time — automatically, with your consent.

## Overview

GoClaw includes three subsystems that allow predefined agents to evolve their behavior across conversations. All three are **opt-in** and **restricted to predefined agents** — open agents are not eligible.

| Subsystem | What it does | Config key |
|---|---|---|
| Self-Evolution | Agent refines its own tone/voice (SOUL.md) and domain expertise (CAPABILITIES.md) | `self_evolve` |
| Skill Learning Loop | Agent captures reusable workflows as skills | `skill_evolve` |
| Skill Management | Create, patch, delete, and grant skills | `skill_manage` tool |

Both `self_evolve` and `skill_evolve` are disabled by default. Enable them per-agent in **Agent Settings → Config tab**.

---

## Self-Evolution (SOUL.md + CAPABILITIES.md)

### What it does

When `self_evolve` is enabled, an agent can update two of its own context files during conversation:

- **`SOUL.md`** — to refine communication style (tone, voice, vocabulary, response style)
- **`CAPABILITIES.md`** — to refine domain expertise, technical skills, and specialized knowledge

There is no dedicated tool for this — the agent uses the standard `write_file` tool. A context file interceptor ensures only `SOUL.md` and `CAPABILITIES.md` are writable; `IDENTITY.md` and `AGENTS.md` remain locked regardless.

Changes happen incrementally. The agent is guided to update only when it notices clear patterns in user feedback — not on every turn.

### Enabling it

| Setting | Location | Default |
|---|---|---|
| `self_evolve` | Agent Settings → General tab → Self-Evolution toggle | `false` |

Only shown for predefined agents. The setting is stored in the `self_evolve` column of the `agents` table.

### What the agent can and cannot change

When `self_evolve=true`, GoClaw injects this guidance into the system prompt (~95 tokens per request):

```
## Self-Evolution

You may update SOUL.md to refine communication style (tone, voice, vocabulary, response style).
You may update CAPABILITIES.md to refine domain expertise, technical skills, and specialized knowledge.
MUST NOT change: name, identity, contact info, core purpose, IDENTITY.md, or AGENTS.md.
Make changes incrementally based on clear user feedback patterns.
```

> Source: `buildSelfEvolveSection()` in `internal/agent/systemprompt.go`.

### Security

| Layer | What it enforces |
|---|---|
| System prompt guidance | CAN/MUST NOT rules limit scope |
| Context file interceptor | Validates that only SOUL.md or CAPABILITIES.md is written |
| File locking | IDENTITY.md and AGENTS.md are always read-only |

---

## Skill Learning Loop

### What it does

When `skill_evolve` is enabled, GoClaw encourages agents to capture complex multi-step processes as reusable skills. The loop has two touch points:

1. **System prompt guidance** — a short Skill Creation section injected at the start of every request
2. **Postscript suggestion** — appended to the agent's final response when enough tool calls happened; requires explicit user consent

No skill is ever created without the user replying "save as skill". Replying "skip" does nothing.

### Enabling it

| Setting | Location | Default |
|---|---|---|
| `skill_evolve` | Agent Settings → Config tab → Skill Learning toggle | `false` |
| `skill_nudge_interval` | Config tab → interval input | `15` |

`skill_nudge_interval` is the minimum number of tool calls in a run before the postscript fires. A value of `0` or below falls back to the default of `15`; to make postscripts rarer, set a higher number.

Open agents always get `skill_evolve=false` regardless of the database setting — enforcement happens at the resolver level.

### How the loop flows

```
Admin enables skill_evolve
        ↓
System prompt includes Skill Creation guidance (every request)
        ↓
Agent processes request (think → act → observe)
        ↓
Agent completes task
        ↓
  totalToolCalls ≥ skill_nudge_interval?
    No  → Normal response
    Yes → Postscript appended: "Save as skill? or skip?"
              ↓
        User replies "skip"        → No action
        User replies "save as skill" → Agent calls skill_manage(create)
                                          ↓
                                      Skill created + auto-granted
                                          ↓
                                      Available on next turn
```

### System prompt guidance

When `skill_evolve=true` and the `skill_manage` tool is registered, GoClaw injects a short section like this (~70 tokens per request):

```
### Skill Creation

After complex tasks (5+ tool calls), create skills for repeatable multi-step processes.
Skip for one-time tasks, debugging, or simple tasks. Ask user before creating.
Use: `skill_manage(action="create|patch|delete", ...)`. Only manage your own skills.
```

### Budget nudges

Budget nudges are general wrap-up notices, not part of skill learning. GoClaw sends them to **every** agent, whether or not `skill_evolve` is on. Each one is added to the conversation as a user message, is saved to session history, and fires at most once per run.

**At 70% of iteration budget:**
```
[System] You have used 70% of your iteration budget. Start wrapping up your work.
```

**At 90% of iteration budget:**
```
[System] URGENT: You are at 90% of your iteration budget. Wrap up immediately — deliver final results now.
```

### Postscript suggestion

When `totalToolCalls >= skill_nudge_interval`, this text is appended to the agent's final response (~35 tokens, persisted in session):

```
---
_This task involved several steps. Want me to save the process as a
reusable skill? Reply "save as skill" or "skip"._
```

The postscript fires at most once per run. Subsequent runs reset the flag.

### Tool gating

When `skill_evolve=false`, the `skill_manage` tool is completely hidden from the LLM — filtered from tool definitions before they are sent to the provider, and excluded from tool names in system prompt construction. The agent has zero awareness of it.

---

## Skill Management

### skill_manage tool

The `skill_manage` tool is available to agents when `skill_evolve=true`. It supports three actions:

| Action | Required params | What it does |
|---|---|---|
| `create` | `content` | Creates a new skill from a SKILL.md content string |
| `patch` | `slug`, `find`, `replace` | Applies a find-and-replace patch to an existing skill |
| `delete` | `slug` | Soft-deletes a skill (moved to `.trash/`) |

**Full parameter reference:**

| Parameter | Type | Required for | Description |
|---|---|---|---|
| `action` | string | all | `create`, `patch`, or `delete` |
| `slug` | string | patch, delete | Unique skill identifier |
| `content` | string | create | Full SKILL.md including YAML frontmatter |
| `find` | string | patch | Exact text to find in current SKILL.md |
| `replace` | string | patch | Replacement text |
| `files` | object | optional (create, patch) | Companion text files keyed by relative path (e.g. `references/guide.md`). Each file is capped at **2 MB**; paths are validated (no `..`, absolute/Windows paths, null bytes, `SKILL.md` overwrite, dotfiles, or system artifacts) |
| `visibility` | string | optional (patch) | Metadata-only visibility change (`private` or `public`) — updates who can discover the skill without creating a new version when no `content`/`files` change |

**Example — creating a skill from conversation:**

```
skill_manage(
  action="create",
  content="---\nname: Deploy Checklist\ndescription: Steps to deploy the app safely.\n---\n\n## Steps\n1. Run tests\n2. Build image\n3. Push to registry\n4. Apply manifests\n5. Verify rollout"
)
```

**Example — patching an existing skill:**

```
skill_manage(
  action="patch",
  slug="deploy-checklist",
  find="5. Verify rollout",
  replace="5. Verify rollout\n6. Notify team in Slack"
)
```

**Example — deleting a skill:**

```
skill_manage(action="delete", slug="deploy-checklist")
```

**Example — creating a skill with a companion reference file:**

```
skill_manage(
  action="create",
  content="---\nname: Deploy Checklist\ndescription: Steps to deploy the app safely.\n---\n\n## Steps\nSee {baseDir}/references/runbook.md",
  files={"references/runbook.md": "# Runbook\n1. Run tests\n2. Build image\n3. Push to registry"}
)
```

### publish_skill tool

`publish_skill` is an alternative path that registers an entire local directory as a skill. It is a built-in tool toggle and is not gated by `skill_evolve`. Neither `publish_skill` nor `skill_manage` is available in the Lite edition.

```
publish_skill(path="./skills/my-skill")
```

The directory must contain a `SKILL.md` with a `name` in frontmatter. The skill starts with `private` visibility and is auto-granted to the calling agent. Use the Dashboard or API to grant it to other agents.

**Comparison:**

| | `skill_manage` | `publish_skill` |
|---|---|---|
| Input | Content string | Directory path |
| Files | SKILL.md plus direct text companion files (`files=...`); patch copies existing companions forward | Entire directory (scripts, assets, etc.) |
| Gated by | `skill_evolve` config | Built-in tool toggle (Standard edition) |
| Guidance | Injected via skill_evolve prompt | Uses `skill-creator` core skill |
| Auto-grant | Yes | Yes |

---

## Security

Every skill mutation passes through four layers before anything is written to disk.

### Layer 1 — Content Guard

Line-by-line regex scan of the SKILL.md content. Hard-reject on any match. 25 rules across 6 categories:

| Category | Examples |
|---|---|
| Destructive shell | `rm -rf /`, fork bomb, `dd of=/dev/`, `mkfs`, `shred` |
| Code injection | `base64 -d \| sh`, `eval $(...)`, `curl \| bash`, `python -c exec()` |
| Credential exfil | `/etc/passwd`, `.ssh/id_rsa`, `AWS_SECRET_ACCESS_KEY`, `GOCLAW_DB_URL` |
| Path traversal | `../../../` deep traversal |
| SQL injection | `DROP TABLE`, `TRUNCATE TABLE`, `DROP DATABASE` |
| Privilege escalation | `sudo`, world-writable `chmod`, `chown root` |

This is a defense-in-depth layer — not exhaustive. GoClaw's `exec` tool has its own runtime deny-list for shell commands.

### Layer 2 — Ownership Enforcement

Three-layer ownership check across all mutation paths:

| Layer | Check |
|---|---|
| `skill_manage` tool | `GetSkillOwnerIDBySlug(slug)` or the agent's `can_manage` grant before patch/delete |
| HTTP API | Admin role required for every skill write |
| WebSocket gateway | `skillOwnerGetter` interface + admin role bypass |

Skills are owned by the user they were created for, not by the agent. An agent can patch or delete a skill when it runs for the owner or when it has a `can_manage` grant on that skill. Creating or publishing a skill gives the calling agent a `can_manage` grant automatically. Admins can bypass ownership checks. System skills (`is_system=true`) cannot be modified through any path.

### Layer 3 — System Skill Guard

System skills are always read-only. Any attempt to patch or delete a skill with `is_system=true` is rejected before reaching the filesystem.

### Layer 4 — Filesystem Safety

| Protection | Detail |
|---|---|
| Symlink handling | Symlinks are skipped when skill files are copied |
| Path traversal | Rejects paths containing `..` segments |
| SKILL.md size limit | 100 KB max |
| Companion files size limit | 20 MB max total (scripts, assets) |
| Soft-delete | Files moved to `.trash/`, never hard-deleted |

---

## Versioning and Storage

Each create or patch produces a new immutable version directory. GoClaw always serves the highest-numbered version.

```
skills-store/
├── deploy-checklist/
│   ├── 1/
│   │   └── SKILL.md
│   └── 2/              ← patch created this version
│       └── SKILL.md
├── .trash/
│   └── old-skill.1710000000   ← soft-deleted
```

Concurrent version creation for the same skill is serialized via `pg_advisory_xact_lock` keyed on FNV-64a hash of the slug. Version numbers are computed inside the transaction using `COALESCE(MAX(version), 0) + 1`.

---

## Token Cost

| Component | When active | Approx tokens | Persisted? |
|---|---|---|---|
| Self-evolve section | `self_evolve=true` | ~95 | Every request |
| Skill creation guidance | `skill_evolve=true` | ~70 | Every request |
| `skill_manage` tool definition | `skill_evolve=true` | ~290 | Every request |
| Budget nudge 70% | iter ≥ 70% of max (all agents) | ~20 | Yes |
| Budget nudge 90% | iter ≥ 90% of max (all agents) | ~25 | Yes |
| Postscript | toolCalls ≥ interval | ~35 | Yes |

With both features enabled, the overhead is about 455 tokens per request plus the postscript. When both are disabled (the default), neither feature adds any tokens.

---

## v3: Evolution Metrics and Suggestion Engine

v3 adds automated, metrics-driven evolution for predefined agents. This operates separately from the manual skill learning loop above.

### How It Works

```
Metrics collected during agent runs (7-day rolling window)
    ↓
SuggestionEngine.Analyze() — runs four times a day
    ├─ LowRetrievalUsageRule  (usage rate < 0.2 over 50+ queries)
    ├─ ToolFailureRule         (success rate < 10% over 20+ calls)
    └─ RepeatedToolRule        (100+ calls in 7 days, success rate > 50%)
    ↓
Suggestion created with status "pending"
    ↓
Admin reviews → approve / reject
```

### Metric Types

| Type | What is tracked | Examples |
|------|----------------|---------|
| `tool` | Per-tool performance | call_count, success_rate, avg_duration_ms |
| `retrieval` | Knowledge retrieval quality | query_count, usage_rate, avg_score |

Metrics aggregate over 7-day rolling windows. At least 100 retrieval data points are required before a `threshold` suggestion can be applied.

### Suggestion Types

| Type | Trigger | Recommendation |
|------|---------|----------------|
| `threshold` | Less than 20% of retrieved results are used in replies, over at least 50 queries | Raise `retrieval_threshold` by 0.1 |
| `tool_order` | A tool succeeds in fewer than 10% of at least 20 calls | Disable or fix the tool |
| `skill_add` | A tool is called more than 100 times in 7 days with a success rate above 50% | Extract the workflow as a skill |

Only one pending suggestion of each type exists per agent and tool (or retrieval source) at a time (duplicate prevention).

What approving a suggestion does depends on its type:

- **`threshold`** — writes the new `retrieval_threshold` to the agent's `other_config`. Retrieval does not read this value yet, so search results do not change.
- **`tool_order`** — disables the tool for the **whole tenant**, not just for this agent.
- **`skill_add`** — creates a skill from the suggested draft.

### Auto-Adapt Guardrails

A `threshold` suggestion is applied when you approve it. Built-in guardrails prevent runaway parameter changes. They always use these values and cannot be configured:

| Guardrail | Default | Purpose |
|-----------|---------|---------|
| `max_delta_per_cycle` | 0.1 | Max parameter change per apply cycle |
| `min_data_points` | 100 | Minimum metrics required before applying |
| `rollback_on_drop_pct` | 20.0 | Auto-rollback if the usage rate drops >20% after apply (checked weekly, Sundays at 03:00) |
| `locked_params` | `[]` | Parameters that cannot be auto-changed |

Baseline parameter values are stored in the suggestion's `parameters._baseline` field for rollback.

### Evolution Cron

Analysis runs 1 minute after the gateway starts, then every day at 03:00, 09:00, 15:00, and 21:00 server time. The schedule is not configurable.

Two per-agent flags control it. Both are off by default, and both must be on for suggestions to appear:

| Flag | What it does |
|------|--------------|
| `self_evolution_metrics` | Collect tool and retrieval metrics |
| `self_evolution_suggestions` | Analyze the metrics and create suggestions |

```bash
# AGENT_ID is the agent's UUID
curl -X PATCH "http://localhost:18790/v1/agents/$AGENT_ID/v3-flags" \
  -H "Authorization: Bearer $GOCLAW_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"self_evolution_metrics": true, "self_evolution_suggestions": true}'
```

Set `self_evolution_metrics` to `false` to stop metrics collection for an agent.

### HTTP API

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/agents/{id}/evolution/metrics` | Query/aggregate metrics |
| `GET` | `/v1/agents/{id}/evolution/suggestions` | List suggestions |
| `PATCH` | `/v1/agents/{id}/evolution/suggestions/{sid}` | Set `status` to `approved`, `rejected`, or `rolled_back` |

Setting `rolled_back` only changes the suggestion's status; it does not restore the previous values. To undo an applied change, edit the agent or tool setting yourself. There are no WebSocket equivalents.

---

## Skill Self-Evolution (per-skill metrics)

This is a **separate subsystem** from the agent-level "v3 Evolution Metrics" above. Where agent-level evolution tunes an *agent's* parameters, skill self-evolution tracks how each **existing skill** performs over time and proposes improvements to that skill. It is also distinct from the `skill_evolve` learning loop, which teaches an agent *when* to create or patch reusable skills.

### Runtime recording

Usage is recorded automatically as agents use skills — there is **no public usage endpoint**:

- `use_skill` tool calls record tenant-scoped usage with status `succeeded` or `failed`, plus duration, session key, run/trace ID, agent ID, and user scope.
- Slash-command activation (`/<slug>` or `/use <skill>`) records a `started` event when it resolves to a skill.
- Usage writes are **internal only**. v1 intentionally has no public `POST /v1/skills/{id}/usage` endpoint, so clients cannot forge success rates.

### Persistent tables

| Table | Purpose |
|---|---|
| `skill_evolution_settings` | Per-tenant, per-skill `enabled` flag and `mode` |
| `skill_usage_metrics` | Runtime usage events and status counts |
| `skill_improvement_suggestions` | Skill-scoped suggestions with evidence and draft patches |
| `skill_versions` | Immutable applied-version records linked to changed files and the originating suggestion |

### Modes and statuses

| Field | Values | Notes |
|---|---|---|
| Settings `mode` | `suggest_only` (default), `auto_analyze` | The mode is stored but does not change behavior yet: `auto_analyze` generates no suggestions, and nothing is patched automatically |
| Usage `status` | `started`, `succeeded`, `failed`, `abandoned` | Recorded per skill invocation |
| Suggestion `status` | `pending`, `approved`, `rejected`, `applied` | Lifecycle of an improvement suggestion |

### Applying a suggestion

Suggestions are reviewed and applied by admins. Applying a suggestion to a **custom** skill:

1. Copies the current skill directory forward to the next version.
2. Validates the target path (same rules as `skill_manage` companion files).
3. Runs the SKILL.md content guard scanner when SKILL.md changes.
4. Updates the active skill and records a new `skill_versions` row.
5. Writes an activity log entry.

**System/bundled skill mutation is refused** — the apply path returns `403` for any skill with `is_system = true`, before touching the filesystem.

### Admin-gated surfaces

Viewer surfaces are sanitized. Failure evidence, draft patches, actor IDs, and activity details require **admin** visibility — non-admins see only aggregate, non-sensitive data.

### HTTP API

| Method | Path | Access |
|---|---|---|
| `GET` | `/v1/skills/{id}/evolution` | Read self-evolution settings |
| `PATCH` | `/v1/skills/{id}/evolution` | Set `enabled` / `mode` (tenant admin) |
| `GET` | `/v1/skills/{id}/metrics` | Usage metrics (total / started / succeeded / failed / abandoned / success rate) |
| `GET` | `/v1/skills/{id}/activity` | Recent self-evolution activity (admin only) |
| `GET` | `/v1/skills/{id}/evolution/suggestions` | List suggestions for the skill |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{sid}/approve` | Approve a suggestion (tenant admin) |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{sid}/reject` | Reject a suggestion (tenant admin) |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{sid}/apply` | Apply an approved suggestion (tenant admin) |

The matching CLI commands are `goclaw skills evolve`, `goclaw skills metrics`, `goclaw skills suggestions`, and `goclaw skills activity`. The Dashboard surfaces all of this in the skill detail's **Evolution** tab.

---

## Common Issues

| Issue | Cause | Fix |
|---|---|---|
| Self-Evolution toggle not visible | Agent is not predefined type | Self-evolution is only for predefined agents |
| Skill not saved after postscript | User did not reply "save as skill" | Postscript requires explicit consent — reply with exact phrase |
| `skill_manage` not available to agent | `skill_evolve=false` or agent is open type | Enable `skill_evolve` in Config tab; verify agent is predefined |
| Patch fails with "not owner" | The skill belongs to another user and the agent has no `can_manage` grant | Grant the agent `can_manage` on the skill, or patch it as the owner |
| Patch fails with "system skill" | Attempting to modify a built-in system skill | System skills are always read-only |
| Skill content rejected | Content matched a security rule in guard.go | Remove the flagged pattern; see Layer 1 categories above |
| Companion file rejected by `skill_manage` | Path uses `..`, an absolute/Windows path, a dotfile, or a system artifact; or the file exceeds 2 MB | Use a clean relative path under the skill root and keep each text file under 2 MB |
| Cannot apply a skill suggestion | Target is a system/bundled skill, or the suggestion is not yet `approved` | System skills are read-only; approve the suggestion first, then apply |
| Skill metrics show no data | No `use_skill`/slash-command activations recorded yet, or self-evolution disabled | Usage is recorded internally as agents use the skill; enable self-evolution in the skill's Evolution tab |

---

## What's Next

- [Skills](./skills.md) — skill format, hierarchy, and hot reload
- [Predefined Agents](../core-concepts/agents-explained.md) — how predefined agents differ from open agents

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
