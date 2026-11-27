# 👑 POST /api/admin/login — Enter Admin Aura Mode

The front door to the crown. Send the server's admin password, get back a **signed 24-hour session token** that unlocks [Admin Nuke](admin-nuke.md) and bypasses every captcha on this board. There is no "login with Google" here. There is only the password and the hash.

> 🔐 **The password is never stored in plain text.** The server keeps a SHA-256 of it (`st.admin_key_hash`) and compares your candidate with a constant-time, byte-wise equality check — so there's no timing side-channel to brute-force character by character.

## Request

`POST /api/admin/login`

**Auth:** none required to *attempt* login (it's how you obtain the token). A dedicated, stricter per-IP rate limit guards this route so nobody can spray it.

### Body (JSON) — `AdminLoginBody`

| Field | Type | Required | Notes |
|---|---|---|---|
| `password` | string | one of the two | The admin password. Preferred field name. |
| `key` | string | one of the two | Alias for `password`. If both are present, `password` wins. |

Exactly **one** credential is expected; the server takes `password`, else falls back to `key`, trims surrounding whitespace, and compares its SHA-256 to the configured hash. An empty candidate is rejected as a wrong password (not a 400).

### Headers

| Header | Purpose |
|---|---|
| *(none)* | No token needed yet — you're minting one. |

## Response `200 OK`

| Field | Type | Notes |
|---|---|---|
| `ok` | bool | Always `true` on success. |
| `adminToken` | string | The session token, formatted `adm_<uuid>_<uuid>` (two fresh UUIDs). Store it; send as `x-admin-token`. |
| `expiresAt` | number (ms) | Unix epoch millis when the session dies — exactly 24 h from now. |
| `auraMode` | bool | Always `true`. You are in Admin Aura Mode. |
| `captchaBypass` | bool | Always `true`. Captchas will no longer apply to your requests. |

```json
{
  "ok": true,
  "adminToken": "adm_1f2e3d4c-5a6b-7c8d-9e0f-abcdef012345_deadbeef-cafe-babe-fedc-0123456789ab",
  "expiresAt": 1764345600000,
  "auraMode": true,
  "captchaBypass": true
}
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Success — token minted. | See above. |
| `401` | No password given, or it's wrong. | `{"error":"Access denied — wrong Admin Password 💀"}` |
| `429` | Too many admin-login attempts from this IP. | `{"error":"Too many admin login attempts — chill for 60s"}` |
| `503` | The server has no `ADMIN_KEY` configured at all. | `{"error":"ADMIN_KEY is not configured on the server"}` |
| `500` | DB error while creating the session row. | `{"error": "<db message>"}` |

## curl

```bash
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/admin/login \
  -H 'Content-Type: application/json' \
  -d '{"password":"<the-admin-password>"}'
```

Grab `adminToken` from the response and use it as `x-admin-token` on subsequent requests.

## Notes & gotchas

- **The token is a bearer string, not a cookie.** Pass it in the `x-admin-token` header (or the `?admin_token=` query param). It's stored server-side only as its SHA-256 hash — the raw value lives solely in your memory / your client.
- **24-hour TTL.** When it expires, nuke endpoints start returning 401 again and you must log back in. There is no "extend session" call.
- **Wrong password ≠ bad request.** Missing/empty/wrong all collapse to the same `401` with the skull message, so the API never leaks *why* it failed — only that it did.
- **Rate-limited separately** from normal writes (see [Rate Limiting](../Security.md) when it lands), so a spray of guesses gets you a `429`, not an infinite crack attempt.
- **If you get `503`**, the deployment never set `ADMIN_KEY`. You can't log in until the operator fixes the environment — no amount of correct passwords will help.
