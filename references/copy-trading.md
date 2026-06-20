# Strike Finance — Copy Trading (finding & mirroring top traders)

Strike exposes every trader's activity publicly. Three facts make copy trading possible without any special access:

1. A public **leaderboard** reports every account's performance statistics (PnL, win rate, drawdown, Sharpe ratio) over selectable time ranges. The response is not pre-sorted.
2. A statistics feed lists **every open position on the exchange**, each tagged with its owner's `account_id`.
3. The account read endpoints become **public for any account** when you pass that account's `account_id`, `vault_id`, or `blockchain_address` as a query param — no auth headers required.

Use these to discover the best-performing traders, evaluate their track record, read their live positions, and mirror them on your own account.

Base: `https://api.strikefinance.org` (mainnet) or `https://api-v2-testnet.strikefinance.org` (testnet). The statistics endpoints in this file are served under `{base}/stat` and need **no auth** — but still send a custom `User-Agent` header (see SKILL.md); Cloudflare blocks default client user agents, surfacing as `403` or an unexpected `404`.

## Discover traders

### GET /stat/v1/stats/leaderboard — Account statistics

Query: `time_range` — one of `24h`, `7d`, `30d`, `all_time` (default `all_time`). Invalid values return `400` with `{"error":"invalid time_range (use 24h, 7d, 30d, all_time)"}`.

Returns `{ "data_notes": [...], "entries": [...] }` - one entry per account active in the window (the full list, 1000+ entries for `all_time`; there is no pagination, sorting, or limit parameter). **Entries are not sorted**; always filter and sort client-side before calling anyone a top trader.

```json
{
  "data_notes": [],
  "entries": [
    {
      "account_id": "019d4d40-0d94-783e-b102-dfdc892366f6",
      "blockchain_address": "0x0367b3089b59d56f42b8a69d33a44a46373fb1fc",
      "nickname": "",
      "ada_handle": "",
      "avatar_url": "",
      "equity": "18452.103374559212000000",
      "wallet_balance": "18254.884430311124500000",
      "deposits": "18076.506500000000000000",
      "withdrawals": "0",
      "realized_pnl": "1665.410407956813984920",
      "unrealized_pnl": "-289.973578983240000000",
      "total_pnl": "1375.436828973573984920",
      "volume": "805916.368544000000000000",
      "total_trades": 938,
      "win_rate_pct": "49.0141",
      "max_drawdown_pct": "42.9547",
      "sharpe_ratio": "2.5689",
      "funding_payments": "-471.827298331802032971",
      "bots": { "grid_bot_volume": "0", "total_bot_volume": "0" },
      "vault_id": "",
      "vault_name": "",
      "vault_deposits": "0",
      "vault_withdrawals": "0",
      "vault_inflows": "0",
      "vault_outflows": "0"
    }
  ]
}
```

Field notes:

- All numeric values are strings except `total_trades` (a JSON number). `sharpe_ratio` and `win_rate_pct` are `null` for accounts with no closed trades.
- `total_pnl = realized_pnl + unrealized_pnl` over the selected window; `max_drawdown_pct` and `sharpe_ratio` are computed over the same window.
- `data_notes` carries dataset caveats or aggregation notes; surface it to the user when non-empty.
- **Skip non-trader rows.** Entries with `account_id` exactly `commission` or `credit_facility` are system accounts. Entries are vault rows when `account_id` starts with `vault_` or `vault_id`/`vault_name` is populated; they usually have no `blockchain_address`. Unless the user wants to evaluate vaults, skip them. If evaluating a vault, pass `vault_id` instead of `account_id` to the per-account endpoints.
- `nickname` and `ada_handle` are optional public profile fields, often empty.

### Identify the best wallets

Don't rank by `total_pnl` alone — a large account can post a big absolute PnL on mediocre returns. Build a shortlist:

1. Fetch the leaderboard for `30d` (or the user's preferred window) **and** `all_time`.
2. Filter out system accounts and, unless requested, vault rows. Apply minimum-quality gates, e.g. `total_trades >= 50` (sample size), `equity` large enough to be meaningful, and `max_drawdown_pct` within the user's risk tolerance.
3. Rank by return on equity (`total_pnl / equity`, guarding against zero or missing equity) or `sharpe_ratio`; use `win_rate_pct`, `volume`, and lower drawdown as tie-breakers.
4. Prefer accounts that rank well in **both** windows — consistency beats one lucky streak.
5. Deep-dive the finalists with the per-account reads below (`portfolio`, `closedPositions`, `history/fill`) before copying anything.

### GET /stat/v1/stats/live-positions — All open positions, exchange-wide

Served by the statistics service under `{base}/stat` (note: **not** `/v2`). No auth.

Query (optional): `symbol` — filter to one market (e.g. `BTC-USD`).

Returns `{ "positions": [ ... ] }`. There is **no `side` field** — direction is the sign of `size` (positive = long, negative = short).

```json
{
  "positions": [
    {
      "id": 25080,
      "create_timestamp": 1781172628064,
      "account_id": "019d06a7-bcfb-79a9-857e-cd54172ba144",
      "blockchain_address": "0x6139192a58152932e6f8052ef0de2ad197fb1937",
      "vault_id": "",
      "symbol": "BTC-USD",
      "margin_mode": "cross",
      "leverage": 10,
      "size": "0.468430000000000000",
      "entry_price": "62715.749996790000000000",
      "mark_price": "63170.76890154",
      "margin": "2959.10832765483822000000000000",
      "isolated_margin": "0.000000000000000000",
      "cross_balance": "23211.514395240285730000",
      "accumulated_funding_fees": "...",
      "liquidation_price": "..."
    }
  ]
}
```

Use this to find active accounts (`account_id`), see what they hold, their entry vs. mark price, leverage, and liquidation price.

The two discovery endpoints complement each other: the leaderboard tells you **who performs well**; live-positions tells you **what they hold right now**. Cross-reference them by `account_id`.

## Read a specific trader (public via account selector)

Pass `account_id={id}` (the value from the leaderboard or `live-positions`) to the read endpoints from [account.md](account.md) — they return that trader's data with **no auth headers**. `vault_id` (for vaults) and `blockchain_address` work the same way. Response shapes are identical to your own account's.

| Endpoint | What it tells you |
|----------|-------------------|
| `GET /v2/account?account_id={id}` | their blockchain address and margin/leverage config |
| `GET /v2/portfolio?account_id={id}` | account value, all-time & realized PnL, volume, fee tier |
| `GET /v2/balances?account_id={id}` | wallet/margin balance — the denominator for proportional sizing |
| `GET /v2/positions?account_id={id}` | their current open positions |
| `GET /v2/openOrders?account_id={id}` | their resting (unfilled) orders |
| `GET /v2/closedPositions?account_id={id}` | realized trade history — their track record |
| `GET /v2/history/order?account_id={id}` | full order history |
| `GET /v2/history/fill?account_id={id}` | executions: entry/exit price, size, realized PnL |

These are strictly read-only. You can observe another account but cannot cancel, modify, or place orders on it — only your own credentials can act, and only on your own account.

## Copy-trading workflow

1. **Pick target(s).** Either the user names an `account_id`/address, or build a shortlist from the leaderboard (see *Identify the best wallets* above), optionally cross-checking `live-positions` for current exposure.
2. **Evaluate before copying.** Pull `GET /v2/portfolio?account_id={target}` (account value, all-time/realized PnL) plus `closedPositions` and `history/fill` to judge their track record. Don't copy blindly.
3. **Read current positions.** `GET /v2/positions?account_id={target}` for live exposure, and `openOrders` for pending intent.
4. **Size proportionally — never copy raw size.** Scale to your own capital:
   - `target_weight = target_position_notional / target_account_value` (notional = `size × mark_price`; account value from their `portfolio`/`balances`).
   - `own_size = target_weight × own_account_value / mark_price`.
   - Respect your own leverage and risk limits, and run the pre-trade risk check in [calculations.md](calculations.md).
5. **Confirm, then mirror.** Per operating rule 1, state each intended order (symbol, side derived from the sign of `size`, type, size, leverage) and get confirmation, then place it via [trading.md](trading.md). If matching their leverage/margin mode, set those first.
6. **Track and follow.** Poll the target's `positions` and recent `history/fill` at a sensible interval (≥ a few seconds). When they add, reduce, or close, mirror proportionally — again with confirmation. Use the `since_trade_id` forward cursor on `history/fill` to catch only new executions.

Cautions:
- **Lag & slippage** — you see fills after the fact; your entry prices will differ from theirs.
- **Different capital & leverage** — always rescale; never assume the same liquidation buffer.
- **One-way mirror** — you read their account but act only on your own.
