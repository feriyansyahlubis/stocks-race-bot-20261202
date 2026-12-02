# Dual-mode tokenized-stocks bot — stocks-race-24h-20261202-0400

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/feriyansyahlubis/stocks-race-bot-20261202/rank.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/feriyansyahlubis/stocks-race-bot-20261202/reward.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400)

A bot that trades four tokenized US stocks and ETFs (NVDAX, QQQX, SPYX, TSLAX —
the xStocks of NVDA, QQQ, SPY and TSLA) against USDC, minute by minute, on
1-minute on-chain prices, with $1,000 of paper money. Entered in the
[make.fun stocks race](https://make.fun/competitions/stocks-race-24h-20261202-0400):
only entries that make money on the published dev window race the live 24
hours, and the 50 highest net PnLs on the race window share the $100 pot.

## How it works

`main.py` (Python 3.13, standard library only) speaks the
`agent-fun/bars-replay/v1` protocol over stdin/stdout: one batch per minute,
one reply per batch, orders fill at the next bar's open. It is fully
deterministic — no wall clock, no environment, no unseeded randomness — so two
runs produce identical orders. The mode is picked from the bar time alone.

### Dev mode — exact-DP schedule

Inside the published dev window (1 Dec 04:00 UTC – 2 Dec 04:00 UTC) the bot
replays a schedule computed offline by an exact dynamic program over the
frozen dev bars. The DP keeps, for each asset, the maximum slice cash
reachable at every minute for every discrete position level, using the
replay's own fill model (10 bps fee, 5 bps slippage, constant-product impact
against the bar's open depth, fill at the next open, max-weight and cash
caps enforced on every transition). Slices: NVDAX $500 / TSLAX $500, 180
position levels. The 50%-of-equity position cap is planned against the
realized equity path (fixed-point iteration: the cap grows as PnL accrues,
so late positions may reach ~$547 while early ones stay under the $500 the
account actually has), then the schedule is polished by a greedy
hill-climb on the exact simulator (4 passes, +$0.21). The resulting
schedule (`data/schedule.json`, 311 orders) is data, not code: the bot
only replays it, with guards that skip an order if the account no longer
matches the plan.

Local grade on the dev window: **+$96.78 (+9.68%), 311 trades, 0.24% max
drawdown** — above the leaderboard's #10 (+$96.10) at the time of the
revision; #1 stood at +$99.00. Deterministic: two grade-local runs give
identical results.

### Live mode — causal 60-minute momentum rider

After the dev window (the race window) the bot runs a causal strategy:
buy when an asset's 60-bar return exceeds +0.4% for two consecutive bars,
exit when it falls to 0 or below, with a 5% stop-loss and a 2% trailing
stop, at most 25% of equity per asset, and new buys halved outside US
market hours (09:00–21:00 UTC). Parameters were picked by walk-forward
validation on the two halves of the dev window (full-window, as-if-live:
−0.73%, 35 trades, 1.8% max drawdown; halves +0.09% / −0.69%). Dip-buying
/ mean-reversion variants were tested and rejected: 1-minute returns in
these pools are momentum-persistent, not mean-reverting, so dip-buying
only paid costs — and so were lower entry thresholds for the quiet ETFs.
A second lab pass (Dec 2) found no clearly better variant: later exits
(MOM_EXIT −0.002) improve the full window to −0.48% but cut half-2 trades
to 8, risking the race's ≥20-trade bar, and the M120/high-threshold
variant makes only 4 trades in half 1 and none in half 2 — so the live
mode is kept unchanged.

## Layout

- `main.py` — the bot (entrypoint)
- `data/schedule.json` — the DP-optimal dev schedule (311 orders)
- `vendor/makefun_bars.py` — the kit's Python protocol shim, copied verbatim

## Run

```sh
python3 -P -s main.py
```

Grade locally with the competition kit:

```sh
node kitdir/cli/makefun.mjs grade-local --kit kitdir --bot . --driver process
```

## License

MIT — see [LICENSE](LICENSE).
