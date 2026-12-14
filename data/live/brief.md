# v9 brief - 2026-12-14 00:12 UTC (signal from the 2026-12-14 00:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.55 (+46.8% of budget); from peak $-16.32

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.03 | 2.127 | -0.1% | +0.00 | +0.00 | +0.0007% |
| ETHUSDT | -1.14 | 1.855 | +0.8% | +0.00 | +0.00 | +0.0020% |
| SOLUSDT | -0.96 | 3.163 | +0.6% | +0.00 | +0.00 | +0.0064% |
| BNBUSDT | -0.7 | 2.341 | -0.1% | +0.00 | +0.00 | -0.0034% |
| XRPUSDT | -1.53 | 2.174 | +1.1% | +82.67 | +0.00 | +0.0084% |
| DOGEUSDT | -1.47 | 1.89 | +0.7% | +0.00 | +0.00 | +0.0100% |
| ADAUSDT | -2.08 | 1.797 | +0.2% | +69.64 | +70.14 | +0.0100% |
| AVAXUSDT | 0.7 | 1.653 | +0.5% | +0.00 | +0.00 | +0.0079% |
| LINKUSDT | -1.35 | 1.502 | +1.2% | +0.00 | +0.00 | +0.0100% |
| LTCUSDT | -0.9 | 1.814 | +0.5% | +0.00 | +0.00 | -0.0172% |
| TRXUSDT | 1.17 | 1.229 | +1.4% | +0.00 | +0.00 | -0.0231% |
| DOTUSDT | 1.55 | 1.915 | +3.3% | -63.88 | +0.00 | -0.0274% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
