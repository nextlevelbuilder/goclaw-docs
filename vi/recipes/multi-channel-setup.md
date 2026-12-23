> Bản dịch từ [English version](/recipe-multi-channel)

# Multi-Channel Setup

> Đặt cùng một agent trên Telegram, Discord, và WebSocket cùng lúc.

## Tổng quan

GoClaw chạy nhiều channel từ một gateway process. Một agent duy nhất có thể nhận tin nhắn từ Telegram, Discord, và WebSocket client trực tiếp cùng lúc — mỗi channel có session scope riêng, nên các cuộc hội thoại được cách ly theo channel và người dùng.

**Bạn cần:**
- Một gateway đang hoạt động với ít nhất một agent đã tạo
- Truy cập web dashboard tại `http://localhost:18790`
- Bot token cho mỗi nền tảng nhắn tin

## Bước 1: Thu thập token

Bạn cần bot token cho mỗi nền tảng:

**Telegram:** Nhắn [@BotFather](https://t.me/BotFather) → `/newbot` → copy token
**Discord:** [discord.com/developers](https://discord.com/developers/applications) → New Application → Bot → Add Bot → copy token. Bật **Message Content Intent** trong Privileged Gateway Intents.

WebSocket không cần token bên ngoài — client xác thực bằng gateway token.

## Bước 2: Tạo channel instance

Mở web dashboard và vào **Channels → Create Instance**. Tạo một instance cho mỗi nền tảng:

**Telegram:**
- **Channel type:** Telegram
- **Name:** `main-telegram`
- **Agent:** Chọn agent của bạn
- **Credentials:** Dán bot token từ @BotFather
- **Config:** Đặt `dm_policy` thành `pairing` (khuyến nghị) hoặc `open`

Click **Save**.

**Discord:**
- **Channel type:** Discord
- **Name:** `main-discord`
- **Agent:** Chọn cùng agent
- **Credentials:** Dán Discord bot token
- **Config:** Đặt `dm_policy` thành `open`, `require_mention` thành `true`

Click **Save**.

Cả hai channel hoạt động ngay lập tức — không cần khởi động lại gateway. WebSocket được tích hợp trong gateway và không cần tạo instance.

Khi khởi động bạn sẽ thấy log như:
```
INFO telegram bot connected username=YourBotName
INFO discord bot connected username=YourBotName id=...
INFO goclaw gateway starting ...
```

<details>
<summary><strong>Qua API</strong></summary>

Gửi một request cho mỗi channel. `agent_id` là UUID của agent, lấy từ `GET /v1/agents/{agent_key}`:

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

Các khối channel và `bindings` trong `config.json`, cùng biến môi trường chứa token của channel, không khởi động hay định tuyến channel. Xem [Channel Instances](/channel-instances) để biết API đầy đủ.

</details>

## Bước 3: Kết nối WebSocket client

WebSocket được tích hợp trong gateway — không cần setup thêm. Kết nối và xác thực:

```javascript
const ws = new WebSocket('ws://localhost:18790/ws');

// Frame đầu tiên phải là connect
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

// Gửi tin nhắn chat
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

// Lắng nghe phản hồi và streaming chunk
ws.onmessage = (e) => {
  const frame = JSON.parse(e.data);
  if (frame.type === 'event' && frame.event === 'agent' && frame.payload.type === 'chunk') {
    process.stdout.write(frame.payload.payload.content);
  }
  // Response mang request id, không mang method
  if (frame.type === 'res' && frame.id === chatId) {
    console.log('\n[done]');
  }
};
```

Xem [WebSocket Channel](/channel-websocket) để biết tham khảo protocol đầy đủ.

## Bước 4: Xác minh cách ly cross-channel

Session tin nhắn trực tiếp luôn được cách ly theo channel và người dùng. Nghĩa là:
- Alice trên Telegram và Alice trên Discord có lịch sử hội thoại **riêng biệt**
- Agent xử lý họ như hai người dùng khác nhau

Xác minh cách ly trong dashboard: vào **Sessions** và lọc theo agent — bạn sẽ thấy session riêng cho mỗi channel.

Phạm vi này là cố định. Thiết lập cũ `sessions.dm_scope` trong `config.json` bị bỏ qua, và gateway ghi cảnh báo vào log nếu bạn đặt giá trị khác.

## Xử lý tin nhắn Telegram

Telegram có giới hạn 4096 ký tự mỗi tin nhắn. GoClaw tự động xử lý phản hồi dài:

- Tin nhắn dài được chia thành nhiều phần tại ranh giới tự nhiên (đoạn văn, code block)
- Định dạng HTML được thử trước cho output phong phú
- Nếu parse HTML thất bại, tin nhắn fallback sang plain text
- Không cần cấu hình — hoàn toàn tự động

## So sánh channel

| Tính năng | Telegram | Discord | WebSocket |
|-----------|----------|---------|-----------|
| Setup | @BotFather token | Developer Portal token | Không (dùng gateway token) |
| DM policy mặc định | `pairing` | `pairing` | Xác thực qua gateway token |
| Hỗ trợ group/server | Có | Có | N/A |
| Streaming | Tùy chọn (`dm_stream`) | Không (chỉ câu trả lời cuối) | Native (chunk event) |
| Cần mention trong group | Có (mặc định) | Có (mặc định) | N/A |
| Custom client | Không | Không | Có |

## Giới hạn tool theo channel

Bạn có thể cho phép bộ tool khác nhau cho mỗi channel. Vào **Agents → agent của bạn → Config tab** và cấu hình policy tool theo channel.

<details>
<summary><strong>Qua config.json</strong></summary>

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

WebSocket client (thường là developer hoặc tool nội bộ) có thể giữ toàn bộ quyền truy cập tool.

## File đính kèm

Khi agent dùng `write_file` để tạo file, nó tự động được gửi dưới dạng attachment trong channel. Tính năng này hoạt động trên Telegram, Discord, và các channel được hỗ trợ khác — không cần cấu hình thêm.

## Sự cố thường gặp

| Vấn đề | Giải pháp |
|---------|----------|
| Telegram bot không phản hồi | Kiểm tra `dm_policy`. Mặc định là `"pairing"` — phê duyệt mã mà bot trả lời (qua dashboard hoặc `goclaw pairing approve <code>`), hoặc đặt `"open"` để test. |
| Discord bot offline trong server | Xác minh bot đã được thêm vào server qua OAuth2 URL Generator với scope `bot` và quyền `Send Messages`. |
| WebSocket connect bị từ chối | Đảm bảo `token` trong connect frame khớp với `GOCLAW_GATEWAY_TOKEN`. Token trống sẽ bắt đầu [browser pairing](/channel-browser-pairing) và vẫn ở trạng thái chưa xác thực cho đến khi được phê duyệt; token sai bị từ chối với `UNAUTHORIZED`. |
| Tin nhắn định tuyến sai agent | Kiểm tra agent assignment của channel instance trong Dashboard → Channels. |
| Cùng user có session khác nhau trên Telegram vs Discord | Đúng như mong đợi. Session luôn tách biệt theo từng channel. |

## Tiếp theo

- [Telegram Channel](/channel-telegram) — tham khảo đầy đủ config Telegram bao gồm group, topic, và STT
- [Discord Channel](/channel-discord) — Discord gateway intent và thiết lập
- [WebSocket Channel](/channel-websocket) — tham khảo protocol RPC đầy đủ
- [Personal Assistant](/recipe-personal-assistant) — điểm khởi đầu single-channel

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
