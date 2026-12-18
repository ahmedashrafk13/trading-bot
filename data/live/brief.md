# v9 brief - 2026-12-18 17:10 UTC (signal from the 2026-12-18 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+94.13 (+47.1% of budget); from peak $-15.75

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.36 | 2.418 | -2.7% | +0.00 | +0.00 | +0.0042% |
| ETHUSDT | -1.29 | 1.74 | +0.4% | +0.00 | +59.67 | +0.0100% |
| SOLUSDT | -1.05 | 3.073 | -3.0% | +0.00 | +62.44 | +0.0097% |
| BNBUSDT | -0.66 | 2.33 | -0.7% | +0.00 | +0.00 | +0.0059% |
| XRPUSDT | -1.2 | 2.148 | -1.0% | +0.00 | +0.00 | -0.0244% |
| DOGEUSDT | -1.31 | 1.793 | -0.4% | +0.00 | +72.79 | +0.0100% |
| ADAUSDT | -0.44 | 2.025 | -1.9% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | 2.2 | 1.819 | -1.4% | -74.92 | -73.63 | +0.0013% |
| LINKUSDT | -1.39 | 1.417 | +1.7% | +0.00 | +76.36 | -0.0059% |
| LTCUSDT | 0.95 | 2.131 | -0.6% | +0.00 | +0.00 | -0.0124% |
| TRXUSDT | 0.77 | 1.23 | +1.2% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | 2.86 | 2.278 | -0.4% | -64.61 | -64.60 | +0.0034% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
