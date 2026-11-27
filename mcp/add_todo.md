# ➕ `add_todo` — Spawn a Card

> *"Tell the robot what to do. It puts it on the board, broadcasts the spawn, and takes no credit."*

Write-level: requires a valid API key (or admin token) on `tools/call`. Passes the same per-IP write rate limit as REST writes.

## 📥 Arguments

| Name | Type | Required | Notes |
|---|---|---|---|
| `text` | string | **yes** | The task text. Min length 1, max **280** (`MAX_TEXT_LENGTH`) — same limit as the REST create and the web client. |
| `status` | string | no | `todo` (default), `in_progress`, or `done`. Spawn straight into a column if you like; spawning into `done` settles nothing (no bets can exist on a card that never existed). |
| `priority` | string | no | `low` (default), `medium`, or `high`. |

`additionalProperties: false` — the schema is closed.

## 📤 Result

The newly created card, in the same [Todo](../api/todos-list.md) shape as the REST create endpoint: fresh `id` (UUID v4), your `text`, the effective `status`/`priority`, `done` mirroring whether you spawned it into Done, and timestamps. The board's ordering is assigned server-side — you don't set `position`.

## 🔁 Side effects

- **Activity feed:** action `added`, summary `Robot spawned "{first 48 chars of text}"`.
- **WebSocket:** a sync broadcast to every connected peer with the new card — the browser UI animates it in as if *you* typed it.

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 3, "method": "tools/call",
    "params": { "name": "add_todo",
                "arguments": {
                  "text": "Ship the Rust rewrite (again)",
                  "status": "in_progress",
                  "priority": "high" } } }

← { "jsonrpc": "2.0", "id": 3,
    "result": { "content": [ ... ], "isError": false } }
```

## 💥 Failure modes

| Condition | What comes back |
|---|---|
| Missing/empty `text` | `isError: true` — the schema (and the server) both refuse blank cards. |
| No valid API key (writes/all mode, or any mode for write tools) | HTTP 401, JSON-RPC error `-32001` `"Unauthorized: valid API key required"`. |
| Rate limit exceeded | HTTP 429, code `-32000` `"Rate limit exceeded"`. |
| Board full (default cap **500** cards) | `isError: true` with the DB error message. |

## See also

- [MCP index](index.md) · [Move Todo](move_todo.md)
- [REST Create Todo](../api/todos-create.md) — same card, different mouth (and, for anonymous browser clients, a captcha gate — MCP callers authenticate with keys instead)
