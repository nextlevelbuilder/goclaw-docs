> Bản dịch từ [English version](/dashboard-tour)

# Web Dashboard Tour

> Hướng dẫn trực quan về management dashboard của GoClaw.

## Tổng quan

Web dashboard cung cấp giao diện point-and-click cho mọi thứ bạn có thể làm với file config. Được xây dựng bằng React và kết nối với HTTP API của GoClaw.

## Truy cập Dashboard

### Với Docker Compose

Image mặc định đã tích hợp sẵn dashboard, trên cùng port với gateway:

```bash
docker compose -f docker-compose.yml \
  -f docker-compose.postgres.yml up -d
```

Mở `http://localhost:18790` trên trình duyệt.

Để phục vụ dashboard qua một nginx container riêng, thêm `-f docker-compose.selfservice.yml` và mở `http://localhost:3000` thay thế.

### Build từ source

```bash
cd ui/web
pnpm install
pnpm dev
# Dashboard chạy tại http://localhost:5173
```

Cho production:

```bash
pnpm build
# Serve thư mục dist/ với bất kỳ static file server nào
```

## Dashboard Sidebar

Dashboard tổ chức các tính năng thành các nhóm trong sidebar.

### Core

#### Overview

Dashboard tổng quan hệ thống với các số liệu chính.

#### Chat

Giao diện chat thử nghiệm — tương tác với bất kỳ agent nào trực tiếp từ trình duyệt.

#### Agents

Tạo, sửa, và xóa agent. Mỗi agent card hiển thị:
- Tên và trạng thái
- Provider và model
- Tóm tắt chuyên môn
- Prompt mode, badge evolving/static, và context window

Nhấn vào agent để mở trang chi tiết với các tab:
- **Agent** — Danh tính, provider và model, cài đặt prompt, skill, và capabilities (subagent và tool policy)
- **Files** — File ngữ cảnh (IDENTITY.md, USER.md, v.v.)
- **Permissions** — Cấp hoặc từ chối quyền cho user cụ thể để chỉnh sửa loại config của agent (`file_writer`, `heartbeat`, `cron`, `context_files`), theo phạm vi DM, tất cả nhóm, hoặc nhóm cụ thể. Có nút "Check Access" để kiểm tra quyền hiệu lực của user trước khi lưu. Xem [Config Permissions System](/deploy-security).
- **Evolution** — Lịch sử tiến hóa của agent
- **Hooks** — Quality-gate hook cho agent này
- **Instances** — Các instance agent được định nghĩa trước (chỉ hiện với predefined agent)

Hộp thoại **Advanced**, mở từ header của agent, chứa reasoning, sandbox, compaction, và mục **Model Fallback** (danh sách provider/model dự phòng theo thứ tự kéo-thả, kích hoạt khi model chính không khả dụng).

#### Agent Teams

Tạo agent team cho các tác vụ cộng tác. Danh sách team hỗ trợ chuyển đổi xem dạng card/list. Tab **Agent Links** trên cùng trang cấu hình những agent nào có thể delegate cho nhau.

<!-- TODO: Screenshot — Team kanban board với task card -->

Nhấn vào team để xem **kanban board**:
- **Board** — Bảng task trực quan với cột cho mỗi trạng thái (pending, blocked, in_progress, completed, failed, cancelled)
- **Members** — Gán agent vào team, xem thông tin thành viên kèm metadata và emoji agent; emoji của agent hiển thị trong board toolbar
- **Tasks** — Danh sách task với bộ lọc, quy trình phê duyệt (approve/reject), và blocker escalation
- **Workspace** — Workspace file dùng chung với lazy-load folder và kiểm soát độ sâu storage
- **Settings** — Cấu hình team, blocker escalation, escalation mode, workspace scope

### Conversations

#### Sessions

Xem session đang hoạt động và lịch sử. Xem conversation history theo user, theo agent, theo channel.

#### Pending Messages

Hàng đợi tin nhắn chưa xử lý đang chờ agent phản hồi.

#### Contacts

Quản lý danh bạ người dùng trên tất cả các channel.

### Connectivity

#### Channels

Bật và cấu hình các channel nhắn tin:
- **Telegram** — Bot token, danh sách user/group được phép
- **Discord** — Bot token, cài đặt guild
- **WhatsApp** — QR code kết nối
- **Zalo** — App credentials
- **Zalo Personal** — Tích hợp tài khoản Zalo cá nhân
- **Feishu / Lark** — App ID và secret
- **Slack** — Bot token, cài đặt workspace

#### Nodes

Quản lý và ghép nối gateway node. Ghép nối phiên trình duyệt với gateway instance bằng mã ghép nối 8 ký tự. Hiển thị badge với số lượng yêu cầu ghép nối đang chờ.

### Capabilities

#### Skills

Upload file `SKILL.md` để agent có thể khám phá và sử dụng. Skills có thể tìm kiếm bằng semantic matching — agent tìm đúng skill dựa trên yêu cầu của người dùng.

Danh sách skills hỗ trợ **thao tác hàng loạt** qua thanh công cụ selection xuất hiện khi chọn một hoặc nhiều skill:
- **Enable** — kích hoạt các skill đã chọn
- **Disable** — tắt các skill đã chọn
- **Grant to All Agents** — áp dụng các custom skill đã chọn cho mọi agent trong tenant (chỉ với custom skill)
- **Delete** — xóa vĩnh viễn các custom skill đã chọn

#### Builtin Tools

Duyệt 34 tool tích hợp sẵn của GoClaw. Bật/tắt từng tool và cấu hình settings (bao gồm Knowledge Graph, media provider chain, và web fetch extractor chain).

#### MCP Servers

Kết nối Model Context Protocol server để mở rộng khả năng của agent vượt ra ngoài các tool tích hợp.

**Ví dụ:** Nếu bạn chạy một server knowledge base nội bộ, bạn có thể kết nối qua MCP để GoClaw agent tự động truy vấn tài liệu riêng của bạn.

Thêm server URL, xem các tool có sẵn, và kiểm tra kết nối.

#### TTS (Text-to-Speech)

Cấu hình dịch vụ Text-to-Speech. Các provider hỗ trợ: OpenAI, ElevenLabs, Edge, MiniMax, Google Gemini.

#### Cron Jobs

<!-- TODO: Screenshot — Trang chi tiết cron được thiết kế lại với markdown rendering -->

Lên lịch tác vụ qua trang chi tiết được thiết kế lại với hỗ trợ markdown. Điền tên, chọn agent, chọn loại lịch, và viết message cho agent biết cần làm gì. Ba loại lịch:
- **Every** — chạy theo khoảng thời gian cố định (tính bằng giây)
- **Cron** — chạy theo cron expression (ví dụ `0 9 * * *`)
- **Once** — chạy một lần sau một khoảng delay ngắn

**Ví dụ:**
- **Name:** `daily-feedback`
- **Agent ID:** agent assistant của bạn
- **Schedule Type:** Cron — `0 9 * * *`
- **Message:** "Tóm tắt phản hồi khách hàng hôm qua và gửi email cho tôi."

### Data

#### Memory

Quản lý tài liệu bộ nhớ vector sử dụng pgvector. Lưu trữ, tìm kiếm và quản lý tài liệu mà agent có thể truy xuất qua semantic search.

#### Knowledge Graph

Quản lý knowledge graph — xem và quản lý mối quan hệ thực thể mà agent xây dựng qua các cuộc hội thoại.

#### Vault

Knowledge Vault — lưu trữ và quản lý tài liệu có cấu trúc (ghi chú, tài liệu tham khảo, hướng dẫn) mà agent có thể liên kết và truy xuất. Tính năng:
- Danh sách tài liệu có phân trang (100 mục/trang, điều hướng Previous/Next với chỉ báo "Đang hiển thị X-Y trong tổng Z")
- Dropdown lọc theo team bên cạnh bộ chọn agent để lọc tài liệu đa team
- Knowledge graph tương tác hiển thị mối quan hệ tài liệu
- Liên kết tài liệu đến từ wikilink trong văn bản và từ quá trình enrichment chạy nền; agent đọc vault bằng tool `vault_search` và `vault_read`

#### Storage

Quản lý file và storage cho các file được agent hoặc người dùng upload.

### Monitoring

#### Traces

Lịch sử gọi LLM bao gồm:
- Lượng token dùng và theo dõi chi phí
- Cặp request/response
- Chuỗi tool call
- Số liệu latency

#### Events

Luồng sự kiện real-time — theo dõi hoạt động agent, tool call và sự kiện hệ thống khi chúng xảy ra.

#### Activity

Lịch sử vòng đời agent — hiển thị khi nào agent được tạo, cập nhật, hoặc xóa, kèm timestamp và thông tin người thực hiện.

#### Usage

Số liệu sử dụng và theo dõi chi phí — giám sát lượng token tiêu thụ, API call và chi phí theo agent/channel. Truy cập qua tab **Usage** trên trang Overview, không phải mục riêng trong sidebar.

#### Logs

Log hệ thống để debug và giám sát hoạt động gateway.

### System

#### Packages

Quản lý runtime package được cài trong Docker container. Trang dùng **bố cục 4 tab**:
- **System** — gói apk (quản lý bởi binary `pkg-helper` có quyền root qua Unix socket)
- **Python** — gói pip
- **Node** — gói npm
- **GitHub** — binary từ GitHub release, cài qua bộ cài GitHub tích hợp

Tất cả tab hiển thị phiên bản đã cài và cho phép cài/gỡ mà không cần build lại image. Phần cập nhật ở đầu trang liệt kê các bản nâng cấp từ mọi nguồn (pip, npm, GitHub). Tab **CLI Credentials** cũng được nhúng vào đây dành cho admin — xem [CLI Credentials](#cli-credentials) bên dưới.

#### Providers

<!-- TODO: Screenshot — Trang chi tiết provider được thiết kế lại -->

Quản lý LLM provider với trang chi tiết hiện đại được thiết kế lại. Tạo, cấu hình và xác minh provider. Hỗ trợ Anthropic (native), OpenAI, Azure OpenAI với Foundry headers, và 20+ provider khác. Hiển thị phiên bản server trong trạng thái kết nối sidebar.

#### Config

Sửa cấu hình gateway. Cùng các cài đặt có trong file config JSON5, nhưng với trình soạn thảo trực quan.

#### Approvals

Quản lý quy trình Exec Approval — xem xét và chấp thuận/từ chối việc thực thi tool cần xác nhận của người dùng.

#### CLI Credentials

Quản lý thông tin xác thực CLI cho truy cập dòng lệnh an toàn vào GoClaw. Mỗi binary đã đăng ký có dialog **Grants** để gán quyền theo từng agent:
- Chọn agent, đặt tùy chọn regex `deny_args` và `deny_verbose`, và timeout per-agent
- Mục **Env override** — khi bật "Override binary defaults", thêm cặp key/value biến môi trường theo grant để gateway inject khi agent đó chạy binary. Các key bị từ chối (ví dụ: `PATH`, `LD_PRELOAD`, `GOCLAW_*`) bị chặn phía server và được đánh dấu trực tiếp trong giao diện
- **Reveal** — nếu grant đã có env var được đặt, nhấn biểu tượng mắt để lấy giá trị plaintext hiện tại qua `POST .../env:reveal` (có giới hạn tốc độ). Giá trị bị xóa khỏi state khi đóng dialog

Dialog này cũng có thể mở trực tiếp từ tab **CLI Credentials** trong trang Packages (chỉ dành cho admin).

#### API Keys

Quản lý API key cho truy cập lập trình — tạo, thu hồi và gán role cho key. Key dùng định dạng tiền tố `goclaw_` và hỗ trợ scope dựa trên role (admin, operator, viewer).

#### Workstations

Đăng ký và quản lý mục tiêu thực thi từ xa. Agent gọi tool `workstation_exec` để chạy lệnh trên workstation được liên kết. Dialog tạo mới nhận:
- **Name** và **Key** (slug, ví dụ: `my-dev-server`)
- **Loại backend**: `ssh` (host, port, user, tùy chọn identity file) hoặc `docker` (tên container, tùy chọn Docker host)

Sau khi tạo, kiểm tra kết nối bằng nút **Test**. Xem [Workstations](/advanced/workstations) để biết mô hình phân quyền và nhật ký kiểm tra hoạt động đầy đủ.

#### Tenants (Chế độ Multi-Tenant)

<!-- TODO: Screenshot — Trang quản trị tenant -->

Quản lý tenant trong chế độ triển khai SaaS — tạo tenant, gán user, cấu hình ghi đè riêng theo tenant cho provider, tool, skill, và MCP server. Chỉ hiển thị khi chạy ở chế độ multi-tenant.

## Desktop Edition

Desktop Edition là ứng dụng native (xây dựng bằng Wails) bao bọc toàn bộ dashboard trong một cửa sổ độc lập. Nó có thêm các tính năng không có trong web dashboard thông thường.

### Hiển thị phiên bản

Phần header của sidebar hiển thị phiên bản ứng dụng hiện tại bên cạnh logo GoClaw theo định dạng monospace (ví dụ: `v1.2.3`). Nhấn badge **Lite** để mở modal so sánh các edition.

### Kiểm tra cập nhật

Cạnh số phiên bản có một nút làm mới (↻):

- Nhấn để kiểm tra xem có phiên bản mới hơn không
- Khi đang kiểm tra, nút hiển thị `...`
- Nếu tìm thấy bản cập nhật, hiện số phiên bản mới (ví dụ: `v1.3.0`)
- Nếu đã dùng bản mới nhất, hiện `✓`
- Nếu kiểm tra thất bại, hiện `✗`

Edition Lite hỗ trợ tối đa 5 agent. Khi đạt giới hạn, nút "New agent" bị vô hiệu hóa.

### Update Banner

Khi phát hiện phiên bản mới tự động (qua sự kiện nền), một banner xuất hiện ở đầu ứng dụng:

- **Available** — hiển thị phiên bản mới kèm nút "Update Now". Nhấn để tải xuống và cài đặt.
- **Downloading** — hiển thị spinner trong khi đang tải bản cập nhật.
- **Done** — hiển thị nút "Restart Now". Nhấn để áp dụng bản cập nhật.
- **Error** — hiển thị nút "Retry". Banner có thể đóng bằng nút X.

### Modal Cài đặt Team

Mở Team Settings từ giao diện Agent Teams. Modal có ba phần:

**Thông tin Team**
- Sửa tên và mô tả team
- Xem trạng thái hiện tại và lead agent

**Thành viên**
- Danh sách tất cả thành viên team với role của họ (lead, reviewer, member)
- Thêm thành viên mới bằng cách tìm kiếm agent trong combobox
- Xóa thành viên không phải lead (di chuột để hiện nút xóa)

**Thông báo**
Bật/tắt thông báo theo từng loại sự kiện:
- `dispatched` — task được giao cho agent
- `progress` — cập nhật tiến độ task
- `failed` — task thất bại
- `completed` — task hoàn thành
- `new_task` — task mới được thêm vào team

Chế độ thông báo:
- **Direct** — cập nhật được gửi thẳng đến chat channel của user
- **Leader** — cập nhật đi qua lead agent, agent này diễn đạt lại cho user

### Modal Chi tiết Task

Nhấn vào bất kỳ task card nào để mở modal Task Detail. Modal hiển thị:

- **Identifier** — ID ngắn của task (badge monospace)
- **Badge trạng thái** — trạng thái hiện tại với màu sắc tương ứng; hiện badge "Running" có animation nếu đang thực thi
- **Thanh tiến độ** — hiển thị phần trăm và bước hiện tại (khi task đang chạy)
- **Metadata grid** — độ ưu tiên, agent được giao, loại task, thời gian tạo/cập nhật
- **Blocked by** — danh sách ID task đang chặn, hiển thị dưới dạng badge màu vàng
- **Description** — phần có thể thu gọn với markdown rendering
- **Result** — phần có thể thu gọn với markdown rendering (khi task hoàn thành)
- **Attachments** — phần có thể thu gọn liệt kê các file đính kèm; mỗi mục hiện tên file, dung lượng và nút Download

Hành động ở footer:
- **Assign to** — combobox để giao lại task cho thành viên khác trong team (chỉ hiện với task chưa kết thúc)
- **Delete** — chỉ hiện với task đã completed/failed/cancelled; hiện hộp thoại xác nhận trước khi xóa

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|--------|-----------|
| Dashboard không load | Kiểm tra container `goclaw` đang chạy bằng `docker compose ps`, sau đó mở port 18790 (port 3000 chỉ khi dùng self-service overlay) |
| Không kết nối được API | Xác minh `GOCLAW_GATEWAY_TOKEN` đặt đúng |
| Thay đổi không phản ánh | Hard refresh trình duyệt (Ctrl+Shift+R) |

## Tiếp theo

- [Configuration](/configuration) — Sửa cài đặt qua file config thay thế
- [GoClaw hoạt động như thế nào](/how-goclaw-works) — Hiểu về kiến trúc
- [Agents Explained](/agents-explained) — Tìm hiểu về loại agent

<!-- goclaw-source: 392f0fda | cập nhật: 2026-05-21 -->
<!-- TODO: Screenshots cần cho v2.x UI — chạy instance GoClaw và chụp:
  1. Team kanban board với task card trong các cột
  2. Trang chi tiết cron với markdown rendering
  3. Trang chi tiết provider (thiết kế lại)
  4. Trang quản trị tenant (chế độ multi-tenant)
  5. Trang chat với media gallery và image download overlay
  6. Sidebar hiển thị phiên bản server trong trạng thái kết nối
  7. Trang đăng nhập với theme toggle
-->
