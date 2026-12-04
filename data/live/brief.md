# v9 brief - 2026-12-04 09:34 UTC (signal from the 2026-12-04 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+39.27 (+19.6% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 2.38 | 4.458 | -9.3% | -107.65 | -101.72 | +0.0083% |
| ETHUSDT | -0.71 | 2.315 | -2.3% | +0.00 | +0.00 | +0.0050% |
| SOLUSDT | -1.5 | 3.17 | -1.5% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | 1.0 | 2.698 | -6.5% | +0.00 | -109.44 | -0.0080% |
| XRPUSDT | -1.29 | 2.67 | -7.6% | +0.00 | +0.00 | +0.0100% |
| DOGEUSDT | 0.16 | 2.554 | -1.3% | +0.00 | +0.00 | +0.0100% |
| ADAUSDT | -0.1 | 2.158 | -1.4% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -1.39 | 1.394 | -1.2% | +0.00 | +0.00 | -0.0051% |
| LINKUSDT | -2.13 | 1.57 | -2.0% | +93.06 | +92.17 | +0.0100% |
| LTCUSDT | -1.04 | 1.871 | -2.1% | +0.00 | +0.00 | +0.0100% |
| TRXUSDT | -0.98 | 1.016 | -3.2% | +0.00 | +0.00 | -0.0160% |
| DOTUSDT | 2.1 | 1.948 | -4.1% | -89.81 | +0.00 | +0.0002% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
