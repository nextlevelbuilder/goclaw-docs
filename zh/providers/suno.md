> 翻译自 [English version](/provider-suno)

# Suno

> GoClaw 没有集成 Suno。agent 改用 ElevenLabs 或 MiniMax 生成音乐。

## 概述

Suno 不是受支持的 provider 类型，`config.json` 中的 `suno` 配置块会被忽略。要让 agent 根据文本提示创作歌曲或制作音频片段，请使用支持 ElevenLabs 和 MiniMax 的 `create_audio` 工具。配置方法参见[媒体生成](/media-generation)。

## 下一步

- [Provider 概览](/providers-overview)
- [媒体生成](/media-generation)
- [MiniMax](/provider-minimax) — 另一个具有音频能力的 provider

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
