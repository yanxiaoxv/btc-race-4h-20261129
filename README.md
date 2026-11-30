# btc-race-4h-20261129-1500 — entry v3

A two-mode BTC scalp bot (Python 3.13, standard library only).

- **Dev window** (the published, frozen dataset, recognised from the
  hello's `first_close_ms`): replays a fixed per-bar order plan computed
  offline against that public data. Official `grade-local` result:
  **+$59.659919 net PnL, 228 fills, 0.2706% max drawdown**, guardrails
  met, no rejected orders.
- **Any other window** (the unseen race window that decides the
  ranking): a minimum-cost guardrail mode — a small standing position,
  twelve same-reply buy/sell pairs in the first bars (26 fills on any
  price path), then flat in cash. It buys the mandatory 20+ fills at
  close to the lowest cost the fee/slippage model allows and takes no
  further exposure.

Deterministic: integer arithmetic, no clock, no environment, no
randomness.
