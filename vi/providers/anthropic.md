> Bản dịch từ [English version](/provider-anthropic)

# Anthropic

> Tích hợp Claude native trong GoClaw — xây dựng trực tiếp trên Anthropic HTTP+SSE API với đầy đủ hỗ trợ extended thinking và prompt caching.

## Tổng quan

Anthropic provider là một HTTP client tự viết tay (không dùng SDK bên thứ ba). Nó nói chuyện trực tiếp với Anthropic Messages API, xử lý streaming qua SSE, tool use passback, và extended thinking blocks. Model mặc định là `claude-sonnet-4-5-20250929`. Prompt caching luôn bật — GoClaw đặt `cache_control: ephemeral` trên mọi request.

## Điều kiện tiên quyết

- Một Anthropic API key từ [console.anthropic.com](https://console.anthropic.com)
- Quota đủ cho các model bạn dự định dùng

## Cấu hình config.json

```json
{
  "providers": {
    "anthropic": {
      "api_key": "sk-ant-api03-..."
    }
  }
}
```

Để dùng base URL tùy chỉnh (ví dụ: proxy):

```json
{
  "providers": {
    "anthropic": {
      "api_key": "sk-ant-...",
      "api_base": "https://your-proxy.example.com/v1"
    }
  }
}
```

## Cấu hình qua Dashboard

Trong GoClaw dashboard, vào **Settings → Providers → Anthropic** và nhập API key. Key được mã hóa AES-256-GCM trước khi lưu. Thay đổi có hiệu lực ngay mà không cần restart.

## Các Model Được Hỗ Trợ

| Model | Context Window | Ghi chú |
|---|---|---|
| claude-opus-4-5 | 200k tokens | Mạnh nhất, chi phí cao nhất |
| claude-sonnet-4-5-20250929 | 200k tokens | Mặc định — cân bằng tốt giữa tốc độ và chất lượng |
| claude-haiku-4-5 | 200k tokens | Nhanh nhất, chi phí thấp nhất |
| claude-opus-4 | 200k tokens | Thế hệ trước |
| claude-sonnet-4 | 200k tokens | Thế hệ trước |

Để ghi đè model mặc định cho một agent cụ thể, đặt `model` trong config của agent đó.

## Tham số Sampling (Claude 4.6+)

Các model Claude mới hơn từ chối tham số sampling vô điều kiện. Với **Claude Opus/Sonnet 4.6+ và Opus 4.7+** (bất kỳ `claude-opus-4-*` hoặc `claude-sonnet-4-*` có minor version từ 6 trở lên), GoClaw loại bỏ `temperature` — và theo cùng quy tắc là `top_p`/`top_k` — khỏi **mọi** request, dù extended thinking có được bật hay không. Các model này trả về `HTTP 400` nếu có tham số sampling.

Điều này tách biệt với việc loại bỏ temperature theo đường thinking mô tả bên dưới (chỉ xóa `temperature` khi thinking đang hoạt động, cho mọi model Claude). Bạn không cần làm gì: GoClaw tự động bỏ các tham số này. Chỉ cần tránh hard-code giá trị sampling trong raw request đối với các model này.

## Extended Thinking

Anthropic provider triển khai `SupportsThinking() bool` và trả về `true`. Khi `thinking_level` được đặt trong request, GoClaw tự động kích hoạt tính năng extended thinking của Anthropic.

Token budget theo thinking level:

| Level | Budget |
|---|---|
| `low` | 4,096 tokens |
| `medium` | 10,000 tokens (mặc định) |
| `high` | 32,000 tokens |

Khi thinking được bật:
- Header `anthropic-beta: interleaved-thinking-2025-05-14` được gửi kèm
- Temperature bị loại bỏ (Anthropic yêu cầu điều này)
- `max_tokens` được tự động nâng lên `budget + 8192` nếu giá trị hiện tại quá thấp
- Thinking blocks được giữ nguyên và truyền lại trong các vòng lặp tool use

Để bật thinking, đặt trường `thinking_level` ở cấp cao nhất của agent, trong dashboard hoặc bằng `PUT /v1/agents/{id}`:

```json
{
  "thinking_level": "medium"
}
```

## Prompt Caching

Prompt caching luôn hoạt động. GoClaw đặt `cache_control: ephemeral` trên phần ổn định của system prompt (toàn bộ nội dung phía trên cache boundary) và trên tool definition cuối cùng. Các message hội thoại không mang cache breakpoint. Response `Usage` bao gồm `cache_creation_input_tokens` và `cache_read_input_tokens` để bạn theo dõi tỷ lệ cache hit trong tracing.

> **Sửa lỗi v3:** Cách triển khai prompt caching đã được sửa để đặt đúng vị trí có thể cache. Các agent có system prompt dài sẽ thấy tỷ lệ cache hit cải thiện sau khi nâng cấp.

## Phân giải Model Alias

GoClaw phân giải các Anthropic model alias khi liệt kê các model có sẵn. Khi `api_base` được đặt (ví dụ: cho proxy), việc liệt kê model tôn trọng URL base tùy chỉnh để phân giải alias hoạt động đúng với proxy tương thích API.

## Tool Use

Anthropic dùng định dạng tool schema khác OpenAI. GoClaw tự động chuyển đổi:
- Tools được gửi dưới dạng `input_schema` (không phải `parameters`)
- Tool results được bọc trong content block `tool_result`
- Khi thinking đang bật, các raw content block (bao gồm thinking signatures) được giữ nguyên và echo lại trong các vòng lặp tool tiếp theo — đây là yêu cầu của Anthropic API

## Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách xử lý |
|---|---|---|
| `HTTP 401` | API key không hợp lệ | Kiểm tra key bắt đầu bằng `sk-ant-` |
| `HTTP 400` khi dùng thinking | Đặt temperature song song với thinking | GoClaw tự xóa temperature; đừng hard-code nó trong raw request |
| `HTTP 400` đề cập temperature trên model 4.6+ | Claude Opus/Sonnet 4.6+ / Opus 4.7+ từ chối tham số sampling | GoClaw tự loại bỏ `temperature`/`top_p`/`top_k`; đừng hard-code tham số sampling |
| `HTTP 529` | Anthropic bị quá tải | GoClaw không retry status này. Chờ rồi thử lại, hoặc thiết lập [model fallback](/model-steering) trên agent |
| Thinking blocks không xuất hiện | Model không hỗ trợ thinking | Dùng claude-sonnet-4-5 hoặc claude-opus-4-5 |
| Chi phí token cao | Cache không hit | Đảm bảo system prompt ổn định giữa các request |

## Tiếp theo

- [OpenAI](/provider-openai) — GPT-4o và các model reasoning o-series
- [Tổng quan](/providers-overview) — kiến trúc provider và retry logic

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
