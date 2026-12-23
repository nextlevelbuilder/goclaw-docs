> Bản dịch từ [English version](/agents-explained)

# Agents Explained

> Agent là gì, hoạt động như thế nào, và sự khác biệt giữa open và predefined.

## Tổng quan

Một agent trong GoClaw là một LLM có tính cách, tool, và memory. Bạn cấu hình những gì nó biết (context file), những gì nó có thể làm (tool), và LLM nào chạy nó (provider + model). Mỗi agent chạy trong pipeline riêng, xử lý cuộc hội thoại độc lập.

## Cấu thành một Agent

Một agent kết hợp bốn thứ:

1. **LLM** — Language model tạo ra phản hồi (provider + model)
2. **Context File** — File Markdown định nghĩa tính cách, kiến thức, và quy tắc
3. **Tool** — Những gì agent có thể làm (search, code, browse, v.v.)
4. **Memory** — Thông tin dài hạn được lưu qua các cuộc hội thoại

## Pipeline của Agent hoạt động như thế nào

Mỗi lượt đều chạy qua **pipeline 8 giai đoạn** (context → think → prune → act → observe → checkpoint → memory → finalize). Không còn lối tắt "think → act → observe" — tất cả agent đều luôn dùng pipeline đầy đủ.

```mermaid
graph LR
    CTX[ContextStage<br/>inject workspace] --> TH[ThinkStage<br/>gọi LLM]
    TH --> PR[PruneStage<br/>trim context]
    PR --> AC{Cần tool?}
    AC -->|Có| TO[ToolStage<br/>thực thi tool]
    TO --> OB[ObserveStage<br/>xử lý kết quả]
    OB --> TH
    AC -->|Không| CP[CheckpointStage<br/>lưu định kỳ]
    CP --> FI[FinalizeStage<br/>sanitize + flush]
```

Vòng lặp lặp lại tối đa 30 lần mỗi lượt theo mặc định. GoClaw phát hiện vòng lặp tool: **cảnh báo** được ghi sau 3 lần gọi giống nhau liên tiếp, và vòng lặp bị **dừng bắt buộc** sau 5 lần gọi giống nhau không có tiến triển. Các tool `exec`/`bash` và MCP bridge tool (tiền tố `mcp_*`) được xem là **trung lập** — chúng không reset cũng không tăng chuỗi read-only.

## Loại Agent

GoClaw có hai loại agent với mô hình chia sẻ khác nhau. Agent mới luôn được tạo dưới dạng **predefined**. Open agent đã deprecated: request tạo agent với loại `open` được chuyển thành `predefined`, nên chỉ các agent đã có từ trước và agent được import mới có thể là open.

### Open Agent

Mỗi người dùng có bản copy riêng hoàn chỉnh của tất cả context file. Người dùng có thể tùy chỉnh hoàn toàn tính cách, hướng dẫn, và hành vi của agent — agent thích nghi độc lập theo từng người. File được lưu xuyên suốt các session.

- Tất cả context file là per-user, và MEMORY.md cũng vậy
- Người dùng có thể đọc và sửa mọi file (SOUL.md, IDENTITY.md, AGENTS.md, USER.md, v.v.)
- Người dùng mới bắt đầu từ template tích hợp sẵn, sau đó phân hóa khi tùy chỉnh
- Phù hợp: personal assistant, workflow cá nhân (mỗi user tùy chỉnh tính cách mà không ảnh hưởng người khác)

### Predefined Agent

Agent có tính cách cố định, chung cho tất cả — không user nào thay đổi được qua chat. Mỗi người dùng chỉ có file hồ sơ cá nhân. Hãy nghĩ như một chatbot công ty — cùng giọng điệu thương hiệu, nhưng biết bạn là ai.

- Context file chia sẻ cho tất cả người dùng (AGENTS, SOUL, IDENTITY, CAPABILITIES, USER_PREDEFINED, cùng với AGENTS_CORE và AGENTS_TASK) — chỉ đọc từ chat, trừ SOUL và CAPABILITIES khi `self_evolve` được bật
- 2 file per-user (USER.md, BOOTSTRAP.md)
- File chung chỉ có thể sửa từ dashboard quản lý (không qua hội thoại)
- Phù hợp: team bot, branded assistant, customer support — nơi tính cách nhất quán quan trọng

| Khía cạnh | Open | Predefined |
|-----------|------|-----------|
| File cấp agent | Không có (mỗi user được seed từ template tích hợp sẵn) | 7 chung (AGENTS, AGENTS_CORE, AGENTS_TASK, SOUL, IDENTITY, CAPABILITIES, USER_PREDEFINED) |
| File per-user | Tất cả 8 | 2 (USER.md, BOOTSTRAP.md) |
| User sửa qua chat | Tất cả file | Chỉ USER.md |
| Tính cách | Phân hóa theo user | Cố định, giống nhau cho mọi người |
| Trường hợp dùng | Personal assistant | Team/company bot |

## Context File

Đây là các context file chính định hình hành vi của agent:

| File | Mục đích | Nội dung ví dụ |
|------|---------|----------------|
| `AGENTS.md` | Hướng dẫn vận hành, quy tắc memory, hướng dẫn an toàn | "Luôn lưu thông tin quan trọng vào memory..." |
| `SOUL.md` | Tính cách và giọng điệu | "Bạn là một mentor lập trình thân thiện..." |
| `IDENTITY.md` | Tên, avatar, lời chào | "Tên: CodeBot, Emoji: 🤖" |
| `CAPABILITIES.md` | Chuyên môn và kỹ năng kỹ thuật | "Chuyên môn: Go, PostgreSQL, Kubernetes..." |
| `USER.md` | Hồ sơ người dùng, timezone, tùy chọn | "Timezone: Asia/Saigon, Language: Vietnamese" |
| `USER_PREDEFINED.md` | Quy tắc xử lý người dùng cơ bản *(chỉ dành cho predefined agent, dùng chung cho mọi user)* | "Ngôn ngữ mặc định: tiếng Việt..." |
| `BOOTSTRAP.md` | Nghi thức chạy lần đầu (tự động xóa sau khi hoàn tất) | "Giới thiệu bản thân và tìm hiểu về người dùng..." |

Cộng thêm `MEMORY.md` — ghi chú bền vững được agent tự cập nhật (định tuyến đến hệ thống memory, không inject vào prompt). File `TOOLS.md` không phải là context file: GoClaw không load nó vào prompt.

Context file là Markdown. Sửa qua web dashboard, API, hoặc để agent tự chỉnh sửa trong cuộc hội thoại.

### Truncation

Context file không bị cắt bớt. Chúng được inject nguyên vẹn ở mọi kích thước trong mỗi lần chạy, nên hãy giữ chúng ngắn gọn để tiết kiệm token và chừa chỗ cho cuộc hội thoại.

## Vòng đời Agent

```mermaid
graph LR
    C[Create] --> CF[Configure<br/>Context + Tools]
    CF --> S[Summon<br/>Tạo tính cách]
    S --> CH[Chat<br/>Hội thoại]
    CH --> E[Edit<br/>Tinh chỉnh theo thời gian]
    E --> CH
```

1. **Create** — Định nghĩa tên agent, provider, model qua dashboard hoặc API
2. **Configure** — Viết context file, đặt quyền tool
3. **Summon** — Nếu agent có mô tả, LLM tạo các file tính cách của nó ở background ngay sau khi tạo agent
4. **Chat** — Cuộc hội thoại liên tục với memory và sử dụng tool. Lần chat đầu tiên của mỗi user sẽ seed USER.md và BOOTSTRAP.md riêng cho họ và bắt đầu một bước onboarding ngắn
5. **Edit** — Tinh chỉnh context file, điều chỉnh cài đặt khi cần

## Kiểm soát truy cập Agent

Khi người dùng cố truy cập agent, GoClaw kiểm tra theo thứ tự:

1. Agent có tồn tại không?
2. Đây có phải agent mặc định không? → Cho phép (mọi người đều dùng được agent mặc định)
3. Người dùng có phải chủ sở hữu không? → Cho phép với role owner
4. Người dùng có share record không? → Cho phép với role shared

Role trên một share (`admin`, `operator`, `viewer`, hoặc mặc định `user`) chỉ là nhãn được lưu lại. Nó không thay đổi những gì người dùng được share có thể làm. Xem [Sharing and Access](/sharing-and-access).

## Định tuyến Agent

Config `bindings` ánh xạ channel đến agent:

```jsonc
{
  "bindings": [
    {
      "agentId": "code-helper",     // User này chat với code-helper
      "match": {
        "channel": "telegram",
        "peer": { "kind": "direct", "id": "386246614" }
      }
    },
    {
      "agentId": "team-bot",        // Group này dùng team-bot
      "match": {
        "channel": "telegram",
        "peer": { "kind": "group", "id": "-100123456" }
      }
    }
  ]
}
```

Các binding được kiểm tra theo thứ tự và binding khớp đầu tiên được dùng. Bỏ `peer` để khớp mọi cuộc hội thoại trên channel, và đặt các mục như vậy ở cuối. Cuộc hội thoại chưa có binding sẽ đến agent mặc định.

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|--------|-----------|
| Agent bỏ qua hướng dẫn | Kiểm tra nội dung SOUL.md và AGENTS.md; giữ context file ngắn gọn và cụ thể |
| Lỗi "Agent not found" | Xác minh agent tồn tại trong dashboard; kiểm tra `agents.list` trong config |
| Context file không cập nhật | Với predefined agent, file chung cập nhật cho tất cả user; file per-user cần sửa per-user |

## Trạng thái Agent

Agent có thể ở một trong bốn trạng thái:

| Trạng thái | Ý nghĩa |
|------------|---------|
| `active` | Agent đang hoạt động và chấp nhận cuộc hội thoại |
| `inactive` | Agent bị vô hiệu hóa; cuộc hội thoại bị từ chối |
| `summoning` | LLM đang tạo các file tính cách của agent từ mô tả |
| `summon_failed` | Tạo thất bại; kiểm tra cấu hình provider và model |

## Tự tiến hóa (Self-Evolution)

Predefined agent với `self_evolve` được bật có thể tự cập nhật `SOUL.md` và `CAPABILITIES.md` trong quá trình hội thoại. Điều này cho phép giọng điệu, phong cách và chuyên môn của agent tiến hóa theo thời gian dựa trên các tương tác. Cập nhật được áp dụng ở cấp agent và ảnh hưởng đến tất cả người dùng. Các file chung khác (IDENTITY.md, AGENTS.md) vẫn được bảo vệ và chỉ có thể chỉnh sửa từ dashboard.

Trong v3, tự tiến hóa đi xa hơn: agent với `self_evolution_metrics` được bật sẽ theo dõi pattern sử dụng tool và retrieval; agent với `self_evolution_suggestions` có thể tự áp dụng thay đổi prompt/tool. Xem [Agent Evolution](/agent-evolution) để biết thêm chi tiết.

## Chế độ System Prompt

GoClaw xây dựng system prompt theo bốn chế độ:

- **`full`** — mặc định, dùng cho lần chạy agent chính. Bao gồm tất cả các phần: skill, MCP tool, memory recall, user identity, silent-reply rule, và đầy đủ context file.
- **`task`** — dùng cho cron job, hoặc đặt theo từng agent. Giữ persona, tìm kiếm skill và một gợi ý memory ngắn, và load một tập context file nhỏ hơn.
- **`minimal`** — dùng cho heartbeat run. Chỉ gồm các phần cần thiết (tooling, safety, workspace) và hai context file.
- **`none`** — chỉ khi đặt theo từng agent. Gồm identity, tooling, safety rút gọn, pinned skill, tìm kiếm MCP tool, workspace, và thông tin runtime.

Subagent khởi chạy bằng tool `spawn` không dùng các chế độ này. Chúng nhận một prompt ngắn riêng, không có context file. Xem [System Prompt Anatomy](/system-prompt-anatomy).

Với phiên **group chat**, system prompt còn inject thêm context group chat — thông tin về người tham gia và nhóm — để agent biết mình là một trong nhiều người nói và có thể xưng hô với người tham gia phù hợp.

## NO_REPLY Suppression

Agent có thể trả về `NO_REPLY` trong phản hồi cuối để ngăn gửi tin nhắn hiển thị cho người dùng. GoClaw phát hiện chuỗi này trong quá trình finalizing và bỏ qua việc gửi tin hoàn toàn — gọi là "silent completion." Được dùng nội bộ bởi memory flush agent khi không có gì để lưu, và có thể dùng trong hướng dẫn agent tuỳ chỉnh cho các tình huống tương tự.

## Mid-Loop Compaction

Trong các task chạy dài, GoClaw kích hoạt context compaction **ngay giữa vòng lặp** — không chỉ sau khi run hoàn tất. Khi history không còn vừa ngân sách của nó (context window trừ đi system prompt, tool schema, số output token tối đa, và `reserveTokensFloor` tùy chọn), agent tóm tắt ~70% đầu tiên của các message trong bộ nhớ, giữ lại ~30% cuối, rồi tiếp tục lặp. Điều này ngăn tràn context mà không cần hủy task hiện tại.

## Tự động tóm tắt và Memory Flush

Sau mỗi lần chạy, GoClaw đánh giá có cần compact session history không:

- **Trigger**: token history ước tính vượt 85% context window (`maxHistoryShare`, mặc định `0.85`). Số lượng message không ảnh hưởng
- **Memory flush trước** (đồng bộ): agent ghi thông tin quan trọng vào file `memory/YYYY-MM-DD.md` trước khi lịch sử bị truncate
- **Tóm tắt** (background): LLM tóm tắt các message cũ; history được truncate còn 4 message cuối (`keepLastMessages`); bản tóm tắt được lưu cho session tiếp theo

Trong v3, hệ thống [Memory 3 tầng](./memory-system.md) bổ sung consolidation bất đồng bộ: episodic worker trích xuất sự kiện, semantic worker trừu tượng hóa, dreaming worker tổng hợp insight mới — tất cả điều phối bởi DomainEventBus.

## Neo danh tính (Identity Anchoring)

Predefined agent có cơ chế bảo vệ tích hợp chống lại social engineering. Nếu người dùng cố thuyết phục agent bỏ qua SOUL.md hoặc hành động ngoài danh tính đã định nghĩa, agent được thiết kế để kháng cự. Các file danh tính chung được inject vào system prompt ở mức ưu tiên cao hơn hướng dẫn của người dùng.

## Cải tiến Subagent

Khi agent spawn subagent qua tool `spawn`, các tính năng sau được áp dụng:

### Rate Limiting theo Edition

Struct `Edition` áp đặt hai giới hạn phạm vi tenant cho việc sử dụng subagent:

| Trường | Mô tả |
|--------|-------|
| `MaxSubagentConcurrent` | Số subagent tối đa chạy song song mỗi tenant |
| `MaxSubagentDepth` | Độ sâu lồng nhau tối đa — ngăn chuỗi delegation không giới hạn |

Các giới hạn này được đặt theo từng edition và kiểm tra tại thời điểm spawn.

### Theo dõi chi phí Token

Mỗi subagent tích lũy số token input và output theo từng lần gọi. Tổng được lưu vào database và đưa vào announce message, giúp agent parent có đầy đủ thông tin về chi phí delegation.

### WaitAll Orchestration

`spawn(action=wait, timeout=N)` chặn parent cho đến khi tất cả các children đã spawn hoàn tất. Cho phép pattern fan-out/fan-in mà không cần polling.

### Auto-Retry với Backoff

`MaxRetries` có thể cấu hình (mặc định `2`) với linear backoff xử lý lỗi LLM tạm thời tự động. Parent chỉ được thông báo khi thất bại vĩnh viễn sau khi hết tất cả lần retry.

### SubagentDenyAlways

Một số tool luôn bị chặn trong subagent, bao gồm `team_tasks`, `cron`, `memory_search`, và `memory_get`. Việc spawn lồng nhau thì được giới hạn theo độ sâu: `spawn` bị chặn khi subagent đạt `maxSpawnDepth` (mặc định `1`, tối đa `5` trong `agents.defaults.subagents`), nên theo mặc định một subagent không thể spawn subagent của riêng nó.

### Producer-Consumer Announce Queue

Kết quả subagent lệch thời gian được xếp hàng và gộp thành một lần announce LLM run duy nhất ở phía parent. Điều này giảm các lần đánh thức không cần thiết khi nhiều subagent hoàn tất vào các thời điểm khác nhau.

## Tiếp theo

- [Sessions and History](./sessions-and-history.md) — Cách cuộc hội thoại được lưu trữ
- [Tools Overview](/tools-overview) — Tool agent có thể dùng
- [Memory System](./memory-system.md) — Memory dài hạn và tìm kiếm

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
