# Custom Provider

Connect GoClaw to any OpenAI-compatible API — local models, self-hosted inference servers, or third-party proxies.

## Overview

GoClaw's `OpenAIProvider` works with any server that speaks the OpenAI chat completions format. You configure a name, API base URL, API key (optional for local servers), and default model. This covers local setups like Ollama and vLLM, proxy services like LiteLLM, and any vendor that advertises OpenAI compatibility.

GoClaw also automatically cleans tool schemas for providers that don't accept certain JSON Schema fields — so your tools work even when the downstream model is stricter than OpenAI.

## Setup

Custom providers are registered via the HTTP API or configured at the database level — there's no static config key for arbitrary names. Through the HTTP API or dashboard, use `provider_type: "openai_compat"`. The API rejects an `api_base` that resolves to `localhost` or a private address unless GoClaw runs with `GOCLAW_ALLOW_PRIVATE_PROVIDER_URLS=true`; only the `ollama` type accepts `localhost` without it.

From `config.json`, you can use the built-in `openai` slot with a custom `api_base` to point at a different server, including a local one:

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

This works because GoClaw only cares about the API base and key — the provider name is mostly a label for routing. It can also affect [schema cleaning](#schema-cleaning).

## Local Ollama

Run models locally with [Ollama](https://ollama.com):

```bash
ollama serve          # starts on http://localhost:11434
ollama pull llama3.2  # download a model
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

Ollama ignores the API key value — pass any non-empty string.

## vLLM

Self-host any HuggingFace model with [vLLM](https://docs.vllm.ai):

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

## LiteLLM Proxy

[LiteLLM](https://docs.litellm.ai/docs/proxy/quick_start) proxies 100+ providers behind a single OpenAI-compatible endpoint:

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

## Schema Cleaning

GoClaw automatically normalizes the JSON Schema in tool definitions for every provider, based on the provider's type or, when GoClaw doesn't have the type at hand, its name. The name is used for `config.json` providers, and for most dashboard providers until the next gateway restart. `$ref` pointers are always resolved inline. This happens in `CleanToolSchemas`:

| Provider | Removed fields | Other changes |
|---|---|---|
| `gemini` / `gemini-*` | `$ref`, `$defs`, `definitions`, `$schema`, `$id`, `additionalProperties`, `patternProperties`, `examples`, `default`, `pattern`, `format`, and all length, item, property, and numeric limits | `anyOf`/`oneOf` flattened, `const` turned into `enum` |
| `anthropic` | `$ref`, `$defs`, `definitions` | None |
| `xai` / `xai-*` | `minLength`, `maxLength`, `minItems`, `maxItems`, `minContains`, `maxContains` | `anyOf`/`oneOf` flattened, missing `type: "object"` added |
| `openai`, Codex | `$ref`, `$defs`, `definitions` | `anyOf`/`oneOf` flattened, missing `type: "object"` added, strict mode for most tools |
| All others | `$ref`, `$defs`, `definitions` | `anyOf`/`oneOf` flattened, missing `type: "object"` added |

A server configured through the `openai` slot gets strict mode. If your local model rejects strict schemas, register it as an `openai_compat` provider with its own name instead. Don't name a non-Gemini provider `gemini` to get more fields removed: that name also switches on Gemini-specific message handling, which folds past tool calls and results into plain text.

## Tool Format Differences

Not all OpenAI-compatible servers implement tools identically. Common gotchas:

- **Ollama**: Tool support depends on the model. Use models tagged with `tools` support (e.g. `llama3.2`, `qwen2.5`).
- **vLLM**: Tool support is model-dependent. Pass `--enable-auto-tool-choice` and `--tool-call-parser` flags when launching vLLM.
- **LiteLLM**: Handles tool format translation per-provider transparently.

If tool calls fail, try disabling tools for that provider and falling back to plain text with a structured output prompt.

## Examples

**LM Studio (local GUI for running models):**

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

**Jan (another local model runner):**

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

## Common Issues

| Problem | Cause | Fix |
|---|---|---|
| `connection refused` | Local server not running | Start Ollama/vLLM/LiteLLM before GoClaw |
| `model not found` | Wrong model name for your server | Check the server's model list (`GET /v1/models`) |
| Tool calls cause errors | Server doesn't support tools | Disable tools in agent config or switch to a tool-capable model |
| Schema validation errors | Server rejects `additionalProperties` or `$ref` | `$ref` is already resolved for you. Strict mode in the `openai` slot adds `additionalProperties: false`; register the server as an `openai_compat` provider with its own name instead, or sanitize tool schemas upstream |
| Streaming not working | Server doesn't implement SSE correctly | Try with streaming disabled; some local servers have SSE bugs |

## What's Next

- [Overview](/providers-overview) — compare all providers side by side
- [DashScope](/provider-dashscope) — Alibaba's Qwen models
- [Perplexity](/provider-perplexity) — search-augmented generation

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
