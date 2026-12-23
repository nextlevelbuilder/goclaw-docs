> 翻译自 [English version](/media-generation)

# 媒体生成

> 直接从 agent 生成图片、视频和音频 — 支持自动 provider 故障转移链。

## 概述

GoClaw 内置三个媒体生成工具：`create_image`、`create_video` 和 `create_audio`。每个工具使用一条 **provider 链** — 一个有优先级的 AI provider 列表，GoClaw 按顺序尝试。如果第一个 provider 失败或超时，自动切换到下一个。

`create_*` 工具和下文的 `read_*` 分析工具默认禁用。请先在 dashboard 的 **Built-in Tools** 页面启用所需的每个工具，agent 才能使用。

生成的文件保存到 `workspace/generated/{YYYY-MM-DD}/`，并以 `MEDIA:` 路径返回，channel 可原生渲染（内联图片、视频播放器、音频消息）。

文件写入后会验证是否存在 — 如果文件不在磁盘上，工具报告错误而非返回损坏的路径。

---

## 图片生成

**工具：** `create_image`

**默认 provider 链：** OpenRouter → Gemini → OpenAI → MiniMax → DashScope → BytePlus

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | string | 必填 | 图片的文字描述 |
| `aspect_ratio` | string | `1:1` | 可选：`1:1`、`3:4`、`4:3`、`9:16`、`16:9` |

**示例 agent 提示词：** *"用水彩风格画一幅海上日落"*

### Provider 说明

- **OpenRouter** — 默认模型：`google/gemini-2.5-flash-image`（通过带图片模态的 chat completions）
- **Gemini** — 默认模型：`gemini-2.5-flash-image`（原生 `generateContent` API）
- **OpenAI** — 默认模型：`gpt-image-1.5`（通过 `/images/generations` 端点）
- **MiniMax** — 默认模型：`image-01`，直接返回 base64
- **DashScope** — 阿里云（万象），默认模型：`wan2.6-image`，异步轮询
- **BytePlus** — 默认模型：`seedream-5-0-260128`

---

## 视频生成

**工具：** `create_video`

**默认 provider 链：** Gemini → MiniMax → OpenRouter → BytePlus

**默认模型：** Gemini `veo-3.1-lite-generate-preview`、MiniMax `MiniMax-Hailuo-2.3`、OpenRouter `google/veo-3.1-lite-generate-preview`、BytePlus `seedance-1-5-pro`

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | string | 必填 | 视频的文字描述 |
| `duration` | int | `8` | 时长（秒）：`4`、`6` 或 `8` |
| `aspect_ratio` | string | `16:9` | `16:9` 或 `9:16` |
| `image_path` | string | — | 工作区图片路径，用作起始帧（图生视频）。省略则为文生视频。支持格式：PNG、JPEG、WebP、GIF。最大 20 MB。 |
| `filename_hint` | string | — | 简短描述性文件名，不含扩展名（如 `cat-playing-piano`） |

### 图生视频

提供 `image_path` 可生成以参考图片为起始帧的视频。图片以 base64 编码发送给 provider。使用图生视频模式时，时长固定为 **8 秒**（API 限制）。

**示例 agent 提示词：** *"为这张产品照片添加缓慢变焦和微妙光影变化的动画"*（`image_path` 指向工作区中的图片）

> **注意：** 并非所有 provider 都支持图生视频。Gemini（Veo 3.1 Lite）原生支持。链中的其他 provider 不会被跳过：它们会忽略图片并生成文生视频结果。要确保图片被使用，请配置仅包含 Gemini 的链。

视频生成较慢 — Gemini 和 MiniMax 轮询最多约 6 分钟。每个 provider 的默认超时为 600 秒，可通过链设置更改。

---

## 音频生成

**工具：** `create_audio`

**Provider：** ElevenLabs（音乐和音效）、MiniMax（音乐，默认模型 `music-2.5+`）

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | string | 必填 | 描述或歌词 |
| `type` | string | `music` | `music` 或 `sound_effect` |
| `duration` | int | — | 时长（秒）— 仅适用于音效；音乐时长由歌词长度决定 |
| `lyrics` | string | — | 音乐生成的歌词，使用 `[Verse]`、`[Chorus]` 标签 |
| `instrumental` | bool | `false` | 纯器乐（无人声） |
| `filename_hint` | string | — | 简短描述性文件名，不含扩展名（如 `rain-ambience`） |

- **音效** 直接路由到 ElevenLabs（最长 30 秒）
- **音乐** 在设置了 `tts.elevenlabs.api_key` 时先尝试 ElevenLabs，然后在设置了 `audio.music.api_key` 时尝试 MiniMax，超时 300 秒。时长由歌词长度控制，而非 `duration` 参数

MiniMax 音乐在 `config.json` 中有独立的配置块；`providers.minimax` 下的 key 不用于音乐：

```json
{
  "audio": {
    "music": {
      "api_key": "your-minimax-api-key",
      "model": "music-2.5+"
    }
  }
}
```

---

## 原生图片生成（Codex + OpenAI-compat）

Codex provider 支持**原生**图片生成——`image_generation` tool object 直接附加到 LLM 请求，而非走普通 provider 链中的 `create_image`。兼容 OpenAI 的 provider 不会获得此工具；请对它们使用 `create_image`。

### 图片生成开关

以下两个条件须同时满足，`image_generation` 才会被激活：

| 开关 | 来源 | 默认值 |
|------|------|--------|
| Provider 能力（`ProviderCapabilities.ImageGeneration`） | 仅 Codex 为 `true` | — |
| `AgentConfig.AllowImageGeneration` | agent 配置中的 `other_config.allow_image_generation` | `true` |

为特定 agent 禁用原生图片生成：

```json
{
  "other_config": {
    "allow_image_generation": false
  }
}
```

### Partial-image 流式输出

生成图片过程中，Codex 通过 SSE 流发出 `response.image_generation_call.partial_image` 事件。GoClaw 将这些事件透传给客户端，使其可在最终图片完成前显示预览。

### 存储与元数据

图片文件保存至 `{workspace}/media/{sha256}.{ext}`（例如 `media/a3f7bc12.png`）。对于 PNG 文件，GoClaw 在 IEND 前嵌入 tEXt 元数据 chunk：

| Chunk key | 值 |
|-----------|-----|
| `Description` | 用户 prompt |
| `Software` | `goclaw` |

元数据用于审计，便于从图片文件反向追溯 prompt。

### Codex pool 路由

配置了 Codex pool 时，图片生成请求通过 `create_image` 链处理，使用**按模态独立的 round-robin 计数器**——chat 计数器与图片计数器相互独立，避免图片生成影响 chat 的负载分配。

> 参见源码：`internal/providers/codex_native_image.go`、`internal/providers/openai_image_url.go`、`internal/agent/media.go`、`internal/agent/png_metadata.go`、`internal/providers/capabilities.go`

---

## 自定义 Provider 链

在工具设置中覆盖默认链，可在 dashboard 的 **Built-in Tools** 页面操作，也可通过 API：`PUT /v1/tools/builtin/{name}` 设置全局默认值，`PUT /v1/tools/builtin/{name}/tenant-config` 为单个 tenant 覆盖。不支持按 agent 覆盖。例如，`create_image` 的请求体：

```json
{
  "enabled": true,
  "settings": {
    "providers": [
      {
        "provider": "openai",
        "model": "gpt-image-1",
        "enabled": true,
        "timeout": 300,
        "max_retries": 2
      },
      {
        "provider": "minimax",
        "enabled": true,
        "timeout": 120
      }
    ]
  }
}
```

**链字段：**

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| `provider` | — | Provider 名称（须已配置 API key） |
| `model` | 自动 | 模型覆盖 |
| `enabled` | `false` | 必须为 `true`，否则跳过此条目。如果没有启用任何条目，则使用内置默认链 |
| `timeout` | `600` | 每次尝试的超时（秒） |
| `max_retries` | `1` | 切换到下一 provider 前的总尝试次数（`1` 表示不重试） |

链按顺序执行 — 第一个成功者胜出，全部失败则返回最后一个错误。

---

## 图片分析（read_image）

`read_image` 工具可配置专用的视觉 provider 链。配置后，图片路由到视觉 provider 而非内联附加到主 LLM — 适用于主模型不具备视觉能力或需要专用模型进行图片分析的场景。

支持与 `create_*` 工具相同的链格式，通过 `PUT /v1/tools/builtin/read_image` 设置：

```json
{
  "enabled": true,
  "settings": {
    "providers": [
      { "provider": "gemini", "model": "gemini-2.5-flash", "enabled": true },
      { "provider": "openai", "model": "gpt-4o", "enabled": true }
    ]
  }
}
```

旧版扁平格式的全局设置会在 gateway 启动时转换为单条目链：

```json
{
  "settings": {
    "provider": "gemini",
    "model": "gemini-2.5-flash"
  }
}
```

如果未配置 `read_image` 链，图片照常内联附加到主 LLM。

### 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `prompt` | string | 必填 | 你想了解图片的什么内容 |
| `path` | string | — | 可选：workspace 中图片的路径（生成的图片或附件） |
| `url` | string | — | 可选：在线托管图片的 URL |

`path` 和 `url` **互斥** — 同时传入会返回错误。两者都不提供时，工具会分析对话中已附加的图片。

> **Provider 说明：** Anthropic 和 `claude-cli` provider 无法直接从 URL 分析图片 — 它们需要 base64 编码的图片数据。如果仅含 URL 的图片被路由到其中之一，该 provider 会报错，链会回退到下一个 provider。Gemini、OpenRouter 和 DashScope 直接接受图片 URL。URL 在任何 fetch 之前会经过 SSRF 校验。

---

## 视频分析（read_video）

`read_video` 工具使用支持视频的 provider 链（默认 Gemini → OpenRouter）分析视频文件。当对话中含有 `<media:video>` 标签，或需要指向 workspace 文件或托管 URL 时使用它。

### 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `prompt` | string | 必填 | 要分析什么 — 例如"总结关键场景""屏幕上出现了什么文字？" |
| `media_id` | string | — | 可选：来自 `<media:video>` 标签的特定 `media_id`。省略时使用最近的视频 |
| `url` | string | — | 可选：在线托管视频文件的 URL |

`media_id` 和 `url` **互斥**。本地视频文件上限 **100 MB**。

> **URL 流式传输：** 对于视频 URL，GoClaw 通过 **Gemini File API** 从 URL 管道传输流，而非先将整个文件下载到本地。URL 经过 SSRF 校验，且解析出的 IP 在上传时被固定（pin）。在 provider 层，image 和 video 部分现在是不同的媒体内容类型（`ImageContent` 与 `VideoContent`）。

`read_video` 工具的设置适用与 `create_*` 和 `read_image` 相同的链覆盖格式。

---

## 文档分析（read_document）

`read_document` 工具使用支持文档的 provider 链（默认 Gemini → Anthropic → claude-cli → OpenRouter → DashScope）提取和分析文档——**PDF、DOCX 和文档图片**。

### 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `prompt` | string | 必填 | 要分析什么 — 例如"提取所有表格""第 3 页说了什么？" |
| `media_id` | string | — | 可选：来自 `<media:document>` 标签的特定 `media_id` |
| `path` | string | — | 可选：来自 `<media:document path="...">` 标签的文件路径 |

与 `read_image` 和 `read_video` 不同，`read_document` **没有** `url` 参数。纯文本格式（JSON、CSV、Markdown、HTML 等）会直接返回而无需 LLM 调用。文件上限 **20 MB**。

### Local-First 提取（opt-in）

默认情况下，文档直接进入云端视觉链。你可以选择启用本地提取，在任何云端调用*之前*在主机上运行 `pdftotext`（PDF）和 `pandoc --sandbox`（DOCX），通过 `document_parser` 配置块：

```json
{
  "local_first": false,
  "max_pages": 200,
  "timeout_sec": 30,
  "min_text_len": 16
}
```

| 字段 | 默认值 | 说明 |
|-------|---------|-------------|
| `local_first` | `false` | 启用本地提取。需要 PATH 上有 `pdftotext`/`pandoc` — `full` Docker 变体或使用 `ENABLE_FULL_SKILLS=true` 的构建中已包含 |
| `max_pages` | `200` | PDF 页数限制；传给 `pdftotext -l` |
| `timeout_sec` | `30` | 每次提取的超时；超时时进程组被 kill |
| `min_text_len` | `16` | 提取成功所需的最少字符数（trim 后）；更短的输出会触发云端回退 |

配置在启动时捕获（不热重载）；每次调用都会重新检查二进制可用性，因此运行时安装可被检测到而无需重启。任何未命中——已禁用、不支持的 MIME、缺少二进制、超时，或文本太少（例如扫描的纯图片 PDF）——都会透明回退到云端视觉链。PDF 提取使用 `pdftotext -l <max_pages>`；DOCX 使用 `pandoc --sandbox`，使不受信任的文档在转换期间无法获取远程资源。

---

## 所需 API Key

图片和视频生成使用你现有的 provider API key；音频有单独的 key。确保相关 provider 已配置：

| Provider | 用途 | 配置位置 |
|----------|----------|-----------------|
| OpenAI | 图片、视频 | `providers` 章节 |
| OpenRouter | 图片、视频 | `providers` 章节 |
| Gemini | 图片、视频 | `providers` 章节 |
| MiniMax | 图片、视频 | `providers` 章节 |
| DashScope | 图片 | `providers` 章节 |
| BytePlus | 图片、视频 | `providers` 章节 |
| ElevenLabs | 音频（音乐、音效） | `tts.elevenlabs.api_key` 或 `GOCLAW_TTS_ELEVENLABS_API_KEY` |
| MiniMax | 音频（音乐） | `audio.music.api_key` |

---

## 文件大小限制

下载的媒体文件上限为 **200 MB**，超出此限制的文件将失败。

---

## 下一步

- [TTS 与语音](/tts-voice) — agent 回复的文字转语音
- [自定义工具](/custom-tools) — 使用 MCP server、skill 和命令行工具扩展 agent
- [Provider 概览](/providers-overview) — 配置 API key

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
