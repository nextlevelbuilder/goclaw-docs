# xAI (Grok)

Connect GoClaw to xAI's Grok models using the OpenAI-compatible API.

## Overview

xAI's Grok models are available through an OpenAI-compatible endpoint at `https://api.x.ai/v1`. GoClaw uses the same `OpenAIProvider` it shares with OpenAI, Groq, and others — you just point it at xAI's base URL with your xAI API key. All standard features work: streaming, tool calls, and thinking tokens.

## Setup

Select the provider in `config.json`:

```json
{
  "agents": {
    "defaults": {
      "provider": "xai",
      "model": "grok-3"
    }
  }
}
```

Store your key in `.env.local` (never in `config.json` directly):

```bash
export GOCLAW_XAI_API_KEY=xai-xxxxxxxxxxxxxxxxxxxxxxxx
```

GoClaw reads this variable at startup; `$VAR` references inside `config.json` are not expanded.

## Models

Popular Grok models you can use in the `model` field:

| Model | Notes |
|---|---|
| `grok-3` | Latest flagship model |
| `grok-3-mini` | Smaller, faster, cheaper |
| `grok-2-vision-1212` | Multimodal (images + text) |

Set the default in `agents.defaults.model`, or pass `model` per-request via the API.

## Examples

**Minimal config for Grok-3:**

```json
{
  "agents": {
    "defaults": {
      "provider": "xai",
      "model": "grok-3",
      "max_tokens": 8192
    }
  }
}
```

**Custom API base (if you proxy xAI traffic):**

The `xai` block in `config.json` always uses the built-in endpoint. To go through a proxy, add a provider from the dashboard or with `POST /v1/providers`, then use its name as the agent's `provider`:

```json
{
  "name": "xai-proxy",
  "provider_type": "xai",
  "api_key": "xai-...",
  "api_base": "https://your-proxy.example.com/xai/v1",
  "enabled": true
}
```

## Common Issues

| Problem | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Wrong or missing API key | Check `GOCLAW_XAI_API_KEY` in `.env.local` |
| `404 Not Found` | Wrong model name | Check [xAI model list](https://docs.x.ai/docs/models) |
| Model returns no content | Context too large | Reduce `max_tokens` or shorten history |

## What's Next

- [MiniMax](/provider-minimax) — another OpenAI-compatible provider with a custom chat path
- [Custom Provider](/provider-custom) — connect any OpenAI-compatible API

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
