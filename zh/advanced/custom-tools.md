> 翻译自 [English version](/custom-tools)

# 自定义工具

> 通过 MCP 服务器、skill 和命令行工具为你的 agent 添加新能力 — 无需重新编译。

## 概述

GoClaw 没有用于用户自定义 shell 工具的独立注册表或 API。你可以通过以下三种方式之一扩展 agent 的能力：

| 你想要 | 使用 | agent 的调用方式 |
|---|---|---|
| 暴露自己的带类型工具或外部服务 | [MCP 服务器](/mcp-integration) | 作为名为 `mcp_<prefix>__<tool>` 的原生工具 |
| 打包一套流程，可附带脚本 | [skill](/skills) | 读取 `SKILL.md`，然后用 `exec` 运行脚本 |
| 运行需要凭据的 CLI（`gh`、`aws`、`kubectl` 等） | [CLI 凭据](/cli-credentials) | 用 `exec` 运行命令；GoClaw 注入凭据 |

对于不需要 secret 的一次性命令，内置 `exec` 工具就足够了。

## 创建工具

### 使用 MCP 服务器

当 agent 需要看到一个拥有独立名称、描述和参数 schema 的工具时，选择这种方式。任何 MCP 服务器都可以，包括你自己编写的小脚本。将其添加到 `config.json`：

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

如果服务器暴露了名为 `deploy` 的工具，agent 看到的名称是 `mcp_ops__deploy`。关于远程服务器、按 agent 授权，以及从 Dashboard 或 API 注册，参见 [MCP 集成](/mcp-integration)。

### 使用 skill

当 agent 既需要指令又需要命令时，选择这种方式。Skill 是一个包含 `SKILL.md` 文件的文件夹，可附带脚本：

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

将文件夹打包为 ZIP，在 **Skills → Upload** 中上传，并授权给 agent。参见 [Skills](/skills)。

## 安全

agent 用 `exec` 运行的命令（包括 skill 脚本）都会经过 shell 拒绝组检查（破坏性操作、数据外泄、反向 shell 等）。完整列表参见[工具总览](/tools-overview)；要求人工审批参见 [Exec 审批](/exec-approval)；在 Docker 中运行命令参见[沙箱](/sandbox)。

MCP 服务器作为独立进程运行，因此 shell 拒绝组不适用于其工具执行的操作。只连接你信任的服务器。对于通过 Dashboard 或 API 添加的服务器，请使用 `tool_allow` 和 `tool_deny` 限制每个 agent 可以调用的工具。

## 常见问题

| 问题 | 原因 | 解决方法 |
|---|---|---|
| agent 看不到 `mcp_…` 工具 | 服务器未连接，或 agent 没有相应授权 | 参见 [MCP 集成](/mcp-integration) |
| agent 不使用某个 skill | 描述与请求不匹配，或 skill 未授权 | 改进 `SKILL.md` 中的 `description`；将 skill 授权给 agent |
| Skill 脚本被拦截 | 命令匹配到拒绝模式 | 调整脚本，或修改 agent 的 `shell_deny_groups` |
| 命令超时 | `exec` 默认在 60 秒后终止命令 | 增大 `exec` 工具的 `timeout_seconds`（最大 3600） |

## 内置工具：send_file

`send_file` 工具将工作空间中已存在的文件以附件形式发送——**不创建或修改文件**，仅负责投递。

| 参数 | 必填 | 描述 |
|------|------|------|
| `path` | 是 | 文件路径（相对于工作空间或绝对路径） |
| `caption` | 否 | 随文件附带的说明文字 |

**示例：** agent 已在 `reports/summary.pdf` 生成报告，随后调用：

```json
{ "path": "reports/summary.pdf", "caption": "本周报告" }
```

### DeliveredMedia 跨工具去重协议

GoClaw 在整个 agent run 生命周期中维护一个 `DeliveredMedia` 跟踪器。当 `message` 工具发送 `MEDIA:<path>` 时，该路径被标记为已投递。若 agent 随后对同一路径调用 `send_file`，该调用会返回**错误**，说明该文件已在本轮投递——文件不会被重复发送。

这可防止常见模式下的重复投递：agent 同时调用 `write_file(deliver=true)`（会通过 `message` 自动发送）和对同一文件调用 `send_file`。

> 源码：`internal/tools/send_file.go`、`internal/tools/message.go`

---

## 内置 Vault 工具

GoClaw 内置两个用于知识管理的 vault 工具。它们在 vault store 启用时可用。

| 工具 | 作用 |
|---|---|
| `vault_search` | 搜索 vault 文档、情节记忆和知识图谱 |
| `vault_read` | 根据 `vault_search` 结果中的 `doc_id` 读取 vault 文档全文 |

文档之间的链接不通过工具创建。请在文档正文中使用 `[[wikilinks]]`，或让 enrichment 流水线添加语义链接。参见 [Knowledge Vault](/knowledge-vault)。

## 下一步

- [MCP 集成](/mcp-integration) — 连接外部工具服务器
- [Skills](/skills) — 为你的 agent 打包指令和脚本
- [Exec 审批](/exec-approval) — 在命令执行前要求人工审批
- [Sandbox](/sandbox) — 在 Docker 中运行命令以获得额外隔离

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
