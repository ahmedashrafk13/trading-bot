# v9 brief - 2026-12-13 18:12 UTC (signal from the 2026-12-13 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.70 (+46.9% of budget); from peak $-16.17

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.06 | 2.125 | +0.2% | +0.00 | +0.00 | +0.0038% |
| ETHUSDT | -1.15 | 1.85 | +1.0% | +0.00 | +0.00 | +0.0004% |
| SOLUSDT | -1.13 | 3.122 | +0.2% | +0.00 | +0.00 | -0.0058% |
| BNBUSDT | -0.39 | 2.386 | +0.0% | +0.00 | +0.00 | -0.0020% |
| XRPUSDT | -1.44 | 2.207 | +0.7% | +0.00 | +0.00 | -0.0035% |
| DOGEUSDT | -1.26 | 1.953 | +0.5% | +0.00 | +0.00 | +0.0004% |
| ADAUSDT | -2.17 | 1.791 | -0.6% | +69.64 | +70.25 | -0.0388% |
| AVAXUSDT | 0.67 | 1.66 | +0.8% | +0.00 | +0.00 | +0.0049% |
| LINKUSDT | -1.39 | 1.499 | +1.2% | +0.00 | +0.00 | +0.0071% |
| LTCUSDT | -0.61 | 1.864 | -0.3% | +0.00 | +0.00 | -0.0039% |
| TRXUSDT | 0.9 | 1.192 | +1.5% | +0.00 | +0.00 | +0.0000% |
| DOTUSDT | 1.43 | 1.898 | +2.2% | +0.00 | -64.10 | +0.0010% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
