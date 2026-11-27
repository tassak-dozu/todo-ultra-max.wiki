# ✏️ PATCH /api/todos/:id — Edit or move a card

The workhorse for mutations: change a card's **status** (move it between columns), its **priority**, its **text**, mark it **done**, or reorder it by **position**. Moving a card to `done` also settles any open market on it, which is why this endpoint can return a `resolution` object alongside the updated todo.

## Request

`PATCH /api/todos/:id`

**Path param:** `id` — the card id (from [List](todos-list.md) or a create response).

**Auth:** write level — valid API key or admin token.

### Query params

| Param | Type | Required | Notes |
|---|---|---|---|
| `api_key` | string | mode-dependent | Optional alternative to the `x-api-key` header. |

### Body (JSON) — `PatchTodoBody` (all fields optional; send only what you're changing)

| Field | Type | Notes |
|---|---|---|
| `status` | string | `"todo"`, `"in_progress"`, or `"done"`. Moving to `done` settles bets. |
| `priority` | string | `"low"`, `"medium"`, or `"high"`. |
| `done` | bool | Explicit done flag (kept in sync with status). |
| `text` | string | New task text (max 280 chars). |
| `position` | number | Reorder within the column. |

## Response `200 OK`

| Field | Type | Notes |
|---|---|---|
| `todo` | [Todo](todos-list.md#todo) | The updated card. |
| `resolution` | [ResolutionSummary](#resolutionsummary) \| null | Set **only** if this edit settled a market (i.e. the card moved to `done`). Otherwise `null`. |

```json
{
  "todo": { "id": "c1", "text": "Ship it", "status": "done", "priority": "high",
            "done": true, "position": 0, "createdAt": 1764300000000, "completedAt": 1764305000000 },
  "resolution": {
    "cardId": "c1", "cardText": "Ship it", "winningBucket": "speedrun",
    "totalPool": 450, "totalPaid": 900, "winnerCount": 2, "loserCount": 1
  }
}
```

### ResolutionSummary

| Field | Type | Notes |
|---|---|---|
| `cardId` | string | The settled card. |
| `cardText` | string | Its text at settlement time. |
| `winningBucket` | string | Which bucket won (the one matching the card's done-timing). |
| `totalPool` | number | Total stake in the market. |
| `totalPaid` | number | Total payout to winners. |
| `winnerCount` | number | How many bets won. |
| `loserCount` | number | How many bets lost. |

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Updated (and possibly settled). | `{ "todo": { ... }, "resolution": null \| { ... } }` |
| `400` | Bad field value from the DB layer. | `{"error": "<db message>"}` |
| `401` | Write not authorized. | `{"error":"API key required to edit tasks"}` |
| `404` | No card with that id. | `{"error":"Todo not found"}` |
| `429` | Rate limit exceeded. | `{"error":"Too many requests, slow down"}` |

## curl

```bash
# Move a card to done (settles its market)
curl -X PATCH https://todo-ultra-max.mantikafasi.dev/api/todos/c1 \
  -H 'Content-Type: application/json' \
  -H "x-api-key: $API_KEY" \
  -d '{"status":"done"}'

# Reorder + edit text
curl -X PATCH https://todo-ultra-max.mantikafasi.dev/api/todos/c1 \
  -H 'Content-Type: application/json' \
  -H "x-api-key: $API_KEY" \
  -d '{"text":"Ship it v2","position":3}'
```

## Notes & gotchas

- **Partial updates.** Send only the fields you're changing; omitted fields are left alone. An empty body `{}` is a valid no-op (returns the card unchanged, `resolution: null`).
- **"Moved" vs "edited" in the feed.** If your change altered the *status*, the activity feed logs it as `"moved"` (*Slid "…" → done*); any other change is logged as `"edited"` (*Rewrote "…"*). The status flip is what triggers bet settlement.
- **`resolution` is the bet payout event.** When non-null, every connected peer also receives a WebSocket `resolution` message and the winners/losers' wallets are updated — this is the only place payouts happen for moves-to-done.
- **404 vs 401 ordering.** Auth is checked first (401), then the card lookup (404). So an unauthenticated call to a nonexistent id still says 401, not 404.
