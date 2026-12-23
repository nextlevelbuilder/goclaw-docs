# Ollama Cloud

> Use Ollama-compatible models via cloud hosting — the convenience of hosted inference with Ollama's open model ecosystem.

🚧 **This page is under construction.** Content coming soon — contributions welcome!

## Overview

Ollama Cloud provides hosted inference for Ollama-compatible models. GoClaw connects using the OpenAI-compatible API, giving you access to open-source models without managing local hardware.

## Provider Type

```json
{
  "providers": {
    "ollama_cloud": {
      "api_key": "your-ollama-cloud-api-key"
    }
  }
}
```

The config key and `provider_type` are `ollama_cloud`, and this block registers a provider named `ollama-cloud`, so use that name as the agent's `provider`. You can set the key with `GOCLAW_OLLAMA_CLOUD_API_KEY` instead. `api_base` defaults to `https://ollama.com/v1`.

## What's Next

- [Provider Overview](/providers-overview)
- [Ollama](/provider-ollama) — run models locally instead
- [Custom / OpenAI-Compatible](/provider-custom)

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
