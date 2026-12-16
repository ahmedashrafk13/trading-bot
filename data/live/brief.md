# v9 brief - 2026-12-16 18:22 UTC (signal from the 2026-12-16 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+87.63 (+43.8% of budget); from peak $-22.24

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.95 | 3.209 | -5.2% | +0.00 | +0.00 | +0.0015% |
| ETHUSDT | 1.28 | 2.749 | -5.5% | +0.00 | +0.00 | -0.0035% |
| SOLUSDT | -0.83 | 3.155 | -4.1% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | -0.24 | 2.4 | -3.5% | +0.00 | +0.00 | +0.0012% |
| XRPUSDT | -1.42 | 2.127 | -4.0% | +0.00 | +0.00 | +0.0037% |
| DOGEUSDT | -1.73 | 1.732 | -4.1% | +69.08 | +66.58 | -0.0118% |
| ADAUSDT | -1.81 | 1.752 | -2.5% | +74.84 | +72.86 | -0.0013% |
| AVAXUSDT | -1.44 | 1.345 | -1.0% | +0.00 | +0.00 | +0.0079% |
| LINKUSDT | -1.38 | 1.452 | -3.1% | +0.00 | +77.77 | +0.0028% |
| LTCUSDT | 0.33 | 2.007 | +2.6% | +0.00 | +0.00 | +0.0049% |
| TRXUSDT | 1.46 | 1.316 | -0.4% | +0.00 | -168.43 | -0.0413% |
| DOTUSDT | 1.66 | 2.019 | -3.5% | -67.92 | -65.67 | +0.0080% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
