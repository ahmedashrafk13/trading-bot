# v9 brief - 2026-11-29 18:12 UTC (signal from the 2026-11-29 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+23.41 (+11.7% of budget); from peak $-3.46

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.62 | 3.006 | +1.1% | +0.00 | +0.00 | +0.0073% |
| ETHUSDT | -0.25 | 2.573 | +0.8% | +0.00 | +0.00 | +0.0046% |
| SOLUSDT | 0.44 | 3.57 | +2.5% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | 0.7 | 2.668 | +0.5% | +0.00 | +0.00 | +0.0100% |
| XRPUSDT | 0.58 | 2.945 | +0.9% | +0.00 | +0.00 | -0.0055% |
| DOGEUSDT | 0.69 | 2.611 | +2.7% | +0.00 | +0.00 | -0.0081% |
| ADAUSDT | 0.64 | 2.252 | +0.5% | +0.00 | +0.00 | -0.0117% |
| AVAXUSDT | -1.16 | 1.486 | +0.7% | +0.00 | +0.00 | +0.0038% |
| LINKUSDT | 1.48 | 2.027 | +1.4% | +0.00 | +0.00 | +0.0038% |
| LTCUSDT | 1.8 | 2.327 | +1.0% | -132.89 | -128.03 | +0.0095% |
| TRXUSDT | -1.48 | 0.997 | -0.1% | +0.00 | +311.34 | -0.0086% |
| DOTUSDT | 0.5 | 1.71 | +0.5% | +0.00 | +0.00 | -0.0026% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
