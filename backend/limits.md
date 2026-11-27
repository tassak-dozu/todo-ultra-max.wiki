# Limits

Two constants in `db.rs` define how much of the board a single human is allowed to own. Both are enforced server-side; the frontend cannot argue.

## `MAX_TEXT_LENGTH = 280`

```rust
pub const MAX_TEXT_LENGTH: usize = 280;
```

- Applies to todo text on create and update (both trimmed first, then checked).
- Exceeding it → **400 Bad Request** with body `"Todo text is too long (max 280 chars)"`.
- The number is not accidental: it matches the character limit of a tweet, so every todo doubles as content. This is a feature and has been documented in this wiki for the record.

## `MAX_TODOS = 50`

```rust
pub const MAX_TODOS: usize = 50;
```

- The board holds at most **50 cards, total** (all columns combined), not per column.
- Enforced in `create()`: the current row count is checked against the cap *before* the insert. Exceeding it → **400 Bad Request** with body `"Todo board is full"`.
- No background cleanup: cards only leave the board when someone deletes them or (in admin aura mode) bulk-nukes the done column. The cap is a soft wall, not a queue — when it's hit, new work simply waits for room to open up.

## Where limits live

| Limit | Constant | Enforced in | Error |
|---|---|---|---|
| Text length | `MAX_TEXT_LENGTH` | `create()`, `update()` | 400 `"Todo text is too long (max 280 chars)"` |
| Board size | `MAX_TODOS` | `create()` | 400 `"Todo board is full"` |

## Why no pagination or cursoring

With a hard cap of 50 rows, every list endpoint returns the whole table in one query. Pagination would be pure ceremony for a dataset that fits on a napkin.
