# v9 brief - 2026-12-14 15:10 UTC (signal from the 2026-12-14 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+92.95 (+46.5% of budget); from peak $-16.92

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.08 | 2.09 | -1.7% | +0.00 | +0.00 | +0.0027% |
| ETHUSDT | -0.85 | 1.946 | -1.5% | +0.00 | +0.00 | -0.0003% |
| SOLUSDT | -1.1 | 3.117 | -0.5% | +0.00 | +69.50 | +0.0035% |
| BNBUSDT | -0.96 | 2.3 | -1.0% | +0.00 | +0.00 | +0.0085% |
| XRPUSDT | -1.33 | 2.214 | -0.8% | +0.00 | +0.00 | +0.0002% |
| DOGEUSDT | -1.45 | 1.882 | -1.7% | +0.00 | +0.00 | +0.0048% |
| ADAUSDT | -1.94 | 1.806 | -0.2% | +69.64 | +70.25 | +0.0100% |
| AVAXUSDT | 0.02 | 1.536 | -2.5% | +0.00 | +0.00 | +0.0034% |
| LINKUSDT | -1.37 | 1.494 | -0.7% | +0.00 | +0.00 | +0.0055% |
| LTCUSDT | -0.63 | 1.855 | -2.4% | +0.00 | +0.00 | +0.0100% |
| TRXUSDT | 1.29 | 1.251 | +1.2% | +0.00 | +0.00 | -0.0213% |
| DOTUSDT | 2.67 | 2.07 | +0.7% | -63.88 | -64.45 | +0.0052% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
