> 翻译自 [English version](/channel-browser-pairing)

# Browser Pairing

使用 8 位配对码为自定义 WebSocket 客户端提供安全认证流程。适用于需要验证设备身份的私有 Web 应用和桌面客户端。

> **Browser pairing 与 cookie sync 的区别。** Browser **pairing** 认证的是一个 *client*（浏览器或桌面应用），使其能与网关通信。**Selected cookie sync** 则把 *站点登录 cookie* 复制到 agent 的服务器端浏览器中，使 agent 能以已登录会话的身份操作。用 pairing 让设备建立连接；用 cookie sync 让 agent 访问你已登录的站点。参见 [Browser Automation → Selected Cookie Sync](/browser-automation#selected-cookie-sync)。

## 配对流程

```mermaid
sequenceDiagram
    participant C as 客户端（浏览器）
    participant G as Gateway
    participant O as 管理员（CLI/Dashboard）

    C->>G: connect（无 token）
    G->>C: pending_pairing：码 ABCD1234<br/>和 sender_id（有效期 60 分钟）
    G->>O: 请求出现在<br/>待处理配对列表中

    Note over C: 用户将码展示给管理员

    O->>G: 审批码：device.pair.approve<br/>code=ABCD1234
    G->>G: 加入 paired_devices<br/>标记请求已解决

    C->>G: 轮询 browser.pairing.status
    G->>C: approved
    C->>G: 使用 sender_id 进行 connect
    G->>G: 对比 paired_devices 验证
    G->>C: 确认，已认证！

    C->>G: WebSocket：chat.send
    G->>C: 响应 + 事件
```

## 码的格式

**生成：**

- 长度：8 个字符
- 字母表：`ABCDEFGHJKLMNPQRSTUVWXYZ23456789`（排除歧义字符：0、O、1、I、L）
- 有效期：60 分钟
- 每个账号最多待处理：3 个

**示例码：**
- `ABCD1234`
- `XY8PQRST`
- `2M5H9JKL`

## 实现

### 步骤 1：请求码（客户端）

打开到 `ws://localhost:18790/ws` 的 WebSocket 连接，发送不带 `token` 的 `connect`：

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "user_id": "web_user_1"
  }
}
```

**响应：**

```json
{
  "type": "res",
  "id": "1",
  "ok": true,
  "payload": {
    "protocol": 3,
    "status": "pending_pairing",
    "pairing_code": "ABCD1234",
    "sender_id": "YOUR_SENDER_ID",
    "server": { "name": "goclaw", "version": "..." }
  }
}
```

请存储 `sender_id` 并妥善保密：审批通过后，客户端使用它进行认证。

向用户展示码：

```
请将此码分享给你的 gateway 管理员：

  ABCD1234

有效期 60 分钟。
```

### 步骤 2：审批码（管理员）

管理员运行 CLI 命令或使用 dashboard 审批：

```bash
goclaw pairing approve ABCD1234
```

或通过 WebSocket（仅限 admin）：

```json
{
  "type": "req",
  "id": "100",
  "method": "device.pair.approve",
  "params": {
    "code": "ABCD1234"
  }
}
```

**响应：**

```json
{
  "type": "res",
  "id": "100",
  "ok": true,
  "payload": {
    "paired": {
      "sender_id": "YOUR_SENDER_ID",
      "channel": "browser",
      "chat_id": "",
      "paired_at": 1709864400000,
      "paired_by": "operator"
    }
  }
}
```

### 步骤 3：连接（客户端）

等待期间，客户端在同一连接上轮询审批状态：

```json
{
  "type": "req",
  "id": "2",
  "method": "browser.pairing.status",
  "params": {
    "sender_id": "YOUR_SENDER_ID"
  }
}
```

payload 中的 `status` 为 `pending`、`approved` 或 `expired`。变为 `approved` 后，客户端使用其 `sender_id` 连接：

```json
{
  "type": "req",
  "id": "3",
  "method": "connect",
  "params": {
    "sender_id": "YOUR_SENDER_ID",
    "user_id": "web_user_1"
  }
}
```

**响应：**

```json
{
  "type": "res",
  "id": "3",
  "ok": true,
  "payload": {
    "protocol": 3,
    "role": "operator",
    "user_id": "web_user_1"
  }
}
```

响应中还包含此处未列出的其他字段。

### 步骤 4：使用 Session（客户端）

重连时再次发送已存储的 `sender_id`：

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "sender_id": "YOUR_SENDER_ID",
    "user_id": "web_user_1"
  }
}
```

## 安全特性

- **一次性使用**：每个配对码只使用一次，之后失效
- **有效期**：码在 60 分钟后过期
- **限制待处理数**：每个账号最多 3 个待处理请求（防止滥用）
- **管理员审批**：只有 gateway 管理员可以审批码（需要 admin 角色）
- **设备身份**：审批通过后，客户端使用其 `sender_id` 进行认证
- **防抖**：配对审批通知按发送者防抖（60 秒）

## 各 Channel 的 Pairing 行为差异

不同类型的 channel 触发 pairing 流程的方式有所不同。

**Discord 群组：** 当 `group_policy: "pairing"` 生效且 `require_mention: true`（Discord 的默认值）时，只有在未配对用户明确 @mention 了 bot 或回复了 bot 的消息时，才会向该用户发送配对邀请。未向 bot 寻址的群组消息会被静默添加到缓冲区，不会产生 pairing 回复。这可防止在公开服务器中因大量用户可见 bot 消息而导致的配对邀请泛滥。

对于 DM，只要未配对用户发送消息，配对邀请就会无条件触发（与其他 channel 相同）。

## JavaScript 示例

```javascript
class PairingClient {
  constructor(gatewayUrl) {
    this.url = gatewayUrl;
    this.ws = null;
    this.senderId = localStorage.getItem('goclaw_sender_id') || '';
    this.userId = 'web_user_1';
  }

  connect() {
    this.ws = new WebSocket(this.url.replace('http', 'ws') + '/ws');
    this.ws.onopen = () => this.authenticate();
    this.ws.onmessage = (e) => this.handleMessage(JSON.parse(e.data));
  }

  authenticate() {
    // sender_id 为空时会请求新的配对码
    this.send('connect', { sender_id: this.senderId, user_id: this.userId });
  }

  send(method, params) {
    this.ws.send(JSON.stringify({
      type: 'req',
      id: Date.now().toString(),
      method,
      params
    }));
  }

  handleMessage(frame) {
    if (frame.type !== 'res' || !frame.ok) return;
    const { status, pairing_code, sender_id } = frame.payload ?? {};

    if (status === 'pending_pairing') {
      this.senderId = sender_id;
      localStorage.setItem('goclaw_sender_id', sender_id);
      console.log(`Ask the owner to approve code ${pairing_code}`);
      this.pollStatus();
    } else if (status === 'pending') {
      this.pollStatus();
    } else if (status === 'approved') {
      this.authenticate();
    }
    // 处理其他响应...
  }

  pollStatus() {
    setTimeout(() => this.send('browser.pairing.status', { sender_id: this.senderId }), 5000);
  }
}
```

## 故障排查

| 问题 | 解决方案 |
|-------|----------|
| "Code expired" | 码仅有效 60 分钟。请求新码。 |
| "Code not found" | 码从未存在或已使用。请求新码。 |
| "Max pending exceeded" | 待处理请求过多。等待或让管理员撤销旧码。 |
| "Unauthorized" | 管理员尚未审批该码。联系管理员确认。 |
| 已存储的 `sender_id` 不再被接受 | 配对可能已过期或被撤销。`connect` 会返回新的配对码；请让所有者审批。 |

## 下一步

- [概览](/channels-overview) — Channel 概念和策略
- [WebSocket](/channel-websocket) — 直接 RPC 通信
- [Telegram](/channel-telegram) — Telegram 设置
- [WebSocket 协议](/websocket-protocol) — 完整协议参考

<!-- goclaw-source: d85bf171 | 更新: 2026-06-07 -->
