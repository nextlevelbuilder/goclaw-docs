> Bản dịch từ [English version](/configuration)

# Cấu hình

> Hướng dẫn cấu hình GoClaw bằng config.json và biến môi trường.

## Tổng quan

GoClaw sử dụng hai lớp cấu hình: file `config.json` cho cấu trúc và biến môi trường cho các thông tin bí mật. File cấu hình hỗ trợ JSON5 (cho phép comment) và được đọc khi khởi động, vì vậy hãy khởi động lại gateway sau khi sửa file bằng tay.

> **Một số giá trị được chuyển vào cơ sở dữ liệu.** Khi khởi động, GoClaw sao chép một nhóm giá trị từ `config.json` vào bảng `system_configs` (các khóa đã có ở đó được giữ nguyên), và sau đó giá trị trong cơ sở dữ liệu ghi đè file. Nhóm này gồm provider, model, `context_window` và `max_tool_iterations` mặc định; cài đặt embedding; `agents.defaults.allowed_paths`; hầu hết cài đặt hành vi `gateway.*` (`rate_limit_rpm`, `max_message_chars`, `inbound_debounce_ms` và tương tự); `tools.profile`, `tools.rate_limit_per_hour`, `tools.scrub_credentials` và `tools.browser.*`; các cài đặt chung `tts.*`; `cron.default_timezone`; và `channels.pending_compaction`. Sau lần khởi động đầu tiên, hãy thay đổi chúng từ dashboard (hoặc bằng phương thức RPC `config.patch`), không phải trong file.

## Vị trí file cấu hình

Mặc định, GoClaw tìm kiếm `config.json` trong thư mục hiện tại. Có thể ghi đè bằng:

```bash
export GOCLAW_CONFIG=/path/to/config.json
```

## Cấu trúc cấu hình

Các phần cấp cao nhất:

```jsonc
{
  "gateway": { ... },      // Cài đặt HTTP/WS server, xác thực, hạn mức
  "agents": {              // Mặc định của agent + chọn agent mặc định
    "defaults": {
      "memory": { ... },         // Bộ nhớ ngữ nghĩa (embedding, truy xuất)
      "compaction": { ... },     // Ngưỡng nén context
      "contextPruning": { ... }, // Context Pruning policy
      "subagents": { ... },      // Giới hạn đồng thời subagent
      "sandbox": { ... }         // Mặc định Docker sandbox
    },
    "list": { ... }
  },
  "providers": { ... },    // Cài đặt nhà cung cấp LLM
  "channels": { ... },     // Cài đặt kênh (bản thân các kênh nằm trong cơ sở dữ liệu)
  "tools": { ... },        // Chính sách công cụ, máy chủ MCP
  "tts": { ... },          // Chuyển văn bản thành giọng nói
  "sessions": { ... },     // Phạm vi phiên
  "cron": { ... },         // Cài đặt cron (các tác vụ nằm trong cơ sở dữ liệu)
  "bindings": [ ... ],     // Định tuyến agent theo kênh/peer
  "telemetry": { ... },    // Xuất OpenTelemetry
  "tailscale": { ... }     // Mạng Tailscale/tsnet
}
```

**Quan trọng:** Các giá trị trong `config.json` được dùng nguyên văn — không có cú pháp nào để đọc thông tin bí mật từ biến môi trường bên trong file. Thay vào đó, hãy đặt biến môi trường `GOCLAW_*` tương ứng, biến này sẽ ghi đè trường cấu hình:

- `GOCLAW_OPENROUTER_API_KEY` → đặt `providers.openrouter.api_key`
- `GOCLAW_TTS_OPENAI_API_KEY` → đặt `tts.openai.api_key`

Luôn để các giá trị nhạy cảm như API key, token và mật khẩu bên ngoài `config.json`: dùng các biến môi trường này (danh sách đầy đủ tại [Environment Variables](/env-vars)) hoặc nhập chúng trong dashboard.

## Biến môi trường

### Bắt buộc

| Biến | Mục đích |
|------|---------|
| `GOCLAW_GATEWAY_TOKEN` | Bearer token xác thực API/WebSocket |
| `GOCLAW_ENCRYPTION_KEY` | Khóa AES-256-GCM để mã hóa thông tin xác thực trong DB |
| `GOCLAW_POSTGRES_DSN` | Chuỗi kết nối PostgreSQL |

### API key nhà cung cấp

| Biến | Nhà cung cấp |
|------|-------------|
| `GOCLAW_ANTHROPIC_API_KEY` | Anthropic |
| `GOCLAW_OPENAI_API_KEY` | OpenAI |
| `GOCLAW_OPENROUTER_API_KEY` | OpenRouter |
| `GOCLAW_GROQ_API_KEY` | Groq |
| `GOCLAW_GEMINI_API_KEY` | Google Gemini |
| `GOCLAW_DEEPSEEK_API_KEY` | DeepSeek |
| `GOCLAW_MISTRAL_API_KEY` | Mistral |
| `GOCLAW_XAI_API_KEY` | xAI |
| `GOCLAW_MINIMAX_API_KEY` | MiniMax |
| `GOCLAW_COHERE_API_KEY` | Cohere |
| `GOCLAW_PERPLEXITY_API_KEY` | Perplexity |
| `GOCLAW_DASHSCOPE_API_KEY` | DashScope (Alibaba Cloud Model Studio — Qwen API) |
| `GOCLAW_BAILIAN_API_KEY` | Bailian (Alibaba Cloud Model Studio — Coding Plan) |
| `GOCLAW_ZAI_API_KEY` | ZAI |
| `GOCLAW_ZAI_CODING_API_KEY` | ZAI Coding |
| `GOCLAW_OLLAMA_CLOUD_API_KEY` | Ollama Cloud |

### Tùy chọn

| Biến | Mặc định | Mục đích |
|------|---------|---------|
| `GOCLAW_CONFIG` | `./config.json` | Đường dẫn file cấu hình |
| `GOCLAW_WORKSPACE` | `~/.goclaw/workspace` | Thư mục workspace của agent |
| `GOCLAW_DATA_DIR` | `~/.goclaw/data` | Thư mục dữ liệu |
| `GOCLAW_REDIS_DSN` | — | Redis DSN cho cache backend tùy chọn (cần build với `-tags redis`) |
| `GOCLAW_TSNET_AUTH_KEY` | — | Khóa xác thực Tailscale |
| `GOCLAW_TRACE_VERBOSE` | `0` | Đặt thành `1` để bật debug LLM traces |

## Hot Reload

GoClaw không theo dõi `config.json`: thay đổi thực hiện trực tiếp trong file chỉ có hiệu lực sau khi bạn khởi động lại gateway.

Các thay đổi lưu từ dashboard (hoặc bằng phương thức RPC `config.apply` / `config.patch`) được ghi vào file và cập nhật gateway đang chạy. Giới hạn hạn mức, múi giờ cron mặc định, chính sách web fetch, shell deny groups và cài đặt TTS có hiệu lực ngay.

**Ngoại lệ:** Các cài đặt chỉ được đọc khi khởi động yêu cầu khởi động lại. Chúng gồm host, port và giới hạn tốc độ của gateway; các mặc định sandbox, compaction và context pruning; máy chủ MCP; và thông tin xác thực nhà cung cấp định nghĩa trong `config.json`.

## Cấu hình Gateway

```jsonc
"gateway": {
  "host": "0.0.0.0",
  "port": 18790,
  // token: đặt GOCLAW_GATEWAY_TOKEN trong môi trường
  "owner_ids": ["user123"],
  "max_message_chars": 32000,
  "rate_limit_rpm": 20,
  "allowed_origins": ["https://app.example.com"],
  "injection_action": "warn",
  "inbound_debounce_ms": 0,
  "block_reply": false,
  "tool_status": true,
  "quota": {
    "enabled": true,
    "default": { "hour": 100, "day": 500 },
    "providers": { "anthropic": { "hour": 50 } },
    "channels": { "telegram": { "day": 200 } },
    "groups": { "group_vip": { "hour": 0 } }
  }
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `host` | string | `"0.0.0.0"` | Địa chỉ bind |
| `port` | int | `18790` | Cổng HTTP/WS |
| `token` | string | — | Bearer token xác thực WS/HTTP (đặt bằng `GOCLAW_GATEWAY_TOKEN`) |
| `owner_ids` | []string | — | ID người gửi có vai trò "owner": toàn quyền truy cập session, agent và cron job. Hạn mức và giới hạn tốc độ vẫn áp dụng cho owner |
| `max_message_chars` | int | `32000` | Độ dài tối đa tin nhắn đến |
| `rate_limit_rpm` | int | `20` | Giới hạn tốc độ tính bằng yêu cầu mỗi phút, đếm theo người dùng với WebSocket chat và theo token với HTTP chat API; `0` = vô hiệu hóa |
| `allowed_origins` | []string | — | CORS allowlist cho WebSocket; để trống = cho phép tất cả |
| `injection_action` | string | `"warn"` | Phản hồi với prompt injection: `"log"`, `"warn"`, `"block"`, `"off"` |
| `inbound_debounce_ms` | int | `0` | Gộp các tin nhắn nhanh trong khoảng thời gian này (ms); `0` = vô hiệu hóa với văn bản. Tin nhắn có media luôn có khoảng gộp 1000 ms khi giá trị này là `0` hoặc nhỏ hơn |
| `block_reply` | bool | `false` | Nếu true, gửi văn bản trung gian cho người dùng trong quá trình lặp công cụ; `false` giữ ẩn |
| `tool_status` | bool | `true` | Hiển thị tên công cụ trong xem trước streaming |
| `task_recovery_interval_sec` | int | `300` | Tần suất (giây) kiểm tra và khôi phục tác vụ nhóm bị treo |
| `quota` | object | — | Hạn ngạch yêu cầu theo người dùng/nhóm (xem bên dưới) |

**Các trường Quota** (`quota.default`, `quota.providers.*`, `quota.channels.*`, `quota.groups.*`):

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| `hour` | int | Số yêu cầu tối đa mỗi giờ; `0` = không giới hạn |
| `day` | int | Số yêu cầu tối đa mỗi ngày |
| `week` | int | Số yêu cầu tối đa mỗi tuần |

## Cấu hình Agent

### Mặc định

Agent được lưu trong cơ sở dữ liệu, và mỗi bản ghi agent giữ provider, model, `max_tokens`, `context_window`, `max_tool_iterations` và loại agent của riêng nó. Hãy thay đổi chúng trên chính agent, trong dashboard. `agents.defaults` cung cấp các giá trị cho toàn gateway:

- `contextPruning` và `sandbox` áp dụng cho mọi agent không có cài đặt riêng.
- `compaction` chỉ áp dụng cho agent có bản ghi không chứa cấu hình compaction. Agent tạo trong dashboard, bằng CLI hoặc qua HTTP API có cấu hình riêng, vì vậy hãy thay đổi compaction trên agent.
- `workspace` là thư mục workspace cơ sở, và `subagents` đặt các giới hạn subagent.
- `provider` và `model` được dùng cho agent tạo qua WebSocket mà không chỉ định chúng, cho subagent, và làm giá trị dự phòng cho các background worker.

Agent luôn chạy với temperature `0.7`.

```jsonc
"agents": {
  "defaults": {
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "max_tokens": 8192,
    "temperature": 0.7,
    "max_tool_iterations": 30,
    "max_tool_calls": 25,
    "context_window": 200000,
    "workspace": "~/.goclaw/workspace",
    "restrict_to_workspace": true,
    "bootstrapMaxChars": 20000,
    "bootstrapTotalMaxChars": 24000
  }
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `provider` | string | — | ID nhà cung cấp LLM |
| `model` | string | — | Tên model |
| `max_tokens` | int | — | Số token đầu ra tối đa |
| `temperature` | float | `0.7` | Sampling temperature (độ ngẫu nhiên khi sinh văn bản) |
| `max_tool_iterations` | int | `30` | Số vòng lặp LLM→công cụ tối đa mỗi yêu cầu |
| `max_tool_calls` | int | `25` | Tổng số lần gọi công cụ tối đa mỗi yêu cầu |
| `context_window` | int | — | Kích thước cửa sổ context tính bằng token |
| `agent_type` | string | — | Không áp dụng cho agent. Loại được lưu trên bản ghi agent, và agent mới được tạo với loại `predefined` (context cố định: identity/soul files dùng chung + USER.md riêng mỗi user, giữ xuyên suốt các session) |
| `workspace` | string | `"~/.goclaw/workspace"` | Thư mục làm việc cho các thao tác file |
| `restrict_to_workspace` | bool | `true` | Chặn truy cập file ngoài workspace. Agent luôn bị giới hạn khi chạy, nên `false` không mở rộng quyền truy cập file cho agent |
| `bootstrapMaxChars` | int | `20000` | Số ký tự tối đa cho một tài liệu bootstrap đơn |
| `bootstrapTotalMaxChars` | int | `24000` | Tổng số ký tự tối đa trên tất cả tài liệu bootstrap |

> **Lưu ý:** `intent_classify` không phải là trường trong config.json. Nó được cấu hình theo từng agent qua Dashboard (phần Cài đặt agent → Behavior & UX) và được lưu trên bản ghi agent trong cơ sở dữ liệu.

### Ghi đè theo từng Agent

`agents.list` không tạo hay cấu hình agent. Hãy tạo agent trong dashboard hoặc bằng `goclaw agent add`, rồi đặt model, công cụ, skill, workspace và sandbox trên chính agent đó. Công dụng chính của danh sách này là chọn agent mặc định. Agent mặc định xử lý các tin nhắn chưa gắn với agent nào và không khớp binding nào:

```jsonc
"agents": {
  "list": {
    "code-helper": {
      "max_tool_calls": 40,
      "default": true
    }
  }
}
```

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| *(khóa của entry)* | string | Key của một agent đã có trong cơ sở dữ liệu |
| `default` | bool | Đánh dấu là agent mặc định cho các yêu cầu không khớp. Nếu không có entry nào được đánh dấu, agent có key `default` sẽ được dùng |
| `displayName` | string | Trên entry có key `default`: tên bot dùng trong tin nhắn ghép nối "access approved" |
| `provider` / `model` | string | Trên entry có key `default`: provider và model mặc định cho subagent |

## Memory

Bộ nhớ ngữ nghĩa lưu trữ và truy xuất ngữ cảnh hội thoại bằng vector embedding.

Trong `config.json`, `agents.defaults.memory` chỉ khởi tạo các cài đặt embedding:

```jsonc
// nằm trong agents.defaults
"memory": {
  "embedding_provider": "openai",
  "embedding_model": "text-embedding-3-small",
  "max_chunk_len": 1000
}
```

Các trường khác bên dưới không có tác dụng ở đó. Hãy đặt chúng theo từng agent, trong cấu hình memory của chính agent (dashboard, hoặc `memory_config` trong agent API).

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `enabled` | bool | `true` | Bật bộ nhớ ngữ nghĩa |
| `embedding_provider` | string | auto | Tên một nhà cung cấp đã thêm trong dashboard, hoặc `""` để dùng nhà cung cấp đầu tiên có bật embeddings |
| `embedding_model` | string | `"text-embedding-3-small"` | Model embedding |
| `max_results` | int | `6` | Số khối bộ nhớ tối đa được truy xuất mỗi truy vấn |
| `max_chunk_len` | int | `1000` | Số ký tự tối đa mỗi khối bộ nhớ |
| `vector_weight` | float | `0.7` | Trọng số cho điểm tương đồng vector |
| `text_weight` | float | `0.3` | Trọng số cho điểm văn bản (BM25) |
| `min_score` | float | — | Ngưỡng điểm tối thiểu để truy xuất (không có ngưỡng nếu chưa đặt) |

## Compaction

Kiểm soát thời điểm và cách GoClaw nén lịch sử hội thoại dài để giữ trong giới hạn context.

```jsonc
// nằm trong agents.defaults
"compaction": {
  "reserveTokensFloor": 20000,
  "maxHistoryShare": 0.85,
  "keepLastMessages": 4,
  "memoryFlush": {
    "enabled": true,
    "prompt": "",
    "systemPrompt": ""
  }
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `reserveTokensFloor` | int | `0` | Số token giữ lại thêm khỏi ngân sách lịch sử, ngoài giới hạn phản hồi |
| `maxHistoryShare` | float | `0.85` | Phần tối đa của cửa sổ context dùng cho lịch sử |
| `keepLastMessages` | int | `4` | Luôn giữ N tin nhắn gần nhất |
| `memoryFlush.enabled` | bool | `true` | Ghi nội dung vào bộ nhớ mỗi khi compaction kích hoạt |
| `memoryFlush.prompt` | string | — | Prompt người dùng tùy chỉnh để tóm tắt |
| `memoryFlush.systemPrompt` | string | — | System prompt tùy chỉnh để tóm tắt |

## Context Pruning

Cắt bỏ các kết quả tool cũ khỏi context khi đến giới hạn.

```jsonc
// nằm trong agents.defaults
"contextPruning": {
  "mode": "cache-ttl",
  "keepLastAssistants": 3,
  "softTrimRatio": 0.3,
  "hardClearRatio": 0.5,
  "minPrunableToolChars": 50000,
  "softTrim": {
    "maxChars": 6000,
    "headChars": 3000,
    "tailChars": 3000
  },
  "hardClear": {
    "enabled": true,
    "placeholder": "[Old tool result content cleared]"
  }
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `mode` | string | `"cache-ttl"` | `"cache-ttl"` (prune theo tuổi) hoặc `"off"`. Pruning được bật cho mọi agent trừ khi bạn đặt `"off"` |
| `keepLastAssistants` | int | `3` | Giữ N lượt assistant gần nhất nguyên vẹn |
| `softTrimRatio` | float | `0.3` | Bắt đầu soft trim khi context vượt quá tỷ lệ này so với cửa sổ context |
| `hardClearRatio` | float | `0.5` | Bắt đầu hard clear khi context vượt quá tỷ lệ này |
| `minPrunableToolChars` | int | `50000` | Tổng ký tự tool tối thiểu trước khi bật pruning |
| `softTrim.maxChars` | int | `6000` | Kết quả tool dài hơn giá trị này sẽ bị cắt ngắn |
| `softTrim.headChars` | int | `3000` | Số ký tự giữ lại từ đầu kết quả bị cắt |
| `softTrim.tailChars` | int | `3000` | Số ký tự giữ lại từ cuối kết quả bị cắt |
| `hardClear.enabled` | bool | `true` | Bật hard clear cho các kết quả tool rất cũ |
| `hardClear.placeholder` | string | `"[Old tool result content cleared]"` | Văn bản thay thế kết quả bị xóa |

## Subagents

Kiểm soát cách các agent có thể tạo agent con.

```jsonc
// nằm trong agents.defaults
"subagents": {
  "maxConcurrent": 20,
  "maxSpawnDepth": 1,
  "maxChildrenPerAgent": 5,
  "archiveAfterMinutes": 60,
  "model": "anthropic/claude-haiku-4-5-20251001"
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `maxConcurrent` | int | `20` | Số subagent chạy đồng thời tối đa (fallback khi không có config.json: `8`) |
| `maxSpawnDepth` | int | `1` | Độ sâu lồng nhau tối đa (1–5); `1` = chỉ root mới được tạo |
| `maxChildrenPerAgent` | int | `5` | Số agent con tối đa mỗi agent cha (1–20) |
| `archiveAfterMinutes` | int | `60` | Lưu trữ subagent không hoạt động sau khoảng thời gian này |
| `model` | string | — | Model mặc định cho subagent (ghi đè mặc định agent) |

## Sandbox

Cô lập dựa trên Docker cho thực thi code. Có thể đặt toàn cục hoặc ghi đè theo từng agent.

```jsonc
// nằm trong agents.defaults
"sandbox": {
  "mode": "non-main",
  "image": "goclaw-sandbox:bookworm-slim",
  "workspace_access": "rw",
  "scope": "session",
  "memory_mb": 512,
  "cpus": 1.0,
  "timeout_sec": 300,
  "network_enabled": false,
  "read_only_root": true,
  "setup_command": "",
  "env": { "MY_VAR": "value" },
  "user": "",
  "tmpfs_size_mb": 0,
  "max_output_bytes": 1048576,
  "idle_hours": 24,
  "max_age_days": 7,
  "prune_interval_min": 5
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `mode` | string | `"off"` | `"off"`, `"non-main"`, hoặc `"all"`. `"non-main"` và `"all"` đều sandbox mọi agent |
| `image` | string | `"goclaw-sandbox:bookworm-slim"` | Docker image |
| `workspace_access` | string | `"rw"` | Mount workspace: `"none"`, `"ro"`, `"rw"` |
| `scope` | string | `"session"` | `"session"`, `"agent"`, hoặc `"shared"`. Với mọi giá trị, mỗi phiên đều có container riêng |
| `memory_mb` | int | `512` | Giới hạn bộ nhớ (MB) |
| `cpus` | float | `1.0` | Hạn ngạch CPU |
| `timeout_sec` | int | `300` | Thời gian thực thi tối đa mỗi lệnh |
| `network_enabled` | bool | `false` | Cho phép truy cập mạng bên trong container |
| `read_only_root` | bool | `true` | Filesystem root chỉ đọc |
| `setup_command` | string | — | Lệnh shell chạy khi container khởi động |
| `env` | map | — | Biến môi trường bổ sung |
| `max_output_bytes` | int | `1048576` | Tối đa stdout+stderr mỗi lệnh (mặc định 1 MB) |
| `idle_hours` | int | `24` | Xóa container không hoạt động lâu hơn thời gian này |
| `max_age_days` | int | `7` | Xóa container cũ hơn thời gian này |
| `prune_interval_min` | int | `5` | Tần suất chạy dọn dẹp container |

## Providers

API key lấy từ các biến môi trường liệt kê ở mục **API key nhà cung cấp** phía trên hoặc từ dashboard. Dùng khối này cho các cài đặt không bí mật:

```jsonc
"providers": {
  "openai":      { "api_base": "https://openai-proxy.example.com/v1" },
  "ollama":      { "host": "http://localhost:11434" },
  "claude_cli":  {
    "cli_path": "/usr/local/bin/claude",
    "model": "claude-opus-4-5",
    "base_work_dir": "/tmp/claude-work",
    "perm_mode": "bypassPermissions"
  },
  "acp": {
    "binary": "claude",
    "args": [],
    "model": "claude-sonnet-4-5",
    "work_dir": "/tmp/acp-work",
    "idle_ttl": "5m",
    "perm_mode": "approve-all"
  }
}
```

**Lưu ý:**
- Mọi nhà cung cấp dùng key (`anthropic`, `openai`, `openrouter`, `groq`, `gemini`, `deepseek`, `mistral`, `xai`, `minimax`, `cohere`, `perplexity`, `dashscope`, `bailian`, `zai`, `zai_coding`, `ollama_cloud`) đều chấp nhận `api_key` và `api_base`
- `ollama` — Ollama cục bộ; không cần API key, chỉ cần `host`
- `claude_cli` — chạy Claude qua subprocess CLI; các trường đặc biệt: `cli_path`, `base_work_dir`, `perm_mode`
- `acp` — điều phối bất kỳ agent tương thích ACP nào (Claude Code, Codex CLI, Gemini CLI) như một subprocess qua JSON-RPC 2.0 stdio

**Các trường của provider ACP:**

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| `binary` | string | Tên hoặc đường dẫn binary agent (ví dụ: `"claude"`, `"codex"`) |
| `args` | []string | Tham số bổ sung truyền khi spawn |
| `model` | string | Tên model/agent mặc định |
| `work_dir` | string | Thư mục workspace cơ sở cho các tiến trình agent |
| `idle_ttl` | string | Thời gian giữ tiến trình nhàn rỗi (Go duration, ví dụ: `"5m"`) |
| `perm_mode` | string | Chế độ phân quyền công cụ: `"approve-all"` (mặc định), `"approve-reads"`, `"deny-all"` |

## Channels

Các kênh chạy từ channel instance lưu trong cơ sở dữ liệu. Hãy tạo chúng, kèm token, trong dashboard hoặc bằng `goclaw channels add`. Gateway không khởi động kênh từ phần `channels` của `config.json` hay từ biến token như `GOCLAW_TELEGRAM_TOKEN`. Các khối bên dưới cho thấy cài đặt ví dụ của từng loại kênh, còn các bảng liệt kê giá trị mặc định; hãy đặt chúng trên channel instance, với những cài đặt có trong dashboard. Gateway vẫn đọc [Pending Compaction](#pending-compaction) và các cài đặt proxy `stt_*` từ `config.json`.

### Telegram

```jsonc
"telegram": {
  "enabled": true,
  // token: nhập khi bạn tạo kênh
  "proxy": "",
  "api_server": "",
  "allow_from": ["123456789"],
  "dm_policy": "pairing",
  "group_policy": "allowlist",
  "require_mention": true,
  "history_limit": 200,
  "dm_stream": false,
  "group_stream": false,
  "draft_transport": true,
  "reasoning_stream": true,
  "reaction_level": "full",
  "media_max_bytes": 20971520,
  "link_preview": true,
  "block_reply": false,
  "stt_proxy_url": "",
  "stt_api_key": "",
  "stt_tenant_id": "",
  "stt_timeout_seconds": 30,
  "voice_agent_id": "",
  "groups": {
    "-100123456789": { "agent_id": "code-helper", "require_mention": false }
  }
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `token` | string | — | Bot token từ @BotFather |
| `proxy` | string | — | URL proxy HTTP/SOCKS5 |
| `api_server` | string | — | URL máy chủ Telegram Bot API tùy chỉnh (ví dụ: `"http://localhost:8081"`) |
| `allow_from` | []string | — | ID người dùng/chat được phép; để trống = cho phép tất cả |
| `dm_policy` | string | `"pairing"` | Truy cập DM: `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `"pairing"` | Truy cập nhóm: `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | bool | `true` | Yêu cầu đề cập @bot trong nhóm |
| `history_limit` | int | `200` | Số tin nhắn nhóm đang chờ tối đa cho ngữ cảnh; `0` = dùng giá trị mặc định |
| `dm_stream` | bool | `false` | Phản hồi streaming trong DM |
| `group_stream` | bool | `false` | Phản hồi streaming trong nhóm |
| `draft_transport` | bool | `true` | Dùng `sendMessageDraft` cho DM streaming (xem trước ẩn — không thông báo mỗi lần chỉnh sửa) |
| `reasoning_stream` | bool | `true` | Hiển thị reasoning như tin nhắn riêng khi provider phát ra thinking events |
| `reaction_level` | string | `"off"` | Reaction emoji: `"off"`, `"minimal"`, `"full"` |
| `media_max_bytes` | int | `20971520` | Kích thước file media tối đa (mặc định 20 MB) |
| `link_preview` | bool | `true` | Hiển thị xem trước liên kết |
| `block_reply` | bool | — | Ghi đè `block_reply` của gateway cho kênh này (không đặt = kế thừa) |
| `stt_*` | — | — | Cấu hình chuyển giọng nói thành văn bản (proxy URL, API key, tenant, timeout) |
| `voice_agent_id` | string | — | Agent xử lý tin nhắn thoại |
| `groups` | map | — | Ghi đè theo nhóm, khóa theo chat ID |

### Discord

```jsonc
"discord": {
  "enabled": true,
  // token: nhập khi bạn tạo kênh
  "allow_from": [],
  "dm_policy": "open",
  "group_policy": "open",
  "require_mention": true,
  "history_limit": 200,
  "block_reply": false,
  "media_max_bytes": 26214400,
  "stt_api_key": "",
  "stt_timeout_seconds": 30,
  "voice_agent_id": ""
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `token` | string | — | Token Discord bot |
| `allow_from` | []string | — | ID người dùng được phép |
| `dm_policy` | string | `"pairing"` | Chính sách DM: `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `"pairing"` | Chính sách server/kênh |
| `require_mention` | bool | `true` | Yêu cầu @mention trong kênh |
| `history_limit` | int | `200` | Số tin nhắn nhóm đang chờ tối đa cho ngữ cảnh; `0` = dùng giá trị mặc định |
| `media_max_bytes` | int | `26214400` | Kích thước media tối đa (mặc định 25 MB) |
| `block_reply` | bool | — | Ghi đè `block_reply` của gateway cho kênh này (không đặt = kế thừa) |
| `stt_*` | — | — | Cấu hình chuyển giọng nói thành văn bản |
| `voice_agent_id` | string | — | Agent cho tin nhắn thoại |

### Slack

```jsonc
"slack": {
  "enabled": true,
  // tokens: nhập khi bạn tạo kênh
  "allow_from": [],
  "dm_policy": "pairing",
  "group_policy": "open",
  "require_mention": true,
  "history_limit": 200,
  "dm_stream": false,
  "group_stream": false,
  "native_stream": false,
  "reaction_level": "minimal",
  "block_reply": false,
  "debounce_delay": 300,
  "thread_ttl": 24,
  "media_max_bytes": 20971520
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `bot_token` | string | — | Bot OAuth token (`xoxb-...`) |
| `app_token` | string | — | App-level token cho Socket Mode (`xapp-...`) |
| `user_token` | string | — | User OAuth token (`xoxp-...`) |
| `allow_from` | []string | — | ID người dùng được phép |
| `dm_policy` | string | `"pairing"` | Chính sách truy cập DM |
| `group_policy` | string | `"pairing"` | Chính sách truy cập kênh |
| `require_mention` | bool | `true` | Yêu cầu @mention trong kênh |
| `native_stream` | bool | `false` | Dùng Slack native streaming API |
| `debounce_delay` | int | `300` | Debounce tin nhắn tính bằng millisecond |
| `thread_ttl` | int | `24` | Số giờ duy trì ngữ cảnh thread; `0` = vô hiệu hóa (luôn yêu cầu @mention) |
| `media_max_bytes` | int | `20971520` | Kích thước media tối đa (mặc định 20 MB) |

### WhatsApp

```jsonc
"whatsapp": {
  "enabled": true,
  "allow_from": [],
  "dm_policy": "pairing",
  "group_policy": "pairing",
  "require_mention": false,
  "history_limit": 200,
  "block_reply": false
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `allow_from` | []string | — | Số điện thoại/JID được phép |
| `dm_policy` | string | `"pairing"` | Chính sách truy cập DM |
| `group_policy` | string | `"pairing"` | Chính sách truy cập nhóm |
| `require_mention` | bool | `false` | Chỉ trả lời trong nhóm khi được @mention |
| `history_limit` | int | `200` | Số tin nhắn nhóm đang chờ tối đa cho ngữ cảnh; `0` = dùng giá trị mặc định |
| `block_reply` | bool | — | Ghi đè `block_reply` của gateway cho kênh này (không đặt = kế thừa) |

### Zalo

```jsonc
"zalo": {
  "enabled": true,
  // token: nhập khi bạn tạo kênh
  "allow_from": [],
  "dm_policy": "pairing",
  "webhook_url": "https://example.com/zalo/webhook",
  "webhook_secret": "your-webhook-secret",
  "media_max_mb": 5,
  "block_reply": false
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `token` | string | — | Access token Zalo OA |
| `allow_from` | []string | — | ID người dùng được phép |
| `dm_policy` | string | `"pairing"` | Chính sách truy cập DM |
| `webhook_url` | string | — | URL webhook công khai cho callback Zalo |
| `webhook_secret` | string | — | Secret chữ ký webhook |
| `media_max_mb` | int | `5` | Kích thước media tối đa (MB) |
| `block_reply` | bool | — | Ghi đè `block_reply` của gateway cho kênh này (không đặt = kế thừa) |

### Zalo Personal

```jsonc
"zalo_personal": {
  "enabled": true,
  "allow_from": ["1234567890"],
  "dm_policy": "allowlist",
  "group_policy": "allowlist",
  "require_mention": true,
  "history_limit": 200,
  "credentials_path": "./zalo-creds.json",
  "block_reply": false
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `allow_from` | []string | — | ID người dùng được phép |
| `dm_policy` | string | `"allowlist"` | Chính sách truy cập DM |
| `group_policy` | string | `"allowlist"` | Chính sách truy cập nhóm |
| `require_mention` | bool | `true` | Yêu cầu mention trong nhóm |
| `history_limit` | int | `200` | Số tin nhắn nhóm đang chờ tối đa cho ngữ cảnh; `0` = dùng giá trị mặc định |
| `credentials_path` | string | — | Đường dẫn đến file thông tin xác thực phiên Zalo |
| `block_reply` | bool | — | Ghi đè `block_reply` của gateway cho kênh này (không đặt = kế thừa) |

### Larksuite

Khóa JSON: `"feishu"`

```jsonc
"feishu": {
  "enabled": true,
  // credentials: nhập khi bạn tạo kênh
  "domain": "lark",
  "connection_mode": "websocket",
  "webhook_port": 3000,
  "webhook_path": "/feishu/events",
  "allow_from": [],
  "dm_policy": "pairing",
  "group_policy": "open",
  "group_allow_from": [],
  "require_mention": true,
  "topic_session_mode": "disabled",
  "text_chunk_limit": 4000,
  "media_max_mb": 30,
  "render_mode": "auto",
  "streaming": true,
  "reaction_level": "minimal",
  "history_limit": 200,
  "block_reply": false,
  "stt_api_key": "",
  "stt_timeout_seconds": 30,
  "voice_agent_id": ""
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `app_id` / `app_secret` | string | — | Thông tin xác thực ứng dụng Larksuite |
| `encrypt_key` | string | — | Khóa mã hóa sự kiện |
| `verification_token` | string | — | Token xác minh webhook |
| `domain` | string | `"lark"` | `"lark"`, `"feishu"`, hoặc URL base tùy chỉnh |
| `connection_mode` | string | `"websocket"` | `"websocket"` hoặc `"webhook"` |
| `webhook_port` | int | `3000` | Cổng cho chế độ webhook |
| `webhook_path` | string | `"/feishu/events"` | Đường dẫn cho các sự kiện webhook |
| `group_allow_from` | []string | — | ID nhóm được phép |
| `topic_session_mode` | string | `"disabled"` | Xử lý phiên thread/topic |
| `text_chunk_limit` | int | `4000` | Số ký tự tối đa mỗi khối tin nhắn |
| `render_mode` | string | `"auto"` | Hiển thị tin nhắn: `"auto"`, `"raw"`, `"card"` |
| `streaming` | bool | `true` | Bật phản hồi streaming |
| `media_max_mb` | int | `30` | Kích thước media tối đa (MB) |

### Pending Compaction

Tự động nén lịch sử kênh dài.

```jsonc
"channels": {
  "pending_compaction": {
    "threshold": 200,
    "keep_recent": 40,
    "max_tokens": 4096,
    "provider": "openrouter",
    "model": "anthropic/claude-haiku-4-5-20251001"
  }
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `threshold` | int | `200` | Nén khi tin nhắn đang chờ vượt quá số này |
| `keep_recent` | int | `40` | Luôn giữ số tin nhắn gần nhất này |
| `max_tokens` | int | `4096` | Token tối đa cho bản tóm tắt nén |
| `provider` | string | — | Nhà cung cấp cho lần gọi LLM nén |
| `model` | string | — | Model cho lần gọi LLM nén |

## Tools

```jsonc
"tools": {
  "profile": "coding",
  "allow": ["bash", "read_file"],
  "deny": ["web_search"],
  "alsoAllow": ["special_tool"],
  "rate_limit_per_hour": 150,
  "scrub_credentials": true,
  "execApproval": {
    "security": "allowlist",
    "ask": "on-miss"
  },
  "web_fetch": {
    "policy": "allow_all",
    "allowed_domains": [],
    "blocked_domains": []
  },
  "browser": { "enabled": true, "headless": true },
  "byProvider": {
    "anthropic": { "profile": "full" }
  },
  "mcp_servers": {
    "filesystem": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"],
      "enabled": true,
      "tool_prefix": "fs_",
      "timeout_sec": 60
    },
    "remote-api": {
      "transport": "streamable-http",
      "url": "https://api.example.com/mcp",
      "headers": { "Authorization": "Bearer your-mcp-api-key" },
      "enabled": true
    }
  }
}
```

**Các trường chính sách công cụ:**

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `profile` | string | — | Preset công cụ: `"minimal"`, `"coding"`, `"messaging"`, `"full"` |
| `allow` | []string | — | ID công cụ được phép rõ ràng |
| `deny` | []string | — | ID công cụ bị từ chối rõ ràng |
| `alsoAllow` | []string | — | Thêm công cụ trên profile hiện tại |
| `rate_limit_per_hour` | int | `150` | Số lần gọi công cụ tối đa mỗi giờ, đếm theo phiên (`0` = vô hiệu hóa) |
| `scrub_credentials` | bool | `true` | Che giấu thông tin xác thực trong đầu ra công cụ |

**Chính sách web fetch (`tools.web_fetch`):**

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| `policy` | string | `"allow_all"` hoặc `"allowlist"` |
| `allowed_domains` | []string | Các domain được phép khi policy là `"allowlist"` |
| `blocked_domains` | []string | Các domain luôn bị chặn |

Nhà cung cấp tìm kiếm web không được cấu hình trong `config.json`. Hãy đặt thứ tự và API key của chúng trong dashboard, ở phần cài đặt của công cụ `web_search`.

**Các trường máy chủ MCP (`tools.mcp_servers.*`):**

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `transport` | string | — | `"stdio"`, `"sse"`, `"streamable-http"` |
| `command` | string | — | Tệp thực thi cho transport stdio |
| `args` | []string | — | Tham số cho lệnh stdio |
| `env` | map | — | Biến môi trường cho tiến trình stdio |
| `url` | string | — | URL cho transport SSE/HTTP |
| `headers` | map | — | HTTP headers, gửi đi đúng như đã viết. `env:NAME` chỉ hoạt động với một vài biến không bí mật như `HOME` hoặc `LANG`; với bất kỳ tên nào khác, máy chủ sẽ bị bỏ qua |
| `enabled` | bool | `true` | Bật/tắt máy chủ này |
| `tool_prefix` | string | — | Tiền tố thêm vào tất cả công cụ từ máy chủ này |
| `timeout_sec` | int | `60` | Timeout yêu cầu |

**Chính sách công cụ theo agent/theo nhà cung cấp** hỗ trợ các trường tương tự cộng thêm:

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| `toolCallPrefix` | string | Tiền tố cần loại bỏ khỏi tên tool call của model (theo agent) |
| `wait` | object | Giới hạn `{ "min_ms": 0, "max_ms": 0 }` cho công cụ `wait` (theo agent) |

## Exec Approval

Kiểm soát bảo mật thực thi code:

**`security`** — Các lệnh được phép:

| Giá trị | Hành vi |
|---------|---------|
| `deny` | Chặn tất cả lệnh shell |
| `allowlist` | Chỉ thực thi các lệnh trong allowlist |
| `full` | Cho phép tất cả lệnh shell |

**`ask`** — Khi nào yêu cầu phê duyệt:

| Giá trị | Hành vi |
|---------|---------|
| `off` | Không bao giờ hỏi, tự động phê duyệt dựa trên mức bảo mật |
| `on-miss` | Hỏi khi lệnh không có trong allowlist |
| `always` | Hỏi cho mỗi lệnh |

```jsonc
// Hạn chế: chỉ lệnh trong allowlist, hỏi cho các lệnh khác
"execApproval": { "security": "allowlist", "ask": "on-miss" }

// Thoải mái: cho phép tất cả, không bao giờ hỏi
"execApproval": { "security": "full", "ask": "off" }

// Khóa chặt: chặn tất cả thực thi
"execApproval": { "security": "deny", "ask": "off" }
```

| Tình huống | Cấu hình khuyến nghị |
|-----------|---------------------|
| Học tập / Cục bộ | `"security": "allowlist", "ask": "on-miss"` |
| Sử dụng cá nhân | `"security": "full", "ask": "always"` |
| Production | `"security": "deny", "ask": "off"` |
| Thử nghiệm | `"security": "full", "ask": "off"` |

## TTS

Chuyển văn bản thành giọng nói cho đầu ra thoại trên các kênh được hỗ trợ. Hãy giữ API key trong biến môi trường (`GOCLAW_TTS_OPENAI_API_KEY`, `GOCLAW_TTS_ELEVENLABS_API_KEY`, `GOCLAW_TTS_MINIMAX_API_KEY`) hoặc đặt chúng trong dashboard.

```jsonc
"tts": {
  "provider": "openai",
  "auto": "off",
  "mode": "final",
  "max_length": 1500,
  "timeout_ms": 30000,
  "openai": {
    "api_base": "",
    "model": "gpt-4o-mini-tts",
    "voice": "alloy"
  },
  "elevenlabs": {
    "base_url": "",
    "voice_id": "",
    "model_id": "eleven_multilingual_v2"
  },
  "edge": {
    "voice": "en-US-MichelleNeural",
    "rate": ""
  },
  "minimax": {
    "group_id": "",
    "api_base": "",
    "model": "speech-02-hd",
    "voice_id": "Wise_Woman"
  },
  "gemini": {
    "api_base": "",
    "voice": "Kore",
    "model": "gemini-3.1-flash-tts-preview"
  }
}
```

Edge TTS không cần API key và luôn khả dụng.

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `provider` | string | — | Nhà cung cấp TTS đang hoạt động: `"openai"`, `"elevenlabs"`, `"edge"`, `"minimax"`, `"gemini"` |
| `auto` | string | `"off"` | Chế độ tự động phát: `"off"`, `"always"`, `"inbound"`, `"tagged"` |
| `mode` | string | `"final"` | Phát phản hồi `"final"` hoặc tất cả `"all"` khối |
| `max_length` | int | `1500` | Số ký tự tối đa mỗi yêu cầu TTS |
| `timeout_ms` | int | `30000` | Timeout yêu cầu TTS (ms) |

## Sessions

Phạm vi phiên là cố định: mỗi người gửi có phiên riêng, và tin nhắn trực tiếp được tách theo kênh và peer. Các cài đặt bên dưới đã lỗi thời (deprecated); giá trị khác bị bỏ qua kèm cảnh báo khi khởi động.

```jsonc
"sessions": {
  "scope": "per-sender",
  "dm_scope": "per-channel-peer"
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `scope` | string | `"per-sender"` | Luôn là `"per-sender"` |
| `dm_scope` | string | `"per-channel-peer"` | Luôn là `"per-channel-peer"` |

> **Lưu ý:** Phiên được lưu trong cơ sở dữ liệu đặt bởi `GOCLAW_POSTGRES_DSN`, không phải bằng trường trong config.json. Redis (`GOCLAW_REDIS_DSN`) chỉ là cache tùy chọn.

## Cron

Cài đặt cho các tác vụ theo lịch kích hoạt hành động agent. Bản thân các tác vụ được lưu trong cơ sở dữ liệu: hãy tạo chúng trong dashboard hoặc yêu cầu một agent lên lịch.

```jsonc
"cron": {
  "default_timezone": "America/New_York",
  "job_timeout": "10m"
}
```

**Các trường cron:**

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `default_timezone` | string | — | Múi giờ IANA cho biểu thức cron (ví dụ: `"America/New_York"`) |
| `job_timeout` | string | `"10m"` | Thời lượng tối đa của một lần chạy tác vụ |

Tác vụ thất bại được thử lại tối đa 3 lần, với backoff bắt đầu từ 2 giây và tối đa 30 giây. Các trường `max_retries`, `retry_base_delay` và `retry_max_delay` được chấp nhận nhưng không thay đổi hành vi này.

## Bindings

Định tuyến các kênh/peer cụ thể đến các agent cụ thể.

```jsonc
"bindings": [
  {
    "agentId": "code-helper",
    "match": {
      "channel": "telegram",
      "accountId": "",
      "peer": { "kind": "direct", "id": "123456789" }
    }
  },
  {
    "agentId": "support-bot",
    "match": {
      "channel": "discord",
      "guildId": "987654321"
    }
  }
]
```

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| `agentId` | string | Key của agent đích |
| `match.channel` | string | Tên kênh: `"telegram"`, `"discord"`, `"slack"`, v.v. |
| `match.accountId` | string | ID tài khoản/bot cụ thể (cho cài đặt đa tài khoản) |
| `match.peer.kind` | string | `"direct"` (DM) hoặc `"group"` |
| `match.peer.id` | string | ID người dùng hoặc ID nhóm/chat |
| `match.guildId` | string | ID server Discord |

## Telemetry

Xuất OpenTelemetry cho traces và metrics.

```jsonc
"telemetry": {
  "enabled": false,
  "endpoint": "otel-collector:4317",
  "protocol": "grpc",
  "insecure": true,
  "service_name": "goclaw-gateway",
  "headers": {
    "x-api-key": "your-otel-api-key"
  }
}
```

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `enabled` | bool | `false` | Bật xuất OTLP |
| `endpoint` | string | — | Endpoint collector OTLP dạng `host:port`, không kèm scheme |
| `protocol` | string | `"grpc"` | `"grpc"` hoặc `"http"` |
| `insecure` | bool | `false` | Kết nối không dùng TLS; đặt `true` cho collector dạng plaintext |
| `service_name` | string | `"goclaw-gateway"` | Tên dịch vụ trong traces |
| `headers` | map | — | Headers bổ sung, gửi đi đúng như đã viết |

## Tailscale

Expose GoClaw trên mạng Tailscale bằng tsnet.

```jsonc
"tailscale": {
  "hostname": "goclaw",
  "state_dir": "./data/tailscale",
  "ephemeral": false,
  "enable_tls": true
}
```

> **Lưu ý:** Auth key phải được đặt qua biến môi trường `GOCLAW_TSNET_AUTH_KEY` — không thể đặt trong config.json.

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `hostname` | string | — | Hostname trên Tailnet của bạn |
| `state_dir` | string | — | Thư mục lưu trữ trạng thái Tailscale |
| `ephemeral` | bool | `false` | Đăng ký như node tạm thời (bị xóa khi ngắt kết nối) |
| `enable_tls` | bool | `false` | Bật HTTPS tự động qua Tailscale |

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|--------|----------|
| Không tải được cấu hình | Kiểm tra đường dẫn `GOCLAW_CONFIG`; đảm bảo cú pháp JSON5 hợp lệ |
| Sửa `config.json` không có tác dụng | Khởi động lại gateway. Nếu giá trị đó thuộc nhóm được chuyển vào cơ sở dữ liệu (xem **Tổng quan** ở trên), hãy thay đổi nó trong dashboard |
| Không tìm thấy API key | Đảm bảo biến môi trường đã được export trong phiên shell hiện tại |
| Lỗi hạn mức | Kiểm tra cài đặt `gateway.quota` |
| Sandbox không khởi động | Đảm bảo Docker đang chạy; xác minh khối cấu hình nằm trong `agents.defaults.sandbox` và kiểm tra `image` của nó |
| Máy chủ MCP không kết nối được | Kiểm tra loại `transport`, `command`/`url` và log máy chủ |

## Tiếp theo

- [Web Dashboard Tour](/dashboard-tour) — Cấu hình trực quan thay vì chỉnh sửa JSON
- [Agents Explained](/agents-explained) — Tìm hiểu sâu về cấu hình agent
- [Tools Overview](/tools-overview) — Các tool có sẵn và danh mục

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
