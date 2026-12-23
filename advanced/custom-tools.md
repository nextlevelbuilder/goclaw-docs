# Custom Tools

> Give your agents new capabilities with MCP servers, skills, and command-line tools — no recompile needed.

## Overview

GoClaw has no separate registry or API for user-defined shell tools. You extend what an agent can do in one of three ways:

| You want to | Use | How the agent calls it |
|---|---|---|
| Expose your own typed tools or an external service | An [MCP server](/mcp-integration) | As native tools named `mcp_<prefix>__<tool>` |
| Package a procedure with optional scripts | A [skill](/skills) | Reads `SKILL.md`, then runs scripts with `exec` |
| Run a CLI that needs credentials (`gh`, `aws`, `kubectl`, …) | [CLI credentials](/cli-credentials) | Runs the command with `exec`; GoClaw injects the credentials |

For a one-off command that needs no secrets, the built-in `exec` tool is enough.

## Creating a Tool

### With an MCP server

Choose this when the agent should see a tool with its own name, description, and parameter schema. Any MCP server works, including a small script of your own. Add it to `config.json`:

```json
{
  "tools": {
    "mcp_servers": {
      "ops": {
        "transport": "stdio",
        "command": "python3",
        "args": ["/opt/mcp/ops_server.py"],
        "env": { "KUBECONFIG": "/opt/mcp/kubeconfig" },
        "tool_prefix": "ops",
        "timeout_sec": 120
      }
    }
  }
}
```

If the server exposes a tool called `deploy`, agents see it as `mcp_ops__deploy`. See [MCP Integration](/mcp-integration) for remote servers, per-agent grants, and registration from the Dashboard or API.

### With a skill

Choose this when the agent needs instructions as well as a command. A skill is a folder with a `SKILL.md` file and, optionally, scripts:

```
check-disk/
├── SKILL.md
└── scripts/
    └── check_disk.py
```

```markdown
---
name: Check Disk
description: Report disk usage for a directory on the server. Use when the user asks about free space.
---

Run `scripts/check_disk.py` from this skill's directory with `python3`.
Pass the directory the user asked about as the only argument.
```

ZIP the folder, upload it under **Skills → Upload**, and grant it to the agent. See [Skills](/skills).

## Security

Commands that an agent runs with `exec`, including skill scripts, go through the shell deny groups (destructive operations, data exfiltration, reverse shells, and more). See [Tools Overview](/tools-overview) for the full list, [Exec Approval](/exec-approval) to require human approval, and [Sandbox](/sandbox) to run commands inside Docker.

MCP servers run as their own processes, so the shell deny groups do not apply to what their tools do. Connect only servers you trust. For servers added through the Dashboard or API, use `tool_allow` and `tool_deny` to limit what each agent can call.

## Common Issues

| Issue | Cause | Fix |
|---|---|---|
| `mcp_…` tool not visible to agent | The server is not connected, or the agent has no grant for it | See [MCP Integration](/mcp-integration) |
| Agent does not use a skill | The description does not match the request, or the skill is not granted | Improve `description` in `SKILL.md`; grant the skill to the agent |
| Skill script is blocked | The command matches a deny pattern | Adjust the script, or change the agent's `shell_deny_groups` |
| Command times out | `exec` stops commands after 60 s by default | Raise `timeout_seconds` for the `exec` tool (max 3600) |

## Built-in Tool: send_file

The `send_file` tool delivers an existing file in the workspace as an attachment — it does **not** create or modify files, only deliver them.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `path` | Yes | File path (relative to workspace or absolute) |
| `caption` | No | Message to accompany the file |

**Example:** An agent has generated a report at `reports/summary.pdf` and then calls:

```json
{ "path": "reports/summary.pdf", "caption": "Here's this week's report" }
```

### DeliveredMedia Cross-Tool Dedup Contract

GoClaw maintains a `DeliveredMedia` tracker for the lifetime of an agent run. When the `message` tool sends `MEDIA:<path>`, that path is marked as delivered. If the agent subsequently calls `send_file` on the same path, the call returns an **error** saying that the file was already delivered in this turn — the file is not sent again.

This prevents duplicate delivery in the common pattern where an agent reflexively calls both `write_file(deliver=true)` (which auto-sends via `message`) and `send_file` on the same file.

> Source: `internal/tools/send_file.go`, `internal/tools/message.go`

---

## Built-in Vault Tools

GoClaw includes two built-in vault tools for knowledge management. They are available when the vault store is enabled.

| Tool | What it does |
|---|---|
| `vault_search` | Search vault documents, episodic memory, and the knowledge graph |
| `vault_read` | Read the full text of a vault document by the `doc_id` from `vault_search` results |

Links between documents are not created with a tool. Use `[[wikilinks]]` in the document text, or let the enrichment pipeline add semantic links. See [Knowledge Vault](/knowledge-vault).

## What's Next

- [MCP Integration](/mcp-integration) — connect external tool servers
- [Skills](/skills) — package instructions and scripts for your agents
- [Exec Approval](/exec-approval) — require human approval before commands run
- [Sandbox](/sandbox) — run commands inside Docker for extra isolation

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
