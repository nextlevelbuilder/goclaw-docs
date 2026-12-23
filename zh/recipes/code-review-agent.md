> 翻译自 [English version](/recipe-code-review)

# 代码审查 Agent

> 使用 Docker 沙盒运行 linter 和测试的代码审查 agent。

## 概览

本教程创建一个可以读取文件、并在 Docker 沙盒内运行 linter 和测试的代码审查 agent。沙盒在容器中而非宿主机上运行 agent 的 shell 命令和文件工具。

**前提条件：** 已运行的 gateway，gateway 宿主机上已安装并运行 Docker。

## 第 1 步：构建沙盒镜像

GoClaw 的沙盒使用 Docker 容器。构建默认镜像或使用任何现有镜像：

```bash
# 使用 GoClaw 期望的默认镜像名
docker build -t goclaw-sandbox:bookworm-slim - <<'EOF'
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y \
    git curl wget jq \
    python3 python3-pip nodejs npm \
    && rm -rf /var/lib/apt/lists/*
# 在这里添加你的语言运行时和 linter
RUN npm install -g eslint typescript
RUN pip3 install ruff pyflakes --break-system-packages
EOF
```

## 第 2 步：创建代码审查 agent

可以通过**仪表盘 → Agents → Create Agent**（key: `code-reviewer`，类型: Predefined，粘贴以下描述）创建，也可通过 API：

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

## 第 3 步：启用沙盒

在 `config.json` 的 `agents.defaults` 下添加沙盒配置。该配置适用于 gateway 上的所有 agent：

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

**沙盒模式选项：**
- `"off"` — 无沙盒，exec 在宿主机运行（默认）
- `"non-main"` — 目前行为与 `"all"` 相同
- `"all"` — 所有 exec 和文件操作通过 Docker

`network_enabled: false` 阻止代码建立出站连接。`read_only_root: true` 表示只有挂载的工作区可写。

更新配置后重启 gateway。沙盒生效时，启动日志会显示 `sandbox enabled`。如需为某个 agent 使用不同的沙盒设置（例如其他镜像），请保留此配置块，并在该 agent 的 **Advanced** 对话框中设置。

## 第 4 步：告诉 agent 如何 lint

Agent 使用内置的 `exec` 工具运行 linter，该工具通过沙盒执行。进入**仪表盘 → Agents → code-reviewer → Files 标签 → AGENTS.md**，添加要使用的命令：

```markdown
## Linting

Run linters with `exec`, on paths relative to the workspace:

- Python: `ruff check <file>`
- JavaScript/TypeScript: `eslint <file>`
```

只列出第 1 步的沙盒镜像中已安装的 linter。

## 第 5 步：告诉 agent 如何运行测试

将测试命令添加到同一个 `AGENTS.md`：

```markdown
## Tests

Run tests with `exec` from the project directory, and keep the output short:

- Python: `python3 -m pytest -v --tb=short 2>&1 | head -100`
- JavaScript: `npx jest --no-coverage 2>&1 | head -100`
```

测试运行器必须存在于镜像或项目本身中，因为 `network_enabled: false` 会阻止下载。

## 第 6 步：编写 agent 的 SOUL.md

为审查员提供清晰的审查方法论。进入**仪表盘 → Agents → code-reviewer → Files 标签 → SOUL.md** 并粘贴：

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
<summary><strong>通过 API</strong></summary>

Agent 文件通过 WebSocket RPC 编辑。连接到 `ws://localhost:18790/ws`，完成认证，然后将文件作为一个 JSON 字符串发送：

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

## 第 7 步：测试 agent

让 agent 审查一个小文件。可使用仪表盘中的 **Chat** 页面，或通过 API：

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

## 沙盒工作原理

```mermaid
flowchart LR
    AGENT["Agent 决定\n运行 linter"] --> TOOL["exec 工具\n被 LLM 调用"]
    TOOL --> SANDBOX["Docker 容器\ngoclaw-sandbox:bookworm-slim"]
    SANDBOX --> CMD["sh -c 'ruff check file.py'"]
    CMD --> OUTPUT["捕获\nStdout/stderr"]
    OUTPUT --> AGENT
```

当 `mode: "all"` 时，所有 `exec`、`read_file`、`write_file`、`edit` 和 `list_files` 调用都通过容器。工作区目录以配置的 `workspace_access` 级别挂载。

## 替代方案：使用 ACP provider 接入外部 agent

如果你的代码审查工作流使用外部编程 agent（Claude Code、Codex、Gemini CLI），可以配置 [ACP（Agent Client Protocol）](/provider-acp) provider，而不是 OpenRouter。ACP 通过 JSON-RPC 2.0 连接外部 agent，让它们作为 code-reviewer agent 的 LLM 后端。

## MCP 工具性能

如果你的 code-reviewer 使用许多 MCP 工具，GoClaw 会延迟激活 deferred 工具——它们在首次调用时加载而不是启动时加载。这减少了 MCP server 配置较多的 agent 的初始开销。

## 常见问题

| 问题 | 解决方案 |
|---------|----------|
| "sandbox: docker not found" | 确保 Docker 已安装且 `docker` 二进制在 gateway 进程的 `PATH` 中。 |
| 容器启动但缺少 linter | 将工具添加到 Docker 镜像中。重新构建并重启 gateway。 |
| Exec 超时 | 增大沙盒配置中的 `timeout_sec`。默认为 300s，但复杂的测试套件可能需要更多。 |
| 沙盒内看不到文件 | 工作区以 `workspace_access: "rw"` 挂载。确保文件写入了 agent 的工作区路径。 |

## 下一步

- [多 Channel 设置](/recipe-multi-channel) — 在 Telegram 和 WebSocket 上暴露此 agent
- [团队聊天机器人](/recipe-team-chatbot) — 将审查员作为团队中的专家添加
- [工具参考](/cli-commands) — 完整内置工具列表和策略选项

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
