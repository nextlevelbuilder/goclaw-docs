> Bản dịch từ [English version](/extended-thinking)

# Extended Thinking

> Để agent "suy nghĩ thành tiếng" trước khi trả lời — kết quả tốt hơn với các tác vụ phức tạp, đổi lấy thêm token và độ trễ.

## Tổng quan

Extended thinking cho phép LLM được hỗ trợ suy luận qua một vấn đề trước khi tạo ra câu trả lời cuối cùng. Model tạo ra các token suy luận nội bộ không phải là một phần của phản hồi hiển thị nhưng cải thiện chất lượng phân tích phức tạp, lập kế hoạch nhiều bước, và ra quyết định.

GoClaw hỗ trợ extended thinking trên bốn họ provider — Anthropic, OpenAI-compatible, DashScope (Alibaba Qwen), và Codex (OpenAI ChatGPT OAuth, Responses API) — thông qua một cài đặt `thinking_level` thống nhất mỗi agent.

---

## Cấu hình

Đặt trường `thinking_level` ở cấp cao nhất của agent, trong dashboard hoặc bằng `PUT /v1/agents/{id}` (đây không phải là key của `config.json`):

| Mức độ | Hành vi |
|-------|----------|
| `off` | Thinking bị tắt (mặc định) |
| `low` | Thinking tối thiểu — nhanh, suy luận nhẹ |
| `medium` | Thinking vừa phải — cân bằng chất lượng và chi phí |
| `high` | Thinking tối đa — suy luận sâu cho tác vụ khó |

Cài đặt này theo từng agent và áp dụng cho tất cả người dùng của agent đó.

---

## Ánh xạ Provider

Mỗi provider dịch `thinking_level` theo cách khác nhau:

```mermaid
flowchart TD
    CONFIG["Agent config:\nthinking_level = medium"] --> CHECK{"Provider supports\nthinking?"}
    CHECK -->|No| SKIP["Send request\nwithout thinking"]
    CHECK -->|Yes| MAP{"Provider type?"}

    MAP -->|Anthropic| ANTH["budget_tokens: 10,000\nHeader: anthropic-beta\nStrip temperature"]
    MAP -->|OpenAI-compat| OAI["reasoning_effort: medium\n(GPT-5, o-series)"]
    MAP -->|DashScope| DASH["enable_thinking: true\nbudget: 16,384\n⚠ No streaming when tools present"]

    ANTH --> SEND["Send to LLM"]
    OAI --> SEND
    DASH --> SEND
```

### Anthropic

| Mức độ | Budget tokens |
|-------|:---:|
| `low` | 4,096 |
| `medium` | 10,000 |
| `high` | 32,000 |

Khi thinking hoạt động, GoClaw:

- Thêm `thinking: { type: "enabled", budget_tokens: N }` vào body request
- Đặt header `anthropic-beta: interleaved-thinking-2025-05-14`
- **Xóa tham số `temperature`** — Anthropic từ chối request thinking kèm temperature
- Tự động điều chỉnh `max_tokens` thành `budget_tokens + 8,192` để phù hợp với overhead thinking

> **Tham số sampling trên Claude 4.6+:** Với Claude Opus/Sonnet 4.6+ và Opus 4.7+, GoClaw loại bỏ `temperature` (và `top_p`/`top_k`) khỏi **mọi** request — độc lập với thinking. Các model này trả về `HTTP 400` nếu có tham số sampling. Điều này rộng hơn việc chỉ xóa khi thinking ở trên. Xem trang [provider Anthropic](/provider-anthropic).

### OpenAI-Compatible (OpenAI, Groq, DeepSeek, v.v.)

Với các model GPT-5 và o-series, GoClaw ánh xạ `thinking_level` trực tiếp sang `reasoning_effort`:

- `low` → `reasoning_effort: "low"`
- `medium` → `reasoning_effort: "medium"`
- `high` → `reasoning_effort: "high"`

Với các model Gemini, `low` và `high` được giữ nguyên còn `medium` được gửi thành `high`. Với các model tương thích OpenAI khác (DeepSeek, Groq, Mistral, xAI, v.v.), GoClaw không gửi `reasoning_effort`, nên `low`, `medium` và `high` hoạt động như nhau. Với `deepseek-reasoner` và các model Kimi, mọi mức khác `off` đều giữ lại phần suy luận của model; với `off`, GoClaw bỏ phần này.

Nội dung suy luận đến trong `reasoning_content` trong quá trình streaming. Với các model GPT-5, o-series, DeepSeek và Kimi, GoClaw gửi lại phần suy luận đã ghi nhận dưới dạng `reasoning_content` trên các assistant message trong những request sau.

> **Kimi Coding (`kimi_coding`):** Kimi tương thích OpenAI nhưng có **thinking phía máy chủ bật mặc định** cho `kimi-k2-turbo-preview`. Do đó, các assistant message chứa tool call khi replay trong history **bắt buộc phải mang** trường `reasoning_content` — GoClaw tự phát ra một chuỗi rỗng khi không có giá trị nào được ghi lại, nếu không upstream trả về `HTTP 400`. Xem trang [Kimi Coding](/provider-kimi).

> **Bailian Coding (`bailian`):** Bailian là một endpoint Coding tương thích OpenAI tách biệt. Catalog cố định của nó bao gồm `qwen3.7-plus` (quảng bá có Deep Thinking và Hiểu hình ảnh), nhưng đường tiêm `enable_thinking`/`thinking_budget` của DashScope mô tả bên dưới **không** áp dụng cho Bailian — nó được xử lý như một provider tương thích OpenAI thuần túy. Xem [Bailian](/provider-bailian).

### DashScope (Alibaba Qwen)

| Mức độ | Budget tokens |
|-------|:---:|
| `low` | 4,096 |
| `medium` | 16,384 |
| `high` | 32,768 |

Thinking được bật qua `enable_thinking: true` cộng với tham số `thinking_budget`.

**Per-model guard**: GoClaw kiểm tra xem model đang dùng có trong danh sách model hỗ trợ thinking không trước khi gửi `enable_thinking`. Nếu model không hỗ trợ (ví dụ Qwen2 cũ hơn), các tham số được bỏ qua và ghi debug log. Điều này có nghĩa `thinking_level` trên DashScope agent an toàn để đặt ngay cả khi sau đó bạn chuyển sang model Qwen không hỗ trợ thinking.

**Giới hạn quan trọng**: DashScope không thể stream phản hồi khi có tool — đây là giới hạn ở cấp provider, không liên quan đến thinking. Bất cứ khi nào agent có tool được định nghĩa, GoClaw tự động fallback sang chế độ non-streaming (một lần gọi `Chat()`) và tổng hợp các stream chunk callback để luồng sự kiện vẫn nhất quán cho client.

---

## Streaming

Khi thinking hoạt động, nội dung suy luận được stream cùng với nội dung câu trả lời thông thường. Client nhận cả hai riêng biệt:

```mermaid
flowchart TD
    LLM["LLM generates response"] --> THINK["Thinking tokens\n(internal reasoning)"]
    THINK --> CONTENT["Content tokens\n(final response)"]

    THINK -->|Stream| CT["StreamChunk\nThinking: 'reasoning text...'"]
    CONTENT -->|Stream| CC["StreamChunk\nContent: 'response text...'"]

    CT --> CLIENT["Client receives\nthinking + content separately"]
    CC --> CLIENT
```

| Provider | Sự kiện thinking | Sự kiện content |
|----------|---------------|---------------|
| Anthropic | `thinking_delta` trong content blocks | `text_delta` trong content blocks |
| OpenAI-compat | `reasoning_content` trong delta | `content` trong delta |
| DashScope | Không stream với tools (fallback sang non-streaming) | Như vậy |
| Codex | `OutputTokensDetails.ReasoningTokens` được theo dõi | Content tiêu chuẩn |

Với Anthropic, token thinking được ước tính là `character_count / 4`. Provider tương thích OpenAI và Codex dùng số token suy luận mà API trả về.

> **Phân phối qua channel tách biệt với streaming của provider.** Việc một provider có stream reasoning hay không là một quyết định; việc một channel chat (ví dụ Telegram) có hiển thị reasoning đó cho người dùng cuối hay không là quyết định khác. Telegram cung cấp cài đặt `reasoning_delivery` cho việc này — xem tài liệu channel để biết các chế độ.

---

## Xử lý vòng lặp Tool

Khi agent dùng tool, thinking phải tồn tại qua nhiều turn. GoClaw xử lý điều này tự động — nhưng cơ chế khác nhau theo provider.

```mermaid
flowchart TD
    T1["Turn 1: LLM thinks + calls tool"] --> PRESERVE["Preserve thinking blocks\nin raw assistant content"]
    PRESERVE --> TOOL["Tool executes,\nresult appended to history"]
    TOOL --> T2["Turn 2: LLM receives history\nincluding preserved thinking blocks"]
    T2 --> CONTINUE["LLM continues reasoning\nwith full context"]
```

**Anthropic**: Thinking block bao gồm trường `signature` mật mã phải được echo lại chính xác trong các turn tiếp theo. GoClaw tích lũy raw content block trong quá trình streaming (bao gồm cả block loại `thinking`) và gửi lại chúng ở turn tiếp theo. Xóa hoặc sửa đổi các block này khiến API từ chối request hoặc tạo ra phản hồi kém chất lượng.

**OpenAI-compatible**: Với các model GPT-5, o-series, DeepSeek và Kimi, GoClaw echo lại phần suy luận đã ghi nhận dưới dạng `reasoning_content` trên các assistant message trong history. Các model khác không có passback, vì nhiều host từ chối trường thừa này.

---

## Giới hạn

| Provider | Giới hạn |
|----------|-----------|
| DashScope | Không thể stream khi có tool (giới hạn provider, không phải thinking) — fallback sang non-streaming |
| Anthropic | `temperature` bị xóa khi thinking được bật |
| Tất cả | Token thinking được tính vào budget context window |
| Tất cả | Thinking tăng độ trễ và chi phí tỉ lệ với mức budget |

---

## Ví dụ

**Bật thinking ở mức medium cho agent Anthropic:**

```json
{
  "agent_key": "analyst",
  "provider": "anthropic",
  "model": "claude-opus-4-5",
  "thinking_level": "medium"
}
```

Ở mức `medium`, Anthropic nhận `budget_tokens: 10,000`. Câu trả lời hiển thị của agent không thay đổi — thinking diễn ra nội bộ.

**Thinking cao cho agent nghiên cứu phức tạp:**

```json
{
  "agent_key": "researcher",
  "provider": "anthropic",
  "model": "claude-opus-4-5",
  "thinking_level": "high"
}
```

Cài đặt này đặt `budget_tokens: 32,000`. Dùng cho các tác vụ yêu cầu phân tích nhiều bước sâu. Expect độ trễ và chi phí token cao hơn.

**Agent OpenAI o-series với reasoning thấp:**

```json
{
  "agent_key": "quick-reviewer",
  "provider": "openai",
  "model": "o4-mini",
  "thinking_level": "low"
}
```

Ánh xạ sang `reasoning_effort: "low"` trên OpenAI API.

---

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân | Giải pháp |
|-------|-------|-----|
| `temperature` bị xóa bất ngờ | Anthropic thinking được bật | Hành vi bình thường — Anthropic yêu cầu không có temperature khi thinking |
| Agent DashScope chậm với tools | Streaming luôn bị tắt khi có tools | Bình thường — giới hạn provider DashScope; giảm số tool nếu cần giảm độ trễ |
| Sử dụng context cao | Token thinking lấp đầy cửa sổ | Dùng mức `low` hoặc `medium`; theo dõi % context trong log |
| Không thấy đầu ra thinking | Thinking là nội bộ theo mặc định | Reasoning chunk được stream riêng; kiểm tra sự kiện WebSocket phía client |
| Thinking không có tác dụng | Provider hoặc model không hỗ trợ thinking | Kiểm tra loại provider — chỉ Anthropic, OpenAI-compat, DashScope và Codex được hỗ trợ, và OpenAI-compat chỉ gửi mức effort cho các model GPT-5, o-series và Gemini |

---

## Tiếp theo

- [Agents Overview](/agents-explained) — tài liệu tham khảo cấu hình mỗi agent
- [Hooks & Quality Gates](/hooks-quality-gates) — validate đầu ra agent sau khi suy luận

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
