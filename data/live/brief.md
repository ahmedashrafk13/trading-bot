# v9 brief - 2026-12-09 18:12 UTC (signal from the 2026-12-09 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+109.87 (+54.9% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -3.6 | 1.414 | +8.2% | +60.78 | +50.81 | -0.0035% |
| ETHUSDT | -2.33 | 1.524 | +5.5% | +56.81 | +0.00 | -0.0005% |
| SOLUSDT | -2.35 | 2.915 | +3.0% | +57.05 | +68.29 | -0.0138% |
| BNBUSDT | -3.05 | 2.063 | +3.5% | +61.48 | +0.00 | -0.0109% |
| XRPUSDT | -1.7 | 2.288 | +1.8% | +67.65 | +85.09 | -0.0109% |
| DOGEUSDT | -2.04 | 1.946 | +1.1% | +54.43 | +67.78 | +0.0053% |
| ADAUSDT | -0.66 | 2.077 | +0.7% | +0.00 | +0.00 | -0.0175% |
| AVAXUSDT | -0.94 | 1.395 | +2.2% | +0.00 | +0.00 | -0.0155% |
| LINKUSDT | -1.81 | 1.492 | +1.5% | +63.37 | +79.14 | -0.0120% |
| LTCUSDT | -1.92 | 1.694 | +1.4% | +58.41 | +71.82 | +0.0003% |
| TRXUSDT | -0.2 | 1.062 | +1.5% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | -1.21 | 1.587 | +1.2% | +0.00 | +0.00 | -0.0441% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
