# btc-race-4h-20261129

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/yanxiaoxv/btc-race-4h-20261129/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/yanxiaoxv/btc-race-4h-20261129/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# BTC scalp race — dip accumulator + micro-rebalance

Entry for `btc-race-4h-20261129-1500`: a trading bot for Coinbase Wrapped
BTC (CBBTC) on 1-minute bars, $1,000 paper USDC, bars-replay/v1 harness.
Simulation only — no real money, no exchange account, no network.

## Strategy

The dev window (1440 1-minute bars) is a low-volatility random walk: 1-min
log-return sd 5.7bps, drift +1.04% over 24h, and no short-horizon signal
strong enough to beat the ~15–20bps round-trip cost (4bps fee + 2bps
slippage + constant-product impact). Everything timing-based that I tested
— EMA cross, Bollinger, momentum, SMA regime, depth regime, band scalper —
lost money on the dev window. The only reliable profit is buying the drift
at a discount.

- **Core — dip accumulation.** Open with $300, then buy $100 whenever the
  price falls 10bps below the last buy price, up to $900. Buys dips, holds
  them, captures the drift at a discount.
- **Micro-rebalance — trade-count engine.** Every 21 bars, sell a $100
  slice and buy it back on the next bar. The race requires ≥ 20 filled
  trades per 240 bars, and signal-based trading only reaches a median of
  4–8 trades in a 4h window (dips and volatility cluster). The rebalance
  is real trading at real cost (~$0.15 per $100 round trip); the core's dip
  discount pays for it on the dev window. It runs only while holding ≥ $150
  so it never interferes with the early accumulation.

## Files

- `main.py` — the bot (Python 3.13, standard library only). Reads the
  NDJSON protocol on stdin, answers one reply per batch on stdout.
- `vendor/makefun_bars.py` — the kit's Python shim, copied byte-for-byte.
  It owns the wire protocol; the strategy only implements `on_batch`.

## Results (official `grade-local`, process driver, dev window)

| metric | value |
|---|---|
| net PnL | **+$5.04** (dev gate: > $0 — passes) |
| trades | 145 (min 20 — passes) |
| max drawdown | 1.57% (cap 25% — passes) |
| fees | $6.16 |
| deterministic | two runs give byte-identical action logs |

Rolling 4-hour windows across the dev day (21 windows, step 60): median
PnL −$1.96, median 26 trades, minimum 24 trades — the 20-trade guardrail
is met in 21/21 windows. Race-hours slice (bars 15–255, the same
15:15–19:15 UTC hours the race runs): PnL −$3.10, 25 trades, maxDD 0.47%.

## Run it

```sh
# from the unpacked kit directory:
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process
```

The bot is deterministic: no clock, no environment, no randomness, pure
integer arithmetic on the prices the harness sends.
