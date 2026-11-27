# 🔁 `toggle_todo` — Flip the Card

> *"One boolean in, one column out. The laziest tool on the board and the one that settles bets most often."*

Write-level: requires a valid API key (or admin token).

## 📥 Arguments

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | string | **yes** | The card's UUID. |
| `done` | boolean | no |
| Explicit done flag. Omit it for a pure toggle: the server flips whatever state the card is in now (`!existing.done`). |

## 📤 Result

The **updated card** (full [Todo](../api/todos-list.md) shape), plus a `resolution` field:

| Field | Type | Notes |
|---|---|---|
| `todo` | object | The card after the flip — new `done`, and `status` moved to **Done** when you completed it. |
| `resolution` | [ResolutionSummary](../api/index.md#shared-shapes) or `null` | Present when flipping into Done **settled an open prediction market**: `cardId`, `winningBucket`, `totalPool`, `totalPaid`, `winnerCount`, `loserCount`. `null` if there was nothing to settle (most toggles, and any un-complete). |

## 🔁 Side effects

- **Activity feed:** action `moved`, summary `Robot shoved a card → {destination}`. The destination is the `status` argument when you gave one; a bare toggle (no `status`) shows `→ updated` — even if the card landed in Done.
- **WebSocket:** sync broadcast to all peers, and the `ResolutionSummary` alongside it when a market settled.

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 9, "method": "tools/call",
    "params": { "name": "toggle_todo",
                "arguments": { "id": "8f1c…" } } }

← { "jsonrpc": "2.0", "id": 9,
    "result": { "content": [ ... ], "isError": false } }
```

(bare toggle — the card flips whatever state it was in; if it lands in Done with open bets, `resolution` is filled)

## 💥 Failure modes

| Condition | What comes back |
|---|---|
| No such card | `isError: true`, message `Todo not found: {id}`. |
| No valid API key | HTTP 401, code `-32001`. |
| Rate limit | HTTP 429, code `-32000`. |

## See also

- [MCP index](index.md) · [Move Todo](move_todo.md) · [Delete Todo](delete_todo.md)
- [REST Patch Todo](../api/todos-patch.md) — the same edit surface over HTTP
