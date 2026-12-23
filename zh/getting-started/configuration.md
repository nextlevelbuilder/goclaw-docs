> 翻译自 [English version](/configuration)

# 配置

> 如何通过 config.json 和环境变量配置 GoClaw。

## 概述

GoClaw 使用两层配置：`config.json` 文件用于结构性配置，环境变量用于密钥。配置文件支持 JSON5（允许注释），在启动时读取，因此手动编辑后请重启 gateway。

> **部分值会迁移到数据库。** 启动时，GoClaw 会将一组 `config.json` 值复制到 `system_configs` 表（表中已有的键保持不变），此后数据库中的值会覆盖该文件。这包括默认的 provider、模型、`context_window` 和 `max_tool_iterations`；embedding 设置；`agents.defaults.allowed_paths`；大多数 `gateway.*` 行为设置（`rate_limit_rpm`、`max_message_chars`、`inbound_debounce_ms` 等）；`tools.profile`、`tools.rate_limit_per_hour`、`tools.scrub_credentials` 和 `tools.browser.*`；通用的 `tts.*` 设置；`cron.default_timezone`；以及 `channels.pending_compaction`。首次启动后，请在 dashboard 中（或使用 `config.patch` RPC 方法）修改这些值，而不是在文件中修改。

## 配置文件位置

默认情况下，GoClaw 在当前目录查找 `config.json`。可通过以下方式覆盖：

```bash
export GOCLAW_CONFIG=/path/to/config.json
```

## 配置结构

顶层配置一览：

```jsonc
{
  "gateway": { ... },      // HTTP/WS 服务器设置、认证、配额
  "agents": {              // Agent 默认值 + 默认 agent 选择
    "defaults": {
      "memory": { ... },         // 语义记忆（embedding、检索）
      "compaction": { ... },     // 上下文压缩阈值
      "contextPruning": { ... }, // 上下文裁剪策略
      "subagents": { ... },      // 子 agent 并发限制
      "sandbox": { ... }         // Docker 沙箱默认值
    },
    "list": { ... }
  },
  "providers": { ... },    // LLM provider 设置
  "channels": { ... },     // Channel 设置（channel 本身存储在数据库中）
  "tools": { ... },        // 工具策略、MCP 服务器
  "tts": { ... },          // 文字转语音
  "sessions": { ... },     // Session 范围
  "cron": { ... },         // Cron 设置（任务存储在数据库中）
  "bindings": [ ... ],     // 按 channel/peer 的 agent 路由
  "telemetry": { ... },    // OpenTelemetry 导出
  "tailscale": { ... }     // Tailscale/tsnet 网络
}
```

**重要：** `config.json` 中的值按字面使用——文件内没有从环境变量读取密钥的语法。请改为设置对应的 `GOCLAW_*` 环境变量，它会覆盖该配置字段：

- `GOCLAW_OPENROUTER_API_KEY` → 设置 `providers.openrouter.api_key`
- `GOCLAW_TTS_OPENAI_API_KEY` → 设置 `tts.openai.api_key`

请始终不要将 API key、token、密码等敏感值写入 `config.json`：使用这些环境变量（完整列表见[环境变量](/env-vars)），或在 dashboard 中输入。

## 环境变量

### 必需

| 变量 | 用途 |
|------|------|
| `GOCLAW_GATEWAY_TOKEN` | API/WebSocket 认证的 Bearer token |
| `GOCLAW_ENCRYPTION_KEY` | 用于加密数据库凭证的 AES-256-GCM 密钥 |
| `GOCLAW_POSTGRES_DSN` | PostgreSQL 连接字符串 |

### Provider API Key

| 变量 | Provider |
|------|----------|
| `GOCLAW_ANTHROPIC_API_KEY` | Anthropic |
| `GOCLAW_OPENAI_API_KEY` | OpenAI |
| `GOCLAW_OPENROUTER_API_KEY` | OpenRouter |
| `GOCLAW_GROQ_API_KEY` | Groq |
| `GOCLAW_GEMINI_API_KEY` | Google Gemini |
| `GOCLAW_DEEPSEEK_API_KEY` | DeepSeek |
| `GOCLAW_MISTRAL_API_KEY` | Mistral |
| `GOCLAW_XAI_API_KEY` | xAI |
| `GOCLAW_MINIMAX_API_KEY` | MiniMax |
| `GOCLAW_COHERE_API_KEY` | Cohere |
| `GOCLAW_PERPLEXITY_API_KEY` | Perplexity |
| `GOCLAW_DASHSCOPE_API_KEY` | DashScope（阿里云模型服务 — Qwen API） |
| `GOCLAW_BAILIAN_API_KEY` | Bailian（阿里云模型服务 — Coding Plan） |
| `GOCLAW_ZAI_API_KEY` | ZAI |
| `GOCLAW_ZAI_CODING_API_KEY` | ZAI Coding |
| `GOCLAW_OLLAMA_CLOUD_API_KEY` | Ollama Cloud |

### 可选

| 变量 | 默认值 | 用途 |
|------|--------|------|
| `GOCLAW_CONFIG` | `./config.json` | 配置文件路径 |
| `GOCLAW_WORKSPACE` | `~/.goclaw/workspace` | Agent 工作目录 |
| `GOCLAW_DATA_DIR` | `~/.goclaw/data` | 数据目录 |
| `GOCLAW_REDIS_DSN` | — | 可选缓存后端的 Redis DSN（需要使用 `-tags redis` 构建） |
| `GOCLAW_TSNET_AUTH_KEY` | — | Tailscale 认证密钥 |
| `GOCLAW_TRACE_VERBOSE` | `0` | 设为 `1` 开启调试 LLM trace |

## 热重载

GoClaw 不监控 `config.json`：直接在文件中所做的编辑只有在重启 gateway 后才会生效。

从 dashboard 保存的更改（或使用 `config.apply` / `config.patch` RPC 方法所做的更改）会写入文件并更新正在运行的 gateway。配额限制、默认 cron 时区、web fetch 策略、shell deny groups 和 TTS 设置会立即生效。

**例外：** 仅在启动时读取的设置需要重启。其中包括 gateway 的 host、port 和限速，沙箱、压缩和上下文裁剪的默认值，MCP 服务器，以及在 `config.json` 中定义的 provider 凭证。

## Gateway 配置

```jsonc
"gateway": {
  "host": "0.0.0.0",
  "port": 18790,
  // token：在环境变量中设置 GOCLAW_GATEWAY_TOKEN
  "owner_ids": ["user123"],
  "max_message_chars": 32000,
  "rate_limit_rpm": 20,
  "allowed_origins": ["https://app.example.com"],
  "injection_action": "warn",
  "inbound_debounce_ms": 0,
  "block_reply": false,
  "tool_status": true,
  "quota": {
    "enabled": true,
    "default": { "hour": 100, "day": 500 },
    "providers": { "anthropic": { "hour": 50 } },
    "channels": { "telegram": { "day": 200 } },
    "groups": { "group_vip": { "hour": 0 } }
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `host` | string | `"0.0.0.0"` | 绑定地址 |
| `port` | int | `18790` | HTTP/WS 端口 |
| `token` | string | — | WS/HTTP 认证的 Bearer token（通过 `GOCLAW_GATEWAY_TOKEN` 设置） |
| `owner_ids` | []string | — | 具有"所有者"角色的发送者 ID：可完全访问 session、agent 和 cron 任务。配额和限速仍适用于所有者 |
| `max_message_chars` | int | `32000` | 最大入站消息长度 |
| `rate_limit_rpm` | int | `20` | 每分钟请求数限制，WebSocket 聊天按用户计数，HTTP 聊天 API 按 token 计数；`0` = 禁用 |
| `allowed_origins` | []string | — | WebSocket CORS 白名单；空 = 允许全部 |
| `injection_action` | string | `"warn"` | 提示词注入响应：`"log"`、`"warn"`、`"block"`、`"off"` |
| `inbound_debounce_ms` | int | `0` | 合并此窗口（毫秒）内的快速消息；`0` = 对文本禁用。该值为 `0` 或更小时，带媒体的消息始终使用 1000 毫秒窗口 |
| `block_reply` | bool | `false` | 为 true 时，在工具迭代期间向用户发送中间文本；`false` 时保持隐藏 |
| `tool_status` | bool | `true` | 在流式预览中显示工具名称 |
| `task_recovery_interval_sec` | int | `300` | 检查并恢复停滞团队任务的频率（秒） |
| `quota` | object | — | 每用户/组请求配额（见下方） |

**配额字段**（`quota.default`、`quota.providers.*`、`quota.channels.*`、`quota.groups.*`）：

| 字段 | 类型 | 说明 |
|------|------|------|
| `hour` | int | 每小时最大请求数；`0` = 无限制 |
| `day` | int | 每天最大请求数 |
| `week` | int | 每周最大请求数 |

## Agent 配置

### 默认值

Agent 存储在数据库中，每条 agent 记录都有自己的 provider、模型、`max_tokens`、`context_window`、`max_tool_iterations` 和 agent 类型。请在 dashboard 中直接修改 agent 上的这些值。`agents.defaults` 提供整个 gateway 范围的值：

- `contextPruning` 和 `sandbox` 适用于所有没有自身设置的 agent。
- `compaction` 仅适用于记录中没有压缩配置的 agent。在 dashboard 中、通过 CLI 或 HTTP API 创建的 agent 都有自己的压缩配置，因此请在 agent 上修改压缩设置。
- `workspace` 是基础工作目录，`subagents` 设置子 agent 限制。
- `provider` 和 `model` 用于通过 WebSocket 创建且未指定它们的 agent、子 agent，并作为后台 worker 的回退值。

Agent 运行始终使用 `0.7` 的 temperature。

```jsonc
"agents": {
  "defaults": {
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "max_tokens": 8192,
    "temperature": 0.7,
    "max_tool_iterations": 30,
    "max_tool_calls": 25,
    "context_window": 200000,
    "workspace": "~/.goclaw/workspace",
    "restrict_to_workspace": true,
    "bootstrapMaxChars": 20000,
    "bootstrapTotalMaxChars": 24000
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `provider` | string | — | LLM provider ID |
| `model` | string | — | 模型名称 |
| `max_tokens` | int | — | 最大输出 token 数 |
| `temperature` | float | `0.7` | 采样温度 |
| `max_tool_iterations` | int | `30` | 每次请求最大 LLM→工具循环次数 |
| `max_tool_calls` | int | `25` | 每次请求最大工具调用总次数 |
| `context_window` | int | — | 上下文窗口大小（token） |
| `agent_type` | string | — | 不应用于 agent。类型存储在 agent 记录中，新 agent 创建为 `predefined`（持久上下文：跨 session 共享 identity/soul 文件 + 每用户 USER.md） |
| `workspace` | string | `"~/.goclaw/workspace"` | 文件操作的工作目录 |
| `restrict_to_workspace` | bool | `true` | 阻止访问工作目录外的文件。Agent 运行始终受限，因此设为 `false` 不会为 agent 开放文件访问 |
| `bootstrapMaxChars` | int | `20000` | 单个 bootstrap 文档的最大字符数 |
| `bootstrapTotalMaxChars` | int | `24000` | 所有 bootstrap 文档的最大总字符数 |

> **注意：** `intent_classify` 不是 config.json 字段，而是通过 Dashboard 按 agent 配置（Agent 设置 → Behavior & UX 部分），存储在数据库的 agent 记录中。

### 每 Agent 覆盖

`agents.list` 不会创建或配置 agent。请在 dashboard 中或使用 `goclaw agent add` 创建 agent，然后在 agent 本身上设置其模型、工具、skill、工作目录和沙箱。该列表的主要用途是选择默认 agent。默认 agent 处理尚未关联到任何 agent 且没有 binding 匹配的消息：

```jsonc
"agents": {
  "list": {
    "code-helper": {
      "max_tool_calls": 40,
      "default": true
    }
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| *（条目键）* | string | 数据库中已存在的 agent 的 key |
| `default` | bool | 标记为未匹配请求的默认 agent。若没有标记的条目，则使用 key 为 `default` 的 agent |
| `displayName` | string | 在 key 为 `default` 的条目上："access approved" 配对消息中使用的 bot 名称 |
| `provider` / `model` | string | 在 key 为 `default` 的条目上：子 agent 的默认 provider 和模型 |

## Memory（记忆）

语义记忆使用向量 embedding 存储和检索对话上下文。

在 `config.json` 中，`agents.defaults.memory` 只用于初始化 embedding 设置：

```jsonc
// 位于 agents.defaults 下
"memory": {
  "embedding_provider": "openai",
  "embedding_model": "text-embedding-3-small",
  "max_chunk_len": 1000
}
```

下面的其他字段在此处无效。请在每个 agent 自身的记忆配置中设置（dashboard，或 agent API 中的 `memory_config`）。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `true` | 启用语义记忆 |
| `embedding_provider` | string | 自动 | 在 dashboard 中添加的 provider 名称，或 `""` 表示使用第一个启用了 embedding 的 provider |
| `embedding_model` | string | `"text-embedding-3-small"` | Embedding 模型 |
| `max_results` | int | `6` | 每次查询检索的最大记忆块数 |
| `max_chunk_len` | int | `1000` | 每个记忆块的最大字符数 |
| `vector_weight` | float | `0.7` | 向量相似度分数的权重 |
| `text_weight` | float | `0.3` | 文本（BM25）分数的权重 |
| `min_score` | float | — | 检索的最低分数阈值（未设置则无阈值） |

## Compaction（压缩）

控制 GoClaw 何时以及如何压缩长对话历史以保持在上下文限制内。

```jsonc
// 位于 agents.defaults 下
"compaction": {
  "reserveTokensFloor": 20000,
  "maxHistoryShare": 0.85,
  "keepLastMessages": 4,
  "memoryFlush": {
    "enabled": true,
    "prompt": "",
    "systemPrompt": ""
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `reserveTokensFloor` | int | `0` | 在响应限制之外，从历史预算中额外预留的 token 数 |
| `maxHistoryShare` | float | `0.85` | 历史占上下文窗口的最大比例 |
| `keepLastMessages` | int | `4` | 始终保留最近 N 条消息 |
| `memoryFlush.enabled` | bool | `true` | 每次触发压缩时将内容刷新到记忆 |
| `memoryFlush.prompt` | string | — | 自定义摘要用户提示词 |
| `memoryFlush.systemPrompt` | string | — | 自定义摘要系统提示词 |

## Context Pruning（上下文裁剪）

在接近限制时裁剪上下文中的旧工具结果。

```jsonc
// 位于 agents.defaults 下
"contextPruning": {
  "mode": "cache-ttl",
  "keepLastAssistants": 3,
  "softTrimRatio": 0.3,
  "hardClearRatio": 0.5,
  "minPrunableToolChars": 50000,
  "softTrim": {
    "maxChars": 6000,
    "headChars": 3000,
    "tailChars": 3000
  },
  "hardClear": {
    "enabled": true,
    "placeholder": "[Old tool result content cleared]"
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `mode` | string | `"cache-ttl"` | `"cache-ttl"`（按时间裁剪）或 `"off"`。除非设为 `"off"`，否则裁剪对所有 agent 启用 |
| `keepLastAssistants` | int | `3` | 保留最近 N 个完整的 assistant 轮次 |
| `softTrimRatio` | float | `0.3` | 上下文超过此比例时开始软裁剪 |
| `hardClearRatio` | float | `0.5` | 上下文超过此比例时开始硬清除 |
| `minPrunableToolChars` | int | `50000` | 工具字符总数达到此值前不激活裁剪 |
| `softTrim.maxChars` | int | `6000` | 超过此长度的工具结果被裁剪 |
| `softTrim.headChars` | int | `3000` | 保留裁剪结果开头的字符数 |
| `softTrim.tailChars` | int | `3000` | 保留裁剪结果结尾的字符数 |
| `hardClear.enabled` | bool | `true` | 启用非常旧的工具结果的硬清除 |
| `hardClear.placeholder` | string | `"[Old tool result content cleared]"` | 替换被清除结果的文本 |

## Subagents（子 Agent）

控制 agent 如何生成子 agent。

```jsonc
// 位于 agents.defaults 下
"subagents": {
  "maxConcurrent": 20,
  "maxSpawnDepth": 1,
  "maxChildrenPerAgent": 5,
  "archiveAfterMinutes": 60,
  "model": "anthropic/claude-haiku-4-5-20251001"
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `maxConcurrent` | int | `20` | 同时运行的最大子 agent 数 |
| `maxSpawnDepth` | int | `1` | 最大嵌套深度（1–5）；`1` = 只有根 agent 可以生成 |
| `maxChildrenPerAgent` | int | `5` | 每个父 agent 的最大子 agent 数（1–20） |
| `archiveAfterMinutes` | int | `60` | 此时间后归档空闲子 agent |
| `model` | string | — | 子 agent 的默认模型（覆盖 agent 默认值） |

## Sandbox（沙箱）

基于 Docker 的代码执行隔离。可全局设置或每 agent 覆盖。

```jsonc
// 位于 agents.defaults 下
"sandbox": {
  "mode": "non-main",
  "image": "goclaw-sandbox:bookworm-slim",
  "workspace_access": "rw",
  "scope": "session",
  "memory_mb": 512,
  "cpus": 1.0,
  "timeout_sec": 300,
  "network_enabled": false,
  "read_only_root": true,
  "setup_command": "",
  "env": { "MY_VAR": "value" },
  "max_output_bytes": 1048576,
  "idle_hours": 24,
  "max_age_days": 7,
  "prune_interval_min": 5
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `mode` | string | `"off"` | `"off"`、`"non-main"` 或 `"all"`。`"non-main"` 和 `"all"` 都会对所有 agent 启用沙箱 |
| `image` | string | `"goclaw-sandbox:bookworm-slim"` | Docker 镜像 |
| `workspace_access` | string | `"rw"` | 挂载工作目录：`"none"`、`"ro"`、`"rw"` |
| `scope` | string | `"session"` | `"session"`、`"agent"` 或 `"shared"`。无论取哪个值，每个 session 都有自己的容器 |
| `memory_mb` | int | `512` | 内存限制（MB） |
| `cpus` | float | `1.0` | CPU 配额 |
| `timeout_sec` | int | `300` | 每条命令的最大执行时间 |
| `network_enabled` | bool | `false` | 允许容器内网络访问 |
| `read_only_root` | bool | `true` | 只读根文件系统 |
| `setup_command` | string | — | 容器启动时运行的 shell 命令 |
| `env` | map | — | 额外环境变量 |
| `max_output_bytes` | int | `1048576` | 每条命令的最大 stdout+stderr（默认 1 MB） |
| `idle_hours` | int | `24` | 清理空闲超过此时间的容器 |
| `max_age_days` | int | `7` | 清理超过此时间的容器 |
| `prune_interval_min` | int | `5` | 容器清理运行频率 |

## Providers（Provider）

API key 来自上文 **Provider API Key** 中列出的环境变量或 dashboard。此配置块用于非密钥设置：

```jsonc
"providers": {
  "openai":      { "api_base": "https://openai-proxy.example.com/v1" },
  "ollama":      { "host": "http://localhost:11434" },
  "claude_cli":  {
    "cli_path": "/usr/local/bin/claude",
    "model": "claude-opus-4-5",
    "base_work_dir": "/tmp/claude-work",
    "perm_mode": "bypassPermissions"
  },
  "acp": {
    "binary": "claude",
    "args": [],
    "model": "claude-sonnet-4-5",
    "work_dir": "/tmp/acp-work",
    "idle_ttl": "5m",
    "perm_mode": "approve-all"
  }
}
```

**说明：**
- 所有基于 key 的 provider（`anthropic`、`openai`、`openrouter`、`groq`、`gemini`、`deepseek`、`mistral`、`xai`、`minimax`、`cohere`、`perplexity`、`dashscope`、`bailian`、`zai`、`zai_coding`、`ollama_cloud`）都接受 `api_key` 和 `api_base`
- `ollama` — 本地 Ollama；不需要 API key，只需 `host`
- `claude_cli` — 通过 CLI 子进程运行 Claude；特殊字段：`cli_path`、`base_work_dir`、`perm_mode`
- `acp` — 通过 JSON-RPC 2.0 stdio 将任意 ACP 兼容 agent（Claude Code、Codex CLI、Gemini CLI）作为子进程编排

## Channels（Channel）

Channel 从存储在数据库中的 channel 实例运行。请在 dashboard 中或使用 `goclaw channels add` 创建它们并填写 token。Gateway 不会根据 `config.json` 的 `channels` 部分或 `GOCLAW_TELEGRAM_TOKEN` 之类的 token 变量启动 channel。下面的配置块展示每种 channel 的示例设置，表格列出默认值；对于 dashboard 中提供的设置，请在 channel 实例上设置。Gateway 仍会从 `config.json` 读取[待处理压缩](#待处理压缩pending-compaction)和 `stt_*` 代理设置。

### Telegram

```jsonc
"telegram": {
  "enabled": true,
  // token：创建 channel 时输入
  "allow_from": ["123456789"],
  "dm_policy": "pairing",
  "group_policy": "allowlist",
  "require_mention": true,
  "history_limit": 200,
  "dm_stream": false,
  "group_stream": false,
  "reaction_level": "full"
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `token` | string | — | 来自 @BotFather 的 bot token |
| `allow_from` | []string | — | 白名单用户/聊天 ID；空 = 允许所有 |
| `dm_policy` | string | `"pairing"` | 私聊访问：`"pairing"`、`"allowlist"`、`"open"`、`"disabled"` |
| `group_policy` | string | `"pairing"` | 群组访问：`"open"`、`"pairing"`、`"allowlist"`、`"disabled"` |
| `require_mention` | bool | `true` | 在群组中需要 @bot 提及 |
| `history_limit` | int | `200` | 群组上下文最大待处理消息数；`0` = 使用默认值 |
| `dm_stream` | bool | `false` | 在私聊中流式响应 |
| `group_stream` | bool | `false` | 在群组中流式响应 |
| `reaction_level` | string | `"off"` | Emoji 反应：`"off"`、`"minimal"`、`"full"` |
| `block_reply` | bool | — | 覆盖此 channel 的 gateway `block_reply`（未设置 = 继承） |

### Discord

```jsonc
"discord": {
  "enabled": true,
  // token：创建 channel 时输入
  "allow_from": [],
  "dm_policy": "open",
  "require_mention": true,
  "history_limit": 200
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `dm_policy` | string | `"pairing"` | 私聊策略：`"pairing"`、`"allowlist"`、`"open"`、`"disabled"` |
| `group_policy` | string | `"pairing"` | 服务器/频道策略 |
| `history_limit` | int | `200` | 群组上下文最大待处理消息数；`0` = 使用默认值 |
| `block_reply` | bool | — | 覆盖此 channel 的 gateway `block_reply`（未设置 = 继承） |

### Slack

```jsonc
"slack": {
  "enabled": true,
  // token：创建 channel 时输入
  "allow_from": [],
  "dm_policy": "pairing",
  "require_mention": true,
  "thread_ttl": 24
}
```

| 字段 | 说明 |
|------|------|
| `bot_token` | Bot OAuth token（`xoxb-...`） |
| `app_token` | Socket Mode 的 App 级 token（`xapp-...`） |
| `group_policy` | 频道访问策略；默认 `"pairing"` |
| `thread_ttl` | 维持 thread 上下文的小时数；`0` = 禁用 |

### WhatsApp

```jsonc
"whatsapp": {
  "enabled": true,
  "allow_from": [],
  "dm_policy": "pairing",
  "group_policy": "pairing",
  "require_mention": false,
  "history_limit": 200,
  "block_reply": false
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `group_policy` | string | `"pairing"` | 群组访问策略 |
| `history_limit` | int | `200` | 群组上下文最大待处理消息数；`0` = 使用默认值 |
| `block_reply` | bool | — | 覆盖此 channel 的 gateway `block_reply`（未设置 = 继承） |

### Zalo

```jsonc
"zalo": {
  "enabled": true,
  // token：创建 channel 时输入
  "webhook_url": "https://example.com/zalo/webhook",
  "webhook_secret": "your-webhook-secret"
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `block_reply` | bool | — | 覆盖此 channel 的 gateway `block_reply`（未设置 = 继承） |

### Larksuite（Feishu）

JSON key：`"feishu"`

```jsonc
"feishu": {
  "enabled": true,
  // 凭证：创建 channel 时输入
  "domain": "lark",
  "connection_mode": "websocket",
  "require_mention": true,
  "streaming": true
}
```

| 字段 | 说明 |
|------|------|
| `domain` | `"lark"`、`"feishu"` 或自定义 base URL |
| `connection_mode` | `"websocket"` 或 `"webhook"` |

### Zalo Personal（Zalo 个人版）

```jsonc
"zalo_personal": {
  "enabled": true,
  "allow_from": ["1234567890"],
  "dm_policy": "allowlist",
  "group_policy": "allowlist",
  "require_mention": true,
  "history_limit": 200,
  "credentials_path": "./zalo-creds.json",
  "block_reply": false
}
```

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `allow_from` | []string | — | 白名单用户 ID |
| `dm_policy` | string | `"allowlist"` | 私信访问策略 |
| `group_policy` | string | `"allowlist"` | 群组访问策略 |
| `require_mention` | bool | `true` | 群组中是否需要 @提及 |
| `history_limit` | int | `200` | 群组上下文最大待处理消息数；`0` = 使用默认值 |
| `credentials_path` | string | — | Zalo 会话凭据文件路径 |
| `block_reply` | bool | — | 覆盖此 channel 的 gateway `block_reply`（未设置 = 继承） |

### 待处理压缩（Pending Compaction）

自动压缩过长的 channel 历史记录。

```jsonc
"channels": {
  "pending_compaction": {
    "threshold": 200,
    "keep_recent": 40,
    "max_tokens": 4096,
    "provider": "openrouter",
    "model": "anthropic/claude-haiku-4-5-20251001"
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `threshold` | int | `200` | 待处理消息超过此数量时触发压缩 |
| `keep_recent` | int | `40` | 始终保留最近的消息条数 |
| `max_tokens` | int | `4096` | 压缩摘要的最大 token 数 |
| `provider` | string | — | 压缩 LLM 调用使用的 provider |
| `model` | string | — | 压缩 LLM 调用使用的模型 |

## Tools（工具）

```jsonc
"tools": {
  "profile": "coding",
  "allow": ["bash", "read_file"],
  "deny": ["web_search"],
  "alsoAllow": ["special_tool"],
  "rate_limit_per_hour": 150,
  "scrub_credentials": true,
  "execApproval": {
    "security": "allowlist",
    "ask": "on-miss"
  },
  "mcp_servers": {
    "filesystem": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"],
      "enabled": true,
      "tool_prefix": "fs_",
      "timeout_sec": 60
    }
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `profile` | string | 工具预设：`"minimal"`、`"coding"`、`"messaging"`、`"full"` |
| `allow` | []string | 明确允许的工具 ID |
| `deny` | []string | 明确禁止的工具 ID |
| `alsoAllow` | []string | 在当前 profile 基础上追加工具 |
| `rate_limit_per_hour` | int | 每小时最大工具调用次数，按 session 计数（默认 `150`；`0` = 禁用） |
| `scrub_credentials` | bool | 从工具输出中清除凭证 |

Web 搜索 provider 不在 `config.json` 中配置。请在 dashboard 的 `web_search` 工具设置中设置它们的顺序和 API key。

Web fetch 策略在 `tools.web_fetch` 下设置：`policy`（`"allow_all"` 或 `"allowlist"`）、`allowed_domains` 和 `blocked_domains`。

MCP 服务器的 `headers` 按原样发送。`env:NAME` 仅对 `HOME`、`LANG` 等少数非密钥变量有效；使用其他名称时，该服务器会被跳过。

按 agent 的工具策略还支持 `toolCallPrefix`（要从模型的工具调用名称中去除的前缀）和 `wait`（`wait` 工具的 `{ "min_ms": 0, "max_ms": 0 }` 上下限）。

## Exec Approval（执行审批）

控制代码执行安全：

**`security`** — 允许哪些命令：

| 值 | 行为 |
|----|------|
| `deny` | 阻止所有 shell 命令 |
| `allowlist` | 只执行白名单中的命令 |
| `full` | 允许所有 shell 命令 |

**`ask`** — 何时提示审批：

| 值 | 行为 |
|----|------|
| `off` | 从不询问，基于安全级别自动批准 |
| `on-miss` | 命令不在白名单时询问 |
| `always` | 每条命令都询问 |

| 场景 | 推荐设置 |
|------|----------|
| 学习/本地 | `"security": "allowlist", "ask": "on-miss"` |
| 个人使用 | `"security": "full", "ask": "always"` |
| 生产环境 | `"security": "deny", "ask": "off"` |
| 实验性 | `"security": "full", "ask": "off"` |

## TTS（文字转语音）

请将 API key 保存在环境变量（`GOCLAW_TTS_OPENAI_API_KEY`、`GOCLAW_TTS_ELEVENLABS_API_KEY`、`GOCLAW_TTS_MINIMAX_API_KEY`）中，或在 dashboard 中设置。

```jsonc
"tts": {
  "provider": "openai",
  "auto": "off",
  "mode": "final",
  "max_length": 1500,
  "openai": { "model": "gpt-4o-mini-tts", "voice": "alloy" },
  "elevenlabs": { "model_id": "eleven_multilingual_v2" },
  "edge": { "voice": "en-US-MichelleNeural" },
  "minimax": { "model": "speech-02-hd", "voice_id": "Wise_Woman" },
  "gemini": { "voice": "Kore", "model": "gemini-3.1-flash-tts-preview" }
}
```

Edge TTS 无需 API key，始终可用。

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `provider` | — | 活跃的 TTS provider：`"openai"`、`"elevenlabs"`、`"edge"`、`"minimax"`、`"gemini"` |
| `auto` | `"off"` | 自动语音模式：`"off"`、`"always"`、`"inbound"`、`"tagged"` |
| `mode` | `"final"` | 只朗读 `"final"` 响应，或朗读 `"all"` 块 |
| `max_length` | `1500` | 每次 TTS 请求的最大字符数 |
| `timeout_ms` | `30000` | TTS 请求超时（毫秒） |

## Sessions

会话作用域是固定的：每个发送者拥有自己的 session，私信按 channel 和对端分开。以下设置已弃用；其他值会被忽略，并在启动时给出警告。

```jsonc
"sessions": {
  "scope": "per-sender",
  "dm_scope": "per-channel-peer"
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `scope` | string | `"per-sender"` | 始终为 `"per-sender"` |
| `dm_scope` | string | `"per-channel-peer"` | 始终为 `"per-channel-peer"` |

> **注意：** Session 存储在由 `GOCLAW_POSTGRES_DSN` 指定的数据库中，而非由 config.json 中的字段决定。Redis（`GOCLAW_REDIS_DSN`）只是可选缓存。

## Cron

触发 agent 操作的定时任务的设置。任务本身存储在数据库中：请在 dashboard 中创建，或让 agent 安排一个任务。

```jsonc
"cron": {
  "default_timezone": "America/New_York",
  "job_timeout": "10m"
}
```

**cron 字段：**

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `default_timezone` | string | — | Cron 表达式使用的 IANA 时区（例如 `"America/New_York"`） |
| `job_timeout` | string | `"10m"` | 单次任务运行的最长时间 |

失败的任务最多重试 3 次，退避时间从 2 秒开始，上限为 30 秒。`max_retries`、`retry_base_delay` 和 `retry_max_delay` 字段会被接受，但不会改变这一行为。

## Bindings

将特定 channel/对端路由到特定 agent。

```jsonc
"bindings": [
  {
    "agentId": "code-helper",
    "match": {
      "channel": "telegram",
      "accountId": "",
      "peer": { "kind": "direct", "id": "123456789" }
    }
  },
  {
    "agentId": "support-bot",
    "match": {
      "channel": "discord",
      "guildId": "987654321"
    }
  }
]
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `agentId` | string | 目标 agent 的 key |
| `match.channel` | string | Channel 名称：`"telegram"`、`"discord"`、`"slack"` 等 |
| `match.accountId` | string | 特定账号/机器人 ID（多账号场景） |
| `match.peer.kind` | string | `"direct"`（私聊）或 `"group"` |
| `match.peer.id` | string | 用户 ID 或群组/聊天 ID |
| `match.guildId` | string | Discord 服务器 ID |

## Telemetry

用于 trace 和 metrics 的 OpenTelemetry 导出。

```jsonc
"telemetry": {
  "enabled": false,
  "endpoint": "otel-collector:4317",
  "protocol": "grpc",
  "insecure": true,
  "service_name": "goclaw-gateway",
  "headers": {
    "x-api-key": "your-otel-api-key"
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `false` | 启用 OTLP 导出 |
| `endpoint` | string | — | OTLP collector 端点，格式为 `host:port`，不带 scheme |
| `protocol` | string | `"grpc"` | `"grpc"` 或 `"http"` |
| `insecure` | bool | `false` | 不使用 TLS 连接；对于明文 collector 请设为 `true` |
| `service_name` | string | `"goclaw-gateway"` | Trace 中的服务名称 |
| `headers` | map | — | 附加 header，按原样发送 |

## Tailscale

通过 tsnet 在 Tailscale 网络上暴露 GoClaw。

```jsonc
"tailscale": {
  "hostname": "goclaw",
  "state_dir": "./data/tailscale",
  "ephemeral": false,
  "enable_tls": true
}
```

> **注意：** Auth key 必须通过 `GOCLAW_TSNET_AUTH_KEY` 环境变量设置，不能在 config.json 中设置。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `hostname` | string | — | Tailnet 上的主机名 |
| `state_dir` | string | — | Tailscale 状态文件目录 |
| `ephemeral` | bool | `false` | 注册为临时节点（断开连接时移除） |
| `enable_tls` | bool | `false` | 通过 Tailscale 启用自动 HTTPS 证书 |

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| 配置未加载 | 检查 `GOCLAW_CONFIG` 路径；确保 JSON5 语法正确 |
| 编辑 `config.json` 后无效果 | 重启 gateway。如果该值属于会迁移到数据库的值（见上文**概述**），请在 dashboard 中修改 |
| API key 未找到 | 确保环境变量已在当前 shell session 中导出 |
| 配额错误 | 检查 `gateway.quota` 设置 |
| Sandbox 未启动 | 确保 Docker 正在运行；确认该配置块位于 `agents.defaults.sandbox` 下，并检查其 `image` |
| MCP server 无法连接 | 检查 `transport` 类型、`command`/`url` 和服务器日志 |

## 下一步

- [Web Dashboard 导览](/dashboard-tour) — 通过可视化界面配置，无需编辑 JSON
- [Agent 详解](/agents-explained) — 深入了解 agent 配置
- [Tools 概览](/tools-overview) — 可用的 tool 及其分类

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
