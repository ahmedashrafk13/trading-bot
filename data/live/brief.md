# v9 brief - 2026-12-03 18:12 UTC (signal from the 2026-12-03 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+33.95 (+17.0% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 1.61 | 3.751 | -11.3% | -107.65 | -52.14 | +0.0100% |
| ETHUSDT | -0.9 | 2.222 | -4.2% | +0.00 | +0.00 | +0.0076% |
| SOLUSDT | 0.4 | 3.623 | -6.1% | +0.00 | -87.42 | +0.0100% |
| BNBUSDT | 1.5 | 2.781 | -8.8% | -116.49 | -102.04 | +0.0022% |
| XRPUSDT | -0.4 | 2.799 | -8.2% | +0.00 | +0.00 | +0.0056% |
| DOGEUSDT | 0.7 | 2.643 | -5.4% | +0.00 | +0.00 | +0.0008% |
| ADAUSDT | -0.44 | 2.084 | -5.5% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -1.5 | 1.383 | -4.6% | +0.00 | +0.00 | -0.0111% |
| LINKUSDT | -1.86 | 1.612 | -4.3% | +93.06 | +86.75 | +0.0100% |
| LTCUSDT | -1.06 | 1.87 | -5.9% | +0.00 | +0.00 | +0.0100% |
| TRXUSDT | -0.75 | 1.041 | -3.0% | +0.00 | +0.00 | -0.0120% |
| DOTUSDT | 0.3 | 1.723 | -3.6% | +0.00 | -91.93 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
