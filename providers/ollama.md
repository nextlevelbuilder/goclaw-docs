# Ollama

> Run open-source models locally with Ollama — no cloud required.

🚧 **This page is under construction.** Content coming soon — contributions welcome!

## Overview

Ollama lets you run large language models on your own machine. GoClaw connects to Ollama using the OpenAI-compatible API it exposes locally, so no data leaves your infrastructure.

## Provider Type

```json
{
  "providers": {
    "ollama": {
      "host": "http://localhost:11434"
    }
  }
}
```

`host` is the Ollama server URL without `/v1`; GoClaw adds that itself. You can set it with the `GOCLAW_OLLAMA_HOST` environment variable instead.

## Docker Deployment

When running GoClaw inside Docker, `localhost` and `127.0.0.1` in the URL of an Ollama provider added from the dashboard are automatically rewritten to `host.docker.internal`, so the container can reach Ollama running on the host machine. The `config.json` `host` value and `GOCLAW_OLLAMA_HOST` are used as written, so set them to `http://host.docker.internal:11434` yourself.

If Ollama is running on a different host, set the full URL explicitly:

```json
{
  "providers": {
    "ollama": {
      "host": "http://my-ollama-server:11434"
    }
  }
}
```

## What's Next

- [Provider Overview](/providers-overview)
- [Ollama Cloud](/provider-ollama-cloud) — hosted Ollama option
- [Custom / OpenAI-Compatible](/provider-custom)

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
