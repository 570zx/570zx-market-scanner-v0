# Weak-close ETF strategy: forward paper test

**Paper only: no orders are placed and no broker account is touched.** Go-live 2026-10-21; last update 2026-12-31 (50 sessions so far). Costs assumed: 1 cent per share each way. Rules are frozen; do not change them while this runs.

## Account A: IBS ≤ 0.1, above 200-day average, hold 5 sessions

No new signals on 2026-12-31.


Equity since go-live: -2.99% (hold SPY: -5.94%). Max drawdown 4.93%. Closed trades 13, win rate 30.77%, average -1.15%, longest losing streak 5. Progress to the 100-trade review: 13/100.

| Closed trade | Entered | Exited | Return | Exit reason |
|---|---|---|---:|---|
| XLF | 2026-12-10 | 2026-12-17 | -1.05% | time |
| XLE | 2026-12-02 | 2026-12-09 | -1.13% | time |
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

Signals logged 2026-12-31: **TLT** (IBS 0.065, paper buy at $77.88).
Exits on 2026-12-31: GLD 0.80% (strength).

Equity since go-live: -2.00% (hold SPY: -5.94%). Max drawdown 6.55%. Closed trades 35, win rate 62.86%, average -0.28%, longest losing streak 4. Progress to the 100-trade review: 35/100.

| Open position | Entered | Entry | Last | P&L | Sessions held |
|---|---|---:|---:|---:|---:|
| TLT | 2026-12-31 | $77.88 | $77.88 | 0.00% | 0 |

| Closed trade | Entered | Exited | Return | Exit reason |
|---|---|---|---:|---|
| GLD | 2026-12-29 | 2026-12-31 | 0.80% | strength |
| TLT | 2026-12-17 | 2026-12-24 | -1.10% | time |
| XLF | 2026-12-14 | 2026-12-17 | 0.76% | strength |
| SPY | 2026-12-10 | 2026-12-17 | 1.89% | time |
| DIA | 2026-12-10 | 2026-12-17 | -0.51% | time |
| XLK | 2026-12-10 | 2026-12-16 | 1.70% | strength |
| QQQ | 2026-12-10 | 2026-12-16 | 1.24% | strength |
| IWM | 2026-12-07 | 2026-12-14 | -3.45% | time |
| TLT | 2026-12-08 | 2026-12-09 | 0.91% | strength |
| XLE | 2026-12-02 | 2026-12-09 | -1.13% | time |
| XLF | 2026-12-01 | 2026-12-08 | -0.76% | time |
| GLD | 2026-12-03 | 2026-12-04 | 1.19% | strength |
| TLT | 2026-11-25 | 2026-12-03 | -2.90% | time |
| GLD | 2026-11-23 | 2026-11-27 | 0.62% | strength |
| TLT | 2026-11-24 | 2026-11-25 | 0.85% | strength |

## What the backtests led us to expect
- Walk-forward 2019–2026: win rate about 60%, about 64% of months positive, longest losing streak about 12 trades, worst month about −8%, max drawdown near 20%.
- A handful of trades says nothing. Judge after about 100 closed trades per account, and compare with the backtest, not with SPY alone: the strategy is invested only part of the time.
- Review gate (suggested): win rate at or above 50%, average trade positive after costs, and drawdown not far beyond the backtest. If it fails, stop and look at why before anything else.
