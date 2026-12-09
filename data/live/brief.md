# v9 brief - 2026-12-09 00:40 UTC (signal from the 2026-12-09 00:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+97.29 (+48.6% of budget); from peak $-6.30

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.74 | 2.107 | -0.2% | +72.32 | +0.00 | +0.0030% |
| ETHUSDT | -1.31 | 1.921 | -1.0% | +0.00 | +0.00 | -0.0036% |
| SOLUSDT | -1.89 | 3.049 | +1.0% | +63.89 | +65.98 | -0.0012% |
| BNBUSDT | -2.55 | 2.156 | -0.8% | +70.70 | +76.07 | +0.0100% |
| XRPUSDT | -2.16 | 2.214 | +0.2% | +75.76 | +81.97 | -0.0010% |
| DOGEUSDT | -3.02 | 1.818 | -0.0% | +60.95 | +66.31 | -0.0013% |
| ADAUSDT | -0.33 | 2.132 | -1.2% | +0.00 | +0.00 | -0.0318% |
| AVAXUSDT | -1.06 | 1.376 | +1.9% | +0.00 | +0.00 | -0.0298% |
| LINKUSDT | -1.61 | 1.534 | -2.0% | +70.97 | +75.77 | -0.0121% |
| LTCUSDT | -1.62 | 1.746 | -0.2% | +65.41 | +70.10 | -0.0101% |
| TRXUSDT | -0.5 | 1.032 | +1.3% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | -0.87 | 1.619 | -0.5% | +0.00 | +0.00 | -0.0246% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
