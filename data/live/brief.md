# v9 brief - 2026-12-09 12:13 UTC (signal from the 2026-12-09 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+100.64 (+50.3% of budget); from peak $-2.96

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -2.75 | 1.719 | +1.5% | +79.50 | +48.60 | +0.0014% |
| ETHUSDT | -1.3 | 1.913 | -1.1% | +0.00 | +0.00 | -0.0024% |
| SOLUSDT | -1.98 | 3.011 | +0.5% | +70.23 | +60.73 | -0.0032% |
| BNBUSDT | -1.44 | 2.285 | -0.0% | +0.00 | +67.53 | +0.0100% |
| XRPUSDT | -2.06 | 2.208 | -0.6% | +83.28 | +76.17 | +0.0055% |
| DOGEUSDT | -2.69 | 1.832 | -0.9% | +67.00 | +61.00 | +0.0019% |
| ADAUSDT | -1.09 | 1.998 | -1.5% | +0.00 | +0.00 | -0.0062% |
| AVAXUSDT | -1.01 | 1.381 | -1.7% | +0.00 | +0.00 | -0.0141% |
| LINKUSDT | -1.66 | 1.518 | -3.1% | +78.01 | +70.73 | -0.0016% |
| LTCUSDT | -1.94 | 1.691 | -1.0% | +71.90 | +63.74 | +0.0062% |
| TRXUSDT | -0.45 | 1.035 | +0.5% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | -1.09 | 1.598 | -3.9% | +0.00 | +0.00 | -0.0271% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
