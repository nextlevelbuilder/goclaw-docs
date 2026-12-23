> Bản dịch từ [English version](/hooks-quality-gates)

# Agent Hooks

> Chặn, quan sát hoặc inject hành vi tại các điểm xác định trong vòng lặp agent — chặn tool call không an toàn, tự động audit sau khi ghi, inject context session, hoặc thông báo khi dừng.

## Tổng quan

Hệ thống hook của GoClaw gắn lifecycle handler vào agent session. Mỗi hook nhắm đến một **event** cụ thể, chạy một **handler** (lệnh shell, HTTP webhook, LLM evaluator, hoặc script chạy trong sandbox), và trả về quyết định **allow/block** cho blocking event.

Hook được lưu trong bảng `hooks` và quản lý qua WS method `hooks.*` hoặc panel **Hooks** trong Web UI.

---

## Khái niệm

### Events

Bảy lifecycle event kích hoạt trong agent session:

| Event | Blocking | Khi nào kích hoạt |
|---|---|---|
| `session_start` | không | Khi bắt đầu mỗi lần chạy agent, tức là với mỗi tin nhắn đến |
| `user_prompt_submit` | **có** | Trước khi message người dùng vào pipeline |
| `pre_tool_use` | **có** | Trước khi tool call thực thi |
| `post_tool_use` | không | Sau khi tool call hoàn thành |
| `stop` | không | Agent session kết thúc bình thường |
| `subagent_start` | **có** | Sub-agent được tạo ra |
| `subagent_stop` | không | Sub-agent hoàn thành |

**Blocking** event chờ toàn bộ hook chain trả về quyết định allow/block trước khi pipeline tiếp tục. Non-blocking event kích hoạt bất đồng bộ chỉ để quan sát.

### Loại Handler

| Handler | Phiên bản | Ghi chú |
|---|---|---|
| `command` | Chỉ Lite | Lệnh shell cục bộ; exit 2 → block, exit 0 → allow |
| `http` | Lite + Standard | POST đến endpoint; body JSON → quyết định. Bảo vệ SSRF |
| `prompt` | Lite + Standard | Đánh giá bằng LLM với structured tool-call output. Giới hạn budget, yêu cầu `matcher` hoặc `if_expr` |
| `script` | Lite + Standard | JavaScript ES5.1 trong sandbox, chạy ngay bên trong gateway |

### Phạm vi (Scope)

- **global** — áp dụng cho tất cả tenant. Cần master scope để tạo.
- **tenant** — áp dụng cho một tenant (bất kỳ agent nào).
- **agent** — áp dụng cho một agent cụ thể trong tenant.

Hook `tenant` và `agent` bị từ chối trong master tenant, là tenant mà bản cài đặt single-tenant sử dụng. Ở đó hãy dùng `global`.

Hook được giải quyết theo thứ tự ưu tiên (cao nhất trước). Một quyết định `block` sẽ ngắt chuỗi ngay lập tức.

---

## Luồng Thực thi

```mermaid
flowchart TD
    EVENT["Lifecycle event kích hoạt\nVD: pre_tool_use"] --> RESOLVE["Dispatcher giải quyết hook\ntheo scope + event + priority"]
    RESOLVE --> MATCH{"Kiểm tra\nMatcher / if_expr"}
    MATCH -->|không khớp| SKIP["Bỏ qua hook"]
    MATCH -->|khớp| HANDLER["Chạy handler\n(command / http / prompt / script)"]
    HANDLER -->|allow| NEXT["Tiếp tục chain"]
    HANDLER -->|block| BLOCKED["Chặn thao tác\nFail-closed"]
    HANDLER -->|timeout| TIMEOUT_DECISION{"Chính sách\nOnTimeout"}
    TIMEOUT_DECISION -->|block| BLOCKED
    TIMEOUT_DECISION -->|allow| NEXT
    NEXT --> AUDIT["Ghi row hook_executions"]
```

---

## Tham chiếu Handler

### command

```json
{
  "handler_type": "command",
  "event": "pre_tool_use",
  "scope": "tenant",
  "config": {
    "command": "bash /path/to/script.sh",
    "allowed_env_vars": ["MY_VAR"]
  }
}
```

- **Stdin**: event payload dạng JSON.
- **Exit 0**: allow (tùy chọn `{"continue": false}` → block).
- **Exit 2**: block.
- **Non-zero khác**: error → fail-closed cho blocking event.
- **Env allowlist**: chỉ key trong `allowed_env_vars` được truyền; ngăn rò rỉ secret.

### http

```json
{
  "handler_type": "http",
  "event": "user_prompt_submit",
  "scope": "tenant",
  "config": {
    "url": "https://example.com/webhook",
    "headers": { "Authorization": "<AES-encrypted>" }
  }
}
```

- Method: POST, body = event JSON.
- Giá trị Authorization header lưu mã hóa AES-256-GCM; giải mã khi dispatch.
- Giới hạn response 1 MiB. Mọi lỗi (lỗi mạng, 4xx hoặc 5xx) được retry một lần sau 1 s; nếu lần retry cũng thất bại, blocking event sẽ fail-closed.
- Response body mong đợi:
  ```json
  { "decision": "allow", "continue": true }
  ```
- `decision: "block"` sẽ chặn. Khi không có `decision`, `continue: false` sẽ chặn. Các field khác bị bỏ qua, nên HTTP hook không thể thay đổi input.
- Non-JSON 2xx → allow.

### prompt

```json
{
  "handler_type": "prompt",
  "event": "pre_tool_use",
  "scope": "tenant",
  "matcher": "^(exec|shell|write_file)$",
  "config": {
    "prompt_template": "Đánh giá mức độ an toàn của tool call này.",
    "model": "haiku",
    "max_invocations_per_turn": 5
  }
}
```

- `prompt_template` — hướng dẫn cấp hệ thống mà evaluator nhận được.
- `matcher` hoặc `if_expr` — bắt buộc; ngăn kích hoạt LLM trên mọi event.
- Evaluator PHẢI gọi tool `decide(decision, reason, injection_detected, updated_input)`. Phản hồi text thuần → fail-closed. `updated_input` không được áp dụng: prompt hook không thể thay đổi input.
- Chỉ `tool_input` đến evaluator (sandboxing chống injection); message thô của người dùng không bao giờ được đưa vào.

### script

```json
{
  "handler_type": "script",
  "event": "pre_tool_use",
  "scope": "tenant",
  "matcher": "^exec$",
  "config": {
    "source": "function handle(event) { if (/rm -rf/.test(event.toolInput.command || '')) { return { decision: 'block', reason: 'destructive command' }; } return { decision: 'allow' }; }"
  }
}
```

- `source` phải định nghĩa hàm `handle(event)` trả về một object có `decision`.
- Viết bằng JavaScript ES5.1; cú pháp mới hơn có thể không chạy. Không có module, timer, truy cập mạng hay truy cập file.
- Chỉ script hook tích hợp sẵn mới có thể thay đổi input. `updatedInput` do script của bạn trả về sẽ bị loại bỏ.

GoClaw có sẵn một script hook tích hợp là `pii-redactor`, dùng để che địa chỉ email và số điện thoại trong tin nhắn người dùng và các input tool phổ biến. Nó mặc định tắt; bật từ panel **Hooks**.

---

## Matchers

| Trường | Mô tả |
|---|---|
| `matcher` | Regex POSIX áp dụng cho `tool_name`. Ví dụ: `^(exec|shell|write_file)$` |
| `if_expr` | Biểu thức [cel-go](https://github.com/google/cel-go) trên `{tool_name, tool_input, depth}`. Ví dụ: `tool_name == "exec" && size(tool_input.command) > 80` |

Cả hai đều tùy chọn cho `command`/`http`/`script`. Ít nhất một là bắt buộc cho `prompt`.

---

## Tham chiếu Trường Config

| Trường | Kiểu | Bắt buộc | Mô tả |
|---|---|---|---|
| `event` | string | có | Tên lifecycle event |
| `handler_type` | string | có | `command`, `http`, `prompt`, hoặc `script` |
| `scope` | string | có | `global`, `tenant`, hoặc `agent` |
| `name` | string | không | Nhãn dễ đọc |
| `matcher` | string | không | Regex lọc tool name |
| `if_expr` | string | không | Biểu thức CEL lọc |
| `timeout_ms` | int | không | Timeout mỗi hook (mặc định 5000, tối đa 10000) |
| `on_timeout` | string | không | `block` (mặc định) hoặc `allow` |
| `priority` | int | không | Cao hơn chạy trước (mặc định 0) |
| `enabled` | bool | không | Mặc định false. Đặt `true` khi gọi `hooks.create`, nếu không hook được tạo ở trạng thái tắt |
| `config` | object | có | Sub-config cho từng handler |
| `agent_ids` | array | không | Giới hạn theo UUID agent cụ thể (scope=agent) |

---

## Mô hình Bảo mật

- **Kiểm soát phiên bản**: handler `command` bị chặn trên Standard ở cả thời điểm cấu hình và dispatch (defense in depth).
- **Tenant isolation**: tất cả đọc/ghi scope theo `tenant_id` trừ khi caller ở master scope. Hook global dùng sentinel tenant id.
- **Bảo vệ SSRF**: HTTP handler xác thực URL trước request, ghim resolved IP, chặn loopback/link-local/private range.
- **PII redaction**: audit row che email và API token trong error text rồi cắt ngắn còn 256 ký tự.
- **Fail-closed**: bất kỳ lỗi nào trong blocking event đều cho kết quả `block`. Timeout tôn trọng `on_timeout` (mặc định `block` cho blocking event).
- **Circuit breaker**: 5 block/timeout trong cửa sổ trượt 1 phút (không cần liên tiếp) sẽ tự động disable hook (`enabled=false`).
- **Phát hiện vòng lặp**: sub-agent hook chain giới hạn ở độ sâu 3.

---

## Tóm tắt Safeguard

| Safeguard | Mặc định | Ghi đè mỗi hook |
|---|---|---|
| Timeout mỗi hook | 5 s | có (`timeout_ms`, tối đa 10 s) |
| Chain budget | 10 s | không |
| Ngưỡng circuit | 5 block/timeout trong 1 phút | không |
| Giới hạn prompt mỗi turn | 5 lần gọi | có (`max_invocations_per_turn`) |
| TTL cache quyết định prompt | 60 s | không |
| Token budget tháng mỗi tenant | 1.000.000 token | seeded trong `tenant_hook_budget` |

---

## Quản lý Hook qua WebSocket

Toàn bộ CRUD có sẵn qua WS method `hooks.*` (xem [WebSocket Protocol](/websocket-protocol#hooks)).

**Tạo hook:**
```json
{
  "type": "req", "id": "1", "method": "hooks.create",
  "params": {
    "event": "pre_tool_use",
    "handler_type": "http",
    "scope": "tenant",
    "name": "Safety webhook",
    "matcher": "^exec$",
    "enabled": true,
    "config": { "url": "https://safety.example.com/check" }
  }
}
```

Response:
```json
{ "type": "res", "id": "1", "ok": true, "payload": { "hookId": "uuid..." } }
```

**Bật/tắt hook:**
```json
{ "type": "req", "id": "2", "method": "hooks.toggle",
  "params": { "hookId": "uuid...", "enabled": false } }
```

**Dry-run test (không ghi audit row):**
```json
{
  "type": "req", "id": "3", "method": "hooks.test",
  "params": {
    "config": { "event": "pre_tool_use", "handler_type": "command",
                "scope": "tenant", "config": { "command": "cat" } },
    "sampleEvent": { "toolName": "exec", "toolInput": { "command": "ls" } }
  }
}
```

---

## Hướng dẫn Web UI

Vào **Hooks** trong sidebar.

1. **Create** — chọn event, handler type (`command` bị ẩn trên Standard), scope, matcher, sau đó điền sub-form theo handler.
2. **Test panel** — kích hoạt hook với sample event (`dryRun=true`, không ghi audit row). Hiển thị decision badge, duration và lỗi (nếu có).
3. **History tab** — hiện luôn trống: `hooks.history` chưa trả về các lần thực thi. Hãy truy vấn trực tiếp bảng `hook_executions` để xem các lần chạy trước.
4. **Overview tab** — thẻ tóm tắt với event, type, scope, matcher.

---

## Schema Cơ sở Dữ liệu

Bốn bảng lưu hook và hoạt động của chúng:

**`hooks`** — định nghĩa hook:

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | UUID PK | — |
| `tenant_id` | UUID FK | sentinel UUID cho global scope |
| `event` | VARCHAR(32) | một trong 7 tên event |
| `handler_type` | VARCHAR(16) | `command`, `http`, `prompt`, `script` |
| `scope` | VARCHAR(16) | `global`, `tenant`, `agent` |
| `config` | JSONB | sub-config handler |
| `matcher` | TEXT | regex tool name (tùy chọn) |
| `if_expr` | TEXT | biểu thức CEL (tùy chọn) |
| `timeout_ms` | INT | mặc định 5000 |
| `on_timeout` | VARCHAR(16) | `block` hoặc `allow` |
| `priority` | INT | cao hơn chạy trước |
| `enabled` | BOOL | circuit breaker ghi false vào đây |
| `version` | INT | tăng khi update; xóa cache prompt |
| `source` | VARCHAR(16) | `ui`, `api`, `seed`, hoặc `builtin` (chỉ có thể thay đổi `enabled`) |

**`hook_agents`** — các agent mà một hook scope agent áp dụng: mỗi cặp `hook_id` và `agent_id` là một row.

**`hook_executions`** — audit log:

| Cột | Ghi chú |
|---|---|
| `hook_id` | `ON DELETE SET NULL` — executions được giữ sau khi xóa hook |
| `dedup_key` | Unique index ngăn ghi trùng khi retry |
| `error` | Cắt còn 256 ký tự |
| `error_detail` | BYTEA, hiện luôn trống |
| `metadata` | JSONB, hiện luôn là `{}` |

**`tenant_hook_budget`** — giới hạn token hàng tháng mỗi tenant (chỉ prompt handler).

---

## Observability

Mỗi lần thực thi hook ghi một row vào `hook_executions`. Các lần thực thi hook chưa xuất hiện dưới dạng trace span.

Slog keys:
- `security.hook.circuit_breaker` — breaker kích hoạt.
- `security.hook.audit_write_failed` — lỗi ghi audit row.
- `security.hook.loop_depth_exceeded` — vi phạm `MaxLoopDepth`.
- `security.hook.prompt_parse_error` — evaluator trả về structured output không hợp lệ.
- `security.hook.budget_deduct_failed` / `budget_precheck_failed` — lỗi budget store.

---

## Xử lý sự cố

| Triệu chứng | Nguyên nhân có thể | Giải pháp |
|---|---|---|
| HTTP hook luôn trả `error` | SSRF block: host phân giải thành địa chỉ loopback, link-local hoặc private (RFC 1918) | Dùng URL phân giải thành địa chỉ public |
| Prompt hook chặn mọi thứ | Evaluator trả text thuần (không có tool call) | Rút ngắn `prompt_template`; giữ ngắn gọn và mệnh lệnh |
| Hook ngừng kích hoạt | Circuit breaker kích hoạt (5 block/phút) | Sửa nguyên nhân gốc, khởi động lại gateway, rồi bật lại: `hooks.toggle { enabled: true }`. Nếu không khởi động lại, hook vừa bật lại sẽ chặn mọi event cùng loại trong scope của nó, kể cả những event mà `matcher` đáng lẽ bỏ qua |
| Radio `command` trong UI bị xám | Phiên bản Standard | Dùng `http` hoặc `prompt`, hoặc nâng cấp lên Lite |
| Vượt giới hạn per-turn | `max_invocations_per_turn` quá thấp | Tăng trong hook config; tối ưu `matcher` để giảm LLM call |
| Budget vượt mức | Tenant dùng hết budget token hàng tháng | Tăng `tenant_hook_budget.budget_total` hoặc chờ rollover |
| `handler_type, event, and scope are required` | Thiếu trường trong create payload | Bao gồm cả ba trường bắt buộc |

---

## Migration từ Quality Gates cũ

Trước hệ thống hook, quality gate được cấu hình inline trong `other_config.quality_gates` của source agent. Hệ thống cũ chỉ hỗ trợ event `delegation.completed` và hai handler type (`command`, `agent`).

Hệ thống hook mới thay thế bằng:

| Cũ | Mới |
|---|---|
| `other_config.quality_gates[].event: "delegation.completed"` | `subagent_stop` (non-blocking) hoặc `subagent_start` (blocking) |
| `other_config.quality_gates[].type: "command"` | `handler_type: "command"` (Lite) hoặc `handler_type: "http"` (Standard) |
| `other_config.quality_gates[].type: "agent"` | `handler_type: "prompt"` với LLM evaluator |
| `block_on_failure: true` + `max_retries` | Block semantics tích hợp sẵn; không cần vòng lặp retry |

Không cần migration dữ liệu khi nâng cấp từ phiên bản trước khi có hooks. Các migration cơ sở dữ liệu tạo tất cả bảng hook.

---

## Tiếp theo

- [WebSocket Protocol](/websocket-protocol) — tham chiếu đầy đủ method `hooks.*`
- [Exec Approval](/exec-approval) — phê duyệt từ con người cho lệnh shell
- [Extended Thinking](/extended-thinking) — suy luận sâu hơn trước khi tạo đầu ra

<!-- goclaw-source: hooks-rewrite | cập nhật: 2026-04-17 -->
