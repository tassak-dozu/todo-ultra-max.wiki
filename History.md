# 📜 History & Changelog

The official record of todo-ultra-max, from humble board to aura-forged Rust monolith.

## Timeline

| Era | Version | What happened |
|---|---|---|
| The v1 era | 1.x | A simpler shared todo list: cards had a `done` flag and that was the entire Kanban. No columns, no priorities, no gambling. (Reconstructed from schema migrations — see below.) |
| The Rust rewrite | **2.0.0** | Rewritten in Blazingly Fast Rust (`axum` + `tokio` + bundled SQLite). Gained Kanban columns, priorities, manual ordering, completed timestamps, prediction gambling, live MCP, Adaptive Aura Captcha, Admin Mode, and a WebSocket presence layer. |
| Today | 2.0.0 | Live on GitHub Pages (client) behind a Cloudflare Tunnel (API + MCP), one Docker Compose file, zero exposed ports. |

> **Version identity:** `Cargo.toml` declares package `todo-server` v**2.0.0**; the MCP server identifies itself as `todo-kanban-rust-mcp` v**2.0.0** speaking protocol version **`2025-03-26`**. All three agree, which is rarer than it sounds.

## The v1 era *(reconstructed from the code)*

The oldest artifact in the codebase is the migration logic in `db.rs`. On boot, the server inspects the existing `todos` table and adds anything missing. That list of "missing" columns is effectively a fossil record:

| Migration | What it does | What it implies about v1 |
|---|---|---|
| `ALTER TABLE todos ADD COLUMN status TEXT NOT NULL DEFAULT 'todo'` + backfill `UPDATE … SET status = CASE WHEN done = 1 THEN 'done' ELSE 'todo' END` | Adds Kanban status, derived from the old `done` flag | v1 had **no columns** — only a done/not-done list |
| `ADD COLUMN priority TEXT NOT NULL DEFAULT 'medium'` | Adds priorities | v1 cards had no urgency; everything was implicitly medium |
| `ADD COLUMN position INTEGER NOT NULL DEFAULT 0` | Adds manual ordering | v1 lists were ordered by creation time only |
| `ADD COLUMN completed_at INTEGER` | Adds completion timestamps | v1 didn't record *when* things got done, only *that* they did |

Note the backfill: boards upgraded from v1 keep working — every old checked-off card is quietly promoted into the **Done** column. The server also tolerates rows with invalid stored `status` (falling back off the `done` flag) and invalid `priority` (falling back to `medium`). It has clearly been written by versions of itself it doesn't fully trust.

## The Rust rewrite (v2.0.0)

The big bang. What came with the rewrite:

- **Kanban** — `todo` / `in_progress` / `done` columns, manual drag ordering (`position`), explicit completion timestamps.
- **Prediction gambling** 🎰 — new `wallets` and `bets` tables; everyone starts with 1,000 credits, bets settle when a card moves to *Done*, and the richest degens get a leaderboard 👑.
- **Live MCP** — the board became an MCP server (Streamable HTTP), so AI agents can list, add, move, toggle, delete, clear, bet, and check the leaderboard through eight tools.
- **Adaptive Aura Captcha** — Cloudflare Turnstile gating on mutating endpoints, with one-time pass tokens, 5-minute TTLs, and 5 credits per pass.
- **Admin Mode** — SHA-256-hashed admin key, session tokens in `admin_sessions`, constant-time comparisons, and the exclusive ability to bulk-nuke done cards (no captcha required; you are the aura).
- **Real-time everything** — native WebSockets with sync, presence, typing indicators, remote drag state, and ping/pong RTT, all fanned out over a single broadcast channel.

## The database's memory

WAL mode, `busy_timeout = 5000`, and the migration pass mean the server can adopt a pre-existing database from any prior life — including lives it doesn't remember. If your `/data/todos.db` is ancient, the server will politely build the missing columns around it and carry on.

## This wiki's own history

| Commit | Message |
|---|---|
| `d479626` | Initial Home page |

That was the whole of this wiki for a while. Then you read this page, which is already the second commit's worth of content.

## See also

- [Front Page](Home.md)
- [Overview](Overview.md) — what the project is, now that it exists
- [Architecture](Architecture.md) — how v2.0.0 actually works