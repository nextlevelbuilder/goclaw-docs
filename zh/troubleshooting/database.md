> 翻译自 [English version](/troubleshoot-database)

# 数据库问题

> PostgreSQL 迁移、pgvector、连接池和慢查询的故障排除。

## 概览

GoClaw 需要 PostgreSQL 15+，并安装 `pgvector` 和 `pgcrypto` 扩展。数据库连接仅通过 `GOCLAW_POSTGRES_DSN` 配置（从不存储在 `config.json` 中）。迁移由 `golang-migrate` 管理，通过 `./goclaw migrate up` 运行。当前 schema 版本：**80**。

## 连接失败

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `GOCLAW_POSTGRES_DSN environment variable is not set` | DSN 未导出 | `export GOCLAW_POSTGRES_DSN=postgres://user:pass@host:5432/goclaw` |
| `open postgres: ...` | DSN 格式无效 | 验证 DSN；用 `psql "$GOCLAW_POSTGRES_DSN"` 手动测试 |
| `ping postgres: dial error` | Postgres 未运行或主机/端口错误 | 启动 Postgres；检查主机、端口、防火墙 |
| `ping postgres: password authentication failed` | 凭证错误 | 验证 DSN 中的用户名和密码 |
| `ping postgres: database "goclaw" does not exist` | 数据库未创建 | `createdb goclaw` 或 `psql -c "CREATE DATABASE goclaw;"` |

GoClaw 使用固定连接池：**最大 25 个打开连接**，**最大 10 个空闲连接**。如果运行多个 GoClaw 实例，请调整 `postgresql.conf` 中的 `max_connections`。

**连接池耗尽症状：** 如果所有 25 个连接都在使用中，新请求会排队直到连接释放。症状包括突然的查询延迟峰值、超时错误和类似 `pq: sorry, too many clients already` 的日志行。诊断方法：

```sql
-- 检查到 goclaw 数据库的活跃连接
SELECT count(*) FROM pg_stat_activity WHERE datname = 'goclaw';
```

如果运行多个 GoClaw 实例，确保 `postgresql.conf` 中的 `max_connections` 至少为 `25 × 实例数 + 5`。

## 迁移失败

手动运行迁移：

```bash
./goclaw migrate up
```

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `create migrator: ...` | 迁移目录未找到 | 将 `migrations/` 文件夹放在 `goclaw` 可执行文件旁边，或设置 `GOCLAW_MIGRATIONS_DIR` 或 `--migrations-dir` |
| `migrate up: ...` | 迁移中的 SQL 错误 | 检查 Postgres 日志；修复底层 SQL 问题 |
| 版本输出中 `dirty: true` | 之前的迁移中途失败 | 手动修复失败的迁移，然后运行 `./goclaw migrate force <version>` |
| `no change` | 所有迁移已应用 | 正常——无需操作 |
| 数据钩子失败（警告）| 迁移后数据钩子错误 | 非致命警告；检查日志详情并在需要时重新运行 |

**从脏状态恢复：**

```bash
# 检查当前版本和脏标志
./goclaw migrate version

# 强制将版本设置为上一个已知正确的迁移（不应用 SQL）
./goclaw migrate force <version_number>

# 然后重新应用迁移
./goclaw migrate up
```

## pgvector 和 pgcrypto 扩展

GoClaw 需要**两个**扩展 `pgvector` 和 `pgcrypto`。第一个迁移（`000001_init_schema.up.sql`）创建这两个扩展：

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "vector";
```

`pgcrypto` 用于 UUID 生成（`gen_random_uuid()`）。在大多数平台上，它与 PostgreSQL 的 `postgresql-contrib` 包捆绑。

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `extension "pgcrypto" does not exist` | `postgresql-contrib` 未安装 | `apt install postgresql-contrib`（Debian）或 `brew install postgresql` 已包含 |
| 迁移在 `CREATE EXTENSION IF NOT EXISTS "pgcrypto"` 处失败 | 权限不足 | 以超级用户连接或授予 `CREATE EXTENSION` 权限 |

## pgvector 扩展

GoClaw 使用 `pgvector` 进行语义记忆搜索（`memory_chunks`、`skills` 上的 1536 维 HNSW 索引）。

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `extension "vector" does not exist` | pgvector 未安装 | 安装 pgvector：`apt install postgresql-15-pgvector`（Debian）或从源码构建 |
| 迁移在 `CREATE EXTENSION IF NOT EXISTS "vector"` 处失败 | 权限不足 | 以超级用户连接或授予 `CREATE EXTENSION` 权限 |
| 向量搜索无结果 | Embedding 未生成 | 检查是否有 OpenAI 兼容 provider 在其设置中启用了 **Embedding**，以及 embedding 回填是否已运行 |
| HNSW 索引构建缓慢 | `memory_chunks` 表较大 | 首次索引创建的正常现象；迁移期间运行一次 |

**在常见平台上安装 pgvector：**

```bash
# Debian/Ubuntu
apt install postgresql-15-pgvector

# macOS with Homebrew
brew install pgvector

# Docker（使用 pgvector 镜像）
docker pull pgvector/pgvector:pg15
```

## 慢查询

GoClaw schema 创建的关键索引：

- Sessions：`idx_sessions_updated`（updated_at DESC）、`idx_sessions_agent`、`idx_sessions_user`
- Memory：`idx_mem_vec`（HNSW 向量余弦）、`idx_mem_tsv`（GIN 全文）、`idx_mem_agent_user`
- Traces：`idx_traces_agent_time`、`idx_traces_status`（仅错误）
- Skills：`idx_skills_embedding`（HNSW）、`idx_skills_visibility`

如果尽管有索引查询仍然缓慢：

```sql
-- 检查缺失的 ANALYZE（过时的统计信息）
ANALYZE memory_chunks;
ANALYZE sessions;

-- 识别慢查询
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

对于向量搜索，确保 `work_mem` 足够大以支持 HNSW 探测：

```sql
-- 会话级别（或添加到 postgresql.conf）
SET work_mem = '256MB';
```

## Embedding 回填

GoClaw 在启动时自动回填 embedding。当有 OpenAI 兼容 provider 在其设置中启用了 embedding 时，GoClaw 启动后台 goroutine，对 `embedding IS NULL` 的行调用 `BackfillEmbeddings`（memory chunks）和 `BackfillSkillEmbeddings`（skills）。每次启动运行一次。Anthropic、ACP、Claude CLI、ChatGPT OAuth 和 Vertex provider 无法提供 embedding。

关注以下启动日志行：

```
INFO memory embeddings enabled provider=openai model=text-embedding-3-small
INFO memory embeddings backfill complete chunks_updated=42
INFO skill embeddings backfill complete skills_updated=5
```

如果日志显示 `memory embeddings disabled (no API key), chunks stored without vectors`，请先在某个 provider 上启用 embedding。

如果在配置 embedding provider 之前插入了记忆文档或技能，其 `embedding` 列将为 NULL，向量搜索将跳过它们。

检查未 embedding 的行：

```sql
SELECT COUNT(*) FROM memory_chunks WHERE embedding IS NULL;
SELECT COUNT(*) FROM skills WHERE embedding IS NULL AND status = 'active';
```

如果回填失败（检查日志中的 `memory embeddings backfill failed`），修复 provider 后重启 GoClaw——回填将自动再次运行。

## 备份和恢复

GoClaw 使用标准 PostgreSQL——任何标准备份方法都适用。

```bash
# 备份
pg_dump "$GOCLAW_POSTGRES_DSN" -Fc -f goclaw_backup.dump

# 恢复
pg_restore -d "$GOCLAW_POSTGRES_DSN" --clean goclaw_backup.dump

# 恢复后，重新运行迁移以确保 schema 是最新的
./goclaw migrate up
```

恢复后，验证 pgvector 扩展是否存在：

```sql
SELECT * FROM pg_extension WHERE extname = 'vector';
```

## v3 迁移故障（037–044）

> Schema 现已扩展至 **080**。下面的恢复步骤涵盖 v3 批次（037–044），它们是从较旧的 v3 安装升级时最容易失败的迁移；后续迁移（045–080）均为增量式，很少需要手动干预。完整列表参见 [Database Schema → Migration History](/database-schema)。

Migration 037–044 是 v3 批次迁移。如有失败：

| Migration | 常见错误 | 解决方案 |
|-----------|---------|---------|
| `000037` | `relation "episodic_summaries" already exists` | `ADD COLUMN IF NOT EXISTS` 语句可安全重复执行，但普通的 `CREATE TABLE` 和 `CREATE INDEX` 语句不行。请从备份恢复，或手动删除残留对象，然后按照下方的通用恢复步骤操作 |
| `000038` | `relation "vault_documents" already exists` | 表在部分运行中已存在；从备份恢复或手动删除后重新运行 |
| `000040` | `function immutable_array_to_string already exists` | 安全——`CREATE OR REPLACE FUNCTION` 是幂等的 |
| `000043` | `trigger "trg_vault_docs_team_null_scope" for relation "vault_documents" already exists` | 该触发器是之前运行残留的；将其删除，然后按照下方的通用恢复步骤操作。不要强制设置版本 43，否则会跳过该迁移的列和索引 |
| `000044` | Seed INSERT 失败 | 通常是缺少 `agent_context_files` 表；确保 migration 001 已正确运行 |

**通用恢复：**

```bash
# 检查 dirty 状态
./goclaw migrate version

# 强制回退到最后已知的正常版本，然后重新运行
./goclaw migrate force <失败前的版本>
./goclaw migrate up
```

如不确定，在 v3 升级前从备份恢复再重试。

## SQLite（桌面版）注意事项

SQLite 构建不支持 `pgvector` 操作，存在以下限制：

- `episodic_summaries`：`embedding` 向量列存在但不创建 HNSW 索引；向量搜索被禁用。通过 `search_vector` 的关键词 FTS 正常工作。
- `vault_documents`：基于向量相似度的自动链接被禁用；LLM 摘要生成仍然运行。
- `kg_entities`：不创建 HNSW 索引；仅支持关键词 FTS。

日志中出现 `vault enrich: vector ops disabled (SQLite)` 警告是正常的，不是错误。

要检查 gateway 是否使用 SQLite，请查找以 `storage backend: sqlite` 开头的启动日志行：

```
INFO storage backend: sqlite path=...
```

## Migration #057 — Heartbeat FK 锁说明

Migration `000057_heartbeat_provider_fk_set_null` 删除 `agent_heartbeats.provider_id` 上现有的 `RESTRICT` 外键，并以 `ON DELETE SET NULL` 重新添加。`ALTER TABLE` 在执行期间会在 `agent_heartbeats` 上持有短暂的 `ACCESS EXCLUSIVE` 锁。在典型大小的表上，锁持有时间不足一秒，但 heartbeat worker 在此期间可能短暂暂停。如果 `agent_heartbeats` 表非常大，请合理规划升级时间窗口，并监控锁等待超时。

## 下一步

- [常见问题](/troubleshoot-common)
- [Provider 问题](/troubleshoot-providers)
- [Channel 问题](/troubleshoot-channels)

<!-- goclaw-source: fabe86b3 | 更新: 2026-06-29 -->
