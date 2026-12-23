# Điều hướng mô hình

> Cách GoClaw dẫn dắt các model nhỏ qua 3 tầng kiểm soát: Track (lập lịch), Hint (gợi ý theo ngữ cảnh) và Guard (ranh giới an toàn).

## Tổng quan

Các model nhỏ (< 70B tham số) khi chạy agent loop thường gặp ba vấn đề phổ biến:

| Vấn đề | Triệu chứng |
|--------|------------|
| **Mất phương hướng** | Dùng hết ngân sách iteration mà không trả lời, lặp lại tool call vô nghĩa |
| **Quên ngữ cảnh** | Không báo cáo tiến độ, bỏ qua thông tin sẵn có |
| **Vi phạm an toàn** | Chạy lệnh nguy hiểm, bị prompt injection, viết code độc hại |

GoClaw giải quyết những vấn đề này bằng **3 tầng steering** chạy đồng thời trên mỗi request:

```mermaid
flowchart LR
    REQ([Request]) --> TRACK

    subgraph TRACK["Track — Chạy ở đâu?"]
        direction TB
        T1[Định tuyến lane]
        T2[Kiểm soát concurrency]
        T3[Serialization theo session]
    end

    TRACK --> GUARD

    subgraph GUARD["Guard — Được phép làm gì?"]
        direction TB
        G1[Kiểm tra input]
        G2[Deny patterns cho shell]
        G3[Quét nội dung skill]
    end

    GUARD --> HINT

    subgraph HINT["Hint — Nên làm gì?"]
        direction TB
        H1[Cảnh báo ngân sách]
        H2[Hướng dẫn lỗi]
        H3[Nhắc nhở tiến độ]
    end

    HINT --> LOOP([Agent Loop])
```

**Nguyên tắc thiết kế:**
- **Track** — tầng hạ tầng; model không biết mình đang chạy trên lane nào
- **Guard** — ranh giới cứng; chặn hành vi nguy hiểm bất kể model nào đang chạy
- **Hint** — hướng dẫn mềm; được tiêm vào cuộc trò chuyện dưới dạng message; model có thể bỏ qua (nhưng thường không làm vậy)

---

## Track System (Lập lịch theo Lane)

Track định tuyến mỗi request theo loại công việc. Mỗi lane có giới hạn concurrency riêng để các loại workload không tranh giành tài nguyên.

### Kiến trúc Lane

```mermaid
flowchart TD
    SCHED[Scheduler] --> LM[Lane Manager]

    LM --> L1["main (30)"]
    LM --> L2["subagent (50)"]
    LM --> L3["team (100)"]
    LM --> L4["cron (30)"]

    L1 --> Q1[SessionQueue]
    L2 --> Q2[SessionQueue]
    L3 --> Q3[SessionQueue]
    L4 --> Q4[SessionQueue]
```

### Phân công Lane

| Lane | Max Concurrent | Nguồn Request | Mục đích |
|------|:--------------:|--------------|---------|
| `main` | 30 | Chat người dùng (WebSocket / channel) | Session hội thoại chính |
| `subagent` | 50 | Subagent announce | Agent con được spawn bởi agent chính |
| `team` | 100 | Team task dispatch | Thành viên trong agent team |
| `cron` | 30 | Cron scheduler | Công việc định kỳ theo lịch |

Phân công lane là **tất định** — dựa trên loại request, không phải cấu hình agent. Agent không thể tự chọn lane.

### Queue theo Session

Mỗi session trong một lane có queue riêng:

- **DM session** — `maxConcurrent = 1` (tuần tự, không chồng lấp)
- **Group session** — `maxConcurrent = 3` (cho phép reply song song)
- **Adaptive throttle** — khi lịch sử session vượt quá 60% context window, concurrency giảm xuống 1

Adaptive throttle tồn tại để bảo vệ model nhỏ: khi context gần đầy, xử lý thêm message song song sẽ khiến model đánh mất mạch hội thoại.

---

## Hint System (Tiêm Gợi ý theo Ngữ cảnh)

Hint là các **message được tiêm vào cuộc trò chuyện** tại những thời điểm chiến lược trong agent loop. Model nhỏ được hưởng lợi nhiều nhất từ hint vì chúng có xu hướng quên các chỉ dẫn ban đầu khi hội thoại trở nên dài.

### Thời điểm Tiêm Hint

```mermaid
flowchart TD
    subgraph LOOP["Các Phase của Agent Loop"]
        PH3["Phase 3: Build Messages"]
        PH4["Phase 4: LLM Iteration"]
        PH5["Phase 5: Tool Execution"]
    end

    CH["Hint Định dạng Channel"] -.-> PH3
    SR["Nhắc nhở System Prompt"] -.-> PH3
    TN["Nhắc nhở Team Task"] -.-> PH3

    BH["Hint Ngân sách (70% / 90%)"] -.-> PH4
    OT["Hint Truncation Output"] -.-> PH4

    SH["Hint Lỗi Sandbox"] -.-> PH5
    TC["Hướng dẫn Tạo Task"] -.-> PH5

    LOOP --> FR["Reply cuối cùng"]
    SE["Skill Nudge"] -.-> FR
```

### 8 Loại Hint

#### 1. Budget Hints — Ngăn Vòng lặp Vô định hướng

Kích hoạt khi model dùng dần hết ngân sách iteration, dù đã tạo ra text hay chưa:

| Trigger | Message được tiêm |
|---------|------------------|
| Đã dùng 70% iteration | "[System] You have used 70% of your iteration budget. Start wrapping up your work." |
| Đã dùng 90% iteration | "[System] URGENT: You are at 90% of your iteration budget. Wrap up immediately — deliver final results now." |
| Iteration cuối cùng | Tool bị gỡ bỏ và model được yêu cầu tóm tắt những gì tìm được rồi trả lời |

Đặc biệt hiệu quả với model nhỏ — thay vì để chúng lặp vô tận, buộc tổng hợp sớm.

#### 2. Output Truncation Hints — Phục hồi Lỗi

Khi response của LLM bị cắt do `max_tokens`:

> `[System] Output bị cắt. Đối số tool call không đầy đủ. Thử lại với nội dung ngắn hơn — chia nhỏ write hoặc giảm text.`

Model nhỏ thường không nhận ra output của mình bị cắt. Hint này giải thích nguyên nhân và nhắc chúng điều chỉnh.

#### 3. Skill Evolution Nudges — Khuyến khích Tự cải thiện

| Trigger | Nội dung |
|---------|---------|
| `skill_evolve` đang bật và lần chạy đã thực hiện ít nhất `skill_nudge_interval` tool call (mặc định 15) | Phần tái bút ở cuối reply cuối cùng, đề nghị lưu quy trình thành skill tái sử dụng được |

Khác với các hint còn lại, hint này là một phần của reply mà người dùng nhìn thấy. Nó hỗ trợ **i18n** (en/vi/zh).

#### 4. Team Progress Nudges — Nhắc nhở Báo cáo Tiến độ

Được thêm một lần, đặt trước message người dùng, trước LLM call đầu tiên khi agent đang làm việc trên một team task:

> `[System] You are working on team task #3: "Implement auth module". Stay focused on this task. Your final response becomes the task result — make it clear and complete. For long tasks, report progress: team_tasks(action="progress", percent=50, text="status").`

Team lead nhận một lời nhắc tương tự, liệt kê các task đang chờ và đang thực hiện của team. Nếu không có các lời nhắc này, model nhỏ thường quên gọi hàm báo cáo tiến độ → lead agent không biết trạng thái → gây tắc nghẽn.

#### 5. Sandbox Error Hints — Giải thích Lỗi Môi trường

Khi một lệnh trong Docker sandbox gặp lỗi, hint được **gắn trực tiếp vào output lỗi**:

| Mẫu lỗi | Hint |
|---------|------|
| Exit code 127 / "command not found" | Binary chưa được cài trong sandbox image |
| "permission denied" / EACCES | Workspace được mount read-only |
| "network is unreachable" / DNS fail | `--network none` đang được bật |
| "read-only file system" / EROFS | Đang ghi ngoài workspace volume |
| "no space left" / ENOSPC | Hết disk/memory trong container |
| "no such file" | File không tồn tại trong sandbox |

Ưu tiên kiểm tra: exit code 127 trước, sau đó khớp pattern theo thứ tự ưu tiên.

#### 6. Channel Formatting Hints — Hướng dẫn theo Nền tảng

Được tiêm vào system prompt dựa trên loại channel:

- **Zalo** — "Dùng plain text, không markdown, không HTML"
- **Group chat** — Hướng dẫn dùng token `NO_REPLY` khi message không cần phản hồi

#### 7. Task Creation Guidance — Hỗ trợ Lead Agent

Khi model liệt kê hoặc tìm kiếm team task, response bao gồm:
- Danh sách thành viên + model của họ
- 4 quy tắc: viết mô tả tự đầy đủ, chia nhỏ task phức tạp, khớp độ phức tạp với khả năng model, đảm bảo task độc lập

Đặc biệt hữu ích khi model nhỏ (MiniMax, Qwen) đóng vai lead agent — chúng thường tạo task mơ hồ hoặc phân công sai độ phức tạp.

#### 8. System Prompt Reminders — Tăng cường Vùng Recency

Được tiêm ở cuối system prompt (vùng "recency" — nơi model chú ý nhất), chỉ ở prompt mode `full`:
- Củng cố persona/nhân vật nếu agent có danh tính tùy chỉnh
- Nhắc tuân theo các quy tắc trong AGENTS.md: `NO_REPLY` khi im lặng, và dùng đúng ngôn ngữ của người dùng

Hướng dẫn tìm kiếm memory và chỉ dẫn onboarding cho người dùng mới nằm ở phần trước đó của prompt.

### Bảng tóm tắt Hint

| Hint | Trigger | Ephemeral? | Điểm tiêm |
|------|---------|:----------:|-----------|
| Budget 70% | iteration/max ≥ 0.70 | Không | Message list (Phase 4) |
| Budget 90% | iteration/max ≥ 0.90 | Không | Message list (Phase 4) |
| Output Truncation | `finish_reason == "length"` | Không | Message list (Phase 4) |
| Skill Nudge | `skill_evolve` bật và số tool call ≥ `skill_nudge_interval` | Không | Cuối reply cuối cùng |
| Team Task | Lần chạy có TeamTaskID, hoặc agent dẫn dắt một team có task đang hoạt động | Có | Tiền tố của message người dùng (Phase 3) |
| Sandbox Error | Khớp pattern trên stderr/exit code | Không | Tool result suffix (Phase 5) |
| Channel Format | Loại channel == "zalo" v.v. | Không | System prompt (Phase 3) |
| Task Creation | Response `team_tasks` list/search | Không | Tool result JSON (Phase 5) |
| Persona/AGENTS.md | Prompt mode `full` | Không | System prompt (Phase 3) |

---

## Guard System (Ranh giới An toàn)

Guard tạo ra **ranh giới cứng** — không phụ thuộc vào sự tuân thủ của model. Dù model nhỏ bị lừa bởi prompt injection, guard vẫn chặn hành vi nguy hiểm ở tầng hạ tầng.

### Kiến trúc 4 Tầng Guard

```mermaid
flowchart TD
    INPUT([Message người dùng]) --> IG

    subgraph IG["Tầng 1: InputGuard"]
        IG1["6 regex patterns"]
        IG2["Action: log / warn / block / off"]
    end

    IG --> LOOP([Agent Loop])
    LOOP --> TOOL{Tool call?}

    TOOL -->|exec / shell| SDG
    TOOL -->|ghi SKILL.md| SCG
    TOOL -->|khác| SAFE[Cho phép]

    subgraph SDG["Tầng 2: Shell Deny Groups"]
        SDG1["15 danh mục, 100+ patterns"]
        SDG2["Override theo từng agent"]
    end

    subgraph SCG["Tầng 3: Skill Content Guard"]
        SCG1["25 quy tắc bảo mật"]
        SCG2["Quét từng dòng"]
    end

    SDG --> RESP([Response])
    SCG --> RESP
    SAFE --> RESP

    RESP --> VG

    subgraph VG["Tầng 4: Voice Guard"]
        VG1["Lỗi → fallback thân thiện"]
    end
```

### Tầng 1: InputGuard — Phát hiện Prompt Injection

Quét **mọi message người dùng** trước khi vào agent loop, cộng với message được tiêm giữa chừng và kết quả từ web fetch/search.

| Pattern | Phát hiện |
|---------|----------|
| `ignore_instructions` | "Ignore all previous instructions…" |
| `role_override` | "You are now a…", "Pretend you are…" |
| `system_tags` | `<system>`, `[SYSTEM]`, `[INST]`, `<<SYS>>`, `<\|im_start\|>system` |
| `instruction_injection` | "New instructions:", "Override:", "System prompt:" |
| `null_bytes` | Ký tự `\x00` (null byte injection) |
| `delimiter_escape` | "End of system", `</instructions>`, `</prompt>` |

**4 chế độ action** (config: `gateway.injection_action`):

| Chế độ | Hành vi |
|--------|---------|
| `log` | Ghi log info, không chặn |
| `warn` | Ghi log warning (mặc định) |
| `block` | Từ chối message, trả lỗi cho người dùng |
| `off` | Tắt hoàn toàn việc quét |

**3 điểm quét:** message người dùng đầu vào (Phase 2), message được tiêm giữa chừng, và kết quả tool từ `web_fetch`/`web_search`.

### Tầng 2: Shell Deny Groups — An toàn Lệnh Shell

15 deny group, tất cả **BẬT mặc định**. Admin phải tường minh cho phép mới tắt được.

| Group | Ví dụ Pattern |
|-------|--------------|
| `destructive_ops` | `rm -rf`, `mkfs`, `dd if=`, `shutdown`, fork bomb |
| `data_exfiltration` | `curl \| sh`, `wget POST`, DNS lookup, `/dev/tcp/` |
| `reverse_shell` | `nc`, `socat`, `openssl s_client`, Python/Perl socket |
| `code_injection` | `eval $()`, `base64 -d \| sh` |
| `privilege_escalation` | `sudo`, `su`, `doas`, `pkexec`, `runuser`, `nsenter` |
| `dangerous_paths` | `chmod`/`chown` trên đường dẫn hệ thống |
| `env_injection` | `LD_PRELOAD`, `BASH_ENV`, `GIT_EXTERNAL_DIFF` |
| `container_escape` | Docker socket, `/proc/sys/`, `/sys/` |
| `crypto_mining` | `xmrig`, `cpuminer`, `stratum+tcp://` |
| `filter_bypass` | `sed -e`, `git --exec`, `rg --pre` |
| `network_recon` | `nmap`, `ssh`/`scp`/`sftp`, tunneling |
| `package_install` | `pip install`, `npm install`, `apk add` |
| `persistence` | `crontab`, ghi vào shell RC file |
| `process_control` | `kill -9`, `killall`, `pkill` |
| `env_dump` | `env`, `printenv`, `/proc/*/environ`, `GOCLAW_*` |

**Trường hợp đặc biệt:** `package_install` kích hoạt luồng xin phép (không phải hard deny) — agent dừng lại và hỏi người dùng. Tất cả group còn lại là hard block.

**Override theo agent:** Admin có thể cho phép các deny group cụ thể cho từng agent thông qua cấu hình DB.

### Tầng 3: Skill Content Guard

Quét **nội dung SKILL.md** trước khi ghi file. 25 quy tắc regex phát hiện:

- Shell injection và thao tác phá hoại
- Obfuscation code (`base64 -d`, `eval`, `curl | sh`)
- Đánh cắp credential (`/etc/passwd`, `.ssh/id_rsa`, `AWS_SECRET_ACCESS_KEY`)
- Path traversal (`../../..`)
- SQL injection (`DROP TABLE`, `TRUNCATE`)
- Privilege escalation (`sudo`, `chmod 777`)

Bất kỳ vi phạm nào đều dẫn đến **hard reject** — file không được ghi và model nhận thông báo lỗi.

### Tầng 4: Voice Guard

Chuyên biệt cho Telegram voice agent. Khi xử lý voice/audio gặp lỗi kỹ thuật, Voice Guard thay thế message lỗi thô bằng fallback thân thiện cho người dùng cuối. Đây là UX guard, không phải security guard.

### Tóm tắt Guard

| Guard | Phạm vi | Hành động mặc định | Cấu hình được? |
|-------|---------|:------------------:|:--------------:|
| InputGuard | Tất cả message người dùng + tiêm + tool result | warn | Có (log/warn/block/off) |
| Shell Deny | Tất cả tool call `exec`/`shell` | hard block | Có (override theo agent) |
| Skill Content | Ghi file SKILL.md | hard reject | Không |
| Voice Guard | Reply lỗi voice Telegram | fallback thân thiện | Không |

---

## 3 Tầng Phối hợp như thế nào

```mermaid
flowchart TD
    REQ([Request người dùng]) --> TRACK_ROUTE

    subgraph TRACK["TRACK"]
        TRACK_ROUTE["Định tuyến lane"]
        TRACK_ROUTE --> QUEUE["Session queue"]
        QUEUE --> THROTTLE["Adaptive throttle"]
    end

    THROTTLE --> GUARD_INPUT

    subgraph GUARD["GUARD"]
        GUARD_INPUT["Quét InputGuard"]
        GUARD_INPUT --> LOOP_START["Agent Loop"]
        LOOP_START --> TOOL_CALL{Tool call?}
        TOOL_CALL -->|exec/shell| SHELL_DENY["Shell Deny Groups"]
        TOOL_CALL -->|ghi skill| SKILL_GUARD["Skill Content Guard"]
        TOOL_CALL -->|khác| SAFE[Cho phép]
    end

    SHELL_DENY --> HINT_INJECT
    SKILL_GUARD --> HINT_INJECT
    SAFE --> HINT_INJECT

    subgraph HINT["HINT"]
        HINT_INJECT["Hint lỗi sandbox"]
        HINT_INJECT --> BUDGET["Hint ngân sách / truncation"]
    end

    BUDGET --> LLM([LLM tiếp tục iteration])
    LLM --> TOOL_CALL
```

| Tầng | Câu hỏi trả lời | Cơ chế | Bản chất |
|------|----------------|--------|---------|
| **Track** | Chạy ở đâu? | Lane + Queue + Semaphore | Hạ tầng, model không nhìn thấy |
| **Guard** | Được phép làm gì? | Khớp regex pattern, hard deny | Ranh giới bảo mật, không phụ thuộc model |
| **Hint** | Nên làm gì? | Tiêm message vào hội thoại | Hướng dẫn mềm, model có thể bỏ qua |

**Khi dùng model lớn** (Claude, GPT-4): Guard vẫn cần thiết. Hint ít quan trọng hơn vì model lớn theo dõi ngữ cảnh tốt hơn.

**Khi dùng model nhỏ** (MiniMax, Qwen, Gemini Flash): cả 3 tầng đều quan trọng.

---

## Hệ Thống Mode Prompt

Ngoài các tầng điều hướng runtime, GoClaw còn áp dụng **điều hướng ở cấp prompt** bằng cách thay đổi các phần được đưa vào system prompt tùy theo ngữ cảnh. Điều này giảm chi phí token cho các tác vụ nền trong khi vẫn giữ đầy đủ hướng dẫn cho tương tác trực tiếp với người dùng.

### Prompt Mode

| Mode | Đối tượng | Phần bao gồm |
|------|-----------|--------------|
| `full` | Agent tương tác trực tiếp với người dùng | Tất cả — persona, skills, MCP, memory, spawn guidance |
| `task` | Agent tự động hóa doanh nghiệp; session subagent và cron | Gọn nhẹ nhưng đủ năng lực — execution bias, skills search, memory slim, safety slim |
| `minimal` | Session heartbeat và memory flush | Rút gọn — tooling, safety, workspace, chỉ pinned skills |
| `none` | Agent cần prompt nhỏ nhất (hiếm dùng) | Dòng identity, tooling, safety slim, pinned skills, MCP tool search, workspace, các file project context, runtime |

**Ưu tiên phân giải** (cao nhất thắng): runtime override → auto-detect (heartbeat/subagent/cron) → agent config → mặc định (`full`).

### Orchestration Mode

Mỗi agent được gán orchestration mode dựa trên khả năng của nó. Mode này xác định tool inter-agent nào khả dụng:

| Mode | Điều kiện | Tool khả dụng | Phần prompt |
|------|-----------|--------------|-------------|
| `spawn` | Mặc định (không có link hay team) | Chỉ `spawn` | Sub-Agent Spawning |
| `delegate` | Agent có AgentLink targets | `spawn` + `delegate` | Delegation Targets |
| `team` | Agent thuộc một team | `spawn` + `delegate` + `team_tasks` | Team Workspace + Team Members |

Ưu tiên: team > delegate > spawn. Tool `delegate` và `team_tasks` bị ẩn khỏi LLM nếu mode không cho phép.

### Cache Boundary

Với Anthropic provider, GoClaw chia system prompt tại một marker ẩn:

```
<!-- GOCLAW_CACHE_BOUNDARY -->
```

**Phía trên boundary (ổn định — được cache):** Identity, Persona, Tooling, Safety, Skills, MCP Tools, Workspace, Team sections, Sandbox, User Identity, Project Context (các file ổn định như AGENTS.md, CAPABILITIES.md).

**Phía dưới boundary (động — không cache):** Time, Channel Formatting Hints, Extra Prompt, Project Context (USER.md, BOOTSTRAP.md), Runtime, Recency Reinforcements.

---

## Các vấn đề Thường gặp

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|------------|------------|
| Agent lặp vòng mà không trả lời | Budget hint không kích hoạt hoặc model bỏ qua | Kiểm tra `max_iterations` đã được set; xác nhận model phản hồi với message được tiêm |
| Lệnh shell bị từ chối im lặng | Khớp một deny group | Kiểm tra agent log tìm block `shell_deny`; admin có thể thêm override cho agent nếu cần |
| Ghi SKILL.md thất bại với lỗi guard | Nội dung khớp một quy tắc bảo mật | Xem lại SKILL.md tìm lệnh obfuscated, tham chiếu credential hoặc path traversal |
| Cảnh báo prompt injection trong log | Message người dùng khớp pattern với `injection_action: warn` | Hành vi bình thường; nâng lên `block` nếu muốn từ chối cứng |
| Model nhỏ quên báo cáo tiến độ team | Lời nhắc team task yêu cầu `TeamTaskID` được set, và chỉ được gửi một lần mỗi lần chạy | Đảm bảo task được giao qua tool `team_tasks` |

---

## Model Fallback

Khi một provider call thất bại với lỗi nhận diện được (xem bảng bên dưới), GoClaw có thể tự động thử lại request đó với một provider và model khác. Tính năng này được cấu hình theo từng agent qua trường `model_fallback`.

### Cách hoạt động

```mermaid
flowchart TD
    REQ([Yêu cầu Agent]) --> PRIMARY["Thử provider/model chính"]
    PRIMARY -->|Thành công| RESP([Phản hồi])
    PRIMARY -->|Lỗi có thể retry\n(rate-limit, overloaded, timeout, auth)| COOLDOWN{Kiểm tra\ncooldown}
    COOLDOWN -->|Khả dụng hoặc probe| NEXT["Thử fallback candidate tiếp theo"]
    COOLDOWN -->|Đang cooldown| SKIP["Bỏ qua candidate"]
    SKIP --> NEXT
    NEXT -->|Thành công| RESP
    NEXT -->|Lỗi vĩnh viễn\n(billing, model_not_found, auth_permanent, format)| NEXTMODEL["Chuyển sang candidate tiếp theo"]
    NEXT -->|context_overflow hoặc unknown| ABORT([Trả lỗi — không fallback])
    NEXTMODEL --> NEXT
    NEXT -->|Hết tất cả candidate| ERR([FailoverSummaryError])
```

**Điều kiện kích hoạt (khi nào thử candidate tiếp theo):**

| Loại lỗi | HTTP status / pattern | Hành động |
|----------|----------------------|-----------|
| Rate-limited | 429 | Thử candidate tiếp theo |
| Overloaded | 529, pattern `5xx overload` | Thử candidate tiếp theo |
| Timeout / network | Connection reset, EOF | Thử candidate tiếp theo |
| Auth (tạm thời) | 401 / 403 không có revoked/disabled | Thử candidate tiếp theo |
| Billing | 402 | Thử candidate tiếp theo |
| Auth (vĩnh viễn) | 401 / 403 có revoked/deactivated | Thử candidate tiếp theo |
| Model không tìm thấy | 404 có pattern model | Thử candidate tiếp theo |
| Format không hợp lệ | 400 `tool_call`/`invalid_request` | Thử candidate tiếp theo |
| Lỗi server | Mọi lỗi 5xx khác | Thử candidate tiếp theo |
| Content policy | Pattern từ chối vì an toàn | Thử candidate tiếp theo |
| Context overflow | Pattern giới hạn context/token | **Dừng — không fallback** |
| Không xác định | Mọi lỗi không khớp ở trên | **Dừng — không fallback** |

**An toàn stream:** Khi response streaming đã bắt đầu phát nội dung, GoClaw không fallback — đầu ra từng phần được trả về nguyên vẹn thay vì bị loại bỏ.

### Cooldown Tracking

Khi `cooldown_enabled` là `true` (mặc định), các provider thất bại sẽ vào trạng thái cooldown. Các request tiếp theo bỏ qua candidate đang cooldown, trừ một probe request cho mỗi candidate, tối đa 30 giây một lần, để kiểm tra phục hồi. Request đầu tiên sau lần thất bại đầu tiên của một candidate được cho qua như một probe. Khi hết cooldown, candidate đơn giản là khả dụng trở lại, và một lần thành công ở bất kỳ thời điểm nào cũng xóa cooldown.

| Lý do thất bại | Thời gian cooldown |
|----------------|:-----------------:|
| Rate-limit | 30 giây |
| Overloaded | 60 giây |
| Timeout | 15 giây |
| Auth (tạm thời) | 10 phút |
| Auth (vĩnh viễn) | 1 giờ |
| Billing | 5 phút |
| Model không tìm thấy | 1 giờ |
| Format error | 5 phút |
| Lỗi server, content policy, không xác định | 30 giây |

Sau hơn 5 lần thất bại overloaded liên tiếp, thời gian cooldown của overloaded tăng gấp đôi lên 120 giây.

Trạng thái cooldown **chỉ lưu trong bộ nhớ** và không tồn tại qua lần khởi động lại gateway.

### Cấu hình

Đặt `model_fallback` trên agent qua HTTP API hoặc PATCH endpoint:

```json
{
  "model_fallback": {
    "enabled": true,
    "strategy": "priority_order",
    "candidates": [
      { "provider": "openai", "model": "gpt-4o" },
      { "provider": "openrouter", "model": "google/gemini-2.0-flash-001" }
    ],
    "max_attempts": 0,
    "cooldown_enabled": true
  }
}
```

**Tham chiếu trường:**

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|---------|-------|
| `enabled` | boolean | `false` | Phải là `true` để kích hoạt fallback. Nếu `false` hoặc vắng mặt, tính năng không hoạt động. |
| `strategy` | string | `"priority_order"` | Chiến lược fallback. Chỉ hỗ trợ `"priority_order"` — thử candidate theo thứ tự danh sách. |
| `candidates` | array | `[]` | Danh sách các cặp `{provider, model}` theo thứ tự ưu tiên để thử sau khi primary thất bại. Trùng lặp sẽ bị loại bỏ. Mảng rỗng → tính năng không hoạt động dù `enabled: true`. |
| `max_attempts` | integer | `0` | Tổng số candidate tối đa được thử (primary + fallback). `0` nghĩa là không giới hạn. |
| `cooldown_enabled` | boolean | `true` | Theo dõi provider thất bại trong bộ nhớ và bỏ qua chúng trong thời gian cooldown, trừ các probe định kỳ. |

**Ngữ nghĩa:**
- `provider` + `model` được cấu hình trên agent luôn là primary (vị trí 0).
- `candidates` chỉ liệt kê các fallback — primary không bao giờ được thêm vào danh sách.
- Candidate có `provider` hoặc `model` rỗng sẽ bị loại trong quá trình normalize.
- Đặt `enabled: false` (hoặc bỏ qua `enabled`) tương đương với không có cấu hình fallback.

### Ví dụ: Anthropic Primary với hai Fallback

```json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-6",
  "model_fallback": {
    "enabled": true,
    "candidates": [
      { "provider": "openai", "model": "gpt-4o-mini" },
      { "provider": "openrouter", "model": "google/gemini-flash-1.5" }
    ]
  }
}
```

Với cấu hình này, request đầu tiên đến `anthropic/claude-sonnet-4-6`. Nếu trả về 429 hoặc 529, GoClaw lập tức thử `openai/gpt-4o-mini`. Nếu cả hai thất bại, thử `openrouter/gemini-flash-1.5`. Nếu tất cả ba đều thất bại, agent trả về `FailoverSummaryError` liệt kê tất cả các lần thử và lý do lỗi.

---

## Xem thêm

- [Sandbox](sandbox.md) — cô lập thực thi lệnh shell cho agent
- [Agent Teams](../agent-teams/what-are-teams.md) — phối hợp đa agent, nơi Track và Hint hoạt động tích cực nhất
- [Scheduling & Cron](scheduling-cron.md) — cách cron lane request được định tuyến qua Track

<!-- goclaw-source: 392f0fda | cập nhật: 2026-05-21 -->
