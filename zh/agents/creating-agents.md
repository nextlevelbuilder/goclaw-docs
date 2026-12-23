> 翻译自 [English version](/creating-agents)

# 创建 Agent

> 通过 CLI、Dashboard 或 HTTP API 创建新的 AI agent。

## 概述

创建 agent 有三种方式：通过 CLI 交互式向导、Web Dashboard，或直接调用 HTTP API。每个 agent 需要唯一的 key。通常还会设置显示名称、LLM provider 和模型。可选字段包括 context window 大小、最大 tool 迭代次数、workspace 目录和 tool 配置。

## Agent 状态生命周期

当创建一个带有描述的 predefined agent 时，会经历以下状态：

| 状态 | 说明 |
|------|------|
| `summoning` | LLM 正在生成 personality 文件（SOUL.md、IDENTITY.md、CAPABILITIES.md，以及可选的 USER_PREDEFINED.md） |
| `active` | Agent 已就绪，可以使用 |
| `summon_failed` | LLM 生成失败，使用模板文件作为备用 |

没有描述的 agent 创建后直接进入 `active` 状态，无需 summoning 步骤。

> **Agent 类型：** 新 agent 始终创建为 `predefined`。Open agent 已弃用：HTTP 和 WebSocket 创建调用会将 `"open"`（或空类型）转换为 `predefined`，而 CLI 通过 HTTP 创建 agent。已存在的 open agent 继续工作，导入 agent 时会保留其类型。

## CLI：交互式向导

最简单的入门方式：

```bash
./goclaw agent add
```

这会启动一个分步向导，依次询问：

1. **Agent key** — 小写 slug（字母、数字、连字符）。例如：`coder`
2. **Display name** — 在 dashboard 中显示的名称。同一个 `coder` agent 可以显示为 "Code Assistant"
3. **Agent type** — "Open" 或 "Predefined"。两者都会创建 predefined agent（见上方说明）
4. **Provider** — 从 gateway 上已配置的 provider 中选择。如果列表为空，请先用 `./goclaw providers add` 添加
5. **Model** — 从 provider 的模型列表中选择；如果 provider 不提供模型列表，则手动输入

向导需要正在运行的 gateway，因为它通过 gateway 的 HTTP API 创建 agent。Agent 立即可用——无需重启：

```bash
./goclaw agent list          # 查看所有 agent
```

## Dashboard：Web 界面

在 Web Dashboard 的 agents 页面：

1. 点击 **"Create Agent"** 或 **"+"**
2. 填写表单：
   - **Agent key** — 小写 slug（只允许字母、数字、连字符）
   - **Display name** — 易读的名称
   - **Description** — agent 应该是什么样的（用于 summoning）
   - **Provider** — LLM provider
   - **Model** — 具体模型
   - **其他字段** — context window、最大迭代次数等
3. 点击 **Save**

如果创建的是**带描述的 predefined agent**，系统会自动触发 LLM "summoning"——根据描述生成 SOUL.md、IDENTITY.md、CAPABILITIES.md，以及可选的 USER_PREDEFINED.md。

## HTTP API

也可以通过 HTTP API 创建 agent：

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: user123" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "research",
    "display_name": "Research Assistant",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "context_window": 200000,
    "max_tool_iterations": 30,
    "workspace": "~/.goclaw/research-workspace",
    "model_fallback": {
      "enabled": true,
      "candidates": [
        { "provider": "openai", "model": "gpt-4o-mini" }
      ]
    }
  }'
```

**必填字段：**
- `agent_key` — 唯一标识符（slug 格式）

`X-GoClaw-User-Id` 请求头也是必需的；它设置 agent 的所有者。

**可选字段：**
- `display_name` — 易读的名称
- `provider` — LLM provider 名称（推荐；见下方注意）
- `model` — 模型标识符（推荐）
- `agent_description` — agent 的描述；会触发 summoning
- `agent_type` — `"predefined"`（默认）。接受 `"open"`，但会转换为 `"predefined"`
- `context_window` — 最大 context token 数（默认：200,000）
- `max_tool_iterations` — 每次运行最大 tool 调用次数（默认：30）
- `workspace` — agent 文件路径（默认：`{default workspace}/{agent_key}`，例如 `~/.goclaw/workspace/research`）
- `other_config` — 自定义 JSON 字段（如 `{"prompt_mode": "task"}`）

**响应：** 返回创建的 agent 对象，包含唯一 ID 和状态。

## 必填字段参考

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| `agent_key` | string | 唯一 slug（小写字母数字连字符） | `code-bot`, `faq-helper` |

## 可选字段参考

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `display_name` | string | — | 界面中显示的易读名称，如 `Code Assistant` |
| `provider` | string | — | LLM provider，如 `anthropic`、`openrouter` |
| `model` | string | — | 模型标识符，如 `claude-sonnet-4-6` |
| `agent_description` | string | — | 用于 summoning 的描述 |
| `agent_type` | string | `predefined` | 新 agent 始终为 `predefined`（共享 context，每用户独立 `USER.md`） |
| `context_window` | integer | 200,000 | context 最大 token 数 |
| `max_tool_iterations` | integer | 30 | 每次请求最大 tool 调用次数 |
| `workspace` | string | `{default workspace}/{agent_key}` | agent 文件的工作目录。通过 WebSocket（`agents.create`）创建的 agent 使用 `{default workspace}/agents/{id}` |
| `other_config` | JSON | `{}` | 自定义字段（如 `prompt_mode`） |
| `model_fallback` | JSON | `{}` | 按优先级排列的 fallback provider/model 列表。参见 [Model Fallback](../advanced/model-steering.md#model-fallback)。 |

### `model_fallback` — 出错时 Fallback Provider

`model_fallback` 字段允许 agent 在 LLM 调用失败时，自动按优先顺序尝试备用 provider 和 model 列表。仅当 `enabled` 为 `true` 且至少提供了一个 candidate 时才激活。

```json
{
  "model_fallback": {
    "enabled": true,
    "strategy": "priority_order",
    "candidates": [
      { "provider": "openai", "model": "gpt-4o-mini" },
      { "provider": "openrouter", "model": "google/gemini-flash-1.5" }
    ],
    "max_attempts": 0,
    "cooldown_enabled": true
  }
}
```

| 子字段 | 类型 | 默认值 | 说明 |
|-------|------|--------|------|
| `enabled` | boolean | `false` | 激活 fallback。`false` 或缺失 → 功能关闭。 |
| `strategy` | string | `"priority_order"` | 仅支持 `"priority_order"`。 |
| `candidates` | array | `[]` | 主 provider 失败后按顺序尝试的 `{provider, model}` 对。 |
| `max_attempts` | integer | `0` | 总尝试次数上限（主 + fallback）。`0` = 不限制。 |
| `cooldown_enabled` | boolean | `true` | 在冷却窗口内跳过最近失败的 provider。 |

Fallback 由可重试错误（rate-limit、overloaded、timeout）和永久错误（billing、model 未找到）触发。Context overflow 错误**不**重试。完整触发表和冷却时长参见 [Model Fallback](../advanced/model-steering.md#model-fallback)。

### `other_config` — 工作区共享

`other_config` 字段还接受工作区共享设置，用于控制用户间的数据隔离：

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `share_memory` | boolean | `false` | 在该 agent 的所有用户间共享 memory store |
| `share_knowledge_graph` | boolean | `false` | 在该 agent 的所有用户间共享 knowledge graph |
| `share_sessions` | boolean | `false` | 允许 group 作用域 agent 的 cron job 读取其他 group 的 session。默认关闭，防止 cron job 执行时发生跨 group 会话数据泄漏 |

> **frontmatter 字段：** Summoning 完成后，GoClaw 会将 LLM 在 summoning 期间撰写的简短专业能力摘要存储在 agent 的 `frontmatter` 字段中，用于 agent 发现与委派——不需要手动设置。

## 示例

### CLI：添加 Research Agent

```bash
$ ./goclaw agent add

── Add New Agent ──

Agent key (slug): researcher
Display name: Research Assistant
Agent type: Predefined (shared context)
Provider: anthropic (anthropic_native)
Model: claude-sonnet-4-6

Agent "researcher" created successfully.
  Type:     predefined
  Model:    claude-sonnet-4-6
```

### API：创建带 Summoning 的 Predefined FAQ Bot

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer token123" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "faq-bot",
    "display_name": "FAQ Assistant",
    "agent_type": "predefined",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "agent_description": "A friendly FAQ bot that answers common questions about our product. Organized, helpful, patient. Answers in the user'\''s language."
  }'
```

系统会触发后台 LLM summoning 生成 personality 文件。轮询 agent 状态，查看其何时从 `summoning` 转变为 `active`。若 summoning 失败，状态设为 `summon_failed`，模板文件将作为备用保留。

> **注意：** `provider` 和 `model` 字段设定该 agent 使用的 LLM，对话和 summoning 均使用它。`GOCLAW_CONFIG` 中的全局默认值不会覆盖它们。若指定的 provider 在 gateway 上不存在，GoClaw 会回退到另一个可用的 provider。
>
> **Summoner 服务：** Predefined agent summoning 需要启用 summoner 服务。若服务未运行，agent 将直接使用模板文件以 `active` 状态创建（不进行 LLM 生成）。

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| "Agent key must be a valid slug" | 只使用小写字母、数字和连字符，不能有空格或特殊字符 |
| "An agent with key already exists" | 选择唯一的 key，用 `./goclaw agent list` 查看已有 agent |
| "Agent created but not showing up" | 用 `./goclaw agent list` 刷新列表。新 agent 无需重启即可使用；请检查创建调用是否成功，以及使用的是否为同一个 gateway |
| Summoning 耗时过长或失败 | 检查 LLM provider 连接和模型可用性，失败后模板文件仍作为备用 |
| Provider 或 model 未识别 | 确保 provider 已在 gateway 上配置（`./goclaw providers list`），参阅 provider 文档确认正确的模型名称 |

## 启动模板（Bootstrap Templates）

创建 agent 时，GoClaw 从内置模板 seed context 文件。seed 的文件集取决于 agent 类型：

**Open agents（用户首次聊天时）：**

| 文件 | 模板 | 用途 |
|------|------|------|
| `SOUL.md` | `SOUL.md` 模板 | Personality、tone、边界 |
| `IDENTITY.md` | `IDENTITY.md` 模板 | 名称、creature、emoji |
| `USER.md` | `USER.md` 模板 | 用户上下文（姓名、语言、时区） |
| `BOOTSTRAP.md` | `BOOTSTRAP.md` 模板 | 首次运行对话脚本 |
| `AGENTS.md` | `AGENTS.md` 模板 | 操作规则（风格、memory、群聊） |
| `AGENTS_CORE.md` | `AGENTS_CORE.md` 模板 | 核心操作规则 |
| `AGENTS_TASK.md` | `AGENTS_TASK.md` 模板 | 任务/自动化规则 |
| `CAPABILITIES.md` | `CAPABILITIES.md` 模板 | 领域专业知识占位符 |

**Predefined agents（创建时）：**

相同的文件会 seed 到 `agent_context_files`（agent 级，所有用户共享），但不包括每用户独立的 `USER.md` 和 `BOOTSTRAP.md`，并增加 `USER_PREDEFINED.md`（基础用户处理规则）。用户在首次聊天时获得 `USER.md` + `BOOTSTRAP_PREDEFINED.md`。

**v3 新增模板：**
- **`AGENTS_CORE.md`** — 核心操作规则（语言匹配、系统消息处理）
- **`AGENTS_TASK.md`** — 补充任务/自动化规则（memory、调度）
- **`CAPABILITIES.md`** — 将领域专业知识与 persona 分离（SOUL.md 是*你是谁*；CAPABILITIES.md 是*你知道什么*）

---

## 下一步

- [Open vs. Predefined](/open-vs-predefined) — 了解 context 隔离差异
- [Context Files](./context-files.md) — 学习 SOUL.md、IDENTITY.md 等系统文件
- [Summoning & Bootstrap](/summoning-bootstrap) — LLM 如何在首次使用时生成 personality 文件

<!-- goclaw-source: 392f0fda | 更新: 2026-05-21 -->
