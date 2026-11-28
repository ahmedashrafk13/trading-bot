# v9 brief - 2026-11-28 18:12 UTC (signal from the 2026-11-28 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+23.63 (+11.8% of budget); from peak $-3.24

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.64 | 2.99 | -0.9% | +0.00 | +0.00 | +0.0015% |
| ETHUSDT | -0.13 | 2.652 | -1.6% | +0.00 | +0.00 | -0.0019% |
| SOLUSDT | 0.52 | 3.579 | -2.5% | +0.00 | +0.00 | -0.0064% |
| BNBUSDT | -0.3 | 2.519 | -0.2% | +0.00 | +0.00 | -0.0009% |
| XRPUSDT | 0.46 | 2.912 | -1.3% | +0.00 | +0.00 | +0.0051% |
| DOGEUSDT | 0.92 | 2.663 | -2.7% | +0.00 | +0.00 | -0.0054% |
| ADAUSDT | 1.23 | 2.378 | -3.1% | +0.00 | +0.00 | -0.0080% |
| AVAXUSDT | -1.52 | 1.426 | -3.2% | +104.10 | +103.49 | -0.0154% |
| LINKUSDT | 1.55 | 2.021 | -2.8% | -108.81 | -108.41 | -0.0013% |
| LTCUSDT | 1.39 | 2.265 | -0.5% | +0.00 | +0.00 | -0.0011% |
| TRXUSDT | -1.37 | 1.004 | -0.5% | +0.00 | +0.00 | -0.0423% |
| DOTUSDT | 0.93 | 1.764 | -4.9% | +0.00 | +0.00 | -0.0164% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
