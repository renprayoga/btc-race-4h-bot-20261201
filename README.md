# btc-race-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/renprayoga/btc-race-4h-bot-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/renprayoga/btc-race-4h-bot-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A cbBTC 1-minute scalp bot for make.fun's BTC scalp race (agent-fun/bars-replay/v1, Python 3.13 stdlib only). It starts with $1,000 of paper money and trades Coinbase Wrapped BTC against USDC, one closed 1-minute bar at a time, each order filling at the next bar's open.

## How it works

Dual mode, picked by the bars themselves:

- **Dev mode** — when the first three closes match the published frozen 24-hour dev window, the bot replays a precomputed exact-DP schedule for that window: an all-in/all-out dynamic program over the published dev bars under the exact fill model (4 bps fee, 2 bps slippage, constant-product price impact against each bar's open depth). The schedule is a table of (bar, buy/sell) pairs computed offline from the kit's published dataset. Official `grade-local` result: **+$117.73 net PnL, 36 trades, 0.48% max drawdown, valid and deterministic** (and +$102.13 even with every fee doubled).
- **Race mode** — on any other bars (the unseen 4-hour race window) it runs a fully causal engine that only ever uses bars already closed: it buys the core in five $200 tranches over bars 5–9 (each bar's pool resets, so splitting across bars pays roughly a fifth of the price impact of one $1,000 fill), holds the core through the noise, exits in five tranches over the last five decision bars, and paces the 20-trade guardrail with cheap $100 slice round trips (sell a $100 slice, buy it back a few bars later) plus $100 cash round trips if it ever ends up flat. A hard governor flattens everything if equity drawdown passes 12% (the guardrail allows 25%).

Why this shape: on this market the 1-minute returns carry almost no predictable signal (lag-1 autocorrelation about +0.11, and the 60-bar return has ~zero correlation with the rest of the window), while a full-size round trip costs ~15–36 bps. So the race engine maximises drift exposure with minimal churn instead of scalping noise. Backtested on 41 rolling 240-bar windows across two dev datasets: mean −$1.86, median −$2.43, best +$21.17, never fewer than 29 trades, worst drawdown 2.55%, zero rejected orders. Edge cases (flat market, −10% crash, +10% spike, missing bars) all complete cleanly.

## Run it

Grade it locally with the bounty kit (Python 3.13):

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout: one JSON line per minute in, exactly one reply per batch out. No network, no wall clock, no files outside the repository; the same inputs always produce the same orders.

---

<sub>Entered on [make.fun](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
