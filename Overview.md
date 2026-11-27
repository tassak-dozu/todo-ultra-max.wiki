# 📖 Overview

**todo-ultra-max** is a single shared Kanban & todo board that lives on one server and is visible to everyone at once. It was rewritten in Blazingly Fast Rust (`axum` + `tokio` + bundled SQLite) — *zero GC pauses, maximum aura* 🔥🦀✨.

## What it actually is

One shared board. That's the whole product, technically. But the board has opinions about how you get to use it:

- **Real-time.** Every client sees every change the instant it happens, over a native WebSocket — sync, presence (who's online), typing indicators, remote drag state, and ping/pong RTT.
- **Kanban, not just a list.** Three columns: `todo`, `in_progress`, `done`. Cards carry a priority (`low` / `medium` / `high`) and an explicit position for manual ordering.
- **Prediction gambling.** 🎰 You can wager on whether open cards get finished. Moving a card to *Done* settles the bets. There is a wallet (everyone starts with 1,000 credits), win/loss tracking, and a global leaderboard of the richest degens 👑.
- **Live MCP.** The whole board is also an MCP server over Streamable HTTP: eight tools (`list_todos`, `add_todo`, `move_todo`, `toggle_todo`, `delete_todo`, `clear_completed`, `place_bet`, `get_leaderboard`). Your AI assistant can do your todos for you.
- **Adaptive Aura Captcha. 🛡️** Mutating endpoints are gated behind Cloudflare Turnstile, with one-time pass tokens and a credit system — but Admins and API-key holders bypass it like they own the place (they do).

## Feature matrix

| Feature | Where it lives | Notes |
|---|---|---|
| Shared Kanban board | SQLite `todos` table, max **500** cards by default | Ordered by `position`, then newest first |
| Real-time sync | `GET /ws` WebSocket endpoint | broadcast fan-out to all connected peers |
| Prediction betting | `POST /api/bets`, `bets` + `wallets` tables | Settled when a card moves to *Done* |
| Leaderboard | `GET /api/leaderboard` | Top 10 richest degens, plus active markets |
| MCP integration | `POST /mcp` | Protocol version `2025-03-26`, server `todo-kanban-rust-mcp` v2.0.0 |
| Aura Captcha | Cloudflare Turnstile + one-time passes | 5-minute passes, 5 credits each |
| API keys & Admin Mode | SHA-256-hashed keys, constant-time compare | Modes: `none`, `writes`, `all` |
| Rate limiting | Per-IP token buckets | Default **90 writes/min**; admin logins get their own stricter bucket |
| Deployment | Docker + Cloudflare Tunnel | Zero exposed ports; data in a `todo-data` volume at `/data/todos.db` |

## The three faces of the board

1. **The web client** — served statically from GitHub Pages, talks to the API over HTTPS and to peers over WebSockets.
2. **The REST API** — `GET /api/todos`, `POST /api/todos`, `DELETE /api/todos/:id`, bulk clear, bets, leaderboard, health check. The full endpoint table will live in the [API Reference](#) *(coming soon)*.
3. **The MCP server** — same board, different mouth. Clients speak JSON-RPC over `POST /mcp`; mutations fan out to WebSocket peers exactly like web UI changes do.

## Where it runs (live)

| Surface | URL |
|---|---|
| Web client | <https://tassak-dozu.github.io/todo-ultra-max/> |
| REST API (health) | <https://todo-ultra-max.mantikafasi.dev/api/health> |
| MCP endpoint | <https://todo-ultra-max.mantikafasi.dev/mcp> |
| Source code | <https://github.com/tassak-dozu/todo-ultra-max> |

## Glossary (project jargon)

| Term | Meaning |
|---|---|
| **Aura** | The intangible quality of a well-optimized Rust backend. Also: the prefix on the captcha system and Admin Mode. |
| **Degen** | A bettor. Plural: the entire user base, per the leaderboard's official title. |
| **Market** | An open card with active prediction pools; exposed via `markets` in API responses. |
| **Settle** | What happens to bets when their card moves to *Done*. Payouts are computed, wallets updated, bets closed. No refunds. |
| **Bulk nuke** | Clearing the Done column. Requires Admin Aura Mode (or an API key), plus captcha if you're neither. |

## See also

- [Front Page](Home.md)
- [Architecture](Architecture.md) — how all of this fits in one process
- [History & Changelog](History.md) — where the v1 board went