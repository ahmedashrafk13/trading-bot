# v9 brief - 2026-12-09 06:12 UTC (signal from the 2026-12-09 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+94.28 (+47.1% of budget); from peak $-9.32

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -2.06 | 1.977 | +0.0% | +72.32 | +47.59 | +0.0041% |
| ETHUSDT | -1.19 | 1.966 | -2.0% | +0.00 | +0.00 | -0.0020% |
| SOLUSDT | -1.84 | 3.052 | -0.5% | +63.89 | +59.71 | -0.0015% |
| BNBUSDT | -2.57 | 2.144 | -1.4% | +70.70 | +66.92 | +0.0097% |
| XRPUSDT | -2.28 | 2.171 | -1.0% | +75.76 | +75.46 | -0.0094% |
| DOGEUSDT | -2.92 | 1.811 | -0.9% | +60.95 | +60.52 | -0.0056% |
| ADAUSDT | -1.0 | 2.011 | -1.6% | +0.00 | +0.00 | -0.0282% |
| AVAXUSDT | -1.1 | 1.364 | -0.8% | +0.00 | +0.00 | -0.0256% |
| LINKUSDT | -1.56 | 1.536 | -3.4% | +70.97 | +69.76 | -0.0037% |
| LTCUSDT | -1.88 | 1.704 | -3.9% | +65.41 | +62.19 | +0.0042% |
| TRXUSDT | -0.51 | 1.03 | +0.7% | +0.00 | +0.00 | -0.0055% |
| DOTUSDT | -1.26 | 1.579 | -2.9% | +0.00 | +0.00 | -0.0225% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
