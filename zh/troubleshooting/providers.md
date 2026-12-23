> 翻译自 [English version](/troubleshoot-providers)

# Provider 问题

> API key 错误、速率限制、模型不匹配和 schema 验证失败的修复方法。

## 概览

GoClaw 支持 Anthropic（原生 HTTP+SSE）和大量 OpenAI 兼容的 provider。Provider 仅在其 API key 存在时才在启动时注册。所有 provider 对短暂错误（429、500–504、连接重置、超时）使用指数退避自动重试。

## Provider 未注册

如果 provider 未出现在仪表盘中或返回 `provider not found`，说明它在启动时因 API key 缺失而被跳过。

检查启动日志中的 `registered provider` 行：

```
INFO registered provider name=anthropic
INFO registered provider name=openai
```

如果某个 provider 缺失，设置对应的环境变量并重启：

| Provider | 环境变量 |
|----------|---------|
| Anthropic | `GOCLAW_ANTHROPIC_API_KEY` |
| OpenAI | `GOCLAW_OPENAI_API_KEY` |
| Gemini | `GOCLAW_GEMINI_API_KEY` |
| DashScope / Qwen | `GOCLAW_DASHSCOPE_API_KEY` |
| OpenRouter | `GOCLAW_OPENROUTER_API_KEY` |
| Groq | `GOCLAW_GROQ_API_KEY` |
| DeepSeek | `GOCLAW_DEEPSEEK_API_KEY` |
| Mistral | `GOCLAW_MISTRAL_API_KEY` |
| xAI / Grok | `GOCLAW_XAI_API_KEY` |
| MiniMax | `GOCLAW_MINIMAX_API_KEY` |
| Cohere | `GOCLAW_COHERE_API_KEY` |
| Perplexity | `GOCLAW_PERPLEXITY_API_KEY` |

Provider 也可以在运行时通过仪表盘添加（存储在 `llm_providers` 表中，key 使用 AES-256-GCM 加密）。

## 常见错误

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `HTTP 401` | API key 无效或被撤销 | 从 provider 控制台重新生成 key；更新环境变量或仪表盘 |
| `HTTP 403` | 账户暂停或套餐限制 | 检查 provider 账户状态；如在免费套餐请升级 |
| `HTTP 429` | 速率限制 | GoClaw 自动重试最多 3 次（最小 300ms，最大 30s 退避）；如持续发生，减少并发 |
| `HTTP 404` / 模型未找到 | 模型名称错误或模型已下线 | 在 provider 文档中检查当前模型名称；更新 agent 配置 |
| `HTTP 500/502/503/504` | Provider 故障 | 自动重试；如持续发生检查 provider 状态页 |
| 连接重置 / EOF / 超时 | 网络不稳定 | 自动重试；检查 DNS 和防火墙规则 |

## 重试行为

GoClaw 在 HTTP 429、500、502、503、504 和网络错误时重试。默认配置：

- **尝试次数：** 3
- **初始延迟：** 300ms
- **最大延迟：** 30s
- **退避：** 指数，带 ±10% 抖动
- **Retry-After 头：** 存在时遵守（如 Anthropic/OpenAI 的 429）

### Codex / ChatGPT Responses 流失败

OAuth `openai-codex` provider 可能在已建立的 Responses API SSE 流中收到暂时性或类似速率限制的 `response.failed` 事件。GoClaw 会将明确的重试提示和速率限制措辞归类为可重试，但只有在尚未发出任何可见内容、思考/推理、图片或工具调用时，才会重放 Codex 请求。

如果已经发出输出，GoClaw 会保留错误或部分结果，不再重试该流。这是有意的保护措施，可避免重放整个请求造成文本、工具调用或图片重复。

不要将此保护与 **Codex OAuth 池回退**混淆；后者会选择另一个符合条件的账户。它也不同于上文的**通用 HTTP 重试**；后者在请求/传输层处理 HTTP 429/5xx 和网络故障。

## Schema 验证错误（Gemini）

Gemini 拒绝其他 provider 接受的某些 JSON Schema 字段。GoClaw 在发送工具定义前自动移除不兼容的字段。

为 Gemini 移除的字段：`$ref`、`$defs`、`additionalProperties`、`examples`、`default`

如果尽管如此仍看到 Gemini 的 schema 验证错误，工具定义可能使用了未完全解析的深度嵌套引用。简化工具的参数 schema。

为 Anthropic 移除的字段：`$ref`、`$defs`

## 扩展思考（Anthropic）

扩展思考需要兼容的模型（如 `claude-opus-4-5`）以及请求中的 `thinking` 块。GoClaw 在存在思考块时自动添加 `anthropic-beta: interleaved-thinking-2025-05-14` 头。

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| 思考未出现 | 模型不支持 | 使用 `claude-opus-4-5` 或其他支持思考的模型 |
| `redacted_thinking` 块 | 返回了加密思考 | 正常——这些保留用于上下文传递；不含可读内容 |
| 预算超出 | `budget_tokens` 太低 | 在 agent 配置中增大 `budget_tokens`；最小值通常为 1024 |

## Claude CLI Provider

`claude-cli` provider 通过 shell 调用 `claude` 二进制，而不是直接调用 API。

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| 二进制未找到 | `claude` 不在 PATH 中 | 将 `GOCLAW_CLAUDE_CLI_PATH` 设置为二进制的完整路径 |
| 认证失败 | CLI 未认证 | 手动运行 `claude login` 进行认证 |
| 模型错误 | 默认模型不匹配 | 将 `GOCLAW_CLAUDE_CLI_MODEL` 设置为所需的模型别名 |
| 工作目录错误 | `GOCLAW_CLAUDE_CLI_WORK_DIR` 路径不存在 | 创建目录或更新环境变量 |

## Codex Provider

Codex provider（默认为 `openai-codex`）使用由 GoClaw 存储和刷新的 OAuth token，通过 HTTP 调用 ChatGPT Responses API。它不使用 Codex CLI 或 OpenAI API key。参见 [Codex / ChatGPT](/provider-codex)。

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| 认证失败 | ChatGPT 账号未连接，或 token 已被撤销 | 在仪表盘的 **Providers** 页面重新登录；使用 `./goclaw auth status` 检查状态 |
| `stream read error` | 与 API 的连接在流中途断开 | 检查网络和代理；哪些情况会重试，参见 [Codex 流失败](#codex--chatgpt-responses-流失败) |

## ACP Provider

`acp` provider（Agent Client Protocol）通过 JSON-RPC 2.0 over stdin/stdout 将任何 ACP 兼容的编程 agent（Claude Code、Codex CLI、Gemini CLI）作为子进程编排。它不需要 API key——agent 二进制自行管理其认证。

在 `config.json` 的 `providers.acp` 下配置：

```json
"acp": {
  "binary": "claude",
  "args": [],
  "model": "claude",
  "work_dir": "",
  "idle_ttl": "5m",
  "perm_mode": "approve-all"
}
```

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `acp: binary not found, skipping` | 二进制路径不存在或不可执行 | 确认二进制已安装，且 `binary` 字段是正确路径或 `$PATH` 中的名称 |
| `acp: spawn failed` | 子进程启动失败 | 检查二进制是否可执行；手动运行以查看启动错误 |
| `acp: chat error` | stdin/stdout 上的 JSON-RPC 通信错误 | 检查子进程日志；确认 agent 二进制版本支持 ACP 协议 |
| `acp: no user message in request` | 请求内容为空 | 确保聊天请求包含用户消息 |
| Provider 未出现在仪表盘 | 配置中未设置 `binary` 字段 | 在 `config.json` 中设置 `providers.acp.binary` 并重启 |

**成功注册 ACP 的启动日志：**

```
INFO registered provider name=acp binary=claude
```

## Provider 适配器系统（v3）

GoClaw v3 引入了统一的 `SSEScanner`（`providers/sse_reader.go`），由 OpenAI、Anthropic 和 Codex 流式 provider 共享。这消除了各 provider 之间 SSE 解析的差异。

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| 流式传输在 token 中途中断 | 上游 SSE 帧在 scanner 缓冲区边界被分割 | 罕见——scanner 接受最长 1 MB 的行；如可复现，检查工具调用结果 payload 是否过大 |
| OpenAI 流式正常但 Anthropic 不正常 | 自定义代理删除了 `event:` 行 | 确保代理传递原始 SSE 行；GoClaw 现在对所有 provider 使用相同的解析器 |

运行时通过仪表盘添加的 provider 凭证以 AES-256-GCM 加密存储在 `llm_providers` 中，并在请求时通过凭证解析器解析。agent 配置中的 per-agent 覆盖优先于全局 provider 设置。

## Provider 创建打印"FAILED"但实际上已成功

**受影响版本：** < v3.11.3

创建 provider 后的自动验证流程使用了旧的 `{success, models}` 响应结构来检查新建 provider 是否有效。Provider 已在数据库中正确创建，但验证步骤读取了错误的字段，即使 provider 正常工作，控制台也会打印 `FAILED`。

**v3.11.3 修复：** 验证流程现在使用 `{valid, error}` 响应结构，并在请求 body 为空时触发 ping 模式，因此空 body 验证在成功时返回 `{valid:true}`。升级到 v3.11.3+ 即可解决此问题。

## `goclaw providers delete` 在 `agent_heartbeats` 上出现外键错误

**受影响版本：** < v3.11.3

v3.11.3 之前，`agent_heartbeats` 到 `llm_providers` 的外键定义为 `RESTRICT`。删除被任何 heartbeat 行引用的 provider 时会因外键约束错误而失败。

**v3.11.3 修复：** Migration `000057_heartbeat_provider_fk_set_null` 将 FK 更改为 `ON DELETE SET NULL`。`DeleteProvider` 函数（PostgreSQL 和 SQLite）现在在事务中执行：先禁用所有受影响的 heartbeat 行，再删除 provider，确保下一个 scheduler tick 不会使用过期的 provider 配置。日志会记录 `slog.Warn("heartbeat.provider_cleared")`，包含已禁用的 heartbeat 数量。

需要先应用 migration #057（`./goclaw migrate up`）。删除后检查 `heartbeat.provider_cleared` 日志以确认已清除的 heartbeat 数量。

## 下一步

- [数据库问题](/troubleshoot-database)
- [常见问题](/troubleshoot-common)
- [Channel 问题](/troubleshoot-channels)

<!-- goclaw-source: cc510d92 | 更新: 2026-08-09 -->
