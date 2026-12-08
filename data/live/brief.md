# v9 brief - 2026-12-08 18:12 UTC (signal from the 2026-12-08 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+103.60 (+51.8% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.83 | 2.465 | -0.8% | +0.00 | +47.67 | +0.0034% |
| ETHUSDT | -1.1 | 2.019 | -1.6% | +0.00 | +57.78 | -0.0007% |
| SOLUSDT | -1.93 | 3.05 | +0.1% | +70.23 | +54.75 | -0.0065% |
| BNBUSDT | -2.08 | 2.223 | -1.4% | +77.71 | +58.27 | +0.0056% |
| XRPUSDT | -2.26 | 2.206 | +0.8% | +83.28 | +67.82 | -0.0008% |
| DOGEUSDT | -3.09 | 1.829 | -0.6% | +67.00 | +53.49 | +0.0080% |
| ADAUSDT | -0.6 | 2.077 | +0.5% | +0.00 | +0.00 | -0.0044% |
| AVAXUSDT | -1.31 | 1.327 | +1.3% | +0.00 | +0.00 | -0.0168% |
| LINKUSDT | -1.66 | 1.532 | -1.3% | +78.01 | +61.79 | +0.0100% |
| LTCUSDT | -1.75 | 1.732 | +1.2% | +71.90 | +56.91 | +0.0081% |
| TRXUSDT | -0.63 | 1.019 | +0.7% | +0.00 | +0.00 | +0.0010% |
| DOTUSDT | -1.32 | 1.571 | +2.3% | +0.00 | +0.00 | +0.0030% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
