> Bản dịch từ [English version](/creating-agents)

# Tạo Agent

> Thiết lập agent AI mới qua CLI, dashboard, hoặc managed API.

## Tổng quan

Bạn có thể tạo agent theo ba cách: dùng wizard tương tác trên CLI, qua web dashboard, hoặc gọi HTTP trực tiếp. Mỗi agent cần một key duy nhất. Thông thường bạn cũng đặt tên hiển thị, LLM provider, và model. Các trường tuỳ chọn bao gồm context window, số lần tool iteration tối đa, vị trí workspace, và cấu hình tool.

## Vòng đời trạng thái Agent

Khi predefined agent có mô tả được tạo ra, nó sẽ qua các trạng thái sau:

| Trạng thái | Mô tả |
|--------|-------------|
| `summoning` | LLM đang tạo file personality (SOUL.md, IDENTITY.md, CAPABILITIES.md, và tuỳ chọn USER_PREDEFINED.md) |
| `active` | Agent sẵn sàng sử dụng |
| `summon_failed` | Tạo LLM thất bại; dùng template file làm fallback |

Agent không có mô tả được tạo với trạng thái `active` ngay lập tức — không có bước summoning.

> **Loại agent:** Agent mới luôn được tạo là `predefined`. Open agent đã deprecated: các lệnh tạo qua HTTP và WebSocket chuyển `"open"` (hoặc loại để trống) thành `predefined`, và CLI tạo agent qua HTTP. Các open agent đã có vẫn hoạt động, và việc import agent giữ nguyên loại của nó.

## CLI: Wizard tương tác

Cách đơn giản nhất để bắt đầu:

```bash
./goclaw agent add
```

Lệnh này mở một wizard từng bước. Bạn sẽ được hỏi:

1. **Agent key** — slug chữ thường (chữ cái, số, dấu gạch ngang). Ví dụ: `coder`
2. **Tên hiển thị** — hiển thị trên dashboard. Có thể là "Code Assistant" cho cùng agent `coder`
3. **Loại agent** — "Open" hoặc "Predefined". Cả hai đều tạo predefined agent (xem lưu ý ở trên)
4. **Provider** — chọn từ các provider đã cấu hình trên gateway. Nếu danh sách trống, hãy thêm provider trước bằng `./goclaw providers add`
5. **Model** — chọn từ danh sách model của provider, hoặc tự nhập nếu provider không liệt kê model

Wizard cần gateway đang chạy, vì nó tạo agent qua HTTP API của gateway. Agent sẵn sàng ngay lập tức — không cần khởi động lại:

```bash
./goclaw agent list          # xem danh sách agent
```

## Dashboard: Giao diện web

Từ trang agents trên web dashboard:

1. Click **"Create Agent"** hoặc **"+"**
2. Điền vào form:
   - **Agent key** — slug chữ thường (chỉ chữ cái, số, dấu gạch ngang)
   - **Display name** — tên dễ đọc
   - **Description** — agent nên như thế nào (dùng cho summoning)
   - **Provider** — LLM provider
   - **Model** — model cụ thể
   - **Các trường khác** — context window, max iterations, v.v.
3. Click **Save**

Nếu bạn tạo **predefined agent có mô tả**, hệ thống sẽ tự động bắt đầu quá trình "summoning" dựa trên LLM — tạo ra SOUL.md, IDENTITY.md, CAPABILITIES.md, và tuỳ chọn USER_PREDEFINED.md từ mô tả của bạn.

## HTTP API

Bạn cũng có thể tạo agent qua HTTP API:

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: user123" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "research",
    "display_name": "Research Assistant",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "context_window": 200000,
    "max_tool_iterations": 30,
    "workspace": "~/.goclaw/research-workspace",
    "model_fallback": {
      "enabled": true,
      "candidates": [
        { "provider": "openai", "model": "gpt-4o-mini" }
      ]
    }
  }'
```

**Trường bắt buộc:**
- `agent_key` — định danh duy nhất (dạng slug)

Header `X-GoClaw-User-Id` cũng bắt buộc; nó xác định chủ sở hữu của agent.

**Trường tuỳ chọn:**
- `display_name` — tên dễ đọc
- `provider` — tên LLM provider (khuyến nghị; xem lưu ý bên dưới)
- `model` — định danh model (khuyến nghị)
- `agent_description` — mô tả agent; kích hoạt summoning
- `agent_type` — `"predefined"` (mặc định). `"open"` được chấp nhận nhưng chuyển thành `"predefined"`
- `context_window` — số token context tối đa (mặc định: 200,000)
- `max_tool_iterations` — số lần gọi tool tối đa mỗi lần chạy (mặc định: 30)
- `workspace` — đường dẫn thư mục chứa file agent (mặc định: `{default workspace}/{agent_key}`, ví dụ `~/.goclaw/workspace/research`)
- `other_config` — JSON object với các trường tuỳ chỉnh (ví dụ: `{"prompt_mode": "task"}`)

**Response:** Trả về object agent đã tạo với ID duy nhất và trạng thái.

## Tham chiếu trường bắt buộc

| Trường | Kiểu | Mô tả | Ví dụ |
|-------|------|-------------|---------|
| `agent_key` | string | Slug duy nhất (chữ thường, chữ và số, dấu gạch ngang) | `code-bot`, `faq-helper` |

## Tham chiếu trường tuỳ chọn

| Trường | Kiểu | Mặc định | Mô tả |
|-------|------|---------|-------------|
| `display_name` | string | — | Tên hiển thị trên giao diện, ví dụ `Code Assistant` |
| `provider` | string | — | LLM provider, ví dụ `anthropic`, `openrouter` |
| `model` | string | — | Định danh model, ví dụ `claude-sonnet-4-6` |
| `agent_description` | string | — | Mô tả dùng cho summoning |
| `agent_type` | string | `predefined` | Agent mới luôn là `predefined` (context dùng chung, `USER.md` theo từng user) |
| `context_window` | integer | 200,000 | Số token tối đa trong context |
| `max_tool_iterations` | integer | 30 | Số lần gọi tool tối đa mỗi request |
| `workspace` | string | `{default workspace}/{agent_key}` | Thư mục làm việc cho file của agent. Agent tạo qua WebSocket (`agents.create`) dùng `{default workspace}/agents/{id}` |
| `other_config` | JSON | `{}` | Trường tuỳ chỉnh (ví dụ: `prompt_mode`) |
| `model_fallback` | JSON | `{}` | Danh sách provider/model fallback theo thứ tự ưu tiên. Xem [Model Fallback](../advanced/model-steering.md#model-fallback). |

### `model_fallback` — Fallback Provider khi Lỗi

Trường `model_fallback` cho phép agent tự động thử lại các LLM call thất bại với danh sách provider và model dự phòng theo thứ tự ưu tiên. Chỉ kích hoạt khi `enabled` là `true` và có ít nhất một candidate được cung cấp.

```json
{
  "model_fallback": {
    "enabled": true,
    "strategy": "priority_order",
    "candidates": [
      { "provider": "openai", "model": "gpt-4o-mini" },
      { "provider": "openrouter", "model": "google/gemini-flash-1.5" }
    ],
    "max_attempts": 0,
    "cooldown_enabled": true
  }
}
```

| Trường con | Kiểu | Mặc định | Mô tả |
|-----------|------|---------|-------|
| `enabled` | boolean | `false` | Kích hoạt fallback. `false` hoặc vắng mặt → tính năng tắt. |
| `strategy` | string | `"priority_order"` | Chỉ hỗ trợ `"priority_order"`. |
| `candidates` | array | `[]` | Các cặp `{provider, model}` theo thứ tự ưu tiên để thử khi primary thất bại. |
| `max_attempts` | integer | `0` | Tổng số lần thử tối đa (primary + fallback). `0` = không giới hạn. |
| `cooldown_enabled` | boolean | `true` | Bỏ qua provider đã thất bại gần đây trong thời gian cooldown. |

Fallback được kích hoạt bởi lỗi có thể retry (rate-limit, overloaded, timeout) và lỗi vĩnh viễn (billing, model không tìm thấy). Lỗi context overflow **không** được retry. Xem [Model Fallback](../advanced/model-steering.md#model-fallback) để biết bảng kích hoạt đầy đủ và thời gian cooldown.

### `other_config` — Chia sẻ Workspace

Trường `other_config` cũng chấp nhận các cài đặt workspace sharing để kiểm soát việc cô lập dữ liệu giữa các user:

| Trường | Kiểu | Mặc định | Mô tả |
|-------|------|---------|-------|
| `share_memory` | boolean | `false` | Chia sẻ memory store cho tất cả user của agent này |
| `share_knowledge_graph` | boolean | `false` | Chia sẻ knowledge graph cho tất cả user của agent này |
| `share_sessions` | boolean | `false` | Cho phép cron job của agent có phạm vi group đọc session từ các group khác. Tắt theo mặc định để ngăn rò rỉ dữ liệu session giữa các group khi thực thi cron job |

> **Trường frontmatter:** Sau summoning, GoClaw lưu một tóm tắt chuyên môn ngắn (do LLM viết trong quá trình summoning) vào trường `frontmatter` của agent. Trường này dùng cho agent discovery và delegation — bạn không cần đặt trực tiếp.

## Ví dụ

### CLI: Thêm Research Agent

```bash
$ ./goclaw agent add

── Add New Agent ──

Agent key (slug): researcher
Display name: Research Assistant
Agent type: Predefined (shared context)
Provider: anthropic (anthropic_native)
Model: claude-sonnet-4-6

Agent "researcher" created successfully.
  Type:     predefined
  Model:    claude-sonnet-4-6
```

### API: Tạo Predefined FAQ Bot với Summoning

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer token123" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "faq-bot",
    "display_name": "FAQ Assistant",
    "agent_type": "predefined",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "agent_description": "A friendly FAQ bot that answers common questions about our product. Organized, helpful, patient. Answers in the user'\''s language."
  }'
```

Hệ thống sẽ kích hoạt summoning bằng LLM ở nền để tạo ra các file personality. Theo dõi trạng thái agent để biết khi nào nó chuyển từ `summoning` sang `active`. Nếu summoning thất bại, trạng thái sẽ là `summon_failed` và template file được dùng làm fallback.

> **Lưu ý:** Các trường `provider` và `model` đặt LLM mà agent này dùng, cho cả chat lẫn summoning. Global default trong `GOCLAW_CONFIG` không ghi đè chúng. Nếu provider được chỉ định không tồn tại trên gateway, GoClaw sẽ fallback sang một provider khác đang có.
>
> **Summoner service:** Summoning của predefined agent yêu cầu summoner service phải đang chạy. Nếu không, agent được tạo với trạng thái `active` dùng template file trực tiếp (không có LLM generation).

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|---------|----------|
| "Agent key must be a valid slug" | Chỉ dùng chữ thường, số, và dấu gạch ngang. Không có khoảng trắng hay ký tự đặc biệt. |
| "An agent with key already exists" | Chọn key khác. Dùng `./goclaw agent list` để xem các agent hiện có. |
| "Agent created but not showing up" | Làm mới danh sách bằng `./goclaw agent list`. Agent mới dùng được ngay mà không cần khởi động lại; hãy kiểm tra lệnh tạo đã thành công và bạn đang dùng đúng gateway đó. |
| Summoning mất quá lâu hoặc thất bại | Kiểm tra kết nối tới LLM provider và sự khả dụng của model. Summoning thất bại sẽ dùng template file làm fallback. |
| Provider hoặc model không được nhận dạng | Đảm bảo provider đã được cấu hình trên gateway (`./goclaw providers list`). Kiểm tra tài liệu provider để biết tên model đúng. |

## Template Bootstrap

Khi tạo agent, GoClaw seed các file context từ template tích hợp sẵn. Tập file được seed phụ thuộc vào loại agent:

**Open agents (lần chat đầu tiên của user):**

| File | Template | Mục đích |
|------|----------|---------|
| `SOUL.md` | Template `SOUL.md` | Personality, tone, giới hạn |
| `IDENTITY.md` | Template `IDENTITY.md` | Tên, creature, emoji |
| `USER.md` | Template `USER.md` | Context user (tên, ngôn ngữ, múi giờ) |
| `BOOTSTRAP.md` | Template `BOOTSTRAP.md` | Script hội thoại lần đầu |
| `AGENTS.md` | Template `AGENTS.md` | Quy tắc vận hành (phong cách, memory, group chat) |
| `AGENTS_CORE.md` | Template `AGENTS_CORE.md` | Quy tắc vận hành cốt lõi |
| `AGENTS_TASK.md` | Template `AGENTS_TASK.md` | Quy tắc tác vụ/tự động hóa |
| `CAPABILITIES.md` | Template `CAPABILITIES.md` | Placeholder chuyên môn domain |

**Predefined agents (khi tạo):**

Các file tương tự được seed vào `agent_context_files` (cấp agent, dùng chung cho mọi user), trừ `USER.md` và `BOOTSTRAP.md` là file theo từng user, cộng thêm `USER_PREDEFINED.md` (quy tắc xử lý user cơ bản). User nhận `USER.md` + `BOOTSTRAP_PREDEFINED.md` ở lần chat đầu tiên.

**Template mới trong v3:**
- **`AGENTS_CORE.md`** — quy tắc vận hành cốt lõi (khớp ngôn ngữ, xử lý system message)
- **`AGENTS_TASK.md`** — bổ sung quy tắc tác vụ/tự động hóa (memory, lập lịch)
- **`CAPABILITIES.md`** — tách biệt chuyên môn domain khỏi persona (SOUL.md là *bạn là ai*; CAPABILITIES.md là *bạn biết gì*)

---

## Tiếp theo

- [Open vs. Predefined](/open-vs-predefined) — hiểu sự khác biệt về context isolation
- [Context Files](./context-files.md) — tìm hiểu về SOUL.md, IDENTITY.md, và các file hệ thống khác
- [Summoning & Bootstrap](/summoning-bootstrap) — cách LLM tạo ra file personality khi lần đầu sử dụng

<!-- goclaw-source: 392f0fda | cập nhật: 2026-05-21 -->
