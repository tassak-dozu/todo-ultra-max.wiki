# 🤖 MCP — The Board's Robot Mouth

> *"Same board, different mouth. Eight tools over Streamable HTTP, spoken in JSON-RPC 2.0, with the aura of a well-behaved Rust process."* 🔥🦀🤖

**todo-ultra-max** is not just a web app: the whole board is also an **MCP (Model Context Protocol) server**, served from the same `axum` router at `POST /mcp`. Any MCP client — Claude Desktop, Cursor, your own agent framework — can list cards, spawn them, drag them between columns, nuke the Done column, and gamble on completion speed. Every mutation fans out to WebSocket peers exactly like a change made in the browser: the whole room watches the robot work.

**Live endpoint:** `https://todo-ultra-max.mantikafasi.dev/mcp`
*(protocol `2025-03-26`, server `todo-kanban-rust-mcp` v2.0.0)*

---

## 🧭 Page map

One page per tool, because of course there is:

| # | Tool | What it does | Level | Page |
|---|---|---|---|---|
| 1 | `list_todos` | The whole board + active prediction pools | read | [List Todos](list_todos.md) |
| 2 | `add_todo` | Spawn a new card | write | [Add Todo](add_todo.md) |
| 3 | `move_todo` | Move/edit a card (column, priority, text, done) — may settle bets | write | [Move Todo](move_todo.md) |
| 4 | `toggle_todo` | Flip a card done/undone — may settle bets | write | [Toggle Todo](toggle_todo.md) |
| 5 | `delete_todo` | Delete one card — settles open bets on it (👻 `never` takes the pot) | write | [Delete Todo](delete_todo.md) |
| 6 | `clear_completed` | Bulk-clear the Done column | write | [Clear Completed](clear_completed.md) |
| 7 | `place_bet` | Wager Aura Coins on how fast a card gets done 🎰 | write | [Place Bet](place_bet.md) |
| 8 | `get_leaderboard` | Top-10 richest degens + open betting markets 👑 | read | [Get Leaderboard](get_leaderboard.md) |

**Level:** *read* tools are open when `API_KEY_MODE=none` and need a key in `writes`/`all`; *write* tools always require a valid API key (or admin token) on `tools/call`. Details below.

---

## 🔌 The endpoint

The MCP server is one of the router's faces, sitting right next to the REST API:

| Method | Path | What it does |
|---|---|---|
| `POST` | `/mcp` | JSON-RPC 2.0 request → JSON-RPC 2.0 response (Streamable HTTP) |
| `GET` | `/mcp` | Service info: `{ name, engine: "rust-axum-blazingly-fast", transport: "streamable-http", endpoint: "/mcp", authMode, hint }` — the machine-readable handshake |
| `DELETE` | `/mcp` | `204 No Content`. Session teardown; the server is stateless and there is nothing to tear down |

If the request body isn't valid JSON at all, the door slams shut before any auth: **HTTP 400** with a JSON-RPC error of code **`-32700`** (`"Parse error"`), `id: null`.

### 🗂️ JSON-RPC methods

| Method | Direction | Notes |
|---|---|---|
| `initialize` | request/response | The handshake. Reply carries the protocol version and the server's identity: `todo-kanban-rust-mcp`, v2.0.0, Streamable HTTP capabilities. |
| `ping` | request/response | Liveness probe; replies with an empty result. Cheaper than listing the board. |
| `tools/list` | request/response | Returns all eight tools with full JSON Schema argument definitions — what you see below, verbatim, is what this returns. |
| `tools/call` | request/response | Actually does the thing. `params.name` picks the tool; `params.arguments` are its arguments (validated against the schema). |
| `notifications/*` | notification | Fire-and-forget (e.g. `notifications/initialized`). Accepted with **`202`** and no body — there is nothing to reply to, so nothing is returned. |
| *(anything else)* | — | Unknown method → JSON-RPC error **`-32601`** (`Method not found`), per protocol convention. |

---

## 🔐 Auth model (the robot still knocks)

MCP does not bypass the board's security; it just speaks a different dialect of it. The `/mcp` handler classifies every `tools/call` before dispatching:

1. **Read vs write.** A call is *write-level* unless its tool is `list_todos` or `get_leaderboard`. Those two can be answered to anyone in `none` mode; the other six always demand a valid key (or an admin token) regardless of mode.
2. **Authorization failure** → HTTP **401** with a JSON-RPC error: code **`-32001`**, message `"Unauthorized: valid API key required"`. The `id` is echoed back so the client can match it to its request.
3. **Rate limiting.** Write calls hit the same per-IP token buckets as REST writes (default **90/min**). Exceeding them → HTTP **429**, code **`-32000`**, message `"Rate limit exceeded"`. Read calls are not rate-limited at the MCP layer.
4. **The key travels two ways:** `Authorization: Bearer <key>` header, or an `api_key` query parameter on the POST.

And because the server keeps score: every single `tools/call` increments the process-wide `mcp_calls` counter, which is surfaced in `GET /api/todos` and `GET /api/health`. You can watch your assistant's traffic from the health endpoint like a geiger counter.

---

## 📦 The result envelope

Successful tool calls wrap their payload as a normal JSON-RPC **result** (MCP spec: `content` array + optional flags):

```json
{ "jsonrpc": "2.0", "id": 7, "result": { "content": [ ... ], "isError": false } }
```

**Failed tool calls are *not* JSON-RPC errors.** A bad argument, a missing card, an invalid bucket — all of that comes back as an ordinary result flagged with **`isError: true`**, so MCP clients surface it as *tool output* instead of a protocol failure. The client's LLM can read the error message and retry; the wire stays happy.

The only things that become JSON-RPC errors are transport-level problems: parse failures (`-32700`) and auth/rate-limit rejections (HTTP 401/429 with codes `-32001`/`-32000`).

---

## 🔁 Real-time side effects

This is the part that makes it more than an API. Every mutating tool, on success, records an **activity event** with `source: "mcp"` and broadcasts a sync to all connected WebSocket peers — the exact same fan-out path as browser edits. The activity feed's summary lines have opinions:

| Tool | Activity action | What peers see in the feed |
|---|---|---|
| `add_todo` | `added` | `Robot spawned "{first 48 chars of text}"` |
| `move_todo` / `toggle_todo` | `moved` | `Robot shoved a card → {destination}` |
| `delete_todo` | `deleted` | `Robot yeeted a card into the void` |
| `clear_completed` | `cleared` | `Robot nuked the Done column` |
| `place_bet` | `bet` | `🎰 {player} bet {amount} 🪙 on {bucket}` |

When a move or delete **settles a prediction market**, the `ResolutionSummary` is also broadcast (winning bucket, pool, payouts) — so the whole room sees who won and how much they got. Read-only tools (`list_todos`, `get_leaderboard`) produce no activity events: looking at the board doesn't count as doing anything.

---

## 🎯 Connect from a client

Claude Desktop / Cursor style config (from the README):

```json
{
  "mcpServers": {
    "todo-ultra-max": {
      "url": "https://todo-ultra-max.mantikafasi.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY_IF_ENABLED"
      }
    }
  }
}
```

Point any Streamable-HTTP-capable MCP client at the URL, send `initialize`, then `tools/list` to see all eight tools with their argument schemas. That's the entire protocol surface. There is no magic past this page.

## See also

- [API Reference](../api/index.md) — the REST face of the same board
- [WebSocket Protocol](../api/ws-protocol.md) — what peers see when the robot acts
- [Place Bet (REST)](../api/bets-place.md) · [Leaderboard (REST)](../api/leaderboard.md)
- [Rust Backend](../backend/rust-backend.md) — where `mcp.rs` lives in the four-file backend
