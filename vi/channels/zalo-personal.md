> Bản dịch từ [English version](/channel-zalo-personal)

# Channel Zalo Personal

Tích hợp tài khoản Zalo cá nhân không chính thức sử dụng giao thức được dịch ngược (zcago). Hỗ trợ DM và nhóm với kiểm soát truy cập hạn chế.

## Cảnh báo: Dùng theo rủi ro của bạn

Zalo Personal dùng **giao thức không chính thức, được dịch ngược**. Tài khoản của bạn có thể bị khoá, cấm, hoặc hạn chế bởi Zalo bất kỳ lúc nào. **KHÔNG** khuyến nghị dùng cho bot production. Dùng [Zalo OA](/channel-zalo-oa) cho các tích hợp chính thức.

Cảnh báo bảo mật được ghi log khi khởi động: `security.unofficial_api`.

## Thiết lập

**Yêu cầu:**
- Tài khoản Zalo cá nhân
- Ứng dụng Zalo trên điện thoại, để quét mã QR đăng nhập

**Bật Zalo Personal:**

1. Trong dashboard, vào **Channels → Add Channel** và chọn Zalo Personal
2. Chọn agent và tạo instance
3. Quét mã QR bằng ứng dụng Zalo

GoClaw lưu phiên đăng nhập làm credentials của instance (`imei`, `cookie`, `userAgent`, và `language` tùy chọn) rồi khởi động channel. Bạn không bao giờ phải nhập số điện thoại hay mật khẩu.

Ví dụ `config` của instance:

```json
{
  "dm_policy": "allowlist",
  "group_policy": "allowlist",
  "allow_from": ["friend_zalo_id", "group_chat_id"]
}
```

Khối `channels.zalo_personal` trong `config.json` không khởi động channel.

## Cấu hình

Các key này nằm trong `config` của channel instance. `enabled` là trường của chính instance:

| Key | Kiểu | Mặc định | Mô tả |
|-----|------|---------|-------------|
| `enabled` | bool | true | Bật/tắt channel |
| `allow_from` | list | -- | Danh sách trắng user/group ID |
| `dm_policy` | string | `"allowlist"` | `pairing`, `allowlist`, `open`, `disabled` (mặc định hạn chế) |
| `group_policy` | string | `"allowlist"` | `open`, `allowlist`, `disabled` (mặc định hạn chế) |
| `require_mention` | bool | true | Yêu cầu mention bot trong nhóm |
| `block_reply` | bool | -- | Ghi đè block_reply của gateway (nil=kế thừa) |
| `chat_behavior` | object | -- | Ghi đè [human-like delivery](/channels-overview#human-like-delivery) của gateway cho channel này (nil = kế thừa) |

## Tính năng

### So sánh với Zalo OA

| Khía cạnh | Zalo OA | Zalo Personal |
|--------|---------|---------------|
| Giao thức | Official Bot API | Dịch ngược (zcago) |
| Loại tài khoản | Official Account | Tài khoản cá nhân |
| Hỗ trợ DM | Có | Có |
| Hỗ trợ nhóm | Không | Có |
| Chính sách DM mặc định | `pairing` | `allowlist` (hạn chế) |
| Chính sách nhóm mặc định | N/A | `allowlist` (hạn chế) |
| Phương thức xác thực | API key | Đăng nhập bằng mã QR |
| Mức độ rủi ro | Không có | Cao (tài khoản có thể bị cấm) |
| Khuyến nghị cho | Bot chính thức | Chỉ phát triển/kiểm thử |

### Hỗ trợ DM & Nhóm

Khác với Zalo OA, Personal hỗ trợ cả DM và nhóm:

- DM: Cuộc trò chuyện trực tiếp với từng user
- Nhóm: Group chat (Zalo chat group)
- Chính sách mặc định là **hạn chế**: `allowlist` cho cả DM và nhóm

Cho phép user/nhóm cụ thể qua `allow_from`:

```json
{
  "allow_from": [
    "user_zalo_id_1",
    "user_zalo_id_2",
    "group_chat_id_3"
  ]
}
```

### Xác thực

Đăng nhập bằng cách quét mã QR với ứng dụng Zalo. GoClaw lưu phiên đăng nhập nhận được và dùng lại khi khởi động lại.

**Xác thực lại bằng QR**: Khi xác thực lại qua quét QR (ví dụ sau khi session hết hạn), GoClaw huỷ an toàn session trước đó trước khi bắt đầu luồng QR mới. Cơ chế huỷ race-safe này ngăn nhiều session chạy đồng thời và tránh xung đột trong quá trình đăng nhập.

### Xử lý Media

Việc gửi media bao gồm xác minh sau khi ghi — các file được xác nhận đã ghi xuống đĩa trước khi gửi đến Zalo API.

### Khả năng phục hồi

Khi kết nối thất bại:
- Tối đa 10 lần thử khởi động lại
- Exponential backoff: 2s → tối đa 60s
- Xử lý đặc biệt cho mã lỗi 3000: trì hoãn ban đầu 60s (phiên trùng lặp — tài khoản đang được kết nối ở nơi khác)
- Typing controller theo thread (local key)

## Xử lý sự cố

| Vấn đề | Giải pháp |
|-------|----------|
| "Account locked" | Tài khoản bị Zalo hạn chế. Điều này xảy ra thường xuyên với tích hợp bot. Dùng Zalo OA thay thế. |
| "Invalid credentials" | Phiên đã lưu đã hết hạn hoặc bị thu hồi. Đăng nhập lại bằng mã QR từ dashboard. |
| Không nhận được tin nhắn | Kiểm tra `allow_from` có bao gồm người gửi. Xác minh chính sách DM/nhóm không phải `disabled`. |
| Bot liên tục ngắt kết nối | Kiểm tra log về mã 3000 (phiên trùng lặp). Đóng các phiên khác dùng cùng tài khoản, chẳng hạn Zalo Web hoặc một GoClaw instance khác. |
| Cảnh báo "Unofficial API" | Điều này bình thường. Hãy nhận thức rủi ro và chỉ dùng cho phát triển/kiểm thử. |

## Tiếp theo

- [Tổng quan](/channels-overview) — Khái niệm và chính sách channel
- [Zalo OA](/channel-zalo-oa) — Tích hợp Zalo chính thức (khuyến nghị)
- [Telegram](/channel-telegram) — Thiết lập Telegram bot
- [Browser Pairing](/channel-browser-pairing) — Luồng pairing

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
