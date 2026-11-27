# 🔑 `GET /api/auth/verify`

> *"Hand over your key and I'll tell you whether it's real. No card, no wallet, no bets — just a yes or a no."* 🔍

A read-only way to check whether an API key (or admin token) is valid **without** performing any mutation. Handy for wiring up clients, CI, or debugging why a request is coming back `401`.

## Request

| | |
|---|---|
| Method | `GET` |
| Path | `/api/auth/verify` |
| Query params | `api_key?`, `admin_token?` (both optional) |
| Auth | none required to *call* it — but the key you supply is what gets checked |

```bash
# with a key
curl "https://todo-ultra-max.mantikafasi.dev/api/auth/verify?api_key=$API_KEY"

# or via header
curl -H "Authorization: Bearer $API_KEY" \
     https://todo-ultra-max.mantikafasi.dev/api/auth/verify
```

## Response — `200 OK` (or `401`)

| Field | Type | Meaning |
|---|---|---|
| `authMode` | string | The active `API_KEY_MODE` (`none` / `writes` / `all`). |
| `hasKeyConfigured` | bool | Whether the server has an `API_KEY` set at all. |
| `keyProvided` | bool | Whether *you* sent a key (query or header). |
| `valid` | bool | The verdict: is your key accepted under the current mode? |

```json
{ "authMode": "writes", "hasKeyConfigured": true, "keyProvided": true, "valid": true }
```

## Status codes

| Code | Meaning |
|---|---|
| `200` | Key accepted (or no key needed under the current mode). `valid: true`. |
| `401` | Key rejected. Body: `{ "error": "Invalid API key" }`. |

## Notes

- In `none` mode, even a *wrong* key can report `valid: true`, because nothing is being enforced — the endpoint just mirrors what the auth layer would do for a write. Check `authMode` before trusting `valid`.
- This does **not** mint or consume anything; it's a pure check. Safe to call as often as you like (it's not on the write rate-limit bucket).
