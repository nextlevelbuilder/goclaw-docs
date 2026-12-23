# Kênh Feishu

Tích hợp nhắn tin [Feishu](https://www.feishu.cn/) (飞书) dành cho người dùng tại Trung Quốc — hỗ trợ DM, nhóm và message card qua WebSocket hoặc webhook.

## Cài đặt

**Tạo ứng dụng Feishu:**

1. Truy cập https://open.feishu.cn
2. Tạo custom app → điền Basic Information
3. Tại mục "Bots" → bật tính năng "Bot"
4. Đặt tên và avatar cho bot
5. Sao chép `App ID` và `App Secret`
6. Cấp quyền: `im:message`, `im:message.p2p_msg:send`, `im:message.group_msg:send`, `contact:user.id:readonly`

**Bật Feishu:**

Tạo một channel instance trong dashboard (**Channels → Add Channel**) hoặc bằng `POST /v1/channels/instances` (xem [Channel Instances](/channel-instances)):

```json
{
  "name": "my-feishu-bot",
  "channel_type": "feishu",
  "agent_id": "YOUR_AGENT_UUID",
  "enabled": true,
  "credentials": {
    "app_id": "YOUR_APP_ID",
    "app_secret": "YOUR_APP_SECRET"
  },
  "config": {
    "connection_mode": "websocket",
    "domain": "feishu",
    "dm_policy": "pairing",
    "group_policy": "pairing"
  }
}
```

Các khối channel trong `config.json` và biến môi trường chứa token của channel không khởi động channel nào.

## Cấu hình

`app_id`, `app_secret`, `encrypt_key` và `verification_token` nằm trong `credentials` của instance; các key còn lại nằm trong `config`. `enabled` là trường của chính instance:

| Key | Kiểu | Mặc định | Mô tả |
|-----|------|----------|-------|
| `enabled` | bool | true | Bật/tắt kênh |
| `app_id` | string | bắt buộc | App ID từ Feishu Developer Console |
| `app_secret` | string | bắt buộc | App Secret từ Feishu Developer Console |
| `encrypt_key` | string | -- | Khóa mã hóa tin nhắn (tùy chọn) |
| `verification_token` | string | -- | Token xác minh webhook (tùy chọn) |
| `domain` | string | `"lark"` | `"feishu"` cho Trung Quốc (phải đặt tường minh), `"lark"` cho Larksuite quốc tế |
| `connection_mode` | string | `"websocket"` | `"websocket"` hoặc `"webhook"` |
| `webhook_port` | int | 0 | Cổng cho webhook server riêng (0 = dùng chung cổng gateway) |
| `webhook_path` | string | `"/feishu/events"` | Đường dẫn webhook endpoint |
| `allow_from` | list | -- | Danh sách User ID được phép (DM) |
| `dm_policy` | string | `"pairing"` | `pairing`, `allowlist`, `open`, `disabled` |
| `group_policy` | string | `"pairing"` | `pairing`, `open`, `allowlist`, `disabled` |
| `group_allow_from` | list | -- | Danh sách Group ID được phép |
| `require_mention` | bool | true | Yêu cầu đề cập bot trong nhóm |
| `topic_session_mode` | string | `"disabled"` | `"disabled"` hoặc `"enabled"` để tách phiên theo thread |
| `text_chunk_limit` | int | 4000 | Số ký tự tối đa mỗi tin nhắn |
| `media_max_mb` | int | 30 | Kích thước file media tối đa (MB) |
| `render_mode` | string | `"auto"` | `"auto"` (tự phát hiện), `"card"`, `"raw"` |
| `streaming` | bool | true | Được chấp nhận nhưng hiện không có tác dụng |
| `reaction_level` | string | -- | `off` tắt reaction. `full` hoặc không đặt sẽ hiển thị reaction Typing trong khi agent làm việc. `minimal` không hiển thị gì. Form trong dashboard điền sẵn `off` |
| `history_limit` | int | 200 | Số tin nhắn nhóm đang chờ tối đa dùng làm ngữ cảnh (0 = mặc định, số âm = tắt) |
| `block_reply` | bool | -- | Ghi đè block_reply của gateway (nil=kế thừa) |
| `chat_behavior` | object | -- | Ghi đè [human-like delivery](/channels-overview#human-like-delivery) của gateway cho channel này (nil = kế thừa) |
| `voice_agent_id` | string | -- | Key của agent xử lý tin nhắn thoại |

## Chế độ kết nối

### WebSocket (Mặc định)

Kết nối liên tục với tự động kết nối lại. Khuyến nghị cho độ trễ thấp.

```json
{
  "connection_mode": "websocket"
}
```

### Webhook

Feishu gửi sự kiện qua HTTP POST. Chọn một trong hai:

1. **Gắn vào gateway mux** (`webhook_port: 0`, mặc định): Handler dùng chung cổng gateway
2. **Server riêng** (`webhook_port: 3000`): Listener webhook độc lập

```json
{
  "connection_mode": "webhook",
  "webhook_port": 0,
  "webhook_path": "/feishu/events"
}
```

Sau đó cấu hình webhook URL trong Feishu Developer Console:
- Gateway mux: `https://your-gateway.com/feishu/events`
- Server riêng: `https://your-webhook-host:3000/feishu/events`

Ở chế độ gateway mux, route được mount khi gateway khởi động. Nếu bạn tạo instance chế độ webhook trong khi gateway đang chạy, hãy khởi động lại gateway để URL tồn tại.

## Tính năng

### Streaming Card

Phản hồi không được stream. GoClaw gửi mỗi phản hồi khi đã hoàn tất, và `render_mode` quyết định định dạng:

- `auto` (mặc định) — Interactive card khi phản hồi có code block hoặc bảng, ngược lại là tin nhắn văn bản
- `card` — Luôn là interactive card
- `raw` — Luôn là tin nhắn văn bản

### Xử lý media

**Nhận vào**: Ảnh, file, audio, video, sticker được tự động tải và lưu:

| Loại | Phần mở rộng |
|------|-------------|
| Ảnh | `.png` |
| File | Phần mở rộng gốc |
| Audio | `.opus` |
| Video | `.mp4` |
| Sticker | `.png` |

Tối đa 30 MB theo mặc định (`media_max_mb`).

**Gửi ra**: File được tự động phát hiện và upload đúng loại (opus, mp4, pdf, doc, xls, ppt, hoặc stream).

**Tin nhắn post dạng rich**: GoClaw cũng trích xuất hình ảnh được nhúng trong tin nhắn rich-text `post` của Feishu (không chỉ tin nhắn hình ảnh độc lập). Ảnh trong nội dung post được tải xuống và đưa vào context tin nhắn đến cùng với media khác.

### Hỗ trợ @Mention

Bot gửi @mention Feishu gốc trong tin nhắn nhóm. Khi phản hồi của agent chứa pattern `@open_id` (ví dụ `@ou_abc123`), chúng được tự động chuyển thành phần tử `at` gốc của Lark, kích hoạt thông báo thực sự đến người dùng được đề cập. Hoạt động trong cả tin nhắn văn bản `post` và card tương tác.

### Phân giải mention

Feishu gửi token placeholder (ví dụ `@_user_1`). Bot phân tích danh sách mention và chuyển thành `@DisplayName`.

### Tách phiên theo thread

Khi `topic_session_mode: "enabled"`, mỗi thread có lịch sử hội thoại riêng biệt:

```
Session key: "{chatID}:topic:{rootMessageID}"
```

Các thread khác nhau trong cùng nhóm duy trì lịch sử riêng.

### Slash Command (Quản lý quyền ghi file)

Trong nhóm chat, thành viên có thể quản lý quyền ghi file bằng slash command:

| Lệnh | Mô tả |
|------|-------|
| `/addwriter <@mention hoặc reply>` | Cấp quyền ghi file cho người dùng trong nhóm |
| `/removewriter <@mention hoặc reply>` | Thu hồi quyền ghi file của người dùng |
| `/writers` | Liệt kê tất cả người dùng có quyền ghi file trong nhóm |

**Cách chỉ định người dùng mục tiêu:** Reply vào tin nhắn của họ và gửi lệnh, hoặc @mention họ trong cùng tin nhắn. Có thể tự cấp quyền cho bản thân bằng cách @mention chính mình.

**Phân quyền:** Chỉ các file writer hiện có mới được quản lý danh sách. Khi danh sách trống, người đầu tiên có thể khởi tạo bằng cách chỉ định mục tiêu cụ thể.

> Các lệnh này chỉ hoạt động trong nhóm chat. DM sẽ bị từ chối.

### Tự động tải tài liệu Lark Docx

Khi một URL tài liệu Lark docx được dán vào chat, GoClaw tự động phát hiện và tải nội dung tài liệu qua Lark API, đưa trực tiếp vào prompt của agent — không cần gọi tool.

**Định dạng URL hỗ trợ:**
- `https://*.feishu.cn/docx/<id>`
- `https://*.larksuite.com/docx/<id>`

**Scope quyền app bắt buộc:** `docx:document:readonly` — thêm trong Feishu Developer Console dưới mục Permissions & Scopes.

**Chi tiết triển khai:**
- LRU cache: 128 mục, TTL 5 phút (các link lặp lại trong cùng phiên được phục vụ từ cache)
- Nội dung được cắt ngắn ở 8.000 rune để vừa với context window của agent
- Các doc ID trùng lặp trong cùng tin nhắn được gộp lại — mỗi tài liệu chỉ được tải một lần

> Chỉ hỗ trợ URL `/docx/`. Sheets, Base, Wiki và các loại tài liệu Lark khác nằm ngoài phạm vi.

### Tool list_group_members

Khi kết nối với kênh Feishu, agent có quyền dùng tool `list_group_members`. Tool này trả về tất cả thành viên của nhóm chat hiện tại cùng `open_id` và tên hiển thị.

```
list_group_members(channel?, chat_id?) → { count, members: [{ member_id, name }] }
```

Các trường hợp dùng: kiểm tra thành viên trong nhóm, xác định người dùng trước khi mention, theo dõi sự hiện diện. Để @mention thành viên trong phản hồi, dùng `@member_id` (ví dụ `@ou_abc123`) — bot tự chuyển thành mention Feishu gốc có thông báo.

> Tool này chỉ khả dụng trên kênh Feishu/Lark. Nó sẽ không xuất hiện trong danh sách tool cho các loại kênh khác.

### Speech-to-Text

Tin nhắn thoại được chuyển thành văn bản bằng ElevenLabs khi đã cấu hình API key của ElevenLabs (`tts.elevenlabs.api_key` hoặc `GOCLAW_TTS_ELEVENLABS_API_KEY`). Mỗi tin nhắn có giới hạn 10 giây cho việc chuyển văn bản.

Đặt `voice_agent_id` trong `config` của instance để chuyển tin nhắn thoại đến một agent cụ thể.

## Xử lý sự cố

| Sự cố | Giải pháp |
|-------|-----------|
| "Invalid app credentials" | Kiểm tra app_id và app_secret. Đảm bảo ứng dụng đã được publish. |
| Webhook không nhận sự kiện | Xác minh webhook URL có thể truy cập công khai. Kiểm tra event subscriptions trong Feishu Developer Console. |
| WebSocket liên tục ngắt kết nối | Kiểm tra mạng. Xác minh app có quyền `im:message`. |
| Phản hồi không hiển thị dạng card | Kiểm tra `render_mode`. Với `auto`, chỉ phản hồi có code block hoặc bảng mới dùng card. |
| Upload media thất bại | Xác minh loại file phù hợp. Kiểm tra kích thước file không vượt `media_max_mb`. |
| Mention không được phân giải | Đảm bảo bot được đề cập. Kiểm tra danh sách mention trong webhook payload. |
| Sai domain | Người dùng Trung Quốc phải đặt `domain: "feishu"`. Người dùng quốc tế dùng `domain: "lark"`. |

## Tiếp theo

- [Tổng quan](/channels-overview) — Khái niệm và chính sách kênh
- [Larksuite](/channel-larksuite) — Cài đặt Larksuite (quốc tế)
- [Telegram](/channel-telegram) — Cài đặt Telegram bot
- [Browser Pairing](/channel-browser-pairing) — Luồng ghép cặp trình duyệt

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
