# ⚡ TODO ULTRA MAX — The Official Wiki

> *"One shared board. Powered by AI™. Rewritten in Blazingly Fast Rust (`axum` + `tokio` + bundled SQLite). Zero GC pauses. Maximum aura."* 🔥🦀✨

Welcome, traveler, to the official wiki of **todo-ultra-max** — a shared Kanban & todo board that also happens to be a gambling den, an MCP server, and a captcha fortress, all wrapped in a single Rust process.

## 🏆 Official Badges

| Badge | Where it points |
|---|---|
| [🚀 LIVE APP](https://tassak-dozu.github.io/todo-ultra-max/) | GitHub Pages frontend |
| [✨ POWERED BY AI™](https://tassak-dozu.github.io/todo-ultra-max/) | Also the frontend, because it's that kind of power |
| [🦀 BACKEND: BLAZINGLY FAST RUST](https://github.com/tassak-dozu/todo-ultra-max/blob/master/server/src/main.rs) | The actual source of the speed (and the aura) |
| [⚡ API: CLOUDFLARE TUNNEL](https://todo-ultra-max.mantikafasi.dev/api/health) | Health endpoint for the live deployment |
| [🤖 MCP: STREAMABLE HTTP](https://todo-ultra-max.mantikafasi.dev/mcp) | The live MCP endpoint, protocol `2025-03-26` |
| [🐳 DOCKER: ZERO EXPOSED PORTS](https://github.com/tassak-dozu/todo-ultra-max/blob/master/docker-compose.yml) | The whole deployment story in one file |

## 🧭 Wiki Map

### ✅ Core pages

| Page | What's inside |
|---|---|
| [Front Page](Home.md) | You are here. Badges, links, and navigation. |
| [Overview](Overview.md) | What todo-ultra-max is, its features, and the jargon it uses. |
| [Architecture](Architecture.md) | Modules, `AppState`, request lifecycle, SQLite, real-time fan-out, security layers, deployment topology. |
| [History & Changelog](History.md) | The v1 era, the Rust rewrite, and what the schema migrations whisper about the past. |

### 📡 API *(19 pages)*

| Page | What's inside |
|---|---|
| [API Reference](api/index.md) | The table of contents for every endpoint, plus the shared machinery: API-key auth, Admin Aura, rate limiting, and the Adaptive Aura Captcha. Live base URL included. |
| [Health](api/health.md) | `GET /api/health` — liveness + config probe (no auth). |
| [Auth Verify](api/auth-verify.md) | `GET /api/auth/verify` — is this API key valid? |
| [Admin Status](api/admin-status.md) | `GET /api/admin/status` — am I an admin right now? |
| [Admin Login](api/admin-login.md) | `POST /api/admin/login` — exchange the password for an Admin Aura token. |
| [Admin Logout](api/admin-logout.md) | `POST /api/admin/logout` — drop the Admin Aura token. |
| [Admin Nuke](api/admin-nuke.md) | `POST /api/admin/nuke` — bulk-wipe done cards, bets, or everything 👑 |
| [Captcha Verify](api/captcha-verify.md) | `POST /api/captcha/verify` — trade a Turnstile token for a one-time pass. |
| [List Todos](api/todos-list.md) | `GET /api/todos` — the whole board + markets + leaderboard + presence. |
| [Create Todo](api/todos-create.md) | `POST /api/todos` — add a card (captcha-gated for anonymous clients). |
| [Clear Completed](api/todos-clear-completed.md) | `DELETE /api/todos?completed=true` — bulk-clear finished cards. |
| [Patch Todo](api/todos-patch.md) | `PATCH /api/todos/{id}` — edit text/status/priority/done/position (may settle bets). |
| [Delete Todo](api/todos-delete.md) | `DELETE /api/todos/{id}` — delete one card (may void open bets on it). |
| [Get Wallet](api/wallet-get.md) | `GET /api/wallet` — a player's wallet + their bets + leaderboard. |
| [Wallet Bailout](api/wallet-bailout.md) | `POST /api/wallet/bailout` — beg for a +500 🪙 bailout (once per low balance). |
| [Leaderboard](api/leaderboard.md) | `GET /api/leaderboard` — top-10 richest degens + active markets. |
| [Place Bet](api/bets-place.md) | `POST /api/bets` — place a prediction wager on an open card 🎰 |
| [Bet Settlement](api/bets-settle.md) | How bets actually resolve: as a side effect of moving or deleting a card. There is no settle endpoint, and it should not be missed. |
| [WebSocket Protocol](api/ws-protocol.md) | `GET /ws` — the real-time stream: sync, presence, typing, remote drag, ping/pong RTT. One page per message type. |
| [Activity Feed](api/activity-feed.md) | The append-only event log: no endpoint of its own, it rides inside `GET /api/todos` and over the WebSocket. |

### 🦀 Backend *(7 pages)*

| Page | What's inside |
|---|---|
| [Rust Backend](backend/rust-backend.md) | The beating heart: one process, one database, zero GC pauses. Modules, `AppState`, and how a request flows through the router. |
| [Dependency Reference](backend/dependencies.md) | Every crate in `server/Cargo.toml`: version, enabled features, and why it exists at all. |
| [Release Profile](backend/release-profile.md) | The `[profile.release]` block line by line — opt-level 3, thin LTO, codegen-units 1, strip: true. Every line is load-bearing. |
| [Database Schema](backend/database-schema.md) | All four tables (`todos`, `wallets`, `bets`, `admin_sessions`) in a single SQLite file, column by column with defaults. |
| [Schema Migrations](backend/schema-migrations.md) | No migration framework: startup `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` upgrades old databases in place. |
| [SQLite Pragmas](backend/sqlite-pragmas.md) | `journal_mode = WAL` and `busy_timeout = 5000` — the entire tuning surface of the data layer, which is exactly why they deserve their own page. |
| [Limits](backend/limits.md) | The two server-side constants that define how much board a single human is allowed to own. |

### 🤖 MCP *(9 pages)*

| Page | What's inside |
|---|---|
| [MCP Overview](mcp/index.md) | The board's robot mouth: Streamable HTTP, JSON-RPC 2.0, protocol `2025-03-26`, server `todo-kanban-rust-mcp` v2.0.0 — plus the read/write auth rules. |
| [list_todos](mcp/list_todos.md) | The whole board + active prediction pools. |
| [add_todo](mcp/add_todo.md) | Spawn a new card. |
| [move_todo](mcp/move_todo.md) | Move/edit a card — column, priority, text, done; may settle bets. |
| [toggle_todo](mcp/toggle_todo.md) | Flip a card done/undone — may settle bets. |
| [delete_todo](mcp/delete_todo.md) | Delete one card — settles open bets on it (👻 `never` takes the pot). |
| [clear_completed](mcp/clear_completed.md) | Bulk-clear the Done column. |
| [place_bet](mcp/place_bet.md) | Wager Aura Coins on how fast a card gets done 🎰 |
| [get_leaderboard](mcp/get_leaderboard.md) | Top-10 richest degens + open betting markets 👑 |

### 🚧 Planned sections *(coming soon)*

- **Prediction Gambling** — buckets, wallets, and the leaderboard as a full section (the betting endpoints are already covered under [API](api/index.md))
- **Security** — Adaptive Aura Captcha deep-dive, API keys, Admin Mode internals, rate limiting
- **Deployment** — Docker Compose, Cloudflare Tunnel, environment variables reference
- **Frontend & Absurdities** — the web client, the seven peer colors, error message catalog

## 🧠 Did you know?

- The board holds at most **500** cards by default (`MAX_TODOS`), and the whole thing runs on a single bundled SQLite file in WAL mode.
- Moving a card to **Done** doesn't just check it off — it **settles prediction bets**. There is no undo. There is only the leaderboard.
- The server identifies itself over MCP as `todo-kanban-rust-mcp` and, over REST, reports its engine as literally `rust-axum-blazingly-fast`.

---
*This wiki is maintained with zero GC pauses.*
