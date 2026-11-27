# 🧹 DELETE /api/todos?completed=true — Bulk-nuke all finished cards

Wipes every card in the `done` column at once and reports how many were deleted. It's the manual version of what [Admin Nuke](admin-nuke.md) with `scope:"done"` does — but this route is gated by a rule that makes it admin-only **whenever an admin key is configured**.

> ⚠️ **The `?completed=true` flag is mandatory.** Without it, the endpoint refuses to run. This is a deliberate guardrail so a bare `DELETE /api/todos` can never accidentally nuke the board.

## Request

`DELETE /api/todos?completed=true`

**Auth:** write level (valid API key or admin token). Plus the special rule below.

### Query params

| Param | Type | Required | Notes |
|---|---|---|---|
| `completed` | string | **yes** | Must be exactly `"true"`. Anything else → `400`. |
| `api_key` | string | mode-dependent | Optional alternative to the `x-api-key` header. |

### Headers

| Header | Purpose |
|---|---|
| `x-api-key` | Your API key. |
| `x-admin-token` | Admin token (required if an admin key is configured — see below). |
| `x-captcha-token` / `x-turnstile-token` | Captcha pass for anonymous bulk deletes. |

## Response `200 OK`

| Field | Type | Notes |
|---|---|---|
| `deleted` | number | How many finished cards were removed (can be `0`). |

```json
{ "deleted": 12 }
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Cleared (possibly zero). | `{ "deleted": N }` |
| `400` | Missing/wrong `?completed=true`. | `{"error":"Specify ?completed=true to clear completed tasks"}` |
| `401` | Not authorized, **or** admin key is set and you're not an admin. | `{"error":"API key required to clear tasks"}` or `{"error":"Admin Aura Mode required to bulk nuke done cards 👑"}` |
| `428` | Captcha required (anonymous bulk delete). | See [Verify Captcha](captcha-verify.md) 428 shape. |
| `429` | Rate limit exceeded. | `{"error":"Too many requests, slow down"}` |
| `500` | DB error. | `{"error": "<db message>"}` |

## curl

```bash
curl -X DELETE "https://todo-ultra-max.mantikafasi.dev/api/todos?completed=true" \
  -H "x-api-key: $API_KEY"        # or x-admin-token if an admin key is configured
```

## Notes & gotchas

- **Admin-only when `ADMIN_KEY` exists.** If the server was started with an admin key, this endpoint demands Admin Aura Mode for anyone using it — a plain API key is no longer enough. Without an admin key configured, any valid writer can clear done cards. This asymmetry is intentional: bulk deletion is a "crown" operation once the crown exists.
- **Zero deletions is still `200`.** If there are no finished cards, you get `{ "deleted": 0 }`, not an error.
- **Only fires an activity event when something was deleted.** Deleting 0 cards produces no feed entry; deleting N>0 broadcasts *"Nuked N finished card(s)"*.
- **Doesn't touch bets on those cards.** If open markets existed on now-deleted done cards, they're handled by the bet-resolution path, not here.
