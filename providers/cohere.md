# Cohere

Connect GoClaw to Cohere's Command models using their OpenAI-compatible API.

## Overview

Cohere offers an OpenAI-compatible endpoint, which means GoClaw's standard `OpenAIProvider` handles all communication — streaming, tool calls, and usage tracking work out of the box. Cohere's Command R and Command R+ models are particularly strong at retrieval-augmented generation (RAG) and tool use.

## Setup

Select the provider in `config.json`:

```json
{
  "agents": {
    "defaults": {
      "provider": "cohere",
      "model": "command-r-plus"
    }
  }
}
```

Store your key in `.env.local`:

```bash
export GOCLAW_COHERE_API_KEY=your-cohere-api-key
```

GoClaw reads this variable at startup; `$VAR` references inside `config.json` are not expanded.

The default API base is `https://api.cohere.ai/compatibility/v1`. GoClaw sets this automatically when you configure the `cohere` provider.

## Models

| Model | Notes |
|---|---|
| `command-r-plus` | Best accuracy, best for complex tasks and RAG |
| `command-r` | Balanced performance and cost |
| `command-light` | Fastest and cheapest, good for simple tasks |

## Examples

**Minimal config:**

```json
{
  "agents": {
    "defaults": {
      "provider": "cohere",
      "model": "command-r-plus",
      "max_tokens": 4096
    }
  }
}
```

**Custom API base (if you proxy Cohere):**

The `cohere` block in `config.json` always uses the built-in endpoint. To go through a proxy, add a provider from the dashboard or with `POST /v1/providers`, then use its name as the agent's `provider`:

```json
{
  "name": "cohere-proxy",
  "provider_type": "cohere",
  "api_key": "your-cohere-api-key",
  "api_base": "https://your-proxy.example.com/cohere/v1",
  "enabled": true
}
```

## Common Issues

| Problem | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Missing or invalid API key | Check `GOCLAW_COHERE_API_KEY` in `.env.local` |
| `model not found` | Wrong model ID | Use exact model IDs from [Cohere docs](https://docs.cohere.com/docs/models) |
| Tool calls return errors | Schema issues | Cohere's tool format is OpenAI-compatible; verify your tool parameter schemas |
| Slow responses | Large context window | Command R models are slower on long contexts; consider `command-light` for speed |

## What's Next

- [Perplexity](/provider-perplexity) — search-augmented AI via OpenAI-compatible API
- [Custom Provider](/provider-custom) — connect any OpenAI-compatible API

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
