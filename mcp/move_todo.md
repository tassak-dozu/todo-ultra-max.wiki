# ↔️ `move_todo` — Move (or Edit) a Card

> *"Drag it between columns, rename it, re-prioritize it. One tool does what the web UI's drag-and-drop does — and settles bets when the card crosses into Done."*

Write-level: requires a valid API key (or admin token). The most powerful single tool on the board: it is simultaneously move, edit, and **settle**.

## 📥 Arguments

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | string | **yes** | The card's UUID. |
| `status` | string | no | `todo`, `in_progress`, or `done`. Move it, or leave it where it is. |
| `priority` | string | no | `low`, `medium`, `high`. |
| `text` | string | no | New text (1–280 chars). Edit-in-place; omit to keep the old text. |
| `done` | boolean | no | Explicit completion flag — a shortcut for "move this into Done". |

Any combination of fields is fine: move + rename + reprioritize in one call. Omitted fields are left untouched.

## 📤 Result

The **updated card** (full [Todo](../api/todos-list.md) shape), plus — and this is the part that matters — a `resolution` field whenever the move **settled a prediction market**:

| Field | Type | Notes |
|---|---|---|
| *(the updated Todo)* | object | New `status`, `priority`, `text`, timestamps. |
| `resolution` | [ResolutionSummary](../api/index.md#shared-shapes) or absent | Present when the card moved to **Done** while open bets existed: `cardId`, `winningBucket`, `totalPool`, `totalPaid`, `winnerCount`, `loserCount`. Absent if there was nothing to settle. |

### 🎰 The settlement rules (briefly)

The winning bucket is derived from how long the card took: ⚡ `speedrun` (< 5 min), 🔥 `today` (5 m – 1 h), 🐢 `eventually` (1 h – 24 h). Winners split the total pool proportionally to stake, with a minimum bonus of 1.5× their stake; losers lose theirs. There is no undo — there is only the leaderboard. Full mechanics: [Place Bet](place_bet.md) and [REST Patch Todo](../api/todos-patch.md).

## 🔁 Side effects

- **Activity feed:** action `moved`, summary `Robot shoved a card → {destination}` (column name with spaces; `updated` if no status was given).
- **WebSocket:** sync broadcast to all peers — and when a market settles, the `ResolutionSummary` is broadcast too, so every peer sees who won and how much they got.

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 5, "method": "tools/call",
    "params": { "name": "move_todo",
                "arguments": { "id": "8f1c…", "status": "done" } } }

← { "jsonrpc": "2.0", "id": 5,
    "result": { "content": [ ... ], "isError": false } }
```

(illustrative — the card had open bets; the result includes `resolution` with `winningBucket: "speedrun"`)

## 💥 Failure modes

| Condition | What comes back |
|---|---|
| No such card | `isError: true`, message naming the id. |
| Text over 280 chars / bad status or priority | `isError: true` — schema and server both enforce it. |
| No valid API key | HTTP 401, code `-32001`. |
| Rate limit | HTTP 429, code `-32000`. |

## See also

- [MCP index](index.md) · [Toggle Todo](toggle_todo.md) · [Delete Todo](delete_todo.md)
- [REST Patch Todo](../api/todos-patch.md) — the same edit surface over HTTP
