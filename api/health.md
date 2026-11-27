# ❤️‍🩹 `GET /api/health`

> *"Ask it if it's alive and what it's wearing. It answers with its whole résumé."* 🫀

The liveness probe **and** the config introspection endpoint in one. No authentication, no rate limit, no captcha — this is the endpoint you ping to confirm the deployment is up and to see which auth/captcha mode it's running in.

## Request

| | |
|---|---|
| Method | `GET` |
| Path | `/api/health` |
| Query params | none |
| Headers | none |
| Auth | **none** — open to the world |

```bash
curl https://todo-ultra-max.mantikafasi.dev/api/health
```

## Response — `200 OK`

| Field | Type | Meaning |
|---|---|---|
| `ok` | bool | Always `true` if you got here. |
| `engine` | string | Literally `"rust-axum-blazingly-fast"`. The server's self-image. |
| `poweredBy` | string | `"AI™"` — because it is that kind of power. |
| `turnstileEnabled` | bool | Whether the Adaptive Aura Captcha gate is active. |
| `turnstileSiteKey` | string | The public Turnstile site key (only meaningful if enabled). |
| `adminConfigured` | bool | Whether an `ADMIN_KEY` is set (i.e. Admin Aura Mode exists at all). |
| `transport` | string | `"streamable-http"` — the MCP transport in use. |
| `authMode` | string | The current `API_KEY_MODE`: `none`, `writes`, or `all`. |
| `online` | int | Number of WebSocket peers currently connected. |
| `mcpCalls` | int | Lifetime count of JSON-RPC calls served on `/mcp`. |

```json
{
  "ok": true,
  "engine": "rust-axum-blazingly-fast",
  "poweredBy": "AI™",
  "turnstileEnabled": true,
  "turnstileSiteKey": "0x4c...public-site-key",
  "adminConfigured": true,
  "transport": "streamable-http",
  "authMode": "writes",
  "online": 3,
  "mcpCalls": 128
}
```

## Status codes

| Code | Meaning |
|---|---|
| `200` | Healthy. Body as above. |

There is no failure path — if the process answers at all, it's healthy. If you can't reach this URL, the tunnel (or the container) is down.

## Notes

- This is the endpoint your uptime monitor should hit. It's cheap: one in-memory read, zero DB queries.
- `online` and `mcpCalls` are live counters, not persisted — they reset on restart.
- Use this to debug auth/captcha config without touching any data.
