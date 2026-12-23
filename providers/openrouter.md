# OpenRouter

> Access 100+ models from Anthropic, Google, Meta, Mistral, and more through a single API key.

## Overview

OpenRouter is an LLM aggregator that exposes a unified OpenAI-compatible endpoint. GoClaw uses the same `OpenAIProvider` implementation for OpenRouter, with one important difference: model IDs must include a provider prefix (e.g. `anthropic/claude-sonnet-4-5-20250929`). If you pass an unprefixed model name to the `config.json` provider, GoClaw falls back to that provider's default model automatically.

## Prerequisites

- An OpenRouter API key from [openrouter.ai](https://openrouter.ai)
- Credits loaded on your OpenRouter account

## config.json Setup

```json
{
  "providers": {
    "openrouter": {
      "api_key": "sk-or-v1-..."
    }
  }
}
```

This provider always uses `https://openrouter.ai/api/v1`; an `api_base` in this block does not change it. To go through a proxy, add an OpenRouter provider from the dashboard and set its API base there.

## Dashboard Setup

Go to **Settings → Providers → OpenRouter** in the dashboard and paste your API key. It is encrypted with AES-256-GCM before storage.

## Model ID Format

OpenRouter requires model IDs in the format `provider/model-name`. Examples:

| Provider | Model ID |
|---|---|
| Anthropic Claude Sonnet | `anthropic/claude-sonnet-4-5-20250929` |
| Anthropic Claude Opus | `anthropic/claude-opus-4-5` |
| Google Gemini 2.5 Pro | `google/gemini-2.5-pro` |
| Meta Llama 3.3 70B | `meta-llama/llama-3.3-70b-instruct` |
| Mistral Large | `mistralai/mistral-large` |
| DeepSeek R1 | `deepseek/deepseek-r1` |

Browse all available models at [openrouter.ai/models](https://openrouter.ai/models).

## resolveModel Behavior

GoClaw's `resolveModel()` logic applies to the OpenRouter provider configured in `config.json`:

- If the model string contains `/` → use it as-is
- If the model string has no `/` → fall back to the provider's default model, `anthropic/claude-sonnet-4-5-20250929`

This prevents sending bare model names (like `claude-sonnet-4-5`) that OpenRouter would reject. Providers added from the dashboard have no default model to fall back to, so always give their agents a full `provider/model-name` ID.

To set the model for an agent:

```json
{
  "provider": "openrouter",
  "model": "anthropic/claude-sonnet-4-5-20250929"
}
```

## Identification Headers

GoClaw automatically sends identification headers with every OpenRouter API request:

| Header | Value | Purpose |
|---|---|---|
| `HTTP-Referer` | `https://goclaw.sh` | Site identification for OpenRouter rankings |
| `X-Title` | `GoClaw` | App name shown in OpenRouter analytics |

These headers are sent for both config-file and dashboard-registered OpenRouter providers. No configuration needed. A provider that you create or edit in the dashboard starts sending them after the next gateway restart.

## Supported Features

OpenRouter passes through most features to the underlying model provider. Availability depends on the model:

| Feature | Notes |
|---|---|
| Streaming | Supported for all models |
| Tool use / function calling | Supported for most models |
| Vision | Depends on model (e.g. GPT-4o, Claude Sonnet) |
| Reasoning / thinking | Depends on model (e.g. DeepSeek R1, o3) |
| Usage stats | Returned in final streaming chunk |

## Common Issues

| Issue | Cause | Fix |
|---|---|---|
| `HTTP 401` | Invalid API key | Check key starts with `sk-or-` |
| Model not found | Missing provider prefix | Use `provider/model-name` format |
| Unprefixed model falls back to default or fails | `resolveModel()` behavior | Always include `/` in model IDs for OpenRouter |
| `HTTP 402` | Insufficient credits | Top up your OpenRouter account |
| Feature not supported | Underlying model limitation | Check model capabilities at openrouter.ai/models |

## What's Next

- [Gemini](/provider-gemini) — Google Gemini directly via OpenAI-compatible endpoint
- [OpenAI](/provider-openai) — direct OpenAI integration
- [Overview](/providers-overview) — provider architecture and retry logic

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
