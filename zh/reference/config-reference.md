> 翻译自 [English version](/config-reference)

# 配置参考

> 完整的 `config.json` schema——每个字段、类型和默认值。

## 概览

GoClaw 使用 JSON5 配置文件（支持注释和尾随逗号）。文件路径解析顺序如下：

1. `--config <path>` CLI 标志
2. `$GOCLAW_CONFIG` 环境变量
3. 工作目录下的 `config.json`（默认）

**密钥永远不存储在 `config.json` 中。** API key、token 和数据库 DSN 请放在 `.env.local`（或环境变量）中。`onboard` 向导会自动生成这两个文件。

---

## 顶层结构

```json
{
  "agents":    { ... },
  "channels":  { ... },
  "providers": { ... },
  "gateway":   { ... },
  "tools":     { ... },
  "skills":    { ... },
  "sessions":  { ... },
  "database":  { ... },
  "tts":       { ... },
  "cron":      { ... },
  "telemetry": { ... },
  "tailscale": { ... },
  "bindings":  [ ... ]
}
```

---

## `agents`

整个 gateway 范围的 agent 默认值与默认 agent 选择。Agent 本身存储在数据库中。

```json
{
  "agents": {
    "defaults": { ... },
    "list": {
      "researcher": { ... }
    }
  }
}
```

### `agents.defaults`

数据库中的每条 agent 记录都有自己的 `max_tokens`、`context_window`、`max_tool_iterations` 和 agent 类型；请在仪表盘中的 agent 上设置。对于此配置块，所有没有自身设置的 agent 都会使用 `contextPruning` 和 `sandbox`。`compaction` 仅适用于记录中没有压缩配置的 agent；在仪表盘中、通过 CLI 或 HTTP API 创建的 agent 都有自己的压缩配置，因此请在 agent 上修改压缩设置。`provider` 和 `model` 用于通过 WebSocket 创建且未指定它们的 agent、子 agent，并作为后台 worker 的回退值。Agent 运行始终使用 `0.7` 的 temperature。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `workspace` | string | `~/.goclaw/workspace` | 绝对路径或 `~` 相对工作区路径 |
| `restrict_to_workspace` | boolean | `true` | 防止文件工具逃出工作区。Agent 运行始终受限，因此设为 `false` 不会为 agent 开放文件访问 |
| `provider` | string | `anthropic` | 默认 LLM provider 名称 |
| `model` | string | `claude-sonnet-4-5-20250929` | 默认模型 ID |
| `max_tokens` | integer | `8192` | 每次 LLM 调用的最大输出 token |
| `temperature` | float | `0.7` | 采样温度 |
| `max_tool_iterations` | integer | `30` | 每次运行最大工具调用轮数 |
| `max_tool_calls` | integer | `25` | 每次运行最大工具调用总数（0 = 无限制）|
| `context_window` | integer | `200000` | 模型上下文窗口（token）|
| `agent_type` | string | — | 不应用于 agent。类型存储在 agent 记录中，新 agent 创建为 `predefined` |
| `bootstrapMaxChars` | integer | `20000` | 每个 bootstrap 文件截断前的最大字符数 |
| `bootstrapTotalMaxChars` | integer | `24000` | 所有 bootstrap 文件的总字符预算 |
| `subagents` | object | 见下方 | 子 agent 并发限制 |
| `sandbox` | object | `null` | Docker 沙箱配置（见 Sandbox）|
| `memory` | object | `null` | 记忆系统配置（见 Memory）|
| `compaction` | object | `null` | 会话压缩配置（见 Compaction）|
| `contextPruning` | object | 启用 | Context 剪枝配置（见 Context Pruning）|

### `agents.defaults.subagents`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `maxConcurrent` | integer | `20` | 全局最大并发子 agent 会话数 |
| `maxSpawnDepth` | integer | `1` | 最大嵌套深度（1–5）|
| `maxChildrenPerAgent` | integer | `5` | 每个父 agent 最大子 agent 数（1–20）|
| `archiveAfterMinutes` | integer | `60` | 自动归档空闲子 agent 会话 |
| `model` | string | — | 子 agent 模型覆盖 |

### `agents.defaults.memory`

`embedding_provider`、`embedding_model` 和 `max_chunk_len` 用于初始化 gateway 的 embedding 设置。其他字段在此处无效：请在每个 agent 自身的记忆配置中设置（仪表盘，或 agent API 中的 `memory_config`）。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | 启用记忆（PostgreSQL 后端）|
| `embedding_provider` | string | 自动 | 在仪表盘中添加的 provider 名称，或 `""` 表示使用第一个启用了 embedding 的 provider |
| `embedding_model` | string | `text-embedding-3-small` | Embedding 模型 ID |
| `max_results` | integer | `6` | 最大记忆搜索结果数 |
| `max_chunk_len` | integer | `1000` | 每个记忆 chunk 的最大字符数 |
| `vector_weight` | float | `0.7` | 混合搜索向量权重 |
| `text_weight` | float | `0.3` | 混合搜索全文搜索权重 |
| `min_score` | float | — | 返回结果的最低相关性分数（未设置则无下限）|

### `agents.defaults.compaction`

当会话历史超过 `maxHistoryShare` 倍上下文窗口时触发压缩。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `reserveTokensFloor` | integer | `0` | 在响应限制之外，从历史预算中额外预留的 token 数 |
| `maxHistoryShare` | float | `0.85` | 历史超过此比例的上下文窗口时触发 |
| `keepLastMessages` | integer | `4` | 压缩后保留的消息数 |
| `memoryFlush` | object | — | 压缩前记忆刷新配置 |

### `agents.defaults.compaction.memoryFlush`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | 每次触发压缩时刷新记忆 |
| `prompt` | string | — | 刷新轮次的用户 prompt |
| `systemPrompt` | string | — | 刷新轮次的系统 prompt |

### `agents.defaults.contextPruning`

剪除旧工具结果以释放上下文空间。默认对所有 agent 和 provider 启用；将 `mode` 设为 `"off"` 可禁用。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `mode` | string | `cache-ttl` | `"off"` 或 `"cache-ttl"` |
| `keepLastAssistants` | integer | `3` | 保护最后 N 条 assistant 消息不被剪除 |
| `softTrimRatio` | float | `0.3` | 上下文窗口达此比例时开始软修剪 |
| `hardClearRatio` | float | `0.5` | 上下文窗口达此比例时开始硬清除 |
| `minPrunableToolChars` | integer | `50000` | 执行操作所需的最少可剪除工具字符数 |
| `softTrim.maxChars` | integer | `6000` | 修剪超过此长度的工具结果 |
| `softTrim.headChars` | integer | `3000` | 保留修剪结果的前 N 个字符 |
| `softTrim.tailChars` | integer | `3000` | 保留修剪结果的后 N 个字符 |
| `hardClear.enabled` | boolean | `true` | 用占位符替换旧工具结果 |
| `hardClear.placeholder` | string | `[Old tool result content cleared]` | 替换文本 |

### `agents.defaults.sandbox`

基于 Docker 的代码沙箱。需要 Docker 及沙箱支持构建。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `mode` | string | `off` | `"off"`、`"non-main"` 或 `"all"`。`"non-main"` 和 `"all"` 都会对所有 agent 启用沙箱 |
| `image` | string | `goclaw-sandbox:bookworm-slim` | Docker 镜像 |
| `workspace_access` | string | `rw` | `"none"`、`"ro"`、`"rw"` |
| `scope` | string | `session` | `"session"`、`"agent"` 或 `"shared"`。无论取哪个值，每个会话都有自己的容器 |
| `memory_mb` | integer | `512` | 内存限制（MB）|
| `cpus` | float | `1.0` | CPU 限制 |
| `timeout_sec` | integer | `300` | 执行超时（秒）|
| `network_enabled` | boolean | `false` | 启用容器网络访问 |
| `read_only_root` | boolean | `true` | 只读根文件系统 |
| `setup_command` | string | — | 容器创建后运行一次的命令 |
| `user` | string | — | 容器用户（如 `"1000:1000"`、`"nobody"`）|
| `tmpfs_size_mb` | integer | `0` | tmpfs 大小（MB，0 = Docker 默认）|
| `max_output_bytes` | integer | `1048576` | 最大执行输出捕获量（默认 1 MB）|
| `idle_hours` | integer | `24` | 清理空闲超过 N 小时的容器 |
| `max_age_days` | integer | `7` | 清理超过 N 天的容器 |
| `prune_interval_min` | integer | `5` | 清理检查间隔（分钟）|

### `agents.defaults` — Evolution

Agent evolution 设置存储在 agent 记录自身的列中（通过仪表盘设置，或作为 agent API 的顶层字段），而非 `config.json`。在此记录以供参考。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `self_evolve` | boolean | `false` | 允许 agent 重写自身的 `SOUL.md`（风格/语气演变）。仅对有 agent 级 context 文件写入权限的 `predefined` agent 有效 |
| `skill_evolve` | boolean | `false` | 启用 `skill_manage` 工具——agent 可在运行期间创建、修改和删除 skill |
| `skill_nudge_interval` | integer | `15` | 触发 skill 提示前的最少工具调用次数（`0` = 使用默认值；要停止提示，请关闭 `skill_evolve`）。鼓励在复杂运行后创建 skill |

### `agents.list`

选择默认 agent，它处理尚未关联到任何 agent 且没有 binding 匹配的消息。条目不会创建或配置 agent：请在仪表盘中或使用 `goclaw agent add` 创建 agent，并在 agent 本身上设置其模型、工具、skill、工作区和沙箱。

```json
{
  "agents": {
    "list": {
      "researcher": {
        "default": true
      }
    }
  }
}
```

条目的键是数据库中已存在的 agent 的 key。

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `displayName` | string | 在 key 为 `default` 的条目上："access approved" 配对消息中使用的 bot 名称 |
| `provider` | string | 在 key 为 `default` 的条目上：子 agent 的默认 provider |
| `model` | string | 在 key 为 `default` 的条目上：子 agent 的默认模型 |
| `max_tool_calls` | integer | 总工具调用限制覆盖 |
| `default` | boolean | 标记为默认 agent。若没有标记的条目，则使用 key 为 `default` 的 agent |

---

## `channels`

消息 channel 设置。Channel 从存储在数据库中的 channel 实例运行：请在仪表盘中或使用 `goclaw channels add` 创建它们并填写 token。Gateway 不会根据 `config.json` 的此部分或 `GOCLAW_TELEGRAM_TOKEN` 之类的 token 变量启动 channel。下表列出每种 channel 的设置及其默认值；对于仪表盘中提供的设置，请在 channel 实例上设置。Gateway 仍会从 `config.json` 读取 `channels.pending_compaction` 和 `stt_*` 代理设置。

### `channels.telegram`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 Telegram channel |
| `token` | string | — | Bot token（放在环境变量中）|
| `proxy` | string | — | HTTP 代理 URL |
| `allow_from` | string[] | — | 用户 ID 白名单 |
| `dm_policy` | string | `pairing` | `"pairing"`、`"allowlist"`、`"open"`、`"disabled"` |
| `group_policy` | string | `pairing` | `"open"`、`"pairing"`、`"allowlist"`、`"disabled"` |
| `require_mention` | boolean | `true` | 群组中需要 @bot 提及 |
| `history_limit` | integer | `200` | 上下文待处理群组消息最大数（`0` = 使用默认值）|
| `dm_stream` | boolean | `false` | 私信渐进式流式传输 |
| `group_stream` | boolean | `false` | 群组渐进式流式传输 |
| `draft_transport` | boolean | `true` | 私信流式传输使用草稿消息 API（隐形预览，无逐次编辑通知）|
| `reasoning_stream` | boolean | `true` | provider 发出 thinking 事件时将扩展思考作为单独消息显示 |
| `reaction_level` | string | `off` | `"off"`、`"minimal"`、`"full"` — 状态 emoji 反应 |
| `media_max_bytes` | integer | `20971520` | 最大媒体下载大小（默认 20 MB）|
| `link_preview` | boolean | `true` | 启用 URL 预览 |
| `force_ipv4` | boolean | `false` | 所有 Telegram API 请求强制使用 IPv4（IPv6 路由异常时使用）|
| `stt_proxy_url` | string | — | 语音消息的语音转文字代理 URL |
| `voice_agent_id` | string | — | 将语音消息路由到此 agent |
| `groups` | object | — | 按 chat ID 的群组覆盖 |

### `channels.discord`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 Discord channel |
| `token` | string | — | Bot token（放在环境变量中）|
| `dm_policy` | string | `pairing` | `"pairing"`、`"allowlist"`、`"open"`、`"disabled"` |
| `group_policy` | string | `pairing` | `"open"`、`"pairing"`、`"allowlist"`、`"disabled"` |
| `require_mention` | boolean | `true` | 需要 @bot 提及 |
| `history_limit` | integer | `200` | 上下文待处理消息最大数（`0` = 使用默认值）|

### `channels.zalo`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 Zalo OA channel |
| `token` | string | — | Zalo OA 访问 token |
| `dm_policy` | string | `pairing` | `"pairing"`、`"open"`、`"disabled"` |

### `channels.feishu`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 Feishu/Lark channel |
| `app_id` | string | — | App ID |
| `app_secret` | string | — | App secret（放在环境变量中）|
| `domain` | string | `lark` | `"lark"`（国际版）或 `"feishu"`（国内版）|
| `connection_mode` | string | `websocket` | `"websocket"` 或 `"webhook"` |
| `encrypt_key` | string | — | 事件加密密钥 |
| `verification_token` | string | — | 事件验证 token |

### `channels.whatsapp`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 WhatsApp channel |
| `allow_from` | string[] | — | 用户/群组 JID 白名单 |
| `dm_policy` | string | `"pairing"` | `"pairing"`、`"open"`、`"allowlist"`、`"disabled"` |
| `group_policy` | string | `pairing` | `"open"`、`"pairing"`、`"allowlist"`、`"disabled"` |
| `require_mention` | boolean | `false` | 仅在群组中被 @提及时回复 |
| `history_limit` | int | `200` | 群组上下文最大待处理消息数（`0` = 使用默认值） |
| `block_reply` | boolean | — | 覆盖 gateway block_reply（nil=继承） |

### `channels.slack`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 Slack channel |
| `bot_token` | string | — | Bot User OAuth Token（`xoxb-...`）|
| `app_token` | string | — | Socket Mode 的 App-Level Token（`xapp-...`）|
| `user_token` | string | — | 可选的 User OAuth Token（`xoxp-...`），用于自定义 bot 身份 |
| `allow_from` | string[] | — | 用户 ID 白名单 |
| `dm_policy` | string | `pairing` | `"pairing"`、`"allowlist"`、`"open"`、`"disabled"` |
| `group_policy` | string | `pairing` | `"open"`、`"pairing"`、`"allowlist"`、`"disabled"` |
| `require_mention` | boolean | `true` | 频道中需要 @bot 提及 |
| `history_limit` | integer | `200` | 上下文待处理消息最大数（`0` = 使用默认值）|
| `dm_stream` | boolean | `false` | 私信渐进式流式传输 |
| `group_stream` | boolean | `false` | 群组渐进式流式传输 |
| `native_stream` | boolean | `false` | 如可用则使用 Slack ChatStreamer API |
| `reaction_level` | string | `off` | `"off"`、`"minimal"`、`"full"` — 状态 emoji 反应 |
| `block_reply` | boolean | — | 覆盖 gateway 的 `block_reply`（未设置 = 继承）|
| `debounce_delay` | integer | `300` | 派发快速消息前的延迟（毫秒，0 = 禁用）|
| `thread_ttl` | integer | `24` | 线程参与过期时间（小时，0 = 始终需要 @提及）|
| `media_max_bytes` | integer | `20971520` | 最大文件下载大小（默认 20 MB）|

### `channels.zalo_personal`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 Zalo 个人 channel |
| `allow_from` | string[] | — | 用户 ID 白名单 |
| `dm_policy` | string | `allowlist` | `"pairing"`、`"allowlist"`、`"open"`、`"disabled"` |
| `group_policy` | string | `allowlist` | `"open"`、`"pairing"`、`"allowlist"`、`"disabled"` |
| `require_mention` | boolean | `true` | 群组中需要 @bot 提及 |
| `history_limit` | integer | `200` | 上下文待处理群组消息最大数（`0` = 使用默认值）|
| `credentials_path` | string | — | 已保存的会话 cookie JSON 路径 |
| `block_reply` | boolean | — | 覆盖 gateway 的 `block_reply`（未设置 = 继承）|

### `channels.pending_compaction`

当群组积累的待处理消息数超过 `threshold` 时，由 LLM 对旧消息进行摘要后再发送给 agent，末尾保留 `keep_recent` 条原始消息。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `threshold` | integer | `200` | 待处理消息数超过此值时触发压缩 |
| `keep_recent` | integer | `40` | 压缩后保留的最近原始消息数 |
| `max_tokens` | integer | `4096` | LLM 摘要调用的最大输出 token |
| `provider` | string | — | 摘要使用的 LLM provider（空 = 使用 agent 的 provider）|
| `model` | string | — | 摘要使用的模型（空 = 使用 agent 的模型）|

---

## `gateway`

此处的大多数值在启动时会复制到数据库表 `system_configs`（表中已有的键保持不变），此后数据库中的值会覆盖 `config.json`。这适用于 `rate_limit_rpm`、`max_message_chars`、`injection_action`、`inbound_debounce_ms`、`block_reply`、`tool_status`、`task_recovery_interval_sec`、`background_provider` 和 `background_model`，以及其他部分的少数键：默认的 provider、模型、`context_window` 和 `max_tool_iterations`；embedding 设置；`agents.defaults.allowed_paths`；`tools.profile`、`tools.rate_limit_per_hour`、`tools.scrub_credentials` 和 `tools.browser.*`；通用的 `tts.*` 设置；`cron.default_timezone`；以及 `channels.pending_compaction`。首次启动后，请通过仪表盘或 `config.patch` RPC 方法修改它们。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `host` | string | `0.0.0.0` | 监听主机 |
| `port` | integer | `18790` | 监听端口 |
| `token` | string | — | 认证 Bearer token（放在环境变量中）|
| `owner_ids` | string[] | — | 具有管理员/所有者权限的用户 ID |
| `allowed_origins` | string[] | `[]` | 允许的 WebSocket CORS 来源（空 = 允许所有）|
| `max_message_chars` | integer | `32000` | 最大传入消息长度 |
| `inbound_debounce_ms` | integer | `0` | 静默窗口（毫秒），合并来自同一发送者/会话的快速到达的 channel/Web Chat 消息。`0` 对文本禁用防抖，但带媒体的消息仍遵循内置的媒体下限，使多附件突发合并为一次运行。Agent 可通过每个 agent 的 `agent_config.inbound_debounce_ms` 覆盖 |
| `rate_limit_rpm` | integer | `20` | 每分钟请求数的速率限制，WebSocket 聊天按用户计数，HTTP 聊天 API 按 token 计数（0 = 禁用）|
| `injection_action` | string | `warn` | `"off"`、`"log"`、`"warn"`、`"block"` — 提示注入响应方式 |
| `block_reply` | boolean | `false` | 工具迭代期间向用户传送中间文本 |
| `tool_status` | boolean | `true` | 工具执行期间在流式预览中显示工具名称 |
| `task_recovery_interval_sec` | integer | `300` | 团队任务恢复检查间隔 |
| `quota` | object | — | 按用户请求配额配置 |

---

## `tools`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `profile` | string | — | 工具配置预设：`"minimal"`、`"coding"`、`"messaging"`、`"full"` |
| `allow` | string[] | — | 显式工具白名单（工具名或 `"group:xxx"`）|
| `deny` | string[] | — | 显式工具黑名单 |
| `alsoAllow` | string[] | — | 追加白名单——与 profile 合并而不移除现有工具 |
| `byProvider` | object | — | 按 provider 名称的工具策略覆盖 |
| `rate_limit_per_hour` | integer | `150` | 每会话每小时最大工具调用数 |
| `scrub_credentials` | boolean | `true` | 从工具输出中清除密钥 |

### `tools.shellDenyGroups`

在全局级别启用或禁用各 shell deny-group。默认所有 group 均启用（其命令被拦截）。此配置支持运行时热重载——从仪表盘或使用 `config.patch` 保存的更改立即生效，无需重启 gateway。Per-agent 覆盖优先级高于此全局值。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `tools.shellDenyGroups` | `map[string]bool` | `{}` （拦截所有 group） | 按 group 名称覆盖：`false` 允许该 group，`true` 拦截该 group。示例：`{"package_install": false}` 允许包安装命令，并继续拦截其他所有 group |

**常用 deny-group：**

| Group 名称 | 被拦截的命令类型 |
|-----------|----------------|
| `package_install` | pip、npm、apt、brew 等 |
| `env_dump` | printenv、env、export -p 等 |

> 另见：[安全加固](/deployment/security-hardening)，了解如何与 per-agent shell policy 组合使用。

### `tools.commandKeywordAllowlist`

一组有作用域的规则，允许产品/安全词汇出现在带 credential 的 CLI 内容参数中，而不禁用按命令路径的 deny pattern。每条规则将 bypass 收窄到特定命令（可选地包括 subcommand、参数位置和关键词）。

```json
{
  "tools": {
    "commandKeywordAllowlist": [
      {
        "id": "gh-issue-secret",
        "command": "gh",
        "subcommands": ["issue", "create"],
        "keywords": ["password", "token"],
        "reason": "安全 issue 标题中合理出现 credential 词汇"
      }
    ]
  }
}
```

| Field | Type | 默认值 | 描述 |
|-------|------|--------|------|
| `id` | string | — | 可选的规则标识符 |
| `command` | string | — | 规则适用的命令（如 `"gh"`） |
| `subcommands` | string[] | — | 规则作用的 subcommand |
| `args` | string[] | — | 规则匹配的具体参数值 |
| `argPositions` | integer[] | — | 从 0 开始的参数位置（在匹配的 subcommand 之后） |
| `keywords` | string[] | — | 匹配参数中允许的词汇 |
| `reason` | string | — | 说明此 bypass 存在原因的备注 |
| `enabled` | boolean | `true` | 设为 `false` 以禁用规则（省略 = 启用） |

---

### `tools.web_search`

Web 搜索不在 `config.json` 中配置。其设置属于内置工具 `web_search`，存储在数据库中：一个全局设置，以及一个优先于它的可选 tenant 覆盖。请在仪表盘中编辑，或使用 `PUT /v1/tools/builtin/web_search`（全局）和 `PUT /v1/tools/builtin/web_search/tenant-config`（tenant）。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `provider_order` | string[] | — | 按优先级排列的搜索 provider 列表。GoClaw 依次尝试每个 provider，失败时回退到下一个。示例：`["exa", "tavily", "brave", "duckduckgo"]` |
| `<provider>.enabled` | boolean | `true` | 设为 `false` 可跳过 `exa`、`tavily` 或 `brave` |
| `<provider>.max_results` | integer | `5` | 该 provider 的最大搜索结果数 |
| `<provider>.api_key` | string | — | `exa`、`tavily` 或 `brave` 的 API key。保存设置时会移至 `config_secrets` 表 |

**可用 provider：**

| Provider | 需要 API key | 说明 |
|----------|------------|------|
| `exa` | 是 | Exa AI 神经搜索 |
| `tavily` | 是 | Tavily 搜索 API |
| `brave` | 是 | Brave Search API |
| `duckduckgo` | 否 | 免费回退，始终是最后手段 |

> **DuckDuckGo 回退：** 如果 `provider_order` 中没有其他 provider 成功，`duckduckgo` 始终作为最后尝试，即使未明确列出。DuckDuckGo 无需 API key。

### `tools.web_fetch`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `policy` | string | `allow_all` | `"allow_all"` 或 `"allowlist"`（仅允许 `allowed_domains` 中的域名）|
| `allowed_domains` | string[] | — | `policy` 为 `"allowlist"` 时允许的域名，例如 `["github.com", "*.example.com"]` |
| `blocked_domains` | string[] | — | 始终封锁的域名，与策略无关 |

### `tools.browser`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | 启用浏览器自动化工具 |
| `headless` | boolean | `true` | 无头模式运行浏览器 |
| `remote_url` | string | — | 连接到远程浏览器（Chrome DevTools Protocol URL）|

### `tools.execApproval`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `security` | string | `full` | `"deny"`、`"allowlist"`（使用 `allowlist` 中的模式）或 `"full"`|
| `ask` | string | `off` | `"off"`、`"on-miss"`（命令不在 allowlist 中时询问）或 `"always"` |
| `allowlist` | string[] | — | 允许命令的 glob 模式 |

### `tools.mcp_servers`

MCP server 配置对象，以唯一的 server 名称为键（例如 `{"filesystem": { ... }}`）。每个条目：

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `transport` | string | `"stdio"`、`"sse"`、`"streamable-http"` |
| `command` | string | Stdio：要执行的命令 |
| `args` | string[] | Stdio：命令参数 |
| `url` | string | SSE/HTTP：server URL |
| `headers` | object | SSE/HTTP：额外 HTTP 请求头，按原样发送 |
| `env` | object | Stdio：额外环境变量 |
| `tool_prefix` | string | 可选的工具名称前缀 |
| `timeout_sec` | integer | 请求超时（默认 60）|
| `enabled` | boolean | 启用/禁用 server |

---

## `skills`

技能存储系统配置。

| Field | Type | 默认值 | 描述 |
|-------|------|--------|------|
| `storage_dir` | string | `{dataDir}/skills-store/` | 不生效：技能内容始终存储在 `{dataDir}/skills-store/` |
| `max_upload_size_mb` | integer | `20` | 每个技能 ZIP 上传的大小上限（MB）。限制在 1–500 范围内；超出范围的值会贴到最近的边界。也可通过 `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` 或 system config 键 `skills.max_upload_size_mb` 设置 |

### `skills.slash_commands`

控制通过显式 slash-command 激活技能。

| Field | Type | 默认值 | 描述 |
|-------|------|--------|------|
| `enabled` | boolean | — | 启用 slash-command 技能激活 |
| `suggest_not_found` | boolean | — | 当 slash command 无匹配时建议相似技能 |
| `partial_matching` | boolean | `false` | 按命令名部分匹配技能 |
| `prefix` | string | `/` | slash-command 前缀 |

---

## `providers`

静态 provider 配置。大多数 provider 的 API key 也可通过环境变量设置（如 `GOCLAW_OPENAI_API_KEY`）——参见[环境变量](/env-vars)。Novita 没有对应的环境变量：请在此处设置其 key，或在仪表盘中添加该 provider。

### `providers.novita`

Novita AI — OpenAI 兼容端点。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `api_key` | string | — | Novita AI API key |
| `api_base` | string | `https://api.novita.ai/openai` | API base URL |

```json
{
  "providers": {
    "novita": {
      "api_key": "your-novita-api-key"
    }
  }
}
```

---

## `sessions`

会话范围是固定的。这些设置已弃用；其他值会被忽略，并在启动时给出警告。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `scope` | string | `per-sender` | 始终为 `"per-sender"`（每个用户独立会话）|
| `dm_scope` | string | `per-channel-peer` | 始终为 `"per-channel-peer"`（私信按 channel 和对端分开）|

### 按会话队列并发

每个会话通过独立队列运行，该队列限制单个会话可同时执行的 agent 运行数。Channel 消息的限制是固定的，无法配置：

| 会话 | 最大并发运行数 |
|---------|-----------------------|
| 私信 | `1`（串行，不重叠）|
| 群组 | `3`（多名成员可同时聊天）|

---

## `tts`

文字转语音输出。配置 provider 并可选择启用自动 TTS。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `provider` | string | — | TTS provider：`"openai"`、`"elevenlabs"`、`"edge"`、`"minimax"`、`"gemini"` |
| `auto` | string | `off` | 自动朗读时机：`"off"`、`"always"`、`"inbound"`（仅回复语音）、`"tagged"` |
| `mode` | string | `final` | 朗读哪些响应：`"final"`（仅完整回复）或 `"all"`（每个流式 chunk）|
| `max_length` | integer | `1500` | 截断前的最大文本长度 |
| `timeout_ms` | integer | `30000` | TTS API 超时（毫秒）|

### `tts.openai`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `api_key` | string | — | OpenAI API key（放在环境变量：`GOCLAW_TTS_OPENAI_API_KEY`）|
| `api_base` | string | — | 自定义端点 URL |
| `model` | string | `gpt-4o-mini-tts` | TTS 模型 |
| `voice` | string | `alloy` | 声音名称 |

### `tts.elevenlabs`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `api_key` | string | — | ElevenLabs API key（放在环境变量：`GOCLAW_TTS_ELEVENLABS_API_KEY`）|
| `base_url` | string | — | 自定义 base URL |
| `voice_id` | string | `pMsXgVXv3BLzUgSXRplE` | 声音 ID |
| `model_id` | string | `eleven_multilingual_v2` | 模型 ID |

### `tts.edge`

Microsoft Edge TTS——免费，无需 API key，始终可用。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `voice` | string | `en-US-MichelleNeural` | 声音名称（SSML 兼容）|
| `rate` | string | `+0%` | 语速调整（如 `"+10%"`、`"-5%"`）|

### `tts.minimax`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `api_key` | string | — | MiniMax API key（放在环境变量：`GOCLAW_TTS_MINIMAX_API_KEY`）|
| `group_id` | string | — | MiniMax GroupId（必填；放在环境变量：`GOCLAW_TTS_MINIMAX_GROUP_ID`）|
| `api_base` | string | `https://api.minimax.io/v1` | API base URL |
| `model` | string | `speech-02-hd` | TTS 模型 |
| `voice_id` | string | `Wise_Woman` | 声音 ID |

### `tts.gemini`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `api_key` | string | — | Google Gemini API key |
| `api_base` | string | — | 自定义端点 URL |
| `voice` | string | `Kore` | 声音名称 |
| `model` | string | `gemini-3.1-flash-tts-preview` | TTS 模型 |
| `speakers` | string | — | 用于多说话人输出的 JSON 编码说话人列表 |

---

## `cron`

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `default_timezone` | string | — | 未按任务设置时 cron 表达式的 IANA 时区（如 `"Asia/Shanghai"`、`"America/New_York"`）|
| `job_timeout` | string | `10m` | 单次任务运行的最长时间（Go duration）|

失败的任务最多重试 3 次，退避时间从 2 秒开始，上限为 30 秒。`max_retries`、`retry_base_delay` 和 `retry_max_delay` 字段会被接受，但不会改变这一行为。

---

## `telemetry`

OpenTelemetry OTLP 导出。需要构建标签 `otel`（`go build -tags otel`）。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | 启用 OTLP 导出 |
| `endpoint` | string | — | OTLP 端点（如 `"localhost:4317"`）|
| `protocol` | string | `grpc` | `"grpc"` 或 `"http"` |
| `insecure` | boolean | `false` | 跳过 TLS 验证（本地开发）|
| `service_name` | string | `goclaw-gateway` | OTEL 服务名称 |
| `headers` | object | — | 额外请求头（云端后端的认证 token）|

---

## `tailscale`

Tailscale tsnet 监听器。需要构建标签 `tsnet`（`go build -tags tsnet`）。

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `hostname` | string | Tailscale 机器名（如 `"goclaw-gateway"`）|
| `state_dir` | string | 持久化状态目录（默认：`os.UserConfigDir/tsnet-goclaw`）|
| `ephemeral` | boolean | 退出时移除 Tailscale 节点（默认 false）|
| `enable_tls` | boolean | 使用 `ListenTLS` 自动获取 HTTPS 证书 |

> Auth key 永远不放在 config.json 中——只能通过 `GOCLAW_TSNET_AUTH_KEY` 环境变量设置。

---

## `bindings`

将特定 channel/用户路由到指定 agent。每个条目：

```json
{
  "bindings": [
    {
      "agentId": "researcher",
      "match": {
        "channel": "telegram",
        "peer": { "kind": "direct", "id": "123456789" }
      }
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `agentId` | string | 目标 agent 的 key |
| `match.channel` | string | Channel 名称：`"telegram"`、`"discord"`、`"slack"` 等 |
| `match.accountId` | string | Bot 账户 ID（可选）|
| `match.peer.kind` | string | `"direct"` 或 `"group"` |
| `match.peer.id` | string | 聊天或群组 ID |
| `match.guildId` | string | Discord guild ID（可选）|

---

## 团队设置（JSONB）

团队设置存储在 `agent_teams.settings` JSONB 中，通过仪表盘配置，而非 `config.json`。主要字段：

### `blocker_escalation`

控制任务的 `"blocker"` 评论是否触发自动失败并上报给 lead。

```json
{
  "blocker_escalation": {
    "enabled": true
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `blocker_escalation.enabled` | boolean | `true` | 为 true 时，`comment_type = "blocker"` 的任务评论会自动使任务失败并上报给 team lead |

### `escalation_mode`

控制升级消息如何传递给 team lead。

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `escalation_mode` | string | — | 升级事件的传递方式：`"notify"`（发布到 lead 的会话）或 `""`（静默）|
| `escalation_actions` | string[] | — | 升级时的额外操作（如 `["notify"]`）|

---

## v3 配置键

以下配置项在 v3 中新增或正式化。大多数通过 dashboard 管理，而非直接在 `config.json` 中设置。

### 知识库（Knowledge Vault）

知识库没有按 agent 的开关。异步丰富（自动摘要 + 语义关联）对整个 gateway 运行，自动关联的相似度阈值固定为 `0.7`。你可以在 `gateway` 部分选择它使用的 LLM：

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `gateway.background_provider` | string | — | 后台 worker（包括知识库丰富）使用的 LLM provider（空 = 默认 agent provider） |
| `gateway.background_model` | string | — | 后台 worker 使用的模型 |

### 进化（Evolution）

Agent 进化设置按 agent 存储。两个 `self_evolution_*` 标志存储在 agent 的 `other_config` 中；其他是 agent 记录自身的字段。

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `self_evolution_metrics` | boolean | `false` | 为该 agent 记录进化指标 |
| `self_evolution_suggestions` | boolean | `false` | 为该 agent 运行进化 cron（分析 + 评估）。还需要启用 `self_evolution_metrics` |
| `self_evolve` | boolean | `false` | 允许 agent 重写自己的 `SOUL.md` |
| `skill_evolve` | boolean | `false` | 启用 `skill_manage` 工具进行技能创建/修补 |
| `skill_nudge_interval` | integer | `15` | 触发技能提示前的工具调用次数（`0` = 使用默认值） |

### 版本（Edition，多租户）

Edition 是整个 gateway 进程的预设，取值为 `standard` 或 `lite`，不是 `config.json` 或按 tenant 的设置。通过 `GOCLAW_EDITION` 环境变量选择；未设置时，GoClaw 在使用 PostgreSQL 时采用 `standard`，使用 SQLite 时采用 `lite`。除其他限制外，它设定：

| 限制 | `standard` | `lite` |
|-------|------------|--------|
| 最大并发子 agent 会话数 | 无 edition 限制 | `2` |
| 最大子 agent 嵌套深度 | 无 edition 限制 | `1` |

---

## 最小可用示例

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.goclaw/workspace",
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4-5-20250929",
      "max_tool_iterations": 30
    }
  },
  "gateway": {
    "host": "0.0.0.0",
    "port": 18790
  }
}
```

密钥（`GOCLAW_GATEWAY_TOKEN`、`GOCLAW_OPENROUTER_API_KEY`、`GOCLAW_POSTGRES_DSN`）放在 `.env.local` 中。

---

## 下一步

- [环境变量](/env-vars) — 各类别的完整环境变量参考
- [CLI 命令](/cli-commands) — `goclaw onboard` 交互式生成此文件
- [数据库 Schema](/database-schema) — agent 和 provider 在 PostgreSQL 中的存储方式

<!-- goclaw-source: d85bf171 | 更新: 2026-06-07 -->
