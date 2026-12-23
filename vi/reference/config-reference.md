> Bản dịch từ [English version](/config-reference)

# Config Reference

> Schema đầy đủ của `config.json` — mọi field, type, và giá trị mặc định.

## Tổng quan

GoClaw dùng file config JSON5 (hỗ trợ comments, trailing commas). Đường dẫn file được resolve theo thứ tự:

1. Flag CLI `--config <path>`
2. Biến môi trường `$GOCLAW_CONFIG`
3. `config.json` trong thư mục hiện tại (mặc định)

**Secrets không bao giờ lưu trong `config.json`.** API key, token, và database DSN đặt trong `.env.local` (hoặc biến môi trường). Wizard `onboard` tự động tạo cả hai file.

---

## Cấu trúc top-level

```json
{
  "agents":    { ... },
  "channels":  { ... },
  "providers": { ... },
  "gateway":   { ... },
  "tools":     { ... },
  "skills":    { ... },
  "sessions":  { ... },
  "database":  { ... },
  "tts":       { ... },
  "cron":      { ... },
  "telemetry": { ... },
  "tailscale": { ... },
  "bindings":  [ ... ]
}
```

---

## `agents`

Agent defaults cho toàn gateway và chọn agent mặc định. Bản thân các agent được lưu trong database.

```json
{
  "agents": {
    "defaults": { ... },
    "list": {
      "researcher": { ... }
    }
  }
}
```

### `agents.defaults`

Mỗi bản ghi agent trong database giữ `max_tokens`, `context_window`, `max_tool_iterations`, và loại agent của riêng nó; hãy đặt chúng trên agent trong dashboard. Từ khối này, mọi agent không có cài đặt riêng dùng `contextPruning` và `sandbox`. `compaction` chỉ áp dụng cho agent có bản ghi không chứa cấu hình compaction; agent tạo trong dashboard, bằng CLI, hoặc qua HTTP API có cấu hình riêng, nên hãy thay đổi compaction trên agent. `provider` và `model` được dùng cho agent tạo qua WebSocket mà không chỉ định chúng, cho subagent, và làm fallback cho background worker. Agent luôn chạy với temperature `0.7`.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `workspace` | string | `~/.goclaw/workspace` | Đường dẫn workspace tuyệt đối hoặc có `~` |
| `restrict_to_workspace` | boolean | `true` | Ngăn file tool thoát khỏi workspace. Agent luôn bị giới hạn khi chạy, nên `false` không mở rộng quyền truy cập file cho agent |
| `provider` | string | `anthropic` | Tên LLM provider mặc định |
| `model` | string | `claude-sonnet-4-5-20250929` | Model ID mặc định |
| `max_tokens` | integer | `8192` | Token output tối đa mỗi LLM call |
| `temperature` | float | `0.7` | Sampling temperature |
| `max_tool_iterations` | integer | `30` | Số vòng tool call tối đa mỗi run |
| `max_tool_calls` | integer | `25` | Tổng tool call tối đa mỗi run (0 = không giới hạn) |
| `context_window` | integer | `200000` | Context window của model (tokens) |
| `agent_type` | string | — | Không áp dụng cho agent. Loại được lưu trên bản ghi agent, và agent mới được tạo với loại `predefined` |
| `bootstrapMaxChars` | integer | `20000` | Max chars mỗi bootstrap file trước khi cắt |
| `bootstrapTotalMaxChars` | integer | `24000` | Tổng char budget cho toàn bộ bootstrap files |
| `subagents` | object | xem bên dưới | Giới hạn concurrency subagent |
| `sandbox` | object | `null` | Cấu hình Docker sandbox (xem Sandbox) |
| `memory` | object | `null` | Cấu hình memory system (xem Memory) |
| `compaction` | object | `null` | Cấu hình session compaction (xem Compaction) |
| `contextPruning` | object | bật | Cấu hình context pruning (xem Context Pruning) |

### `agents.defaults.subagents`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `maxConcurrent` | integer | `20` | Max concurrent subagent session trên toàn gateway |
| `maxSpawnDepth` | integer | `1` | Độ sâu lồng nhau tối đa (1–5) |
| `maxChildrenPerAgent` | integer | `5` | Max subagent mỗi parent (1–20) |
| `archiveAfterMinutes` | integer | `60` | Tự archive subagent session nhàn rỗi |
| `model` | string | — | Override model cho subagents |

### `agents.defaults.memory`

`embedding_provider`, `embedding_model`, và `max_chunk_len` khởi tạo cài đặt embedding của gateway. Các field khác không có tác dụng ở đây: hãy đặt chúng trong cấu hình memory của từng agent (dashboard, hoặc `memory_config` trong agent API).

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `true` | Bật memory (PostgreSQL-backed) |
| `embedding_provider` | string | auto | Tên một provider đã thêm trong dashboard, hoặc `""` để dùng provider đầu tiên có bật embeddings |
| `embedding_model` | string | `text-embedding-3-small` | Embedding model ID |
| `max_results` | integer | `6` | Max kết quả memory search |
| `max_chunk_len` | integer | `1000` | Max chars mỗi memory chunk |
| `vector_weight` | float | `0.7` | Vector weight trong hybrid search |
| `text_weight` | float | `0.3` | FTS weight trong hybrid search |
| `min_score` | float | — | Điểm relevance tối thiểu để trả về (không có ngưỡng nếu chưa đặt) |

### `agents.defaults.compaction`

Compaction kích hoạt khi lịch sử session vượt `maxHistoryShare` của context window.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `reserveTokensFloor` | integer | `0` | Số token giữ lại thêm khỏi history budget, ngoài giới hạn phản hồi |
| `maxHistoryShare` | float | `0.85` | Trigger khi history > tỷ lệ này của context window |
| `keepLastMessages` | integer | `4` | Messages giữ lại sau compaction |
| `memoryFlush` | object | — | Cấu hình memory flush trước compaction |

### `agents.defaults.compaction.memoryFlush`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `true` | Flush memory mỗi khi compaction kích hoạt |
| `prompt` | string | — | User prompt cho flush turn |
| `systemPrompt` | string | — | System prompt cho flush turn |

### `agents.defaults.contextPruning`

Cắt bỏ tool result cũ để giải phóng context space. Được bật mặc định cho mọi agent và provider; đặt `mode` thành `"off"` để tắt.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `mode` | string | `cache-ttl` | `"off"` hoặc `"cache-ttl"` |
| `keepLastAssistants` | integer | `3` | Bảo vệ N assistant message cuối khỏi bị prune |
| `softTrimRatio` | float | `0.3` | Bắt đầu soft trim ở tỷ lệ này của context window |
| `hardClearRatio` | float | `0.5` | Bắt đầu hard clear ở tỷ lệ này |
| `minPrunableToolChars` | integer | `50000` | Min prunable tool chars trước khi hành động |
| `softTrim.maxChars` | integer | `6000` | Cắt tool result dài hơn ngưỡng này |
| `softTrim.headChars` | integer | `3000` | Giữ N chars đầu của kết quả đã cắt |
| `softTrim.tailChars` | integer | `3000` | Giữ N chars cuối của kết quả đã cắt |
| `hardClear.enabled` | boolean | `true` | Thay thế tool result cũ bằng placeholder |
| `hardClear.placeholder` | string | `[Old tool result content cleared]` | Text thay thế |

### `agents.defaults.sandbox`

Code sandbox dựa trên Docker. Cần Docker và build với sandbox support.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `mode` | string | `off` | `"off"`, `"non-main"`, hoặc `"all"`. `"non-main"` và `"all"` đều sandbox mọi agent |
| `image` | string | `goclaw-sandbox:bookworm-slim` | Docker image |
| `workspace_access` | string | `rw` | `"none"`, `"ro"`, `"rw"` |
| `scope` | string | `session` | `"session"`, `"agent"`, hoặc `"shared"`. Với mọi giá trị, mỗi session đều có container riêng |
| `memory_mb` | integer | `512` | Giới hạn memory (MB) |
| `cpus` | float | `1.0` | Giới hạn CPU |
| `timeout_sec` | integer | `300` | Timeout thực thi (giây) |
| `network_enabled` | boolean | `false` | Bật truy cập mạng container |
| `read_only_root` | boolean | `true` | Root filesystem chỉ đọc |
| `setup_command` | string | — | Lệnh chạy một lần sau khi tạo container |
| `user` | string | — | Container user (ví dụ `"1000:1000"`, `"nobody"`) |
| `tmpfs_size_mb` | integer | `0` | Kích thước tmpfs (MB) (0 = mặc định Docker) |
| `max_output_bytes` | integer | `1048576` | Max output capture (mặc định 1 MB) |
| `idle_hours` | integer | `24` | Prune container nhàn rỗi > N giờ |
| `max_age_days` | integer | `7` | Prune container cũ hơn N ngày |
| `prune_interval_min` | integer | `5` | Khoảng kiểm tra prune (phút) |

### `agents.defaults` — Evolution

Cài đặt evolution của agent lưu trong các cột riêng trên bản ghi agent (đặt qua dashboard, hoặc dưới dạng field cấp cao nhất trong agent API) thay vì trong `config.json`. Ghi lại ở đây để tham khảo.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `self_evolve` | boolean | `false` | Cho phép agent tự viết lại `SOUL.md` của mình (style/tone evolution). Chỉ hoạt động với agent `predefined` có quyền ghi context files cấp agent |
| `skill_evolve` | boolean | `false` | Bật tool `skill_manage` — agent có thể tạo, patch và xóa skill trong các run |
| `skill_nudge_interval` | integer | `15` | Số tool call tối thiểu trước khi skill nudge prompt kích hoạt (`0` = dùng mặc định; để dừng nudge, hãy tắt `skill_evolve`). Khuyến khích tạo skill sau các run phức tạp |

### `agents.list`

Chọn agent mặc định, là agent xử lý các tin nhắn chưa gắn với agent nào và không khớp binding nào. Các entry không tạo hay cấu hình agent: hãy tạo agent trong dashboard hoặc bằng `goclaw agent add`, và đặt model, tool, skill, workspace, và sandbox trên chính agent đó.

```json
{
  "agents": {
    "list": {
      "researcher": {
        "default": true
      }
    }
  }
}
```

Key của entry là key của một agent đã có trong database.

| Field | Type | Mô tả |
|-------|------|-------|
| `displayName` | string | Trên entry có key `default`: tên bot dùng trong tin nhắn pairing "access approved" |
| `provider` | string | Trên entry có key `default`: provider mặc định cho subagent |
| `model` | string | Trên entry có key `default`: model mặc định cho subagent |
| `max_tool_calls` | integer | Override giới hạn tổng tool call |
| `default` | boolean | Đánh dấu là agent mặc định. Nếu không có entry nào được đánh dấu, agent có key `default` sẽ được dùng |

---

## `channels`

Cài đặt messaging channel. Các channel chạy từ channel instance lưu trong database: hãy tạo chúng, kèm token, trong dashboard hoặc bằng `goclaw channels add`. Gateway không khởi động channel từ phần này của `config.json` hay từ biến token như `GOCLAW_TELEGRAM_TOKEN`. Các bảng bên dưới liệt kê cài đặt của từng loại channel và giá trị mặc định; hãy đặt chúng trên channel instance, với những cài đặt có trong dashboard. Gateway vẫn đọc `channels.pending_compaction` và các cài đặt proxy `stt_*` từ `config.json`.

### `channels.telegram`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật Telegram channel |
| `token` | string | — | Bot token (để trong env) |
| `proxy` | string | — | HTTP proxy URL |
| `allow_from` | string[] | — | Allowlist user ID |
| `dm_policy` | string | `pairing` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Yêu cầu @bot mention trong group |
| `history_limit` | integer | `200` | Max group message đang chờ cho context (`0` = dùng mặc định) |
| `dm_stream` | boolean | `false` | Progressive streaming cho DM |
| `group_stream` | boolean | `false` | Progressive streaming cho group |
| `draft_transport` | boolean | `true` | Dùng draft message API cho DM streaming (preview ẩn, không gửi thông báo mỗi lần sửa) |
| `reasoning_stream` | boolean | `true` | Hiển thị extended thinking thành message riêng khi provider emit thinking event |
| `reaction_level` | string | `off` | `"off"`, `"minimal"`, `"full"` — emoji reaction status |
| `media_max_bytes` | integer | `20971520` | Max kích thước tải media (mặc định 20 MB) |
| `link_preview` | boolean | `true` | Bật URL preview |
| `force_ipv4` | boolean | `false` | Buộc dùng IPv4 cho tất cả Telegram API request (dùng khi routing IPv6 bị lỗi) |
| `stt_proxy_url` | string | — | URL proxy speech-to-text cho voice message |
| `voice_agent_id` | string | — | Route voice message đến agent này |
| `groups` | object | — | Per-group overrides theo chat ID |

### `channels.discord`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật Discord channel |
| `token` | string | — | Bot token (để trong env) |
| `dm_policy` | string | `pairing` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Yêu cầu @bot mention |
| `history_limit` | integer | `200` | Max message đang chờ cho context (`0` = dùng mặc định) |

### `channels.zalo`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật Zalo OA channel |
| `token` | string | — | Zalo OA access token |
| `dm_policy` | string | `pairing` | `"pairing"`, `"open"`, `"disabled"` |

### `channels.feishu`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật Feishu/Lark channel |
| `app_id` | string | — | App ID |
| `app_secret` | string | — | App secret (để trong env) |
| `domain` | string | `lark` | `"lark"` (quốc tế) hoặc `"feishu"` (Trung Quốc) |
| `connection_mode` | string | `websocket` | `"websocket"` hoặc `"webhook"` |
| `encrypt_key` | string | — | Encryption key cho event |
| `verification_token` | string | — | Verification token cho event |

### `channels.whatsapp`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật WhatsApp channel |
| `allow_from` | string[] | — | Danh sách trắng user/group JID |
| `dm_policy` | string | `"pairing"` | `"pairing"`, `"open"`, `"allowlist"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `false` | Chỉ trả lời trong nhóm khi được @mention |
| `history_limit` | int | `200` | Số tin nhắn nhóm tối đa cho ngữ cảnh (`0` = dùng mặc định) |
| `block_reply` | boolean | — | Ghi đè gateway block_reply (nil=kế thừa) |

### `channels.slack`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật Slack channel |
| `bot_token` | string | — | Bot User OAuth Token (`xoxb-...`) |
| `app_token` | string | — | App-Level Token cho Socket Mode (`xapp-...`) |
| `user_token` | string | — | User OAuth Token tùy chọn (`xoxp-...`) cho custom bot identity |
| `allow_from` | string[] | — | Allowlist user ID |
| `dm_policy` | string | `pairing` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `pairing` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Yêu cầu @bot mention trong channel |
| `history_limit` | integer | `200` | Max message đang chờ cho context (`0` = dùng mặc định) |
| `dm_stream` | boolean | `false` | Progressive streaming cho DM |
| `group_stream` | boolean | `false` | Progressive streaming cho group |
| `native_stream` | boolean | `false` | Dùng Slack ChatStreamer API nếu có |
| `reaction_level` | string | `off` | `"off"`, `"minimal"`, `"full"` — emoji reaction status |
| `block_reply` | boolean | — | Override gateway `block_reply` (không đặt = kế thừa) |
| `debounce_delay` | integer | `300` | Thời gian chờ (ms) trước khi xử lý tin nhắn nhanh liên tiếp (0 = tắt) |
| `thread_ttl` | integer | `24` | Số giờ trước khi thread participation hết hạn (0 = luôn yêu cầu @mention) |
| `media_max_bytes` | integer | `20971520` | Max kích thước tải file (mặc định 20 MB) |

### `channels.zalo_personal`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật Zalo Personal channel |
| `allow_from` | string[] | — | Allowlist user ID |
| `dm_policy` | string | `allowlist` | `"pairing"`, `"allowlist"`, `"open"`, `"disabled"` |
| `group_policy` | string | `allowlist` | `"open"`, `"pairing"`, `"allowlist"`, `"disabled"` |
| `require_mention` | boolean | `true` | Yêu cầu @bot mention trong group |
| `history_limit` | integer | `200` | Max group message đang chờ cho context (`0` = dùng mặc định) |
| `credentials_path` | string | — | Đường dẫn đến file JSON cookies đã lưu |
| `block_reply` | boolean | — | Override gateway `block_reply` (không đặt = kế thừa) |

### `channels.pending_compaction`

Khi group tích lũy nhiều hơn `threshold` tin nhắn đang chờ, các tin nhắn cũ sẽ được LLM tóm tắt trước khi gửi đến agent, giữ lại `keep_recent` tin nhắn gần nhất ở dạng nguyên bản.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `threshold` | integer | `200` | Kích hoạt compaction khi số tin nhắn đang chờ vượt ngưỡng này |
| `keep_recent` | integer | `40` | Số tin nhắn gần nhất giữ nguyên sau compaction |
| `max_tokens` | integer | `4096` | Max output token cho LLM khi tóm tắt |
| `provider` | string | — | LLM provider cho tóm tắt (trống = dùng provider của agent) |
| `model` | string | — | Model cho tóm tắt (trống = dùng model của agent) |

---

## `gateway`

Hầu hết giá trị ở đây được sao chép vào bảng database `system_configs` khi khởi động (các key đã có ở đó được giữ nguyên), và sau đó giá trị trong database ghi đè `config.json`. Điều này áp dụng cho `rate_limit_rpm`, `max_message_chars`, `injection_action`, `inbound_debounce_ms`, `block_reply`, `tool_status`, `task_recovery_interval_sec`, `background_provider`, và `background_model`, cùng một số key ở các phần khác: provider, model, `context_window`, và `max_tool_iterations` mặc định; cài đặt embedding; `agents.defaults.allowed_paths`; `tools.profile`, `tools.rate_limit_per_hour`, `tools.scrub_credentials`, và `tools.browser.*`; các cài đặt chung `tts.*`; `cron.default_timezone`; và `channels.pending_compaction`. Sau lần khởi động đầu tiên, hãy thay đổi chúng từ dashboard hoặc bằng phương thức RPC `config.patch`.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `host` | string | `0.0.0.0` | Listen host |
| `port` | integer | `18790` | Listen port |
| `token` | string | — | Bearer token để auth (để trong env) |
| `owner_ids` | string[] | — | User ID có quyền admin/owner |
| `allowed_origins` | string[] | `[]` | Các origin WebSocket CORS được phép (trống = cho phép tất cả) |
| `max_message_chars` | integer | `32000` | Độ dài tin nhắn đến tối đa |
| `inbound_debounce_ms` | integer | `0` | Cửa sổ im lặng (ms) gộp các tin nhắn channel/Web Chat đến nhanh từ cùng một người gửi/session. `0` tắt debounce cho text, nhưng tin nhắn có media vẫn tuân theo một ngưỡng media tích hợp sẵn để các đợt nhiều attachment gộp thành một lần chạy. Agent có thể ghi đè qua `agent_config.inbound_debounce_ms` theo từng agent |
| `rate_limit_rpm` | integer | `20` | Rate limit tính bằng request mỗi phút, đếm theo user với WebSocket chat và theo token với HTTP chat API (0 = tắt) |
| `injection_action` | string | `warn` | `"off"`, `"log"`, `"warn"`, `"block"` — phản hồi prompt injection |
| `block_reply` | boolean | `false` | Gửi text trung gian cho user trong quá trình tool đang chạy |
| `tool_status` | boolean | `true` | Hiển thị tên tool trong streaming preview khi tool đang thực thi |
| `task_recovery_interval_sec` | integer | `300` | Khoảng thời gian kiểm tra recovery team task |
| `quota` | object | — | Cấu hình request quota mỗi user |

---

## `tools`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `profile` | string | — | Preset tool profile: `"minimal"`, `"coding"`, `"messaging"`, `"full"` |
| `allow` | string[] | — | Allowlist tool tường minh (tên tool hoặc `"group:xxx"`) |
| `deny` | string[] | — | Denylist tool tường minh |
| `alsoAllow` | string[] | — | Allowlist bổ sung — gộp với profile mà không xóa tool hiện có |
| `byProvider` | object | — | Override tool policy theo provider (key là tên provider) |
| `rate_limit_per_hour` | integer | `150` | Max tool call mỗi session mỗi giờ |
| `scrub_credentials` | boolean | `true` | Scrub secrets khỏi tool output |

### `tools.shellDenyGroups`

Bật hoặc tắt từng deny-group shell ở mức global. Mặc định tất cả các group đều bật (lệnh của chúng bị chặn). Đây là cấu hình runtime-reloadable — thay đổi lưu từ dashboard hoặc bằng `config.patch` được áp dụng ngay mà không cần restart gateway. Per-agent override vẫn có độ ưu tiên cao hơn giá trị global này.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `tools.shellDenyGroups` | `map[string]bool` | `{}` (deny tất cả group) | Override theo tên group: `false` cho phép group, `true` chặn group. Ví dụ: `{"package_install": false}` cho phép các lệnh cài package và vẫn chặn mọi group khác |

**Deny-group phổ biến:**

| Tên group | Loại lệnh bị chặn |
|-----------|-------------------|
| `package_install` | pip, npm, apt, brew, v.v. |
| `env_dump` | printenv, env, export -p, v.v. |

> Xem thêm: [Security Hardening](/deployment/security-hardening) để biết cách kết hợp với per-agent shell policy.

### `tools.commandKeywordAllowlist`

Danh sách các quy tắc có phạm vi cho phép từ vựng sản phẩm/bảo mật xuất hiện trong các tham số nội dung của CLI có credential mà không tắt các deny pattern theo đường dẫn lệnh. Mỗi quy tắc thu hẹp việc bypass về một lệnh cụ thể (và tùy chọn subcommand, vị trí tham số, và từ khóa).

```json
{
  "tools": {
    "commandKeywordAllowlist": [
      {
        "id": "gh-issue-secret",
        "command": "gh",
        "subcommands": ["issue", "create"],
        "keywords": ["password", "token"],
        "reason": "tiêu đề issue bảo mật hợp lệ có nhắc đến credential"
      }
    ]
  }
}
```

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `id` | string | — | Định danh quy tắc tùy chọn |
| `command` | string | — | Lệnh mà quy tắc áp dụng (ví dụ `"gh"`) |
| `subcommands` | string[] | — | Subcommand mà quy tắc giới hạn tới |
| `args` | string[] | — | Giá trị tham số cụ thể mà quy tắc khớp |
| `argPositions` | integer[] | — | Vị trí tham số đếm từ 0 (sau subcommand đã khớp) |
| `keywords` | string[] | — | Từ vựng được phép trong các tham số đã khớp |
| `reason` | string | — | Ghi chú giải thích lý do tồn tại bypass này |
| `enabled` | boolean | `true` | Đặt `false` để tắt quy tắc (bỏ qua = bật) |

---

### `tools.web_search`

Tìm kiếm web không được cấu hình trong `config.json`. Cài đặt của nó thuộc về built-in tool `web_search` và được lưu trong database: một cài đặt global, và một override tenant tùy chọn được ưu tiên hơn. Hãy sửa chúng trong dashboard, hoặc bằng `PUT /v1/tools/builtin/web_search` (global) và `PUT /v1/tools/builtin/web_search/tenant-config` (tenant).

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `provider_order` | string[] | — | Danh sách provider tìm kiếm theo thứ tự ưu tiên. GoClaw thử từng provider theo thứ tự và fallback sang cái tiếp theo khi thất bại. Ví dụ: `["exa", "tavily", "brave", "duckduckgo"]` |
| `<provider>.enabled` | boolean | `true` | Đặt `false` để bỏ qua `exa`, `tavily`, hoặc `brave` |
| `<provider>.max_results` | integer | `5` | Max kết quả tìm kiếm từ provider đó |
| `<provider>.api_key` | string | — | API key cho `exa`, `tavily`, hoặc `brave`. Được chuyển sang bảng `config_secrets` khi lưu cài đặt |

**Các provider khả dụng:**

| Provider | Cần API key | Ghi chú |
|----------|------------|---------|
| `exa` | Có | Exa AI neural search |
| `tavily` | Có | Tavily search API |
| `brave` | Có | Brave Search API |
| `duckduckgo` | Không | Fallback miễn phí, luôn là lựa chọn cuối cùng |

> **DuckDuckGo fallback:** `duckduckgo` luôn được thử cuối cùng nếu không có provider nào khác trong `provider_order` thành công, kể cả khi không liệt kê tường minh. DuckDuckGo không cần API key.

### `tools.web_fetch`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `policy` | string | `allow_all` | `"allow_all"` hoặc `"allowlist"` (chỉ các domain trong `allowed_domains`) |
| `allowed_domains` | string[] | — | Domain được phép khi `policy` là `"allowlist"`, ví dụ `["github.com", "*.example.com"]` |
| `blocked_domains` | string[] | — | Domain luôn bị chặn, bất kể policy |

### `tools.browser`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `true` | Bật browser automation tool |
| `headless` | boolean | `true` | Chạy browser ở headless mode |
| `remote_url` | string | — | Kết nối remote browser (Chrome DevTools Protocol URL) |

### `tools.execApproval`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `security` | string | `full` | `"deny"`, `"allowlist"` (dùng các pattern trong `allowlist`), hoặc `"full"` |
| `ask` | string | `off` | `"off"`, `"on-miss"` (hỏi khi lệnh không có trong allowlist), hoặc `"always"` |
| `allowlist` | string[] | — | Glob pattern cho các lệnh được phép |

### `tools.mcp_servers`

Object chứa các MCP server config, với key là tên server duy nhất (ví dụ `{"filesystem": { ... }}`). Mỗi entry:

| Field | Type | Mô tả |
|-------|------|-------|
| `transport` | string | `"stdio"`, `"sse"`, `"streamable-http"` |
| `command` | string | Stdio: lệnh để spawn |
| `args` | string[] | Stdio: tham số lệnh |
| `url` | string | SSE/HTTP: server URL |
| `headers` | object | SSE/HTTP: HTTP headers bổ sung, gửi đi đúng như đã viết |
| `env` | object | Stdio: biến môi trường bổ sung |
| `tool_prefix` | string | Prefix tùy chọn cho tên tool |
| `timeout_sec` | integer | Request timeout (mặc định 60) |
| `enabled` | boolean | Bật/tắt server |

---

## `skills`

Cấu hình hệ thống lưu trữ skill.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `storage_dir` | string | `{dataDir}/skills-store/` | Không được áp dụng: nội dung skill luôn được lưu trong `{dataDir}/skills-store/` |
| `max_upload_size_mb` | integer | `20` | Giới hạn upload ZIP mỗi skill theo MB. Bị kẹp trong khoảng 1–500; giá trị ngoài khoảng sẽ về biên gần nhất. Cũng có thể đặt qua `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` hoặc khóa system config `skills.max_upload_size_mb` |

### `skills.slash_commands`

Kiểm soát việc kích hoạt skill bằng slash-command tường minh.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | — | Bật kích hoạt skill bằng slash-command |
| `suggest_not_found` | boolean | — | Gợi ý skill tương tự khi slash command không khớp |
| `partial_matching` | boolean | `false` | Khớp skill theo tên lệnh một phần |
| `prefix` | string | `/` | Tiền tố slash-command |

---

## `providers`

Cấu hình provider tĩnh. Với hầu hết provider, API key cũng có thể đặt qua biến môi trường (ví dụ: `GOCLAW_OPENAI_API_KEY`) — xem [Environment Variables](/env-vars). Novita không có biến môi trường: hãy đặt key ở đây hoặc thêm provider trong dashboard.

### `providers.novita`

Novita AI — endpoint tương thích OpenAI.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `api_key` | string | — | API key Novita AI |
| `api_base` | string | `https://api.novita.ai/openai` | URL API base |

```json
{
  "providers": {
    "novita": {
      "api_key": "your-novita-api-key"
    }
  }
}
```

---

## `sessions`

Phạm vi session là cố định. Các cài đặt này đã lỗi thời (deprecated); giá trị khác bị bỏ qua kèm cảnh báo khi khởi động.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `scope` | string | `per-sender` | Luôn là `"per-sender"` (mỗi user có session riêng) |
| `dm_scope` | string | `per-channel-peer` | Luôn là `"per-channel-peer"` (tin nhắn trực tiếp được tách theo channel và peer) |

### Concurrency queue per-session

Mỗi session chạy qua một per-session queue, giới hạn số agent run có thể chạy đồng thời cho một session. Giới hạn cho tin nhắn channel là cố định và không thể cấu hình:

| Session | Số run đồng thời tối đa |
|---------|-----------------------|
| DM | `1` (tuần tự, không overlap) |
| Group | `3` (nhiều thành viên có thể chat cùng lúc) |

---

## `tts`

Cấu hình text-to-speech. Chọn provider và tùy chọn bật auto-TTS.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `provider` | string | — | TTS provider: `"openai"`, `"elevenlabs"`, `"edge"`, `"minimax"`, `"gemini"` |
| `auto` | string | `off` | Khi nào tự phát âm: `"off"`, `"always"`, `"inbound"` (chỉ khi nhận voice), `"tagged"` |
| `mode` | string | `final` | Phát âm phần nào: `"final"` (chỉ reply hoàn chỉnh) hoặc `"all"` (mỗi chunk stream) |
| `max_length` | integer | `1500` | Độ dài text tối đa trước khi cắt |
| `timeout_ms` | integer | `30000` | Timeout TTS API (milliseconds) |

### `tts.openai`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `api_key` | string | — | OpenAI API key (để trong env: `GOCLAW_TTS_OPENAI_API_KEY`) |
| `api_base` | string | — | URL endpoint tùy chỉnh |
| `model` | string | `gpt-4o-mini-tts` | TTS model |
| `voice` | string | `alloy` | Tên giọng đọc |

### `tts.elevenlabs`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `api_key` | string | — | ElevenLabs API key (để trong env: `GOCLAW_TTS_ELEVENLABS_API_KEY`) |
| `base_url` | string | — | Base URL tùy chỉnh |
| `voice_id` | string | `pMsXgVXv3BLzUgSXRplE` | Voice ID |
| `model_id` | string | `eleven_multilingual_v2` | Model ID |

### `tts.edge`

Microsoft Edge TTS — miễn phí, không cần API key, và luôn khả dụng.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `voice` | string | `en-US-MichelleNeural` | Tên giọng đọc (tương thích SSML) |
| `rate` | string | `+0%` | Điều chỉnh tốc độ nói (ví dụ `"+10%"`, `"-5%"`) |

### `tts.minimax`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `api_key` | string | — | MiniMax API key (để trong env: `GOCLAW_TTS_MINIMAX_API_KEY`) |
| `group_id` | string | — | MiniMax GroupId (bắt buộc; để trong env: `GOCLAW_TTS_MINIMAX_GROUP_ID`) |
| `api_base` | string | `https://api.minimax.io/v1` | Base URL API |
| `model` | string | `speech-02-hd` | TTS model |
| `voice_id` | string | `Wise_Woman` | Voice ID |

### `tts.gemini`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `api_key` | string | — | Google Gemini API key |
| `api_base` | string | — | URL endpoint tùy chỉnh |
| `voice` | string | `Kore` | Tên giọng đọc |
| `model` | string | `gemini-3.1-flash-tts-preview` | TTS model |
| `speakers` | string | — | Danh sách speaker mã hóa JSON cho output nhiều giọng |

---

## `cron`

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `default_timezone` | string | — | Múi giờ IANA mặc định cho cron expression khi không đặt per-job (ví dụ `"Asia/Ho_Chi_Minh"`, `"America/New_York"`) |
| `job_timeout` | string | `10m` | Thời lượng tối đa của một lần chạy job (Go duration) |

Job lỗi được retry tối đa 3 lần, với backoff bắt đầu từ 2 giây và tối đa 30 giây. Các field `max_retries`, `retry_base_delay`, và `retry_max_delay` được chấp nhận nhưng không thay đổi hành vi này.

---

## `telemetry`

OpenTelemetry OTLP export. Cần build tag `otel` (`go build -tags otel`).

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `enabled` | boolean | `false` | Bật OTLP export |
| `endpoint` | string | — | OTLP endpoint (ví dụ `"localhost:4317"`) |
| `protocol` | string | `grpc` | `"grpc"` hoặc `"http"` |
| `insecure` | boolean | `false` | Bỏ qua TLS verification (local dev) |
| `service_name` | string | `goclaw-gateway` | OTEL service name |
| `headers` | object | — | Extra headers (auth token cho cloud backend) |

---

## `tailscale`

Tailscale tsnet listener. Cần build tag `tsnet` (`go build -tags tsnet`).

| Field | Type | Mô tả |
|-------|------|-------|
| `hostname` | string | Tên máy Tailscale (ví dụ `"goclaw-gateway"`) |
| `state_dir` | string | Thư mục state lâu dài (mặc định: `os.UserConfigDir/tsnet-goclaw`) |
| `ephemeral` | boolean | Xóa node Tailscale khi thoát (mặc định false) |
| `enable_tls` | boolean | Dùng `ListenTLS` cho auto HTTPS certs |

> Auth key không bao giờ trong config.json — chỉ đặt qua env var `GOCLAW_TSNET_AUTH_KEY`.

---

## `bindings`

Route channel/user cụ thể đến một agent cụ thể. Mỗi entry:

```json
{
  "bindings": [
    {
      "agentId": "researcher",
      "match": {
        "channel": "telegram",
        "peer": { "kind": "direct", "id": "123456789" }
      }
    }
  ]
}
```

| Field | Type | Mô tả |
|-------|------|-------|
| `agentId` | string | Key của agent đích |
| `match.channel` | string | Tên channel: `"telegram"`, `"discord"`, `"slack"`, v.v. |
| `match.accountId` | string | Bot account ID (tùy chọn) |
| `match.peer.kind` | string | `"direct"` hoặc `"group"` |
| `match.peer.id` | string | Chat hoặc group ID |
| `match.guildId` | string | Discord guild ID (tùy chọn) |

---

## Cài đặt Team (JSONB)

Cài đặt team lưu trong `agent_teams.settings` JSONB và được cấu hình qua dashboard, không phải `config.json`. Các field chính:

### `blocker_escalation`

Kiểm soát xem comment `"blocker"` trên team task có kích hoạt tự động fail và escalation lên lead không.

```json
{
  "blocker_escalation": {
    "enabled": true
  }
}
```

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `blocker_escalation.enabled` | boolean | `true` | Khi true, task comment có `comment_type = "blocker"` tự động fail task và escalate lên team lead |

### `escalation_mode`

Kiểm soát cách gửi thông báo escalation lên team lead.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `escalation_mode` | string | — | Chế độ gửi event escalation: `"notify"` (đăng vào session của lead) hoặc `""` (im lặng) |
| `escalation_actions` | string[] | — | Hành động thêm khi escalation (ví dụ `["notify"]`) |

---

## Các Config Key v3

Các khu vực cấu hình sau được thêm hoặc chính thức hóa trong v3. Hầu hết được quản lý qua dashboard thay vì trực tiếp trong `config.json`.

### Knowledge Vault

Vault không có công tắc theo từng agent. Enrichment bất đồng bộ (auto-summary + semantic linking) chạy cho toàn gateway, với ngưỡng similarity cố định `0.7` cho auto-linking. Bạn có thể chọn LLM mà nó dùng trong phần `gateway`:

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `gateway.background_provider` | string | — | LLM provider cho background worker, gồm cả vault enrichment (trống = provider mặc định của agent) |
| `gateway.background_model` | string | — | Model cho background worker |

### Evolution

Cài đặt evolution agent là per-agent. Hai flag `self_evolution_*` được lưu trong `other_config` của agent; các field còn lại thuộc chính bản ghi agent.

| Field | Type | Mặc định | Mô tả |
|-------|------|----------|-------|
| `self_evolution_metrics` | boolean | `false` | Ghi lại evolution metrics cho agent này |
| `self_evolution_suggestions` | boolean | `false` | Chạy evolution cron cho agent này (phân tích + đánh giá). Cần cả `self_evolution_metrics` |
| `self_evolve` | boolean | `false` | Cho phép agent tự viết lại `SOUL.md` của mình |
| `skill_evolve` | boolean | `false` | Bật tool `skill_manage` để tạo/patch skill |
| `skill_nudge_interval` | integer | `15` | Số tool call trước khi skill nudge kích hoạt (`0` = dùng mặc định) |

### Edition (Multi-Tenant)

Edition là một preset cho toàn bộ tiến trình gateway, `standard` hoặc `lite`, không phải cài đặt trong `config.json` hay theo từng tenant. Chọn edition bằng biến môi trường `GOCLAW_EDITION`; nếu không đặt, GoClaw dùng `standard` với PostgreSQL và `lite` với SQLite. Trong số các giới hạn, nó đặt:

| Giới hạn | `standard` | `lite` |
|-------|------------|--------|
| Số subagent session đồng thời tối đa | Không giới hạn theo edition | `2` |
| Độ sâu lồng nhau subagent tối đa | Không giới hạn theo edition | `1` |

---

## Ví dụ tối giản hoạt động được

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.goclaw/workspace",
      "provider": "openrouter",
      "model": "anthropic/claude-sonnet-4-5-20250929",
      "max_tool_iterations": 30
    }
  },
  "gateway": {
    "host": "0.0.0.0",
    "port": 18790
  }
}
```

Secrets (`GOCLAW_GATEWAY_TOKEN`, `GOCLAW_OPENROUTER_API_KEY`, `GOCLAW_POSTGRES_DSN`) đặt trong `.env.local`.

---

## Tiếp theo

- [Environment Variables](/env-vars) — tham chiếu đầy đủ biến môi trường
- [CLI Commands](/cli-commands) — `goclaw onboard` để tạo file này tự động
- [Database Schema](/database-schema) — agents và providers lưu trong PostgreSQL như thế nào

<!-- goclaw-source: d85bf171 | cập nhật: 2026-06-07 -->
