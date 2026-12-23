> 翻译自 [English version](/provider-yescale)

# YesScale

> 通过 YesScale 的云 AI 平台大规模运行 AI 模型。

🚧 **本页面正在建设中。** 内容即将推出——欢迎贡献！

## 概述

YesScale 是一个云 AI 平台，通过 OpenAI 兼容 API 提供多种语言模型访问。GoClaw 使用标准 `OpenAIProvider` 连接 YesScale。

## Provider 类型

YesScale 没有 `config.json` 配置块。请从控制台（**Settings → Providers**）添加，API base 会自动预填；或通过 `POST /v1/providers` 添加：

```json
{
  "name": "yescale",
  "provider_type": "yescale",
  "api_key": "your-yescale-api-key",
  "api_base": "https://api.yescale.one/v1",
  "enabled": true
}
```

## 下一步

- [Provider 概览](/providers-overview)
- [自定义 / OpenAI 兼容](/provider-custom)
- [OpenRouter](/provider-openrouter) — 另一个多模型平台

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
