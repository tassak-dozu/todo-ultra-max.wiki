# 👑 `GET /api/admin/status`

> *"Are you wearing the crown right now? This endpoint checks your head."* 👑

Reports whether the current request carries a **valid, unexpired** Admin Aura token, and whether the server even has an admin key configured. No body required — it inspects the `x-admin-token` header.

## Request

| | |
|---|---|
| Method | `GET` |
| Path | `/api/admin/status` |
| Query params | none |
| Headers | `x-admin-token: <token>` (optional) |
| Auth | none to call; the header is what's being checked |

```bash
curl -H "x-admin-token: $ADMIN_TOKEN" \
     https://todo-ultra-max.mantikafasi.dev/api/admin/status
```

## Response — `200 OK`

| Field | Type | Meaning |
|---|---|---|
| `adminConfigured` | bool | Is an `ADMIN_KEY` set on the server? If `false`, no Admin Aura Mode exists at all. |
| `isAdmin` | bool | Does the presented `x-admin-token` match a live, unexpired session? |
| `captchaBypass` | bool | Equals `adminConfigured && isAdmin`. When true, this identity skips the captcha gate on every mutating call. |

```json
{ "adminConfigured": true, "isAdmin": true, "captchaBypass": true }
```

## Status codes

| Code | Meaning |
|---|---|
| `200` | Always `200`; the three booleans tell you the story. |

## Notes

- A missing or expired token gives `isAdmin: false`, **not** a `401` — this endpoint is a status probe, not a gate.
- Use it to confirm your [Admin Login](admin-login.md) actually took effect before attempting an [Admin Nuke](admin-nuke.md).
