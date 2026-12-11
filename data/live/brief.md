# v9 brief - 2026-12-11 14:56 UTC (signal from the 2026-12-11 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+89.86 (+44.9% of budget); from peak $-20.02

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.83 | 2.289 | -2.7% | +0.00 | +45.87 | -0.0010% |
| ETHUSDT | -1.32 | 1.824 | -0.9% | +0.00 | +0.00 | -0.0002% |
| SOLUSDT | -1.43 | 3.082 | -4.2% | +0.00 | +0.00 | -0.0025% |
| BNBUSDT | -1.08 | 2.299 | -0.9% | +0.00 | +0.00 | -0.0029% |
| XRPUSDT | -1.84 | 2.181 | -2.8% | +81.64 | +78.03 | +0.0053% |
| DOGEUSDT | -2.24 | 1.8 | -2.1% | +67.00 | +64.17 | -0.0043% |
| ADAUSDT | -2.0 | 1.866 | -3.3% | +69.64 | +0.00 | -0.0029% |
| AVAXUSDT | -0.62 | 1.448 | -1.4% | +0.00 | +0.00 | +0.0019% |
| LINKUSDT | -1.22 | 1.55 | -3.5% | +0.00 | +0.00 | -0.0087% |
| LTCUSDT | -1.34 | 1.759 | +2.9% | +0.00 | +0.00 | -0.0077% |
| TRXUSDT | 0.11 | 1.094 | -0.4% | +0.00 | +0.00 | -0.0032% |
| DOTUSDT | 0.06 | 1.728 | +0.8% | +0.00 | +0.00 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
