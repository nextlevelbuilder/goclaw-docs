> 翻译自 [English version](#channels-index)

# GoClaw Channels 文档索引

GoClaw 所有消息平台集成的完整文档。

## 快速开始

1. **[概览](./overview.md)** — 概念、策略、消息流图
2. **[Telegram](./telegram.md)** — 长轮询、论坛话题、STT、流式输出
3. **[Bitrix24](./bitrix24.md)** — imbot OAuth portal 安装、按用户 MCP、去重
4. **[Discord](./discord.md)** — Gateway API、占位符编辑、线程
5. **[Slack](./slack.md)** — Socket Mode、线程、流式输出、表情回应、防抖
6. **[Larksuite](./larksuite.md)** — WebSocket/Webhook、消息卡片、媒体
7. **[Zalo OA](./zalo-oa.md)** — 官方账号、仅 DM、配对、图片
8. **[Zalo 个人](./zalo-personal.md)** — 个人账号（非官方）、DM + 群组
9. **[WhatsApp](./whatsapp.md)** — 直连、QR 认证、媒体、输入指示器、配对
10. **[WebSocket](./websocket.md)** — 直接 RPC、自定义客户端、流式事件
11. **[Browser Pairing](./browser-pairing.md)** — 8 位码认证、设备审批

## Channel 对比表

| 功能 | Telegram | Discord | Slack | Larksuite | Zalo OA | Zalo 个人 | WhatsApp | WebSocket |
|---------|----------|---------|-------|--------|---------|-----------|----------|-----------|
| **设置复杂度** | 简单 | 简单 | 简单 | 中等 | 中等 | 困难 | 中等 | 非常简单 |
| **传输方式** | 轮询 | Gateway | Socket Mode | WS/Webhook | 轮询 | 协议 | 直连 | WebSocket |
| **DM 支持** | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 无 |
| **群组支持** | 是 | 是 | 是 | 是 | 否 | 是 | 是 | 无 |
| **流式输出** | 是 | 否 | 是 | 否 | 否 | 否 | 否 | 是 |
| **富文本格式** | HTML | Markdown | mrkdwn | 卡片 | 纯文本 | 纯文本 | WA 原生 | JSON |
| **表情回应** | 是 | -- | 是 | 是 | -- | -- | -- | -- |
| **媒体** | 图片、语音、文件 | 文件、嵌入 | 文件（20MB） | 图片、文件 | 图片 | 图片、文件 | 图片、视频、音频、文档 | 无 |
| **认证方式** | Token | Token | 2 Tokens | App ID + Secret | API Key | QR 码 | QR 码 | Token + 配对 |
| **风险等级** | 低 | 低 | 低 | 低 | 低 | 高 | 中 | 低 |

## 配置文件

Channel 以存储在数据库中的 **channel 实例**形式运行，而不是来自 `config.json`。可在 dashboard（**Channels > Add Channel**）中创建，或使用 `goclaw channels add`（Telegram、Discord）或 `POST /v1/channels/instances`：

```json
{
  "name": "my-telegram-bot",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "enabled": true,
  "credentials": { "token": "YOUR_BOT_TOKEN" },
  "config": { "dm_policy": "pairing" }
}
```

机密值（token、API key）放在 `credentials` 中，其他内容放在 `config` 中。`config.json` 中的 channel 配置块和 channel token 环境变量不会启动任何 channel。完整 API 参见 [Channel 实例](/channel-instances)。

## 常用模式

### DM 策略

所有 channel 支持 DM 访问控制：

- `pairing` — 需要 8 位码审批（Telegram、Discord、Slack、Larksuite、Zalo OA、WhatsApp 的默认值）
- `allowlist` — 仅限列出的用户（限制为团队成员）
- `open` — 接受所有 DM（公开 bot）
- `disabled` — 不接受 DM（仅群组）

### 群组策略

支持群组的 channel：

- `pairing` — 每个群组需要审批（Telegram、Discord、Slack、Larksuite、WhatsApp 的默认值）
- `open` — 接受所有群组
- `allowlist` — 仅限列出的群组
- `disabled` — 不接受群组消息

### 消息处理

所有 channel：
1. 监听平台事件
2. 构建 `InboundMessage`（发送者、chat ID、内容、媒体）
3. 发布到消息总线
4. Agent 处理并响应
5. Manager 路由到 channel
6. Channel 格式化并发送（遵守 2K-4K 字符限制）

### 白名单格式

列出平台用户 ID：

```json
{
  "allow_from": ["123456789", "987654321"]
}
```

请使用平台的 ID。`@alice` 之类的用户名不会匹配。

## 设置清单

### Telegram

- [ ] 通过 @BotFather 创建 bot
- [ ] 复制 token
- [ ] 使用该 token 创建 Telegram channel 实例
- [ ] 可选：配置每组覆盖、STT 代理、流式输出

### Discord

- [ ] 在开发者门户创建应用
- [ ] 启用"Message Content Intent"
- [ ] 复制 bot token
- [ ] 以正确权限将 bot 添加到服务器
- [ ] 使用该 token 创建 Discord channel 实例

### Slack

- [ ] 在 api.slack.com 创建 Slack 应用
- [ ] 启用 Socket Mode，复制 App-Level Token（`xapp-`）
- [ ] 添加 Bot Token Scopes，安装到工作区
- [ ] 复制 Bot User OAuth Token（`xoxb-`）
- [ ] 使用两个 token 创建 Slack channel 实例
- [ ] 邀请 bot 到 channel

### Larksuite

- [ ] 创建自定义应用
- [ ] 复制 App ID + Secret
- [ ] 选择传输方式：WebSocket（默认）或 Webhook
- [ ] 若使用 webhook：在 Larksuite 控制台设置 URL
- [ ] 创建 Feishu/Lark channel 实例

### Zalo OA

- [ ] 在 oa.zalo.me 创建官方账号
- [ ] 启用 Bot API
- [ ] 复制 API key
- [ ] 创建 Zalo OA channel 实例（长轮询）

### Zalo 个人

- [ ] **确认账号封禁风险**
- [ ] 在 dashboard 中创建 Zalo Personal channel 实例
- [ ] 使用 Zalo 应用扫描 QR 码

### WhatsApp

- [ ] 在 UI 中创建 channel：Channels > Add Channel > WhatsApp
- [ ] 用 WhatsApp 扫描 QR 码（你 > 已关联的设备 > 关联设备）
- [ ] 根据需要配置 DM/群组策略

### WebSocket

- [ ] 无需设置——内置！
- [ ] 客户端可以请求配对码
- [ ] 或使用 gateway token 连接

## 测试 Channel

### 手动测试（CLI）

直接在平台上向 bot 发送消息。使用 `pairing` 策略时，bot 会回复一个配对码，由你审批：

```bash
goclaw pairing approve ABCD1234
```

WebSocket 请参见 gateway 协议文档。

### 检查状态

```bash
goclaw channels list
# 列出 channel 实例及其是否启用
```

如需实时健康状态，请使用 dashboard 或 WebSocket 方法 `channels.status`。

### 查看日志

Gateway 日志输出到 stdout，同时写入 `GOCLAW_LOG_FILE` 指定的文件；如果 `/var/log/goclaw` 目录存在，则写入 `/var/log/goclaw/goclaw.log`。

```bash
grep -i telegram /var/log/goclaw/goclaw.log
grep -i discord /var/log/goclaw/goclaw.log
```

## 故障排查

### Bot 不响应

1. 检查 channel 实例是否已启用
2. 检查策略设置（DM 策略、群组策略）
3. 检查白名单（如适用）
4. 检查日志中的错误

### 媒体未发送

1. 验证文件类型是否受支持
2. 检查文件大小是否在平台限制内
3. 确保临时文件存在
4. 检查 channel 是否有发送媒体的权限

### 连接断开

1. 检查网络连接
2. 验证认证凭据
3. 检查服务频率限制
4. 重启 channel

## 下一步

- **[开发规则](../../core-concepts/how-goclaw-works.md)** — Channel 代码风格
- **[系统架构](../../core-concepts/how-goclaw-works.md)** — Channel 在系统中的位置
- **[Gateway 协议](../../reference/websocket-protocol.md)** — WebSocket 协议详情
