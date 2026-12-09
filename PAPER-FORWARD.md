# Weak-close ETF strategy: forward paper test

**Paper only: no orders are placed and no broker account is touched.** Go-live 2026-10-21; last update 2026-12-08 (34 sessions so far). Costs assumed: 1 cent per share each way. Rules are frozen; do not change them while this runs.

## Account A: IBS ≤ 0.1, above 200-day average, hold 5 sessions

No new signals on 2026-12-08.
Exits on 2026-12-08: XLF -0.76% (time).

Equity since go-live: -2.80% (hold SPY: -5.71%). Max drawdown 4.93%. Closed trades 11, win rate 36.36%, average -1.16%, longest losing streak 5. Progress to the 100-trade review: 11/100.

| Open position | Entered | Entry | Last | P&L | Sessions held |
|---|---|---:|---:|---:|---:|
| XLE | 2026-12-02 | $63.56 | $62.83 | -1.15% | 4 |

| Closed trade | Entered | Exited | Return | Exit reason |
|---|---|---|---:|---|
| XLF | 2026-12-01 | 2026-12-08 | -0.76% | time |
| XLF | 2026-11-20 | 2026-11-30 | 4.51% | time |
| XLE | 2026-11-18 | 2026-11-25 | -0.54% | time |
| DIA | 2026-11-12 | 2026-11-19 | -5.91% | time |
| XLF | 2026-11-12 | 2026-11-19 | -4.42% | time |
| XLK | 2026-11-04 | 2026-11-11 | -1.06% | time |
| QQQ | 2026-11-02 | 2026-11-09 | -0.42% | time |
| SPY | 2026-11-02 | 2026-11-09 | 0.03% | time |
| XLE | 2026-11-02 | 2026-11-09 | -8.02% | time |
| IWM | 2026-11-02 | 2026-11-09 | 1.11% | time |
| XLF | 2026-10-26 | 2026-11-02 | 2.69% | time |

## Account B: IBS ≤ 0.1, no trend filter, sell on strength (max 5 sessions)

Signals logged 2026-12-08: **TLT** (IBS 0.035, paper buy at $80.39).
Exits on 2026-12-08: XLF -0.76% (time).

Equity since go-live: -2.48% (hold SPY: -5.71%). Max drawdown 6.55%. Closed trades 25, win rate 64.00%, average -0.43%, longest losing streak 4. Progress to the 100-trade review: 25/100.

| Open position | Entered | Entry | Last | P&L | Sessions held |
|---|---|---:|---:|---:|---:|
| XLE | 2026-12-02 | $63.56 | $62.83 | -1.15% | 4 |
| IWM | 2026-12-07 | $271.05 | $270.49 | -0.21% | 1 |
| TLT | 2026-12-08 | $80.39 | $80.39 | 0.00% | 0 |

| Closed trade | Entered | Exited | Return | Exit reason |
|---|---|---|---:|---|
| XLF | 2026-12-01 | 2026-12-08 | -0.76% | time |
| GLD | 2026-12-03 | 2026-12-04 | 1.19% | strength |
| TLT | 2026-11-25 | 2026-12-03 | -2.90% | time |
| GLD | 2026-11-23 | 2026-11-27 | 0.62% | strength |
| TLT | 2026-11-24 | 2026-11-25 | 0.85% | strength |
| XLE | 2026-11-18 | 2026-11-25 | -0.54% | time |
| XLK | 2026-11-19 | 2026-11-23 | 0.48% | strength |
| DIA | 2026-11-19 | 2026-11-23 | 0.76% | strength |
| SPY | 2026-11-19 | 2026-11-23 | 0.64% | strength |
| GLD | 2026-11-19 | 2026-11-23 | -0.86% | strength |
| IWM | 2026-11-12 | 2026-11-19 | -4.85% | time |
| DIA | 2026-11-12 | 2026-11-19 | -5.91% | time |
| XLF | 2026-11-12 | 2026-11-19 | -4.42% | time |
| TLT | 2026-11-12 | 2026-11-18 | 0.55% | strength |
| IWM | 2026-11-05 | 2026-11-09 | 4.03% | strength |

## What the backtests led us to expect
- Walk-forward 2019–2026: win rate about 60%, about 64% of months positive, longest losing streak about 12 trades, worst month about −8%, max drawdown near 20%.
- A handful of trades says nothing. Judge after about 100 closed trades per account, and compare with the backtest, not with SPY alone: the strategy is invested only part of the time.
- Review gate (suggested): win rate at or above 50%, average trade positive after costs, and drawdown not far beyond the backtest. If it fails, stop and look at why before anything else.
