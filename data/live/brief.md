# v9 brief - 2026-12-12 18:13 UTC (signal from the 2026-12-12 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.05 (+46.5% of budget); from peak $-16.83

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.32 | 2.04 | +1.9% | +0.00 | +0.00 | +0.0100% |
| ETHUSDT | -1.19 | 1.849 | +1.2% | +0.00 | +0.00 | +0.0029% |
| SOLUSDT | -1.18 | 3.125 | +1.5% | +0.00 | +0.00 | +0.0004% |
| BNBUSDT | -0.56 | 2.365 | +1.4% | +0.00 | +0.00 | -0.0010% |
| XRPUSDT | -1.87 | 2.121 | +2.0% | +81.64 | +79.91 | +0.0011% |
| DOGEUSDT | -1.56 | 1.904 | +1.5% | +67.00 | +66.28 | -0.0051% |
| ADAUSDT | -1.71 | 1.894 | -0.9% | +69.64 | +70.53 | -0.0026% |
| AVAXUSDT | 0.97 | 1.762 | +1.2% | +0.00 | +0.00 | -0.0027% |
| LINKUSDT | -1.28 | 1.525 | -0.4% | +0.00 | +0.00 | +0.0042% |
| LTCUSDT | -0.36 | 1.912 | -0.7% | +0.00 | +0.00 | +0.0010% |
| TRXUSDT | 0.39 | 1.126 | +1.3% | +0.00 | +0.00 | -0.0030% |
| DOTUSDT | 1.68 | 1.911 | -2.4% | -62.85 | -62.60 | -0.0039% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
