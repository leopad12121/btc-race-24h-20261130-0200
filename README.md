# btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/leopad12121/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/leopad12121/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

Deterministic trend rider with a moving-average exit for cbBTC (CBBTC/USDC) on 1-minute Orca Whirlpool bars. The dev window is not a scalper's market — every grid ladder spacing loses money on it, and so does buy-and-hold (-$2.77), because the window holds two ~170 bps air pockets. So this bot only buys while the close sits above its 25-bar exponential moving average (100 USDC slices, added on 8 bps pullbacks), sells the cheapest slice 35 bps above its entry, and sells the whole position the moment the close falls 60 bps below the average — which gets it flat before either big drop has cost it much. Standard library only, no network, no clock, no randomness — two runs produce byte-identical action logs. Dev window net PnL +$9.54 after every fee (64 trades, max drawdown 0.45%).

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout) via the vendored `vendor/makefun_bars.py` shim. It reads one bar per batch and answers with at most one buy or sell order. See `main.py` for the full strategy and validation notes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=d5a50dzy&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
