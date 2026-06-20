# Strike Finance — Public Market Data

Base: `{market_data_base}` = `https://api.strikefinance.org/price` (mainnet) or `https://api-v2-testnet.strikefinance.org/price` (testnet).

All endpoints are **public** — no auth headers. Still send a custom `User-Agent` on every request (see SKILL.md); Cloudflare blocks default client user agents, surfacing as `403` or an unexpected `404`. All paths below are appended to the base, e.g. `https://api.strikefinance.org/price/v2/ticker/price?symbol=BTC-USD`.

All prices/quantities are returned as strings. Timestamps are Unix milliseconds. Preserve large IDs, especially orderbook `lastUpdateId`, as strings or big integers in JavaScript/TypeScript clients.

## GET /v2/ticker/price — Latest Price

Query: `symbol` (optional; omit for all symbols).

```json
{ "symbol": "BTC-USD", "price": "62693.50", "time": 1781193945247 }
```

## GET /v2/markPrice — Mark Price / Funding

Query: `symbol` (optional; omit for all symbols).

```json
{
  "e": "markPriceUpdate",
  "s": "BTC-USD",
  "p": "62639.00",        // mark price
  "i": "62664.00",        // index price
  "r": "0.0001",          // current funding rate
  "T": 1704070800000,     // next funding time (ms)
  "E": 1781193945427
}
```

`GET /v2/premiumIndex` (same `symbol` param) returns the equivalent premium-index payload with `markPrice`, `indexPrice`, `estimatedSettlePrice`, `lastFundingRate`, `nextFundingTime`, `interestRate`, `time` fields — use whichever shape is more convenient.

## GET /v2/indexPrice — Index Price

Query: `symbol` (optional).

## GET /v2/ticker/24hr — 24h Statistics

Query: `symbol` (required). Returns 24h open/high/low/close, volume, quote volume, price change & percent.

## GET /v2/ticker/bookTicker — Best Bid/Ask

Query: `symbol` (optional; omit for all symbols).

## GET /v2/depth — Orderbook Depth

Query: `symbol` (required), `limit` (1–1000, default 20).

```json
{
  "lastUpdateId": 1234567890123456789,
  "E": 1700000000000,
  "T": 1700000000000,
  "bids": [["50000.00", "1.5"], ["49999.00", "2.0"]],
  "asks": [["50001.00", "0.8"], ["50002.00", "1.2"]]
}
```

- `bids` sorted highest first, `asks` lowest first; each entry is `[price, quantity]`.
- `lastUpdateId` is uint64 — can exceed 2^53, parse as big integer.
- Server-cached for 5 seconds (`X-Cache: HIT|MISS` response header) — don't poll faster.

## GET /v2/trades — Recent Trades

Query: `symbol` (required), `limit` (optional).

## GET /v2/klines — Candlesticks

Query:
- `symbol` (required)
- `interval` — `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `6h`, `8h`, `12h`, `1d`, `3d`, `1w`, `1M`
- `startTime`, `endTime` (ms, optional)
- `limit` (optional)

Each kline is a 12-element array (Binance-style ordering):

```json
[
  1781262000000,    // 0  open time (ms)
  "63782.00",       // 1  open
  "63782.00",       // 2  high
  "63680.2",        // 3  low
  "63680.2",        // 4  close
  "0.00094",        // 5  volume (base asset)
  1781265599999,    // 6  close time (ms)
  "59.859388",      // 7  quote volume
  1,                // 8  number of trades
  "0.00094",        // 9  taker buy base volume
  "59.859388",      // 10 taker buy quote volume
  "0"               // 11 unused, ignore
]
```

## GET /v2/openInterest — Open Interest

Query: `symbol` (required).

## GET /v2/exchangeInfo — Markets & Trading Rules

No params. Returns all markets with trading rules and filters (tick size, step size, min notional, leverage limits, and margin tiers). Use this to validate symbols, round prices/sizes before placing orders, and select the margin tier for liquidation estimates in [calculations.md](calculations.md).

## Errors

Validation failures return `400` with a code and message:

```json
{ "code": "INVALID_SYMBOL", "msg": "invalid symbol" }
{ "code": "INVALID_PARAMETER", "msg": "invalid interval" }
```

## Polling guidance

- Latest price / mark price: poll every 2–3 s at most.
- Depth: every 5 s (server cache interval).
- Klines: per interval close, or on demand.
