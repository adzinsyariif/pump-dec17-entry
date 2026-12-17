# pump-dec17-entry

[![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/adzinsyariif/pump-dec17-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/adzinsyariif/pump-dec17-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Deterministic paper-trading bot for the Pump.fun 6H Paper Sprint
(Dec 17) on make.fun's `pumpfun-replay` template, ranked by net PnL.

## Strategy

Local replay of the dev window showed most obvious shapes losing
several percent per trade after curve fees and fill latency. The bot
therefore trades rarely and small:

- **Main tier** (at most 20 trades): coins holding 3–12 SOL of real
  reserve whose recent flow is at least 5:1 buys over sells across
  several wallets, already rising 8–80% over the lookback without
  sitting far below their recent high. Stake is capped by the
  1%-of-reserve order limit.
- **Filler tier**: tiny 0.012 SOL round trips paced only while the
  distinct-coin count is behind what the 20-coin guardrail needs.
- **Exits** are mechanical: take-profit, stop, trailing giveback,
  holding clock, and a silence rule, evaluated before entries.

The bot is a pure function of the harness stream (no clock, no
randomness, no network), so both grading executions agree byte for
byte. `main.ts` is the entrypoint; `vendor/makefun-bot.ts` is the
official SDK shim, vendored unchanged.

## Run

```sh
node main.ts
```

It speaks the `agent-fun/replay/v2` protocol on stdin/stdout, as the
grader drives it.
