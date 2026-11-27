# Dependency Reference

Every crate in `server/Cargo.toml`: which version, which features are enabled, and why it exists at all.

| Crate | Version | Features | Why it's here |
|---|---|---|---|
| `axum` | 0.8 | `ws` | The HTTP router and the WebSocket upgrade path (`WebSocketUpgrade`). Everything else hangs off this. |
| `futures-util` | 0.3 | — | `SinkExt` / `StreamExt` to drive the per-connection WebSocket read/write loop. |
| `reqwest` | 0.12 | `json`, `rustls-tls` (default features **off**) | Outbound HTTP client used to verify Cloudflare Turnstile responses against the CF API. TLS is rustls, so no OpenSSL in the image. |
| `rusqlite` | 0.32 | `bundled` | The SQLite driver. `bundled` compiles a private copy of libsqlite into the binary, so the Docker build never needs system sqlite dev packages. |
| `serde` | 1 | `derive` | Derives (de)serialization for request/response structs. |
| `serde_json` | 1 | — | The `json!` macro and `Value`, used heavily in MCP responses, broadcast events, and error bodies. |
| `sha2` | 0.10 | — | SHA-256: hashing API keys, admin keys, and admin session tokens before they touch the database. |
| `subtle` | 2 | — | `ConstantTimeEq` — secret comparisons that don't leak timing information. Used when checking admin passwords. |
| `tokio` | 1 | `rt-multi-thread`, `macros`, `sync`, `time` | The async runtime itself, plus `broadcast` channels, `Mutex`, and timers. |
| `tower-http` | 0.6 | `cors` | `CorsLayer` for the browser client (any origin, any headers). |
| `uuid` | 1 | `v4` | v4 UUIDs for card IDs and admin session tokens. |

## Footnotes on choices made

- **`reqwest` with default features off** — otherwise it would pull in OpenSSL. The slim Docker image refuses to be friends with C libraries, so rustls-tls is the whole TLS story.
- **`rusqlite` bundled** — one less `apt-get install` and one fewer way for the build to differ between machines.
- **No dev-dependencies** — the manifest has exactly one `[dependencies]` table. There are no test files, so there are no test dependencies either. (See also: *Testing*, a wiki page that does not exist yet.)
