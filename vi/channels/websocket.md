> Bản dịch từ [English version](/channel-websocket)

# Channel WebSocket

Giao tiếp RPC trực tiếp với GoClaw gateway qua WebSocket. Không cần nền tảng nhắn tin trung gian — lý tưởng cho client tuỳ chỉnh, web app, và kiểm thử.

## Kết nối

**Endpoint:**

```
ws://your-gateway.com:18790/ws
wss://your-gateway.com:18790/ws  (TLS)
```

**WebSocket Upgrade:**

```
GET /ws HTTP/1.1
Host: your-gateway.com:18790
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
```

Server phản hồi với `101 Switching Protocols`.

## Xác thực

Tin nhắn đầu tiên phải là frame `connect`:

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

**Tham số:**

| Trường | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------------|
| `token` | string | Không | Gateway token hoặc API key. Nếu không có, kết nối sẽ bắt đầu [browser pairing](/channel-browser-pairing) hoặc bị từ chối |
| `user_id` | string | Có | Định danh client/user (mờ đục, tối đa 255 ký tự) |

**Response:**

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

### Vai trò

- **viewer**: Chỉ đọc (API key có `operator.read`)
- **operator**: Đọc + ghi + chat (trình duyệt đã pairing, hoặc API key có scope ghi)
- **admin**: Quyền quản trị (gateway token, hoặc API key có `operator.admin`)
- **owner**: Mọi quyền, bao gồm `config.*` (gateway token cùng một `user_id` nằm trong `gateway.owner_ids`; chỉ `system` khi danh sách đó trống)

Không có vai trò mặc định. Token sai trả về `UNAUTHORIZED`. Token trống trả về `ok: true` kèm `"status": "pending_pairing"` và một mã pairing; kết nối vẫn chưa được xác thực cho đến khi admin phê duyệt. Chỉ gateway chạy ở chế độ local no-auth (không cấu hình token) mới chấp nhận kết nối không có credentials, với vai trò `operator`.

## Gửi tin nhắn

Sau khi xác thực, gửi request `chat.send`:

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

**Tham số:**

| Trường | Kiểu | Mô tả |
|-------|------|-------------|
| `agentId` | string | Agent cần truy vấn (mặc định: agent trong `sessionKey`, nếu không có thì `default`) |
| `message` | string | Tin nhắn của user |
| `sessionKey` | string | Tuỳ chọn: session cần tạo hoặc tiếp tục. Khi bỏ qua, mỗi lần gọi bắt đầu một session mới |
| `stream` | boolean | Tuỳ chọn: `true` gửi câu trả lời ngay trong lúc được sinh ra. Mặc định `false`: mỗi phản hồi của model đến dưới dạng một event `chunk`, nên một run có dùng tool có thể gửi nhiều event |
| `media` | array | Tuỳ chọn: file đính kèm dưới dạng các object `{path, filename}` |

**Response:**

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

## Streaming Event

Trong quá trình agent xử lý, server đẩy event:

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

**Loại Event:**

Mọi event của run đều dùng tên event `agent`. Hãy kiểm tra `payload.type`; dữ liệu nằm trong `payload.payload` lồng bên trong.

| `payload.type` | `payload.payload` | Mô tả |
|-------|---------|-------------|
| `chunk` | `{content}` | Nội dung câu trả lời |
| `thinking` | `{content}` | Nội dung suy luận |
| `run.started` | `{message}` | Run đã bắt đầu |
| `run.completed` | `{content, usage, ...}` | Run đã hoàn tất |
| `run.failed` | `{error}` | Run thất bại |
| `tool.call` | `{name, id, arguments}` | Gọi tool |
| `tool.result` | `{name, id, is_error, ...}` | Kết quả tool |

## Client JavaScript tối giản

```javascript
const ws = new WebSocket('ws://localhost:18790/ws');

ws.onopen = () => {
  // Xác thực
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
    // Đã kết nối! Giờ gửi tin nhắn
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

## Quản lý Session

Dùng lại session key để tiếp tục cuộc trò chuyện:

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

Bạn tự chọn key theo dạng `agent:<agentId>:ws:direct:<conversation-id>` và truyền cùng key đó trong mọi lần gọi. Response của `chat.send` không chứa session key; nếu bỏ qua key, mỗi lần gọi sẽ bắt đầu một session mới không có lịch sử. Event `agent` mang key trong `payload.sessionKey`.

## Keepalive

Server gửi ping frame mỗi 30 giây. Client phải trả lời bằng pong. Hầu hết thư viện WebSocket làm điều này tự động.

## Giới hạn Frame

| Giới hạn | Giá trị |
|-------|-------|
| Kích thước tin nhắn đọc | 512 KB |
| Deadline đọc | 60 giây |
| Deadline ghi | 10 giây |
| Buffer gửi | 256 tin nhắn |

Tin nhắn vượt giới hạn đọc sẽ làm đóng kết nối. Khi buffer gửi đầy, các tin nhắn gửi đi tiếp theo bị drop và ghi log.

## Xử lý lỗi

Request thất bại bao gồm chi tiết lỗi:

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

## Xử lý sự cố

| Vấn đề | Giải pháp |
|-------|----------|
| "Connection refused" | Kiểm tra gateway đang chạy trên host/port đúng. |
| "Unauthorized" | Xác minh token đúng. Kiểm tra user_id đã được cung cấp. |
| "Message too large" | Giảm kích thước tin nhắn (giới hạn 512 KB). |
| Không có streaming event | Đặt `stream: true` trong `chat.send`. Đảm bảo provider hỗ trợ streaming. Kiểm tra cấu hình model. |
| Kết nối bị ngắt | Server có thể đã đạt giới hạn message buffer. Kết nối lại và tiếp tục session. |

## Tiếp theo

- [Tổng quan](/channels-overview) — Khái niệm và chính sách channel
- [WebSocket Protocol](/websocket-protocol) — Tài liệu giao thức đầy đủ
- [Browser Pairing](/channel-browser-pairing) — Luồng pairing cho client tuỳ chỉnh

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
