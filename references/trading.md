# Strike Finance — Trading & Order Management

Base: `https://api.strikefinance.org` (mainnet) or `https://api-v2-testnet.strikefinance.org` (testnet).

Order creation, cancellation, replacement, strategy, leverage, and margin endpoints mutate state and require signed auth headers (see [SKILL.md](../SKILL.md)) plus explicit user confirmation before execution. Read endpoints in this file, such as `GET /v2/order` and `GET /v2/algo/twap`, are signed account reads. All numeric values are strings. Validate symbol, tick size, and step size against `GET {market_data_base}/v2/exchangeInfo` before submitting.

## POST /v2/order — Create Order

Required:
- `symbol` — e.g. `"BTC-USD"`
- `side` — `"buy"` | `"sell"`
- `type` — `"limit"` | `"market"` | `"stop"` | `"stop_limit"` | `"take_profit"` | `"take_profit_limit"` | `"trailing_stop_market"`
- `size` — string, e.g. `"0.1"`

Optional:
- `price` — limit price (required for limit-type orders)
- `stop_price` — trigger price for stop / take-profit orders
- `time_in_force` — `"GTC"` | `"IOC"` | `"FOK"` (default `GTC`)
- `working_type` — `"mark_price"` | `"contract_price"` (default `mark_price`)
- `post_only`, `reduce_only`, `close_position`, `price_protect` (booleans)
- `callback_rate` — trailing-stop callback, `"0.1"`–`"5"` (percent)
- `activation_price` — trailing-stop activation price
- `slippage` — decimal string, e.g. `"0.05"` = 5% (market orders)
- `client_order_id` — idempotency / your own reference; strongly recommended for every create request so unknown outcomes can be reconciled without duplicate orders
- `vault_id`

Response `201`:

```json
{
  "client_order_id": "...",
  "account_id": "...",
  "symbol": "BTC-USD",
  "sequence_id": 123,
  "message_id": "..."
}
```

This is an acceptance stub, not a final order object and not proof of fill. Use the returned `client_order_id`, `sequence_id`, or your submitted `client_order_id` to poll `GET /v2/order`, `GET /v2/openOrders`, or `GET /v2/history/fill` before reporting final status.

Common patterns:

```jsonc
// Market buy with slippage cap
{ "symbol": "BTC-USD", "side": "buy", "type": "market", "size": "0.1", "slippage": "0.05" }

// Post-only limit sell
{ "symbol": "BTC-USD", "side": "sell", "type": "limit", "size": "0.5", "price": "70000", "post_only": true }

// Stop loss on an open long
{ "symbol": "BTC-USD", "side": "sell", "type": "stop", "size": "0.1", "stop_price": "48000", "reduce_only": true }

// Trailing stop
{ "symbol": "BTC-USD", "side": "sell", "type": "trailing_stop_market", "size": "0.1",
  "callback_rate": "1.5", "activation_price": "55000", "reduce_only": true }
```

Always set `reduce_only: true` on protective exits so they cannot open a new position.

## GET /v2/order — Get Order

Query: `symbol` (required), plus `order_id` or `client_order_id`; optional `vault_id`. Use this immediately after a `201` acceptance or after an uncertain create/cancel/replace outcome.

## DELETE /v2/order/cancel — Cancel Order

Body: `{ "order_id": "...", "symbol": "BTC-USD", "vault_id": "optional" }`

## DELETE /v2/order/cancel-all — Cancel All

Body: `{ "symbol": "BTC-USD", "vault_id": "optional" }`. Response has `canceled_count` (`-1` = processed asynchronously). If processed asynchronously, poll `GET /v2/openOrders` and order history before telling the user all orders are gone.

## POST /v2/order/replace — Atomic Cancel + Create

```json
{
  "cancel": { "order_id": "...", "symbol": "BTC-USD" },
  "new_order": { /* CreateOrderRequest */ },
  "vault_id": "optional"
}
```

## POST /v2/order/replace-batch — Batch Replace

`{ "replacements": [{ "cancel": {...}, "new_order": {...} }], "vault_id": "optional" }` — **all-or-nothing**: if any cancel fails the whole batch is rejected. Contrast with `POST /v2/orders/batch` below, which allows partial success.

## POST /v2/orders/batch — Batch Create

`{ "orders": [ /* CreateOrderRequest[] */ ], "vault_id": "optional" }` — independent execution, partial success allowed:

```json
{ "successful": [ /* order responses */ ], "failed": [{ "index": 0, "error": "..." }] }
```

Always check the `failed` array and report failures to the user. Entries in `successful` are still order-acceptance responses; confirm final state separately when it matters.

## POST /v2/order/strategy — Bracket Order (TP/SL, OCO)

Primary order plus at least one of `tp_order` / `sl_order`. TP/SL activate after the primary fills; one cancels the other.

```json
{
  "symbol": "BTC-USD",
  "side": "buy",
  "type": "limit",
  "size": "0.1",
  "price": "50000",
  "tp_order": { "type": "take_profit", "size": "0.1", "stop_price": "55000" },
  "sl_order": { "type": "stop", "size": "0.1", "stop_price": "48000" }
}
```

TP/SL sub-orders also accept `price`, `time_in_force`, `working_type`, `post_only`, `price_protect`.

## TWAP

- `POST /v2/algo/twap` — create:

  ```json
  {
    "symbol": "BTC-USD",
    "side": "BUY",
    "total_size": "1.0",
    "duration_sec": 3600,
    "limit_price": "50000",
    "reduce_only": false,
    "randomize": true
  }
  ```

  `side` is uppercase here (`"BUY"` | `"SELL"`) - the TWAP endpoints are the **only** place side is uppercase; everywhere else it is lowercase. `duration_sec`: 300-86400. `limit_price`, `reduce_only`, `randomize` optional. Max 20 concurrent TWAPs per account; if creation fails because the limit is reached, list active TWAPs and ask the user which to cancel or wait for.

- `GET /v2/algo/twap?status=active|all|<status>` — list
- `GET /v2/algo/twap/{id}` — get one
- `DELETE /v2/algo/twap/{id}` — cancel (transitions to `"cancelling"`)

After a TWAP cancel request, poll `GET /v2/algo/twap/{id}` every few seconds until the status is no longer active or `cancelling`. Report the observed final status instead of assuming cancellation completed instantly.

## Leverage & Margin

- `POST /v2/leverage` — `{ "symbol": "BTC-USD", "leverage": 10 }` (integer 1–125; affects **new** positions only). Response: `{ "leverage", "maxNotionalValue", "symbol" }`.
- `POST /v2/marginMode` — `{ "symbol": "BTC-USD", "marginMode": "cross" | "isolated" }`. Cannot change while a position is open on the symbol.
- `POST /v2/isoMargin` — `{ "symbol": "BTC-USD", "amount": "100", "modify_type": "add" | "remove" }` — adjust isolated margin on an open position.

## Order Statuses

| Status | Meaning |
|--------|---------|
| `pending` | Submitted, not yet acknowledged |
| `open` | Active on the book |
| `filled` | Fully executed |
| `canceled` | Canceled by user or system |
| `untriggered` | Stop/TP waiting for trigger |
| `rejected` | Rejected by matching engine |
| `expired` | Expired (e.g. FOK not filled) |

Order creation is asynchronous - a `201` means accepted, not filled. To confirm execution, poll `GET /v2/order` (by `client_order_id`), `GET /v2/openOrders`, or `GET /v2/history/fill`.

## Error handling

Error bodies are JSON with a message field, e.g. an unauthenticated request returns:

```json
{ "error": "authentication required or provide vault_id, account_id, or blockchain_address" }
```

- `400` - validation error; read the message, fix the request (often tick/step size, missing required field, invalid TWAP duration, or too many active TWAPs).
- `401` - auth failure; stop and ask the user to re-authenticate. Do not retry.
- `403` - often Cloudflare blocking the User-Agent; confirm a custom `User-Agent` is set on the request.
- `404` - first check the base URL, path prefix, and `User-Agent`. Do not invent replacement paths.
- `429` - rate limited; use bounded exponential backoff and reduce polling frequency. If exact reset headers are present, honor them; otherwise wait before retrying.
- `5xx` or network failure on read requests - retry with bounded backoff, then report the service issue if it persists.
- `5xx`, timeout, or connection reset after a mutating request - treat the outcome as **unknown**. Reconcile with `GET /v2/order`, `GET /v2/openOrders`, and history endpoints before resubmitting. Prefer supplying `client_order_id` on every create so duplicates can be detected.
