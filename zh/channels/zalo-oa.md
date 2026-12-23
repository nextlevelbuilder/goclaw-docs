> 翻译自 [English version](/channel-zalo-oa)

# Zalo OA Channel

Zalo 官方账号（OA）集成。仅支持 DM，基于配对的访问控制，支持图片。

## 设置

**创建 Zalo OA：**

1. 前往 https://oa.zalo.me
2. 创建官方账号（需要 Zalo 手机号）
3. 设置 OA 名称、头像和封面照片
4. 在 OA 设置中，进入"Settings" → "API" → "Bot API"
5. 创建 API key
6. 复制 API key 用于配置

**启用 Zalo OA：**

在 dashboard（**Channels → Add Channel**）中创建 channel 实例，或使用 `POST /v1/channels/instances`（参见 [Channel 实例](/channel-instances)）：

```json
{
  "name": "my-zalo-oa",
  "channel_type": "zalo_oa",
  "agent_id": "YOUR_AGENT_UUID",
  "enabled": true,
  "credentials": { "token": "YOUR_API_KEY" },
  "config": {
    "dm_policy": "pairing",
    "allow_from": []
  }
}
```

`config.json` 中的 channel 配置块和 channel token 环境变量不会启动任何 channel。

## 配置

`token` 放在实例的 `credentials` 中；其他配置项放在其 `config` 中。`enabled` 是实例本身的字段：

| 配置项 | 类型 | 默认值 | 说明 |
|-----|------|---------|-------------|
| `enabled` | bool | true | 启用/禁用 channel |
| `token` | string | 必填 | 来自 Zalo OA 控制台的 API key |
| `allow_from` | list | -- | 用户 ID 白名单 |
| `dm_policy` | string | `"pairing"` | `pairing`、`allowlist`、`open`、`disabled` |
| `media_max_mb` | int | 5 | 可设置，但目前不起作用；入站图片上限为 10 MB |
| `block_reply` | bool | -- | 覆盖 gateway block_reply（nil=继承） |
| `chat_behavior` | object | -- | 为此 channel 覆盖 gateway 的[拟人化投递](/channels-overview#human-like-delivery)（nil = 继承） |

## 功能特性

### 仅限 DM

Zalo OA 只支持直接消息。群组功能不可用。所有消息均视为 DM。

### 长轮询

Bot 始终通过长轮询从 Zalo API 获取新消息，无需公网 URL。服务器返回消息并标记为已读。

- 轮询超时：30 秒（默认）
- 错误退避：5 秒
- 文本限制：每条消息 2,000 字符
- 入站图片限制：10 MB

### 图片支持

Bot 可以接收和发送图片（JPG、PNG）。

**接收**：图片在消息处理期间下载并以临时文件保存。

**发送**：在消息文本中放入带公开图片 URL 的 `[photo:URL]` 标记。其余文本作为图片说明：

```
Here's your image [photo:https://example.com/image.jpg]
```

Zalo OA 不支持投递文件附件（例如来自 `send_file` 的附件）。

### 默认配对

默认 DM 策略为 `"pairing"`。新用户看到配对码说明，带 60 秒防抖（不会被刷屏）。管理员在 dashboard 中审批，或通过以下方式审批：

```bash
goclaw pairing approve CODE
```

## 故障排查

| 问题 | 解决方案 |
|-------|----------|
| "Invalid API key" | 检查来自 Zalo OA 控制台的 token。确保 OA 处于活跃状态且 Bot API 已启用。 |
| 未收到消息 | 验证轮询是否运行中（检查日志）。确保 OA 可以接收消息（未被暂停）。 |
| 图片上传失败 | 验证 `[photo:URL]` 中的图片可公开访问。检查文件格式（JPG/PNG）。 |
| 配对码未发送 | 检查 DM 策略是否为 `"pairing"`。验证管理员可以向 OA 发送消息。 |

## 下一步

- [概览](/channels-overview) — Channel 概念和策略
- [Zalo 个人](/channel-zalo-personal) — 个人 Zalo 账号集成
- [Telegram](/channel-telegram) — Telegram bot 设置
- [Browser Pairing](/channel-browser-pairing) — 配对流程

<!-- goclaw-source: fabe86b3 | 更新: 2026-06-28 -->
