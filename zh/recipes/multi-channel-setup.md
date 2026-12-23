> 翻译自 [English version](/recipe-multi-channel)

# 多 Channel 设置

> 同时将同一 agent 部署在 Telegram、Discord 和 WebSocket 上。

## 概览

GoClaw 从一个 gateway 进程运行多个 channel。一个 agent 可以同时接收来自 Telegram、Discord 和直接 WebSocket 客户端的消息——每个 channel 有自己的会话范围，所以对话按 channel 和用户保持隔离。

**所需条件：**
- 已运行的 gateway，至少创建了一个 agent
- 访问 `http://localhost:18790` 的 Web 仪表盘
- 每个消息平台的 bot token

## 第 1 步：获取 token

每个消息平台需要一个 bot token：

**Telegram：** 联系 [@BotFather](https://t.me/BotFather) → `/newbot` → 复制 token
**Discord：** 进入 [discord.com/developers](https://discord.com/developers/applications) → New Application → Bot → Add Bot → 复制 token。在 Privileged Gateway Intents 下启用 **Message Content Intent**。

WebSocket 无需外部 token——客户端使用你的 gateway token 认证。

## 第 2 步：创建 channel 实例

打开 Web 仪表盘，进入 **Channels → Create Instance**，每个平台创建一个实例：

**Telegram：**
- **Channel 类型：** Telegram
- **名称：** `main-telegram`
- **Agent：** 选择你的 agent
- **Credentials：** 粘贴来自 @BotFather 的 bot token
- **Config：** 将 `dm_policy` 设置为 `pairing`（推荐）或 `open`

点击**保存**。

**Discord：**
- **Channel 类型：** Discord
- **名称：** `main-discord`
- **Agent：** 选择同一 agent
- **Credentials：** 粘贴 Discord bot token
- **Config：** 将 `dm_policy` 设置为 `open`，`require_mention` 设置为 `true`

点击**保存**。

两个 channel 立即激活——无需重启 gateway。WebSocket 内置于 gateway，无需创建实例。

启动后应看到如下日志：
```
INFO telegram bot connected username=YourBotName
INFO discord bot connected username=YourBotName id=...
INFO goclaw gateway starting ...
```

<details>
<summary><strong>通过 API</strong></summary>

每个 channel 发送一个请求。`agent_id` 是你的 agent 的 UUID，可从 `GET /v1/agents/{agent_key}` 获取：

```bash
curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "main-telegram",
    "channel_type": "telegram",
    "agent_id": "YOUR_AGENT_UUID",
    "credentials": { "token": "YOUR_TELEGRAM_BOT_TOKEN" },
    "config": {
      "dm_policy": "pairing",
      "require_mention": true,
      "reaction_level": "minimal"
    }
  }'

curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "main-discord",
    "channel_type": "discord",
    "agent_id": "YOUR_AGENT_UUID",
    "credentials": { "token": "YOUR_DISCORD_BOT_TOKEN" },
    "config": {
      "dm_policy": "open",
      "require_mention": true,
      "history_limit": 50
    }
  }'
```

`config.json` 中的 channel 配置块和 `bindings`，以及 channel token 环境变量，都不会启动 channel 或为其路由。完整 API 参见 [Channel 实例](/channel-instances)。

</details>

## 第 3 步：连接 WebSocket 客户端

WebSocket 内置于 gateway——无需额外设置。连接并认证：

```javascript
const ws = new WebSocket('ws://localhost:18790/ws');

// 第一帧必须是 connect
ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'req',
    id: '1',
    method: 'connect',
    params: {
      token: 'your-gateway-token',
      user_id: 'web-user-alice'
    }
  }));
};

// 发送聊天消息
let chatId;
function chat(message) {
  chatId = String(Date.now());
  ws.send(JSON.stringify({
    type: 'req',
    id: chatId,
    method: 'chat.send',
    params: {
      agentId: 'my-assistant',
      message: message,
      stream: true
    }
  }));
}

// 监听响应和流式 chunk
ws.onmessage = (e) => {
  const frame = JSON.parse(e.data);
  if (frame.type === 'event' && frame.event === 'agent' && frame.payload.type === 'chunk') {
    process.stdout.write(frame.payload.payload.content);
  }
  // 响应携带请求 id，而不是 method
  if (frame.type === 'res' && frame.id === chatId) {
    console.log('\n[done]');
  }
};
```

完整协议参考参见 [WebSocket Channel](/channel-websocket)。

## 第 4 步：验证跨 channel 隔离

私信会话始终按 channel 和用户隔离。这意味着：
- Telegram 上的 Alice 和 Discord 上的 Alice 有**独立的**对话历史
- Agent 将她们视为不同的用户

在仪表盘中验证隔离：进入 **Sessions** 并按 agent 过滤——你应该看到每个 channel 的独立会话。

该范围是固定的。`config.json` 中较旧的 `sessions.dm_scope` 设置会被忽略；如果将其设为其他值，gateway 会记录警告。

## Telegram 消息处理

Telegram 有 4096 字符消息限制。GoClaw 自动处理长响应：

- 长消息在自然边界（段落、代码块）处拆分为多部分
- 首先尝试 HTML 格式以获得富文本输出
- 如果 HTML 解析失败，消息回退到纯文本
- 无需配置——完全自动

## Channel 对比

| 特性 | Telegram | Discord | WebSocket |
|---------|----------|---------|-----------|
| 设置 | @BotFather token | Developer Portal token | 无（使用 gateway token）|
| 默认 DM policy | `pairing` | `pairing` | 通过 gateway token 认证 |
| 群组/服务器支持 | 是 | 是 | 不适用 |
| 流式传输 | 可选（`dm_stream`）| 否（仅最终回复） | 原生（chunk 事件）|
| 群组中需要 @ | 是（默认）| 是（默认）| 不适用 |
| 自定义客户端 | 否 | 否 | 是 |

## 按 channel 限制工具

可以为每个 channel 设置不同的工具集。进入**Agents → 你的 agent → Config 标签**，配置按 channel 的工具策略。

<details>
<summary><strong>通过 config.json</strong></summary>

```json
{
  "agents": {
    "list": {
      "my-assistant": {
        "tools": {
          "byProvider": {
            "telegram": { "deny": ["exec", "write_file"] },
            "discord":  { "deny": ["exec", "write_file"] }
          }
        }
      }
    }
  }
}
```

</details>

WebSocket 客户端（通常是开发者或内部工具）可以保留完整的工具访问权限。

## 文件附件

当 agent 使用 `write_file` 生成文件时，它会自动作为 channel 附件发送。适用于 Telegram、Discord 和其他支持的 channel——无需额外配置。

## 常见问题

| 问题 | 解决方案 |
|---------|----------|
| Telegram bot 不响应 | 检查 `dm_policy`。默认是 `"pairing"`——审批 bot 回复的配对码（通过仪表盘或 `goclaw pairing approve <code>`），或设置 `"open"` 用于测试。 |
| Discord bot 在服务器中离线 | 确认 bot 已通过 OAuth2 URL 生成器（含 `bot` scope 和 `Send Messages` 权限）添加到服务器。 |
| WebSocket 连接被拒绝 | 确保 connect 帧中的 `token` 与 `GOCLAW_GATEWAY_TOKEN` 匹配。空 token 会启动[浏览器配对](/channel-browser-pairing)，并在审批通过前保持未认证状态；错误的 token 会被拒绝并返回 `UNAUTHORIZED`。 |
| 消息路由到错误的 agent | 在仪表盘 → Channels 中检查 channel 实例的 agent 分配。 |
| 同一用户在 Telegram 和 Discord 上获得不同会话 | 预期行为。会话始终按 channel 分开。 |

## 下一步

- [Telegram Channel](/channel-telegram) — 完整 Telegram 配置参考，包括群组、话题和 STT
- [Discord Channel](/channel-discord) — Discord gateway intents 和设置
- [WebSocket Channel](/channel-websocket) — 完整 RPC 协议参考
- [个人助理](/recipe-personal-assistant) — 单 channel 起点

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
