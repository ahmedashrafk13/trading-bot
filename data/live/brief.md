# v9 brief - 2026-12-10 12:12 UTC (signal from the 2026-12-10 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+97.92 (+49.0% of budget); from peak $-11.95

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.42 | 2.064 | -0.7% | +0.00 | +48.19 | -0.0080% |
| ETHUSDT | -1.41 | 1.823 | +2.1% | +0.00 | +58.85 | -0.0049% |
| SOLUSDT | -1.0 | 3.211 | -1.2% | +0.00 | +59.81 | +0.0100% |
| BNBUSDT | -1.4 | 2.264 | -0.6% | +0.00 | +66.95 | -0.0020% |
| XRPUSDT | -1.49 | 2.313 | +1.0% | +0.00 | +76.46 | -0.0127% |
| DOGEUSDT | -2.26 | 1.86 | -0.6% | +67.00 | +61.43 | -0.0052% |
| ADAUSDT | -0.98 | 2.029 | +1.2% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -0.85 | 1.407 | +0.5% | +0.00 | +0.00 | -0.0166% |
| LINKUSDT | -1.35 | 1.544 | +1.0% | +0.00 | +0.00 | +0.0097% |
| LTCUSDT | -1.46 | 1.757 | +0.1% | +0.00 | +60.30 | +0.0026% |
| TRXUSDT | 0.01 | 1.085 | +0.5% | +0.00 | +0.00 | -0.0072% |
| DOTUSDT | -0.9 | 1.623 | +5.0% | +0.00 | +0.00 | +0.0055% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
