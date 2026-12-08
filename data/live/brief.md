# v9 brief - 2026-12-08 16:49 UTC (signal from the 2026-12-08 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.86 (+46.9% of budget); from peak $-8.09

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -2.37 | 1.913 | +0.6% | +63.46 | +46.53 | +0.0065% |
| ETHUSDT | -1.7 | 1.778 | -1.4% | +57.74 | +42.42 | -0.0023% |
| SOLUSDT | -1.73 | 3.103 | -3.0% | +56.23 | +53.14 | -0.0032% |
| BNBUSDT | -2.22 | 2.211 | -1.5% | +62.22 | +57.25 | +0.0098% |
| XRPUSDT | -1.94 | 2.294 | +0.1% | +66.68 | +66.25 | +0.0050% |
| DOGEUSDT | -2.96 | 1.874 | -1.6% | +53.64 | +52.32 | +0.0100% |
| ADAUSDT | -0.76 | 2.045 | -0.5% | +0.00 | +0.00 | +0.0087% |
| AVAXUSDT | -1.34 | 1.326 | +1.2% | +0.00 | +0.00 | -0.0195% |
| LINKUSDT | -1.74 | 1.526 | -1.0% | +62.46 | +60.61 | +0.0071% |
| LTCUSDT | -1.71 | 1.743 | +1.8% | +57.57 | +56.27 | +0.0100% |
| TRXUSDT | -0.33 | 1.053 | +0.8% | +0.00 | +0.00 | -0.0292% |
| DOTUSDT | -0.89 | 1.616 | +3.3% | +0.00 | +0.00 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
