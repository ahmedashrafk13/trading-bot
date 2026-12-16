# v9 brief - 2026-12-16 15:28 UTC (signal from the 2026-12-16 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+87.92 (+44.0% of budget); from peak $-21.96

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.53 | 2.931 | -3.0% | +0.00 | +0.00 | -0.0014% |
| ETHUSDT | 0.27 | 2.327 | -0.8% | +0.00 | +0.00 | +0.0039% |
| SOLUSDT | -0.92 | 3.136 | -0.6% | +0.00 | +0.00 | -0.0026% |
| BNBUSDT | -0.96 | 2.296 | -0.5% | +0.00 | +0.00 | +0.0074% |
| XRPUSDT | -1.41 | 2.137 | -1.6% | +0.00 | +0.00 | -0.0004% |
| DOGEUSDT | -1.66 | 1.762 | -3.1% | +69.08 | +66.66 | -0.0074% |
| ADAUSDT | -1.85 | 1.753 | +0.0% | +74.84 | +73.35 | +0.0100% |
| AVAXUSDT | -1.4 | 1.352 | +1.7% | +0.00 | +0.00 | +0.0061% |
| LINKUSDT | -1.78 | 1.393 | +0.6% | +81.19 | +78.21 | +0.0100% |
| LTCUSDT | 0.3 | 2.001 | +6.6% | +0.00 | +0.00 | +0.0100% |
| TRXUSDT | 1.82 | 1.367 | +1.5% | -170.12 | -168.82 | -0.0328% |
| DOTUSDT | 2.13 | 2.086 | -0.7% | -67.92 | -66.00 | +0.0096% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
