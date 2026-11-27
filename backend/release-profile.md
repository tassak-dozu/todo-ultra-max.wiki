# Release Profile

The `[profile.release]` block in `Cargo.toml`, line by line, because every line is load-bearing.

```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
strip = true
```

| Setting | Value | What it does |
|---|---|---|
| `opt-level` | `3` | The maximum optimization level. It is the Rust default, but writing it down is a declaration of intent: this binary ships to production, not to a benchmark suite. |
| `lto` | `"thin"` | Link-time optimization in *thin* mode — cross-module inlining and dead-code elimination without paying the full-LTO build tax. Most of the benefit, a fraction of the compile time. |
| `codegen-units` | `1` | The whole crate is handed to codegen as a single unit, maximizing cross-function inlining at the expense of parallel codegen. Builds get slower; the binary gets faster and smaller. On a VPS where the image is built once and runs forever, that trade is free. |
| `strip` | `true` | Debug symbols are removed from the final binary. A tiny artifact, because it's in the Dockerfile. |

## The end result

A single static binary with no runtime dependencies beyond the OS kernel. That is why the Docker image can stay lean and the Cloudflare Tunnel side of things only ever needs an HTTP endpoint on port 3000.
