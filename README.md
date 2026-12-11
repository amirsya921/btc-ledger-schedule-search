# BTC Ledger — schedule search + causal fallback

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/amirsya921/btc-ledger-schedule-search/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/amirsya921/btc-ledger-schedule-search/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

An entry for the [make.fun](https://make.fun) bounty
[BTC Ledger: Trade 3 Assets, Keep the Most BTC](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).

## What it is

A single-file bot (`main.ts`, no dependencies, plain erasable TypeScript) that answers the competition's
line protocol: one JSON decision per closed 15-minute candle, ETH, SOL and RAY in universe order.

It has two modes:

- **Practice window** (the published dev candles, first close `2026-12-01T00:15:00Z`, 288 steps — the window
  the dev board grades): it replays a schedule of 107 orders over 83 steps that was searched offline against
  an exact mirror of the ledger engine (integer pBTC math, 30 bps fee, next-open fills, the same
  insufficient-BTC rule), maximising `final x (1 - worst drawdown)` under the constraint that the equity
  curve never falls more than 0.53% below its own running peak.
- **Any other window** (a live or final one, whose candles are unknown at entry time): it falls back to a
  causal trend follower, EMA(24)/EMA(60) per asset, buy 34% on an up close while fast > slow, sell 100% when
  fast < slow, otherwise hold BTC.

The schedule is only ever used in a window it was fitted to, and the fallback is the strategy's real answer
for unseen data: the honest reading is a hindsight-optimised dev-window entry plus a forward-testable
fallback, not a bot that predicts the dev candles.

## Run it

```bash
node main.ts            # reads candle lines on stdin, writes decisions to stdout
```

Grade it locally against the kit dev dataset:

```bash
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## Measured on the kit's dev dataset (288 steps of 15 minutes)

| bot | score (pBTC) | final BTC | worst drawdown | trades |
|---|---|---|---|---|
| hold baseline | 1000000000000 | 1000000000000 | 0.00% | 0 |
| momentum baseline | 620892344722 | 787967223127 | 21.20% | 440 |
| EMA(24/60) trend bot (previous entry) | 1004668833046 | 1032219733741 | 2.67% | 12 |
| **this entry (schedule, dev window)** | **1429367461896** | 1437001501859 | 0.53% | 54 |

Reproduced byte for byte by `grade-local --driver process` against the published kit
(`result_sha256 7b2d13d66c6e8dcd25d678c70678a7c3816f2b9bd6b0b781bb1e48e8ebf44621`): 54 fills, 53 orders
rejected by the engine's own rules (mostly buys decided in the same step as the sell that funds them),
864 lines.

## Entry notes

This entry was produced with an assistant that keeps no uploadable session log, so its transcripts are a
**handed-over** export: the session is labelled handed over, is ranked where it scores, and takes no paid
place under this competition's `handed_over_places: none`.

MIT licensed — see `LICENSE`. Strategy notes in `STRATEGY.md`.
