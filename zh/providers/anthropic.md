> 翻译自 [English version](/provider-anthropic)

# Anthropic

> GoClaw 原生 Claude 集成——直接基于 Anthropic HTTP+SSE API 构建，完整支持扩展思考和 prompt 缓存。

## 概述

Anthropic provider 是一个一流的手写 HTTP 客户端（非第三方 SDK）。它直接调用 Anthropic Messages API，通过 SSE 处理流式传输、工具调用回传和扩展思考块。默认模型为 `claude-sonnet-4-5-20250929`。Prompt 缓存始终启用——GoClaw 在每次请求中设置 `cache_control: ephemeral`。

## 前提条件

- 从 [console.anthropic.com](https://console.anthropic.com) 获取 Anthropic API key
- 所用模型需有足够的配额

## config.json 配置

```json
{
  "providers": {
    "anthropic": {
      "api_key": "sk-ant-api03-..."
    }
  }
}
```

使用自定义 base URL（如代理）：

```json
{
  "providers": {
    "anthropic": {
      "api_key": "sk-ant-...",
      "api_base": "https://your-proxy.example.com/v1"
    }
  }
}
```

## 控制台配置

在 GoClaw 控制台进入 **Settings → Providers → Anthropic**，输入 API key。key 在存储前使用 AES-256-GCM 加密。修改立即生效，无需重启。

## 支持的模型

| 模型 | 上下文窗口 | 备注 |
|---|---|---|
| claude-opus-4-5 | 200k tokens | 最强大，成本最高 |
| claude-sonnet-4-5-20250929 | 200k tokens | 默认——速度与质量最佳平衡 |
| claude-haiku-4-5 | 200k tokens | 最快，成本最低 |
| claude-opus-4 | 200k tokens | 上一代 |
| claude-sonnet-4 | 200k tokens | 上一代 |

要为特定 agent 覆盖默认模型，在 agent 配置中设置 `model`。

## 采样参数（Claude 4.6+）

较新的 Claude 模型会无条件拒绝采样参数。对于 **Claude Opus/Sonnet 4.6+ 和 Opus 4.7+**（任何次版本号不低于 6 的 `claude-opus-4-*` 或 `claude-sonnet-4-*`），无论是否启用扩展思考，GoClaw 都会从**每个**请求中移除 `temperature`——并按同一规则移除 `top_p`/`top_k`。这些模型若包含采样参数会返回 `HTTP 400`。

这与下文描述的思考路径下移除 temperature 不同（后者仅在思考激活时移除 `temperature`，适用于所有 Claude 模型）。你无需做任何事：GoClaw 会自动移除这些参数。只需避免在针对这些模型的原始请求中硬编码采样值。

## 扩展思考

Anthropic provider 实现 `SupportsThinking() bool` 并返回 `true`。当请求中设置 `thinking_level` 时，GoClaw 自动启用 Anthropic 的扩展思考功能。

各思考级别对应的 token 预算：

| 级别 | 预算 |
|---|---|
| `low` | 4,096 tokens |
| `medium` | 10,000 tokens（默认） |
| `high` | 32,000 tokens |

启用思考时：
- 发送 `anthropic-beta: interleaved-thinking-2025-05-14` 头
- 移除 temperature（Anthropic 要求）
- 若当前 `max_tokens` 不足，自动提升至 `budget + 8192`
- 思考块被保留并在工具调用循环中回传

要启用思考，在控制台中或通过 `PUT /v1/agents/{id}` 设置 agent 的顶层字段 `thinking_level`：

```json
{
  "thinking_level": "medium"
}
```

## Prompt 缓存

Prompt 缓存始终启用。GoClaw 在系统提示的稳定部分（缓存边界以上的全部内容）和最后一个工具定义上设置 `cache_control: ephemeral`。对话消息不带缓存断点。`Usage` 响应包含 `cache_creation_input_tokens` 和 `cache_read_input_tokens`，可在追踪中监控缓存命中率。

## 模型别名解析

GoClaw 在列出可用模型时解析 Anthropic 模型别名。当设置了 `api_base`（如用于代理时），模型列表遵从自定义 base URL，确保别名解析在兼容 API 的代理中正常工作。

## 工具调用

Anthropic 使用与 OpenAI 不同的工具 schema 格式，GoClaw 自动转换：
- 工具以 `input_schema`（而非 `parameters`）发送
- 工具结果包装在 `tool_result` 内容块中
- 思考启用时，原始内容块（包括思考签名）被保留，并在后续工具循环迭代中回传——这是 Anthropic API 的要求

## 常见问题

| 问题 | 原因 | 解决方案 |
|---|---|---|
| `HTTP 401` | API key 无效 | 检查 key 是否以 `sk-ant-` 开头 |
| 思考时出现 `HTTP 400` | temperature 与思考同时设置 | GoClaw 自动移除 temperature；不要在原始请求中硬编码 |
| 4.6+ 模型上出现提及 temperature 的 `HTTP 400` | Claude Opus/Sonnet 4.6+ / Opus 4.7+ 拒绝采样参数 | GoClaw 自动移除 `temperature`/`top_p`/`top_k`；不要硬编码采样参数 |
| `HTTP 529` | Anthropic 过载 | GoClaw 不会重试此状态码。等待后再试，或在 agent 上配置 [model fallback](/model-steering) |
| 思考块未出现 | 模型不支持思考 | 使用 claude-sonnet-4-5 或 claude-opus-4-5 |
| token 成本高 | 缓存未命中 | 确保系统提示在各请求间保持稳定 |

## 下一步

- [OpenAI](/provider-openai) — GPT-4o 和 o 系列推理模型
- [概览](/providers-overview) — provider 架构和重试逻辑

<!-- goclaw-source: fabe86b3 | updated: 2026-06-29 -->
