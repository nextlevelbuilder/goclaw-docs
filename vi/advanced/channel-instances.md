# Channel Instances

> Chạy nhiều tài khoản trên cùng loại channel — mỗi tài khoản có thông tin xác thực, agent binding, và quyền writer riêng.

## Tổng quan

**Channel instance** là kết nối được đặt tên giữa một tài khoản nhắn tin và một agent. Instance lưu trữ thông tin xác thực của tài khoản (được mã hóa khi lưu trữ nếu đã đặt `GOCLAW_ENCRYPTION_KEY`), config tùy chọn theo channel, và ID của agent sở hữu nó.

Vì các instance được lưu trong database và định danh bằng UUID, bạn có thể:

- Kết nối nhiều Telegram bot với các agent khác nhau trên cùng một server
- Thêm Slack workspace thứ hai mà không ảnh hưởng đến workspace đầu tiên
- Tắt một channel mà không xóa nó hoặc thông tin xác thực
- Xoay vòng credentials chỉ với một lệnh `PUT`

Mỗi instance thuộc về đúng một agent. Khi có tin nhắn đến trên tài khoản channel đó, GoClaw định tuyến đến agent đã được gắn kết.

```mermaid
graph LR
    TelegramBot1["Telegram bot @sales"] -->|channel_instance| AgentSales["Agent: sales"]
    TelegramBot2["Telegram bot @support"] -->|channel_instance| AgentSupport["Agent: support"]
    SlackWS["Slack workspace A"] -->|channel_instance| AgentOps["Agent: ops"]
```

### Instance mặc định

Các instance có `name` bằng với loại channel (`telegram`, `discord`, `feishu`, `zalo_oa`, `whatsapp`) hoặc kết thúc bằng `/default` là các instance **mặc định** (seeded). Instance mặc định **không thể xóa** qua API — chúng được GoClaw quản lý khi khởi động.

---

## Các loại channel được hỗ trợ

| `channel_type` | Mô tả |
|---|---|
| `telegram` | Telegram bot (Bot API token) |
| `discord` | Discord bot (bot token) |
| `slack` | Slack workspace (OAuth bot token + app token) |
| `whatsapp` | Tài khoản WhatsApp liên kết bằng mã QR (client đa thiết bị gốc) |
| `zalo_oa` | Zalo Official Account |
| `zalo_personal` | Tài khoản Zalo cá nhân |
| `feishu` | Feishu / Lark bot |
| `bitrix24` | Bitrix24 portal (Open Channel / chat bot) |
| `pancake` | Pancake multi-platform proxy (Facebook, Zalo OA, Instagram, TikTok, WhatsApp, Line) |
| `facebook` | Facebook Fanpage (Messenger + comment) |

---

## Đối tượng instance

Tất cả API response trả về đối tượng instance với credentials được che:

```json
{
  "id": "3f2a1b4c-0000-0000-0000-000000000001",
  "name": "telegram/sales-bot",
  "display_name": "Sales Bot",
  "channel_type": "telegram",
  "agent_id": "a1b2c3d4-...",
  "credentials": { "token": "***" },
  "has_credentials": true,
  "config": {},
  "enabled": true,
  "is_default": false,
  "created_by": "admin",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z"
}
```

| Trường | Kiểu | Ghi chú |
|---|---|---|
| `id` | UUID | Tự động tạo |
| `name` | string | Slug định danh duy nhất (ví dụ: `telegram/sales-bot`) |
| `display_name` | string | Nhãn hiển thị (tùy chọn) |
| `channel_type` | string | Một trong các loại được hỗ trợ ở trên |
| `agent_id` | UUID | Agent sở hữu instance này |
| `credentials` | object | Các key credential được hiển thị; giá trị luôn là `"***"` |
| `has_credentials` | bool | `true` nếu có credentials được lưu |
| `config` | object | Config theo từng channel (tùy chọn) |
| `enabled` | bool | `false` tắt instance mà không xóa |
| `is_default` | bool | `true` với instance seeded — không thể xóa |

---

## Tham chiếu `config` của instance

Đối tượng `config` chứa các thiết lập riêng theo từng channel. Ngoài các key theo từng channel được tài liệu hóa trên mỗi trang channel, có hai vấn đề xuyên channel đáng được nhắc đến ở đây.

### Ghi đè delivery (`chat_behavior`, `block_reply`)

Channel instance có thể ghi đè hành vi [human-like delivery](/channels-overview#human-like-delivery) ở cấp workspace:

| Key | Kiểu | Ghi chú |
|---|---|---|
| `chat_behavior` | object | Ghi đè `gateway.chat_behavior` cho instance này (bỏ trống = kế thừa). Chỉ đặt các trường bạn muốn thay đổi. |
| `block_reply` | bool | **Legacy.** Được đọc như giá trị mặc định kế thừa cho `intermediate_replies.enabled` khi trường mới chưa được đặt. |

Thứ tự phân giải là **Channel > Agent > Workspace**:

1. **Workspace** — `gateway.chat_behavior` (cơ sở).
2. **Agent** — `agents.other_config.delivery_behavior` ghi đè cơ sở workspace.
3. **Channel** — `config.chat_behavior` của instance có tiếng nói cuối cùng.

Mỗi cấp chỉ ghi đè các trường mà nó đặt, nên bạn có thể tinh chỉnh một thông số cho mỗi channel và kế thừa phần còn lại. Chỉ các channel triển khai interface `ChatBehaviorChannel` mới tôn trọng các ghi đè này (Bitrix24, Discord, Feishu/Lark, Pancake, Slack, Telegram, WhatsApp, Zalo OA, Zalo Personal).

### Passive channel memory (`passive_memory`)

Một instance có thể bật [passive channel memory extraction](/memory-system#passive-channel-memory-extraction) bằng cách thêm khối `passive_memory` vào `config` của nó:

```json
{
  "config": {
    "passive_memory": {
      "enabled": true,
      "review_mode": true,
      "interval_minutes": 360,
      "min_messages": 5
    }
  }
}
```

Mặc định tắt, chỉ áp dụng cho group ở v1, và phải qua review. Xem [Memory System › Passive Channel Memory Extraction](/memory-system#passive-channel-memory-extraction) để biết bảng trường đầy đủ và hành vi.

---

## REST API

Tất cả endpoint yêu cầu `Authorization: Bearer <token>`.

### Liệt kê instance

```bash
GET /v1/channels/instances
```

Tham số query: `search`, `limit` (tối đa 200, mặc định 50), `offset`.

```bash
curl http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer $GOCLAW_TOKEN"
```

Response:

```json
{
  "instances": [...],
  "total": 4,
  "limit": 50,
  "offset": 0
}
```

---

### Lấy instance

```bash
GET /v1/channels/instances/{id}
```

```bash
curl http://localhost:18790/v1/channels/instances/3f2a1b4c-... \
  -H "Authorization: Bearer $GOCLAW_TOKEN"
```

---

### Tạo instance

```bash
POST /v1/channels/instances
```

Trường bắt buộc: `name`, `channel_type`, `agent_id`.

```bash
curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer $GOCLAW_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "telegram/sales-bot",
    "display_name": "Sales Bot",
    "channel_type": "telegram",
    "agent_id": "a1b2c3d4-...",
    "credentials": {
      "token": "7123456789:AAF..."
    },
    "enabled": true
  }'
```

Trả về `201 Created` với đối tượng instance mới (credentials đã được che).

---

### Cập nhật instance

```bash
PUT /v1/channels/instances/{id}
```

Chỉ gửi các trường muốn thay đổi. Cập nhật credentials được **merge** vào credentials hiện có — cập nhật một phần không xóa các credential key khác.

```bash
# Chỉ xoay vòng bot token, giữ nguyên các credential khác
curl -X PUT http://localhost:18790/v1/channels/instances/3f2a1b4c-... \
  -H "Authorization: Bearer $GOCLAW_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "credentials": { "token": "7999999999:BBG..." }
  }'
```

```bash
# Tắt instance mà không xóa
curl -X PUT http://localhost:18790/v1/channels/instances/3f2a1b4c-... \
  -H "Authorization: Bearer $GOCLAW_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "enabled": false }'
```

Trả về `{ "status": "updated" }`.

---

### Xóa instance

```bash
DELETE /v1/channels/instances/{id}
```

Trả về `403 Forbidden` nếu instance là instance mặc định (seeded).

```bash
curl -X DELETE http://localhost:18790/v1/channels/instances/3f2a1b4c-... \
  -H "Authorization: Bearer $GOCLAW_TOKEN"
```

---

## Channel Health

Mỗi channel instance cung cấp runtime health snapshot. GoClaw theo dõi trạng thái vòng đời hiện tại, phân loại lỗi, bộ đếm lỗi, và gợi ý khắc phục cho operator.

### Trạng thái health

| Trạng thái | Ý nghĩa |
|---|---|
| `registered` | Instance được tạo nhưng chưa khởi động |
| `starting` | Channel đang khởi tạo (kết nối đến upstream) |
| `healthy` | Channel đang chạy và nhận tin nhắn |
| `degraded` | Channel đang chạy nhưng gặp sự cố |
| `failed` | Channel không khởi động được hoặc bị crash |
| `stopped` | Channel bị dừng có chủ đích |

### Phân loại lỗi

Khi channel chuyển sang trạng thái `failed` hoặc `degraded`, GoClaw phân loại lỗi thành một trong bốn loại:

| Loại | Ví dụ | Có thể retry |
|---|---|---|
| `auth` | 401 Unauthorized, token không hợp lệ | Không |
| `config` | Thiếu credentials, proxy URL không hợp lệ, agent không tìm thấy | Không |
| `network` | Timeout, connection refused, DNS thất bại, EOF | Có |
| `unknown` | Lỗi không mong đợi | Có |

### Gợi ý khắc phục

Mỗi channel bị lỗi có object `remediation` với `code`, `headline`, và `hint` chỉ đến UI surface liên quan (`credentials`, `advanced`, `reauth`, hoặc `details`). Ví dụ, lỗi auth Zalo Personal gợi ý mở lại luồng đăng nhập thay vì kiểm tra credentials.

Dữ liệu health có trên Web UI và qua WebSocket method `channels.status`. Các REST endpoint của instance không trả về dữ liệu này.

---

## Group file writers

Mỗi channel instance cung cấp các endpoint quản lý writer ủy quyền cho agent đã gắn kết. Writer kiểm soát ai có thể upload file thông qua tính năng group file.

```bash
# Liệt kê writer groups của một channel instance
GET /v1/channels/instances/{id}/writers/groups

# Liệt kê writers trong một group
GET /v1/channels/instances/{id}/writers?group_id=<group_id>

# Thêm writer
POST /v1/channels/instances/{id}/writers
{
  "group_id": "...",
  "user_id": "123456789",
  "display_name": "Alice",
  "username": "alice"
}

# Xóa writer
DELETE /v1/channels/instances/{id}/writers/{userId}?group_id=<group_id>
```

---

## Bảo mật credentials

- Credentials được **mã hóa AES** trước khi lưu trữ nếu đã đặt `GOCLAW_ENCRYPTION_KEY`. Không có key này, chúng được lưu không mã hóa, vì vậy hãy đặt key trước khi thêm credentials.
- API response **không bao giờ trả về credentials dạng plaintext** — tất cả giá trị được thay bằng `"***"`.
- `has_credentials: true` trong response xác nhận credentials đã được lưu.
- Cập nhật credentials một phần an toàn: GoClaw merge các key mới vào object hiện có (đã giải mã) trước khi mã hóa lại.

---

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `403` khi xóa | Instance là instance mặc định/seeded | Instance mặc định không thể xóa; thay vào đó dùng `enabled: false` để tắt |
| `400 invalid channel_type` | Lỗi đánh máy hoặc loại không được hỗ trợ | Dùng một trong: `telegram`, `discord`, `slack`, `whatsapp`, `zalo_oa`, `zalo_personal`, `feishu`, `bitrix24`, `pancake`, `facebook` |
| Tin nhắn không định tuyến đến agent | Instance bị tắt hoặc `agent_id` sai | Kiểm tra `enabled: true` và `agent_id` đúng |
| Credentials được lưu không mã hóa | `GOCLAW_ENCRYPTION_KEY` chưa được đặt | Đặt biến môi trường encryption key, sau đó nhập lại credentials |
| Cache cũ sau khi cập nhật | Cache trong bộ nhớ chưa được làm mới | GoClaw phát sự kiện cache-invalidate sau mỗi lần ghi; cache làm mới trong vài giây |

---

## Tiếp theo

- [Tổng quan Channel](/channels-overview)
- [Multi-Channel Setup](/recipe-multi-channel)
- [Multi-Tenancy](/multi-tenancy)

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
