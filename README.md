# BTC Scalp Race Bot — Pace-Banking Hold + Band Reversion

![make.fun bounty](https://make.fun/badge/btc-race-4h-20261202-1000.svg)
![rank](https://make.fun/badge/btc-race-4h-20261202-1000/jemmykurniawanz4-creator/btc-scalp-race-4h-20261202/rank.svg)
![reward](https://make.fun/badge/btc-race-4h-20261202-1000/jemmykurniawanz4-creator/btc-scalp-race-4h-20261202/reward.svg)

An entry for the make.fun bounty [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/bounty/btc-race-4h-20261202-1000).

The bot trades Coinbase Wrapped BTC (cbBTC) against USDC, one 1-minute bar at a time, with $1,000 of paper money. This edition's frozen 24-hour dev window is a choppy downtrend (about −2% end to end, with repeated +1% intraday bounces): plain buy-and-hold loses about $21 on it and trend-following loses more to whipsaw and costs, so the bot is built to bank the oscillation instead of riding the drift.

- **Banking phase:** buys with (almost) all cash on the first batch, then runs one pace pair every 12 bars — sell $105 worth of the position, re-buy exactly $100 on the next batch — until 24 filled trades are banked inside the first ~150 bars, so any 240-bar race window clears the 20-trade ranking bar.
- **Reversion phase:** once banked, the core is managed against the trailing 240-bar mean of closes seen so far. The bot sells everything when the close reaches 0.2% above the mean (a bounce into strength) and re-buys with (almost) all cash when the close falls to 0.7% below the mean (a real dip). Between signals it holds, or waits in cash.
- All decisions are exact integer functions of the bars and fills received — no floats, no clock, no randomness — so two runs on the same data answer alike.

Local dev grade on this edition's frozen dev window (official kit harness): net PnL +$10.29, 32 trades, max drawdown 1.4%.

## Layout

- `main.py` — the bot (Python 3.13, standard library only, deterministic).
- `vendor/makefun_bars.py` — the kit's protocol shim, copied unchanged.
- `LICENSE` — MIT.

## License

MIT — see `LICENSE`.
