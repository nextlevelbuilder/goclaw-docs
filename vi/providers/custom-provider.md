> Bản dịch từ [English version](/provider-custom)

# Custom Provider

Kết nối GoClaw với bất kỳ API nào tương thích OpenAI — model local, inference server tự host, hoặc proxy bên thứ ba.

## Tổng quan

`OpenAIProvider` của GoClaw hoạt động với bất kỳ server nào nói đúng định dạng OpenAI chat completions. Bạn cấu hình tên, API base URL, API key (tùy chọn với server local), và model mặc định. Điều này bao gồm các cài đặt local như Ollama và vLLM, dịch vụ proxy như LiteLLM, và bất kỳ vendor nào quảng cáo tương thích OpenAI.

GoClaw cũng tự động làm sạch tool schema cho các provider không chấp nhận một số JSON Schema field — tool của bạn hoạt động ngay cả khi model downstream khắt khe hơn OpenAI.

## Cài đặt

Custom provider được đăng ký qua HTTP API hoặc cấu hình ở cấp database — không có config key tĩnh cho tên tùy ý. Qua HTTP API hoặc dashboard, dùng `provider_type: "openai_compat"`. API từ chối `api_base` trỏ tới `localhost` hoặc địa chỉ private trừ khi GoClaw chạy với `GOCLAW_ALLOW_PRIVATE_PROVIDER_URLS=true`; chỉ loại `ollama` chấp nhận `localhost` mà không cần biến này.

Từ `config.json`, bạn có thể dùng slot `openai` có sẵn với `api_base` tùy chỉnh để trỏ đến server khác, kể cả server local:

```json
{
  "providers": {
    "openai": {
      "api_key": "not-required",
      "api_base": "http://localhost:11434/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "llama3.2"
    }
  }
}
```

Cách này hoạt động vì GoClaw chỉ quan tâm đến API base và key — tên provider chủ yếu là nhãn để định tuyến. Nó cũng có thể ảnh hưởng đến [schema cleaning](#schema-cleaning).

## Local Ollama

Chạy model local với [Ollama](https://ollama.com):

```bash
ollama serve          # khởi động tại http://localhost:11434
ollama pull llama3.2  # tải model về
```

```json
{
  "providers": {
    "openai": {
      "api_key": "ollama",
      "api_base": "http://localhost:11434/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "llama3.2"
    }
  }
}
```

Ollama bỏ qua giá trị API key — truyền bất kỳ string không rỗng nào.

## vLLM

Tự host bất kỳ model HuggingFace nào với [vLLM](https://docs.vllm.ai):

```bash
vllm serve meta-llama/Llama-3.2-3B-Instruct --port 8000
```

```json
{
  "providers": {
    "openai": {
      "api_key": "vllm",
      "api_base": "http://localhost:8000/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "meta-llama/Llama-3.2-3B-Instruct"
    }
  }
}
```

## LiteLLM Proxy

[LiteLLM](https://docs.litellm.ai/docs/proxy/quick_start) proxy 100+ provider qua một endpoint tương thích OpenAI duy nhất:

```bash
litellm --model ollama/llama3.2 --port 4000
```

```json
{
  "providers": {
    "openai": {
      "api_key": "sk-your-litellm-key",
      "api_base": "http://localhost:4000/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "ollama/llama3.2"
    }
  }
}
```

## Schema Cleaning

GoClaw tự động chuẩn hóa JSON Schema trong tool definitions cho mọi provider, dựa trên loại của provider hoặc, khi GoClaw không có sẵn loại, dựa trên tên. Tên được dùng cho các provider trong `config.json`, và cho hầu hết provider từ dashboard đến lần restart gateway tiếp theo. Con trỏ `$ref` luôn được resolve inline. Xử lý trong `CleanToolSchemas`:

| Provider | Field bị loại bỏ | Thay đổi khác |
|---|---|---|
| `gemini` / `gemini-*` | `$ref`, `$defs`, `definitions`, `$schema`, `$id`, `additionalProperties`, `patternProperties`, `examples`, `default`, `pattern`, `format`, và mọi giới hạn về độ dài, item, property và số | `anyOf`/`oneOf` được làm phẳng, `const` chuyển thành `enum` |
| `anthropic` | `$ref`, `$defs`, `definitions` | Không có |
| `xai` / `xai-*` | `minLength`, `maxLength`, `minItems`, `maxItems`, `minContains`, `maxContains` | `anyOf`/`oneOf` được làm phẳng, thêm `type: "object"` nếu thiếu |
| `openai`, Codex | `$ref`, `$defs`, `definitions` | `anyOf`/`oneOf` được làm phẳng, thêm `type: "object"` nếu thiếu, strict mode cho hầu hết tool |
| Các provider khác | `$ref`, `$defs`, `definitions` | `anyOf`/`oneOf` được làm phẳng, thêm `type: "object"` nếu thiếu |

Server được cấu hình qua slot `openai` sẽ dùng strict mode. Nếu model local của bạn từ chối strict schema, hãy đăng ký nó như một provider `openai_compat` với tên riêng. Đừng đặt tên `gemini` cho một provider không phải Gemini để loại bỏ thêm field: tên đó cũng bật cách xử lý message riêng của Gemini, vốn gộp các tool call và kết quả trước đó thành plain text.

## Khác biệt về Tool Format

Không phải tất cả server tương thích OpenAI đều triển khai tool giống nhau. Các vấn đề thường gặp:

- **Ollama**: Hỗ trợ tool phụ thuộc vào model. Dùng model được tag với hỗ trợ `tools` (ví dụ: `llama3.2`, `qwen2.5`).
- **vLLM**: Hỗ trợ tool phụ thuộc vào model. Truyền flag `--enable-auto-tool-choice` và `--tool-call-parser` khi khởi động vLLM.
- **LiteLLM**: Xử lý chuyển đổi định dạng tool theo từng provider một cách trong suốt.

Nếu tool call thất bại, thử tắt tool cho provider đó và fallback sang plain text với structured output prompt.

## Ví dụ

**LM Studio (giao diện GUI local để chạy model):**

```json
{
  "providers": {
    "openai": {
      "api_key": "lm-studio",
      "api_base": "http://localhost:1234/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "lmstudio-community/Meta-Llama-3.1-8B-Instruct-GGUF"
    }
  }
}
```

**Jan (một local model runner khác):**

```json
{
  "providers": {
    "openai": {
      "api_key": "jan",
      "api_base": "http://localhost:1337/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openai",
      "model": "llama3.2-3b-instruct"
    }
  }
}
```

## Lỗi thường gặp

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| `connection refused` | Server local chưa chạy | Khởi động Ollama/vLLM/LiteLLM trước GoClaw |
| `model not found` | Sai tên model cho server | Kiểm tra danh sách model của server (`GET /v1/models`) |
| Tool call gây lỗi | Server không hỗ trợ tool | Tắt tool trong agent config hoặc chuyển sang model hỗ trợ tool |
| Lỗi schema validation | Server từ chối `additionalProperties` hoặc `$ref` | `$ref` đã được resolve sẵn cho bạn. Strict mode ở slot `openai` thêm `additionalProperties: false`; hãy đăng ký server như một provider `openai_compat` với tên riêng, hoặc sanitize tool schema ở upstream |
| Streaming không hoạt động | Server không triển khai SSE đúng cách | Thử tắt streaming; một số server local có lỗi SSE |

## Tiếp theo

- [Tổng quan](/providers-overview) — so sánh tất cả provider
- [DashScope](/provider-dashscope) — các model Qwen của Alibaba
- [Perplexity](/provider-perplexity) — sinh text tăng cường tìm kiếm

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
