# Memory System

> How agents remember facts across conversations using a 3-tier architecture with automatic consolidation.

## Overview

GoClaw v3 gives agents long-term memory that persists across sessions. Memory is organized into three tiers — working memory, episodic memory, and semantic memory — each serving a distinct purpose in the recall lifecycle. A background consolidation pipeline automatically promotes memories across tiers without any agent action required.

## 3-Tier Memory Architecture

```mermaid
graph TD
    L0["L0 — Working Memory<br/>(MEMORY.md, memory/*.md)<br/>FTS + Vector, per-agent/user"]
    L1["L1 — Episodic Memory<br/>(episodic_summaries table)<br/>Session summaries, 90-day TTL"]
    L2["L2 — Semantic Memory<br/>(Knowledge Graph)<br/>Entities + relations, temporal"]

    L0 -->|"dreaming_worker promotes<br/>after ≥5 unpromoted episodes"| L0
    L1 -->|"episodic_worker creates<br/>on session.completed"| L1
    L1 -->|"semantic_worker extracts<br/>KG facts on episodic.created"| L2
    L1 -->|"dreaming_worker synthesizes<br/>into long-term MEMORY.md"| L0
```

| Tier | Storage | Content | Lifespan | Search |
|------|---------|---------|---------|--------|
| **L0 Working** | `memory_documents` + `memory_chunks` (text and embeddings) | Agent-curated facts, auto-flush notes, dreaming output | Permanent until deleted | FTS + vector hybrid |
| **L1 Episodic** | `episodic_summaries` | Session summaries, key topics, L0 abstracts (plus approved [passive channel facts](#passive-channel-memory-extraction)) | 90 days | FTS + HNSW vector |
| **L2 Semantic** | Knowledge Graph tables | Entities, relations, temporal validity windows | Permanent | Graph traversal |

### Tier Boundaries and Promotion Rules

- **Session → L1**: After an agent run, `episodic_worker` summarizes the session into an `episodic_summaries` row, unless that session already has one (see [`episodic_worker`](#episodic_worker)). Uses the compaction summary if available; otherwise calls the LLM with the session messages (30-second timeout, max 1,024 tokens).
- **L1 → L2**: After each episodic summary is created, `semantic_worker` extracts KG entities and relations from the summary text and ingests them into the knowledge graph with temporal validity (`valid_from` = now).
- **L1 → L0**: When ≥5 unpromoted episodic entries accumulate for an agent/user pair, `dreaming_worker` synthesizes them into a long-term Markdown document written to `_system/dreaming/YYYYMMDD-consolidated.md` and marks the episodes as promoted.

## How It Works

```mermaid
graph LR
    W[Agent writes<br/>MEMORY.md or memory/*] --> CH[Chunk<br/>Split by paragraphs]
    CH --> EM[Embed<br/>Generate vectors]
    EM --> DB[(PostgreSQL<br/>memory_documents +<br/>memory_chunks)]
    Q[Agent queries memory] --> HS[Hybrid Search<br/>FTS + Vector]
    HS --> DB
    DB --> R[Ranked Results]
```

### Writing Memory (L0)

When an agent writes to `MEMORY.md` or files in `memory/*`, GoClaw:

1. **Intercepts** the file write (routed to DB, not filesystem)
2. **Chunks** the text by paragraph boundaries (max 1,000 chars per chunk)
3. **Embeds** each chunk using the configured embedding provider
4. **Stores** both the text (with tsvector for FTS) and the embedding vector

> Only `.md` files are chunked and embedded. Non-markdown files (e.g., `.json`, `.txt`) are stored in the DB but are **not indexed or searchable** via `memory_search`.

### Searching Memory

When an agent calls `memory_search`, GoClaw runs a hybrid search combining FTS and vector similarity:

| Method | Weight | How It Works |
|--------|:------:|-------------|
| Full-text search (FTS) | 0.3 | PostgreSQL `tsvector` + `plainto_tsquery('simple')` — good for exact terms |
| Vector similarity | 0.7 | `pgvector` cosine distance — good for semantic meaning |

**Weighted merge algorithm**: FTS scores are normalized to 0..1 range (vector scores are already 0..1), then combined as `(FTS × 0.3) + (vector × 0.7)`. When only one channel returns results, its scores are used directly (effective weight normalized to 1.0).

Results are then ranked:

1. Per-user boost: results scoped to the current user get a 1.2× multiplier
2. Deduplication: if both user-scoped and global results match, user copy wins
3. Final sort by weighted score

**Embedding cache**: The `embedding_cache` table is wired into the `IndexDocument` hot path. Repeated re-indexing of unchanged content reuses cached embeddings instead of calling the embedding provider, reducing latency and API cost.

**Scope**: every search covers the current user's documents and the agent's global documents together, then merges and ranks them as above. This applies to both `MEMORY.md` and `memory/*.md` files. `memory_get` is different: it reads the user's copy first and uses the global copy only when the user has none.

### Knowledge Graph Search

`knowledge_graph_search` complements `memory_search` for relationship and entity queries. While `memory_search` retrieves factual text chunks, `knowledge_graph_search` traverses entity relationships — useful for questions like "what projects is Alice working on?" or "which tools does this agent use?"

## Consolidation Workers

The consolidation pipeline runs entirely in the background, event-driven via the internal event bus. Workers are registered once at startup via `consolidation.Register()` and subscribe to domain events.

```mermaid
sequenceDiagram
    participant S as Session
    participant EW as episodic_worker
    participant SW as semantic_worker
    participant DW as dedup_worker
    participant DR as dreaming_worker
    participant L0A as l0_abstract

    S->>EW: session.completed event
    EW->>EW: LLM summarize (or use compaction summary)
    EW->>EW: l0_abstract (extractive, no LLM)
    EW-->>SW: episodic.created event
    EW-->>DR: episodic.created event
    SW->>SW: Extract KG entities + relations
    SW-->>DW: entity.upserted event
    DW->>DW: Merge/flag duplicate entities
    DR->>DR: Count unpromoted (debounce 10min, threshold 5)
    DR->>DR: LLM synthesis → _system/dreaming/YYYYMMDD.md
    DR->>DR: Mark episodes as promoted
```

### `episodic_worker`

**Trigger**: `session.completed` event, published after every agent run
**Action**: Creates an `episodic_summaries` row for the session.

- Checks `source_id` (`sessionKey:compactionCount`) to prevent duplicate summaries. The count is the number of mid-loop compactions in that one run, not in the whole session. Runs without a mid-loop compaction therefore share one `source_id`, and only the first of them creates a summary.
- Uses the compaction summary if present; otherwise reads session messages and calls the LLM with a 30-second timeout.
- Generates an **L0 abstract** — a 1-sentence extractive summary (~200 runes) for fast context injection, with no LLM call.
- Extracts `key_topics` as capitalized proper noun phrases for FTS boosting.
- Sets `expires_at` to 90 days from creation.
- Publishes `episodic.created` for downstream workers.

### `semantic_worker`

**Trigger**: `episodic.created` event
**Action**: Extracts knowledge graph entities and relations from the episodic summary text.

- Calls the `EntityExtractor` (KG extraction, not a raw LLM call).
- Stamps extracted entities with `valid_from = now()` and scopes them to `agent_id` + `user_id`.
- Ingests into the KG store via `IngestExtraction`.
- Publishes `entity.upserted` for the dedup worker.
- Failures are non-fatal — extraction errors are logged as warnings and do not block the pipeline.

### `dedup_worker`

**Trigger**: `entity.upserted` event
**Action**: Detects and merges duplicate KG entities after each extraction batch.

- Calls `kgStore.DedupAfterExtraction` with the newly upserted entity IDs.
- Merges semantically equivalent entities and flags ambiguous ones.
- Terminal worker — no downstream events.
- Failures are non-fatal.

### `dreaming_worker`

**Trigger**: `episodic.created` event
**Action**: Consolidates unpromoted episodic summaries into long-term L0 memory.

- **Debounce**: skips if already ran within the last 10 minutes for the same agent/user pair (`memory_config.dreaming.debounce_ms`).
- **Threshold**: requires ≥5 unpromoted episodic entries before running (`memory_config.dreaming.threshold`).
- Fetches up to 10 unpromoted entries and calls the LLM to synthesize long-term facts (max 4,096 tokens).
- Synthesis prompt extracts: user preferences, project facts, recurring patterns, key decisions.
- Writes output to `_system/dreaming/YYYYMMDD-consolidated.md` in L0 memory and indexes it for search.
- Marks all processed entries as `promoted_at = now()`.

### `l0_abstract`

Not a standalone worker — a utility called by `episodic_worker` to produce a brief L0 abstract from a full summary. Uses an extractive sentence-splitting approach (no LLM call, no latency). The abstract is stored in the `l0_abstract` column of `episodic_summaries` and used by the auto-injector.

**Periodic pruning**: A goroutine runs every 6 hours to delete episodic summaries past their `expires_at` date.

## Passive Channel Memory Extraction

Most memory comes from a session completing. **Passive channel memory extraction** adds a second, opt-in source: it periodically mines the buffered messages from a channel (Telegram, Discord, etc.) for durable facts — without anyone running a session — and feeds approved facts into the same L1 → L2 pipeline.

It is **off by default** and **privacy-first**: in v1 it only looks at **group** conversations, candidates are **queued for review** rather than auto-written, and **raw message bodies are never stored** — only redacted summaries, topics/entities, confidence, and counts.

### How it works

A background worker periodically reads the existing tenant-scoped `channel_pending_messages` group buffers, redacts sensitive content, and asks the **background LLM provider** for durable fact candidates. Candidates land in a review queue (`channel_memory_extraction_runs` / `_items`). Extraction can run by:

- **manual trigger** — runs even when `enabled` is `false`;
- **message cap** — the group buffer reaches `message_cap`;
- **interval** — the configured `interval_minutes` has elapsed.

When an item is **approved**, GoClaw writes an `episodic_summaries` row with `source_type='channel'` and a deterministic `source_id`. From there the existing [consolidation workers](#consolidation-workers) (`semantic_worker`, `dreaming_worker`, …) promote it to the knowledge graph and long-term memory like any other episodic entry. **Reject/delete** prevents a later write; delete also removes the linked episodic row (KG nodes already promoted are not synchronously deleted in v1).

### Configuration

Enable it per channel instance under `config.passive_memory` (see [Channel Instances](/channel-instances#passive-channel-memory-passive_memory)):

| Field | Default | Clamp / Notes |
|---|---|---|
| `enabled` | `false` | Disabled by default. |
| `review_mode` | `true` | Candidates are queued for review, not auto-written. |
| `interval_minutes` | `360` | Clamped to 15–10080. |
| `message_cap` | `100` | Clamped to 10–1000. |
| `retention_hours` | `168` | Clamped to 1–720. |
| `allowed_types` | people, projects, decisions, todos, preferences, events | Invalid entries dropped; empty list → full default set. |
| `exclude_users` | — | ≤50 entries, ≤255 chars each. |
| `exclude_patterns` | — | ≤20 valid regexes, ≤255 chars each. |
| `min_messages` | `5` | Clamped to 2–100. |
| `group_only` | `true` | **Forced `true` in v1** (always coerced). |

> Extraction tables store metadata, summaries, topics/entities, confidence, status, and redaction counts — **not** raw message bodies.

## Auto-Injector

The **auto-injector** automatically surfaces relevant memories into the agent's system prompt at the start of each turn, before the LLM call.

- **Interface**: `AutoInjector.Inject(ctx, InjectParams)` — called once per turn in the context build stage.
- **How it works**: Checks the user's message against the memory index. Returns a formatted section for the system prompt (empty string if nothing is relevant). At most 5 L0 abstracts are injected; there is no token limit.
- **Fixed values** (the same for every agent, with no setting to change them or turn them off):

| Behavior | Value |
|----------|-------|
| Auto-injection and consolidation | Always on |
| Minimum relevance score (0–1) for a memory to be injected | `0.3` |
| Maximum memories injected per turn | `5` |
| Lifetime of episodic summaries | 90 days |

The one part of the pipeline you can tune per agent is the dreaming worker, under `memory_config.dreaming`:

```json
{
  "memory_config": {
    "dreaming": {
      "enabled": true,
      "threshold": 5,
      "debounce_ms": 600000
    }
  }
}
```

The injector returns an `InjectResult` with observability fields: `MatchCount`, `Injected`, and `TopScore`.

## Trivial Filter

The **trivial filter** prevents low-value messages from triggering memory injection, reducing unnecessary database lookups.

`isTrivialMessage(msg)` returns `true` when the message contains fewer than 3 meaningful words after removing stopwords (greetings like "hi", "ok", "thanks", acknowledgments, single-word responses). Trivial messages skip the auto-injector entirely.

## Memory vs Sessions

| Aspect | Memory | Sessions |
|--------|--------|----------|
| Lifespan | Permanent (until deleted) | Per-conversation |
| Content | Facts, preferences, knowledge | Message history |
| Search | Hybrid (FTS + vector) | Sequential access |
| Scope | Per-user per-agent | Per-session key |

Memory is for things worth remembering forever. Sessions are for conversation flow.

## Auto Memory Flush

During [auto-compaction](../core-concepts/sessions-and-history.md), GoClaw extracts important facts from the conversation and saves them to memory before summarizing the history.

- **Trigger**: after a run, when estimated history tokens exceed 85% of the context window; or during a run, when history no longer fits its budget (see [Mid-Loop Compaction](../core-concepts/sessions-and-history.md#mid-loop-compaction)). The number of messages does not matter
- **Process**: Synchronous flush, max 5 iterations, 90-second timeout
- **What's saved**: Key facts, user preferences, decisions, action items
- **Order**: Memory flush runs **before** history compaction — facts are persisted first, then history is summarized and truncated

Memory flush only triggers as part of auto-compaction — not independently. The flush runs synchronously inside the compaction lock and appends extracted facts to `memory/YYYY-MM-DD.md`. This means agents gradually build up knowledge about each user without explicit "remember this" commands.

### Extractive Memory Fallback

If the LLM-based flush fails (timeout, provider error, bad output), GoClaw falls back to **extractive memory**: a keyword-based pass over the conversation that extracts key facts without an LLM call. This ensures memories are saved even when the LLM is unavailable, at the cost of lower quality extraction.

## Memory File Variants

GoClaw recognizes four memory file types:

| File | Role | Notes |
|---|---|---|
| `MEMORY.md` | Curated memory (Markdown) | Primary file; not included in the system prompt — the agent reads it with `memory_search` or `memory_get` |
| `memory.md` | Fallback for `MEMORY.md` | Checked if `MEMORY.md` is absent |
| `MEMORY.json` | Machine-readable index | Deprecated — no longer recommended |
| Inline (`memory/*.md`) | Date-stamped files from auto-flush | Indexed and searchable; e.g. `memory/2026-03-23.md` |

All `.md` variants are chunked, embedded, and searchable via `memory_search`. `MEMORY.json` is stored but not indexed.

## Requirements

Memory requires:

- **PostgreSQL 15+** with the `pgvector` extension
- An **embedding provider** configured (OpenAI or an OpenAI-compatible provider that serves embeddings). Native Anthropic, Vertex, ChatGPT OAuth, Claude CLI, and ACP providers cannot be used for embeddings
- `memory_config.enabled` not set to `false` on the agent (memory is enabled by default)

To turn memory off for an agent, set its `memory_config`:

```json
{
  "memory_config": { "enabled": false }
}
```

This removes the memory instructions from the agent's system prompt. To take the memory tools away as well, add `memory_search` and `memory_get` to the `deny` list in the agent's `tools_config`.

## Team Memory Sharing

When agents work as a [team](/teams-what-are-teams), team members can **read the leader's memory** while they work on a task dispatched by the team:

- **`memory_search`**: Always searches both the member's own memory and the leader's memory, and merges the results.
- **`memory_get`**: Reads from the member's own memory first. If the file isn't found, falls back to the leader's memory.
- **Writes are blocked**: During a dispatched task, members cannot save or modify memory files — only the team leader can write memory. Members attempting to write receive: *"memory is read-only for team members"*.

When a member chats with a user directly, outside a team task, none of this applies: it reads and writes its own memory as usual.

This allows knowledge sharing within a team without duplication. The leader accumulates shared knowledge, and all members benefit from it automatically.

## Common Issues

| Problem | Solution |
|---------|----------|
| Memory search returns nothing | Check that pgvector extension is installed; verify embedding provider is configured |
| Agent forgets things | Ensure `memory_config.enabled` is not `false`; check if auto-compaction is running |
| Irrelevant memories surfacing | Memory accumulates over time; consider clearing old memories via the API |
| Episodic summaries not created | Verify consolidation workers are registered at startup; check event bus is running |
| Dreaming worker never promotes | Check that ≥5 unpromoted episodic summaries exist for the agent/user pair (usually one per session), and that `memory_config.dreaming.enabled` is not `false`; review debounce logs |
| Passive channel memory not extracting | `passive_memory.enabled` is off, the conversation is not a group (group-only in v1), or the buffer has fewer than `min_messages`. Approved items also require review unless `review_mode` is disabled. |

## What's Next

- [Multi-Tenancy](/multi-tenancy) — Per-user memory isolation
- [Sessions and History](../core-concepts/sessions-and-history.md) — How conversation history works
- [Context Pruning](/context-pruning) — How pruning integrates with the consolidation pipeline
- [Agents Explained](/agents-explained) — Agent types and context files

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
