> Bản dịch từ [English version](/tools-overview)

# Tools Overview

> 50+ tool tích hợp sẵn mà agent có thể dùng, được phân loại theo nhóm.

## Tổng quan

Tool là cách agent tương tác với thế giới ngoài việc tạo ra văn bản. Agent có thể tìm kiếm web, đọc file, chạy code, truy vấn memory, cộng tác qua agent team, và nhiều hơn. GoClaw gồm 50+ tool tích hợp sẵn, có thể mở rộng qua MCP server và skill.

## Danh mục Tool

| Danh mục | Tool | Chức năng |
|----------|-------|----------|
| **Filesystem** (`group:fs`) | read_file, write_file, edit, list_files | Đọc, ghi, chỉnh sửa và liệt kê file trong workspace của agent |
| **Runtime** (`group:runtime`) | exec, wait | Chạy lệnh shell, bao gồm CLI tool với credentials được inject; tạm dừng giữa các tool call (`wait` — xem phần dưới) |
| **Web** (`group:web`) | web_search, web_fetch | Tìm kiếm web (Exa, Tavily, Brave, DuckDuckGo) và fetch trang |
| **Memory** (`group:memory`) | memory_search, memory_get, memory_expand | Truy vấn memory dài hạn (hybrid vector + FTS search); mở rộng nội dung episodic đầy đủ theo ID (L2 retrieval). `memory_expand` không thuộc `group:memory` |
| **Knowledge** (không có group) | knowledge_graph_search | Tìm kiếm thực thể và quan hệ trong knowledge graph |
| **Vault** (`group:vault`) | vault_search, vault_read | Tìm kiếm và đọc vault document; áp dụng policy group `group:vault` |
| **Sessions** (`group:sessions`) | sessions_list, sessions_history, sessions_send, session_status, spawn | Quản lý conversation session; spawn subagent |
| **Teams** (`group:team`) | team_tasks | Cộng tác với agent team qua task board chung |
| **Automation** (`group:automation`) | cron | Lên lịch job định kỳ |
| **Delegation** (không có group) | delegate | Giao một task cho agent khác được kết nối bằng agent link |
| **Messaging** (`group:messaging`) | message, create_forum_topic, list_group_members | Gửi tin nhắn; tạo topic forum Telegram; liệt kê thành viên của group chat hiện tại |
| **Tạo Media** (không có group) | create_image, create_audio, create_video, tts, image_generation | Tạo hình ảnh, audio, video, và text-to-speech; `image_generation` là native tool cho Codex/OpenAI-compat (tri-level gate: provider capability + `other_config.allow_image_generation` + header `x-goclaw-no-image-gen`) — xem [Media Generation](/vi/advanced/media-generation) |
| **Browser** (`group:ui`) | browser | Điều hướng trang web, chụp ảnh màn hình, tương tác với element |
| **Đọc Media** (không có group) | read_image, read_audio, read_document, read_video | Phân tích hình ảnh (file, đính kèm, hoặc URL), chuyển ngữ audio, trích xuất tài liệu (PDF, DOCX, ảnh; tùy chọn trích xuất local-first qua pdftotext/pandoc), phân tích video (file hoặc URL) — xem [Media Generation](/advanced/media-generation) |
| **Skills** (không có group) | skill_search, use_skill, publish_skill, skill_manage | Khám phá, gọi, xuất bản và quản lý skill |
| **Khác** (không có group) | datetime, heartbeat, send_file | Lấy ngày/giờ hiện tại; quản lý heartbeat của agent; gửi file đã tồn tại dưới dạng attachment |

### Provider web_search

`web_search` hỗ trợ bốn provider, được thử theo thứ tự:

| Provider | Ghi chú |
|----------|---------|
| **Exa** | Yêu cầu API key (`exa.api_key` trong cài đặt tool) |
| **Tavily** | Yêu cầu API key (`tavily.api_key` trong cài đặt tool) |
| **Brave** | Yêu cầu API key (`brave.api_key` trong cài đặt tool) |
| **DuckDuckGo** | Fallback miễn phí — dùng cuối cùng nếu không có API key cho các provider khác |

> **Breaking change (v3.2+):** `config.json5 tools.web.*` đã bị xóa. Cấu hình giờ chỉ theo tenant. Các key hiện có được tự động migrate khi khởi động lần đầu (data hook 055).

Cấu hình `web_search` qua dashboard (**Config → Tools → Web Search**) hoặc API:

```bash
# Đặt thứ tự provider và API key qua tenant-config API
PUT /v1/tools/builtin/web_search/tenant-config
{
  "settings": {
    "provider_order": ["exa", "tavily", "brave", "duckduckgo"],
    "brave": { "enabled": true, "max_results": 5, "api_key": "your-brave-key" },
    "exa": { "enabled": false }
  }
}
```

API key được chuyển khỏi settings vào kho config secrets và không được API trả về. GoClaw không đọc API key tìm kiếm từ biến môi trường.

DuckDuckGo không cần API key và luôn khả dụng như fallback cuối cùng — không thể tắt.

### Tool Memory & Vault mới trong V3

**Memory layers** (v3 hai tầng retrieval):

| Tool | Tầng | Mô tả |
|------|------|-------|
| `memory_search` | L1 | BM25 + hybrid vector search; trả về abstract và điểm số |
| `memory_expand` | L2 | Load nội dung episodic đầy đủ theo ID từ kết quả `memory_search` |

Dùng `memory_search` trước để khám phá ID episodic liên quan, sau đó `memory_expand` để lấy nội dung đầy đủ. Cách này tiết kiệm token khi chỉ cần một vài entry.

**Vault linking** hiện được xử lý tự động bởi enrichment pipeline. Xem [Knowledge Vault](../../advanced/knowledge-vault.md).

> `vault_link` và `vault_backlinks` đã bị xóa. Việc tạo wikilink tường minh và tra cứu backlink không còn cần thiết — enrichment pipeline tự động quản lý các mối quan hệ tài liệu.

**Tạo media bằng BytePlus**: `create_image` và `create_video` có thể dùng provider `byteplus` đã cấu hình. Tạo ảnh dùng Seedream; tạo video dùng Seedance và polling `/text-to-video-pro/status/{id}` cho đến khi job hoàn thành.

> Các tool bổ sung như `mcp_tool_search` và tool đặc thù theo channel được đăng ký động. Tool group có thể dùng tiền tố `group:` trong allow/deny list (ví dụ: `group:fs`). Tên group không xác định sẽ không khớp với gì, nên với các tool ghi "không có group" ở trên, hãy liệt kê tên tool. `group:goclaw` bao gồm hầu hết tool tích hợp sẵn, nhưng không có `send_file`.

> **Lưu ý về delegation**: Tool `delegate` giao một task cho agent khác và yêu cầu có agent link từ agent gọi đến agent đích. Trong một team, lead delegate bằng cách tạo task trên board chung (`team_tasks`) kèm người được giao. `spawn` chỉ nhân bản agent đang gọi và không nhận agent đích. Xem [Agent Teams](../agent-teams/what-are-teams.md).

### `wait` — Tạm dừng giữa các tool call

Tool `wait` built-in tạm dừng chuỗi tool call của agent hiện tại trong một khoảng thời gian giới hạn. Hữu ích để giãn cách rate-limit, polling theo chu kỳ, hoặc đợi một async job bên ngoài hoàn tất trước khi gọi tool tiếp theo.

| Field | Kiểu | Ghi chú |
|------|------|-------|
| `timeMs` | integer (bắt buộc) | Thời gian (mili-giây). Mặc định: `100` ≤ `timeMs` ≤ `300000` (5 phút). |
| `reason` | string (tuỳ chọn) | Lý do dạng tự do, được log cùng kết quả wait; hữu ích cho trace và debug. |

Cận trên và cận dưới có thể tinh chỉnh per-deployment qua runtime config của tool; mặc định là 100 ms và 300 000 ms.

> **Không phải `spawn(action=wait)`:** `wait` là tool built-in cấp cao nhất, tạm dừng **agent đang gọi** trong `timeMs` mili-giây. Pattern `spawn(action=wait)` (còn gọi là **WaitAll**, xem bên dưới) là một delegation primitive — chặn parent **cho đến khi các subagent đã spawn trước đó kết thúc**. Dùng `wait` cho tạm dừng theo thời gian; dùng `spawn(action=wait)` cho delegation fan-out/fan-in.

## Luồng thực thi Tool

Khi agent gọi một tool:

```mermaid
graph LR
    A[Agent gọi tool] --> C[Inject context<br/>channel, user, session]
    C --> R[Kiểm tra rate limit]
    R --> E[Thực thi tool]
    E --> S[Scrub credentials]
    S --> L[Trả về LLM]
```

1. **Inject context** — Channel, chat ID, user ID, và sandbox key được inject
2. **Rate limit** — Rate limiter per-session ngăn lạm dụng
3. **Thực thi** — Tool chạy và tạo output
4. **Scrub** — Credentials và dữ liệu nhạy cảm được xóa khỏi output
5. **Trả về** — Kết quả sạch trả về LLM cho lần lặp tiếp theo

### Lập lịch song song và tuần tự

Khi LLM phát **nhiều** tool call trong một lượt, GoClaw quyết định có chạy đồng thời hay không. Chỉ tool **read-only** đã đăng ký mới đủ điều kiện chạy raw I/O song song có giới hạn. Tool gây thay đổi (mutating), async, MCP-bridge (`mcp_*`), `exec`/`bash`, `wait`, tool không xác định/chưa đăng ký, và các batch vượt ngân sách tool call đều chạy **tuần tự**. Batch hỗn hợp chứa bất kỳ call không đủ điều kiện nào sẽ chạy hoàn toàn tuần tự. Hook `PreToolUse` chạy trước mọi thực thi song song, và kết quả luôn được xử lý theo đúng thứ tự assistant ban đầu. Tính đủ điều kiện này dựa trên metadata khả năng (capability) của mỗi tool (lớp tác dụng phụ), nên một tool sẽ chạy tuần tự trừ khi được đăng ký là read-only.

### Trích xuất Local-First của `read_document`

`read_document` phân tích PDF, DOCX, và ảnh tài liệu. Mặc định nó gửi file tới provider vision đám mây. Bạn có thể bật **trích xuất local-first** chạy `pdftotext` (PDF) và `pandoc --sandbox` (DOCX) trên host *trước* mọi lệnh gọi đám mây, cấu hình qua block `document_parser`:

```json
{
  "local_first": false,
  "max_pages": 200,
  "timeout_sec": 30,
  "min_text_len": 16
}
```

| Trường | Mặc định | Mô tả |
|-------|---------|-------------|
| `local_first` | `false` | Bật trích xuất local (opt-in). Yêu cầu `pdftotext`/`pandoc` trên PATH — có sẵn trong bản Docker `full` hoặc build với `ENABLE_FULL_SKILLS=true` |
| `max_pages` | `200` | Giới hạn số trang PDF; truyền vào `pdftotext -l` |
| `timeout_sec` | `30` | Timeout mỗi lần trích xuất; process group bị kill khi timeout |
| `min_text_len` | `16` | Số ký tự tối thiểu (sau khi trim) để coi là trích xuất thành công; output ngắn hơn sẽ kích hoạt fallback đám mây |

Cấu hình được nạp lúc khởi động (không hot-reload), nhưng tính khả dụng của binary được kiểm tra lại mỗi lần gọi nên cài đặt lúc runtime được phát hiện mà không cần restart. Mọi trường hợp không trích xuất được — bị tắt, MIME không hỗ trợ, thiếu binary, timeout, hoặc quá ít văn bản (ví dụ PDF chỉ là ảnh scan) — đều fallback minh bạch về chuỗi vision đám mây mà không khác biệt với phía gọi.

## Tool Profile

Profile kiểm soát tool nào agent có thể truy cập:

| Profile | Tool có sẵn |
|---------|-------------|
| `full` | Tất cả tool đã đăng ký (không giới hạn) |
| `coding` | `group:fs`, `group:runtime`, `group:sessions`, `group:memory`, `group:web`, `group:vault`, `read_image`, `create_image`, `skill_search` |
| `messaging` | `group:messaging`, `wait`, `group:web`, `group:vault`, `sessions_list`, `sessions_history`, `sessions_send`, `session_status`, `read_image`, `skill_search` |
| `minimal` | Chỉ `session_status` |

Đặt profile cho tất cả agent trong `config.json`, tùy chọn dùng profile khác theo từng LLM provider:

```jsonc
{
  "tools": {
    "profile": "full",
    "byProvider": {
      "groq": { "profile": "messaging" }
    }
  }
}
```

Profile áp dụng toàn cục hoặc theo provider, không theo từng agent. Để giới hạn một agent, dùng allow list và deny list của agent đó (xem [Ví dụ: Giới hạn Agent](#ví-dụ-giới-hạn-agent)).

## Tool Aliases

GoClaw đăng ký alias để agent có thể tham chiếu tool bằng tên khác. Điều này cho phép tương thích với Claude Code skills và các tên tool cũ:

| Alias | Maps to |
|-------|---------|
| `Read` | `read_file` |
| `Write` | `write_file` |
| `Edit` | `edit` |
| `Bash` | `exec` |
| `WebFetch` | `web_fetch` |
| `WebSearch` | `web_search` |
| `edit_file` | `edit` |

Alias được gửi đến LLM provider dưới dạng định nghĩa tool bổ sung; chúng không được liệt kê trong system prompt. Chúng không phải tool riêng biệt — gọi alias sẽ kích hoạt tool gốc.

### Sắp xếp xác định (Deterministic Ordering)

Tất cả tên tool, alias và mô tả MCP tool được sắp xếp theo thứ tự chữ cái trước khi gửi đến provider. Điều này đảm bảo prompt prefix giống hệt nhau giữa các request, tối đa hóa tỷ lệ cache hit của LLM prompt (Anthropic và OpenAI cache theo exact prefix match).

## Policy Engine

Ngoài profile, policy engine 7 bước cho phép kiểm soát chi tiết:

1. Profile toàn cục (bộ cơ sở)
2. Ghi đè profile theo provider
3. Allow list toàn cục (giao nhau)
4. Allow override theo provider
5. Allow list per-agent
6. Allow per-agent per-provider
7. Allow cấp group

Sau allow list, **deny list** xóa tool, rồi **alsoAllow** thêm lại (hợp nhất). Tool group (`group:fs`, `group:runtime`, v.v.) có thể dùng trong bất kỳ allow/deny list nào.

### Ví dụ: Giới hạn Agent

Tool policy theo từng agent được lưu trên agent dưới dạng `tools_config`. Đặt nó từ phần cài đặt của agent trong dashboard hoặc qua API:

```bash
PUT /v1/agents/{id}
{
  "tools_config": {
    "deny": ["exec", "write_file"],
    "alsoAllow": ["read_file"]
  }
}
```

`tools_config` nhận `allow`, `deny`, `alsoAllow`, và `byProvider`.

## Filesystem Interceptor

Hai interceptor đặc biệt định tuyến thao tác file đến database:

### Context File Interceptor

Khi agent đọc/ghi context file (SOUL.md, IDENTITY.md, AGENTS.md, USER.md, USER_PREDEFINED.md, BOOTSTRAP.md, HEARTBEAT.md, CAPABILITIES.md), thao tác được định tuyến đến database thay vì filesystem. TOOLS.md bị loại trừ khỏi routing. Điều này cho phép tùy chỉnh per-user và cách ly đa tenant.

- **Open agent** — mọi context file đều là per-user, lưu trong `user_context_files`.
- **Predefined agent** — USER.md và BOOTSTRAP.md là per-user; các file còn lại dùng chung cho mọi user và lưu trong `agent_context_files`. Các file tool từ chối đọc hoặc ghi những file dùng chung, ngoại trừ HEARTBEAT.md, cùng SOUL.md và CAPABILITIES.md khi `self_evolve` được bật.

### Memory Interceptor

Ghi vào `MEMORY.md`, `memory.md`, hoặc `memory/*` được định tuyến đến bảng `memory_documents`. Các file có đuôi `.md` được tự động chia chunk và tạo embedding để tìm kiếm.

## Bảo mật Shell

### `credentialed_exec` — Inject Credentials Bảo mật cho CLI

Thực thi với credentials được tích hợp trong tool `exec`; đây không phải tool riêng để agent gọi. Khi lệnh bắt đầu bằng một CLI tool đã đăng ký secure credentials (gh, gcloud, aws, kubectl, terraform), `exec` chạy nó với credentials được tự động inject trực tiếp vào process con dưới dạng biến môi trường — không qua shell, không lộ credentials. Các lớp bảo mật: xác minh đường dẫn (chặn giả mạo `./gh`), chặn toán tử shell (`;`, `|`, `&&`), pattern deny per-binary (ví dụ: chặn `auth\s+`), và output scrubbing.

Một binary secure-CLI đã đăng ký được kiểm soát bởi gate: nếu agent chưa được cấp quyền (grant), `exec` sẽ từ chối với thông báo `Binary "<name>" requires a secure CLI grant. Ask admin to grant access to this agent.` thay vì chạy nó với môi trường của host. Lớp gate này còn bóc tách các lớp shell wrapper (`sh -c`, `bash -c`, `env …`) sâu tối đa 3 cấp và fail-closed nếu việc tra cứu grant không khả dụng.

**Kế thừa biến môi trường trên Windows:** Trên Windows, credentialed exec kế thừa các biến môi trường hệ thống cần thiết cho CLI — `SYSTEMROOT`, `SYSTEMDRIVE`, `WINDIR`, `COMSPEC`, `PATHEXT`, `TEMP`, `TMP`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA` và `PROGRAMFILES`. Đây là các biến runtime không chứa bí mật mà hầu hết chương trình Win32 cần để hoạt động. Giá trị credentials vẫn được inject riêng và bị scrub khỏi output.

### `exec` — Bảo mật Shell

Tool `exec` áp dụng 15 nhóm deny — tất cả đều bật theo mặc định:

| Nhóm | Pattern bị chặn |
|------|-----------------|
| `destructive_ops` | `rm -rf`, `del /f`, `mkfs`, `dd`, `shutdown`, fork bomb |
| `data_exfiltration` | `curl\|sh`, `wget\|sh`, DNS exfil, `/dev/tcp/`, curl POST/PUT, truy cập localhost |
| `reverse_shell` | `nc`/`ncat`/`netcat`, `socat`, `openssl s_client`, `telnet`, socket python/perl/ruby/node, `mkfifo` |
| `code_injection` | `eval $`, `base64 -d\|sh` |
| `privilege_escalation` | `sudo`, `su -`, `nsenter`, `unshare`, `mount`, `capsh`/`setcap` |
| `dangerous_paths` | `chmod` trên `/`, `chown` trên `/`, `chmod +x` trên `/tmp` `/var/tmp` `/dev/shm` |
| `env_injection` | `LD_PRELOAD`, `DYLD_INSERT_LIBRARIES`, `LD_LIBRARY_PATH`, `GIT_EXTERNAL_DIFF`, `BASH_ENV` |
| `container_escape` | `docker.sock`, `/proc/sys/`, `/sys/` |
| `crypto_mining` | `xmrig`, `cpuminer`, `stratum+tcp://` |
| `filter_bypass` | `sed /e`, `sort --compress-program`, `git --upload-pack`, `rg --pre=`, `man --html=` |
| `network_recon` | `nmap`/`masscan`/`zmap`, `ssh/scp@`, tunnel `chisel`/`ngrok`/`cloudflared` |
| `package_install` | `pip install`, `npm install`, `apk add`, `yarn add`, `pnpm add` — không bị chặn hoàn toàn: lệnh chờ tối đa 2 phút để admin phê duyệt và chạy nếu được duyệt |
| `persistence` | `crontab`, ghi vào `.bashrc`/`.profile`/`.zshrc` |
| `process_control` | `kill -9`, `killall`, `pkill` |
| `env_dump` | `env`, `printenv`, `/proc/*/environ`, `echo $GOCLAW_*` secrets |

### Timeout thực thi

Tool `exec` trên host sẽ hủy lệnh chạy quá lâu. Timeout là một setting per-tool của builtin tên `timeout_seconds`, lưu dưới settings của tool `exec`:

```json
{
  "timeout_seconds": 120
}
```

| Thuộc tính | Giá trị |
|----------|---------|
| Mặc định / fallback | 60 giây |
| Tối thiểu | 1 giây |
| Tối đa | 3600 giây (1 giờ) — giá trị lớn hơn sẽ bị giới hạn (clamp) về mức này |
| Giá trị không hợp lệ / thiếu | Quay về 60 giây |

Đặt giá trị này từ dashboard (**Config → Tools → Built-in Tools → exec**) hoặc qua API settings của builtin tool. Setting cấp tenant ghi đè setting toàn cục. Khi lệnh vượt quá timeout, process group bị kill (SIGTERM, sau đó SIGKILL sau 3 giây gia hạn) và tool trả về `command timed out after <duration>`.

> Setting này chỉ điều khiển tool `exec` trên host. Nó **khác** với `sandbox_config.timeout_sec` của sandbox — xem [Sandbox](/sandbox).

### Command Keyword Allowlist

Khi agent chạy một credentialed CLI (qua đường secure-CLI của `exec`), các pattern `deny_args` per-binary sẽ quét giá trị đối số để tìm từ vựng nguy hiểm. Điều này có thể tạo ra false positive: nội dung sản phẩm hoặc bảo mật hợp lệ truyền vào dưới dạng đối số (ví dụ một bài đăng hoặc tin nhắn có chứa từ bị gắn cờ) bị chặn dù đó chỉ là dữ liệu thuần túy, không phải lệnh.

Command keyword allowlist giải quyết việc này mà không làm suy yếu `deny_args`. Cấu hình các rule có phạm vi qua `tools.commandKeywordAllowlist`:

```json
{
  "tools": {
    "commandKeywordAllowlist": [
      {
        "id": "social-post-content",
        "command": "zernio",
        "subcommands": ["posts:create"],
        "args": ["--text"],
        "keywords": ["install", "exec"],
        "reason": "marketing copy may mention these words as content",
        "enabled": true
      }
    ]
  }
}
```

| Trường | Kiểu | Mô tả |
|-------|------|-------------|
| `id` | string | Định danh của rule (dùng trong audit log) |
| `command` | string | Binary mà rule áp dụng (được chuẩn hóa case và đường dẫn) |
| `subcommands` | string[] | Subcommand tùy chọn phải khớp (ví dụ `"posts:create"`) |
| `args` | string[] | Các flag đối số có giá trị được quét (ví dụ `"--text"`) |
| `argPositions` | int[] | Đối số theo vị trí (0-based, sau subcommand đã khớp) tùy chọn |
| `keywords` | string[] | Từ vựng được cho phép xuất hiện bên trong giá trị đối số đã khớp |
| `reason` | string | Ghi chú tự do được lưu trong audit log |
| `enabled` | bool | Mặc định là bật khi bỏ qua |

Cơ chế: trước khi chạy kiểm tra `deny_args`, từ khóa được allowlist sẽ bị mask (thay bằng placeholder) **chỉ bên trong giá trị đối số đã khớp**. Quá trình quét deny không còn vướng vào từ đó nữa, nhưng các pattern deny theo command-path và việc chặn toán tử shell vẫn hoàn toàn hoạt động — allowlist không bao giờ tắt `deny_args`, nó chỉ miễn trừ từ vựng bị gắn cờ cụ thể bên trong các đối số nội dung cụ thể. Mỗi lần khớp được ghi vào audit log `security.command_keyword_allowlist` với binary, subcommand, đối số, từ khóa, rule ID, và context agent/tenant.

Cấu hình này được **reload lúc runtime** qua bus `TopicConfigChanged` — không cần restart gateway.

### Cấu hình toàn cục shellDenyGroups (runtime-reloadable)

Ngoài ghi đè per-agent, admin có thể bật/tắt deny group **toàn cục** qua `config.tools.shellDenyGroups` (`map[string]bool`):

```json
{
  "tools": {
    "shellDenyGroups": {
      "package_install": true,
      "env_dump": true
    }
  }
}
```

Cấu hình này được **reload tự động khi runtime** qua bus `TopicConfigChanged` — không cần khởi động lại gateway. Per-agent override (`shell_deny_groups` trên agent) thắng per-key so với cấu hình toàn cục.

Xem thêm: [deployment/security-hardening](/deployment/security-hardening).

### Ghi đè Per-Agent

Admin có thể tắt nhóm cụ thể theo từng agent:

```bash
PUT /v1/agents/{id}
{
  "shell_deny_groups": {
    "package_install": false,
    "process_control": false
  }
}
```

### Kiểm tra Exemption nghiêm ngặt

Khi lệnh shell khớp deny pattern, GoClaw kiểm tra path exemption (ví dụ: `.goclaw/skills-store/`). Logic exemption rất chặt chẽ:

- **Tất cả hoặc không** — Mọi field trong lệnh khớp deny pattern đều phải được exemption riêng lẻ. Một field không được exempt sẽ chặn toàn bộ lệnh
- **Chặn path traversal** — Field chứa `..` không bao giờ được exempt, ngăn chặn escape qua `../../etc/passwd`
- **Loại bỏ dấu ngoặc** — Dấu ngoặc bao quanh (`"`, `'`) được loại trước khi so khớp, vì LLM thường đặt path trong ngoặc

Điều này ngăn chặn tấn công bypass qua pipe/comment như `cat /app/data/skills-store/tool.py | cat /app/data/secret` — field thứ hai khớp deny nhưng không có exemption, nên toàn bộ lệnh bị chặn.

Cài đặt `tools.execApproval` thêm một lớp phê duyệt bổ sung:

| Khóa | Giá trị | Mặc định |
|-----|--------|---------|
| `security` | `deny`, `allowlist`, `full` | `full` |
| `ask` | `off`, `on-miss`, `always` | `off` |
| `allowlist` | Glob pattern cho các lệnh được phép | — |

Xem [Exec Approval](/exec-approval).

## spawn — Điều phối Subagent

Tool `spawn` (thuộc `group:sessions`) tạo và chạy subagent. Các tính năng chính:

| Tính năng | Chi tiết |
|-----------|---------|
| **WaitAll** | `spawn(action=wait, timeout=N)` chặn parent cho đến khi tất cả các children đã spawn hoàn tất. Hữu ích cho pattern fan-out/fan-in. Khác với tool `wait` built-in ở trên — `wait` tạm dừng theo thời gian cố định, không phụ thuộc trạng thái subagent. |
| **Auto-retry** | `MaxRetries` có thể cấu hình (mặc định `2`) với linear backoff khi LLM gặp lỗi. Lỗi tạm thời được tự động retry. |
| **Token tracking** | Mỗi subagent tích lũy số token input/output theo từng lần gọi. Tổng cộng được đưa vào announce message để parent có thể theo dõi chi phí. |
| **SubagentDenyAlways** | Các tool không bao giờ khả dụng cho subagent: `team_tasks`, `cron`, `memory_search`, `memory_get`, `sessions_send`, `session_status`, `gateway`, `agents_list`, `whatsapp_login`. |
| **Giới hạn lồng nhau** | `agents.defaults.subagents.maxSpawnDepth` (mặc định `1`, tối đa `5`) quy định subagent được lồng sâu bao nhiêu cấp. Ở độ sâu tối đa, subagent cũng mất `spawn`, `sessions_list` và `sessions_history`. |
| **Producer-consumer announce queue** | Kết quả subagent lệch nhau được xếp hàng và gộp thành một lần announce LLM run duy nhất ở phía parent, giảm bớt các lần đánh thức không cần thiết. |

```jsonc
// Ví dụ: fan-out rồi wait
spawn(action=spawn, task="Summarize part A")
spawn(action=spawn, task="Summarize part B")
spawn(action=wait, timeout=120)  // chặn cho đến khi cả hai hoàn tất
```

## Bảo mật Session Tool

Các session tool (`sessions_list`, `sessions_history`, `sessions_send`) được gia cố với validation fail-closed:

- **Ngăn phantom session**: tra cứu session dùng Get (chỉ đọc), không bao giờ dùng GetOrCreate, ngăn tạo session ngoài ý muốn
- **Xác thực ownership**: session key phải khớp prefix của agent đang gọi (`agent:{agentID}:*`)
- **Thiết kế fail-closed**: thiếu agentID hoặc ownership không hợp lệ sẽ trả lỗi ngay — không bao giờ cho qua
- **Chặn tự gửi**: tool `message` chặn agent gửi văn bản đến channel/chat hiện tại của chính mình. Việc gửi `MEDIA:` đến chat hiện tại được phép với các file chưa được gửi, nhờ đó ngăn gửi trùng media

## Adaptive Tool Timing

GoClaw theo dõi thời gian thực thi per-tool trong mỗi session. Một lần gọi tool bị coi là chậm khi mất hơn 2× giá trị tối đa lịch sử (với ít nhất 3 mẫu trước), nhưng ngưỡng không bao giờ dưới 120 giây. Tool chưa có đủ lịch sử dùng ngưỡng 120 giây. Thông báo slow-tool chỉ được gửi khi team bật `notifications.slow_tool` trong cài đặt (mặc định tắt).

## Custom Tool và MCP

Ngoài tool tích hợp sẵn, bạn có thể mở rộng agent bằng:

- **Skills** — Đóng gói hướng dẫn và script để agent chạy bằng các tool tích hợp sẵn
- **MCP Server** — Kết nối Model Context Protocol server để đăng ký tool động

Xem [Custom Tools](/custom-tools), [Skills](/skills) và [MCP Integration](/mcp-integration) để biết chi tiết.

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|--------|-----------|
| Agent không dùng được tool | Kiểm tra `tools.profile` toàn cục và allow/deny list trong `tools_config` của agent; xác minh tool tồn tại trong profile |
| Lệnh shell bị chặn | Xem lại deny pattern; điều chỉnh `shell_deny_groups` hoặc `tools.execApproval` |
| Kết quả tool quá lớn | Output của `exec` bị giới hạn ở 30.000 ký tự, và các kết quả lớn cũ bị cắt khi có [áp lực context](../advanced/context-pruning.md); thử query cụ thể hơn |

### Browser Automation

Tool `browser` cho phép agent điều khiển trình duyệt headless (Chrome/Chromium). Tool này được bật mặc định ở chế độ headless; đặt `tools.browser.enabled: false` để tắt.

**Cơ chế an toàn:**

| Tham số | Mặc định | Config Key | Mô tả |
|---------|----------|------------|-------|
| Action timeout | 30 giây | `tools.browser.action_timeout_ms` | Thời gian tối đa mỗi browser action |
| Idle timeout | 10 phút | `tools.browser.idle_timeout_ms` | Tự đóng trang sau khi idle (0 = mặc định, âm = tắt) |
| Max pages | 5 | `tools.browser.max_pages` | Số trang mở tối đa mỗi tenant |

Tất cả tham số đều tùy chọn — giá trị mặc định áp dụng khi không cấu hình.

## Tiếp theo

- [Memory System](./memory-system.md) — Memory dài hạn và tìm kiếm hoạt động như thế nào
- [Multi-Tenancy](/multi-tenancy) — Truy cập tool per-user và cách ly
- [Custom Tools](/custom-tools) — Các cách thêm tool của riêng bạn

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
