> Bản dịch từ [English version](/env-vars)

# Environment Variables

> Các biến môi trường mà GoClaw nhận, phân nhóm theo danh mục.

## Tổng quan

GoClaw đọc biến môi trường khi khởi động và áp dụng chúng lên trên `config.json`. Biến môi trường ưu tiên hơn giá trị trong file, trừ `GOCLAW_PROVIDER` và `GOCLAW_MODEL` chỉ điền vào các giá trị trống. Secrets (API key, token, DSN) không bao giờ đặt trong `config.json` — để trong `.env.local` hoặc inject dưới dạng biến môi trường trong deployment.

```bash
# Load secrets và khởi động
source .env.local && ./goclaw

# Hoặc truyền inline
GOCLAW_POSTGRES_DSN="postgres://..." GOCLAW_GATEWAY_TOKEN="..." ./goclaw
```

---

## Gateway

| Biến | Bắt buộc | Mô tả |
|------|----------|-------|
| `GOCLAW_GATEWAY_TOKEN` | Có | Bearer token để xác thực WebSocket và HTTP API |
| `GOCLAW_ENCRYPTION_KEY` | Có | AES-256-GCM key (base64-encoded 32 bytes / 44 ký tự) để mã hóa secrets trong database — LLM provider API key, MCP API key, webhook secret, workstation credential, và browser cookie đã đồng bộ. Tạo bằng `openssl rand -base64 32`. **Bắt buộc cho `/v1/webhooks/*`** — nếu không đặt, webhook subsystem bị vô hiệu hóa khi khởi động. Phần còn lại của gateway vẫn khởi động được khi không có key, nhưng khi đó secrets được lưu trong database **không mã hóa**, nên hãy luôn đặt key. Browser cookie store cũng cần key này; không có key thì không thể đồng bộ cookie. Phải giống nhau trên tất cả gateway instance trong cluster. Không lưu trong `config.json`. |
| `GOCLAW_CONFIG` | Không | Đường dẫn `config.json`. Mặc định: `./config.json` |
| `GOCLAW_HOST` | Không | Gateway listen host. Mặc định: `0.0.0.0` |
| `GOCLAW_PORT` | Không | Gateway listen port. Mặc định: `18790` |
| `GOCLAW_OWNER_IDS` | Không | User ID có quyền admin/owner, phân cách bằng dấu phẩy (ví dụ `user1,user2`) |
| `GOCLAW_AUTO_UPGRADE` | Không | Đặt `true` để tự chạy DB migration khi gateway khởi động |
| `GOCLAW_DATA_DIR` | Không | Thư mục data cho gateway state. Mặc định: `~/.goclaw/data` |
| `GOCLAW_MIGRATIONS_DIR` | Không | Đường dẫn thư mục migrations. Mặc định: thư mục `migrations` nằm cạnh file thực thi `goclaw` |
| `GOCLAW_SERVER` | Không | Gateway URL đầy đủ cho các lệnh CLI giao tiếp với gateway (ví dụ `http://localhost:18790`) |
| `GOCLAW_GATEWAY_URL` | Không | Giống `GOCLAW_SERVER`, dùng khi biến đó chưa được đặt |
| `GOCLAW_ALLOWED_ORIGINS` | Không | Danh sách CORS allowed origins phân cách bằng dấu phẩy (ghi đè config file). Ví dụ: `https://app.example.com,https://admin.example.com` |
| `GOCLAW_EDITION` | Không | `standard` hoặc `lite`. Mặc định: `standard` với PostgreSQL, `lite` với SQLite |
| `GOCLAW_ALLOW_INSECURE_NO_AUTH` | Không | Đặt `1` để cho phép gateway khởi động không có token trên host không phải loopback. Chỉ dùng cho phát triển local |

---

## Database

| Biến | Bắt buộc | Mô tả |
|------|----------|-------|
| `GOCLAW_POSTGRES_DSN` | Có | Chuỗi kết nối PostgreSQL. Ví dụ: `postgres://user:pass@localhost:5432/goclaw?sslmode=disable` |
| `GOCLAW_STORAGE_BACKEND` | Không | `postgres` (mặc định) hoặc `sqlite`. Chỉ được đọc bởi binary build với `-tags sqlite` |
| `GOCLAW_SQLITE_PATH` | Không | File database SQLite. Mặc định: `{dataDir}/goclaw.db` |

> DSN cố ý không đặt trong `config.json` — đây là secret. Chỉ đặt qua environment.

---

## LLM Providers

API key từ environment ghi đè mọi giá trị trong `config.json`. Đặt key ở đây cũng tự bật provider.

| Biến | Provider |
|------|----------|
| `GOCLAW_ANTHROPIC_API_KEY` | Anthropic (Claude) |
| `GOCLAW_ANTHROPIC_BASE_URL` | Anthropic custom endpoint |
| `GOCLAW_OPENAI_API_KEY` | OpenAI (GPT) |
| `GOCLAW_OPENAI_BASE_URL` | OpenAI-compatible custom endpoint |
| `GOCLAW_OPENROUTER_API_KEY` | OpenRouter |
| `GOCLAW_GROQ_API_KEY` | Groq |
| `GOCLAW_DEEPSEEK_API_KEY` | DeepSeek |
| `GOCLAW_GEMINI_API_KEY` | Google Gemini |
| `GOCLAW_MISTRAL_API_KEY` | Mistral AI |
| `GOCLAW_XAI_API_KEY` | xAI (Grok) |
| `GOCLAW_MINIMAX_API_KEY` | MiniMax |
| `GOCLAW_COHERE_API_KEY` | Cohere |
| `GOCLAW_PERPLEXITY_API_KEY` | Perplexity |
| `GOCLAW_DASHSCOPE_API_KEY` | Alibaba DashScope |
| `GOCLAW_BAILIAN_API_KEY` | Alibaba Bailian |
| `GOCLAW_ZAI_API_KEY` | ZAI |
| `GOCLAW_ZAI_CODING_API_KEY` | ZAI Coding |
| `GOCLAW_OLLAMA_HOST` | URL server Ollama (ví dụ `http://localhost:11434`) |
| `GOCLAW_OLLAMA_CLOUD_API_KEY` | Ollama Cloud API key |
| `GOCLAW_OLLAMA_CLOUD_API_BASE` | URL base tùy chỉnh cho Ollama Cloud |

### Google Cloud Vertex AI

Được đăng ký khi cả project ID và region đều đã đặt.

| Biến | Mô tả |
|------|-------|
| `GOCLAW_VERTEX_PROJECT_ID` | Google Cloud project ID |
| `GOCLAW_VERTEX_REGION` | Vertex AI region |
| `GOCLAW_VERTEX_CREDENTIALS_FILE` | Đường dẫn đến file JSON của service account |
| `GOCLAW_VERTEX_API_KEY` | JSON của service account đặt trực tiếp (ưu tiên hơn file). Nếu cả hai đều trống, Application Default Credentials được dùng |
| `GOCLAW_VERTEX_MODEL` | Model mặc định |

### Provider & Model Defaults

| Biến | Mô tả |
|------|-------|
| `GOCLAW_PROVIDER` | Tên LLM provider mặc định. Chỉ dùng khi `agents.defaults.provider` là chuỗi rỗng trong `config.json`; nếu thiếu field này, giá trị mặc định tích hợp `anthropic` được áp dụng |
| `GOCLAW_MODEL` | Model ID mặc định. Chỉ dùng khi `agents.defaults.model` là chuỗi rỗng trong `config.json`; nếu thiếu field này, giá trị mặc định tích hợp được áp dụng |
| `GOCLAW_ALLOW_PRIVATE_PROVIDER_URLS` | Đặt `1` để cho phép base URL của provider trỏ đến địa chỉ private hoặc loopback |

---

## Claude CLI Provider

| Biến | Mô tả |
|------|-------|
| `GOCLAW_CLAUDE_CLI_PATH` | Đường dẫn đến binary `claude`. Mặc định: `claude` (từ PATH) |
| `GOCLAW_CLAUDE_CLI_MODEL` | Model alias cho Claude CLI (ví dụ `sonnet`, `opus`, `haiku`) |
| `GOCLAW_CLAUDE_CLI_WORK_DIR` | Thư mục làm việc base cho Claude CLI session |

---

## Channels

Các biến này điền vào phần `channels` của cấu hình, nhưng gateway chỉ khởi động các channel instance lưu trong database. Đặt token ở đây không khởi động channel: hãy thêm channel trong dashboard hoặc bằng `goclaw channels add`.

| Biến | Channel | Mô tả |
|------|---------|-------|
| `GOCLAW_TELEGRAM_TOKEN` | Telegram | Bot token từ @BotFather |
| `GOCLAW_DISCORD_TOKEN` | Discord | Bot token |
| `GOCLAW_ZALO_TOKEN` | Zalo OA | Zalo OA access token |
| `GOCLAW_LARK_APP_ID` | Feishu/Lark | App ID |
| `GOCLAW_LARK_APP_SECRET` | Feishu/Lark | App secret |
| `GOCLAW_LARK_ENCRYPT_KEY` | Feishu/Lark | Encryption key cho event |
| `GOCLAW_LARK_VERIFICATION_TOKEN` | Feishu/Lark | Verification token cho event |
| `GOCLAW_SLACK_BOT_TOKEN` | Slack | Bot User OAuth Token (`xoxb-...`) |
| `GOCLAW_SLACK_APP_TOKEN` | Slack | App-Level Token cho Socket Mode (`xapp-...`) |
| `GOCLAW_SLACK_USER_TOKEN` | Slack | User OAuth Token tùy chọn (`xoxp-...`) |

WhatsApp không có biến môi trường.

---

## Text-to-Speech (TTS)

| Biến | Mô tả |
|------|-------|
| `GOCLAW_TTS_OPENAI_API_KEY` | OpenAI TTS API key |
| `GOCLAW_TTS_ELEVENLABS_API_KEY` | ElevenLabs TTS API key |
| `GOCLAW_TTS_MINIMAX_API_KEY` | MiniMax TTS API key |
| `GOCLAW_TTS_MINIMAX_GROUP_ID` | MiniMax group ID |

---

## Workspace & Skills

| Biến | Mô tả |
|------|-------|
| `GOCLAW_WORKSPACE` | Thư mục workspace mặc định cho agent. Mặc định: `~/.goclaw/workspace` |
| `GOCLAW_SKILLS_DIR` | Thư mục skills global. Mặc định: `{dataDir}/skills` (`~/.goclaw/data/skills`) |
| `GOCLAW_BUILTIN_SKILLS_DIR` | Đường dẫn đến định nghĩa built-in skill. Mặc định: `/app/bundled-skills` |
| `GOCLAW_BUNDLED_SKILLS_DIR` | Đường dẫn đến gói bundled skill. Mặc định: thư mục đầu tiên tồn tại trong `bundled-skills`, `/app/bundled-skills`, và `skills` |
| `GOCLAW_DISABLE_PERSONAL_SKILLS` | Đặt `1` để bỏ qua personal skill trong `~/.agents/skills` |
| `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` | Giới hạn upload ZIP mỗi skill theo MB. Mặc định: `20`. Bị kẹp trong khoảng 1–500. Ghi đè `skills.max_upload_size_mb` trong `config.json` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_ENABLED` | Kích hoạt skill bằng slash-command (`true`/`false`). Mặc định: `true` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_SUGGEST_NOT_FOUND` | Gợi ý skill tương tự khi slash command không khớp. Mặc định: `true` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_PARTIAL_MATCHING` | Khớp skill theo tên lệnh một phần. Mặc định: `false` |
| `GOCLAW_SKILLS_SLASH_COMMANDS_PREFIX` | Tiền tố slash-command (một ký tự). Mặc định: `/` |

## Runtime Packages (Docker v3)

Các biến này cấu hình nơi cài đặt các runtime package (pip/npm) theo yêu cầu bên trong container. Được tự động đặt bởi Docker entrypoint — chỉ ghi đè nếu bạn có layout cài đặt tùy chỉnh.

| Biến | Mặc định (Docker) | Mô tả |
|------|------------------|-------|
| `PIP_TARGET` | `/app/data/.runtime/pip` | Thư mục pip cài Python package vào lúc runtime |
| `PYTHONPATH` | `/app/data/.runtime/pip` | Đường dẫn tìm module Python — phải bao gồm `PIP_TARGET` để package đã cài có thể import được |
| `NPM_CONFIG_PREFIX` | `/app/data/.runtime/npm-global` | npm global prefix cho cài đặt Node.js package runtime |

> Các thư mục này được mount trên data volume để package tồn tại qua các lần tạo lại container. Binary `pkg-helper` (chạy với quyền root) quản lý package hệ thống (`apk`); pip/npm cài dưới quyền user `goclaw`.

Các package cài từ GitHub release dùng những biến sau:

| Biến | Mặc định | Mô tả |
|------|----------|-------|
| `GOCLAW_PACKAGES_GITHUB_TOKEN` | — | GitHub token để có rate limit cao hơn và truy cập repo private |
| `GOCLAW_PACKAGES_GITHUB_ALLOWED_ORGS` | — | Allowlist các GitHub org, phân cách bằng dấu phẩy (trống = cho phép tất cả) |
| `GOCLAW_PACKAGES_GITHUB_BIN_DIR` | `/app/data/.runtime/bin` | Nơi cài đặt binary |
| `GOCLAW_PACKAGES_GITHUB_MANIFEST` | `/app/data/.runtime/github-packages.json` | Manifest của các package đã cài |
| `GOCLAW_PACKAGES_MAX_ASSET_SIZE_MB` | `200` | Kích thước tối đa của một release asset (MB) |

---

## Sandbox (Docker)

| Biến | Mô tả |
|------|-------|
| `GOCLAW_SANDBOX_MODE` | `"off"`, `"non-main"`, hoặc `"all"`. `"non-main"` và `"all"` đều sandbox mọi agent |
| `GOCLAW_SANDBOX_IMAGE` | Docker image cho sandbox container |
| `GOCLAW_SANDBOX_WORKSPACE_ACCESS` | `"none"`, `"ro"`, hoặc `"rw"` |
| `GOCLAW_SANDBOX_SCOPE` | `"session"`, `"agent"`, hoặc `"shared"`. Với mọi giá trị, mỗi session đều có container riêng |
| `GOCLAW_SANDBOX_MEMORY_MB` | Giới hạn memory (MB) |
| `GOCLAW_SANDBOX_CPUS` | Giới hạn CPU (float, ví dụ `"1.5"`) |
| `GOCLAW_SANDBOX_TIMEOUT_SEC` | Timeout thực thi (giây) |
| `GOCLAW_SANDBOX_NETWORK` | `"true"` để bật truy cập mạng container |

---

## Concurrency / Scheduler

Giới hạn lane-based cho số lượng agent chạy đồng thời.

| Biến | Mặc định | Mô tả |
|------|----------|-------|
| `GOCLAW_LANE_MAIN` | `30` | Số lượng main agent chạy đồng thời tối đa |
| `GOCLAW_LANE_SUBAGENT` | `50` | Số lượng subagent chạy đồng thời tối đa |
| `GOCLAW_LANE_TEAM` | `100` | Số lượng team run chạy đồng thời tối đa (task được giao cho thành viên team). Tên cũ `GOCLAW_LANE_DELEGATE` chỉ được đọc khi biến này chưa được đặt |
| `GOCLAW_LANE_CRON` | `30` | Số lượng cron job chạy đồng thời tối đa |

---

## Telemetry (OpenTelemetry)

Cần build tag `otel` (`go build -tags otel`).

| Biến | Mô tả |
|------|-------|
| `GOCLAW_TELEMETRY_ENABLED` | `"true"` để bật OTLP export |
| `GOCLAW_TELEMETRY_ENDPOINT` | OTLP endpoint (ví dụ `localhost:4317`) |
| `GOCLAW_TELEMETRY_PROTOCOL` | `"grpc"` (mặc định) hoặc `"http"` |
| `GOCLAW_TELEMETRY_INSECURE` | `"true"` để bỏ qua TLS verification |
| `GOCLAW_TELEMETRY_SERVICE_NAME` | OTEL service name. Mặc định: `goclaw-gateway` |

---

## Tailscale

Cần build tag `tsnet` (`go build -tags tsnet`).

| Biến | Mô tả |
|------|-------|
| `GOCLAW_TSNET_HOSTNAME` | Tên máy Tailscale (ví dụ `goclaw-gateway`). Bắt buộc: thiếu biến này, Tailscale listener không khởi động |
| `GOCLAW_TSNET_AUTH_KEY` | Tailscale auth key — không bao giờ lưu trong config.json |
| `GOCLAW_TSNET_DIR` | Thư mục state lâu dài |

---

## Debugging & Tracing

| Biến | Mô tả |
|------|-------|
| `GOCLAW_LOG_LEVEL` | `debug`, `info` (mặc định), `warn`, hoặc `error` |
| `GOCLAW_LOG_FILE` | Ghi log thêm vào file này. Mặc định: `/var/log/goclaw/goclaw.log` khi `/var/log/goclaw` tồn tại, ngược lại chỉ ghi ra stdout |
| `GOCLAW_TRACE_VERBOSE` | Đặt `1` để log toàn bộ LLM input trong trace span |
| `GOCLAW_BROWSER_REMOTE_URL` | Kết nối remote browser qua Chrome DevTools Protocol URL. Tự bật browser tool |
| `GOCLAW_REDIS_DSN` | Chuỗi kết nối Redis (ví dụ `redis://redis:6379/0`). Cần build với `-tags redis` |

---

## Ví dụ `.env.local` tối giản

`goclaw onboard` tạo file này với ba giá trị bắt buộc; hãy tự thêm các dòng tùy chọn. Mọi dòng đều cần `export`, để `source .env.local` truyền các giá trị cho `goclaw`. Giữ file này ngoài version control.

```bash
# Bắt buộc
export GOCLAW_POSTGRES_DSN=postgres://user:pass@localhost:5432/goclaw?sslmode=disable
export GOCLAW_GATEWAY_TOKEN=your-gateway-token
export GOCLAW_ENCRYPTION_KEY=your-base64-32-byte-key   # openssl rand -base64 32

# LLM provider (tùy chọn; bạn cũng có thể thêm trong dashboard)
# export GOCLAW_OPENROUTER_API_KEY=sk-or-...
# export GOCLAW_ANTHROPIC_API_KEY=sk-ant-...
# export GOCLAW_OPENAI_API_KEY=sk-...

# Debug (tùy chọn)
# export GOCLAW_TRACE_VERBOSE=1
```

---

## Tiếp theo

- [Config Reference](/config-reference) — các field `config.json` tương ứng mỗi danh mục
- [CLI Commands](/cli-commands) — `goclaw onboard` tự tạo `.env.local`
- [Database Schema](/database-schema) — secrets được lưu mã hóa trong PostgreSQL như thế nào

<!-- goclaw-source: d85bf171 | cập nhật: 2026-06-07 -->
