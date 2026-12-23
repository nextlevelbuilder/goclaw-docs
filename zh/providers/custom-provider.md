> 翻译自 [English version](/provider-custom)

# 自定义 Provider

将 GoClaw 连接到任意 OpenAI 兼容 API——本地模型、自托管推理服务器或第三方代理。

## 概述

GoClaw 的 `OpenAIProvider` 适用于任何实现 OpenAI chat completions 格式的服务器。你配置名称、API base URL、API key（本地服务器可选）和默认模型。适用范围涵盖 Ollama、vLLM 等本地部署、LiteLLM 等代理服务，以及任何声称兼容 OpenAI 的厂商。

GoClaw 还会自动清理不被某些 provider 接受的工具 schema 字段——即使下游模型比 OpenAI 更严格，你的工具也能正常工作。

## 配置

自定义 provider 通过 HTTP API 注册或在数据库层配置——任意名称没有静态配置键。通过 HTTP API 或控制台时，使用 `provider_type: "openai_compat"`。API 会拒绝解析到 `localhost` 或私有地址的 `api_base`，除非 GoClaw 运行时设置了 `GOCLAW_ALLOW_PRIVATE_PROVIDER_URLS=true`；只有 `ollama` 类型无需该设置即可接受 `localhost`。

在 `config.json` 中，你可以使用内置的 `openai` 槽配合自定义 `api_base` 指向不同服务器，包括本地服务器：

```json
{
  "providers": {
    "openai": {
      "api_key": "not-required",
      "api_base": "http://localhost:11434/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "llama3.2"
    }
  }
}
```

这样可行是因为 GoClaw 只关心 API base 和 key——provider 名称主要是路由的标签。它也可能影响 [schema 清理](#schema-清理)。

## 本地 Ollama

使用 [Ollama](https://ollama.com) 在本地运行模型：

```bash
ollama serve          # 启动于 http://localhost:11434
ollama pull llama3.2  # 下载模型
```

```json
{
  "providers": {
    "openai": {
      "api_key": "ollama",
      "api_base": "http://localhost:11434/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "llama3.2"
    }
  }
}
```

Ollama 忽略 API key 值——传入任意非空字符串即可。

## vLLM

使用 [vLLM](https://docs.vllm.ai) 自托管任意 HuggingFace 模型：

```bash
vllm serve meta-llama/Llama-3.2-3B-Instruct --port 8000
```

```json
{
  "providers": {
    "openai": {
      "api_key": "vllm",
      "api_base": "http://localhost:8000/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "meta-llama/Llama-3.2-3B-Instruct"
    }
  }
}
```

## LiteLLM 代理

[LiteLLM](https://docs.litellm.ai/docs/proxy/quick_start) 将 100+ provider 代理在单一 OpenAI 兼容端点后：

```bash
litellm --model ollama/llama3.2 --port 4000
```

```json
{
  "providers": {
    "openai": {
      "api_key": "sk-your-litellm-key",
      "api_base": "http://localhost:4000/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "ollama/llama3.2"
    }
  }
}
```

## Schema 清理

GoClaw 自动为每个 provider 规范化工具定义中的 JSON Schema，依据是 provider 的类型；当 GoClaw 手头没有类型信息时，则依据其名称。`config.json` 中的 provider 使用名称，大多数控制台 provider 在下次 gateway 重启之前也使用名称。`$ref` 指针始终会内联解析。此处理在 `CleanToolSchemas` 中进行：

| Provider | 移除的字段 | 其他更改 |
|---|---|---|
| `gemini` / `gemini-*` | `$ref`、`$defs`、`definitions`、`$schema`、`$id`、`additionalProperties`、`patternProperties`、`examples`、`default`、`pattern`、`format`，以及所有长度、元素、属性和数值限制 | 展平 `anyOf`/`oneOf`，将 `const` 转换为 `enum` |
| `anthropic` | `$ref`、`$defs`、`definitions` | 无 |
| `xai` / `xai-*` | `minLength`、`maxLength`、`minItems`、`maxItems`、`minContains`、`maxContains` | 展平 `anyOf`/`oneOf`，补上缺失的 `type: "object"` |
| `openai`、Codex | `$ref`、`$defs`、`definitions` | 展平 `anyOf`/`oneOf`，补上缺失的 `type: "object"`，对大多数工具启用 strict mode |
| 其他所有 | `$ref`、`$defs`、`definitions` | 展平 `anyOf`/`oneOf`，补上缺失的 `type: "object"` |

通过 `openai` 槽配置的服务器会启用 strict mode。若你的本地模型拒绝 strict schema，请改为以自己的名称将其注册为 `openai_compat` provider。不要为了移除更多字段而将非 Gemini 的 provider 命名为 `gemini`：该名称还会启用 Gemini 专属的消息处理，将过往的工具调用和结果折叠为纯文本。

## 工具格式差异

并非所有 OpenAI 兼容服务器都以相同方式实现工具。常见注意事项：

- **Ollama**：工具支持取决于模型。使用标有 `tools` 支持的模型（如 `llama3.2`、`qwen2.5`）。
- **vLLM**：工具支持取决于模型。启动 vLLM 时传入 `--enable-auto-tool-choice` 和 `--tool-call-parser` 标志。
- **LiteLLM**：透明地处理各 provider 的工具格式转换。

若工具调用失败，尝试为该 provider 禁用工具，改用带结构化输出提示的纯文本。

## 示例

**LM Studio（本地运行模型的 GUI 工具）：**

```json
{
  "providers": {
    "openai": {
      "api_key": "lm-studio",
      "api_base": "http://localhost:1234/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "lmstudio-community/Meta-Llama-3.1-8B-Instruct-GGUF"
    }
  }
}
```

**Jan（另一个本地模型运行器）：**

```json
{
  "providers": {
    "openai": {
      "api_key": "jan",
      "api_base": "http://localhost:1337/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "llama3.2-3b-instruct"
    }
  }
}
```

## 常见问题

| 问题 | 原因 | 解决方案 |
|---|---|---|
| `connection refused` | 本地服务器未运行 | 在 GoClaw 之前启动 Ollama/vLLM/LiteLLM |
| `model not found` | 服务器的模型名称错误 | 检查服务器的模型列表（`GET /v1/models`） |
| 工具调用报错 | 服务器不支持工具 | 在 agent 配置中禁用工具，或切换到支持工具的模型 |
| Schema 验证错误 | 服务器拒绝 `additionalProperties` 或 `$ref` | `$ref` 已自动为你解析。`openai` 槽的 strict mode 会添加 `additionalProperties: false`；请改为以自己的名称将服务器注册为 `openai_compat` provider，或在上游清理工具 schema |
| 流式传输不工作 | 服务器 SSE 实现不正确 | 尝试禁用流式传输；部分本地服务器存在 SSE bug |

## 下一步

- [概览](/providers-overview) — 并排比较所有 provider
- [DashScope](/provider-dashscope) — 阿里巴巴的 Qwen 模型
- [Perplexity](/provider-perplexity) — 搜索增强生成

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
