> 翻译自 [English version](/websocket-protocol)

# WebSocket 协议

> GoClaw gateway WebSocket RPC 接口的协议 v3 规范。

## 概览

GoClaw 在 `/ws` 暴露 WebSocket 端点。客户端与 gateway 之间的所有通信使用 JSON 帧，共三种类型：`req`（请求）、`res`（响应）和 `event`（服务器推送）。任何连接上的第一个请求必须是 `connect`，用于认证并协商协议版本。

**连接 URL：** `ws://<host>:<port>/ws`

**协议版本：** `3`

---

## 连接限制

| 参数 | 值 | 说明 |
|-----------|-------|-------------|
| 读取限制 | 512 KB | 单条消息超过此限制时自动关闭连接 |
| 发送缓冲 | 256 条消息 | 缓冲满时消息会被丢弃 |
| 读取截止时间 | 60 秒 | 每条消息或 pong 时重置；超时触发断开 |
| 写入截止时间 | 10 秒 | 单帧写入超时 |
| Ping 间隔 | 30 秒 | 服务器发起的 keepalive ping |
| 速率限制 | 可配置 | gateway config 中的 `rate_limit_rpm`（0 = 禁用，>0 = 每分钟请求数，burst size 5）|

### CORS 与 Origin 控制

- **`allowed_origins`** — gateway config 中的字符串数组。为空 = 允许所有 origin（开发模式）。支持 `"*"` 通配符。非浏览器客户端（`Origin` 头为空）始终被允许。
- **桌面模式** — 设置环境变量 `GOCLAW_DESKTOP=1` 启用宽松 CORS（`Access-Control-Allow-Origin: *`）。附加自定义头：`X-GoClaw-Tenant-Id`、`X-GoClaw-User-Id`。

---

## 帧类型

### 请求帧（`req`）

由客户端发送以调用 RPC 方法。

```json
{
  "type": "req",
  "id": "unique-client-id",
  "method": "chat.send",
  "params": { "message": "Hello", "sessionKey": "user:demo" }
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `type` | string | 始终为 `"req"` |
| `id` | string | 客户端生成的唯一 ID，在响应中匹配 |
| `method` | string | RPC 方法名 |
| `params` | object | 方法参数（可选）|

### 响应帧（`res`）

由服务器回复请求时发送。

```json
{
  "type": "res",
  "id": "unique-client-id",
  "ok": true,
  "payload": { ... }
}
```

错误响应：

```json
{
  "type": "res",
  "id": "unique-client-id",
  "ok": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "invalid token",
    "retryable": false
  }
}
```

**错误结构：**

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `code` | string | 机器可读的错误码 |
| `message` | string | 人类可读的描述 |
| `details` | any | 可选的额外上下文 |
| `retryable` | boolean | 重试是否可能成功 |
| `retryAfterMs` | integer | 建议的重试延迟（毫秒）|

### 事件帧（`event`）

由服务器主动推送，不需要前置请求。

```json
{
  "type": "event",
  "event": "agent",
  "payload": {
    "type": "chunk",
    "agentId": "default",
    "runId": "5f0c2b9e-7f0d-4c55-9d5e-0a3a8a8f6c11",
    "sessionKey": "agent:default:ws:direct:demo",
    "payload": { "content": "Hello" }
  }
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `type` | string | 始终为 `"event"` |
| `event` | string | 事件名称 |
| `payload` | any | 事件特定数据 |
| `seq` | integer | 保留字段。当前未设置，因此请勿用于排序或检测事件缺失 |
| `stateVersion` | object | 保留字段。当前未设置 |

---

## 连接握手

第一个请求必须是 `connect`。gateway 在认证完成前会拒绝其他任何方法。

```json
// 请求
{
  "type": "req",
  "id": "init",
  "method": "connect",
  "params": {
    "token": "YOUR_GATEWAY_TOKEN",
    "user_id": "user-123"
  }
}

// 成功响应
{
  "type": "res",
  "id": "init",
  "ok": true,
  "payload": {
    "protocol": 3,
    "role": "admin",
    "user_id": "user-123",
    "tenant_id": "0193a5b0-7000-7000-8000-000000000001",
    "is_owner": false,
    "is_master_scope": true,
    "edition": "standard",
    "server": { "name": "goclaw", "version": "v3.11.0" }
  }
}
```

能查找到租户时，会包含 `tenant_name` 和 `tenant_slug`。token 无效时立即返回 `ok: false`。gateway 不检查客户端的协议版本；请改为比较响应中的 `protocol` 值。

> 未提供 token 时，响应可能是 `ok: true`，并附带 `status: "pending_pairing"`、`pairing_code` 和 `sender_id`。该连接**尚未通过认证**：在管理员批准配对之前，只能调用 `browser.pairing.status`。

**`user_id` 要求：** `connect` 中的 `user_id` 参数用于按用户范围隔离会话，为必填项。它是不透明的 VARCHAR(255)。多租户部署时，使用复合格式 `tenant.{tenantId}.user.{userId}`——GoClaw 使用身份传播并信任上游服务提供正确的身份。

---

## RPC 方法

### 核心

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `connect` | `{token, user_id, sender_id?, locale?}` | 认证。必须是第一个请求 |
| `health` | — | Ping / 健康检查 |
| `status` | — | Gateway 状态 |
| `agent` | `{agentId?}` | 获取单个 agent 的运行时状态（默认 `"default"`） |
| `send` | `{channel, to, message}` | 将出站消息路由到外部 channel |
| `providers.models` | — | 列出所有已配置 LLM provider 的可用模型 |

### 聊天

> **Session 所有权验证（v3）：** 全部 5 个 `chat.*` 方法均强制验证 session 所有权。非管理员调用方只能访问自己的 session（通过 `user_id` 匹配）。尝试访问他人 session 返回 `UNAUTHORIZED`。管理员和 gateway-owner 连接跳过此检查。

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `chat.send` | `{message, sessionKey?, agentId?, stream?, media?}` | 发送消息；输出通过 `agent` 事件到达。设置 `stream: true` 可接收增量 chunk；默认情况下，每条模型回复作为一个 `chunk` 事件到达 |
| `chat.history` | `{sessionKey}` | 获取消息历史 |
| `chat.abort` | `{sessionKey}` | 中止进行中的运行 |
| `chat.inject` | `{sessionKey, message, label?}` | 注入消息而不触发运行 |
| `chat.session.status` | `{sessionKey}` | 获取 session 的运行状态和活动阶段 |

### Agent 管理

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `agents.list` | — | 列出所有 agent |
| `agent.wait` | `{agentId}` | 查找 agent。不会等待：立即返回，且始终为 `status: "idle"` |
| `agents.create` | agent 对象 | 创建 agent |
| `agents.update` | `{agentId, name?, provider?, model?, model_fallback?, avatar?, status?, workspace?, frontmatter?, context_window?, max_tool_iterations?, is_default?, budget_monthly_cents?, tools_config?, subagents_config?, sandbox_config?, memory_config?, compaction_config?, context_pruning?, other_config?, emoji?, agent_description?, thinking_level?, max_tokens?, self_evolve?, skill_evolve?, skill_nudge_interval?, reasoning_config?, workspace_sharing?, chatgpt_oauth_routing?, shell_deny_groups?, kg_dedup_config?}` | 更新 agent |
| `agents.delete` | `{agentId, deleteFiles?}` | 按 key 删除 agent。`deleteFiles` 默认为 `true`，会同时删除 agent 的工作区文件；发送 `false` 可保留这些文件 |
| `agents.files.list` | `{agentId}` | 列出 context 文件 |
| `agents.files.get` | `{agentId, name}` | 获取 context 文件。仅接受 agent 的已知 context 文件 |
| `agents.files.set` | `{agentId, name, content, propagate?}` | 创建或更新 context 文件。`propagate: true` 还会将其推送到已有的用户实例 |
| `agent.identity.get` | `{agentId}` | 获取 agent persona 信息 |

### 会话

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `sessions.list` | `{agentId?}` | 列出会话，可按 agent 过滤 |
| `sessions.preview` | `{key}` | 获取会话消息和摘要 |
| `sessions.patch` | `{key, label?, model?, metadata?}` | 修改会话元数据 |
| `sessions.delete` | `{key}` | 删除会话 |
| `sessions.reset` | `{key}` | 清空会话历史 |
| `sessions.compact` | `{key, keepLast?}` | 截断历史保留最后 N 条消息（默认 4）；history < 6 时跳过 |
| `run.timeline.get` | `{runId?, sessionKey?, limit?, offset?}` | 获取已归档的 run/会话时间线条目（display-safe）|

#### `run.timeline.get`

获取 agent 运行期间记录的 display-safe 时间线条目。传入 `runId` 获取单次运行，或传入 `sessionKey` 获取会话归档面板 — **两者至少需提供一个**。`limit` 默认为 `200`，上限为 `500`；`offset` 用于分页。viewer 角色可读取此方法；非管理员调用方仅能收到 `user_id` 与其已连接用户匹配的条目。

**请求：**

```json
{
  "type": "req",
  "id": "tl-1",
  "method": "run.timeline.get",
  "params": { "runId": "run-123", "sessionKey": "agent:demo:direct:user-1", "limit": 100, "offset": 0 }
}
```

**响应 payload：**

```json
{
  "runId": "run-123",
  "sessionKey": "agent:demo:direct:user-1",
  "items": [{
    "id": "019e...",
    "run_id": "run-123",
    "session_key": "agent:demo:direct:user-1",
    "seq": 1,
    "item_type": "assistant.message",
    "status": "completed",
    "title": "assistant",
    "preview": "I will check that now.",
    "created_at": "2026-05-29T10:00:00Z"
  }],
  "limit": 100,
  "offset": 0
}
```

时间线的 `item_type` 取值包括 `activity`、`assistant.message`、`tool.call`、`tool.result` 和 `run.status`。Tool 条目仅存储有界的 preview；原始 reasoning/thinking 不会被持久化。

### 配置

| 方法 | 说明 |
|--------|-------------|
| `config.get` | 获取当前配置（敏感信息已脱敏；仅 owner）|
| `config.apply` | 完整替换配置（仅 owner）|
| `config.patch` | 修改特定配置字段（仅 owner）|
| `config.schema` | 获取配置的 JSON Schema（仅 owner）|
| `config.defaults` | 获取编译时内置默认值 + agents.defaults overlay（只读，master scope）|
| `config.permissions.list` | `{agentId, configType?}` | 列出 agent 的权限 |
| `config.permissions.check` | `{agentId, scope, configType, userId}` | 不修改数据地评估有效决策（`allow` / `deny`）|
| `config.permissions.grant` | `{agentId, scope, configType, userId, permission, grantedBy?, metadata?}` | 授予权限 |
| `config.permissions.revoke` | `{agentId, scope, configType, userId}` | 撤销权限 |
| `chat_behavior.preview` | 在不发送消息的情况下预览已解析的 channel 投递行为（owner、master scope）|

#### `chat_behavior.preview`

此实时 WebSocket RPC 为控制台提供 channel chat behavior 预览。该方法不会发送消息，也不会修改配置。

**访问要求：**连接必须是 gateway **owner**，并且处于 **master scope**；否则方法返回 `UNAUTHORIZED`。

| 参数 | 类型 | 说明 |
|------|------|------|
| `channel` | string | 未传 `config` 时用于查找 override 的 channel 名称 |
| `content` | string | 用于预览消息拆分的示例 final 内容 |
| `isStreaming` | boolean | 示例投递是否为流式 |
| `hasToolCalls` | boolean | 示例 run 是否包含工具调用 |
| `config` | object | 可选的 `ChatBehaviorConfig`，用于直接解析 |

解析顺序：

- 提供 `config` 时，GoClaw 直接基于内置 chat-behavior 默认值解析它；不会查找 channel，也不会应用 gateway 配置。
- 未提供 `config` 且 channel manager 可用时，GoClaw 将指定 channel 的 override 应用到 `gateway.chat_behavior` 默认值之上。
- channel manager 不可用时，GoClaw 仅回退到 `gateway.chat_behavior`。

响应 payload 始终包含 `resolved`、`ack` 和 `split`。`resolved` 是最终生效的 behavior；`ack` 描述是否以及如何发送 quick acknowledgement；`split.parts` 包含拆分后的 final message 部分。

> **序列化说明：**`resolved` 当前使用导出的 Go 字段名，例如 `Enabled`、`QuickAck` 和 `FinalSplit`。其中的 `Timeout` 是以纳秒序列化的 `time.Duration` 整数。`ack` 和 `split` 使用下例所示的 camelCase 字段名。

**请求：**

```json
{
  "type": "req",
  "id": "behavior-preview-1",
  "method": "chat_behavior.preview",
  "params": {
    "channel": "telegram",
    "content": "First update is ready.\n\nSecond update is ready.",
    "isStreaming": false,
    "hasToolCalls": true,
    "config": {
      "enabled": true,
      "quick_ack": {
        "enabled": true,
        "mode": "fixed_template",
        "templates": ["Working."]
      },
      "final_split": {
        "enabled": true,
        "min_chars": 10,
        "max_messages": 3,
        "delay_ms": 500
      }
    }
  }
}
```

**成功响应：**

```json
{
  "type": "res",
  "id": "behavior-preview-1",
  "ok": true,
  "payload": {
    "resolved": {
      "Enabled": true,
      "IntermediateReplies": {
        "Enabled": false,
        "Mode": "sidecar_generated",
        "Provider": "",
        "Model": "",
        "Timeout": 2500000000,
        "MaxTokens": 60,
        "MaxChars": 180
      },
      "QuickAck": {
        "Enabled": true,
        "Mode": "fixed_template",
        "MinDelayMs": 1000,
        "Provider": "",
        "Model": "",
        "Timeout": 2500000000,
        "MaxTokens": 40,
        "MaxChars": 120,
        "Templates": ["Working."]
      },
      "FinalSplit": {
        "Enabled": true,
        "MinChars": 10,
        "MaxMessages": 3,
        "DelayMs": 500
      }
    },
    "ack": {
      "shouldSend": true,
      "content": "Working.",
      "mode": "fixed_template",
      "source": "template"
    },
    "split": {
      "parts": ["First update is ready.", "Second update is ready."]
    }
  }
}
```

### Cron

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `cron.list` | `{includeDisabled?}` | 列出 cron 任务 |
| `cron.create` | cron 任务对象 | 创建 cron 任务 |
| `cron.update` | `{jobId, patch: {...}}` | 更新 cron 任务。更改的字段放在 `patch` 中；顶层字段会被忽略 |
| `cron.delete` | `{jobId}` | 删除 cron 任务 |
| `cron.toggle` | `{jobId, enabled}` | 启用或禁用任务 |
| `cron.run` | `{jobId}` | 立即触发运行 |
| `cron.runs` | `{jobId}` | 列出运行历史 |
| `cron.status` | — | 获取调度器状态（而非单个任务的状态）|

### Skills

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `skills.list` | — | 列出 skill |
| `skills.get` | `{name}` | 获取 skill 详情 |
| `skills.update` | `{id, updates: {...}}` | 更新 skill 元数据。`id` 是 skill UUID；更改的字段放在 `updates` 中 |

### Hooks

管理存储在 `agent_hooks` 中的生命周期 hook。完整概念和示例请参阅 [Agent Hooks](/hooks-quality-gates)。

**所需角色：** list/history 需要 `viewer`；test 需要 `operator`；create/update/delete/toggle 需要 `admin`。

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `hooks.list` | `{event?, scope?, agentId?, enabled?}` | 列出调用者 scope 内可见的 hook |
| `hooks.create` | hook config 对象 | 创建 hook；返回 `{hookId}` |
| `hooks.update` | `{hookId, updates}` | 修改 hook 字段；合并后重新验证配置 |
| `hooks.delete` | `{hookId}` | 删除 hook（builtin hook 返回错误）|
| `hooks.toggle` | `{hookId, enabled}` | 启用或禁用 hook |
| `hooks.test` | `{config, sampleEvent?}` | Dry-run hook 配置；不写入 audit 行 |
| `hooks.history` | — | 尚不可用：始终返回空的 `executions` 列表和一条 `note` |

**`hooks.list` — 过滤参数：**

| 参数 | 类型 | 说明 |
|------|------|-------------|
| `event` | string | 按事件名过滤（如 `pre_tool_use`）|
| `scope` | string | 按 scope 过滤：`global`、`tenant`、`agent` |
| `agentId` | string (UUID) | 过滤到特定 agent |
| `enabled` | boolean | 按启用状态过滤 |

**`hooks.create` — 请求参数**（所有字段遵循 `HookConfig` schema）：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|-------------|
| `event` | string | 是 | 生命周期事件名称 |
| `handler_type` | string | 是 | `command`、`http`、`prompt` 或 `script` |
| `scope` | string | 是 | `global`、`tenant` 或 `agent` |
| `name` | string | 否 | 人类可读标签 |
| `matcher` | string | 否 | tool name 正则。prompt hook 需要 `matcher` 或 `if_expr`；对其他 handler 为可选 |
| `if_expr` | string | 否 | CEL 表达式（替代 matcher）|
| `timeout_ms` | int | 否 | 每 hook 超时 ms（默认 5000，最大 10000）|
| `on_timeout` | string | 否 | `block` 或 `allow`。阻塞型事件（`user_prompt_submit`、`pre_tool_use`、`subagent_start`）默认为 `block`，其他事件默认为 `allow` |
| `priority` | int | 否 | 越高越先运行 |
| `enabled` | bool | 否 | 发送 `true` 以激活 hook；省略时，创建的 hook 处于禁用状态 |
| `config` | object | 是 | handler 特定子配置 |
| `agent_ids` | array | 否 | scope=agent 时的 UUID 列表 |

**`hooks.test` 响应：**
```json
{
  "result": {
    "decision": "allow",
    "reason": "...",
    "durationMs": 42,
    "stdout": "...",
    "stderr": "...",
    "statusCode": 200,
    "updatedInput": {}
  }
}
```

### Channel

| 方法 | 说明 |
|--------|-------------|
| `channels.list` | 列出活跃 channel |
| `channels.status` | 获取 channel 健康状态 |
| `channels.toggle` | 未实现：始终返回 `NOT_FOUND`。请改用带 `enabled` 的 `channels.instances.update` |
| `channels.instances.list` | 列出数据库中的 channel 实例 |
| `channels.instances.get` | 获取 channel 实例 |
| `channels.instances.create` | 创建 channel 实例 |
| `channels.instances.update` | 更新 channel 实例 |
| `channels.instances.delete` | 删除 channel 实例 |

### 配对

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `device.pair.request` | `{senderId, channel, chatId?, accountId?}` | 请求配对码 |
| `device.pair.approve` | `{code, approvedBy}` | 批准配对请求 |
| `device.pair.deny` | `{code}` | 拒绝配对请求 |
| `device.pair.list` | — | 列出待处理和已批准的配对 |
| `device.pair.revoke` | `{channel, senderId}` | 撤销配对 |

### 执行审批

| 方法 | 说明 |
|--------|-------------|
| `exec.approval.list` | 列出待处理的 shell 命令审批 |
| `exec.approval.approve` | 批准命令 |
| `exec.approval.deny` | 拒绝命令 |

### 团队

| 方法 | 说明 |
|--------|-------------|
| `teams.list` | 列出所有团队 |
| `teams.create` | 创建团队（仅管理员）|
| `teams.get` | 获取团队及其成员 |
| `teams.update` | 更新团队属性 |
| `teams.delete` | 删除团队 |
| `teams.members.add` | 向团队添加 agent |
| `teams.members.remove` | 从团队移除 agent |
| `teams.tasks.list` | 列出团队任务（可过滤）|
| `teams.tasks.get` | 获取任务及其评论/事件 |
| `teams.tasks.create` | 创建任务 |
| `teams.tasks.claim` | 认领任务（标记为进行中）|
| `teams.tasks.assign` | 将任务分配给成员 |
| `teams.tasks.approve` | 批准已完成的任务 |
| `teams.tasks.reject` | 拒绝任务提交 |
| `teams.tasks.comment` | 向任务添加评论 |
| `teams.tasks.comments` | 列出任务评论 |
| `teams.tasks.events` | 列出任务事件历史 |
| `teams.tasks.delete` | 删除任务 |
| `teams.tasks.active-by-session` | 获取会话的活跃任务（用于会话切换时恢复状态）|
| `teams.workspace.list` | 列出团队工作区文件 |
| `teams.workspace.read` | 读取工作区文件 |
| `teams.workspace.delete` | 删除工作区文件 |
| `teams.events.list` | 列出团队事件历史（分页）|
| `teams.known_users` | 获取团队中已知用户 ID |
| `teams.scopes` | 获取任务路由的 channel/chat 范围 |

### 用量与配额

| 方法 | 说明 |
|--------|-------------|
| `usage.get` | Token 用量统计 |
| `usage.summary` | 用量摘要卡片 |
| `quota.usage` | 当前用户的配额消耗 |

### 日志

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `logs.tail` | `{action: "start"\|"stop", level?}` | 启动或停止实时日志流；活跃时日志条目通过服务器推送事件到达 |

### 心跳（Heartbeat）

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `heartbeat.get` | `{agentId}` | 获取 agent 的心跳配置 |
| `heartbeat.set` | `{agentId, enabled?, intervalSec?, prompt?, providerName?, model?, ...}` | 创建或更新心跳配置（intervalSec 最小 300）|
| `heartbeat.toggle` | `{agentId, enabled}` | 启用或禁用心跳 |
| `heartbeat.test` | `{agentId}` | 立即触发一次心跳运行 |
| `heartbeat.logs` | `{agentId, limit?, offset?}` | 列出心跳执行日志 |
| `heartbeat.checklist.get` | `{agentId}` | 读取 HEARTBEAT.md 上下文文件 |
| `heartbeat.checklist.set` | `{agentId, content}` | 写入/替换 HEARTBEAT.md 上下文文件 |
| `heartbeat.targets` | `{agentId}` | 列出心跳通知的投递目标 |

### API Keys

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `api_keys.list` | — | 列出 API key（仅管理员）|
| `api_keys.create` | `{name, scopes, expires_in?, owner_id?, tenant_id?}` | 创建 API key；仅返回一次原始 key（仅管理员）|
| `api_keys.revoke` | `{id}` | 撤销 API key（仅管理员）|

### 语音（Voices / TTS）

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `voices.list` | — | 列出当前租户的 ElevenLabs voices（带缓存）|
| `voices.refresh` | — | 失效缓存并从 provider 重新拉取 voices |

### Workstations

> **仅 Standard 版本。** Lite 版 gateway 不注册这些方法；调用返回 `INVALID_REQUEST` 及 "unknown method" 消息。每个方法均需 admin 角色。

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `workstations.list` | — | 列出当前租户的 workstation |
| `workstations.get` | `{id}` | 获取 workstation 详情 |
| `workstations.create` | `{workstationKey, name, backendType, metadata, defaultCwd?, defaultEnv?}` | 创建 workstation（`backendType` 为 `ssh` 或 `docker`）|
| `workstations.update` | `{id, updates: {...}}` | 更新 workstation。`updates` 中的键使用 snake_case，如 `name`、`default_cwd` 或 `active` |
| `workstations.delete` | `{id}` | 删除 workstation |
| `workstations.testConnection` | `{id}` | 未实现：始终返回 `NOT_IMPLEMENTED` |
| `workstations.linkAgent` | `{workstationId, agentId, isDefault?}` | 将 agent 链接到 workstation |
| `workstations.unlinkAgent` | `{workstationId, agentId}` | 移除链接 |
| `workstations.permissions.list` | `{workstationId}` | 列出白名单模式 |
| `workstations.permissions.add` | `{workstationId, pattern}` | 追加白名单模式（创建后即启用）|
| `workstations.permissions.remove` | `{id}` | 删除某个模式（`id` 为 permission ID）|
| `workstations.permissions.toggle` | `{id, enabled}` | 启用/禁用某个模式（`id` 为 permission ID）|
| `workstations.activity.list` | `{workstationId, limit?, before?, action?}` | 分页活动审计日志；`action` 过滤接受 `exec` 或 `deny` |

### 租户（Tenants）

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `tenants.list` | — | 列出所有租户（仅 owner）|
| `tenants.get` | `{id}` | 按 ID 获取租户 |
| `tenants.create` | `{name, slug}` | 创建租户及其工作区。之后使用 `tenants.update` 设置 `settings` |
| `tenants.update` | `{id, name?, status?, settings?}` | 更新租户属性 |
| `tenants.users.list` | `{tenant_id}` | 列出租户中的用户 |
| `tenants.users.add` | `{tenant_id, user_id, role?}` | 添加用户（角色：owner/admin/operator/member/viewer）|
| `tenants.users.remove` | `{tenant_id, user_id}` | 移除用户并广播 access-revoked 事件 |
| `tenants.mine` | — | 获取当前用户的租户成员关系 |

### 消息（Messaging）

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `whatsapp.qr.start` | `{instance_id}` | 启动 WhatsApp QR 登录流程 |
| `zalo.personal.qr.start` | `{instance_id}` | 启动 Zalo Personal QR 登录流程 |
| `zalo.personal.contacts` | `{instance_id}` | 获取 Zalo 好友和群组 |

### Bitrix Portals

对 Bitrix24 门户连接的自助管理。所有方法都按租户限定范围（从连接解析，绝不从调用方参数获取）。`list` 和 `get_install_url` 对任何已认证的租户成员开放；`create` 和 `delete` 需要**管理员角色**。任何响应中都不会返回凭证。

| 方法 | 参数 | 说明 |
|--------|--------|-------------|
| `bitrix.portals.list` | — | 列出当前租户的门户（凭证已脱敏） |
| `bitrix.portals.create` | `{name, domain, client_id, client_secret}` | 创建门户；返回 `{name, domain, install_url}` |
| `bitrix.portals.get_install_url` | `{name}` | 为已有门户重新生成安装 URL → `{install_url}` |
| `bitrix.portals.delete` | `{name}` | 删除门户 → `{status: "deleted"}` |

**`bitrix.portals.create` 参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `name` | string | 门户 slug — 小写字母、数字、连字符、下划线（2–64 字符） |
| `domain` | string | 门户主机 — `*.bitrix24.{com,eu,ru,…}`、`*.bitrix.info`，或自托管主机名（可带端口，按 SSRF 策略校验） |
| `client_id` | string | Bitrix OAuth client ID |
| `client_secret` | string | Bitrix OAuth client secret |

> 若 gateway 尚未观测到其公网 URL，`create` 会以 `FAILED_PRECONDITION` 失败 — 请先通过 gateway 的外部 URL 打开 UI，以便生成安装 URL。当仍有 channel instance 引用该门户时，`delete` 会被阻止（`FAILED_PRECONDITION`）。

---

## 服务器推送事件

### Agent 事件（`"agent"`）

在 agent 运行期间发出。检查 `payload.type`；事件数据位于嵌套的 `payload.payload` 中：

| `payload.type` | 说明 |
|----------------|-------------|
| `run.started` | Agent 运行开始 |
| `run.completed` | 运行成功完成 |
| `run.failed` | 运行遇到错误 |
| `run.cancelled` | 运行在完成前被取消 |
| `run.retrying` | 运行正在重试 |
| `tool.call` | 工具被调用 |
| `tool.result` | 工具返回结果 |
| `block.reply` | 运行期间发送的中间 assistant 消息（进度文本或工具调用通知）|
| `activity` | Agent 活动更新 |

### 聊天事件（`"chat"`）

聊天输出没有自己的事件名。这些类型同样作为 `agent` 事件到达，文本位于 `payload.payload.content` 中：

| `payload.type` | 说明 |
|----------------|-------------|
| `chunk` | 答案文本：设置 `stream: true` 时为增量，否则每条模型回复一个事件（使用工具的 run 可能发送多个）|
| `thinking` | 扩展思考 / 推理输出 |

### 系统及其他事件

| 事件 | 说明 |
|-------|-------------|
| `shutdown` | Gateway 正在关闭 |
| `cron` | Cron 任务状态变更 |
| `device.pair.requested` | 来自 channel 用户的新配对请求 |
| `device.pair.resolved` | 配对已批准或拒绝 |
| `agent.summoning` | Predefined agent persona 生成中 |
| `session.updated` | 聊天会话元数据已更新 |
| `trace.updated` | Agent trace 已更新 |
| `heartbeat` | 心跳执行事件 |
| `workspace.file.changed` | 团队工作区文件已更改 |
| `agent_link.created` | 委派链接已创建 |
| `agent_link.updated` | 委派链接已更新 |
| `agent_link.deleted` | 委派链接已删除 |
| `tenant.access.revoked` | 用户的租户访问权限已撤销 |
| `zalo.personal.qr.code` | Zalo QR 码已生成 |
| `zalo.personal.qr.done` | Zalo QR 登录已完成 |

### Skill 事件

| 事件 | 说明 |
|-------|-------------|
| `skill.deps.checked` | Skill 依赖检查已开始 |
| `skill.deps.complete` | 所有 skill 依赖已解决 |
| `skill.deps.installing` | Skill 依赖安装已开始 |
| `skill.deps.installed` | Skill 依赖安装已完成 |
| `skill.dep.item.installing` | 单个依赖项正在安装 |
| `skill.dep.item.installed` | 单个依赖项安装完成 |

### 团队事件

| 事件 | 说明 |
|-------|-------------|
| `team.created` | 团队已创建 |
| `team.updated` | 团队已更新 |
| `team.deleted` | 团队已删除 |
| `team.member.added` | 成员已加入团队 |
| `team.member.removed` | 成员已从团队移除 |
| `team.leader.processing` | 团队 leader 正在处理请求 |
| `team.task.created` | 任务已创建 |
| `team.task.completed` | 任务已完成 |
| `team.task.claimed` | 任务已被认领 |
| `team.task.cancelled` | 任务已取消 |
| `team.task.failed` | 任务失败 |
| `team.task.reviewed` | 任务已审核 |
| `team.task.approved` | 任务已批准 |
| `team.task.rejected` | 任务已拒绝 |
| `team.task.progress` | 任务进度更新 |
| `team.task.commented` | 任务已添加评论 |
| `team.task.assigned` | 任务已分配给成员 |
| `team.task.dispatched` | 任务已分发 |
| `team.task.updated` | 任务已更新 |
| `team.task.deleted` | 任务已删除 |
| `team.task.stale` | 任务标记为过期 |
| `team.task.attachment_added` | 任务已添加附件 |

---

## 示例会话

```javascript
const ws = new WebSocket("ws://localhost:18790/ws");

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: "req", id: "1", method: "connect",
    params: { token: "YOUR_TOKEN", user_id: "user-123" }
  }));
};

ws.onmessage = (e) => {
  const frame = JSON.parse(e.data);

  // connect 成功后发送聊天消息
  if (frame.type === "res" && frame.id === "1" && frame.ok) {
    ws.send(JSON.stringify({
      type: "req", id: "2", method: "chat.send",
      params: { message: "Hello!", sessionKey: "agent:default:ws:direct:demo", stream: true }
    }));
  }

  // 流式接收响应 token
  if (frame.type === "event" && frame.event === "agent") {
    if (frame.payload?.type === "chunk") {
      process.stdout.write(frame.payload.payload?.content ?? "");
    }
  }
};
```

---

## 下一步

- [REST API](/rest-api) — agent CRUD、skill 上传、traces 的 HTTP 端点
- [CLI 命令](/cli-commands) — 从终端进行配对和会话管理
- [词汇表](/glossary) — Session、Lane、Compaction 等核心术语

<!-- goclaw-source: cc510d92 | 更新: 2026-08-09 -->
