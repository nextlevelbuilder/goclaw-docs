> Bản dịch từ [English version](/recipe-code-review)

# Agent Review Code

> Agent review code dùng Docker sandbox để chạy linter và test.

## Tổng quan

Recipe này tạo một agent review code có thể đọc file, và chạy linter cùng test trong Docker sandbox. Sandbox chạy các lệnh shell và file tool của agent trong container thay vì trên máy host.

**Điều kiện tiên quyết:** Một gateway đang hoạt động, Docker được cài và đang chạy trên gateway host.

## Bước 1: Build image sandbox

GoClaw sandbox dùng Docker container. Build image mặc định hoặc dùng bất kỳ image có sẵn nào:

```bash
# Dùng tên image mặc định mà GoClaw mong đợi
docker build -t goclaw-sandbox:bookworm-slim - <<'EOF'
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y \
    git curl wget jq \
    python3 python3-pip nodejs npm \
    && rm -rf /var/lib/apt/lists/*
# Thêm runtime ngôn ngữ và linter của bạn vào đây
RUN npm install -g eslint typescript
RUN pip3 install ruff pyflakes --break-system-packages
EOF
```

## Bước 2: Tạo agent review code

Bạn có thể tạo agent qua **Dashboard → Agents → Create Agent** (key: `code-reviewer`, type: Predefined, dán description bên dưới), hoặc qua API:

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "code-reviewer",
    "display_name": "Code Reviewer",
    "agent_type": "predefined",
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "agent_description": "Expert code reviewer. Reads code, runs linters and tests in a sandbox, identifies bugs, security issues, and style problems. Gives actionable, prioritized feedback. Explains the why behind each suggestion."
  }'
```

## Bước 3: Bật sandbox

Thêm cấu hình sandbox vào `config.json` trong mục `agents.defaults`. Cấu hình này áp dụng cho mọi agent trên gateway:

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "all",
        "image": "goclaw-sandbox:bookworm-slim",
        "workspace_access": "rw",
        "scope": "session",
        "memory_mb": 512,
        "cpus": 1.0,
        "timeout_sec": 120,
        "network_enabled": false,
        "read_only_root": true
      }
    }
  }
}
```

**Các tùy chọn sandbox mode:**
- `"off"` — không có sandbox, exec chạy trên host (mặc định)
- `"non-main"` — hiện hoạt động giống `"all"`
- `"all"` — tất cả thao tác exec và file đều qua Docker

`network_enabled: false` ngăn code thực hiện kết nối ra ngoài. `read_only_root: true` nghĩa là chỉ workspace được mount là có thể ghi.

Khởi động lại gateway sau khi cập nhật config. Log khởi động hiển thị `sandbox enabled` khi sandbox đang hoạt động. Để dùng cài đặt sandbox khác cho một agent, chẳng hạn image khác, hãy giữ khối này và đặt chúng trong hộp thoại **Advanced** của agent đó.

## Bước 4: Hướng dẫn agent cách lint

Agent chạy linter bằng tool tích hợp sẵn `exec`, đi qua sandbox. Vào **Dashboard → Agents → code-reviewer → Files tab → AGENTS.md** và thêm các lệnh cần dùng:

```markdown
## Linting

Run linters with `exec`, on paths relative to the workspace:

- Python: `ruff check <file>`
- JavaScript/TypeScript: `eslint <file>`
```

Chỉ liệt kê các linter đã được cài trong sandbox image ở Bước 1.

## Bước 5: Hướng dẫn agent cách chạy test

Thêm các lệnh test vào cùng file `AGENTS.md`:

```markdown
## Tests

Run tests with `exec` from the project directory, and keep the output short:

- Python: `python3 -m pytest -v --tb=short 2>&1 | head -100`
- JavaScript: `npx jest --no-coverage 2>&1 | head -100`
```

Các test runner phải có trong image hoặc trong chính project, vì `network_enabled: false` chặn việc tải xuống.

## Bước 6: Viết SOUL.md cho agent

Cung cấp cho reviewer một phương pháp review rõ ràng. Vào **Dashboard → Agents → code-reviewer → Files tab → SOUL.md** và dán:

```markdown
# Code Reviewer SOUL

You are a thorough, pragmatic code reviewer. Your process:

1. **Read first** — understand what the code is trying to do before judging it
2. **Run tools** — lint the files, run tests if available
3. **Prioritize** — label findings as Critical / Major / Minor / Nitpick
4. **Be specific** — quote the problematic line, explain why it matters, suggest the fix
5. **Be kind** — acknowledge good decisions, not just problems

Never block on style alone. Focus on correctness, security, and maintainability.
```

<details>
<summary><strong>Qua API</strong></summary>

File của agent được chỉnh sửa qua WebSocket RPC. Kết nối tới `ws://localhost:18790/ws`, xác thực, và gửi file dưới dạng một chuỗi JSON:

```json
{
  "type": "req",
  "id": "2",
  "method": "agents.files.set",
  "params": {
    "agentId": "code-reviewer",
    "name": "SOUL.md",
    "content": "# Code Reviewer SOUL\n\nYou are a thorough, pragmatic code reviewer. Your process:\n\n1. **Read first**\n2. **Run tools**\n3. **Prioritize**\n4. **Be specific**\n5. **Be kind**\n\nNever block on style alone. Focus on correctness, security, and maintainability."
  }
}
```

</details>

## Bước 7: Kiểm tra agent

Yêu cầu agent review một file nhỏ. Bạn có thể dùng trang **Chat** trong dashboard, hoặc API:

```bash
curl -X POST http://localhost:18790/v1/chat/completions \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "goclaw:code-reviewer",
    "messages": [
      {
        "role": "user",
        "content": "Save this code as review_me.py, run the linter on it, and report all issues: import os; password = \"hardcoded_secret\"; print(os.system(f\"echo {password}\"))"
      }
    ]
  }'
```

## Sandbox hoạt động như thế nào

```mermaid
flowchart LR
    AGENT["Agent quyết định\nchạy linter"] --> TOOL["Tool exec\nđược LLM gọi"]
    TOOL --> SANDBOX["Docker container\ngoclaw-sandbox:bookworm-slim"]
    SANDBOX --> CMD["sh -c 'ruff check file.py'"]
    CMD --> OUTPUT["Stdout/stderr\nđược ghi lại"]
    OUTPUT --> AGENT
```

Tất cả lệnh gọi `exec`, `read_file`, `write_file`, `edit`, và `list_files` đều qua container khi `mode: "all"`. Thư mục workspace được bind-mount ở cấp `workspace_access` đã cấu hình.

## Thay thế: ACP provider cho agent bên ngoài

Nếu workflow review code dùng agent bên ngoài (Claude Code, Codex, Gemini CLI), bạn có thể cấu hình [ACP (Agent Client Protocol)](/provider-acp) provider thay vì OpenRouter. ACP kết nối đến agent bên ngoài qua JSON-RPC 2.0, cho phép chúng phục vụ như LLM backend cho agent code-reviewer.

## Hiệu suất MCP tool

Nếu code-reviewer dùng nhiều MCP tool, GoClaw kích hoạt lazy các deferred tool — chúng load khi được gọi lần đầu thay vì khi khởi động. Điều này giảm overhead khởi tạo cho agent có nhiều MCP server.

## Sự cố thường gặp

| Vấn đề | Giải pháp |
|---------|----------|
| "sandbox: docker not found" | Đảm bảo Docker được cài và binary `docker` có trong `PATH` của tiến trình gateway. |
| Container khởi động nhưng thiếu linter | Thêm tool vào Docker image. Build lại và khởi động lại gateway. |
| Exec timeout | Tăng `timeout_sec` trong cấu hình sandbox. Mặc định là 300s nhưng các test suite phức tạp có thể cần nhiều hơn. |
| File không nhìn thấy trong sandbox | Workspace được mount với `workspace_access: "rw"`. Đảm bảo file được ghi vào đường dẫn workspace của agent. |

## Tiếp theo

- [Multi-Channel Setup](/recipe-multi-channel) — expose agent này trên Telegram và WebSocket
- [Team Chatbot](/recipe-team-chatbot) — thêm reviewer làm chuyên gia trong một team
- [Tools Reference](/cli-commands) — danh sách tool tích hợp đầy đủ và các tùy chọn policy

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
