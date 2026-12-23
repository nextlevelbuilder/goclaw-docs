# Skills

> Package reusable knowledge into Markdown files that agents find and read when a task calls for them.

## Overview

A skill is a directory containing a `SKILL.md` file. When an agent runs, GoClaw adds an `<available_skills>` list to the system prompt with the name, description (up to 200 characters), and file location of each skill the agent can access. The agent reads the full `SKILL.md` with `read_file` when a skill matches the task, so you do not have to repeat that knowledge in every conversation.

Skills are useful for encoding recurring procedures, tool usage guides, domain knowledge, or coding conventions that the agent should follow for a given kind of task. Write a clear `description`: it is what the agent uses to decide whether to read the skill.

## SKILL.md Format

Each skill lives in its own directory. The directory name is the skill's **slug** — the unique identifier used for filtering and search.

```
~/.goclaw/data/skills/
└── code-reviewer/
    └── SKILL.md
```

A `SKILL.md` file has an optional YAML frontmatter block followed by the skill content:

```markdown
---
name: Code Reviewer
description: Guidelines for reviewing pull requests — style, security, and performance checks.
---

## How to Review Code

When asked to review code, always check:
1. **Security** — SQL injection, XSS, hardcoded secrets
2. **Error handling** — all errors returned or logged
3. **Tests** — new logic has corresponding test coverage

Use `{baseDir}` to reference files alongside this SKILL.md:
- Checklist: {baseDir}/review-checklist.md
```

The `{baseDir}` placeholder stands for the skill directory. It is replaced with the absolute path when a skill is activated with a slash command. When the agent opens `SKILL.md` with `read_file`, it sees the placeholder as written.

> **Multiline blocks**: YAML frontmatter supports multiline strings for `description` using the `|` block scalar. This is useful for longer skill descriptions without hitting YAML line limits.

**Frontmatter fields:**

| Field | Description |
|---|---|
| `name` | Human-readable display name (defaults to directory name) |
| `description` | One-line summary used by `skill_search` to match queries |

## 6-Tier Hierarchy

GoClaw loads skills from six locations in priority order. A skill in a higher-priority location overrides one with the same slug from a lower one:

| Priority | Location | Source label |
|---|---|---|
| 1 (highest) | `<workspace>/skills/` | `workspace` |
| 2 | `<workspace>/.agents/skills/` | `agents-project` |
| 3 | `~/.agents/skills/` | `agents-personal` |
| 4 | `~/.goclaw/data/skills/` (or `GOCLAW_SKILLS_DIR`) | `global` |
| 5 | `~/.goclaw/data/skills-store/` (DB-seeded, versioned) | `managed` |
| 6 (lowest) | Built-in (bundled with binary) | `builtin` |

Both `~/.goclaw/data` paths follow the data directory (`GOCLAW_DATA_DIR`); in the Docker image it is `/app/data`. The Docker image also sets `GOCLAW_SKILLS_DIR`: `/app/data/skills` with the provided `docker-compose.yml`, `/app/skills` otherwise.

Skills uploaded via the Dashboard are stored in `~/.goclaw/data/skills-store/` using a versioned subdirectory structure (`<slug>/<version>/SKILL.md`). They act at the `managed` level — above builtin but below the four file-system tiers. The loader always serves the highest-numbered version for each slug.

**Precedence example:** if you have a `code-reviewer` skill in both `~/.goclaw/data/skills/` and `<workspace>/skills/`, the workspace version wins.

## Hot Reload

GoClaw watches all skill directories with `fsnotify`. When you create, modify, or delete a `SKILL.md`, changes are picked up within 500 ms — no restart required. The watcher bumps an internal version counter; agents compare their cached version on each request and reload skills if the counter changed.

```
# Drop a new skill in place — no restart needed
mkdir -p ~/.goclaw/data/skills/my-new-skill
printf -- '---\nname: My Skill\ndescription: Does something useful.\n---\n\n## Instructions\n...\n' \
  > ~/.goclaw/data/skills/my-new-skill/SKILL.md
```

> **Skills that exist only on disk are not listed in the system prompt.** The prompt lists only skills registered in the database that the agent can access. An agent can still reach a disk-only skill through `skill_search`, or you can activate it with a slash command. To have a skill listed in the prompt, upload it through the Dashboard and grant it to the agent.

## Slash Command Activation

Instead of waiting for the agent to discover a skill via `skill_search`, you can activate one explicitly by starting your chat message with a slash command. This is enabled by default.

```
/code-reviewer review this PR
/use sql-style format these queries
/list-skills
/help code-reviewer
```

**Supported forms:**

| Command | What it does |
|---|---|
| `/<skill-slug> <your request>` | Activates the skill by slug (or display name) and treats the rest of the message as the skill's input |
| `/use <skill> <request>` | Same as above, explicit verb form (`/activate` also works) |
| `/list-skills` | Asks the agent to list all available skills |
| `/help <skill>` | Asks the agent to explain a skill and how to use it |

When a skill is activated, GoClaw loads its `SKILL.md` into the current turn and scopes the agent to that skill for the request.

**Matching rules:**

- **Exact match** wins first — the slug or display name (case-insensitive) is matched directly. `/code-reviewer` matches the `code-reviewer` skill.
- **Partial (prefix) matching** is opt-in (off by default). When enabled, `/code` matches `code-reviewer` if it is the only prefix match.
- **Ambiguity guard** — if two skills tie on match strength (same-length match), the command is treated as *not matched* rather than guessing.

**No match:** if the requested skill is not found, GoClaw runs a fuzzy similarity search (edit-distance, up to 3 suggestions) and asks the agent to tell you the skill was not found and suggest the closest available skills. This suggestion behavior is on by default. If no similar skill exists, the message is treated as a normal prompt.

**Configuration** (all optional):

| Config key | Env / system config | Default | Effect |
|---|---|---|---|
| `skills.slash_commands.enabled` | `skills.slash_commands.enabled` | `true` | Master toggle |
| `skills.slash_commands.prefix` | `skills.slash_commands.prefix` | `/` | Single-character trigger prefix |
| `skills.slash_commands.partial_matching` | `skills.slash_commands.partial_matching` | `false` | Allow prefix matching |
| `skills.slash_commands.suggest_not_found` | `skills.slash_commands.suggest_not_found` | `true` | Suggest alternatives on no match |

> Messages that look like file paths (containing `/`, `\`, or `.` in the first token, e.g. `/etc/hosts`) are **not** treated as slash commands and pass through unchanged.

## Uploading via Dashboard

Go to **Skills → Upload** and drop a ZIP file. The ZIP can contain a **single skill** or **multiple skills** in one archive:

```
# Single skill — SKILL.md at root
my-skill.zip
└── SKILL.md

# Single skill — wrapped in one directory
my-skill.zip
└── code-reviewer/
    ├── SKILL.md
    └── review-checklist.md

# Multi-skill ZIP — multiple skills in one upload
skills-bundle.zip
└── skills/
    ├── code-reviewer/
    │   ├── SKILL.md
    │   └── metadata.json
    └── sql-style/
        ├── SKILL.md
        └── metadata.json
```

Uploaded skills are stored in a versioned subdirectory structure under the managed skills directory (`~/.goclaw/data/skills-store/` by default):

```
~/.goclaw/data/skills-store/<slug>/<version>/SKILL.md
```

Metadata (name, description, visibility, grants) lives in PostgreSQL; file content lives on disk. GoClaw always serves the highest-numbered version. Old versions are kept for rollback.

Skills uploaded via the Dashboard start with **internal** visibility — immediately accessible to any agent or user you grant access to.

### Upload Size Limit

Skill ZIP uploads (Dashboard and `POST /v1/skills/upload`) are capped by a configurable size limit. The default is **20 MB**, and the effective value is always clamped to the **1–500 MB** range.

The limit is resolved in this precedence order (highest first):

1. **Tenant override** — system config key `skills.max_upload_size_mb` (set per tenant)
2. **SKILL.md frontmatter** — a `max_upload_size_mb` field in the skill's frontmatter
3. **Gateway default** — `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` env var or `skills.max_upload_size_mb` in the config file (falls back to 20 MB)

```yaml
# Raise the limit for one skill via its SKILL.md frontmatter
---
name: large-skill
description: Ships large reference assets.
max_upload_size_mb: 100
---
```

```bash
# Set the gateway-wide default via environment variable
export GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB=128
```

Uploads exceeding the resolved limit are rejected with an error like `skill ZIP size 42.0 MB exceeds 20 MB limit`. This limit does not apply to `POST /v1/skills/import`, which has a fixed 500 MB limit.

## Importing via API

The `POST /v1/skills/import` endpoint accepts the **`tar.gz`** archive that [skill export](#selective-export--download) produces: one `skills/<slug>/` folder per skill, each with a `metadata.json` and a `SKILL.md`, plus an optional `grants.jsonl`. It does not accept ZIP files.

Import has these limits:

- Only `SKILL.md` is imported. Companion files such as scripts and references are dropped.
- A skill whose slug already exists is skipped; only its grants are applied.
- An imported skill is registered in the database, but its file is written outside the versioned folder layout, so agents do not load it.

To move working skills between gateways, export them with `format=zip` and upload the ZIP in the Dashboard instead.

**Standard import (JSON response):**

```bash
curl -X POST http://localhost:18790/v1/skills/import \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@skills-export.tar.gz"
```

Returns a `SkillsImportSummary` JSON object:

```json
{
  "skills_imported": 2,
  "skills_skipped": 0,
  "grants_applied": 3
}
```

**Streaming import with SSE progress (`?stream=true`):**

```bash
curl -X POST "http://localhost:18790/v1/skills/import?stream=true" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/event-stream" \
  -F "file=@skills-export.tar.gz"
```

With `?stream=true`, the server sends Server-Sent Events (SSE) as each skill is processed:

```
event: progress
data: {"phase":"skill","status":"running","detail":"code-reviewer"}

event: progress
data: {"phase":"skill","status":"done","detail":"code-reviewer"}

event: complete
data: {"skills_imported":2,"skills_skipped":0,"grants_applied":3}
```

**Hash-based idempotency:** The upload endpoint uses a SHA-256 hash of the `SKILL.md` content for deduplication. If the same `SKILL.md` content is uploaded again (even packaged in a different ZIP), no new version is created — the existing version is kept unchanged. Only changes to the actual `SKILL.md` content trigger a new version.

> **Inline companion files via `skill_manage`:** Agents with skill evolution enabled can also create small text companion files inline (no ZIP) by passing a `files` object to the `skill_manage` tool — keyed by relative path, e.g. `references/guide.md`. Each inline text file is capped at **2 MB**, and the path validator rejects absolute paths, Windows drive paths (`C:\...`), null bytes, `..` traversal, `SKILL.md` overwrites, dotfiles/dotdirs, and system artifacts (e.g. `.git`). See [Agent Evolution](agent-evolution.md) for details.

## Selective Export & Download

You can export skills as a `tar.gz` (the API default) or ZIP archive — either all skills or a hand-picked subset — from the Dashboard or the API.

**Preview before building** — `GET /v1/skills/export/preview` returns the counts that *would* be exported without building the archive, so the UI can show "N skills, M will be included" before you commit:

```bash
curl "http://localhost:18790/v1/skills/export/preview" \
  -H "Authorization: Bearer $TOKEN"
```

**Export selected skills** — pass specific skill IDs to export only those, plus an optional `include_system` flag to include bundled/system skills and `format` (`tar.gz` or `zip`):

```bash
# Export two specific skills, excluding system skills
curl "http://localhost:18790/v1/skills/export?ids=SKILL_ID_1,SKILL_ID_2&include_system=false&format=zip" \
  -H "Authorization: Bearer $TOKEN" -o skills-export.zip
```

For large exports, add `stream=true` to the export request. The server then builds the archive first and streams Server-Sent Events as it works. On completion it returns a `download_url` pointing at a one-time token endpoint:

```
event: complete
data: {"download_url":"/v1/export/download/TOKEN","file_name":"goclaw-skills-export-20260101-1200.zip"}
```

```bash
# Fetch the built archive with the returned token
curl "http://localhost:18790/v1/export/download/TOKEN" \
  -H "Authorization: Bearer $TOKEN" -o skills-export.zip
```

**Dashboard:** the **Skills** page has a bulk-select toolbar — check the skills you want, then **Export selected** to download just those.

## Access Mode & Effective Access

A skill's **access mode** is its [visibility level](#visibility-levels): the same setting, which controls how broadly the skill is reachable. Admins read and set it via the access endpoints:

| Method | Path | Description |
|---|---|---|
| `GET` | `/v1/skills/{id}/access` | Show the skill's visibility and grants |
| `PATCH` | `/v1/skills/{id}/access` | Set the access mode with `mode` or `visibility` (`private`, `internal`, or `public`) |
| `GET` | `/v1/skills/{id}/access/effective` | Explain effective access for one skill, given an agent and user |
| `GET` | `/v1/skills/access/effective` | Explain effective access across all skills for an agent and user |

```bash
# Set a skill's access mode to internal
curl -X PATCH "http://localhost:18790/v1/skills/{id}/access" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "internal"}'

# Explain why an agent/user can or cannot reach a skill
curl "http://localhost:18790/v1/skills/{id}/access/effective?agent_id=AGENT_UUID&user_id=user@example.com" \
  -H "Authorization: Bearer $TOKEN"
```

### Per-Skill Dependency Endpoints

In addition to the gateway-wide rescan, you can inspect and manage dependencies for a single skill:

| Method | Path | Description |
|---|---|---|
| `GET` | `/v1/skills/{id}/dependencies` | Current dependency status for the skill |
| `POST` | `/v1/skills/{id}/dependencies/scan` | Re-scan declared and detected dependencies |
| `POST` | `/v1/skills/{id}/dependencies/check` | Check whether each dependency resolves at runtime |
| `POST` | `/v1/skills/{id}/dependencies/install` | Install missing dependencies (master tenant) |

## Runtime Environment

Skills that use Python or Node.js run inside the GoClaw Docker container. The available runtimes and packages depend on the image variant.

### Pre-installed Packages

The `full` image variant (built with `ENABLE_FULL_SKILLS=true`) includes everything the bundled skills need:

| Category | Packages |
|---|---|
| Python | `pypdf`, `openpyxl`, `pandas`, `python-pptx`, `markitdown` |
| Node.js (global npm) | `docx`, `pptxgenjs` |
| System tools | `python3`, `nodejs`, `pandoc`, `gh` (GitHub CLI) |

The default `latest` image includes only `python3`, `pip`, and `edge-tts`; it has no Node.js, `pandoc`, or `gh`. The `base` variant has no runtimes. Install what is missing from the Dashboard's **Packages** page, or switch to the `full` variant.

### Writable Runtime Directories

GoClaw runs as the unprivileged `goclaw` user, so agents cannot write to system paths. Additional packages are installed to writable volume-backed directories:

```
/app/data/.runtime/
├── pip/         ← PIP_TARGET (Python packages)
├── pip-cache/   ← PIP_CACHE_DIR
└── npm-global/  ← NPM_CONFIG_PREFIX (Node.js packages)
```

Packages installed at runtime persist across tool calls within the same container lifecycle.

### Security Constraints

| Constraint | Detail |
|---|---|
| Unprivileged user | The gateway process runs as `goclaw` (UID 1000), not root |
| `/tmp` is `noexec` | Cannot execute binaries from tmpfs |
| `cap_drop: ALL` | Drops all capabilities, then adds back only `SETUID`, `SETGID`, and `CHOWN` for the entrypoint |
| `no-new-privileges` | No privilege escalation through setuid binaries |
| Exec deny patterns | Blocks `curl \| sh`, reverse shells, crypto miners |
| `.goclaw/` denied | Exec tool blocks access to `.goclaw/` except `.goclaw/skills-store/` |

### What Agents Can/Cannot Do

Agents **can**: run Python/Node scripts (when the image includes the runtime), request package installs via `pip3 install` or `npm install -g`, access files in `/app/workspace/` — including `.uploads/` for current user uploads and `.media/` for legacy media refs.

By default, each package install command waits up to 2 minutes for an admin to approve it. See [Tools Overview](/tools-overview) for the `package_install` deny group.

Agents **cannot**: write to system paths, execute binaries from `/tmp`, run blocked shell patterns (network tools, reverse shells).

## Bundled Skills

GoClaw ships seven core skills bundled inside the Docker image at `/app/bundled-skills/`. They are lowest priority — a skill with the same slug in one of the four file-system tiers overrides them. You cannot upload a skill that uses a bundled skill's slug; the upload is rejected with `409`.

| Skill | Purpose |
|---|---|
| `pdf` | Read, create, merge, split PDFs |
| `xlsx` | Read, create, edit spreadsheets |
| `docx` | Read, create, edit Word documents |
| `pptx` | Read, create, edit presentations |
| `skill-creator` | Create new skills |
| `workspace-organizing` | Keep agent workspaces tidy and discoverable — enforces a purpose-based folder convention and runs memory/Vault/knowledge-graph discovery before writing files to avoid duplicates |
| `goclaw` | Operate, inspect, administer, and debug a GoClaw gateway through the `goclaw` CLI/runtime — CLI discovery, gateway health/config diagnostics, agents, skills, MCP/tools, runtime packages, credentials, traces, sessions, channels, providers, and cron/jobs. Always inspects the live `goclaw --help` output first because command availability is version-dependent. |

Bundled skills are seeded into PostgreSQL on every gateway startup (hash-tracked, no re-import if unchanged). They are tagged `is_system = true` and `visibility = 'public'`.

### Dependency System

GoClaw auto-detects and installs missing skill dependencies:

1. **Scanner** — statically analyzes `scripts/` subdirectory for Python (`import X`, `from X import`) and Node.js (`require('X')`, `import from 'X'`) imports
2. **Checker** — verifies each import resolves at runtime via subprocess (`python3 -c "import X"` / `node -e "require.resolve('X')"`)
3. **Installer** — installs by prefix:

| Prefix | Effect |
|--------|--------|
| `pip:name` | `pip3 install` (Python package) |
| `npm:name` | `npm install -g` (Node.js package) |
| `system:name` | `apk add` via pkg-helper (system package) |
| `github:owner/repo[@tag]` | GitHub Releases installer — admin-only, SHA256-verified, ELF-validated. Binary lands in `/app/data/.runtime/bin/` (on `$PATH`). |

Example SKILL.md frontmatter using `github:`:

```yaml
---
name: my-skill
description: Does things using ripgrep and gh CLI.
deps:
  - github:BurntSushi/ripgrep@14.1.0
  - github:cli/cli@v2.40.0
  - pip:requests
---
```

The `github:` installer fetches the release from GitHub Releases, auto-selects the `linux` + arch-matching asset (amd64 / arm64), verifies SHA256 if the publisher ships `checksums.txt`, validates ELF magic bytes, and extracts to `/app/data/.runtime/bin/`. If no `@tag` is specified, the latest release is used.

Dep checks run in a background goroutine at startup (non-blocking). Skills with missing deps are archived automatically; they are re-activated after deps are installed. You can also trigger a rescan via **Skills → Rescan Deps** in the Dashboard or `POST /v1/skills/rescan-deps`.

## Built-in Skill Tools

GoClaw provides three built-in tools that agents use to discover and activate skills at runtime.

### skill_search

Agents search skills using `skill_search`. The search uses a **BM25 index** built from each skill's name and description, with optional hybrid search (BM25 + vector embeddings) when an embedding provider is configured.

```
# The agent calls this tool internally — you don't call it directly
skill_search(query="how to review a pull request", max_results=5)
```

The tool returns ranked results with name, description, location path, and score. After receiving results, the agent calls `use_skill` then `read_file` to load the skill content.

The index is rebuilt whenever the loader's version counter is bumped (i.e., after any hot-reload event or startup).

### use_skill

A lightweight observability marker tool. The agent calls `use_skill` before reading a skill's file, so skill activation is visible in traces and real-time events. It does not load any content itself.

```
use_skill(name="code-reviewer")
# then:
read_file(path="/path/to/code-reviewer/SKILL.md")
```

### publish_skill

Agents can register a local skill directory into the system database using `publish_skill`. The directory must contain a `SKILL.md` with a `name` in its frontmatter. The skill is automatically granted to the calling agent after publishing.

```
publish_skill(path="./skills/my-skill")
```

The skill is stored with `private` visibility and auto-granted to the calling agent. Admins can later grant it to other agents or promote visibility via the Dashboard or API.

## Granting Skills to Agents (Managed Mode)

Skills published via `publish_skill` start with **private** visibility. Skills uploaded via the Dashboard start with **internal** visibility. Either way, you must **grant** a skill to an agent before it appears in that agent's skill list.

### Via Dashboard

1. Go to **Skills** in the sidebar
2. Click the skill you want to grant
3. Under **Agent Grants**, select the agent and click **Grant**
4. The skill appears in that agent's skill list on the next request

To revoke, toggle off the agent in the grants list.

### Via API

Grant a skill to an agent:

```bash
curl -X POST http://localhost:18790/v1/skills/{id}/grants/agent \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "AGENT_UUID", "version": 1}'
```

To grant with manage rights (see [Agent-Manage Grants](#agent-manage-grants) below), add `"can_manage": true`:

```bash
curl -X POST http://localhost:18790/v1/skills/{id}/grants/agent \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "AGENT_UUID", "version": 1, "can_manage": true}'
```

List all agent grants for a skill:

```bash
curl http://localhost:18790/v1/skills/{id}/grants/agent \
  -H "Authorization: Bearer $TOKEN"
```

Response:

```json
{
  "grants": [
    {
      "agent_id": "019...",
      "agent_key": "my-agent",
      "display_name": "My Agent",
      "pinned_version": 1,
      "granted_by": "admin@example.com",
      "can_manage": false
    }
  ]
}
```

Revoke an agent grant:

```bash
curl -X DELETE http://localhost:18790/v1/skills/{id}/grants/agent/{agent_id} \
  -H "Authorization: Bearer $TOKEN"
```

Grant a skill to a specific user (so it appears in their agent sessions):

```bash
curl -X POST http://localhost:18790/v1/skills/{id}/grants/user \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "user@example.com"}'
```

Revoke a user grant:

```bash
curl -X DELETE http://localhost:18790/v1/skills/{id}/grants/user/{user_id} \
  -H "Authorization: Bearer $TOKEN"
```

### Agent-Manage Grants

The HTTP endpoints that edit or delete a skill (`PUT` and `DELETE /v1/skills/{id}`) require the admin role. Inside conversations, the `skill_manage` tool works on skills owned by the current user. The `can_manage` flag on `skill_agent_grants` lets you extend that to a specific agent, whoever owns the skill.

When `can_manage = true`, the grantee agent can use the `skill_manage` tool to:
- Publish new versions or change the visibility (`patch`)
- Delete the skill (`delete`)

The flag has no effect on the HTTP endpoints.

**Tenant scope enforcement** — both the skill and the agent must belong to the same tenant. Grant writes that cross tenant boundaries are rejected at the store layer (`verifySkillGrantScope`). A cleanup migration (`000067`) removes any pre-existing cross-tenant rows from earlier versions.

**Visibility auto-promotion** — granting a `private` skill to any agent automatically promotes it to `internal` so the grantee can access it. Revoking the last agent grant demotes it back to `private` atomically.

### Tenant-Scoped Grant Isolation

In multi-tenant deployments, skill grant operations are tenant-scoped:

- `POST /v1/skills/{id}/grants/agent` verifies that the target agent belongs to the same tenant as the skill. Cross-tenant grant attempts fail with `500` and an "agent not found" error, the same error as for an agent that does not exist.
- System skills (`is_system = true`) bypass tenant filtering — they are accessible to all tenants.
- `GET /v1/skills/{id}/grants/agent` returns only grants within the requesting tenant's scope.

### Visibility Levels

| Level | Who can access |
|---|---|
| `private` | Only the skill owner (uploader) |
| `internal` | Agents and users explicitly granted access |
| `public` | All agents and users |

## Examples

### Workspace-scoped SQL style guide

```
my-project/
└── skills/
    └── sql-style/
        └── SKILL.md
```

```markdown
---
name: SQL Style Guide
description: Team conventions for writing PostgreSQL queries in this project.
---

## SQL Conventions

- Use `$1, $2` positional parameters — never string interpolation
- Always use `RETURNING id` on INSERT
- Table and column names: snake_case
- Never use `SELECT *` in application queries
```

### Global "be concise" reminder

```
~/.goclaw/data/skills/
└── concise-responses/
    └── SKILL.md
```

```markdown
---
name: Concise Responses
description: Keep all responses short, bullet-pointed, and actionable.
---

Always:
- Lead with the answer, not the explanation
- Use bullet points for lists of 3 or more items
- Keep code examples under 20 lines
```

## Agent Injection Thresholds

GoClaw decides whether to list skills inline in the system prompt or fall back to `skill_search`:

| Condition | Mode |
|---|---|
| `≤ 60 skills` AND estimated tokens `≤ 3000` | **Inline** — the skill list (name, description, location) is added as XML to the system prompt |
| `> 60 skills` OR estimated tokens `> 3000` | **Search** — agent uses `skill_search` tool instead |

Token estimate: `(len(name) + len(description) + 10) / 4` per skill, where a description counts for at most 200 characters (up to ~60 tokens each).

Disabled skills (`enabled = false`) are excluded from both inline and search injection.

### Listing Archived Skills

Skills with missing dependencies are set to `status = 'archived'` and are still visible in the Dashboard. `GET /v1/skills` and the `skills.list` WebSocket RPC method return active and archived skills together, with `enabled`, `status`, and `missing_deps` fields for each skill. There is no server-side status filter; select the entries with `status = "archived"` yourself.

## Skill Evolution

When `skill_evolve` is enabled in agent config, agents gain a `skill_manage` tool that allows them to create, update, and version skills from within conversations — a learning loop where the agent improves its own knowledge base. When `skill_evolve` is **off** (the default), the `skill_manage` tool is hidden from the LLM's tool list entirely.

See [Agent Evolution](agent-evolution.md) for full details on the `skill_manage` tool and the evolution workflow.

## Common Issues

| Issue | Cause | Fix |
|---|---|---|
| Skill not appearing in agent | Wrong directory structure (SKILL.md not inside a subdirectory) | Ensure path is `<skills-dir>/<slug>/SKILL.md` |
| Skill works with `skill_search` but is not listed in the prompt | The skill exists only on disk | Upload it through the Dashboard and grant it to the agent |
| Changes not picked up | Watcher not started (non-Docker setups) | Restart GoClaw; verify `skills watcher started` in logs |
| Lower-priority skill used instead of yours | Name collision — slug exists at a higher tier | Use a unique slug, or place your skill at a higher-priority location |
| `skill_search` returns no results | Index not built yet (first request) or no description in frontmatter | Add a `description` to frontmatter; index rebuilds on next hot-reload |
| ZIP upload fails | No `SKILL.md` found in ZIP | Place `SKILL.md` at ZIP root, inside one top-level directory, or use the multi-skill `skills/<slug>/SKILL.md` layout |

## What's Next

- [MCP Integration](/mcp-integration) — connect external tool servers
- [Custom Tools](/custom-tools) — ways to add your own tools
- [Scheduling & Cron](/scheduling-cron) — run agents on a schedule

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
