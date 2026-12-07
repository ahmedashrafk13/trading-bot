# v9 brief - 2026-12-07 18:13 UTC (signal from the 2026-12-07 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+101.94 (+51.0% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.94 | 2.106 | +1.9% | +63.40 | +47.62 | +0.0049% |
| ETHUSDT | -1.88 | 1.744 | +0.7% | +57.60 | +43.74 | -0.0059% |
| SOLUSDT | -2.44 | 2.979 | -2.9% | +56.68 | +54.31 | -0.0134% |
| BNBUSDT | -1.76 | 2.286 | -2.0% | +62.17 | +58.84 | -0.0038% |
| XRPUSDT | -2.12 | 2.283 | +2.1% | +66.62 | +66.98 | -0.0123% |
| DOGEUSDT | -2.92 | 1.941 | -0.4% | +53.60 | +53.17 | +0.0035% |
| ADAUSDT | -0.34 | 2.12 | -0.2% | +0.00 | +0.00 | -0.0204% |
| AVAXUSDT | -1.04 | 1.397 | -1.0% | +0.00 | +0.00 | -0.0142% |
| LINKUSDT | -1.74 | 1.541 | -1.5% | +62.41 | +62.27 | -0.0005% |
| LTCUSDT | -1.92 | 1.734 | +3.2% | +57.52 | +55.94 | -0.0121% |
| TRXUSDT | -0.72 | 1.014 | +0.8% | +0.00 | +0.00 | -0.0199% |
| DOTUSDT | -1.01 | 1.599 | -1.3% | +0.00 | +0.00 | -0.0392% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
