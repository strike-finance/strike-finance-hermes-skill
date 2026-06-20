---
name: strike-finance
description: Trade perpetual futures on Strike Finance — fetch live market data (prices, orderbook, klines, open interest, funding), query account balances, positions, and history, place, cancel, or replace orders, and copy-trade top traders discovered via the public leaderboard and live-positions feed. Use when the user asks to check prices, monitor positions, analyze markets, find top traders, copy a trader, or execute trades on Strike Finance.
version: "1.0.0"
license: MIT
compatibility: Hermes Agent. Python 3.10+ with pynacl for signed (account/trading) requests. Public market data and trader statistics need no credentials.
metadata:
  author: strike-finance
  hermes:
    tags: [trading, perpetual-futures, crypto, defi, copy-trading, leaderboard, market-data, strike-finance]
    category: finance
---

# Strike Finance

Strike Finance is a perpetual futures exchange. This skill lets you operate its REST API directly: read public market data, inspect the user's account, manage orders, and discover and copy top traders.

## Base URLs

| Environment | REST base | Public market data base |
|-------------|-----------|-------------------------|
| Mainnet | `https://api.strikefinance.org` | `https://api.strikefinance.org/price` |
| Testnet | `https://api-v2-testnet.strikefinance.org` | `https://api-v2-testnet.strikefinance.org/price` |

Symbols use the format `BTC-USD`, `ETH-USD`, etc. List all markets with `GET {market_data_base}/v2/exchangeInfo`.

Use this routing table before building any URL:

| Task | Base | Path prefix | Example |
|------|------|-------------|---------|
| Market data | `{market_data_base}` | `/v2/...` | `GET {market_data_base}/v2/markPrice?symbol=BTC-USD` |
| Account and trading | `{base}` | `/v2/...` | `GET {base}/v2/account` |
| Public statistics | `{base}` | `/stat/v1/...` | `GET {base}/stat/v1/stats/leaderboard?time_range=30d` |

Paths in this skill are appended to those bases exactly as written. Example: BTC mark price (public):

```bash
curl -H "User-Agent: strike-hermes-skill/1.0" \
  "https://api.strikefinance.org/price/v2/markPrice?symbol=BTC-USD"
```

**Always send a custom `User-Agent` header on every request — including public, unauthenticated ones.** The API sits behind Cloudflare, which blocks default HTTP-client user agents (e.g. `Python-urllib/3.x`, sometimes `curl/...`). The block usually surfaces as `403` (Cloudflare error code 1010) but can appear as an unexpected `404`. Use something like `strike-hermes-skill/1.0`.

Path version prefixes: market data, account, and trading endpoints are versioned `/v2/...`. Public statistics endpoints (leaderboard, live positions) live under the REST base at `{base}/stat/v1/...`; that `v1` is the version of the statistics service itself, and it serves current exchange data. There is no `/api/v1/...` API. If a request 404s, first check the `User-Agent` header above, then re-read the reference file; do not invent alternative paths.

## Credentials

Expect these environment variables (never print or log their values):

| Variable | Description |
|----------|-------------|
| `STRIKE_API_WALLET_PRIVATE_KEY` | Ed25519 private key hex. Accepts 64 hex chars (raw 32-byte seed) or 128 hex chars (64-byte seed + public-key value; use only the first 64 hex chars / 32 bytes as the seed). PEM, SSH, and DER blobs are not accepted as env var values. |
| `STRIKE_API_WALLET_PUBLIC_KEY` | Ed25519 public key, raw hex (64 chars) |
| `STRIKE_ENV` | `mainnet` or `testnet` (optional, default `mainnet`) |

Public market data endpoints need no credentials. If credentials are missing and the user asks for account or trading actions, direct them to the builder connect flow at https://docs.strikefinance.org to create an API wallet, then have them export the variables above.

If the user generated a PEM file, they must export the extracted 64-character seed hex, not the PEM file contents or DER bytes.

## Authentication (signed requests)

All account and trading endpoints require four headers, freshly computed per request:

| Header | Value |
|--------|-------|
| `X-API-Wallet-Public-Key` | public key, 64 hex chars |
| `X-API-Wallet-Signature` | Ed25519 signature, 128 hex chars |
| `X-API-Wallet-Timestamp` | Unix time in **seconds**, as a string |
| `X-API-Wallet-Nonce` | a fresh UUID v4 per request |

The signature is computed over this exact ASCII message:

```
{METHOD}:{PATH}:{TIMESTAMP}:{NONCE}:{BODY_HASH}
```

- `METHOD` — uppercase HTTP method (`GET`, `POST`, `DELETE`, ...)
- `PATH` — full request path **including the query string**, no host (e.g. `/v2/account`, `/v2/positions?symbol=BTC-USD`)
- `TIMESTAMP` / `NONCE` — same strings as in the headers
- `BODY_HASH` — SHA-256 hex digest of the raw JSON body string; for requests with no body (e.g. GET), hash the empty string `""` (i.e. `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`)

Sign the UTF-8 bytes of that message with the Ed25519 private key seed; hex-encode the 64-byte signature. If the private key env var contains a 128-char seed+public-key value, decode it and keep only the first 32 bytes for `SigningKey`. Send JSON bodies with `Content-Type: application/json`, and the body bytes must match what was hashed exactly.

Python example (requires `pynacl` — install with `pip install pynacl`):

```python
import hashlib, json, os, time, uuid
import urllib.request
from nacl.signing import SigningKey

BASES = {
    "mainnet": "https://api.strikefinance.org",
    "testnet": "https://api-v2-testnet.strikefinance.org",
}
ENV = os.getenv("STRIKE_ENV", "mainnet")
if ENV not in BASES:
    raise ValueError("STRIKE_ENV must be mainnet or testnet")
BASE = BASES[ENV]
PRIV = os.environ["STRIKE_API_WALLET_PRIVATE_KEY"]
PUB = os.environ["STRIKE_API_WALLET_PUBLIC_KEY"]

def signing_seed(private_key_hex: str) -> bytes:
    raw = bytes.fromhex(private_key_hex)
    if len(raw) not in (32, 64):
        raise ValueError("private key must be 32-byte seed hex or 64-byte seed+public-key hex")
    return raw[:32]

SIGNING_KEY = SigningKey(signing_seed(PRIV))

def request(method: str, path: str, body: dict | None = None, query: str = ""):
    # the signed path must include the query string, exactly as sent
    full_path = path + (f"?{query}" if query else "")
    body_str = json.dumps(body, separators=(",", ":")) if body is not None else ""
    ts = str(int(time.time()))
    nonce = str(uuid.uuid4())
    body_hash = hashlib.sha256(body_str.encode()).hexdigest()
    message = f"{method.upper()}:{full_path}:{ts}:{nonce}:{body_hash}"
    sig = SIGNING_KEY.sign(message.encode()).signature.hex()
    req = urllib.request.Request(
        BASE + full_path,
        data=body_str.encode() if body_str else None,
        method=method.upper(),
        headers={
            "Content-Type": "application/json",
            "User-Agent": "strike-hermes-skill/1.0",  # required: default Python-urllib UA is blocked by Cloudflare (403 error code 1010)
            "X-API-Wallet-Public-Key": PUB,
            "X-API-Wallet-Signature": sig,
            "X-API-Wallet-Timestamp": ts,
            "X-API-Wallet-Nonce": nonce,
        },
    )
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())
```

A `401 Unauthorized` means the credentials are invalid or expired — stop and tell the user to re-authenticate; do not retry.

## Capabilities

Read the reference file for the task at hand:

- **[references/market-data.md](references/market-data.md)** — public endpoints: prices, mark/index price, funding, orderbook depth, recent trades, 24h tickers, klines, open interest, exchange info. No auth.
- **[references/account.md](references/account.md)** — account info, balances, portfolio, open/closed positions, order/fill/funding/transaction history. Signed for the user's own account; public read-only lookup when `account_id`, `vault_id`, or `blockchain_address` is supplied.
- **[references/trading.md](references/trading.md)** — create/cancel/replace orders, batch operations, bracket (TP/SL) strategies, TWAP, leverage and margin settings. Signed requests.
- **[references/copy-trading.md](references/copy-trading.md)** — find and copy top traders: the public leaderboard (PnL, win rate, drawdown, Sharpe ratio per account), the exchange-wide live-positions feed, any account's positions and history by `account_id`, and a workflow to evaluate and mirror traders. Reads need no auth; mirroring uses your own signed orders.
- **[references/calculations.md](references/calculations.md)** — formulas: notional, unrealized PnL, margin, maintenance margin, liquidation price (cross & isolated), withdrawable balance, TP/SL price conversion.

## Operating rules

1. **Confirm before trading.** Before any order placement, cancellation, replacement, leverage, or margin change, state the exact action (symbol, side, type, size, price, leverage) and get explicit user confirmation, unless the current user request already contains precise, unambiguous executable instructions for that exact action.
2. **Never invent prices or balances.** Always fetch live data before quoting numbers or sizing orders.
3. **Prefer testnet** when the user is experimenting or hasn't specified an environment and the action is destructive.
4. **All numeric API values are strings** (`"0.1"`, `"50000"`); send them as strings, and parse responses accordingly. Some IDs can exceed JavaScript's safe integer range; `lastUpdateId` in depth responses can exceed 2^53, so treat it as a big integer.
5. **Risk checks.** Before placing an order, check `available_balance` (`GET /v2/account`) and warn the user if the order risks liquidation (use the formulas in [references/calculations.md](references/calculations.md)).
6. **No WebSockets.** Real-time streams exist but this skill uses REST polling; for monitoring, poll the relevant endpoint at a reasonable interval (≥ 2s; depth is server-cached for 5s).
7. **Never expose secrets.** Do not echo the private key or include it in any output, error message, or code you persist.
8. **Use only the endpoints documented in this skill.** Never guess paths. Public market data lives under `{market_data_base}/v2/...`; account and trading under `{base}/v2/...`; public statistics (leaderboard, live positions) under `{base}/stat/v1/...`. On a 404, confirm a custom `User-Agent` is set and re-check the path against the reference file before concluding the API changed.
9. **Do not blindly resubmit trading writes.** After a timeout, connection error, or `5xx` on an order, cancel, replace, leverage, or margin request, treat the outcome as unknown. Reconcile first with `GET /v2/order`, `GET /v2/openOrders`, or the relevant history endpoint, preferably using `client_order_id` or `order_id`.
