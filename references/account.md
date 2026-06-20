# Strike Finance — Account, Positions & History

Base: `https://api.strikefinance.org` (mainnet) or `https://api-v2-testnet.strikefinance.org` (testnet).

These endpoints are read-only; none of them mutate state. Use the signed auth headers from [SKILL.md](../SKILL.md) when reading the user's own account without selectors. To read a public account for copy trading, omit auth and pass `account_id`, `vault_id`, or `blockchain_address` as a query param; if both auth and a selector are present, the selector chooses the queried account. Calling without auth and without one of those params returns `401` `{"error":"authentication required or provide vault_id, account_id, or blockchain_address"}`.

## GET /v2/account — Account Info

Query (optional): `account_id`, `vault_id`, `blockchain_address` (all unauthenticated reads). Without any, returns the authenticated account.

```json
{
  "account_id": "acc_abc123",
  "blockchain": "ethereum",
  "blockchain_address": "0x...",
  "wallet_balance": "10000.00",
  "available_balance": "7500.00",
  "unrealized_pnl": "-250.00",
  "margin_balance": "9750.00",
  "total_margin": "2500.00",
  "position_initial_margin": "2000.00",
  "maintenance_margin": "500.00",
  "symbol_settings": {
    "BTCUSD": { "margin_mode": "cross", "leverage": 10, "allow_pre_trade": true }
  }
}
```

Key fields: `available_balance` = funds free for new positions/withdrawals; `margin_balance` = `wallet_balance + unrealized_pnl`.

## GET /v2/balances — Balance Breakdown

Query (optional): `account_id`, `vault_id`, `blockchain_address`.

Returns `walletBalance`, `unrealizedPnl`, `marginBalance`, `maintMargin`, `initialMargin`, `positionInitialMargin`, `openOrderInitialMargin`, `crossWalletBalance`, `crossUnPnl`, `availableBalance`, `maxWithdrawAmount`, `marginAvailable` (bool), `updateTime` (ms).

## GET /v2/portfolio — Portfolio Summary

Query (optional): `account_id`, `vault_id`, `blockchain_address`.

Returns:
- `account` — `accountValue`, `positionValue`, `availableBalance`, `allTimePnl`, `realizedPnl`, `unrealizedPnl`, `allTimeVolume`
- `volume`, `fees` — current fee-tier period
- `history` — array of `[timestamp, accountValue, realizedPnl, unrealizedPnl]`
- `feeTier` (number), `feeTiers` — `{ tier, makerFee, takerFee, volumeThreshold }[]`
- `feeDiscountRate`, `isTradingEnabled`

## GET /v2/positions — Open Positions

Query (optional): `symbol`, `position_id` (requires `symbol`), `account_id`, `vault_id`, `blockchain_address`.

```json
{
  "positions": [
    {
      "symbol": "BTC-USD",
      "PositionID": "...",
      "Side": "long",
      "Size": "0.5",
      "EntryPrice": "50000.00",
      "MarginMode": "cross",
      "Leverage": 10,
      "IsolatedMargin": "0",
      "upnl": "250.00",
      "maintenance_margin": "100.00",
      "bankruptcy_price": "45000.00",
      "liquidation_price": "45500.00"
    }
  ],
  "count": 1
}
```

Note the mixed field casing (`symbol` and `liquidation_price` alongside `PositionID`, `Side`, `upnl`) — this is the actual response shape, not a documentation error. Parse field names exactly as shown.

## GET /v2/closedPositions — Closed Positions

Query (optional): `symbol`, `startTime`, `endTime` (ms), `limit` (default 100, max 1000), `account_id`, `vault_id`, `blockchain_address`. Fields: `symbol`, `position_id`, `side`, `size`, `entry_price`, `exit_price`, `realized_pnl`, `margin_mode`, `leverage`, `opened_at`, `closed_at`.

## GET /v2/openOrders — Open Orders

Query (optional): `symbol`, `account_id`, `vault_id`, `blockchain_address`.

```json
{
  "count": 1,
  "orders": [
    {
      "ID": 895169121,
      "ClientOrderID": "my-ref-1",
      "AccountID": "019d06a7-bcfb-79a9-857e-cd54172ba144",
      "Symbol": "XRP-USD",
      "Side": "buy",
      "Status": "open",
      "Type": "limit",
      "TimeInForce": "GTC",
      "WorkingType": "none",
      "Size": "1611.7",
      "Filled": "0",
      "Price": "1.1297",
      "StopPrice": "0",
      "BoundPrice": "0",
      "PostOnly": true,
      "ReduceOnly": false,
      "ClosePosition": false,
      "PriceProtect": false,
      "CloseReason": "",
      "OriginType": "",
      "AutoCloseType": "",
      "CreateTimestamp": 1781271196027,
      "EntryTimestamp": 1781271196074,
      "EventTimestamp": 1781271196075
    }
  ]
}
```

Like `positions`, order objects use PascalCase field names - parse exactly as shown. Timestamps are ms. Preserve IDs and timestamps as strings or big integers in JavaScript/TypeScript clients when precision matters.

## GET /v2/history/order — Order History

Query (all optional): `symbol`, `status`, `order_id`, `startTime`, `endTime` (ms), `limit` (default 100, max 500), `fromOrderID` (pagination cursor - returns orders with ID below this), `source` (e.g. `"twap"`), `account_id`, `vault_id`, `blockchain_address`.

## GET /v2/history/fill — Fill History

Query (all optional): `symbol`, `order_id`, `startTime`, `endTime`, `limit` (default 500, max 1000), `fromId` (backward cursor), `since_trade_id` (forward cursor - **mutually exclusive with `fromId`**), `source`, `account_id`, `vault_id`, `blockchain_address`.

```json
{
  "id": "...",
  "order_id": "...",
  "symbol": "BTC-USD",
  "side": "buy",
  "price": "50000.00",
  "qty": "0.1",
  "quote_qty": "5000.00",
  "commission": "2.50",
  "commission_asset": "USD",
  "realized_pnl": "0.00",
  "is_maker": true,
  "time": 1700000000000,
  "auto_close_type": null
}
```

`auto_close_type` is non-null for forced closes: `liquidation`, `adl`, `bankrupt`, `if_transfer`.

## GET /v2/history/funding — Funding History

Query (optional): `symbol`, `startTime`, `endTime`, `limit`, `fromId`, `account_id`, `vault_id`, `blockchain_address`. Fields: `id`, `symbol`, `income` (positive = received, negative = paid), `asset`, `time`.

## GET /v2/history/transaction — Deposit/Withdraw History

Query (optional): `type` (`deposit` | `withdraw`), `limit`, `fromId`, `account_id`, `vault_id`, `blockchain_address`.

Types: `deposit`, `withdraw`, `fee`, `realized_pnl`, `liquidation`.
Statuses: `pending`, `completed`, `pending_settlement`, `settled`, `failed`, `cancelled`.

## Pagination

All history endpoints are cursor-paginated. Repeat with the last ID from each page until an empty page is returned.

| Cursor | Direction | Available on | Notes |
|--------|-----------|--------------|-------|
| `fromOrderID` | backward (older) | `history/order` | returns orders with ID below the cursor |
| `fromId` | backward (older) | `history/fill`, `history/funding`, `history/transaction` | mutually exclusive with `since_trade_id` |
| `since_trade_id` | forward (newer) | `history/fill` only | use to tail new fills (e.g. when tracking a copied trader) |
