> 翻译自 [English version](/provider-ollama)

# Ollama

> 使用 Ollama 在本地运行开源模型——无需云服务。

🚧 **本页面正在建设中。** 内容即将推出——欢迎贡献！

## 概述

Ollama 让你在自己的机器上运行大型语言模型。GoClaw 通过 Ollama 本地暴露的 OpenAI 兼容 API 连接，数据不离开你的基础设施。

## Provider 类型

```json
{
  "providers": {
    "ollama": {
      "host": "http://localhost:11434"
    }
  }
}
```

`host` 是不带 `/v1` 的 Ollama 服务器 URL；GoClaw 会自行添加该后缀。也可以改用 `GOCLAW_OLLAMA_HOST` 环境变量设置。

## Docker 部署

在 Docker 内运行 GoClaw 时，从控制台添加的 Ollama provider 的 URL 中的 `localhost` 和 `127.0.0.1` 会自动重写为 `host.docker.internal`，使容器能访问宿主机上运行的 Ollama。`config.json` 的 `host` 值和 `GOCLAW_OLLAMA_HOST` 按原样使用，因此请自行将它们设为 `http://host.docker.internal:11434`。

若 Ollama 运行在其他主机上，显式设置完整 URL：

```json
{
  "providers": {
    "ollama": {
      "host": "http://my-ollama-server:11434"
    }
  }
}
```

## 下一步

- [Provider 概览](/providers-overview)
- [Ollama Cloud](/provider-ollama-cloud) — 托管 Ollama 选项
- [自定义 / OpenAI 兼容](/provider-custom)

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
