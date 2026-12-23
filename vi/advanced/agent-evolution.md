# Tiến Hóa Agent

> Cho phép predefined agents tinh chỉnh phong cách giao tiếp và xây dựng các skill có thể tái sử dụng theo thời gian — tự động, với sự đồng ý của bạn.

## Tổng Quan

GoClaw cung cấp ba hệ thống con cho phép predefined agents phát triển hành vi qua các cuộc hội thoại. Cả ba đều **opt-in** và **chỉ dành cho predefined agents** — open agents không được hỗ trợ.

| Hệ thống con | Chức năng | Config key |
|---|---|---|
| Self-Evolution | Agent tinh chỉnh giọng điệu/phong cách (SOUL.md) và chuyên môn (CAPABILITIES.md) | `self_evolve` |
| Skill Learning Loop | Agent ghi lại quy trình có thể tái sử dụng thành skill | `skill_evolve` |
| Skill Management | Tạo, vá, xóa và cấp quyền skill | `skill_manage` tool |

Cả `self_evolve` và `skill_evolve` đều tắt theo mặc định. Bật chúng theo từng agent trong **Agent Settings → Config tab**.

---

## Self-Evolution (SOUL.md + CAPABILITIES.md)

### Chức năng

Khi `self_evolve` được bật, agent có thể cập nhật hai file context của chính nó trong cuộc hội thoại:

- **`SOUL.md`** — để tinh chỉnh phong cách giao tiếp (tone, voice, từ vựng, style)
- **`CAPABILITIES.md`** — để tinh chỉnh chuyên môn, kỹ năng kỹ thuật, và kiến thức chuyên biệt

Không có tool riêng cho việc này — agent sử dụng `write_file` tiêu chuẩn. Một context file interceptor đảm bảo chỉ có `SOUL.md` và `CAPABILITIES.md` được phép ghi; `IDENTITY.md` và `AGENTS.md` luôn bị khóa.

Thay đổi diễn ra dần dần. Agent được hướng dẫn chỉ cập nhật khi nhận thấy rõ ràng các xu hướng từ phản hồi của người dùng — không phải mỗi lượt.

### Cách bật

| Cài đặt | Vị trí | Mặc định |
|---|---|---|
| `self_evolve` | Agent Settings → General tab → Self-Evolution toggle | `false` |

Chỉ hiển thị cho predefined agents. Cài đặt được lưu trong cột `self_evolve` của bảng `agents`.

### Agent có thể và không thể thay đổi gì

Khi `self_evolve=true`, GoClaw tiêm hướng dẫn này vào system prompt (~95 token mỗi request):

```
## Self-Evolution

You may update SOUL.md to refine communication style (tone, voice, vocabulary, response style).
You may update CAPABILITIES.md to refine domain expertise, technical skills, and specialized knowledge.
MUST NOT change: name, identity, contact info, core purpose, IDENTITY.md, or AGENTS.md.
Make changes incrementally based on clear user feedback patterns.
```

> Nguồn: `buildSelfEvolveSection()` trong `internal/agent/systemprompt.go`.

### Bảo mật

| Lớp | Chức năng bảo vệ |
|---|---|
| Hướng dẫn system prompt | Quy tắc CAN/MUST NOT giới hạn phạm vi thay đổi |
| Context file interceptor | Xác nhận chỉ SOUL.md hoặc CAPABILITIES.md được ghi |
| Khóa file | IDENTITY.md và AGENTS.md luôn ở chế độ chỉ đọc |

---

## Skill Learning Loop

### Chức năng

Khi `skill_evolve` được bật, GoClaw khuyến khích agents ghi lại các quy trình phức tạp nhiều bước thành skill có thể tái sử dụng. Vòng lặp có hai điểm tương tác:

1. **Hướng dẫn system prompt** — một mục Skill Creation ngắn được tiêm vào đầu mỗi request
2. **Postscript suggestion** — được thêm vào cuối phản hồi của agent khi số lượng tool call đủ lớn; yêu cầu sự đồng ý rõ ràng từ người dùng

Không có skill nào được tạo mà không có người dùng trả lời "save as skill". Trả lời "skip" sẽ không thực hiện gì.

### Cách bật

| Cài đặt | Vị trí | Mặc định |
|---|---|---|
| `skill_evolve` | Agent Settings → Config tab → Skill Learning toggle | `false` |
| `skill_nudge_interval` | Config tab → ô nhập interval | `15` |

`skill_nudge_interval` là số lượng tool call tối thiểu trong một lần chạy trước khi postscript được kích hoạt. Giá trị từ `0` trở xuống sẽ quay về mặc định `15`; muốn postscript xuất hiện ít hơn, hãy đặt số lớn hơn.

Open agents luôn nhận `skill_evolve=false` bất kể cài đặt trong database — việc này được thực thi ở tầng resolver.

### Luồng hoạt động

```
Admin bật skill_evolve
        ↓
System prompt bao gồm hướng dẫn Skill Creation (mỗi request)
        ↓
Agent xử lý request (think → act → observe)
        ↓
Agent hoàn thành task
        ↓
  totalToolCalls ≥ skill_nudge_interval?
    Không → Phản hồi bình thường
    Có    → Thêm postscript: "Save as skill? or skip?"
                ↓
        Người dùng trả lời "skip"          → Không làm gì
        Người dùng trả lời "save as skill" → Agent gọi skill_manage(create)
                                                 ↓
                                             Skill được tạo + auto-grant
                                                 ↓
                                             Sẵn sàng ở lượt tiếp theo
```

### Hướng dẫn system prompt

Khi `skill_evolve=true` và `skill_manage` tool được đăng ký, GoClaw tiêm một mục ngắn như sau (~70 token mỗi request):

```
### Skill Creation

After complex tasks (5+ tool calls), create skills for repeatable multi-step processes.
Skip for one-time tasks, debugging, or simple tasks. Ask user before creating.
Use: `skill_manage(action="create|patch|delete", ...)`. Only manage your own skills.
```

### Budget nudges

Budget nudges là thông báo chung nhắc agent kết thúc công việc, không thuộc skill learning. GoClaw gửi chúng cho **mọi** agent, bất kể `skill_evolve` có bật hay không. Mỗi thông báo được thêm vào cuộc hội thoại dưới dạng user message, được lưu vào session history và chỉ kích hoạt tối đa một lần mỗi lần chạy.

**Tại 70% ngân sách vòng lặp:**
```
[System] You have used 70% of your iteration budget. Start wrapping up your work.
```

**Tại 90% ngân sách vòng lặp:**
```
[System] URGENT: You are at 90% of your iteration budget. Wrap up immediately — deliver final results now.
```

### Postscript suggestion

Khi `totalToolCalls >= skill_nudge_interval`, đoạn văn bản này được thêm vào cuối phản hồi của agent (~35 token, được lưu trong session):

```
---
_This task involved several steps. Want me to save the process as a
reusable skill? Reply "save as skill" or "skip"._
```

Postscript chỉ kích hoạt tối đa một lần mỗi lần chạy. Các lần chạy tiếp theo sẽ reset cờ này.

### Tool gating

Khi `skill_evolve=false`, `skill_manage` tool hoàn toàn bị ẩn khỏi LLM — bị lọc ra khỏi định nghĩa tool trước khi gửi đến provider, và bị loại khỏi danh sách tool name trong system prompt. Agent không có bất kỳ nhận thức nào về tool này.

---

## Quản Lý Skill

### skill_manage tool

`skill_manage` tool khả dụng với agents khi `skill_evolve=true`. Hỗ trợ ba hành động:

| Hành động | Tham số bắt buộc | Chức năng |
|---|---|---|
| `create` | `content` | Tạo skill mới từ chuỗi nội dung SKILL.md |
| `patch` | `slug`, `find`, `replace` | Áp dụng bản vá find-and-replace vào skill hiện có |
| `delete` | `slug` | Soft-delete skill (chuyển vào `.trash/`) |

**Danh sách đầy đủ tham số:**

| Tham số | Kiểu | Bắt buộc cho | Mô tả |
|---|---|---|---|
| `action` | string | tất cả | `create`, `patch`, hoặc `delete` |
| `slug` | string | patch, delete | Định danh duy nhất của skill |
| `content` | string | create | Toàn bộ SKILL.md bao gồm YAML frontmatter |
| `find` | string | patch | Văn bản cần tìm trong SKILL.md hiện tại |
| `replace` | string | patch | Văn bản thay thế |
| `files` | object | tùy chọn (create, patch) | File văn bản đi kèm, khóa theo đường dẫn tương đối (ví dụ `references/guide.md`). Mỗi file giới hạn **2 MB**; đường dẫn được xác thực (không cho `..`, đường dẫn tuyệt đối/Windows, null byte, ghi đè `SKILL.md`, dotfile, hoặc system artifact) |
| `visibility` | string | tùy chọn (patch) | Thay đổi visibility chỉ ở mức metadata (`private` hoặc `public`) — cập nhật ai có thể khám phá skill mà không tạo version mới khi không có thay đổi `content`/`files` |

**Ví dụ — tạo skill từ cuộc hội thoại:**

```
skill_manage(
  action="create",
  content="---\nname: Deploy Checklist\ndescription: Steps to deploy the app safely.\n---\n\n## Steps\n1. Run tests\n2. Build image\n3. Push to registry\n4. Apply manifests\n5. Verify rollout"
)
```

**Ví dụ — vá skill hiện có:**

```
skill_manage(
  action="patch",
  slug="deploy-checklist",
  find="5. Verify rollout",
  replace="5. Verify rollout\n6. Notify team in Slack"
)
```

**Ví dụ — xóa skill:**

```
skill_manage(action="delete", slug="deploy-checklist")
```

**Ví dụ — tạo skill kèm file reference đi kèm:**

```
skill_manage(
  action="create",
  content="---\nname: Deploy Checklist\ndescription: Steps to deploy the app safely.\n---\n\n## Steps\nSee {baseDir}/references/runbook.md",
  files={"references/runbook.md": "# Runbook\n1. Run tests\n2. Build image\n3. Push to registry"}
)
```

### publish_skill tool

`publish_skill` là con đường thay thế để đăng ký toàn bộ thư mục local thành một skill. Đây là một built-in tool toggle và không bị kiểm soát bởi `skill_evolve`. Cả `publish_skill` lẫn `skill_manage` đều không có trong phiên bản Lite.

```
publish_skill(path="./skills/my-skill")
```

Thư mục phải chứa `SKILL.md` với `name` trong frontmatter. Skill bắt đầu với visibility `private` và được auto-grant cho agent đang gọi. Dùng Dashboard hoặc API để cấp quyền cho các agent khác.

**So sánh:**

| | `skill_manage` | `publish_skill` |
|---|---|---|
| Đầu vào | Chuỗi nội dung | Đường dẫn thư mục |
| File | SKILL.md cùng file văn bản đi kèm trực tiếp (`files=...`); patch sao chép companion hiện có sang version mới | Toàn bộ thư mục (scripts, assets, v.v.) |
| Kiểm soát bởi | Config `skill_evolve` | Built-in tool toggle (phiên bản Standard) |
| Hướng dẫn | Tiêm qua skill_evolve prompt | Dùng `skill-creator` core skill |
| Auto-grant | Có | Có |

---

## Bảo Mật

Mọi thao tác thay đổi skill đều phải qua bốn lớp bảo vệ trước khi ghi bất cứ thứ gì ra đĩa.

### Lớp 1 — Content Guard

Quét regex từng dòng nội dung SKILL.md. Từ chối cứng khi có bất kỳ vi phạm nào. 25 quy tắc trong 6 danh mục:

| Danh mục | Ví dụ |
|---|---|
| Shell phá hủy | `rm -rf /`, fork bomb, `dd of=/dev/`, `mkfs`, `shred` |
| Tiêm code | `base64 -d \| sh`, `eval $(...)`, `curl \| bash`, `python -c exec()` |
| Đánh cắp credential | `/etc/passwd`, `.ssh/id_rsa`, `AWS_SECRET_ACCESS_KEY`, `GOCLAW_DB_URL` |
| Path traversal | Deep traversal `../../../` |
| SQL injection | `DROP TABLE`, `TRUNCATE TABLE`, `DROP DATABASE` |
| Leo thang đặc quyền | `sudo`, `chmod` world-writable, `chown root` |

Đây là lớp defense-in-depth — không toàn diện. Tool `exec` của GoClaw có danh sách deny riêng cho các lệnh shell.

### Lớp 2 — Kiểm Tra Quyền Sở Hữu

Kiểm tra quyền sở hữu ba tầng trên tất cả các đường thay đổi:

| Tầng | Kiểm tra |
|---|---|
| `skill_manage` tool | `GetSkillOwnerIDBySlug(slug)` hoặc quyền `can_manage` của agent trước patch/delete |
| HTTP API | Mọi thao tác ghi skill đều yêu cầu vai trò admin |
| WebSocket gateway | Interface `skillOwnerGetter` + bypass cho admin |

Skill thuộc sở hữu của người dùng mà nó được tạo cho, không thuộc về agent. Agent có thể patch hoặc delete một skill khi chạy cho chủ sở hữu hoặc khi có quyền `can_manage` trên skill đó. Việc tạo hoặc publish skill tự động cấp quyền `can_manage` cho agent đang gọi. Admin có thể bypass kiểm tra quyền sở hữu. System skills (`is_system=true`) không thể sửa đổi qua bất kỳ đường nào.

### Lớp 3 — Bảo Vệ System Skill

System skills luôn ở chế độ chỉ đọc. Bất kỳ cố gắng patch hoặc delete một skill có `is_system=true` đều bị từ chối trước khi chạm đến filesystem.

### Lớp 4 — Bảo Mật Filesystem

| Bảo vệ | Chi tiết |
|---|---|
| Xử lý symlink | Symlink bị bỏ qua khi sao chép file của skill |
| Path traversal | Từ chối các path chứa đoạn `..` |
| Giới hạn kích thước SKILL.md | Tối đa 100 KB |
| Giới hạn kích thước companion files | Tối đa 20 MB tổng cộng (scripts, assets) |
| Soft-delete | File được chuyển vào `.trash/`, không bao giờ xóa cứng |

---

## Versioning và Lưu Trữ

Mỗi lần create hoặc patch tạo ra một thư mục version mới bất biến. GoClaw luôn phục vụ version có số cao nhất.

```
skills-store/
├── deploy-checklist/
│   ├── 1/
│   │   └── SKILL.md
│   └── 2/              ← patch tạo version này
│       └── SKILL.md
├── .trash/
│   └── old-skill.1710000000   ← soft-deleted
```

Việc tạo version đồng thời cho cùng một skill được tuần tự hóa qua `pg_advisory_xact_lock` dựa trên FNV-64a hash của slug. Số version được tính bên trong transaction dùng `COALESCE(MAX(version), 0) + 1`.

---

## Chi Phí Token

| Thành phần | Khi nào hoạt động | Xấp xỉ token | Lưu vào session? |
|---|---|---|---|
| Self-evolve section | `self_evolve=true` | ~95 | Mỗi request |
| Hướng dẫn skill creation | `skill_evolve=true` | ~70 | Mỗi request |
| Định nghĩa `skill_manage` tool | `skill_evolve=true` | ~290 | Mỗi request |
| Budget nudge 70% | iter ≥ 70% tối đa (mọi agent) | ~20 | Có |
| Budget nudge 90% | iter ≥ 90% tối đa (mọi agent) | ~25 | Có |
| Postscript | toolCalls ≥ interval | ~35 | Có |

Khi bật cả hai tính năng, chi phí thêm là khoảng 455 token mỗi request cộng với postscript. Khi cả hai tắt (mặc định), không tính năng nào thêm token.

---

## v3: Metrics Tiến Hóa và Suggestion Engine

v3 bổ sung tiến hóa tự động dựa trên metrics cho predefined agents. Hệ thống này hoạt động độc lập với vòng lặp skill learning thủ công ở trên.

### Cách hoạt động

```
Metrics thu thập trong quá trình chạy agent (cửa sổ 7 ngày)
    ↓
SuggestionEngine.Analyze() — chạy bốn lần mỗi ngày
    ├─ LowRetrievalUsageRule  (tỷ lệ sử dụng < 0.2 trên 50+ truy vấn)
    ├─ ToolFailureRule         (tỷ lệ thành công < 10% trên 20+ lần gọi)
    └─ RepeatedToolRule        (100+ lần gọi trong 7 ngày, tỷ lệ thành công > 50%)
    ↓
Suggestion được tạo với trạng thái "pending"
    ↓
Admin xem xét → approve / reject
```

### Loại Metrics

| Loại | Nội dung theo dõi | Ví dụ |
|------|------------------|-------|
| `tool` | Hiệu suất từng tool | call_count, success_rate, avg_duration_ms |
| `retrieval` | Chất lượng truy xuất kiến thức | query_count, usage_rate, avg_score |

Metrics được tổng hợp theo cửa sổ trượt 7 ngày. Cần ít nhất 100 điểm dữ liệu retrieval trước khi có thể áp dụng suggestion `threshold`.

### Loại Suggestion

| Loại | Điều kiện kích hoạt | Khuyến nghị |
|------|---------------------|-------------|
| `threshold` | Dưới 20% kết quả truy xuất được dùng trong phản hồi, trên ít nhất 50 truy vấn | Tăng `retrieval_threshold` thêm 0.1 |
| `tool_order` | Tool thành công dưới 10% trong ít nhất 20 lần gọi | Tắt hoặc sửa tool |
| `skill_add` | Tool được gọi hơn 100 lần trong 7 ngày với tỷ lệ thành công trên 50% | Trích xuất workflow thành skill |

Tại một thời điểm, mỗi agent và tool (hoặc nguồn retrieval) chỉ có một suggestion đang chờ cho mỗi loại (chống trùng lặp).

Tác dụng của việc approve một suggestion tùy thuộc vào loại:

- **`threshold`** — ghi `retrieval_threshold` mới vào `other_config` của agent. Retrieval chưa đọc giá trị này nên kết quả tìm kiếm không thay đổi.
- **`tool_order`** — tắt tool cho **toàn bộ tenant**, không chỉ riêng agent này.
- **`skill_add`** — tạo skill từ bản nháp được đề xuất.

### Guardrail Tự Động

Suggestion `threshold` được áp dụng khi bạn approve nó. Các guardrail có sẵn ngăn tham số thay đổi quá mức. Chúng luôn dùng các giá trị dưới đây và không thể cấu hình:

| Guardrail | Mặc định | Mục đích |
|-----------|---------|---------|
| `max_delta_per_cycle` | 0.1 | Thay đổi tham số tối đa mỗi chu kỳ |
| `min_data_points` | 100 | Số lượng metrics tối thiểu trước khi áp dụng |
| `rollback_on_drop_pct` | 20.0 | Tự động rollback nếu tỷ lệ sử dụng giảm >20% sau khi áp dụng (kiểm tra hàng tuần, Chủ nhật lúc 03:00) |
| `locked_params` | `[]` | Tham số không thể tự động thay đổi |

### Cấu hình Evolution Cron

Phân tích chạy 1 phút sau khi gateway khởi động, sau đó chạy hằng ngày lúc 03:00, 09:00, 15:00 và 21:00 theo giờ server. Lịch này không thể cấu hình.

Hai cờ theo từng agent điều khiển việc này. Cả hai mặc định tắt, và phải bật cả hai thì suggestion mới xuất hiện:

| Cờ | Chức năng |
|------|--------------|
| `self_evolution_metrics` | Thu thập metrics của tool và retrieval |
| `self_evolution_suggestions` | Phân tích metrics và tạo suggestion |

```bash
# AGENT_ID là UUID của agent
curl -X PATCH "http://localhost:18790/v1/agents/$AGENT_ID/v3-flags" \
  -H "Authorization: Bearer $GOCLAW_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"self_evolution_metrics": true, "self_evolution_suggestions": true}'
```

Đặt `self_evolution_metrics` thành `false` để dừng thu thập metrics cho một agent.

### HTTP API

| Method | Path | Mô tả |
|--------|------|-------|
| `GET` | `/v1/agents/{id}/evolution/metrics` | Truy vấn metrics |
| `GET` | `/v1/agents/{id}/evolution/suggestions` | Danh sách suggestion |
| `PATCH` | `/v1/agents/{id}/evolution/suggestions/{sid}` | Đặt `status` thành `approved`, `rejected` hoặc `rolled_back` |

Đặt `rolled_back` chỉ thay đổi trạng thái của suggestion; nó không khôi phục các giá trị trước đó. Để hoàn tác một thay đổi đã áp dụng, hãy tự sửa cài đặt của agent hoặc tool. Không có phương thức WebSocket tương đương.

---

## Skill Self-Evolution (metrics theo từng skill)

Đây là một **hệ thống con riêng biệt** so với "v3 Metrics Tiến Hóa" ở trên. Trong khi tiến hóa cấp agent điều chỉnh tham số của *agent*, skill self-evolution theo dõi mỗi **skill hiện có** hoạt động ra sao theo thời gian và đề xuất cải tiến cho chính skill đó. Nó cũng khác với vòng lặp học `skill_evolve` vốn dạy agent *khi nào* nên tạo hoặc vá skill tái sử dụng.

### Ghi nhận lúc runtime

Usage được ghi nhận tự động khi agent dùng skill — **không có endpoint usage công khai**:

- Tool call `use_skill` ghi nhận usage trong phạm vi tenant với trạng thái `succeeded` hoặc `failed`, kèm duration, session key, run/trace ID, agent ID, và phạm vi user.
- Kích hoạt qua slash command (`/<slug>` hoặc `/use <skill>`) ghi nhận sự kiện `started` khi nó resolve về một skill.
- Việc ghi usage là **nội bộ only**. v1 cố ý không có endpoint công khai `POST /v1/skills/{id}/usage`, nên client không thể giả mạo tỷ lệ thành công.

### Các bảng lưu trữ

| Bảng | Mục đích |
|---|---|
| `skill_evolution_settings` | Cờ `enabled` và `mode` theo từng tenant, từng skill |
| `skill_usage_metrics` | Sự kiện usage lúc runtime và số đếm theo trạng thái |
| `skill_improvement_suggestions` | Suggestion theo phạm vi skill, kèm evidence và draft patch |
| `skill_versions` | Bản ghi version đã áp dụng bất biến, liên kết tới file đã thay đổi và suggestion gốc |

### Mode và trạng thái

| Trường | Giá trị | Ghi chú |
|---|---|---|
| Settings `mode` | `suggest_only` (mặc định), `auto_analyze` | Mode được lưu nhưng chưa làm thay đổi hành vi: `auto_analyze` không sinh suggestion nào, và không có gì được patch tự động |
| Usage `status` | `started`, `succeeded`, `failed`, `abandoned` | Ghi nhận theo từng lần gọi skill |
| Suggestion `status` | `pending`, `approved`, `rejected`, `applied` | Vòng đời của một suggestion cải tiến |

### Áp dụng một suggestion

Suggestion được admin xem xét và áp dụng. Áp dụng suggestion cho một skill **custom**:

1. Sao chép thư mục skill hiện tại sang version mới.
2. Xác thực đường dẫn đích (cùng quy tắc với file đi kèm `skill_manage`).
3. Chạy bộ quét content guard của SKILL.md khi SKILL.md thay đổi.
4. Cập nhật skill đang hoạt động và ghi một hàng `skill_versions` mới.
5. Ghi một mục activity log.

**Việc thay đổi system/bundled skill bị từ chối** — đường apply trả về `403` cho bất kỳ skill nào có `is_system = true`, trước khi chạm vào filesystem.

### Các bề mặt yêu cầu quyền admin

Các bề mặt xem được sanitize. Failure evidence, draft patch, actor ID, và chi tiết activity yêu cầu quyền **admin** — người không phải admin chỉ thấy dữ liệu tổng hợp, không nhạy cảm.

### HTTP API

| Method | Path | Quyền truy cập |
|---|---|---|
| `GET` | `/v1/skills/{id}/evolution` | Đọc cài đặt self-evolution |
| `PATCH` | `/v1/skills/{id}/evolution` | Thiết lập `enabled` / `mode` (tenant admin) |
| `GET` | `/v1/skills/{id}/metrics` | Metrics usage (total / started / succeeded / failed / abandoned / success rate) |
| `GET` | `/v1/skills/{id}/activity` | Activity self-evolution gần đây (chỉ admin) |
| `GET` | `/v1/skills/{id}/evolution/suggestions` | Liệt kê suggestion của skill |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{sid}/approve` | Approve một suggestion (tenant admin) |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{sid}/reject` | Reject một suggestion (tenant admin) |
| `POST` | `/v1/skills/{id}/evolution/suggestions/{sid}/apply` | Apply một suggestion đã approve (tenant admin) |

Các lệnh CLI tương ứng là `goclaw skills evolve`, `goclaw skills metrics`, `goclaw skills suggestions`, và `goclaw skills activity`. Dashboard hiển thị toàn bộ trong tab **Evolution** ở phần chi tiết skill.

---

## Các Vấn Đề Thường Gặp

| Vấn đề | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Không thấy toggle Self-Evolution | Agent không phải loại predefined | Self-evolution chỉ dành cho predefined agents |
| Skill không được lưu sau postscript | Người dùng chưa trả lời "save as skill" | Postscript yêu cầu đồng ý rõ ràng — trả lời đúng cụm từ |
| `skill_manage` không khả dụng cho agent | `skill_evolve=false` hoặc agent là open type | Bật `skill_evolve` trong Config tab; xác nhận agent là predefined |
| Patch thất bại với lỗi "not owner" | Skill thuộc về người dùng khác và agent không có quyền `can_manage` | Cấp quyền `can_manage` trên skill cho agent, hoặc patch với tư cách chủ sở hữu |
| Patch thất bại với lỗi "system skill" | Cố sửa đổi built-in system skill | System skills luôn ở chế độ chỉ đọc |
| Nội dung skill bị từ chối | Nội dung khớp với quy tắc bảo mật trong guard.go | Xóa pattern vi phạm; xem danh mục Lớp 1 ở trên |
| File đi kèm bị `skill_manage` từ chối | Đường dẫn dùng `..`, đường dẫn tuyệt đối/Windows, dotfile, hoặc system artifact; hoặc file vượt 2 MB | Dùng đường dẫn tương đối sạch dưới skill root và giữ mỗi file văn bản dưới 2 MB |
| Không thể apply một skill suggestion | Đích là system/bundled skill, hoặc suggestion chưa ở trạng thái `approved` | System skill là chỉ đọc; approve suggestion trước rồi mới apply |
| Skill metrics không có dữ liệu | Chưa có kích hoạt `use_skill`/slash command nào, hoặc self-evolution đang tắt | Usage được ghi nội bộ khi agent dùng skill; bật self-evolution trong tab Evolution của skill |

---

## Tiếp Theo

- [Skills](./skills.md) — định dạng skill, phân cấp và hot reload
- [Predefined Agents](../core-concepts/agents-explained.md) — sự khác biệt giữa predefined agents và open agents

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-30 -->
