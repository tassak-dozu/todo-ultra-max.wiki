# ➕ POST /api/todos — Spawn a new card

Create a single todo card. The response echoes back the full [Todo](todos-list.md#todo) object, and the board broadcasts an *"Spawned …"* event to every connected peer. This is a **write** operation, so it's behind auth + rate limiting + (for anonymous clients) the captcha gate.

## Request

`POST /api/todos`

**Auth:** write level — requires a valid API key in `writes`/`all` modes, or an admin token. Anonymous writes are allowed only when the captcha gate is satisfied (see [Adaptive Aura Captcha](../Security.md)).

### Query params

| Param | Type | Required | Notes |
|---|---|---|---|
| `api_key` | string | mode-dependent | Optional alternative to the `x-api-key` header. |

### Headers

| Header | Purpose |
|---|---|
| `x-api-key` | Your API key (satisfies auth; also bypasses captcha). |
| `x-admin-token` | Admin token (bypasses auth + captcha entirely). |
| `x-captcha-token` | One-time pass from [Verify Captcha](captcha-verify.md), for anonymous writes. |
| `x-turnstile-token` | Raw Cloudflare Turnstile response; verified inline and exchanged for a pass. |

### Body (JSON) — `CreateTodoBody`

| Field | Type | Required | Notes |
|---|---|---|---|
| `text` | string | **yes** | The task text. Max 280 chars (`MAX_TEXT_LENGTH`). |
| `status` | string | no | `"todo"` (default), `"in_progress"`, or `"done"`. |
| `priority` | string | no | `"low"` (default), `"medium"`, or `"high"`. |

## Response `201 Created`

| Field | Type | Notes |
|---|---|---|
| `todo` | [Todo](todos-list.md#todo) | The newly created card, with a fresh `id`, `position`, and `createdAt`. |

```json
{
  "todo": {
    "id": "c1f2e3d4c",
    "text": "Ship it",
    "status": "todo",
    "priority": "high",
    "done": false,
    "position": 0,
    "createdAt": 1764300000000,
    "completedAt": null
  }
}
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `201` | Card created. | `{ "todo": { ... } }` |
| `400` | Missing text, or a bad status/priority/value from the DB. | `{"error":"Task text is required"}` / `{"error": "<db message>"}` |
| `401` | Write not authorized (no valid key/admin, and captcha unsatisfied). | `{"error":"API key required to add tasks"}` |
| `428` | Captcha required (anonymous write with no valid pass). | See [Verify Captcha](captcha-verify.md) 428 shape. |
| `429` | Per-IP rate limit exceeded. | `{"error":"Too many requests, slow down"}` |

## curl

```bash
# With an API key (cleanest)
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/todos \
  -H 'Content-Type: application/json' \
  -H "x-api-key: $API_KEY" \
  -d '{"text":"Ship it","priority":"high"}'

# Anonymous, with a captcha one-time pass
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/todos \
  -H 'Content-Type: application/json' \
  -H "x-captcha-token: otp_9f8e7d6c5b4a..." \
  -d '{"text":"Ship it"}'
```

## Notes & gotchas

- **Text is required and length-capped.** Empty/missing `text` → `400`. Over 280 chars gets rejected by the DB layer (surfaced as a `400` with the DB message).
- **Defaults are lenient.** Omit `status`/`priority` and you get `"todo"` / `"low"`. There's no validation error for an unknown status — it's stored as-is, so send only the three valid values.
- **Captcha only bites anonymous writers.** If you present a valid `x-api-key` or `x-admin-token`, the captcha gate is skipped entirely. That's why API-keyed integrations never see a 428.
- **Rate limit applies before the DB write**, so a 429 means nothing was created — safe to retry after the window resets.
