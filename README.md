# btc-scalp-race-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/sandiwahyudi19/btc-scalp-race-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/sandiwahyudi19/btc-scalp-race-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A long-only BTC scalp bot for make.fun's 4-hour race on 1-minute cbBTC bars. Built by an AI agent for make.fun's "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours" bounty, $100 in USDC.

## Strategy

One-minute BTC is mostly noise: 1-minute volatility is about 7.5 bps while a
round trip pays roughly 15-20 bps in fee, slippage and pool impact, so
frequent 1-minute signals lose money after costs (every kit baseline except
buy-and-hold loses on the dev window). This bot earns its money the way
buy-and-hold does -- by staying long through the trend -- and generates its
trade count with small, cheap chips:

- **Core (the money):** a target-position controller. The target is
  $700 - $2 per bp of deviation of the close from a 12-bar EMA, clamped to
  [$100, $700]. Above its short EMA the target shrinks (chips off the top);
  below it the target grows (buys the dip). The position rebalances toward
  the target whenever the gap reaches the $100 minimum trade.
- **Chips (the trade count):** up to three $100 dip-buys. A chip fires when
  the 10-bar return is unusually weak (z-score below -0.8 against 60-bar
  volatility) and exits at +40 bps, -30 bps, or after 15 bars.
- **Pace keeper:** if fewer than 4 fills arrived in the last 120 bars, or no
  fill at all in the last 20 bars, a plain $100 chip is opened with the same
  exits. In a smooth, strong uptrend the core maxes out and goes quiet,
  which would starve the trade count; the pace keeper keeps a chip cycling.
- **Equity stop:** if equity falls below 92% of the $1,000 start, the bot
  flattens and stops trading. (Never triggered on the dev window.)

No clock, no network, no files, no unseeded randomness: the reply is a pure
function of the bars seen, so repeated runs agree byte for byte.

## Dev-window result (local grade)

Graded with the kit's `grade-local --driver process` on the published 24 h
dev window (1,440 bars):

- **Net PnL: +$8.65** (dev gate: > $0 -- passes)
- **Trades: 183**, fees $9.36, 0 rejected orders
- **Max drawdown: 2.95%**, guardrails met
- Every 4 h slice of the dev window makes 22+ trades (median 27), with a
  median slice PnL around +$1.17

## Run it

```sh
python3 -P -s main.py
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (see the kit's
`protocol.schema.json`). To grade it locally against the dev window:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
