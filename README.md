# Strike Finance — Hermes Agent Skill

The official [Hermes Agent](https://hermes.nousresearch.com) skill for [Strike Finance](https://strikefinance.org), a perpetual futures exchange. It teaches the agent to operate the Strike REST API directly:

- **Market data** — live prices, funding rates, orderbook depth, candlesticks, open interest
- **Account** — balances, portfolio, open/closed positions, order & fill history
- **Trading** — market/limit/stop orders, brackets (TP/SL), TWAP, leverage & margin control
- **Copy trading** — rank every trader on the exchange via the public leaderboard, vet their track record, and mirror their positions sized to your own capital

Market data, trader statistics, and public account lookups by `account_id`, `vault_id`, or `blockchain_address` are public. Your own account queries and all trading actions are authenticated with an Ed25519 API wallet you create in minutes (steps 3–5 below).

## Contents

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Entry point — base URLs, credentials, Ed25519 request signing, operating rules |
| [references/market-data.md](references/market-data.md) | Public endpoints: prices, depth, trades, klines, open interest |
| [references/account.md](references/account.md) | Account, balances, positions, history (read-only) |
| [references/trading.md](references/trading.md) | Create/cancel/replace orders, brackets, TWAP, leverage, margin |
| [references/copy-trading.md](references/copy-trading.md) | Leaderboard, live positions feed, trader evaluation & mirroring workflow |
| [references/calculations.md](references/calculations.md) | PnL, margin, and liquidation-price formulas |

Use [SKILL.md](SKILL.md) as the agent-facing source of truth for base URL routing, signing, and operating rules; the reference files hold endpoint details.

## Setup from scratch

### 1. Install Hermes

Follow the install instructions at [hermes.nousresearch.com](https://hermes.nousresearch.com), then verify:

```bash
hermes --version
```

### 2. Install this skill

```bash
git clone https://github.com/strike-finance/strike-finance-hermes-skill ~/.hermes/skills/strike-finance
```

### 3. Generate an API wallet keypair

Generate an Ed25519 keypair in bash (requires `openssl` and `xxd`):

```bash
openssl genpkey -algorithm ed25519 -out api-wallet.pem
chmod 600 api-wallet.pem

# private key seed (64 hex chars)
openssl pkey -in api-wallet.pem -outform DER | tail -c 32 | xxd -p -c 64

# public key (64 hex chars)
openssl pkey -in api-wallet.pem -pubout -outform DER | tail -c 32 | xxd -p -c 64
```

Keep the private key secret — anyone holding it can trade on your account.

### 4. Register the public key

Go to [app.strikefinance.org/api-keys](https://app.strikefinance.org/api-keys), connect your wallet, and register the **public key** from step 3 as a new API key.

### 5. Configure the agent

Store the Strike credentials in Hermes' env file so they are available to both the Hermes CLI and Hermes Gateway:

```bash
cat >> ~/.hermes/.env <<'EOF'
STRIKE_ENV=mainnet
STRIKE_API_WALLET_PRIVATE_KEY=<private key seed hex from step 3>
STRIKE_API_WALLET_PUBLIC_KEY=<public key hex from step 3>
EOF
```

Set `STRIKE_ENV=testnet` to practice against the testnet first — same API, no real funds.

If Hermes Gateway runs as a service, restart it after changing the env file:

```bash
hermes gateway restart
```

### 6. Verify

Ask Hermes:

> What's the current BTC-USD mark price on Strike?

This works without credentials — it confirms the skill is installed. Then verify authentication:

> Show my Strike account balance.

If both answer with live data, you're set. Market data, the leaderboard, and public account lookups work without credentials; your own account queries and trading actions require steps 3–5.

## Example prompts

**Market data** (no credentials needed)

> What's the BTC-USD funding rate on Strike?

> Show me the ETH-USD orderbook — is there a big wall near the price?

> Plot the last 24 hours of SOL-USD hourly candles.

**Account & positions**

> Show my open positions and their liquidation prices.

> How much can I withdraw right now?

> What did I pay in funding this week?

**Trading**

> Buy 0.1 BTC-USD at market with 5x leverage, then set a stop loss at −5%.

> Place a limit sell on my ETH position at 4200 with a take profit and stop loss bracket.

> Cancel all my open BTC-USD orders.

**Copy trading**

> Who are the best traders on Strike over the last 30 days? Filter out anyone with fewer than 100 trades.

> Evaluate account 019d4d40-0d94-783e-b102-dfdc892366f6 — win rate, drawdown, what they're holding now.

> Copy that trader's BTC position, scaled to 10% of my account, and keep mirroring their changes.

The agent always states the exact order (symbol, side, size, price, leverage) and asks for confirmation before anything is placed.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `403` (Cloudflare error 1010) or unexpected `404` on any endpoint — including public ones | Default HTTP client User-Agent (e.g. `Python-urllib`) blocked by Cloudflare | Send a custom `User-Agent` header on every request (the skill's examples already do) |
| `401 Unauthorized` | Key not registered, wrong key, or clock skew | Re-check step 4; ensure the public key matches the private key and the system clock is accurate (timestamp is validated) |
| `404` on a path that looks right | Wrong base, version prefix, or blocked default User-Agent | Market data is under `/price/v2/...`, account/trading under `/v2/...`, statistics under `/stat/v1/...`; there is no `/api/v1/...` API — see [SKILL.md](SKILL.md) |
| `ModuleNotFoundError: nacl` | `pynacl` not installed | `pip install pynacl` |
| Private key rejected at signing | Wrong format | Use the 64-char raw seed hex from step 3, or the first 64 chars of a 128-char seed+public-key value. PEM, SSH, and DER blobs are not supported as env var values |
| Account queries return someone else's data | `account_id`, `vault_id`, or `blockchain_address` selects a public account lookup | Omit those selector params to query your own authenticated account |

## License

[MIT](LICENSE)

## Related

- [Strike Finance API docs](https://docs.strikefinance.org)
- [strike-finance-skills](https://github.com/strike-finance/strike-finance-skills) — coding-assistant skills this skill is derived from
