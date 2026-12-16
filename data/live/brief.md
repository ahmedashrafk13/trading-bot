# v9 brief - 2026-12-16 06:10 UTC (signal from the 2026-12-16 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+91.02 (+45.5% of budget); from peak $-18.85

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.02 | 2.605 | +0.7% | +0.00 | +0.00 | +0.0045% |
| ETHUSDT | -0.53 | 2.039 | +2.2% | +0.00 | +0.00 | +0.0096% |
| SOLUSDT | -1.02 | 3.112 | +1.3% | +0.00 | +0.00 | +0.0089% |
| BNBUSDT | -1.5 | 2.223 | +2.1% | +0.00 | +0.00 | +0.0077% |
| XRPUSDT | -1.19 | 2.209 | +0.5% | +0.00 | +0.00 | -0.0116% |
| DOGEUSDT | -1.68 | 1.766 | -0.7% | +69.08 | +59.95 | +0.0002% |
| ADAUSDT | -2.01 | 1.73 | +3.1% | +74.84 | +65.47 | +0.0025% |
| AVAXUSDT | -1.38 | 1.357 | +2.1% | +0.00 | +68.93 | +0.0100% |
| LINKUSDT | -1.76 | 1.401 | +2.9% | +81.19 | +70.71 | +0.0075% |
| LTCUSDT | -0.78 | 1.809 | +8.2% | +0.00 | +0.00 | +0.0100% |
| TRXUSDT | 1.93 | 1.378 | +1.7% | -170.12 | +0.00 | -0.0200% |
| DOTUSDT | 2.72 | 2.17 | +0.4% | -67.92 | -59.66 | +0.0081% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
