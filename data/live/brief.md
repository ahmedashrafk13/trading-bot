# v9 brief - 2026-12-15 18:12 UTC (signal from the 2026-12-15 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.28 (+46.6% of budget); from peak $-16.59

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.47 | 2.367 | -3.3% | +0.00 | +0.00 | +0.0059% |
| ETHUSDT | -0.17 | 2.17 | -3.2% | +0.00 | +0.00 | +0.0048% |
| SOLUSDT | -0.85 | 3.165 | -2.3% | +0.00 | +0.00 | -0.0013% |
| BNBUSDT | -1.17 | 2.272 | -2.3% | +0.00 | +0.00 | +0.0090% |
| XRPUSDT | -1.41 | 2.156 | -2.0% | +0.00 | +0.00 | +0.0056% |
| DOGEUSDT | -1.62 | 1.799 | -4.6% | +61.22 | +66.97 | -0.0033% |
| ADAUSDT | -2.37 | 1.683 | -0.2% | +66.33 | +75.64 | +0.0057% |
| AVAXUSDT | -1.51 | 1.347 | -2.5% | +69.56 | +0.00 | +0.0013% |
| LINKUSDT | -2.11 | 1.361 | -1.3% | +71.95 | +82.81 | +0.0100% |
| LTCUSDT | -1.43 | 1.709 | -0.8% | +0.00 | +0.00 | -0.0078% |
| TRXUSDT | 1.57 | 1.309 | +0.7% | -150.76 | +0.00 | -0.0126% |
| DOTUSDT | 2.55 | 2.108 | -0.9% | -60.19 | -67.89 | +0.0079% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
