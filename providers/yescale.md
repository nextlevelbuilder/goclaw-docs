# YesScale

> Run AI models at scale with YesScale's cloud AI platform.

🚧 **This page is under construction.** Content coming soon — contributions welcome!

## Overview

YesScale is a cloud AI platform providing access to a wide range of language models via an OpenAI-compatible API. GoClaw connects to YesScale using the standard `OpenAIProvider`.

## Provider Type

YesScale has no `config.json` block. Add it from the dashboard (**Settings → Providers**), which pre-fills the API base, or with `POST /v1/providers`:

```json
{
  "name": "yescale",
  "provider_type": "yescale",
  "api_key": "your-yescale-api-key",
  "api_base": "https://api.yescale.one/v1",
  "enabled": true
}
```

## What's Next

- [Provider Overview](/providers-overview)
- [Custom / OpenAI-Compatible](/provider-custom)
- [OpenRouter](/provider-openrouter) — another multi-model platform

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
