**Now on MetaTrader 5:** Gold Suite Module 1 — 15m XAU/USD Kill-Zone + SELL BOS, audited PF 1.93, +$196.77 over 11 months — is now available as a native .ex5. 72-hour free trial, then a one-time $29 USDT licence: [trial download](https://github.com/kamalmosadegh/gold-suite/releases/tag/module1-trial-72h) · checkout details below.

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

Gold Suite Module 1 for MetaTrader 5 (Kill-Zone + SELL BOS Signal Edition)

Bring the Gold Suite 15m XAU/USD Kill-Zone + Non-Repainting BOS Signal engine natively to MetaTrader 5 (.ex5).

Verified 11-Month Real-Tick Audit (SELL BOS Only):
- Symbol & Timeframe: XAU/USD (GOLDmicro), M15
- Period: Jan 1, 2026 to Nov 30, 2026 (100% real ticks, 86.2M ticks)
- Trades: 48 SELL BOS trades (33.33% win rate, 16 full +2.5R wins)
- Audited Net Profit: +$196.77 on $1,000 deposit (Profit Factor 1.93, 3.86:1 realized R:R)
- Default Mode: SELL BOS Only (optional toggle for Both / BUY Only included in inputs)

What Is Included:
- Compiled MetaTrader 5 indicator (.ex5) locked to your personal MT5 account number
- Non-repainting 5-bar Swing BOS signals with 1H trend filter, Wilder ADX(14) gate, and London/NY Kill Zone shading
- Automated Managed Stop (1.0x ATR), +1.0R Breakeven (TP1), and +2.5R Target (TP2) step-lines + live on-chart status panel
- 72-hour free trial available before purchasing

How to Buy ($29 USDT - One-Time License):
1. Send exactly $29 USDT via the TRON (TRC20) network to:
 TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez
2. Email your TRC20 Transaction ID (TxID) and your MetaTrader 5 Account Number (Login ID) to:
 kamalmosadegh6977@gmail.com
3. Receive your personal account-locked GoldSuite_Module1_KillZone_Signal.ex5 file within a few hours. Drop it into MQL5 -> Indicators, load it onto a 15m XAU/USD chart, and you are live.

Disclaimer: Trading involves risk. Past backtest performance does not guarantee future results. This software is an analytical indicator tool and not financial advice.
