# v9 brief - 2026-12-05 13:24 UTC (signal from the 2026-12-05 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+67.08 (+33.5% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.6 | 3.174 | -15.0% | +0.00 | -83.44 | +0.0048% |
| ETHUSDT | -0.4 | 2.519 | -12.0% | +0.00 | +0.00 | +0.0060% |
| SOLUSDT | -1.15 | 3.333 | -15.3% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | -1.82 | 2.289 | -13.6% | +61.98 | +0.00 | +0.0100% |
| XRPUSDT | -4.75 | 2.004 | -9.9% | +63.62 | +0.00 | +0.0100% |
| DOGEUSDT | -2.21 | 2.19 | -19.0% | +51.96 | +0.00 | -0.0062% |
| ADAUSDT | -1.27 | 1.937 | -13.1% | +0.00 | +0.00 | -0.0109% |
| AVAXUSDT | -1.64 | 1.317 | -11.7% | +52.44 | +0.00 | +0.0100% |
| LINKUSDT | -2.32 | 1.508 | -12.6% | +57.78 | +0.00 | +0.0100% |
| LTCUSDT | -1.54 | 1.815 | -15.0% | +54.22 | +0.00 | +0.0100% |
| TRXUSDT | -2.08 | 0.895 | -8.3% | +138.00 | +0.00 | -0.0172% |
| DOTUSDT | 0.23 | 1.731 | -16.6% | +0.00 | -71.23 | -0.0166% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
