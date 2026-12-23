# DashScope (Alibaba Qwen)

Connect GoClaw to Alibaba's Qwen models via the DashScope OpenAI-compatible API.

## Overview

DashScope is Alibaba's model serving platform, offering the Qwen family of models. GoClaw uses a dedicated `DashScopeProvider` that wraps the standard OpenAI-compatible layer and adds one critical workaround: **DashScope does not support tool calls and streaming simultaneously**. When your agent uses tools, GoClaw automatically falls back to a non-streaming request and then synthesizes streaming callbacks for the caller — so your agent works correctly without any code changes.

DashScope also supports extended thinking via `thinking_level`, which GoClaw maps to DashScope-specific `enable_thinking` and `thinking_budget` parameters.

> **Note:** `dashscope` is a different provider type from `bailian`. Alibaba Cloud's Bailian Coding endpoint (`https://coding-intl.dashscope.aliyuncs.com/v1`, default `qwen3.5-plus`) is a separate OpenAI-compatible provider with a hardcoded catalog and **no** thinking injection. If you need the Coding endpoint or models like `qwen3.7-plus`, see [Bailian](/provider-bailian).

## Setup

Select the provider in `config.json`:

```json
{
  "agents": {
    "defaults": {
      "provider": "dashscope",
      "model": "qwen3-max"
    }
  }
}
```

Store your key in `.env.local`:

```bash
export GOCLAW_DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
```

GoClaw reads this variable at startup; `$VAR` references inside `config.json` are not expanded.

The default API base is `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` (international endpoint). For China-region access, set `api_base` to `https://dashscope.aliyuncs.com/compatible-mode/v1`.

## Models

| Model | Notes |
|---|---|
| `qwen3-max` | Best accuracy (default) |
| `qwen3-plus` | Balanced performance and cost |
| `qwen3-turbo` | Fastest Qwen3 model |
| `qwen3-235b-a22b` | Open-weight, MoE architecture |
| `qwq-32b` | Reasoning model; GoClaw sends it no thinking parameters |
| `qwen3.5-max` | Qwen 3.5 series, highest capability |
| `qwen3.5-plus` | Qwen 3.5 series, balanced |
| `qwen3.5-turbo` | Qwen 3.5 series, fastest |

## Per-Model Thinking Guard

GoClaw uses a simplified per-model guard to decide whether to send `enable_thinking` and `thinking_budget` parameters. Only models that actually support extended thinking receive these parameters — other models silently ignore the `thinking_level` setting. In v3, this logic was simplified (previously had redundant checks that could cause incorrect behavior for some model names).

**Models that support thinking:** `qwen3.5-plus`, `qwen3.5-turbo`, `qwen3-max` (the default), `qwen3-235b-a22b`, `qwen3-32b`, `qwen3-14b`, and `qwen3-8b`.

## Thinking (Extended Reasoning)

For models that support extended thinking (like `qwen3-max`), set `thinking_level` on the agent, in the dashboard or with `PUT /v1/agents/{id}`:

```json
{
  "provider": "dashscope",
  "model": "qwen3-max",
  "thinking_level": "medium"
}
```

GoClaw maps `thinking_level` to DashScope's `thinking_budget`:

| Level | Budget (tokens) |
|---|---|
| `low` | 4,096 |
| `medium` | 16,384 (default) |
| `high` | 32,768 |

## Examples

**Minimal config with international endpoint:**

```json
{
  "agents": {
    "defaults": {
      "provider": "dashscope",
      "model": "qwen3-max",
      "max_tokens": 8192
    }
  }
}
```

**China-region endpoint:**

```json
{
  "providers": {
    "dashscope": {
      "api_key": "sk-...",
      "api_base": "https://dashscope.aliyuncs.com/compatible-mode/v1"
    }
  }
}
```

## Common Issues

| Problem | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Invalid API key | Verify `GOCLAW_DASHSCOPE_API_KEY` in `.env.local` |
| Slow tool call responses | Tools disable streaming; GoClaw uses non-streaming fallback | Expected — DashScope limitation; response is still delivered |
| Thinking content missing | Model doesn't support thinking | Use `qwen3-max` or another model from the list above |
| `404` on requests | Wrong region endpoint | Set `api_base` to China or international endpoint as appropriate |

## What's Next

- [Claude CLI](/provider-claude-cli) — unique provider that shells out to the Claude Code CLI binary
- [Custom Provider](/provider-custom) — connect any OpenAI-compatible API
- [Bailian](/provider-bailian) — Alibaba Cloud Bailian Coding endpoint (separate from DashScope)

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
