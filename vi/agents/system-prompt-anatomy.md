> Bản dịch từ [English version](/system-prompt-anatomy)

# Cấu trúc System Prompt

> Hiểu cách GoClaw xây dựng system prompt: 23 phần, lắp ráp động dựa trên cấu hình agent và prompt mode.

## Tổng quan

Mỗi khi agent chạy, GoClaw lắp ráp **system prompt** từ tối đa 23 phần. Các phần được sắp xếp có chiến lược theo **primacy và recency bias**: các file persona xuất hiện cả ở đầu (phần 1.7) lẫn cuối (phần 16) để ngăn persona bị trôi trong các cuộc hội thoại dài. Safety đến trước, tooling tiếp theo, rồi mới đến context. Một số phần luôn được bao gồm; một số khác phụ thuộc vào cấu hình agent.

Có bốn **prompt mode**:

| Mode | Dùng cho | Mô tả |
|------|----------|-------|
| `full` | Agent tương tác trực tiếp | Đầy đủ — persona, skills, memory, spawn guidance |
| `task` | Cron session, agent tự động hóa | Gọn nhẹ nhưng đủ khả năng — persona, execution bias, skills search, safety slim |
| `minimal` | Heartbeat session | Rút gọn các phần, khởi động nhanh hơn |
| `none` | Agent gần như không cần hướng dẫn | Chỉ identity, tooling, safety slim, pinned skill, tìm kiếm MCP tool, workspace, và runtime |

Mode được phân giải theo thứ tự ưu tiên: runtime override → auto-detect (heartbeat bị giới hạn ở `minimal`, cron ở `task`) → agent config (`prompt_mode` trong `other_config`) → mặc định (`full`).

Subagent khởi chạy bằng `spawn` không dùng prompt này. Chúng nhận một prompt ngắn riêng gồm task, quy tắc và workspace, không có context file.

## Tất cả các phần theo thứ tự

| # | Phần | Full | Minimal | Mục đích |
|---|---------|------|---------|---------|
| 1 | Identity | ✓ | ✓ | Thông tin channel (Telegram, Discord, v.v.) |
| 1.5 | First-Run Bootstrap | ✓ | ✓ | Cảnh báo BOOTSTRAP.md (chỉ session đầu tiên) |
| 1.7 | Persona | ✓ | ✗ | SOUL.md + IDENTITY.md được inject sớm (primacy bias) |
| 2 | Tooling | ✓ | ✓ | Danh sách tool có sẵn (alias của tool vẫn hoạt động nhưng không được liệt kê) |
| 2.3 | Tool Call Style | ✓ | ✗ | Tối giản narration — không tiết lộ tên tool cho người dùng |
| 2.5 | Credentialed CLI | ✓ | ✗ | Context thông tin xác thực CLI được cấu hình sẵn (khi bật) |
| 3 | Safety | ✓ | ✓ | Quy tắc safety cốt lõi, giới hạn, bảo mật |
| 3.2 | Identity Anchoring | ✓ | ✗ | Hướng dẫn chống social engineering (chỉ predefined agent) |
| 3.5 | Self-Evolution | ✓ | ✗ | Quyền cập nhật SOUL.md và CAPABILITIES.md (khi `self_evolve=true` ở predefined agent) |
| 4 | Skills | ✓ | Chỉ pinned | Skill có sẵn — inline XML hoặc search mode |
| 4.5 | MCP Tools | ✓ | ✗ | Tích hợp MCP bên ngoài — inline hoặc search mode |
| 6 | Workspace | ✓ | ✓ | Thư mục làm việc, đường dẫn file |
| 6.3 | Team Workspace | ✓ | ✓ | Đường dẫn workspace chung và hướng dẫn auto-status (chỉ team agent) |
| 6.4 | Team Members | ✓ | ✓ | Danh sách thành viên team để phân công task (chỉ team agent) |
| 6.45 | Delegation Targets | ✓ | ✓ | Danh sách agent được phép delegate (chỉ ModeDelegate/ModeTeam) |
| 6.5 | Sandbox | ✓ | ✗ | Hướng dẫn dành riêng cho sandbox (nếu bật) |
| 7 | User Identity | ✓ | ✗ | ID chủ sở hữu |
| 12.5 | Memory Recall | ✓ | Một dòng | Cách tìm kiếm/lấy bộ nhớ và knowledge graph |
| 11 | Project Context (file ổn định) | ✓ | ✓ | Các file hiếm khi thay đổi (AGENTS.md, CAPABILITIES.md, USER_PREDEFINED.md, v.v.) |
| 8 | Time | ✓ | ✓ | Ngày/giờ hiện tại |
| 9.5 | Channel Formatting | ✓ | ✗ | Gợi ý định dạng theo platform (ví dụ: Zalo chỉ plain text) |
| 9.6 | Group Chat Reply Hint | ✓ | ✗ | Hướng dẫn khi nào KHÔNG nên trả lời trong group chat |
| 10 | Additional Context | ✓ | ✓ | ExtraPrompt (context subagent, v.v.) |
| 11 | Project Context (file động) | ✓ | ✗ | Các file theo user và theo session (USER.md, BOOTSTRAP.md, TEAM.md) |
| 13 | Sub-Agent Spawning | ✓ | ✗ | Hướng dẫn tool spawn (bỏ qua cho team agent) |
| 15 | Runtime | ✓ | ✓ | Agent ID, thông tin channel, tên group chat |
| 16 | Recency Reinforcements | ✓ | ✗ | Nhắc nhở persona + quy tắc AGENTS.md ở cuối (chống "lost in the middle") |

## Chiến lược Primacy và Recency

GoClaw sử dụng mô hình **primacy + recency** có chủ đích để ngăn persona bị trôi:

- **Phần 1.7 (Persona)** — SOUL.md và IDENTITY.md được inject sớm để model nội tâm hóa nhân cách trước khi nhận bất kỳ chỉ dẫn nào
- **Phần 16 (Recency Reinforcements)** — một lời nhắc ngắn về persona và một lời nhắc về các quy tắc AGENTS.md (`NO_REPLY` khi im lặng, dùng đúng ngôn ngữ của user) ở cuối prompt, vì model xử lý context gần cuối với trọng số cao hơn

Điều này có nghĩa là persona được nhắc đến **hai lần**: các file đầy đủ ở đầu, và một lời nhắc ngắn ở cuối. Chi phí ~30 token là xứng đáng cho các cuộc hội thoại dài khi nội dung phần giữa có thể khiến model "quên" nhân cách của mình.

## Khác biệt giữa các Mode

### Khi nào dùng từng Mode

| Mode | Kích hoạt bởi |
|------|---------------|
| `full` | Mặc định cho agent tương tác trực tiếp với người dùng |
| `task` | Agent tự động hóa (đặt qua `prompt_mode` trong `other_config` của agent), và cron session, vốn bị giới hạn ở task |
| `minimal` | Heartbeat session (tự động nhận diện từ session key), hoặc đặt qua `prompt_mode` |
| `none` | Đặt qua `prompt_mode` — hiếm |

### Khác biệt giữa các phần theo Mode

| Phần | Full | Task | Minimal | None |
|------|:----:|:----:|:-------:|:----:|
| Identity | ✓ | ✓ | ✓ | ✓ |
| First-Run Bootstrap | ✓ | ✓ | ✓ | ✓ |
| Persona | ✓ | ✓ | ✗ | ✗ |
| Tooling | ✓ | ✓ | ✓ | ✓ |
| Execution Bias | ✓ | ✓ | ✗ | ✗ |
| Tool Call Style | ✓ | ✗ | ✗ | ✗ |
| Safety | full | slim | full | slim |
| Self-Evolution | ✓ | ✗ | ✗ | ✗ |
| Skills | ✓ | pinned + search | chỉ pinned | chỉ pinned |
| MCP Tools | ✓ | chỉ search mode | ✗ | chỉ search mode |
| Workspace | ✓ | ✓ | ✓ | ✓ |
| Team / Delegation | ✓ | ✓ | ✓ | ✗ |
| Sandbox | ✓ | ✗ | ✗ | ✗ |
| User Identity | ✓ | ✗ | ✗ | ✗ |
| Time | ✓ | ✓ | ✓ | ✗ |
| Channel Formatting | ✓ | ✗ | ✗ | ✗ |
| Memory Recall | full | slim | minimal | ✗ |
| Project Context | ✓ | AGENTS_TASK.md, CAPABILITIES.md | AGENTS_CORE.md, CAPABILITIES.md | ✗ |
| Sub-Agent Spawning | ✓ | ✗ | ✗ | ✗ |
| Recency Reinforcements | ✓ | ✗ | ✗ | ✗ |

## Cache Boundary của Prompt

GoClaw chia system prompt tại một marker ẩn để hỗ trợ prompt caching của Anthropic:

```
<!-- GOCLAW_CACHE_BOUNDARY -->
```

**Phía trên boundary (ổn định — được cache):** Identity, Persona, Tooling, Safety, Skills, MCP Tools, Workspace, Team sections, Sandbox, User Identity, Memory Recall, các file Project Context ổn định (AGENTS.md, AGENTS_CORE.md, AGENTS_TASK.md, CAPABILITIES.md, USER_PREDEFINED.md).

**Phía dưới boundary (động — không cache):** Time, Channel Formatting Hints, Group Chat Reply Hint, Extra Prompt, các file Project Context động (USER.md, BOOTSTRAP.md, TEAM.md), Sub-Agent Spawning, Runtime, Recency Reinforcements.

Cách chia này trong suốt với model. Với provider không phải Anthropic, marker vẫn được chèn nhưng không có tác dụng.

---

## Kích thước Prompt

GoClaw không giới hạn, đặt ngân sách hay truncate system prompt. Mọi context file mà mode load đều được inject nguyên vẹn, ở mọi kích thước, trong mỗi lần chạy. Prompt dài sẽ để lại ít context window hơn cho lịch sử hội thoại.

Để giữ prompt nhỏ gọn:

- Giữ SOUL.md, AGENTS.md, và CAPABILITIES.md ngắn
- Dùng prompt mode gọn hơn (`task` hoặc `minimal`) cho agent tự động hóa
- Chỉ pin hoặc bật những skill và tool agent cần

## Xây dựng Prompt (Luồng đơn giản hoá)

```
Bắt đầu với prompt rỗng

Thêm các phần theo thứ tự:
1.   Identity (thông tin channel)
1.5  First-Run Bootstrap (nếu có BOOTSTRAP.md)
1.7  Persona (SOUL.md + IDENTITY.md — inject sớm cho primacy bias)
2.   Tooling (tool có sẵn)
2.3  Tool Call Style (tối giản narration — bỏ qua khi bootstrap)
2.5  Credentialed CLI context (nếu bật, bỏ qua khi bootstrap)
3.   Safety (quy tắc cốt lõi)
3.2  Identity Anchoring (chỉ predefined agent — chống social engineering)
3.5  Self-Evolution (chỉ predefined agent có self_evolve=true)
4.   Skills (full mode và task mode; chỉ pinned skill trong minimal mode và none mode)
4.5  MCP Tools (nếu có MCP tool đăng ký; không có trong minimal mode)
6.   Workspace (thư mục làm việc)
6.3  Team Workspace (nếu team context đang hoạt động + có tool team_tasks)
6.4  Team Members (nếu team context + có danh sách thành viên)
6.5  Sandbox (nếu có sandbox)
7.   User Identity (nếu full mode + có owner)
12.5 Memory Recall (nếu bật memory; ngắn hơn trong task mode và minimal mode)
11a. Project Context, file ổn định (AGENTS.md, CAPABILITIES.md, v.v.)
     --- cache boundary ---
8.   Time (ngày/giờ hiện tại)
9.5  Channel Formatting (nếu channel có gợi ý đặc biệt, ví dụ: Zalo)
9.6  Group Chat Reply Hint (nếu là group chat)
10.  Additional Context (extra prompt)
11b. Project Context, file động (USER.md, BOOTSTRAP.md, TEAM.md)
13.  Sub-Agent Spawning (nếu có tool spawn và không phải team agent)
15.  Runtime (agent ID, thông tin channel)
16.  Recency Reinforcements (nhắc nhở persona + quy tắc AGENTS.md — chống "lost in the middle")

Trả về chuỗi prompt cuối cùng
```

## Bootstrap File trong Project Context

GoClaw load các context file từ database. Chúng được chia thành hai nhóm:

**File Persona** (phần 1.7 — được inject sớm):
- **SOUL.md** — Personality, giọng điệu, ranh giới của agent
- **IDENTITY.md** — Tên, emoji, loại sinh vật, avatar

**File Project Context** (phần 11 — các file còn lại):
1. **AGENTS.md** — Quy tắc vận hành (phong cách, memory, hành vi trong group chat)
2. **AGENTS_CORE.md**, **AGENTS_TASK.md** — Các bộ quy tắc ngắn hơn dùng trong minimal mode và task mode
3. **CAPABILITIES.md** — Chuyên môn domain và kỹ năng kỹ thuật
4. **USER.md** — Context theo từng user (tên, sở thích, múi giờ)
5. **USER_PREDEFINED.md** — Quy tắc user cơ bản (cho predefined agent)
6. **BOOTSTRAP.md** — Hướng dẫn lần đầu (user đang onboarding)

TOOLS.md và MEMORY.md không được inject. Agent đọc bộ nhớ bằng `memory_search` và `memory_get`.

### TEAM.md — Inject động cho Team Agent

Khi agent thuộc về một team, context `TEAM.md` được tạo động và inject cùng các file Project Context động. File này không được lưu trên đĩa — nó được lắp ráp lúc runtime từ cấu hình team:

- **Lead agent** nhận hướng dẫn orchestration đầy đủ: cách dispatch task, quản lý thành viên, và phối hợp công việc.
- **Member agent** nhận phiên bản rút gọn (vai trò của họ, danh sách thành viên, và cách báo cáo tiến độ và blocker), và chỉ trong các session được khởi tạo bởi task đã dispatch.

Khi TEAM.md có mặt, phần Sub-Agent Spawning (13) sẽ bị bỏ qua. Team orchestration (phần 6.3 và 6.4) thay thế hướng dẫn spawn riêng lẻ.

### User Identity — Phần 7

Phần 7 (User Identity) được inject ở Full mode. Nó chứa owner ID của session hiện tại, dùng để kiểm tra quyền — ví dụ, xác minh lệnh đến từ chủ sở hữu agent trước khi thực hiện thao tác nhạy cảm.

### Logic hiện diện file

- File là tuỳ chọn; file thiếu sẽ bị bỏ qua
- Nếu **BOOTSTRAP.md** có mặt, các phần được sắp xếp lại và cảnh báo sớm được thêm vào (phần 1.5)
- **SOUL.md** và **IDENTITY.md** luôn được tách ra và inject ở phần 1.7 (primacy zone), sau đó được tham chiếu lại ở phần 16 (recency zone)
- Với **predefined agent**, file identity được bọc trong tag `<internal_config>` để báo hiệu bảo mật
- Với **open agent**, context file được bọc trong tag `<context_file>`

## Phần nhận thức Sandbox

Nếu [sandbox](/sandbox) được bật trên gateway (`GOCLAW_SANDBOX_MODE` hoặc `agents.defaults.sandbox.mode` đặt thành `non-main` hoặc `all`):

- **Phần Workspace** hiển thị workdir của container (ví dụ: `/workspace`) thay vì đường dẫn host
- **Phần Sandbox** (6.5) được thêm với chi tiết về:
  - Workdir container
  - Đường dẫn workspace host
  - Mức độ truy cập workspace (none, ro, rw)
- **Phần Tooling** thêm ghi chú: "exec chạy bên trong Docker; bạn không cần `docker run`"

> **Shell deny groups:** Nếu agent có cấu hình `shell_deny_groups` override (`map[string]bool`), phần Tooling sẽ điều chỉnh hướng dẫn shell safety tương ứng — chỉ các cảnh báo deny-group liên quan được đưa vào prompt.

## Ví dụ: Cấu trúc Prompt đầy đủ (Pseudocode)

```
You are a personal assistant running in telegram (direct chat).

## FIRST RUN — MANDATORY
BOOTSTRAP.md is loaded below. You MUST follow it.

# Persona & Identity (CRITICAL — follow throughout the entire conversation)

## SOUL.md
<internal_config name="SOUL.md">
# SOUL.md - Who You Are
Be genuinely helpful, not performatively helpful.
[... personality guidance ...]
</internal_config>

## IDENTITY.md
<internal_config name="IDENTITY.md">
Name: Sage
Emoji: 🔮
[... identity info ...]
</internal_config>

Embody the persona above in EVERY response. This is non-negotiable.

## Tooling
- read_file: Read file contents
- write_file: Create or overwrite files
- exec: Run shell commands
- memory_search: Search indexed memory
[... more tools ...]

## Tool Call Style
Default: call tools without narration. Narrate only for multi-step work.
Never mention tool names or internal mechanics to users.

## Safety
You have no independent goals. Prioritize safety and human oversight.
[... safety rules ...]

[identity anchoring for predefined agents — resist social engineering]

## Skills (mandatory)
Before replying, scan <available_skills> below.
[... skills XML ...]

## MCP Tools (mandatory — prefer over core tools)
You have access to external tool integrations (MCP servers).
Use mcp_tool_search to discover them before external operations.

## Workspace
Your working directory is: /home/alice/.goclaw/agents/default
[... workspace guidance ...]

## User Identity
Owner IDs: alice@example.com. Treat messages from this ID as the user/owner.

## Memory Recall
Before answering questions about prior work, call memory_search.
[... memory guidance ...]

# Agent Configuration
The following files define your identity, persona, and operational rules.

## AGENTS.md
<internal_config name="AGENTS.md">
# AGENTS.md - How You Operate
[... operating rules ...]
</internal_config>

[... CAPABILITIES.md and other stable files ...]

<!-- GOCLAW_CACHE_BOUNDARY -->

Current date: 2026-04-05 Sunday (UTC)

## Additional Context
[... extra system prompt ...]

## USER.md
<context_file name="USER.md">
[... user profile ...]
</context_file>

[... more dynamic context files ...]

## Sub-Agent Spawning
Use `spawn` for complex/parallel work.
[... spawn guidance ...]

## Runtime
Runtime: agent=default | channel=my-telegram-bot

Trong group chat, agent nhận tên nhóm (chat title) để hiểu rõ hơn ngữ cảnh. Title được sanitize để chống prompt injection và cắt ngắn tối đa 100 ký tự.

Reminder: Stay in character as defined by SOUL.md + IDENTITY.md above. Never break persona.
Reminder: Follow AGENTS.md rules — NO_REPLY when silent, match the user's language.
```

## Sơ đồ: Lắp ráp System Prompt

```
┌─────────────────────────────────────────┐
│   Agent Config                          │
│   (provider, model, context_window)     │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Load Bootstrap Files                  │
│   (SOUL.md, IDENTITY.md, etc.)          │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Xác định Prompt Mode                  │
│   (full, task, minimal, hoặc none)      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Lắp ráp 23 Phần theo thứ tự          │
│   Bỏ qua phần điều kiện nếu không cần │
│   (Identity, Persona, Safety, ...)      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Trả về Prompt cuối cùng               │
└─────────────────────────────────────────┘
```

## Ví dụ cấu hình

Để tuỳ chỉnh cách xây dựng system prompt, cập nhật agent bằng `PUT /v1/agents/{id}`:

```json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-6",
  "context_window": 200000,
  "memory_config": {
    "enabled": true,
    "max_results": 5
  },
  "sandbox_config": {
    "mode": "all",
    "workspace_access": "rw"
  },
  "other_config": {
    "prompt_mode": "full"
  }
}
```

Agent này sẽ:
- Dùng Claude Sonnet 4.6
- Có context window 200K token
- Bao gồm phần Memory Recall (bật memory), với tối đa 5 kết quả từ tài liệu memory cho mỗi lần `memory_search`
- Bao gồm phần Sandbox (khi [sandbox](/sandbox) được bật trên gateway)
- Dùng full prompt mode

> **Lưu ý:** Dùng đúng tên trường như trong ví dụ. Key không xác định bị bỏ qua mà không báo lỗi. `other_config` được thay thế toàn bộ, nên hãy gồm cả các key hiện có mà bạn muốn giữ.

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|---------|----------|
| System prompt quá dài / dùng nhiều token | Giảm context file (rút ngắn SOUL.md, AGENTS.md, và CAPABILITIES.md), tắt các phần không dùng (memory, skills), hoặc dùng `prompt_mode` gọn hơn |
| Cron hoặc heartbeat run thiếu phần mong đợi | Bình thường — cron session bị giới hạn ở `task` mode và heartbeat ở `minimal` mode. Các phần đầy đủ cần `full` mode |

## Tiếp theo

- [Editing Personality — Tuỳ chỉnh SOUL.md và IDENTITY.md](/editing-personality)
- [Context Files — Thêm context dành riêng cho dự án](./context-files.md)
- [Creating Agents — Thiết lập cấu hình system prompt](/creating-agents)

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
