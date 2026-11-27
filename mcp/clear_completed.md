# 🧨 `clear_completed` — Nuke the Done Column

> *"One call, zero arguments, an entire column of cards gone forever."*

Write-level: requires a valid API key (or admin token). The MCP twin of the web UI's "Clear completed" button.

## 📥 Arguments

None. The schema is literally `{}` — there is nothing to configure about deleting every finished card at once.

## 📤 Result

| Field | Type | Notes |
|---|---|---|
| `deleted` | int | How many cards were removed from the Done column. `0` if it was already empty. |

That's the whole result — a count, because the cards themselves are gone and there is no way to list what was deleted afterwards.

## 🔁 Side effects

- **Activity feed:** only when something actually got deleted — action `cleared`, summary `Robot nuked the Done column`. An empty-column call is a silent no-op: no event, no broadcast.
- **WebSocket:** sync broadcast to all peers so their boards update in real time.
- **No settlement.** Cards in Done already had their markets settled the moment they crossed into Done (via [Move Todo](move_todo.md) or [Toggle Todo](toggle_todo.md)). Clearing them again settles nothing — there are no open bets left on a finished card.

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 13, "method": "tools/call",
    "params": { "name": "clear_completed",
                "arguments": {} } }

← { "jsonrpc": "2.0", "id": 13,
    "result": { "content": [ ... ], "isError": false } }
```

(illustrative — `deleted: 7`)

## 💥 Failure modes

Barely any. No arguments to get wrong; the only realistic failure is an internal DB error → `isError: true` with the message. Plus the usual write-tool gates:

| Condition | What comes back |
|---|---|
| No valid API key | HTTP 401, code `-32001`. |
| Rate limit | HTTP 429, code `-32000`. |

## See also

- [MCP index](index.md) · [Delete Todo](delete_todo.md)
- [REST Clear Completed](../api/todos-clear-completed.md) — same nuke over HTTP
