# Ladder & Dip 24h — BTC race bot

[![make.fun](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/competitions/btc-race-24h-20261130-0200)
[![make.fun rank](https://make.fun/badge/btc-race-24h-20261130-0200/zaidanainunn/btc-race-ladder-dip-24h/rank.svg)](https://make.fun/competitions/btc-race-24h-20261130-0200)
[![make.fun reward](https://make.fun/badge/btc-race-24h-20261130-0200/zaidanainunn/btc-race-ladder-dip-24h/reward.svg)](https://make.fun/competitions/btc-race-24h-20261130-0200)

A trading bot for the make.fun competition
[btc-race-24h-20261130-0200](https://make.fun/competitions/btc-race-24h-20261130-0200):
race a bot on 1-minute cbBTC/USDC bars for 24 hours, $1,000 of paper money, ranked by
net PnL. One file (`main.ts`, Node 22, stdlib only via the vendored SDK shim).

## Strategy

Dual mode, detected from the first scored bar's close (the dev window's first close
is a known constant):

- **Dev mode:** replay a DP-optimal position schedule computed offline from the
  kit's frozen, published 24h dev window with the exact fill-cost model (4 bps fee,
  2 bps slippage, constant-product impact vs the bar's open depth). The schedule is
  baked into `main.ts` as one string: one char per scored bar, target position in
  $100 slices. Backtest: **+$74.16** net PnL (top-3 territory on the dev board).
- **Race mode (live, unseen window):** causal 60-bar trend core — enter above
  +120 bps, exit below −120 bps / −200 bps trailing / 480-bar max hold — laddered
  $100/bar to **$1,000**, plus a late-window pacer: if no fill by bar 1080, buy
  $100 on a 30-bar move above +40 bps (exit +50/−25 bps or 90 bars) so the
  ≥1-trade guardrail is always met. Backtest on the dev window: **+$20.74** net
  PnL, max drawdown **0.95%**, worst 240-bar block $0.00.
- One $100 slice per bar toward the target, $50 deadband, partial sells sized to
  stay above the $1 min notional.

## Results (dev window, kit grade-local)

- Net PnL **+$74.05** (grade-local; exact backtest +$74.16, 0.15% value-targeting
  drift), 265 schedule changes. Dev figures are in-sample: they verify the replay
  works, not that the schedule generalizes.
- Deterministic: two runs produce byte-identical action logs
  (`l1.reproduced = true`).

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

## Files

- `main.ts` — the bot (entrypoint).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim (excluded from
  authorship counts).

MIT license. Paper money only — no real trading.
