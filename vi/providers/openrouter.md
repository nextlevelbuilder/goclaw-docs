> Bản dịch từ [English version](/provider-openrouter)

# OpenRouter

> Truy cập 100+ model từ Anthropic, Google, Meta, Mistral, và nhiều hơn nữa chỉ qua một API key.

## Tổng quan

OpenRouter là một LLM aggregator cung cấp một unified endpoint tương thích OpenAI. GoClaw dùng chung cách triển khai `OpenAIProvider` cho OpenRouter, với một điểm quan trọng: model ID phải bao gồm provider prefix (ví dụ: `anthropic/claude-sonnet-4-5-20250929`). Nếu bạn truyền tên model không có prefix cho provider trong `config.json`, GoClaw tự động fallback về model mặc định của provider đó.

## Điều kiện tiên quyết

- Một OpenRouter API key từ [openrouter.ai](https://openrouter.ai)
- Credits được nạp vào tài khoản OpenRouter

## Cấu hình config.json

```json
{
  "providers": {
    "openrouter": {
      "api_key": "sk-or-v1-..."
    }
  }
}
```

Provider này luôn dùng `https://openrouter.ai/api/v1`; đặt `api_base` trong block này không thay đổi được điều đó. Để đi qua proxy, thêm một provider OpenRouter từ dashboard và đặt API base ở đó.

## Cấu hình qua Dashboard

Vào **Settings → Providers → OpenRouter** trong dashboard và dán API key. Key được mã hóa AES-256-GCM trước khi lưu.

## Định dạng Model ID

OpenRouter yêu cầu model ID theo định dạng `provider/model-name`. Ví dụ:

| Provider | Model ID |
|---|---|
| Anthropic Claude Sonnet | `anthropic/claude-sonnet-4-5-20250929` |
| Anthropic Claude Opus | `anthropic/claude-opus-4-5` |
| Google Gemini 2.5 Pro | `google/gemini-2.5-pro` |
| Meta Llama 3.3 70B | `meta-llama/llama-3.3-70b-instruct` |
| Mistral Large | `mistralai/mistral-large` |
| DeepSeek R1 | `deepseek/deepseek-r1` |

Xem toàn bộ model tại [openrouter.ai/models](https://openrouter.ai/models).

## Cách hoạt động của resolveModel

Logic `resolveModel()` của GoClaw áp dụng cho provider OpenRouter được cấu hình trong `config.json`:

- Nếu model string có `/` → dùng nguyên như vậy
- Nếu model string không có `/` → fallback về model mặc định của provider, `anthropic/claude-sonnet-4-5-20250929`

Điều này tránh việc gửi tên model không có prefix (như `claude-sonnet-4-5`) mà OpenRouter sẽ từ chối. Provider được thêm từ dashboard không có model mặc định để fallback, nên luôn đặt ID đầy đủ dạng `provider/model-name` cho các agent dùng chúng.

Để đặt model cho một agent:

```json
{
  "provider": "openrouter",
  "model": "anthropic/claude-sonnet-4-5-20250929"
}
```

## Header nhận dạng

GoClaw tự động gửi header nhận dạng với mọi request đến OpenRouter API:

| Header | Giá trị | Mục đích |
|---|---|---|
| `HTTP-Referer` | `https://goclaw.sh` | Nhận dạng site cho bảng xếp hạng OpenRouter |
| `X-Title` | `GoClaw` | Tên app hiển thị trong OpenRouter analytics |

Các header này được gửi cho cả provider OpenRouter cấu hình qua config-file và dashboard. Không cần cấu hình. Provider mà bạn tạo hoặc sửa trong dashboard bắt đầu gửi các header này sau lần restart gateway tiếp theo.

## Tính năng được hỗ trợ

OpenRouter chuyển tiếp hầu hết tính năng đến provider model bên dưới. Tính khả dụng phụ thuộc vào model:

| Tính năng | Ghi chú |
|---|---|
| Streaming | Hỗ trợ tất cả model |
| Tool use / function calling | Hỗ trợ hầu hết model |
| Vision | Phụ thuộc model (ví dụ: GPT-4o, Claude Sonnet) |
| Reasoning / thinking | Phụ thuộc model (ví dụ: DeepSeek R1, o3) |
| Usage stats | Trả về trong chunk streaming cuối |

## Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách xử lý |
|---|---|---|
| `HTTP 401` | API key không hợp lệ | Kiểm tra key bắt đầu bằng `sk-or-` |
| Model not found | Thiếu provider prefix | Dùng định dạng `provider/model-name` |
| Model không có prefix fallback về default hoặc thất bại | Hành vi của `resolveModel()` | Luôn bao gồm `/` trong model ID với OpenRouter |
| `HTTP 402` | Không đủ credits | Nạp thêm tiền vào tài khoản OpenRouter |
| Tính năng không được hỗ trợ | Giới hạn của model bên dưới | Kiểm tra khả năng model tại openrouter.ai/models |

## Tiếp theo

- [Gemini](/provider-gemini) — Google Gemini trực tiếp qua endpoint tương thích OpenAI
- [OpenAI](/provider-openai) — tích hợp trực tiếp OpenAI
- [Tổng quan](/providers-overview) — kiến trúc provider và retry logic

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
