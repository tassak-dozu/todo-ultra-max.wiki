# 🗑️ `delete_todo` — One Card Into the Void

> *"One card in, one card gone. Anyone who bet on it just found out they lost."*

Write-level: requires a valid API key (or admin token). The only tool that can kill a card outright — and, by extension, kill its prediction market.

## 📥 Arguments

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | string | **yes** | The card's UUID. There is no soft delete; there is no undo. |

`additionalProperties: false` — the schema is closed, and so is the board after this call.

## 📤 Result

| Field | Type | Notes |
|---|---|---|
| `deleted` | string | Echoes back the id of the card that no longer exists. |
| `resolution` | [ResolutionSummary](../api/index.md#shared-shapes) or `null` | Present when open bets existed on the card: the market settles with **💀 `never`** as the winning bucket (24h+ / deleted — see [Place Bet](place_bet.md)). Winners split the pool; everyone else's stake is gone. `null` if nobody had bet. |

## 🔁 Side effects

- **Activity feed:** action `deleted`, summary `Robot yeeted a card into the void`.
- **WebSocket:** sync broadcast to all peers — and the `ResolutionSummary` alongside it when a market settled, so every peer sees who won and how much they got.

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 11, "method": "tools/call",
    "params": { "name": "delete_todo",
                "arguments": { "id": "8f1c…" } } }

← { "jsonrpc": "2.0", "id": 11,
    "result": { "content": [ ... ], "isError": false } }
```

(illustrative — the card had open bets; `resolution.winningBucket` is `"never"`)

## 💥 Failure modes

| Condition | What comes back |
|---|---|
| No such card | `isError: true`, message `Todo not found: {id}`. |
| No valid API key | HTTP 401, code `-32001`. |
| Rate limit | HTTP 429, code `-32000`. |

## See also

- [MCP index](index.md) · [Clear Completed](clear_completed.md) · [Place Bet](place_bet.md)
- [REST Delete Todo](../api/todos-delete.md) — same knife over HTTP
