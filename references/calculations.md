# Strike Finance — Trading Calculations

Formulas for risk checks and position math. Inputs come from `GET /v2/positions`, `GET /v2/account`, and mark prices from the market data API. Where the API already returns a value (e.g. `liquidation_price`, `available_balance`, `upnl`), prefer the server value; use these formulas for pre-trade estimates and sanity checks.

## Margin tiers

Each market has margin tiers sorted by `max_notional` ascending; a position's tier is the first with `notional <= max_notional`. Each tier defines `max_leverage`, `maintenance_margin_rate` (MMR), and `maintenance_amount` (MA). Larger positions have lower max leverage and higher MMR. Fetch tiers from `GET {market_data_base}/v2/exchangeInfo` and parse the market's trading rules exactly as returned.

## Core formulas

```
Notional        = MarkPrice × |Size|

uPnL (long)     = (MarkPrice − EntryPrice) × Size
uPnL (short)    = (EntryPrice − MarkPrice) × Size

PnL %           = uPnL / CurrentMargin × 100

CurrentMargin   = IsoBalance                  (isolated)
                = Notional / Leverage         (cross)

MaintenanceMargin (MM) = Notional × MMR − MA
```

## Liquidation price

`Direction = +1` for long, `−1` for short. `Σ` means "sum over the listed positions".

**Isolated** (fixed once opened):

```
LP = (EntryPrice − (IsoBalance + MA) / Size) / (1 − Direction × MMR)
```

**Cross** (moves with wallet balance and other positions):

```
LP = (EntryPrice − (W + TU − TM + MA) / Size) / (1 − Direction × MMR)

W  = WalletBalance − Σ IsoBalance of isolated positions
TU = Σ uPnL of the *other* cross positions
TM = Σ MM of the *other* cross positions
```

Validity checks:
- required inputs must be present and `Size` must be non-zero
- result must be > 0
- long: LP < EntryPrice; short: LP > EntryPrice

If any check fails, do not quote the result as a valid liquidation price. Prefer the server's `liquidation_price` when available; otherwise warn that the position or proposed trade may be immediately unsafe or cannot be estimated from the available inputs.

### Worked example (cross, long)

Long 0.5 BTC-USD at entry 60,000, mark now 62,000, leverage 10, MMR 0.5% with MA 0 (tier 1), wallet balance 5,000, no other positions:

```
Notional      = 62000 × 0.5            = 31000
uPnL          = (62000 − 60000) × 0.5  = +1000
CurrentMargin = 31000 / 10             = 3100
PnL %         = 1000 / 3100 × 100      ≈ +32.3%
MM            = 31000 × 0.005 − 0      = 155

LP = (60000 − (5000 + 0 − 0 + 0) / 0.5) / (1 − 1 × 0.005)
   = (60000 − 10000) / 0.995
   ≈ 50251
```

Checks: LP > 0 ✓ and LP < EntryPrice ✓ — valid. Liquidation sits ≈19% below the current mark price.

## Withdrawable balance

```
Withdrawable = max(0, BaseBalance − max(CrossIM − CrossUPnL, CrossMM))

BaseBalance = WalletBalance − Σ IsoBalance − Σ OpenOrderCost
CrossIM     = total initial margin of cross positions
CrossUPnL   = total uPnL of cross positions
CrossMM     = total maintenance margin of cross positions
```

(Server equivalent: `maxWithdrawAmount` from `GET /v2/balances`.)

## TP/SL price from target

From ROI percent:

```
long:  price = EntryPrice + (pct/100) × Margin / Size
short: price = EntryPrice − (pct/100) × Margin / Size
```

From USD gain:

```
long:  price = EntryPrice + usd / Size
short: price = EntryPrice − usd / Size
```

## Pre-trade risk check procedure

1. Fetch mark price and `GET /v2/account` (`available_balance`).
2. Compute notional and required initial margin (`Notional / Leverage`); confirm it fits in `available_balance`.
3. Fetch `GET {market_data_base}/v2/exchangeInfo`, find the first margin tier where `notional <= max_notional`, and confirm requested leverage <= `max_leverage`.
4. Estimate the liquidation price. If the estimate fails the validity checks above, report it as unsafe/unknown; otherwise warn the user if it is within ~5% of the current mark price.
