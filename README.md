# Sixty-Seventy Rider — cbBTC/USDC 24h trend rider

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/mikaelkarlmax/makefun-btc-race-24h-1800/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/mikaelkarlmax/makefun-btc-race-24h-1800/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

A patient one-round-trip trend bot for the [BTC 24h race](https://make.fun/c/btc-race-24h-20261201-1800): it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars, starting from $1,000 of paper money, long-only.

## Strategy

- **Entry — one confirmed uptrend only.** Buy with the full cash balance when the 60-bar close-to-close return reaches **+70 bps** while price holds above its **120-bar EMA**. No entry on noise, no entry in a downtrend.
- **Exit — 200 bps trailing stop.** Sell the whole position when the close drops 200 bps below the highest close since entry. The stop doubles as the stop-loss: a buy that never runs is cut at about −2%.
- **No scalping.** A full-size round trip costs ~26 bps in fee, slippage and pool impact, so the bot waits for moves several times that size and typically trades once per day.

Parameters were picked by grid search on the published dev window, checked out-of-sample on the previous race's dev window, and stress-tested on the mirrored (falling) price path — chosen for the best payoff across all three, not for the highest dev total.

## Local dev-window result (kit `grade-local`)

- Net PnL: **+$29.020690** on the dev window (1 trade, win rate 1.0, max drawdown 1.94%, fees $0.811773; net PnL at 2x fees +$28.198545) — guardrails met, action log reproduced byte for byte on regrade.
- House baselines on the same window (approx. replay): buy-and-hold +$25.26, ema-cross −$107.36, hold-cash $0.00.

## How it runs

`main.ts` speaks the `agent-fun/bars-replay/v1` protocol directly (newline-delimited JSON on stdin/stdout, no dependencies): one reply per batch, one order at most per reply, all arithmetic in integer `bigint` on the raw price units, no clock, no randomness, no network — the two graded executions agree byte for byte.

```sh
node main.ts   # the grader runs exactly this
```

Grade locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

## License

MIT — see [LICENSE](LICENSE).
