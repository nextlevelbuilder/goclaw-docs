> Bản dịch từ [English version](/skills)

# Skills

> Đóng gói kiến thức tái sử dụng vào file Markdown để agent tự tìm và đọc khi tác vụ cần đến.

## Tổng quan

Một skill là một thư mục chứa file `SKILL.md`. Khi agent chạy, GoClaw thêm danh sách `<available_skills>` vào system prompt với tên, mô tả (tối đa 200 ký tự) và vị trí file của mỗi skill mà agent có quyền truy cập. Agent đọc toàn bộ `SKILL.md` bằng `read_file` khi một skill khớp với tác vụ, nên bạn không cần lặp lại kiến thức đó trong mỗi cuộc hội thoại.

Skills hữu ích để mã hóa các quy trình lặp lại, hướng dẫn sử dụng tool, kiến thức domain, hoặc quy ước code mà agent nên tuân theo cho một loại tác vụ nhất định. Hãy viết `description` rõ ràng: đó là căn cứ để agent quyết định có đọc skill hay không.

## Định dạng SKILL.md

Mỗi skill nằm trong thư mục riêng. Tên thư mục là **slug** của skill — định danh duy nhất dùng cho lọc và tìm kiếm.

```
~/.goclaw/data/skills/
└── code-reviewer/
    └── SKILL.md
```

File `SKILL.md` có block YAML frontmatter tùy chọn theo sau là nội dung skill:

```markdown
---
name: Code Reviewer
description: Guidelines for reviewing pull requests — style, security, and performance checks.
---

## How to Review Code

When asked to review code, always check:
1. **Security** — SQL injection, XSS, hardcoded secrets
2. **Error handling** — all errors returned or logged
3. **Tests** — new logic has corresponding test coverage

Use `{baseDir}` to reference files alongside this SKILL.md:
- Checklist: {baseDir}/review-checklist.md
```

Placeholder `{baseDir}` đại diện cho thư mục skill. Nó được thay bằng đường dẫn tuyệt đối khi skill được kích hoạt bằng slash command. Khi agent mở `SKILL.md` bằng `read_file`, agent thấy placeholder đúng như đã viết.

> **Multiline block**: YAML frontmatter hỗ trợ chuỗi nhiều dòng cho `description` bằng ký hiệu `|`. Hữu ích khi mô tả skill dài mà không bị giới hạn dòng YAML.

**Các trường frontmatter:**

| Trường | Mô tả |
|---|---|
| `name` | Tên hiển thị dễ đọc (mặc định là tên thư mục) |
| `description` | Tóm tắt một dòng dùng bởi `skill_search` để khớp truy vấn |

## Phân cấp 6 tầng

GoClaw tải skill từ sáu vị trí theo thứ tự ưu tiên. Skill ở vị trí ưu tiên cao hơn ghi đè skill cùng slug từ vị trí thấp hơn:

| Ưu tiên | Vị trí | Nhãn nguồn |
|---|---|---|
| 1 (cao nhất) | `<workspace>/skills/` | `workspace` |
| 2 | `<workspace>/.agents/skills/` | `agents-project` |
| 3 | `~/.agents/skills/` | `agents-personal` |
| 4 | `~/.goclaw/data/skills/` (hoặc `GOCLAW_SKILLS_DIR`) | `global` |
| 5 | `~/.goclaw/data/skills-store/` (DB-seeded, versioned) | `managed` |
| 6 (thấp nhất) | Tích hợp sẵn (đóng gói với binary) | `builtin` |

Cả hai đường dẫn `~/.goclaw/data` đều theo thư mục dữ liệu (`GOCLAW_DATA_DIR`); trong Docker image, thư mục này là `/app/data`. Docker image cũng đặt `GOCLAW_SKILLS_DIR`: `/app/data/skills` với `docker-compose.yml` đi kèm, ngược lại là `/app/skills`.

Skills upload qua Dashboard được lưu trong `~/.goclaw/data/skills-store/` theo cấu trúc thư mục có phiên bản (`<slug>/<version>/SKILL.md`). Chúng hoạt động ở mức `managed` — cao hơn builtin nhưng thấp hơn bốn tầng file-system. Loader luôn phục vụ phiên bản có số cao nhất cho mỗi slug.

**Ví dụ về precedence:** nếu bạn có skill `code-reviewer` cả trong `~/.goclaw/data/skills/` và `<workspace>/skills/`, phiên bản workspace sẽ thắng.

## Hot Reload

GoClaw theo dõi tất cả thư mục skill bằng `fsnotify`. Khi bạn tạo, sửa, hoặc xóa `SKILL.md`, thay đổi được áp dụng trong vòng 500ms — không cần khởi động lại. Watcher tăng bộ đếm version nội bộ; agent so sánh version cache của mình trên mỗi request và reload skill nếu bộ đếm thay đổi.

```
# Đặt skill mới vào — không cần khởi động lại
mkdir -p ~/.goclaw/data/skills/my-new-skill
printf -- '---\nname: My Skill\ndescription: Does something useful.\n---\n\n## Instructions\n...\n' \
  > ~/.goclaw/data/skills/my-new-skill/SKILL.md
```

> **Skill chỉ tồn tại trên đĩa không được liệt kê trong system prompt.** Prompt chỉ liệt kê các skill đã đăng ký trong database mà agent có quyền truy cập. Agent vẫn có thể tìm tới skill chỉ có trên đĩa qua `skill_search`, hoặc bạn có thể kích hoạt nó bằng slash command. Để skill được liệt kê trong prompt, hãy upload qua Dashboard và cấp quyền cho agent.

## Kích hoạt bằng Slash Command

Thay vì chờ agent tự khám phá một skill qua `skill_search`, bạn có thể kích hoạt nó một cách tường minh bằng cách bắt đầu tin nhắn chat với một slash command. Tính năng này được bật mặc định.

```
/code-reviewer review this PR
/use sql-style format these queries
/list-skills
/help code-reviewer
```

**Các dạng được hỗ trợ:**

| Lệnh | Tác dụng |
|---|---|
| `/<skill-slug> <yêu cầu của bạn>` | Kích hoạt skill theo slug (hoặc tên hiển thị) và xem phần còn lại của tin nhắn là input cho skill |
| `/use <skill> <yêu cầu>` | Giống như trên, dạng động từ tường minh (`/activate` cũng dùng được) |
| `/list-skills` | Yêu cầu agent liệt kê tất cả skill có sẵn |
| `/help <skill>` | Yêu cầu agent giải thích một skill và cách dùng nó |

Khi một skill được kích hoạt, GoClaw nạp `SKILL.md` của nó vào lượt hiện tại và giới hạn agent trong phạm vi skill đó cho yêu cầu này.

**Quy tắc khớp:**

- **Khớp chính xác** được ưu tiên trước — slug hoặc tên hiển thị (không phân biệt hoa thường) được khớp trực tiếp. `/code-reviewer` khớp với skill `code-reviewer`.
- **Khớp một phần (prefix)** là tùy chọn (mặc định tắt). Khi được bật, `/code` khớp với `code-reviewer` nếu đó là kết quả khớp prefix duy nhất.
- **Bảo vệ chống nhập nhằng** — nếu hai skill có độ khớp ngang nhau (khớp cùng độ dài), lệnh được coi là *không khớp* thay vì đoán bừa.

**Không khớp:** nếu không tìm thấy skill được yêu cầu, GoClaw chạy tìm kiếm tương đồng mờ (edit-distance, tối đa 3 gợi ý) và yêu cầu agent báo cho bạn biết skill không tìm thấy đồng thời gợi ý các skill gần nhất có sẵn. Hành vi gợi ý này được bật mặc định. Nếu không có skill nào tương tự, tin nhắn được xử lý như một prompt thông thường.

**Cấu hình** (tất cả đều tùy chọn):

| Khóa config | Env / system config | Mặc định | Tác dụng |
|---|---|---|---|
| `skills.slash_commands.enabled` | `skills.slash_commands.enabled` | `true` | Công tắc tổng |
| `skills.slash_commands.prefix` | `skills.slash_commands.prefix` | `/` | Ký tự prefix kích hoạt (một ký tự) |
| `skills.slash_commands.partial_matching` | `skills.slash_commands.partial_matching` | `false` | Cho phép khớp prefix |
| `skills.slash_commands.suggest_not_found` | `skills.slash_commands.suggest_not_found` | `true` | Gợi ý lựa chọn thay thế khi không khớp |

> Những tin nhắn trông giống đường dẫn file (chứa `/`, `\`, hoặc `.` trong token đầu tiên, ví dụ `/etc/hosts`) **không** được coi là slash command và được giữ nguyên không đổi.

## Upload qua Dashboard

Vào **Skills → Upload** và kéo thả file ZIP. ZIP có thể chứa **một skill** hoặc **nhiều skill** trong một archive duy nhất:

```
# Một skill — SKILL.md ở root
my-skill.zip
└── SKILL.md

# Một skill — nằm trong một thư mục
my-skill.zip
└── code-reviewer/
    ├── SKILL.md
    └── review-checklist.md

# Multi-skill ZIP — upload nhiều skill cùng lúc
skills-bundle.zip
└── skills/
    ├── code-reviewer/
    │   ├── SKILL.md
    │   └── metadata.json
    └── sql-style/
        ├── SKILL.md
        └── metadata.json
```

Skills được upload lưu trong cấu trúc thư mục có version dưới thư mục skills được quản lý (`~/.goclaw/data/skills-store/` theo mặc định):

```
~/.goclaw/data/skills-store/<slug>/<version>/SKILL.md
```

Metadata (tên, mô tả, visibility, grants) lưu trong PostgreSQL; nội dung file lưu trên đĩa. GoClaw luôn phục vụ version có số cao nhất. Các version cũ được giữ để rollback.

Skills được upload qua Dashboard mặc định có visibility **internal** — có thể truy cập ngay khi bạn cấp quyền cho agent hoặc user.

### Giới hạn Kích thước Upload

Việc upload ZIP skill (qua Dashboard và `POST /v1/skills/upload`) bị giới hạn bởi một mức kích thước cấu hình được. Mặc định là **20 MB**, và giá trị hiệu lực luôn được kẹp trong khoảng **1–500 MB**.

Giới hạn được giải quyết theo thứ tự ưu tiên sau (cao nhất trước):

1. **Override theo tenant** — khóa system config `skills.max_upload_size_mb` (đặt riêng cho từng tenant)
2. **Frontmatter trong SKILL.md** — trường `max_upload_size_mb` trong frontmatter của skill
3. **Mặc định của gateway** — biến môi trường `GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB` hoặc `skills.max_upload_size_mb` trong file config (mặc định về 20 MB)

```yaml
# Nâng giới hạn cho một skill qua frontmatter SKILL.md của nó
---
name: large-skill
description: Ships large reference assets.
max_upload_size_mb: 100
---
```

```bash
# Đặt mặc định toàn gateway qua biến môi trường
export GOCLAW_SKILLS_MAX_UPLOAD_SIZE_MB=128
```

Các upload vượt quá giới hạn đã giải quyết sẽ bị từ chối với lỗi kiểu `skill ZIP size 42.0 MB exceeds 20 MB limit`. Giới hạn này không áp dụng cho `POST /v1/skills/import`, endpoint này có giới hạn cố định 500 MB.

## Import qua API

Endpoint `POST /v1/skills/import` chấp nhận archive **`tar.gz`** do [export skill](#export--tải-xuống-có-chọn-lọc) tạo ra: mỗi skill một thư mục `skills/<slug>/`, mỗi thư mục có `metadata.json` và `SKILL.md`, cùng `grants.jsonl` tùy chọn. Endpoint không chấp nhận file ZIP.

Import có các giới hạn sau:

- Chỉ `SKILL.md` được import. Các file đi kèm như script và tài liệu tham khảo bị bỏ.
- Skill có slug đã tồn tại sẽ bị bỏ qua; chỉ các grant của nó được áp dụng.
- Skill được import sẽ được đăng ký trong database, nhưng file của nó được ghi bên ngoài cấu trúc thư mục có version, nên agent không tải được.

Để chuyển skill hoạt động được giữa các gateway, hãy export với `format=zip` rồi upload file ZIP trong Dashboard.

**Import thông thường (JSON response):**

```bash
curl -X POST http://localhost:18790/v1/skills/import \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@skills-export.tar.gz"
```

Trả về JSON `SkillsImportSummary`:

```json
{
  "skills_imported": 2,
  "skills_skipped": 0,
  "grants_applied": 3
}
```

**Import streaming với SSE progress (`?stream=true`):**

```bash
curl -X POST "http://localhost:18790/v1/skills/import?stream=true" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/event-stream" \
  -F "file=@skills-export.tar.gz"
```

Với `?stream=true`, server gửi Server-Sent Events (SSE) khi xử lý từng skill:

```
event: progress
data: {"phase":"skill","status":"running","detail":"code-reviewer"}

event: progress
data: {"phase":"skill","status":"done","detail":"code-reviewer"}

event: complete
data: {"skills_imported":2,"skills_skipped":0,"grants_applied":3}
```

**Idempotency dựa trên hash:** Endpoint upload dùng hash SHA-256 của nội dung `SKILL.md` để deduplication. Nếu cùng nội dung `SKILL.md` được upload lại (dù đóng gói trong ZIP khác), không có version mới nào được tạo — version hiện có được giữ nguyên. Chỉ khi nội dung `SKILL.md` thực sự thay đổi mới tạo version mới.

> **File đi kèm inline qua `skill_manage`:** Agent có bật skill evolution cũng có thể tạo các file văn bản đi kèm nhỏ inline (không cần ZIP) bằng cách truyền object `files` cho tool `skill_manage` — khóa theo đường dẫn tương đối, ví dụ `references/guide.md`. Mỗi file văn bản inline bị giới hạn **2 MB**, và bộ xác thực đường dẫn từ chối đường dẫn tuyệt đối, đường dẫn ổ đĩa Windows (`C:\...`), null byte, traversal `..`, ghi đè `SKILL.md`, dotfile/dotdir, và system artifact (ví dụ `.git`). Xem [Agent Evolution](agent-evolution.md) để biết chi tiết.

## Export & Tải Xuống Có Chọn Lọc

Bạn có thể export skill thành archive `tar.gz` (mặc định của API) hoặc ZIP — toàn bộ skill hoặc một tập con tự chọn — từ Dashboard hoặc API.

**Xem trước trước khi build** — `GET /v1/skills/export/preview` trả về số lượng *sẽ* được export mà không build archive, để UI hiển thị "N skill, M sẽ được bao gồm" trước khi bạn xác nhận:

```bash
curl "http://localhost:18790/v1/skills/export/preview" \
  -H "Authorization: Bearer $TOKEN"
```

**Export skill đã chọn** — truyền các skill ID cụ thể để chỉ export những skill đó, cùng cờ tùy chọn `include_system` để bao gồm skill bundled/system và `format` (`tar.gz` hoặc `zip`):

```bash
# Export hai skill cụ thể, loại trừ system skill
curl "http://localhost:18790/v1/skills/export?ids=SKILL_ID_1,SKILL_ID_2&include_system=false&format=zip" \
  -H "Authorization: Bearer $TOKEN" -o skills-export.zip
```

Với export lớn, thêm `stream=true` vào request export. Khi đó server build archive trước và stream Server-Sent Events trong quá trình. Khi hoàn tất, server trả về `download_url` trỏ tới endpoint token dùng một lần:

```
event: complete
data: {"download_url":"/v1/export/download/TOKEN","file_name":"goclaw-skills-export-20260101-1200.zip"}
```

```bash
# Tải archive đã build bằng token trả về
curl "http://localhost:18790/v1/export/download/TOKEN" \
  -H "Authorization: Bearer $TOKEN" -o skills-export.zip
```

**Dashboard:** trang **Skills** có thanh công cụ chọn hàng loạt — tích các skill bạn muốn, rồi **Export selected** để chỉ tải những skill đó.

## Access Mode & Effective Access

**Access mode** của skill chính là [mức visibility](#các-mức-visibility) của nó: cùng một cài đặt, kiểm soát mức độ tiếp cận rộng rãi của skill. Admin đọc và thiết lập qua các endpoint access:

| Method | Path | Mô tả |
|---|---|---|
| `GET` | `/v1/skills/{id}/access` | Hiển thị visibility và grants của skill |
| `PATCH` | `/v1/skills/{id}/access` | Thiết lập access mode bằng `mode` hoặc `visibility` (`private`, `internal`, hoặc `public`) |
| `GET` | `/v1/skills/{id}/access/effective` | Giải thích access hiệu lực cho một skill, theo agent và user |
| `GET` | `/v1/skills/access/effective` | Giải thích access hiệu lực trên tất cả skill cho một agent và user |

```bash
# Đặt access mode của skill thành internal
curl -X PATCH "http://localhost:18790/v1/skills/{id}/access" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "internal"}'

# Giải thích vì sao một agent/user tiếp cận được hoặc không tiếp cận được skill
curl "http://localhost:18790/v1/skills/{id}/access/effective?agent_id=AGENT_UUID&user_id=user@example.com" \
  -H "Authorization: Bearer $TOKEN"
```

### Endpoint Dependency Theo Từng Skill

Ngoài rescan toàn gateway, bạn có thể kiểm tra và quản lý dependency cho từng skill riêng lẻ:

| Method | Path | Mô tả |
|---|---|---|
| `GET` | `/v1/skills/{id}/dependencies` | Trạng thái dependency hiện tại của skill |
| `POST` | `/v1/skills/{id}/dependencies/scan` | Quét lại dependency đã khai báo và phát hiện |
| `POST` | `/v1/skills/{id}/dependencies/check` | Kiểm tra từng dependency có resolve được lúc runtime không |
| `POST` | `/v1/skills/{id}/dependencies/install` | Cài dependency thiếu (master tenant) |

## Môi trường Runtime

Các skill dùng Python hoặc Node.js chạy bên trong Docker container của GoClaw. Runtime và package có sẵn tùy thuộc vào biến thể image.

### Package Được Cài Sẵn

Biến thể image `full` (build với `ENABLE_FULL_SKILLS=true`) có mọi thứ mà các bundled skill cần:

| Loại | Package |
|---|---|
| Python | `pypdf`, `openpyxl`, `pandas`, `python-pptx`, `markitdown` |
| Node.js (global npm) | `docx`, `pptxgenjs` |
| System tools | `python3`, `nodejs`, `pandoc`, `gh` (GitHub CLI) |

Image mặc định `latest` chỉ có `python3`, `pip` và `edge-tts`; không có Node.js, `pandoc` hay `gh`. Biến thể `base` không có runtime nào. Cài những gì còn thiếu từ trang **Packages** của Dashboard, hoặc chuyển sang biến thể `full`.

### Thư mục Runtime Có Thể Ghi

GoClaw chạy bằng user không đặc quyền `goclaw`, nên agent không thể ghi vào đường dẫn hệ thống. Các package bổ sung được cài vào các thư mục ghi được, backed bởi volume:

```
/app/data/.runtime/
├── pip/         ← PIP_TARGET (Python packages)
├── pip-cache/   ← PIP_CACHE_DIR
└── npm-global/  ← NPM_CONFIG_PREFIX (Node.js packages)
```

Package cài lúc runtime tồn tại qua các tool call trong cùng vòng đời container.

### Ràng buộc Bảo mật

| Ràng buộc | Chi tiết |
|---|---|
| User không đặc quyền | Tiến trình gateway chạy bằng `goclaw` (UID 1000), không phải root |
| `/tmp` là `noexec` | Không thể thực thi binary từ tmpfs |
| `cap_drop: ALL` | Bỏ tất cả capability, rồi chỉ thêm lại `SETUID`, `SETGID` và `CHOWN` cho entrypoint |
| `no-new-privileges` | Không leo thang đặc quyền qua binary setuid |
| Exec deny patterns | Chặn `curl \| sh`, reverse shell, crypto miner |
| `.goclaw/` bị chặn | Exec tool chặn truy cập `.goclaw/` trừ `.goclaw/skills-store/` |

### Agent Có thể / Không thể Làm Gì

Agent **có thể**: chạy script Python/Node (khi image có runtime), yêu cầu cài package qua `pip3 install` hoặc `npm install -g`, truy cập file trong `/app/workspace/` — bao gồm `.uploads/` cho các file mà user hiện tại upload và `.media/` cho các tham chiếu media cũ.

Mặc định, mỗi lệnh cài package chờ tối đa 2 phút để admin phê duyệt. Xem [Tools Overview](/tools-overview) về deny group `package_install`.

Agent **không thể**: ghi vào system path, thực thi binary từ `/tmp`, chạy shell pattern bị chặn.

## Skills Tích hợp Sẵn (Bundled Skills)

GoClaw đóng gói bảy core skill bên trong Docker image tại `/app/bundled-skills/`. Chúng có ưu tiên thấp nhất — skill có cùng slug ở một trong bốn tầng file-system sẽ ghi đè chúng. Bạn không thể upload skill dùng slug của bundled skill; upload bị từ chối với `409`.

| Skill | Mục đích |
|---|---|
| `pdf` | Đọc, tạo, merge, split PDF |
| `xlsx` | Đọc, tạo, chỉnh sửa spreadsheet |
| `docx` | Đọc, tạo, chỉnh sửa Word document |
| `pptx` | Đọc, tạo, chỉnh sửa presentation |
| `skill-creator` | Tạo skill mới |
| `workspace-organizing` | Giữ workspace của agent gọn gàng và dễ tìm — áp dụng quy ước thư mục theo mục đích và chạy khám phá memory/Vault/knowledge-graph trước khi ghi file để tránh trùng lặp |
| `goclaw` | Vận hành, kiểm tra, quản trị và debug một GoClaw gateway qua `goclaw` CLI/runtime — khám phá CLI, chẩn đoán health/config gateway, agents, skills, MCP/tools, runtime packages, credentials, traces, sessions, channels, providers và cron/jobs. Luôn kiểm tra output `goclaw --help` trực tiếp trước vì lệnh khả dụng phụ thuộc phiên bản. |

Bundled skill được seed vào PostgreSQL mỗi lần gateway khởi động (theo dõi hash, không re-import nếu không thay đổi). Chúng được đánh dấu `is_system = true` và `visibility = 'public'`.

### Hệ thống Dependency

GoClaw tự động phát hiện và cài đặt dependency thiếu cho skill:

1. **Scanner** — phân tích tĩnh thư mục `scripts/` tìm import Python (`import X`, `from X import`) và Node.js (`require('X')`, `import from 'X'`)
2. **Checker** — xác minh từng import có resolve được lúc runtime qua subprocess (`python3 -c "import X"` / `node -e "require.resolve('X')"`)
3. **Installer** — cài theo prefix:

| Prefix | Hiệu ứng |
|--------|---------|
| `pip:name` | `pip3 install` (Python package) |
| `npm:name` | `npm install -g` (Node.js package) |
| `system:name` | `apk add` qua pkg-helper (system package) |
| `github:owner/repo[@tag]` | GitHub Releases installer — chỉ admin, xác minh SHA256, kiểm tra ELF. Binary được cài vào `/app/data/.runtime/bin/` (trên `$PATH`). |

Ví dụ frontmatter trong SKILL.md dùng `github:`:

```yaml
---
name: my-skill
description: Does things using ripgrep and gh CLI.
deps:
  - github:BurntSushi/ripgrep@14.1.0
  - github:cli/cli@v2.40.0
  - pip:requests
---
```

Installer `github:` tải release từ GitHub Releases, tự động chọn asset phù hợp `linux` + arch (amd64 / arm64), xác minh SHA256 nếu publisher cung cấp `checksums.txt`, kiểm tra ELF magic bytes, và giải nén vào `/app/data/.runtime/bin/`. Nếu không chỉ định `@tag`, release mới nhất được dùng.

Kiểm tra dependency chạy trong goroutine nền lúc khởi động (không chặn luồng chính). Skill thiếu dependency được tự động archive; được kích hoạt lại sau khi cài xong. Bạn cũng có thể trigger rescan qua **Skills → Rescan Deps** trên Dashboard hoặc `POST /v1/skills/rescan-deps`.

## Các tool skill tích hợp

GoClaw cung cấp ba tool tích hợp mà agent dùng để khám phá và kích hoạt skill lúc runtime.

### skill_search

Agent tìm kiếm skill bằng `skill_search`. Tìm kiếm sử dụng **chỉ mục BM25** được xây dựng từ tên và mô tả của mỗi skill, với tùy chọn hybrid search (BM25 + vector embeddings) khi có embedding provider được cấu hình.

```
# Agent gọi tool này nội bộ — bạn không gọi trực tiếp
skill_search(query="how to review a pull request", max_results=5)
```

Tool trả về kết quả được xếp hạng với tên, mô tả, đường dẫn vị trí, và điểm số. Sau khi nhận kết quả, agent gọi `use_skill` rồi `read_file` để tải nội dung skill.

Chỉ mục được rebuild bất cứ khi nào bộ đếm version của loader tăng (tức là sau bất kỳ sự kiện hot-reload hoặc khởi động nào).

### use_skill

Tool đánh dấu observability nhẹ. Agent gọi `use_skill` trước khi đọc file skill, để việc kích hoạt skill hiển thị trong traces và real-time events. Tool này không tải nội dung nào.

```
use_skill(name="code-reviewer")
# sau đó:
read_file(path="/path/to/code-reviewer/SKILL.md")
```

### publish_skill

Agent có thể đăng ký thư mục skill cục bộ vào cơ sở dữ liệu hệ thống bằng `publish_skill`. Thư mục phải chứa `SKILL.md` với trường `name` trong frontmatter. Skill tự động được cấp quyền cho agent gọi sau khi publish.

```
publish_skill(path="./skills/my-skill")
```

Skill được lưu với visibility `private` và tự động cấp quyền cho agent gọi. Admin có thể cấp quyền cho agent khác hoặc nâng visibility qua Dashboard hoặc API.

## Cấp quyền Skill cho Agent (Managed Mode)

Skill được publish qua `publish_skill` mặc định có visibility **private**. Skill được upload qua Dashboard mặc định có visibility **internal**. Dù cách nào, bạn phải **grant** (cấp quyền) skill cho agent trước khi nó xuất hiện trong danh sách skill của agent đó.

### Qua Dashboard

1. Vào **Skills** ở sidebar
2. Click vào skill bạn muốn cấp quyền
3. Trong phần **Agent Grants**, chọn agent và click **Grant**
4. Skill sẽ xuất hiện trong danh sách skill của agent đó từ request tiếp theo

Để thu hồi quyền, tắt toggle của agent trong danh sách grants.

### Qua API

Cấp quyền skill cho agent:

```bash
curl -X POST http://localhost:18790/v1/skills/{id}/grants/agent \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "AGENT_UUID", "version": 1}'
```

Để cấp kèm quyền quản lý (xem [Agent-Manage Grants](#agent-manage-grants) bên dưới), thêm `"can_manage": true`:

```bash
curl -X POST http://localhost:18790/v1/skills/{id}/grants/agent \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "AGENT_UUID", "version": 1, "can_manage": true}'
```

Liệt kê tất cả agent grant cho một skill:

```bash
curl http://localhost:18790/v1/skills/{id}/grants/agent \
  -H "Authorization: Bearer $TOKEN"
```

Response:

```json
{
  "grants": [
    {
      "agent_id": "019...",
      "agent_key": "my-agent",
      "display_name": "My Agent",
      "pinned_version": 1,
      "granted_by": "admin@example.com",
      "can_manage": false
    }
  ]
}
```

Thu hồi quyền agent:

```bash
curl -X DELETE http://localhost:18790/v1/skills/{id}/grants/agent/{agent_id} \
  -H "Authorization: Bearer $TOKEN"
```

Cấp quyền skill cho user cụ thể (để skill xuất hiện trong session của user đó):

```bash
curl -X POST http://localhost:18790/v1/skills/{id}/grants/user \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "user@example.com"}'
```

Thu hồi quyền user:

```bash
curl -X DELETE http://localhost:18790/v1/skills/{id}/grants/user/{user_id} \
  -H "Authorization: Bearer $TOKEN"
```

### Agent-Manage Grants

Các endpoint HTTP chỉnh sửa hoặc xóa skill (`PUT` và `DELETE /v1/skills/{id}`) yêu cầu vai trò admin. Trong cuộc hội thoại, tool `skill_manage` hoạt động trên các skill thuộc sở hữu của user hiện tại. Cờ `can_manage` trên `skill_agent_grants` cho phép mở rộng quyền đó cho một agent cụ thể, bất kể ai sở hữu skill.

Khi `can_manage = true`, agent được cấp quyền có thể dùng tool `skill_manage` để:
- Publish phiên bản mới hoặc thay đổi visibility (`patch`)
- Xóa skill (`delete`)

Cờ này không có tác dụng với các endpoint HTTP.

**Tenant scope enforcement** — cả skill và agent đều phải thuộc cùng tenant. Các lần ghi grant vượt ranh giới tenant bị từ chối ở tầng store (`verifySkillGrantScope`). Migration `000067` xóa các hàng cross-tenant tồn tại từ phiên bản cũ hơn.

**Tự động nâng visibility** — khi cấp grant cho skill `private`, hệ thống tự động nâng lên `internal` để agent được cấp quyền có thể truy cập. Khi thu hồi agent grant cuối cùng, hệ thống tự động hạ xuống `private` theo cách nguyên tử.

### Tenant-Scoped Grant Isolation

Trong các deployment multi-tenant, thao tác skill grant được giới hạn trong phạm vi tenant:

- `POST /v1/skills/{id}/grants/agent` xác minh agent đích thuộc cùng tenant với skill. Các lần thử grant cross-tenant thất bại với `500` và lỗi "agent not found", giống hệt lỗi khi agent không tồn tại.
- System skill (`is_system = true`) bỏ qua lọc tenant — chúng truy cập được từ tất cả tenant.
- `GET /v1/skills/{id}/grants/agent` chỉ trả về grant trong phạm vi tenant của request.

### Các mức Visibility

| Mức | Ai có thể truy cập |
|---|---|
| `private` | Chỉ chủ sở hữu skill (người upload) |
| `internal` | Agent và user được cấp quyền truy cập |
| `public` | Tất cả agent và user |

## Ví dụ

### Hướng dẫn SQL style giới hạn trong workspace

```
my-project/
└── skills/
    └── sql-style/
        └── SKILL.md
```

```markdown
---
name: SQL Style Guide
description: Team conventions for writing PostgreSQL queries in this project.
---

## SQL Conventions

- Use `$1, $2` positional parameters — never string interpolation
- Always use `RETURNING id` on INSERT
- Table and column names: snake_case
- Never use `SELECT *` in application queries
```

### Nhắc nhở "trả lời ngắn gọn" toàn cục

```
~/.goclaw/data/skills/
└── concise-responses/
    └── SKILL.md
```

```markdown
---
name: Concise Responses
description: Keep all responses short, bullet-pointed, and actionable.
---

Always:
- Lead with the answer, not the explanation
- Use bullet points for lists of 3 or more items
- Keep code examples under 20 lines
```

## Ngưỡng Inject vào Agent

GoClaw quyết định liệt kê skill trực tiếp vào system prompt (inline) hay để agent dùng `skill_search`:

| Điều kiện | Chế độ |
|---|---|
| `≤ 60 skills` VÀ token ước tính `≤ 3000` | **Inline** — danh sách skill (tên, mô tả, vị trí) được thêm dạng XML vào system prompt |
| `> 60 skills` HOẶC token ước tính `> 3000` | **Search** — agent dùng tool `skill_search` thay thế |

Ước tính token: `(len(name) + len(description) + 10) / 4` mỗi skill, trong đó mô tả được tính tối đa 200 ký tự (tối đa ~60 token mỗi cái).

Skill bị tắt (`enabled = false`) bị loại khỏi cả inline và search injection.

### Xem Danh sách Skill Archived

Skill thiếu dependency được set về `status = 'archived'` và vẫn hiển thị trên Dashboard. `GET /v1/skills` và WebSocket RPC `skills.list` trả về cả skill active lẫn archived, kèm các trường `enabled`, `status`, và `missing_deps` cho mỗi skill. Không có bộ lọc status phía server; hãy tự chọn các mục có `status = "archived"`.

## Tiến hóa Skill (Skill Evolution)

Khi `skill_evolve` được bật trong config của agent, agent sẽ có thêm tool `skill_manage` cho phép tạo, cập nhật, và version skill ngay trong cuộc hội thoại — một vòng lặp học tập giúp agent tự cải thiện knowledge base của mình. Khi `skill_evolve` là **off** (mặc định), tool `skill_manage` bị ẩn hoàn toàn khỏi danh sách tool của LLM.

Xem [Agent Evolution](agent-evolution.md) để biết chi tiết về tool `skill_manage` và workflow tiến hóa.

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân | Giải pháp |
|---|---|---|
| Skill không xuất hiện trong agent | Cấu trúc thư mục sai (SKILL.md không nằm trong thư mục con) | Đảm bảo đường dẫn là `<skills-dir>/<slug>/SKILL.md` |
| Skill dùng được với `skill_search` nhưng không có trong prompt | Skill chỉ tồn tại trên đĩa | Upload qua Dashboard và cấp quyền cho agent |
| Thay đổi không được nhận | Watcher chưa khởi động (các thiết lập không dùng Docker) | Khởi động lại GoClaw; xác minh `skills watcher started` trong log |
| Skill ưu tiên thấp hơn được dùng thay cho skill của bạn | Xung đột tên — slug tồn tại ở tầng ưu tiên cao hơn | Dùng slug duy nhất, hoặc đặt skill của bạn ở vị trí ưu tiên cao hơn |
| `skill_search` không trả về kết quả | Chỉ mục chưa được xây dựng (request đầu tiên) hoặc không có description trong frontmatter | Thêm `description` vào frontmatter; chỉ mục rebuild trên hot-reload tiếp theo |
| Upload ZIP thất bại | Không tìm thấy `SKILL.md` trong ZIP | Đặt `SKILL.md` ở root ZIP, bên trong một thư mục cấp cao nhất, hoặc dùng layout nhiều skill `skills/<slug>/SKILL.md` |

## Tiếp theo

- [MCP Integration](../advanced/mcp-integration.md) — kết nối server tool bên ngoài
- [Custom Tools](../advanced/custom-tools.md) — các cách thêm tool của riêng bạn
- [Scheduling & Cron](../advanced/scheduling-cron.md) — chạy agent theo lịch

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-30 -->
