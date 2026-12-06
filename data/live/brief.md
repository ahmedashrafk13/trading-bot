# v9 brief - 2026-12-06 18:13 UTC (signal from the 2026-12-06 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+98.87 (+49.4% of budget); from peak $-0.55

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.41 | 2.724 | +4.6% | +0.00 | +0.00 | -0.0085% |
| ETHUSDT | -1.17 | 2.099 | +6.1% | +0.00 | +0.00 | -0.0086% |
| SOLUSDT | -2.76 | 2.986 | +8.5% | +78.68 | +74.06 | -0.0093% |
| BNBUSDT | -1.3 | 2.355 | +6.2% | +0.00 | +0.00 | -0.0119% |
| XRPUSDT | -2.24 | 2.311 | +3.8% | +93.93 | +98.02 | +0.0013% |
| DOGEUSDT | -2.97 | 2.003 | +9.5% | +76.32 | +75.99 | +0.0090% |
| ADAUSDT | -0.89 | 2.008 | +4.5% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -1.4 | 1.339 | +5.0% | +0.00 | +0.00 | +0.0100% |
| LINKUSDT | -1.75 | 1.557 | +2.4% | +85.73 | +89.07 | -0.0096% |
| LTCUSDT | -1.68 | 1.789 | +2.9% | +78.46 | +78.11 | -0.0152% |
| TRXUSDT | -1.0 | 0.989 | +2.4% | +0.00 | +0.00 | -0.0005% |
| DOTUSDT | -0.0 | 1.708 | +3.5% | +0.00 | +0.00 | -0.0044% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
