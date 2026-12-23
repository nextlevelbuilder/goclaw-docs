> Bản dịch từ [English version](/troubleshoot-channels)

# Vấn đề Channel

> Troubleshooting theo channel cho Telegram, Discord, Feishu, Zalo, và WhatsApp.

## Tổng quan

Mỗi channel có connection mode, permission model, và đặc thù định dạng tin nhắn riêng. Trang này bao gồm các pattern lỗi phổ biến nhất cho mỗi channel. Để xem vấn đề cấp gateway (khởi động, WebSocket, rate limiting), xem [Các vấn đề thường gặp](/troubleshoot-common).

## Mẹo Chung

- Lỗi channel xuất hiện trong gateway log với tên channel làm context (ví dụ `"feishu bot probe failed"`, `"zalo getUpdates error"`).
- Tất cả channel tự reconnect sau lỗi tạm thời. Warning log không có nghĩa channel hỏng vĩnh viễn.
- Kiểm tra trạng thái channel qua dashboard hoặc RPC method `channels.status`.

---

## Telegram

Telegram dùng **long polling** — không cần webhook URL public.

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| `create telegram bot: ...` khi khởi động | Bot token không hợp lệ | Xác minh `token` của instance với `@BotFather` |
| `start long polling: ...` | Lỗi mạng hoặc token bị thu hồi | Kiểm tra kết nối đến `api.telegram.org`; cấp token mới nếu cần |
| Bot không phản hồi trong group | Group chưa pairing, bot không được mention, hoặc privacy mode đang bật | Phê duyệt mã pairing của group (`group_policy` mặc định là `pairing`); @mention bot (`require_mention` mặc định là true); tắt privacy mode qua `@BotFather` → `/setprivacy` |
| Menu command không đồng bộ | `setMyCommands` bị rate limit | Tự retry; restart gateway sau vài giây |
| Proxy không kết nối | Proxy URL không hợp lệ | Dùng định dạng `http://user:pass@host:port` trong field config `proxy` |
| Bảng trông lạ | HTML Telegram không hỗ trợ bảng | Bình thường — GoClaw render bảng dạng ASCII trong block `<pre>` |
| Reasoning bubble không bao giờ xuất hiện | `reasoning_delivery` chưa đặt/`off`, hoặc streaming tắt | Đặt `reasoning_delivery: "always_bubbles"` để hiển thị reasoning dưới dạng tin nhắn bubble ngay cả khi `dm_stream`/`group_stream` tắt |

**Credential bắt buộc:** `token`, đặt trên [channel instance](/channel-instances). Biến môi trường chứa token của channel không khởi động channel nào.

---

## Discord

Discord dùng kết nối **gateway WebSocket** lâu dài.

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| `create discord session: ...` khi khởi động | Bot token không hợp lệ | Xác minh `token` của instance trong Discord developer portal |
| `open discord session: ...` | Không thể kết nối Discord gateway | Kiểm tra mạng; xem [status.discord.com](https://status.discord.com) |
| Bot không nhận tin nhắn | Thiếu Gateway Intents | Bật **Message Content Intent** trong Discord developer portal → Bot |
| Tin nhắn bị cắt | Giới hạn 2000 ký tự Discord | GoClaw tự chunk; kiểm tra code block lớn gần giới hạn |
| Pairing reply không được gửi | DM permission chưa được cấp | Bot phải chia sẻ server với user và có DM permission |

**Credential bắt buộc:** `token`, đặt trên [channel instance](/channel-instances).

**Checklist Intents** (Discord developer portal → Bot → Privileged Gateway Intents):
- [x] Message Content Intent

---

## Feishu / Lark

Feishu hỗ trợ hai chế độ: **WebSocket** (mặc định, không cần URL public) và **Webhook** (cần HTTPS endpoint public).

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| `feishu app_id and app_secret are required` | Thiếu credentials | Đặt `app_id` và `app_secret` trong credentials của instance |
| `feishu bot probe failed` (chỉ warning) | Fetch bot info thất bại; channel vẫn khởi động | Kiểm tra app permission trong Feishu console; không fatal |
| `feishu websocket error` (reconnects) | WS connection bị ngắt | Tự reconnect; lỗi kéo dài gợi ý firewall đang chặn `*.larksuite.com` |
| Webhook signature verification thất bại | Token hoặc encrypt key sai | Xác minh `verification_token` và `encrypt_key` của instance khớp app config |
| Event không được deliver ở webhook mode | Feishu không kết nối được server | Đảm bảo HTTPS endpoint public; Feishu yêu cầu SSL |
| `feishu send media failed` | File thiếu hoặc không đọc được, hoặc upload bị từ chối | GoClaw upload file local lên Feishu, nên không cần URL public; kiểm tra file tồn tại và app có scope `im:resource` |

**Credentials bắt buộc** trên [channel instance](/channel-instances):

```jsonc
{
  "app_id": "cli_xxxx",
  "app_secret": "your_secret",
  // Chỉ webhook mode:
  "encrypt_key": "your_encrypt_key",
  "verification_token": "your_token"
}
```

Đặt `connection_mode: "websocket"` (mặc định) hoặc `"webhook"` trong `config` của instance.

---

## Zalo

Zalo OA Bot **chỉ DM** (không có group chat) với giới hạn 2000 ký tự text mỗi tin nhắn. GoClaw tự chunk response dài hơn. Chạy ở polling mode.

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| `zalo token is required` | Thiếu OA token | Đặt `token` trong credentials của instance thành Zalo OA access token của bạn |
| `zalo getMe failed` | Token không hợp lệ hoặc hết hạn | Refresh token trong Zalo Developer Console; OA token hết hạn định kỳ |
| Bot không phản hồi | DM policy cấu hình sai | Kiểm tra `dm_policy` trong channel config |
| `zalo getUpdates error` trong logs | Polling error (trừ HTTP 408) | HTTP 408 là bình thường (timeout, không có update); lỗi khác retry sau 5s |
| Group message bị bỏ qua | Giới hạn platform | Zalo OA chỉ hỗ trợ DM — đây là thiết kế |

**Credential bắt buộc:** `token`, đặt trên [channel instance](/channel-instances).

---

## WhatsApp

WhatsApp **kết nối trực tiếp** (native multi-device protocol). Không cần bridge service bên ngoài. Trạng thái xác thực lưu trong database.

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| Không hiển thị QR | Không kết nối được WhatsApp server | Kiểm tra mạng (port 443, 5222) |
| Quét QR nhưng không xác thực | Trạng thái xác thực bị hỏng | Dùng nút Re-authenticate hoặc restart channel |
| `whatsapp: bridge_url is no longer supported` | Cấu hình cũ còn | Xóa `bridge_url` khỏi config/credentials — không còn cần |
| Gửi `whatsapp not connected` | Chưa xác thực | Scan QR qua UI wizard trước |
| Log hiện `logged out` | WhatsApp thu hồi phiên | Dùng nút Re-authenticate scan QR mới |
| Tin nhắn nhóm bị bỏ qua | Chính sách hoặc mention gate | Kiểm tra group_policy và require_mention |
| Media download thất bại | Mạng hoặc file | Kiểm tra log; xác nhận temp dir ghi được; tối đa 20 MB/file |

Xác thực qua GoClaw UI (Channels > WhatsApp > Re-authenticate).

---

## Bitrix24

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| Domain self-hosted bị từ chối | Validation an toàn SSRF | FQDN của portal phải phân giải về một IP public. Các dải IP loopback/private/metadata và tên `localhost` / `.local` / `.localhost` bị chặn; port bất kỳ phải nằm trong khoảng 1–65535. Domain cloud `*.bitrix24.*` bỏ qua kiểm tra này. |

---

## Human-like Delivery & Passive Memory

Các tính năng này **mặc định tắt**. Nếu bạn mong đợi chúng nhưng không thấy gì, hãy kiểm tra config.

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| Quick-ack / progress reply không xuất hiện | `gateway.chat_behavior` đang tắt (mặc định) | Bật `chat_behavior` (và các khối con `quick_ack` / `intermediate_replies`); xác minh `provider`/`model` của sidecar phân giải được. Xem [Human-like Delivery](/channels-overview#human-like-delivery). |
| Hành vi khác nhau theo channel | Phân giải override | Thứ tự là **Channel > Agent > Workspace** — `chat_behavior` cấp channel thắng so với cơ sở agent và workspace. |
| Passive channel memory không trích xuất | `passive_memory.enabled` tắt, không phải group, hoặc chưa đạt `min_messages` | Bật `passive_memory`; lưu ý chỉ áp dụng cho group ở v1. Xem [Memory System › Passive Channel Memory Extraction](/memory-system#passive-channel-memory-extraction). |

---

## Trạng Thái Channel Health

GoClaw v3 theo dõi trạng thái runtime của từng channel. Dashboard và RPC `channels.status` phản ánh các trạng thái sau:

| Trạng thái | Ý nghĩa |
|------------|---------|
| `registered` | Channel đã cấu hình nhưng chưa khởi động |
| `starting` | Channel đang trong quá trình khởi động |
| `healthy` | Đã kết nối và nhận tin nhắn |
| `degraded` | Đã kết nối nhưng đang gặp lỗi |
| `failed` | Channel dừng do lỗi không thể phục hồi |
| `stopped` | Channel đã tắt sạch |

Khi channel vào trạng thái `failed`, dashboard hiển thị gợi ý khắc phục (ví dụ: "Review channel credentials" hoặc "Check upstream reachability"). `failed` với `failure_kind: auth` yêu cầu cập nhật credential — channel sẽ không tự phục hồi. `failed` với `failure_kind: network` có thể retry và channel tự reconnect.

## Tiếp theo

- [Vấn đề provider](/troubleshoot-providers)
- [Vấn đề database](/troubleshoot-database)
- [Các vấn đề thường gặp](/troubleshoot-common)

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
