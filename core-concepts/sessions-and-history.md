# Sessions and History

> How GoClaw tracks conversations and manages message history.

## Overview

A session is a conversation thread between a user and an agent on a specific channel. GoClaw stores message history in PostgreSQL, automatically compacts long conversations, and manages concurrency so agents don't trip over each other.

## Session Keys

Every session has a unique key that identifies the user, agent, channel, and chat type:

```
agent:{agentId}:{channel}:{kind}:{chatId}
```

| Type | Key Format | Example |
|------|-----------|---------|
| DM | `agent:default:telegram:direct:386246614` | Private chat |
| Group | `agent:default:telegram:group:-100123456` | Group chat |
| Topic | `agent:default:telegram:group:-100123456:topic:99` | Forum topic |
| Thread | `agent:default:telegram:direct:386246614:thread:5` | Threaded reply |
| Subagent | `agent:default:subagent:my-task` | Spawned subtask |
| Cron | `agent:default:cron:reminder-job` | Scheduled job |

This key format means the same user talking to the same agent on Telegram and Discord has two separate sessions with independent history.

> **Session Metadata:** Each session tracks additional fields alongside the key: `label` (display name), `channel`, `model`, `provider`, `spawned_by` (parent session ID for subagents), `spawn_depth`, `input_tokens`, `output_tokens`, `compaction_count`, `context_window`, `last_prompt_tokens`, and `last_message_count`. These fields are queryable for analytics and debugging purposes.
>
> The session list shows `last_prompt_tokens` when a session has it. Runs do not currently record this field, so for most sessions the UI shows an estimate based on the size of the stored messages (`octet_length(messages) / 4 + 12000`).

## Message Storage

Messages are stored as JSONB in PostgreSQL with a write-behind cache:

1. **Read** — On first access, load from DB into memory cache
2. **Write** — Messages accumulate in memory during a turn
3. **Flush** — At the end of the turn, all messages write to DB atomically
4. **List** — Session listing always reads from DB (not cache)

This approach minimizes DB writes while ensuring durability.

## History Pipeline

Before sending history to the LLM, GoClaw runs a 3-stage pipeline:

### 1. Limit Turns

Keep only the last N user turns (and their associated assistant/tool messages). Older turns are dropped to stay within the context window.

### 2. Prune Context

Tool results can be large. GoClaw starts trimming old ones when history passes 70% of its token budget. The **history budget** is the context window minus the system prompt and tool schemas, the max output tokens, and the optional `reserveTokensFloor`. Trimming then runs in two passes:

| Condition (default) | Action |
|-----------|--------|
| History tokens ≥ 0.3 of the history budget (normally true past the 70% mark) | **Soft trim**: Tool results exceeding 6,000 chars → keep first 3,000 + last 3,000. Results of `read_image`, `read_document`, `read_audio`, and `read_video` get 8,000 chars and keep 4,000 + 4,000 |
| Still ≥ 0.5 of the history budget after soft trim, and prunable tool results total at least 50,000 chars | **Hard clear**: Replace entire tool result with `[Old tool result content cleared]`. Media results are never cleared |

If `contextPruning.mode` is set to `"cache-ttl"` and the provider supports prompt caching, trimming also waits until the cache TTL (default `5m`) has passed since the last trim. If history goes over the whole budget before that, GoClaw skips trimming and compacts instead. Set the mode to `"off"` to disable trimming.

Protected messages (never pruned): last 3 assistant messages. System message(s) and the first user message form a stable prefix that is never pruned.

### 3. Sanitize

Repair broken tool_use/tool_result pairs that were split by truncation. The LLM expects matched pairs — orphaned tool calls cause errors.

## V3 Pipeline Architecture

Every agent run goes through an **8-stage pipeline**. It is always on: the `v3_pipeline_enabled` flag is still accepted for backward compatibility but has no effect. The session flow maps to these stages:

| Stage | What happens |
|-------|-------------|
| **ContextStage** (once) | Inject context values, resolve per-user workspace, ensure per-user files, limit and sanitize history, build system prompt |
| **ThinkStage** | Filter tools (PolicyEngine), call LLM |
| **PruneStage** | Count history tokens; trim old tool results past 70% of the history budget; flush memory and compact if history exceeds the whole budget |
| **ToolStage** | Execute tool calls — in parallel (up to 4 at a time) only when every call in the batch is an eligible read-only tool, otherwise one by one |
| **ObserveStage** | Process tool results, capture the final response |
| **CheckpointStage** | Save pending messages every 5 iterations for crash recovery |
| **FinalizeStage** (once) | Sanitize output, detect `NO_REPLY`, flush messages atomically, update session metadata, emit run event |

**Memory consolidation in v3**: The PruneStage triggers memory flush **synchronously during the iteration loop** (not only at end-of-session). This means long-running turns extract episodic facts before history is pruned, rather than waiting for the post-turn compaction phase. It happens when history exceeds the whole history budget, just before mid-loop compaction.

The pipeline runner, not a stage, counts iterations and ends the loop on max iterations or cancellation.

## Auto-Compaction

Long conversations trigger automatic compaction:

**Trigger:** after a run, the estimated history tokens exceed 85% of the agent's context window (`maxHistoryShare`, default `0.85`). The number of messages does not matter.

**What happens:**

```mermaid
graph LR
    T[Trigger<br/>history over 85% ctx] --> MF[Memory Flush<br/>Extract facts → memory]
    MF --> SUM[Summarize<br/>Condense history]
    SUM --> INJ[Inject<br/>Summary replaces old msgs]
```

1. **Memory flush** (synchronous, 90s timeout) — Important facts are extracted and saved to the memory system
2. **Summarize** (background, 120s timeout) — Old messages are condensed into a summary
3. **Inject** — The summary replaces old messages; the last 4 messages (`keepLastMessages`) are kept verbatim, or a few more when needed to keep a tool call together with its results

A per-session lock prevents concurrent compaction. If a second compaction triggers while one is running, it's skipped.

### Mid-Loop Compaction

GoClaw may also compact history **during a long agent turn** if history exceeds the whole [history budget](#2-prune-context) mid-loop, even after old tool results are trimmed. It summarizes the older messages and keeps the last 30% (at least `keepLastMessages`). This is transparent to the agent — it continues running with the compacted history injected.

### Compaction Overflow Recovery

If the context budget is still exceeded **after** a compaction sweep (for example, when the system prompt and tool schemas alone nearly fill the window), GoClaw performs a secondary recovery sweep before returning an error. This overflow recovery path (introduced in PR #958) caps the number of retry attempts at one and surfaces an error to the caller only if the context is still over budget after the recovery sweep. In practice this prevents hard context-overflow failures for agents with very large tool schemas or system prompts.

## Concurrency

| Chat Type | Max Concurrent | Notes |
|-----------|:-----------:|-------|
| DM | 1 | Single-threaded — messages queue up |
| Group | 3 | Several users can get answers at the same time |

Group sessions drop to 1 run at a time once the session uses 60% or more of its context window.

> **Note:** These limits apply to messages from channels and are fixed in the gateway. Other session types run one message at a time.

### Queue Modes

| Mode | Behavior |
|------|----------|
| `queue` | FIFO — messages processed in order |
| `followup` | Same as `queue`: the new message is added as its own entry and runs after the current one |
| `interrupt` | Cancel current task, process new message |

Queue capacity is 10 by default. When full, the oldest message is dropped (drop policy: `old`). The default debounce window is 800ms — rapid messages within this window are merged before processing.

### User Controls

- `/stop` — Cancel the oldest running task
- `/stopall` — Cancel all tasks and drain the queue

## Common Issues

| Problem | Solution |
|---------|----------|
| Agent "forgot" earlier messages | History was compacted; check memory for extracted facts |
| Slow responses in groups | Long sessions process one message at a time; use `/reset` to start a fresh session |
| Duplicate responses | Check queue mode; `queue` mode prevents this |

## What's Next

- [Memory System](../core-concepts/memory-system.md) — How long-term memory works
- [Tools Overview](/tools-overview) — Available tools for agents
- [Multi-Tenancy](/multi-tenancy) — Per-user session isolation

<!-- goclaw-source: 29457bb3 | updated: 2026-04-25 -->
