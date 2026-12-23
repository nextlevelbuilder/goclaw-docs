> Bản dịch từ [English version](/channel-browser-pairing)

# Browser Pairing

Luồng xác thực bảo mật cho client WebSocket tuỳ chỉnh sử dụng mã pairing 8 ký tự. Lý tưởng cho web app riêng tư và desktop client cần xác minh danh tính thiết bị.

> **Browser pairing vs. cookie sync.** Browser **pairing** xác thực một *client* (trình duyệt hoặc desktop app) để nó có thể giao tiếp với gateway. **Selected cookie sync** sao chép *cookie đăng nhập của site* vào trình duyệt phía server của agent để agent có thể hoạt động như một phiên đã đăng nhập. Dùng pairing để cho một thiết bị kết nối; dùng cookie sync để cấp cho agent quyền truy cập một site bạn đã đăng nhập. Xem [Browser Automation → Selected Cookie Sync](/browser-automation#selected-cookie-sync).

## Luồng Pairing

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant G as Gateway
    participant O as Owner (CLI/Dashboard)

    C->>G: connect (không có token)
    G->>C: pending_pairing: mã ABCD1234<br/>và sender_id (có hiệu lực 60 phút)
    G->>O: Yêu cầu xuất hiện trong<br/>danh sách pairing đang chờ

    Note over C: User hiển thị mã cho owner

    O->>G: Phê duyệt mã: device.pair.approve<br/>code=ABCD1234
    G->>G: Thêm vào paired_devices<br/>Đánh dấu request đã xử lý

    C->>G: Poll browser.pairing.status
    G->>C: approved
    C->>G: connect với sender_id
    G->>G: Xác minh với paired_devices
    G->>C: OK, đã xác thực!

    C->>G: WebSocket: chat.send
    G->>C: Response + events
```

## Định dạng Mã

**Tạo mã:**

- Độ dài: 8 ký tự
- Bảng chữ cái: `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (loại bỏ ký tự mơ hồ: 0, O, 1, I, L)
- TTL: 60 phút
- Tối đa chờ mỗi tài khoản: 3

**Mã ví dụ:**
- `ABCD1234`
- `XY8PQRST`
- `2M5H9JKL`

## Triển khai

### Bước 1: Yêu cầu Mã (Client)

Mở WebSocket tới `ws://localhost:18790/ws` và gửi `connect` không kèm `token`:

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

**Response:**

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

Lưu `sender_id` và giữ kín: sau khi được phê duyệt, client dùng nó để xác thực.

Hiển thị mã cho user:

```
Please share this code with your gateway owner:

  ABCD1234

It expires in 60 minutes.
```

### Bước 2: Phê duyệt Mã (Owner)

Owner chạy lệnh CLI hoặc dùng dashboard để phê duyệt:

```bash
goclaw pairing approve ABCD1234
```

Hoặc qua WebSocket (chỉ admin):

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

**Response:**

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

### Bước 3: Kết nối (Client)

Trong khi chờ, client poll trạng thái phê duyệt trên cùng kết nối:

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

Trường `status` trong payload là `pending`, `approved` hoặc `expired`. Khi trạng thái là `approved`, client kết nối bằng `sender_id` của mình:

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

**Response:**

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

Response còn có nhiều trường khác ngoài những trường hiển thị ở đây.

### Bước 4: Dùng Session (Client)

Khi kết nối lại, gửi lại `sender_id` đã lưu:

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

## Thuộc tính Bảo mật

- **Dùng một lần**: Mỗi mã pairing chỉ dùng một lần rồi bị vô hiệu hoá
- **Có hạn**: Mã hết hạn sau 60 phút
- **Giới hạn chờ**: Tối đa 3 request chờ mỗi tài khoản (ngăn spam)
- **Phê duyệt từ owner**: Chỉ owner gateway mới có thể phê duyệt mã (yêu cầu quyền admin)
- **Định danh thiết bị**: Sau khi được phê duyệt, client xác thực bằng `sender_id` của mình
- **Debouncing**: Thông báo phê duyệt pairing được debounce theo người gửi (60 giây)
- **Xác thực từ chối mặc định**: Khi xác thực thất bại, mặc định là từ chối — không có trạng thái phê duyệt một phần hay mơ hồ
- **Giới hạn tốc độ**: Yêu cầu mã pairing được giới hạn theo người gửi để ngăn bruteforce
- **Xử lý lỗi DB tạm thời**: Kiểm tra `IsPaired` xử lý gracefully lỗi database tạm thời — lỗi DB trả về từ chối thay vì vô tình cho phép truy cập

## Hành vi Pairing theo từng Channel

Cách channel kích hoạt luồng pairing khác nhau tuỳ loại channel.

**Nhóm Discord:** Khi `group_policy: "pairing"` được kích hoạt và `require_mention: true` (mặc định của Discord), lời mời pairing chỉ được gửi cho người dùng chưa pairing nếu họ @mention bot một cách rõ ràng hoặc reply vào tin nhắn của bot. Tin nhắn gửi vào nhóm mà không gửi đến bot sẽ được lưu vào buffer và không tạo ra pairing reply. Điều này ngăn spam pairing trong server công khai khi nhiều user có thể thấy tin nhắn của bot.

Với DM, lời mời pairing được gửi ngay khi người dùng chưa pairing gửi tin nhắn (giống các channel khác).

## Ví dụ JavaScript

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
    // sender_id rỗng sẽ yêu cầu mã pairing mới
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
    // Xử lý các response khác...
  }

  pollStatus() {
    setTimeout(() => this.send('browser.pairing.status', { sender_id: this.senderId }), 5000);
  }
}
```

## Xử lý sự cố

| Vấn đề | Giải pháp |
|-------|----------|
| "Code expired" | Mã chỉ có hiệu lực 60 phút. Yêu cầu mã mới. |
| "Code not found" | Mã chưa bao giờ tồn tại hoặc đã được dùng. Yêu cầu mã mới. |
| "Max pending exceeded" | Quá nhiều request chờ. Chờ hoặc nhờ owner thu hồi mã cũ. |
| "Unauthorized" | Owner chưa phê duyệt mã. Kiểm tra với owner. |
| `sender_id` đã lưu không còn được chấp nhận | Pairing có thể đã hết hạn hoặc bị thu hồi. `connect` trả về mã pairing mới; nhờ owner phê duyệt mã đó. |

## Tiếp theo

- [Tổng quan](/channels-overview) — Khái niệm và chính sách channel
- [WebSocket](/channel-websocket) — Giao tiếp RPC trực tiếp
- [Telegram](/channel-telegram) — Thiết lập Telegram
- [WebSocket Protocol](/websocket-protocol) — Tài liệu giao thức đầy đủ

<!-- goclaw-source: d85bf171 | cập nhật: 2026-06-07 -->
