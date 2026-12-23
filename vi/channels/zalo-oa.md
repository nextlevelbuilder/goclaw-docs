> Bản dịch từ [English version](/channel-zalo-oa)

# Channel Zalo OA

Tích hợp Zalo Official Account (OA). Chỉ hỗ trợ DM với kiểm soát truy cập dựa trên pairing và hỗ trợ hình ảnh.

## Thiết lập

**Tạo Zalo OA:**

1. Vào https://oa.zalo.me
2. Tạo Official Account (yêu cầu số điện thoại Zalo)
3. Đặt tên OA, avatar và ảnh bìa
4. Trong cài đặt OA, vào "Settings" → "API" → "Bot API"
5. Tạo API key
6. Sao chép API key để cấu hình

**Bật Zalo OA:**

Tạo một channel instance trong dashboard (**Channels → Add Channel**) hoặc bằng `POST /v1/channels/instances` (xem [Channel Instances](/channel-instances)):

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

Các khối channel trong `config.json` và biến môi trường chứa token của channel không khởi động channel nào.

## Cấu hình

`token` nằm trong `credentials` của instance; các key còn lại nằm trong `config`. `enabled` là trường của chính instance:

| Key | Kiểu | Mặc định | Mô tả |
|-----|------|---------|-------------|
| `enabled` | bool | true | Bật/tắt channel |
| `token` | string | bắt buộc | API key từ Zalo OA console |
| `allow_from` | list | -- | Danh sách trắng user ID |
| `dm_policy` | string | `"pairing"` | `pairing`, `allowlist`, `open`, `disabled` |
| `media_max_mb` | int | 5 | Được chấp nhận nhưng hiện không có tác dụng; hình ảnh nhận vào bị giới hạn ở 10 MB |
| `block_reply` | bool | -- | Ghi đè block_reply của gateway (nil=kế thừa) |
| `chat_behavior` | object | -- | Ghi đè [human-like delivery](/channels-overview#human-like-delivery) của gateway cho channel này (nil = kế thừa) |

## Tính năng

### Chỉ hỗ trợ DM

Zalo OA chỉ hỗ trợ nhắn tin trực tiếp. Chức năng nhóm không có sẵn. Tất cả tin nhắn được xử lý như DM.

### Long Polling

Bot luôn long-poll Zalo API để lấy tin nhắn mới. Không cần public URL. Server trả về tin nhắn và đánh dấu chúng đã đọc.

- Timeout poll: 30 giây (mặc định)
- Backoff khi lỗi: 5 giây
- Giới hạn văn bản: 2,000 ký tự mỗi tin nhắn
- Giới hạn hình ảnh nhận vào: 10 MB

### Hỗ trợ hình ảnh

Bot có thể nhận và gửi hình ảnh (JPG, PNG).

**Nhận**: Hình ảnh được tải xuống và lưu dưới dạng file tạm thời trong quá trình xử lý tin nhắn.

**Gửi**: Đặt marker `[photo:URL]` với URL hình ảnh công khai trong nội dung tin nhắn. Phần văn bản còn lại trở thành caption:

```
Here's your image [photo:https://example.com/image.jpg]
```

File đính kèm (ví dụ từ `send_file`) không được gửi trên Zalo OA.

### Pairing mặc định

Chính sách DM mặc định là `"pairing"`. User mới thấy hướng dẫn mã pairing với debounce 60 giây (không spam). Chủ sở hữu phê duyệt trong dashboard hoặc qua:

```bash
goclaw pairing approve CODE
```

## Xử lý sự cố

| Vấn đề | Giải pháp |
|-------|----------|
| "Invalid API key" | Kiểm tra token từ Zalo OA console. Đảm bảo OA đang hoạt động và Bot API đã được bật. |
| Không nhận được tin nhắn | Xác minh polling đang chạy (kiểm tra log). Đảm bảo OA có thể nhận tin nhắn (không bị tạm ngưng). |
| Upload hình ảnh thất bại | Xác minh hình ảnh trong `[photo:URL]` có thể truy cập công khai. Kiểm tra định dạng file (JPG/PNG). |
| Mã pairing không được gửi | Kiểm tra chính sách DM là `"pairing"`. Xác minh chủ sở hữu có thể gửi tin nhắn đến OA. |

## Tiếp theo

- [Tổng quan](/channels-overview) — Khái niệm và chính sách channel
- [Zalo Personal](/channel-zalo-personal) — Tích hợp tài khoản Zalo cá nhân
- [Telegram](/channel-telegram) — Thiết lập Telegram bot
- [Browser Pairing](/channel-browser-pairing) — Luồng pairing

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
