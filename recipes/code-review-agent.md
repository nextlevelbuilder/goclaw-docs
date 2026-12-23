# Code Review Agent

> An agent that reviews code using a Docker sandbox to run linters and tests.

## Overview

This recipe creates a code review agent that can read files, and run linters and tests inside a Docker sandbox. The sandbox runs the agent's shell commands and file tools in a container instead of on the host.

**Prerequisites:** A working gateway, Docker installed and running on the gateway host.

## Step 1: Build the sandbox image

GoClaw's sandbox uses a Docker container. Build the default image or use any existing one:

```bash
# Use the default image name expected by GoClaw
docker build -t goclaw-sandbox:bookworm-slim - <<'EOF'
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y \
    git curl wget jq \
    python3 python3-pip nodejs npm \
    && rm -rf /var/lib/apt/lists/*
# Add your language runtimes and linters here
RUN npm install -g eslint typescript
RUN pip3 install ruff pyflakes --break-system-packages
EOF
```

## Step 2: Create the code review agent

You can create the agent via **Dashboard → Agents → Create Agent** (key: `code-reviewer`, type: Predefined, paste the description below), or via the API:

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "code-reviewer",
    "display_name": "Code Reviewer",
    "agent_type": "predefined",
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "agent_description": "Expert code reviewer. Reads code, runs linters and tests in a sandbox, identifies bugs, security issues, and style problems. Gives actionable, prioritized feedback. Explains the why behind each suggestion."
  }'
```

## Step 3: Enable the sandbox

Add sandbox config to `config.json` under `agents.defaults`. It applies to every agent on the gateway:

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "all",
        "image": "goclaw-sandbox:bookworm-slim",
        "workspace_access": "rw",
        "scope": "session",
        "memory_mb": 512,
        "cpus": 1.0,
        "timeout_sec": 120,
        "network_enabled": false,
        "read_only_root": true
      }
    }
  }
}
```

**Sandbox mode options:**
- `"off"` — no sandbox, exec runs on host (default)
- `"non-main"` — currently behaves like `"all"`
- `"all"` — all exec and file operations go through Docker

`network_enabled: false` prevents code from making outbound connections. `read_only_root: true` means only the mounted workspace is writable.

Restart the gateway after updating config. The startup log shows `sandbox enabled` when it is active. To use different sandbox settings for one agent, such as another image, keep this block and set them in that agent's **Advanced** dialog.

## Step 4: Tell the agent how to lint

The agent runs linters with the built-in `exec` tool, which goes through the sandbox. Go to **Dashboard → Agents → code-reviewer → Files tab → AGENTS.md** and add the commands to use:

```markdown
## Linting

Run linters with `exec`, on paths relative to the workspace:

- Python: `ruff check <file>`
- JavaScript/TypeScript: `eslint <file>`
```

List only linters that are installed in the sandbox image from Step 1.

## Step 5: Tell the agent how to run tests

Add the test commands to the same `AGENTS.md`:

```markdown
## Tests

Run tests with `exec` from the project directory, and keep the output short:

- Python: `python3 -m pytest -v --tb=short 2>&1 | head -100`
- JavaScript: `npx jest --no-coverage 2>&1 | head -100`
```

The test runners must be in the image or in the project itself, because `network_enabled: false` blocks downloads.

## Step 6: Write the agent's SOUL.md

Give the reviewer a clear review methodology. Go to **Dashboard → Agents → code-reviewer → Files tab → SOUL.md** and paste:

```markdown
# Code Reviewer SOUL

You are a thorough, pragmatic code reviewer. Your process:

1. **Read first** — understand what the code is trying to do before judging it
2. **Run tools** — lint the files, run tests if available
3. **Prioritize** — label findings as Critical / Major / Minor / Nitpick
4. **Be specific** — quote the problematic line, explain why it matters, suggest the fix
5. **Be kind** — acknowledge good decisions, not just problems

Never block on style alone. Focus on correctness, security, and maintainability.
```

<details>
<summary><strong>Via API</strong></summary>

Agent files are edited over WebSocket RPC. Connect to `ws://localhost:18790/ws`, authenticate, and send the file as one JSON string:

```json
{
  "type": "req",
  "id": "2",
  "method": "agents.files.set",
  "params": {
    "agentId": "code-reviewer",
    "name": "SOUL.md",
    "content": "# Code Reviewer SOUL\n\nYou are a thorough, pragmatic code reviewer. Your process:\n\n1. **Read first**\n2. **Run tools**\n3. **Prioritize**\n4. **Be specific**\n5. **Be kind**\n\nNever block on style alone. Focus on correctness, security, and maintainability."
  }
}
```

</details>

## Step 7: Test the agent

Ask the agent to review a small file. You can use the **Chat** page in the dashboard, or the API:

```bash
curl -X POST http://localhost:18790/v1/chat/completions \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "goclaw:code-reviewer",
    "messages": [
      {
        "role": "user",
        "content": "Save this code as review_me.py, run the linter on it, and report all issues: import os; password = \"hardcoded_secret\"; print(os.system(f\"echo {password}\"))"
      }
    ]
  }'
```

## How the sandbox works

```mermaid
flowchart LR
    AGENT["Agent decides\nto run linter"] --> TOOL["exec tool\ncalled by LLM"]
    TOOL --> SANDBOX["Docker container\ngoclaw-sandbox:bookworm-slim"]
    SANDBOX --> CMD["sh -c 'ruff check file.py'"]
    CMD --> OUTPUT["Stdout/stderr\ncaptured"]
    OUTPUT --> AGENT
```

All `exec`, `read_file`, `write_file`, `edit`, and `list_files` calls go through the container when `mode: "all"`. The workspace directory is bind-mounted at the configured `workspace_access` level.

## Alternative: ACP provider for external agents

If your code review workflow uses an external coding agent (Claude Code, Codex, Gemini CLI), you can configure an [ACP (Agent Client Protocol)](/provider-acp) provider instead of OpenRouter. ACP connects to external agents via JSON-RPC 2.0, letting them serve as the LLM backend for your code-reviewer agent.

## MCP tool performance

If your code-reviewer uses many MCP tools, GoClaw lazily activates deferred tools — they load on first call rather than at startup. This reduces initial overhead for agents with large MCP server configurations.

## Common Issues

| Problem | Solution |
|---------|----------|
| "sandbox: docker not found" | Ensure Docker is installed and the `docker` binary is on `PATH` for the gateway process. |
| Container starts but linter missing | Add your tools to the Docker image. Rebuild and restart the gateway. |
| Exec timeout | Increase `timeout_sec` in sandbox config. Default is 300s but complex test suites may need more. |
| Files not visible inside sandbox | Workspace is mounted at `workspace_access: "rw"`. Ensure files are written to the agent's workspace path. |

## What's Next

- [Multi-Channel Setup](/recipe-multi-channel) — expose this agent on Telegram and WebSocket
- [Team Chatbot](/recipe-team-chatbot) — add the reviewer as a specialist in a team
- [Tools Reference](/cli-commands) — full built-in tool list and policy options

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
