# v9 brief - 2026-11-29 00:12 UTC (signal from the 2026-11-29 00:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+25.03 (+12.5% of budget); from peak $-1.85

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.68 | 3.018 | -0.9% | +0.00 | +0.00 | +0.0020% |
| ETHUSDT | -0.08 | 2.679 | -0.9% | +0.00 | +0.00 | +0.0024% |
| SOLUSDT | 0.66 | 3.617 | -1.6% | +0.00 | +0.00 | -0.0011% |
| BNBUSDT | -0.05 | 2.554 | -0.5% | +0.00 | +0.00 | +0.0023% |
| XRPUSDT | 0.67 | 2.956 | -0.9% | +0.00 | +0.00 | +0.0068% |
| DOGEUSDT | 1.05 | 2.667 | -1.7% | +0.00 | +0.00 | -0.0006% |
| ADAUSDT | 1.27 | 2.394 | -1.8% | +0.00 | +0.00 | -0.0065% |
| AVAXUSDT | -1.46 | 1.434 | -2.2% | +0.00 | +103.94 | -0.0202% |
| LINKUSDT | 1.6 | 2.031 | -3.5% | -121.87 | -107.48 | +0.0037% |
| LTCUSDT | 1.61 | 2.289 | -3.1% | -127.94 | +0.00 | +0.0009% |
| TRXUSDT | -1.36 | 1.004 | -0.4% | +0.00 | +0.00 | -0.0482% |
| DOTUSDT | 0.62 | 1.722 | -4.2% | +0.00 | +0.00 | -0.0078% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
