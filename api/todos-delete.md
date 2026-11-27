# 🗑️ DELETE /api/todos/:id — Yeet one specific card

Delete a single card by id (not the whole done column — that's [Clear Completed](todos-clear-completed.md)). If the card had an open market, deleting it settles that market too, so the response can carry a `resolution`. The feed logs it with the appropriate level of regret: *"Yeeted "…""*.

## Request

`DELETE /api/todos/:id`

**Path param:** `id` — the card id.

**Auth:** write level — valid API key or admin token. Anonymous deletes are behind the captcha gate.

### Query params

| Param | Type | Required | Notes |
|---|---|---|---|
| `api_key` | string | mode-dependent | Optional alternative to the `x-api-key` header. |

### Headers

| Header | Purpose |
|---|---|
| `x-api-key` | Your API key (bypasses captcha). |
| `x-admin-token` | Admin token (bypasses auth + captcha). |
| `x-captcha-token` / `x-turnstile-token` | Captcha pass for anonymous deletes. |

## Response `200 OK`

| Field | Type | Notes |
|---|---|---|
| `deleted` | string | The id of the card that was deleted (echoed back). |
| `resolution` | [ResolutionSummary](todos-patch.md#resolutionsummary) \| null | Set only if deleting this card settled an open market. Otherwise `null`. |

```json
{ "deleted": "c1", "resolution": null }
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Deleted (and possibly settled). | `{ "deleted": "<id>", "resolution": null \| { ... } }` |
| `401` | Write not authorized. | `{"error":"API key required to delete tasks"}` |
| `404` | No card with that id. | `{"error":"Todo not found"}` |
| `428` | Captcha required (anonymous delete). | See [Verify Captcha](captcha-verify.md) 428 shape. |
| `429` | Rate limit exceeded. | `{"error":"Too many requests, slow down"}` |
| `500` | DB error. | `{"error": "<db message>"}` |

## curl

```bash
curl -X DELETE https://todo-ultra-max.mantikafasi.dev/api/todos/c1 \
  -H "x-api-key: $API_KEY"
```

## Notes & gotchas

- **Delete ≠ settle-by-default.** A card with *no* open market just vanishes (`resolution: null`). A card that *had* an open market gets settled on deletion, exactly like moving it to done — same [ResolutionSummary](todos-patch.md#resolutionsummary) shape.
- **The feed is honest about emptiness.** If the card's text was somehow already gone, the summary falls back to *"Yeeted a card into the void"*. You'll see that only in weird edge states.
- **404 means "not found", not "forbidden".** Auth (401) is checked before lookup (404). An unauthenticated delete of a real card → 401; an authenticated delete of a bogus id → 404.
- **No soft-delete / undo.** Once deleted, it's gone from the board and its markets are settled. There's no trash to restore from — which is why this endpoint is rate-limited and (for anonymous clients) captcha-gated.
