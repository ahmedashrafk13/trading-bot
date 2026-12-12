# v9 brief - 2026-12-12 06:12 UTC (signal from the 2026-12-12 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.44 (+46.7% of budget); from peak $-16.44

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.55 | 2.418 | +1.9% | +0.00 | +0.00 | +0.0074% |
| ETHUSDT | -0.8 | 2.011 | +1.0% | +0.00 | +0.00 | +0.0009% |
| SOLUSDT | -0.64 | 3.277 | +0.5% | +0.00 | +0.00 | +0.0052% |
| BNBUSDT | -0.48 | 2.38 | +1.8% | +0.00 | +0.00 | -0.0027% |
| XRPUSDT | -1.55 | 2.229 | -0.2% | +81.64 | +79.71 | -0.0038% |
| DOGEUSDT | -1.89 | 1.843 | +1.3% | +67.00 | +66.25 | +0.0037% |
| ADAUSDT | -1.89 | 1.874 | +0.8% | +69.64 | +71.27 | +0.0100% |
| AVAXUSDT | -0.25 | 1.517 | +5.5% | +0.00 | +0.00 | +0.0078% |
| LINKUSDT | -1.21 | 1.542 | +2.9% | +0.00 | +0.00 | +0.0100% |
| LTCUSDT | -0.06 | 1.966 | +4.8% | +0.00 | +0.00 | -0.0020% |
| TRXUSDT | 0.12 | 1.096 | +0.2% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | 1.94 | 1.93 | +1.9% | -62.85 | -62.75 | +0.0008% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
