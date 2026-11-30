# btc-scalp-race-4h

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/ifulchina-ops/btc-scalp-race-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/ifulchina-ops/btc-scalp-race-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A BTC scalping bot for make.fun's "BTC scalp race on 1-minute bars". It trades Coinbase Wrapped BTC (CBBTC) against USDC, one closed 1-minute bar at a time, in the bars-replay/v1 harness: a $550 core position bought on the first bar and held to the end, plus an asymmetric mean-reversion band that buys dips at 10 bps and sells rallies at 20 bps in single $100 tranches, capped at $500 net band exposure and never selling the position below $200 of value. Every decision is integer-only and deterministic, so the two graded executions agree exactly. On the published dev window it scores net PnL +$6.29 with 25 filled orders and 2.1% maximum drawdown.

## Run it

```sh
node main.ts
```

The bot reads agent-fun/bars-replay/v1 messages (hello, batch, done) as newline-delimited JSON on stdin and answers every batch with one reply line on stdout. No network, no environment secrets, no dependencies beyond Node 22.

---

<sub>Entered on [make.fun](https://make.fun/?ref=j62x7qjj&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
