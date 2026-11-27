# 📋 `list_todos` — The Whole Board, As JSON

> *"Ask the robot what's on the board. It answers with every card, and the betting pools, because it has nothing better to do."*

Read-only. No auth in `none` mode; no rate limit; no activity feed entry. The cheapest way for an MCP client to ground itself before doing anything else.

## 📥 Arguments

All optional — call it bare and you get the whole board:

| Name | Type | Required | Notes |
|---|---|---|---|
| `status` (alias `filter`) | string | no | Filter: `all` (default), `todo`, `in_progress`, `done`, or the completion aliases `active` / `completed`. *Filter by Kanban column or completion state.* |
| `priority` | string | no | `low`, `medium`, or `high`. Combined with `status` for e.g. "all high-priority open cards". |

The schema sets `additionalProperties: false` — unknown arguments are rejected, not silently ignored.

## 📤 Result

A normal result (`isError: false`) containing:

| Field | Type | Notes |
|---|---|---|
| `count` | int | Number of cards after filtering (not the board size). |
| `todos` | array | The matching [Todo](../api/todos-list.md) objects, in board order (`position`, then newest first). Each carries `id`, `text` (≤ 280 chars), `status`, `priority`, `done`, `position`, timestamps. |
| `markets` | object | A map of **open-card betting pools** — one [MarketSummary](../api/index.md#shared-shapes) per card that currently has open bets: `cardId`, `totalPool`, `betCount`, per-bucket `pools`, recent bets. Cards with no action are absent. |

The markets map is what makes this more than a `GET /api/todos`: an agent can see in one call which cards are live prediction markets and how deep the pools run.

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 1, "method": "tools/call",
    "params": { "name": "list_todos",
                "arguments": { "status": "active" } } }

← { "jsonrpc": "2.0", "id": 1,
    "result": { "content": [ ... ], "isError": false } }
```

(illustrative — `count: 3`, three open cards, one of them a live market with a `speedrun` pool)

## 💥 Failure modes

Barely any. The tool has no required arguments and touches read-only state; the only realistic failure is an internal DB error, which comes back as `isError: true` with the message.

## See also

- [MCP index](index.md) · [Add Todo](add_todo.md)
- [REST List Todos](../api/todos-list.md) — same data, different mouth
