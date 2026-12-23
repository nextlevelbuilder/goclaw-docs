> Bản dịch từ [English version](/provider-acp)

# ACP (Agent Client Protocol)

> Sử dụng Claude Code, Codex CLI, hoặc Gemini CLI làm LLM provider thông qua Agent Client Protocol — được điều phối như JSON-RPC subprocess.

## ACP là gì?

ACP (Agent Client Protocol) cho phép GoClaw điều phối các external coding agent — Claude Code, OpenAI Codex CLI, Gemini CLI, hoặc bất kỳ agent tương thích ACP nào — như subprocess thông qua **JSON-RPC 2.0 over stdio**. Thay vì gọi HTTP API, GoClaw khởi chạy binary agent như child process và trao đổi message có cấu trúc qua pipe stdin/stdout.

Điều này cho phép ủy thác các tác vụ sinh code phức tạp cho các CLI agent chuyên biệt trong khi vẫn duy trì interface `Provider` thống nhất của GoClaw: phần còn lại của hệ thống xử lý ACP giống hệt các provider khác.

```mermaid
flowchart TD
    AL["Agent Loop"] -->|Chat / ChatStream| ACP["ACPProvider"]
    ACP --> PP["ProcessPool"]
    PP -->|spawn| PROC["Subprocess\njson-rpc 2.0 stdio"]
    PROC -->|initialize| AGT["Agent\n(Claude Code, Codex, Gemini CLI)"]

    AGT -->|fs/readTextFile| TB["ToolBridge"]
    AGT -->|fs/writeTextFile| TB
    AGT -->|terminal/*| TB
    AGT -->|permission/request| TB

    TB -->|enforce| SB["Workspace Sandbox"]
    TB -->|check| DEN["Deny Patterns"]
    TB -->|apply| PERM["Permission Mode"]
```

---

## Cấu hình

Thêm entry `acp` trong `providers` của `config.json`:

```json
{
  "providers": {
    "acp": {
      "binary": "claude",
      "args": ["--profile", "goclaw"],
      "model": "claude",
      "work_dir": "/tmp/workspace",
      "idle_ttl": "5m",
      "perm_mode": "approve-all"
    }
  }
}
```

### Các trường ACPConfig

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `binary` | string | bắt buộc | Tên hoặc đường dẫn tuyệt đối của binary agent (ví dụ: `"claude"`, `"codex"`, `"gemini"`). Nếu thiếu, provider không được đăng ký |
| `args` | `[]string` | `[]` | Tham số khởi chạy bổ sung, thêm vào mỗi lần spawn subprocess |
| `model` | string | `"claude"` | Tên model/agent mặc định báo cáo cho caller |
| `work_dir` | string | `<data dir>/acp-workspaces` | Thư mục workspace cơ sở — tất cả thao tác file được giới hạn trong đây |
| `idle_ttl` | string | `"5m"` | Thời gian sau đó subprocess idle bị dọn dẹp (Go duration string) |
| `perm_mode` | string | `"approve-all"` | Chính sách permission: `approve-all`, `approve-reads`, hoặc `deny-all` |

### Đăng ký qua Database

Provider cũng có thể được đăng ký qua một dòng trong bảng `llm_providers`. Dashboard và `POST /v1/providers` chỉ chấp nhận URL `http` hoặc `https` trong `api_base`, nên sẽ từ chối tên binary; hãy dùng `config.json` trừ khi bạn tự ghi trực tiếp dòng đó:

| Cột | Giá trị |
|-----|---------|
| `provider_type` | `"acp"` |
| `api_base` | tên binary (ví dụ: `"claude"`) |
| `settings` | `{"args": [...], "idle_ttl": "5m", "perm_mode": "approve-all", "work_dir": "..."}` |

---

## ProcessPool

`ProcessPool` quản lý vòng đời subprocess. Mỗi session (xác định bởi `session_key`) ánh xạ đến một subprocess tồn tại lâu dài:

1. **GetOrSpawn** — với mỗi request, lấy subprocess hiện có của session hoặc spawn mới.
2. **Initialize** — subprocess mới spawn nhận lời gọi JSON-RPC `initialize` để thương lượng protocol capabilities.
3. **Reap idle TTL** — goroutine nền định kỳ kiểm tra timestamp lần dùng cuối; process idle lâu hơn `idle_ttl` bị kill và xóa.
4. **Crash recovery** — nếu subprocess thoát bất ngờ, pool phát hiện broken pipe ở request tiếp theo, xóa entry cũ và spawn process mới một cách trong suốt.

```mermaid
sequenceDiagram
    participant C as Caller
    participant PP as ProcessPool
    participant P as Subprocess

    C->>PP: GetOrSpawn(sessionKey)
    alt process hiện có
        PP-->>C: process hiện có
    else process mới
        PP->>P: os.StartProcess(binary, args)
        PP->>P: initialize (JSON-RPC)
        P-->>PP: capabilities
        PP-->>C: process mới
    end

    C->>P: prompt (JSON-RPC)
    P-->>C: SessionUpdate events

    Note over PP,P: goroutine idle TTL
    PP->>P: kill (sau idle_ttl)
```

---

## ToolBridge

Khi subprocess agent cần đọc file, chạy lệnh, hoặc yêu cầu permission, nó gửi JSON-RPC request ngược lại GoClaw qua stdio. `ToolBridge` xử lý các callback agent→client này:

| Method | Mô tả |
|--------|-------|
| `fs/readTextFile` | Đọc file trong workspace sandbox |
| `fs/writeTextFile` | Ghi file trong workspace sandbox |
| `terminal/create` | Spawn terminal subprocess |
| `terminal/output` | Lấy terminal output và exit status |
| `terminal/waitForExit` | Block cho đến khi terminal thoát |
| `terminal/release` | Giải phóng terminal resource |
| `terminal/kill` | Force-terminate terminal |
| `permission/request` | Yêu cầu phê duyệt của người dùng cho một hành động |

Mỗi lời gọi ToolBridge được kiểm tra qua:
1. **Workspace isolation** — đường dẫn phải nằm trong `work_dir`
2. **Deny pattern matching** — regex đường dẫn được kiểm tra trước khi thực thi
3. **Permission mode** — cổng kiểm tra cuối cùng dựa trên `perm_mode`

---

## Session Tracking

Mỗi ACP subprocess duy trì một session ID được server gán. Vòng đời session là:

1. **`session/new`** — được gọi ngay sau `initialize`; server trả về `sessionID`
2. **`session/prompt`** — gửi nội dung user với `sessionID`; server emit thông báo `SessionUpdate` trong quá trình thực thi
3. **`session/cancel`** — gửi như notification khi caller hủy context

Session ID được lưu per-process trong `ACPProcess.sessionID` và được đưa vào mọi prompt request. Điều này cho phép ACP agent duy trì lịch sử hội thoại và trạng thái file qua nhiều lượt trong cùng một process lifetime.

> **Ghi chú vận hành:** Các thông báo `session/update` loại `tool_call` và `tool_call_update` của ACP được log ở mức **Info** (kèm session ID, tool call ID, tên/tiêu đề tool, kind, và status), nên người vận hành có thể quan sát hoạt động tool của ACP agent trong log gateway.

## Session Sequencing

Một mutex theo từng session (`sessionMu`) đảm bảo các request đồng thời không tạo cùng một ACP session hai lần. Thứ tự trong một session do [hàng đợi theo session](/model-steering) của gateway đảm nhiệm: tin nhắn trực tiếp chạy lần lượt từng cái một, còn group chat cho phép tối đa 3 lượt chạy song song.

---

## Streaming vs Non-Streaming

### Chat (non-streaming)

Chờ subprocess agent thực thi xong prompt, sau đó thu thập tất cả `SessionUpdate` text block đã tích lũy và trả về một `ChatResponse` duy nhất. Dùng khi cần toàn bộ câu trả lời trước khi xử lý.

### ChatStream

Emit callback `StreamChunk` cho mỗi text delta khi agent tạo ra output. Hỗ trợ context cancellation: nếu caller hủy, GoClaw gửi notification JSON-RPC `session/cancel` đến subprocess. Trả về `ChatResponse` kết hợp khi hoàn tất.

---

## Workspace Sandbox

Tất cả thao tác file bị giới hạn trong `work_dir`. Các nỗ lực path traversal (ví dụ: `../../etc/passwd`) được phát hiện và từ chối trước khi đến filesystem.

### Deny Patterns

Regex pattern chặn truy cập vào đường dẫn nhạy cảm bất kể phạm vi workspace:

```json
[
  "^/etc/",
  "^\\.env",
  "^secret",
  "^[Cc]redentials"
]
```

Pattern được đánh giá với đường dẫn tuyệt đối đã resolve. Bất kỳ match nào sẽ khiến request bị từ chối với lỗi.

---

## Permission Modes

| Mode | Hành vi |
|------|---------|
| `approve-all` | Tất cả lời gọi `permission/request` được tự động phê duyệt (mặc định) |
| `approve-reads` | Thao tác đọc được phê duyệt; ghi filesystem và tạo terminal bị từ chối |
| `deny-all` | Tất cả lời gọi `permission/request` bị từ chối, cùng với đọc file, ghi file và tạo terminal |

Khi việc tạo terminal được cho phép, `terminal/create` vẫn chỉ chấp nhận các lệnh nằm trong danh sách binary được phép có sẵn, như `git`, `node`, `python`, `go` và `npm`.

---

## Xử lý nội dung

ACP dùng `ContentBlock` cho message, hỗ trợ text, image, và audio:

```go
type ContentBlock struct {
    Type     string // "text", "image", "audio"
    Text     string // nội dung text
    Data     string // base64-encoded cho image/audio
    MimeType string // ví dụ: "image/png", "audio/wav"
}
```

Với mỗi request, GoClaw:
1. Trích xuất system prompt và user message từ `ChatRequest.Messages`
2. Prepend system prompt vào user message đầu tiên (ACP agent không có API system riêng)
3. Đính kèm image content block như message block bổ sung

Với response, GoClaw:
1. Tích lũy `SessionUpdate` notification được emit trong quá trình thực thi
2. Thu thập tất cả text block thành nội dung response
3. Map `stopReason`: `"maxContextLength"` → `"length"`, còn lại → `"stop"`

---

## Lưu ý bảo mật

- **Subprocess isolation**: mỗi agent process chạy với cùng OS user như GoClaw. Dùng OS-level sandboxing (container, seccomp) để cô lập mạnh hơn.
- **Workspace confinement**: `work_dir` là thư mục duy nhất agent có thể đọc/ghi qua ToolBridge. Đặt thành thư mục riêng, không nhạy cảm.
- **Deny patterns**: cấu hình pattern khớp với layout secrets của bạn (`.env`, `credentials`, `*.pem`, v.v.)
- **Permission mode**: dùng `approve-reads` hoặc `deny-all` trong môi trường production nơi quyền ghi phải bị hạn chế.
- **Binary path**: chỉ định đường dẫn tuyệt đối cho `binary` để ngăn PATH injection attack.
- **idle_ttl**: giữ ngắn (≤10m) để giảm bề mặt tấn công từ subprocess bị xâm phạm.

---

## Tiếp theo

- [Tổng quan Provider](/providers-overview)
- [Claude CLI](/provider-claude-cli)
- [Custom / OpenAI-Compatible](/provider-custom)

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
