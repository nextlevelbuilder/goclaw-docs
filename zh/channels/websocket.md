> 翻译自 [English version](/channel-websocket)

# WebSocket Channel

通过 WebSocket 与 GoClaw gateway 直接 RPC 通信。无需中间消息平台——非常适合自定义客户端、Web 应用和测试。

## 连接

**端点：**

```
ws://your-gateway.com:18790/ws
wss://your-gateway.com:18790/ws  (TLS)
```

**WebSocket 升级：**

```
GET /ws HTTP/1.1
Host: your-gateway.com:18790
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
```

服务器响应 `101 Switching Protocols`。

## 认证

第一条消息必须是 `connect` 帧：

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "token": "YOUR_GATEWAY_TOKEN",
    "user_id": "user_123"
  }
}
```

**参数：**

| 字段 | 类型 | 是否必填 | 说明 |
|-------|------|----------|-------------|
| `token` | string | 否 | Gateway token 或 API key。未提供时，连接会启动 [browser pairing](/channel-browser-pairing) 或被拒绝 |
| `user_id` | string | 是 | 客户端/用户标识符（不透明，最大 255 字符） |

**响应：**

```json
{
  "type": "res",
  "id": "1",
  "ok": true,
  "payload": {
    "protocol": 3,
    "role": "admin",
    "user_id": "user_123"
  }
}
```

### 角色

- **viewer**：只读访问（带 `operator.read` 的 API key）
- **operator**：读取 + 写入 + 聊天（已配对的浏览器，或带写入 scope 的 API key）
- **admin**：管理权限（gateway token，或带 `operator.admin` 的 API key）
- **owner**：全部权限，包括 `config.*`（gateway token 加上 `gateway.owner_ids` 中列出的 `user_id`；该列表为空时仅限 `system`）

没有默认角色。错误的 token 返回 `UNAUTHORIZED`。空 token 返回 `ok: true`，并附带 `"status": "pending_pairing"` 和配对码；在 admin 批准之前，连接保持未认证状态。只有以本地无认证模式运行（未配置 token）的 gateway 才接受不带凭据的连接，角色为 `operator`。

## 发送消息

认证后，发送 `chat.send` 请求：

```json
{
  "type": "req",
  "id": "2",
  "method": "chat.send",
  "params": {
    "agentId": "main",
    "message": "What is 2+2?",
    "sessionKey": "agent:main:ws:direct:my-chat",
    "stream": true
  }
}
```

**参数：**

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `agentId` | string | 要查询的 agent（默认：`sessionKey` 中的 agent，否则为 `default`） |
| `message` | string | 用户消息 |
| `sessionKey` | string | 可选：要创建或恢复的 session。省略时，每次调用都会启动新 session |
| `stream` | boolean | 可选：`true` 会在生成答案的同时发送内容。默认 `false`：每条模型回复作为一个 `chunk` 事件到达，因此使用工具的 run 可能发送多个 |
| `media` | array | 可选：附件文件，格式为 `{path, filename}` 对象 |

**响应：**

```json
{
  "type": "res",
  "id": "2",
  "ok": true,
  "payload": {
    "runId": "5f0c2b9e-7f0d-4c55-9d5e-0a3a8a8f6c11",
    "content": "2+2 equals 4.",
    "usage": {
      "prompt_tokens": 42,
      "completion_tokens": 8,
      "total_tokens": 50
    }
  }
}
```

## 流式事件

Agent 处理期间，服务器推送事件：

```json
{
  "type": "event",
  "event": "agent",
  "payload": {
    "type": "chunk",
    "agentId": "main",
    "runId": "5f0c2b9e-7f0d-4c55-9d5e-0a3a8a8f6c11",
    "sessionKey": "agent:main:ws:direct:my-chat",
    "payload": { "content": "2+2 equals" }
  }
}
```

**事件类型：**

所有 run 事件都使用事件名 `agent`。请检查 `payload.type`；数据位于嵌套的 `payload.payload` 中。

| `payload.type` | `payload.payload` | 说明 |
|-------|---------|-------------|
| `chunk` | `{content}` | 答案文本 |
| `thinking` | `{content}` | 推理文本 |
| `run.started` | `{message}` | Run 已启动 |
| `run.completed` | `{content, usage, ...}` | Run 已完成 |
| `run.failed` | `{error}` | Run 失败 |
| `tool.call` | `{name, id, arguments}` | 工具调用 |
| `tool.result` | `{name, id, is_error, ...}` | 工具结果 |

## 最小 JavaScript 客户端

```javascript
const ws = new WebSocket('ws://localhost:18790/ws');

ws.onopen = () => {
  // 认证
  ws.send(JSON.stringify({
    type: 'req',
    id: '1',
    method: 'connect',
    params: {
      token: 'YOUR_GATEWAY_TOKEN',
      user_id: 'web_client_1'
    }
  }));
};

ws.onmessage = (event) => {
  const frame = JSON.parse(event.data);

  if (frame.type === 'res' && !frame.ok) {
    console.error('Request failed:', frame.error.message);
    return;
  }

  if (frame.type === 'res' && frame.id === '1') {
    // 已连接！发送消息
    ws.send(JSON.stringify({
      type: 'req',
      id: '2',
      method: 'chat.send',
      params: {
        agentId: 'main',
        message: 'Hello!',
        sessionKey: 'agent:main:ws:direct:my-chat',
        stream: true
      }
    }));
  }

  if (frame.type === 'res' && frame.id === '2') {
    console.log('Response:', frame.payload.content);
  }

  if (frame.type === 'event' && frame.event === 'agent' && frame.payload.type === 'chunk') {
    console.log('Chunk:', frame.payload.payload.content);
  }
};

ws.onerror = (error) => {
  console.error('WebSocket error:', error);
};

ws.onclose = () => {
  console.log('Disconnected');
};
```

## Session 管理

复用 session key 以继续对话：

```json
{
  "type": "req",
  "id": "3",
  "method": "chat.send",
  "params": {
    "agentId": "main",
    "message": "Add 5 to the result.",
    "sessionKey": "agent:main:ws:direct:my-chat"
  }
}
```

自行选择 key，格式为 `agent:<agentId>:ws:direct:<conversation-id>`，并在每次调用时传递同一个 key。`chat.send` 响应不包含 session key；如果省略，每次调用都会启动一个没有历史记录的新 session。`agent` 事件在 `payload.sessionKey` 中携带该 key。

## 保活

服务器每 30 秒发送 ping 帧。客户端应以 pong 响应。大多数 WebSocket 库自动处理此操作。

## 帧限制

| 限制 | 值 |
|-------|-------|
| 读取消息大小 | 512 KB |
| 读取截止时间 | 60 秒 |
| 写入截止时间 | 10 秒 |
| 发送缓冲区 | 256 条消息 |

超出读取限制的消息会导致连接关闭。发送缓冲区已满时，后续的出站消息将被丢弃并记录日志。

## 错误处理

失败的请求包含错误详情：

```json
{
  "type": "res",
  "id": "2",
  "ok": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "unknown method",
    "retryable": false
  }
}
```

## 故障排查

| 问题 | 解决方案 |
|-------|----------|
| "Connection refused" | 检查 gateway 是否在正确的 host/port 上运行。 |
| "Unauthorized" | 验证 token 是否正确。检查是否提供了 user_id。 |
| "Message too large" | 减小消息大小（512 KB 限制）。 |
| 无流式事件 | 在 `chat.send` 中设置 `stream: true`。确保 provider 支持流式输出。检查模型配置。 |
| 连接断开 | 服务器可能达到消息缓冲区限制。重新连接并恢复 session。 |

## 下一步

- [概览](/channels-overview) — Channel 概念和策略
- [WebSocket 协议](/websocket-protocol) — 完整协议文档
- [Browser Pairing](/channel-browser-pairing) — 自定义客户端的配对流程

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
