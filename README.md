[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Ryanefri10/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Ryanefri10/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# Dip-buy core + satellite churn cbBTC bot — make.fun btc-race-24h-20261130-0200

A long-only bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on
1-minute on-chain bars, starting with $1,000 of paper money. Competition:
"Race a BTC trading bot live for 24 hours", $100 pot (1st $20, top 50
paid), entries open 2026-11-29 21:48 UTC (04:48 WIB 30 Nov), deadline
2026-11-30 21:48 UTC (04:48 WIB 1 Dec), race window 2026-11-30 22:03 UTC
to 2026-12-01 22:03 UTC.

## Strategy

Two layers. The dev window (2026-11-28 21:48 UTC to 2026-11-29 21:48
UTC) is choppy and flat overall (+15 bps start to finish, 1-minute
return stdev ~6.8 bps, 348 flat bars), with one sharp dip to ~$58,283
and a recovery to ~$60,859.

- **Core dip-buy, full size:** enter when the 30-minute return first
  reaches −110 bps (buy all cash); exit (sell everything) at +200 bps
  above the entry fill, −200 bps below it, or after 480 bars held.
  Thin-pool guard: skip the entry when a full-size buy would pay
  >25 bps price impact. Standalone on dev: +$15.00 (1 round trip).
  The dip fires exactly once on the dev window, so a core-only bot
  risks zero trades on the race window if no dip occurs there.
- **Satellite churn, $105:** a $105 satellite cycles open one bar,
  close the next — buy $105 and sell it back while flat; sell a $105
  slice of the position and buy it back while a core position is held.
  One cycle every 240 bars (six cycles over a 1,440-bar window).
  Each round trip costs ~$0.15 in fees/slippage/impact, so the churn
  is a known, bounded ~$0.90 insurance premium for the ≥1-trade
  guardrail. Tracked as a signed sub-position, reconciled against the
  harness account every batch.
- All comparisons are exact bigint cross-multiplications on bar closes;
  no clock, no randomness, no network, no files outside the repo.

Why not the fast breakout: every breakout variant swept (lookbacks
15/18/20/25 bars, thresholds 70–120 bps, same exits/guard) loses on
this window, all with win rate 0.00 — every breakout reverses. The
0511 winner trigger (15-bar/+90 bps) grades −$9.79 here. The dip-buy
is the only family that makes money on this window.

## Dev-window result (local grade, kit grader, process driver)

- Net PnL: **+$17.131750** after all fees (14 trades, win rate 0.20,
  maximum drawdown 1.02%, return +1.71%)
- Fees $1.310710; net PnL at 2x fees +$15.810848 — still positive
  with margin.
- 0 rejected orders. Both final grades byte-identical (same net PnL,
  action-log sha, result sha); each grade's internal L1 check reports
  reproduced.
- Context on the same window: buy-and-hold −$2.77, hold-cash $0.00,
  literal winner breakout (15-bar/+90 bps) −$9.79, best dip-only
  (30-bar/−110 bps, TP 200) +$15.00.
- Honest note: the whole dev profit rides ONE dip event (bar 634) and
  its recovery. Neighbouring dip thresholds (30/−105: +$10.55,
  30/−95: +$13.19) stay positive, but a race window with no −110 bps
  dip leaves the bot near −$0.90 (churn cost only) — still
  guardrail-eligible, just not profitable. Dev PnL does not predict
  live results.
