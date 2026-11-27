# Schema Migrations

There is no migration framework, and there is a reason: the schema is small, the deployment is one container, and the server is `CREATE TABLE IF NOT EXISTS` idempotent. Instead, **every startup runs a handful of `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` statements** against whatever database file it finds — old databases get upgraded in place, new ones are created from scratch.

All migrations run inside a single transaction (`db.transaction()`), so a half-applied upgrade is impossible: either all columns appear or none do and the whole startup fails loudly.

## The migration list (in order)

| # | Statement | Adds |
|---|---|---|
| 1 | `ALTER TABLE todos ADD COLUMN status TEXT NOT NULL DEFAULT 'todo'` | Kanban status, with a default so legacy rows land in the first column. |
| 2 | `ALTER TABLE todos ADD COLUMN priority TEXT NOT NULL DEFAULT 'medium'` | Priority, defaulting to medium. |
| 3 | `ALTER TABLE todos ADD COLUMN position INTEGER NOT NULL DEFAULT 0` | In-column ordering for drag-and-drop. |
| 4 | `ALTER TABLE todos ADD COLUMN completed_at INTEGER` | Nullable completion timestamp — the settlement anchor for prediction markets. |

## Why `ADD COLUMN IF NOT EXISTS`

SQLite's `ADD COLUMN ... IF NOT EXISTS` (supported since 3.35) makes each statement a no-op if the column already exists, so startup is safe to run against databases from any previous version of the server — including ones created by hand or copied in from another box.

## What happens to old rows

- Rows predating `status` get `'todo'` from the default; on read they're re-derived anyway if the stored value isn't one of the three valid statuses (see [Database Schema](database-schema.md) → read-time normalization).
- Rows predating `position` all start at `0`, so within a column the fallback `created_at DESC` ordering breaks any ties.

## The upgrade path, v1 → v2.0.0

v1 shipped only `todos(id, text, done, created_at)`. On first startup of v2, an old database therefore gains `status`, `priority`, `position`, and `completed_at` in one transaction, while the three other tables (`wallets`, `bets`, `admin_sessions`) are created fresh by their `CREATE TABLE IF NOT EXISTS` statements. The legacy `done` column is kept around for backwards compatibility even though `status == 'done'` is the canonical representation.
