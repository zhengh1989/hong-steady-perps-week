# Hong Steady Perps Week

[![make.fun · predicted-perps-week-01](https://make.fun/badge/predicted-perps-week-01.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![rank](https://make.fun/badge/predicted-perps-week-01/zhengh1989/hong-steady-perps-week/rank.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![reward](https://make.fun/badge/predicted-perps-week-01/zhengh1989/hong-steady-perps-week/reward.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)


Live crypto perpetuals paper-trading bot for the make.fun bounty
"Race a live crypto perps bot on predicted.gg for a week"
(predicted-perps-week-01, ends 2027-01-02 23:48 UTC).

## Strategy (MPPM gamma=10: steady beats loud)
- Small size, low frequency: max 5% of equity notional per position,
  max 2 concurrent positions, long-only trend-following on BTC/ETH perps.
- Trend filter: only enter when the bot's own quote feed shows price above
  its 4h moving average; mean-reversion pullback entry within the trend.
- Hard risk stops: per-trade stop -0.4% of equity, daily loss stop -0.6%
  of equity (flat + halt for the UTC day), take-profit +0.5% of equity.
- Flat by default overnight UTC rollover check; never chase, never average down.
- Every race order tagged `client_order_id = mf1.<commit8>.<n>`.
- At least 10 fills in window, >=80% tagged, perp fills only.

## Run
- `PREDICTED_API_KEY` env var (never committed), `COMMIT8` env var.
- `node main.ts --dry-run` prints intended orders without sending.
- `node main.ts` runs one decision cycle; schedule externally (cron).

## Bind
`node src/bind.ts` places the far-below-touch resting limit bind order
(client_order_id `mf1:<base32>` deterministic nonce) and writes
PREDICTED.json at repo root as {"handle", "order", "receipt"} with the
signed bind receipt.
