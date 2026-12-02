# Gold Suite FREE — Gold-only TradingView indicator for XAU/USD

A free, gold-only indicator for XAU/USD. Non-repainting BOS signals on confirmed swing breaks, filtered by trend, 1h agreement and the London & New York kill zones — with the trade plan plotted on every signal and a measured 6-month backtest to back it up.

## What it does

- **BUY / SELL signals on confirmed swing breaks (BOS-style)** — only on candle close, never repainted
- **Trend filter:** EMA 50/200 + ADX strength gate (≥ 20)
- **1h trend agreement:** the 1h EMA filter uses only closed 1h bars (lookahead off), so signals can't repaint
- **Kill-zone filter:** London (10:30–13:30) and New York (15:30–18:30) Tehran time
- **Trade plan on every signal:** stop loss at 1.0x ATR, TP1 at +1R (moves the stop to breakeven), TP2 at +2.5R — plotted as lines on the chart
- **Status table:** trend, ADX, kill zone, 1h agreement, why there is (or isn't) a signal, and the active trade

## Install (2 minutes)

TradingView only lets paid plans publish scripts, so this free edition ships as code you paste yourself:

1. Open TradingView → **Pine Editor** → clear the editor
2. Paste the full contents of [`gold-suite-free.pine`](gold-suite-free.pine)
3. Click **Add to chart** — it compiles with 0 errors
4. Open **XAU/USD, 15m** (5m / 1h also work)

No signal = no trade. The status table always tells you why.

## Measured backtest — this exact free edition

Same engine, same data, same fixed period as the full-suite backtest; only the Asia kill zone is removed.

- **Period:** 15m XAU/USD, 1 Jun – 2 Dec 2026 (17,380 real Twelve Data bars)
- **Risk:** $100 per trade on $10,000
- **Result: 43 trades, win rate 27.9%, profit factor 1.76, +13.0R (+$1,300), max drawdown 5.31%**
- **Per kill zone:** London +1.5R (14 trades), New York +11.5R (29 trades)

Full results, equity curve and the complete trade list: https://muse.ai/s/gold-suite-backtest-benchmark-xfxl6x0xrxxxsfnxcxl/u8ZUbCNLAAJKgOhsx-VOI55wyQjLUkGYsJYp02n3vKs

The full Gold Suite (adds the Asia kill zone) measured **65 trades, profit factor 1.64, +18.5R, max drawdown 4.13%** on the same period. The free edition makes fewer trades because it skips Asia — its rules are otherwise identical.

Honest limits: 43 trades is a modest sample, and the next 6 months are the real out-of-sample test. These numbers describe the signal logic on the stated period; they are not a promise of future results. Not financial advice — test on a demo first.

## The full Gold Suite

The full suite adds the Asia kill zone, CHoCH labelling, Order Blocks + Fair Value Gaps, a multi-timeframe dashboard (15m / 1h / 4h / Daily) and a Strategy Tester version with measured stats.

Questions or the full suite: reach out on X — [@kamalmdh](https://x.com/kamalmdh).

## Benchmark

Measured against five well-known TradingView indicator suites (LuxAlgo, PipTrend, Flux Charts, ChartPrime, Zeiierman) on the same rubric and the same fixed backtest window, the full Gold Suite scored **85/100** — 41+ points ahead of every rival. Rivals publish no backtest period or verifiable stats at all. Details on the backtest page above.

## Live alerts

Live kill-zone alerts + a public scoreboard — every alert scored in public: https://t.me/ZonePulseAlerts
