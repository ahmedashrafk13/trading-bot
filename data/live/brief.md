# v9 brief - 2026-12-05 18:12 UTC (signal from the 2026-12-05 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+79.37 (+39.7% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.2 | 2.994 | -11.5% | +0.00 | +0.00 | +0.0047% |
| ETHUSDT | -0.94 | 2.232 | -12.6% | +0.00 | +0.00 | +0.0100% |
| SOLUSDT | -0.99 | 3.361 | -10.9% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | -1.43 | 2.341 | -11.8% | +0.00 | +64.88 | +0.0024% |
| XRPUSDT | -3.9 | 2.086 | -5.3% | +93.93 | +66.04 | +0.0100% |
| DOGEUSDT | -2.99 | 2.071 | -18.0% | +76.32 | +54.03 | +0.0013% |
| ADAUSDT | -1.27 | 1.935 | -9.1% | +0.00 | +0.00 | -0.0003% |
| AVAXUSDT | -1.43 | 1.352 | -9.2% | +0.00 | +54.33 | -0.0046% |
| LINKUSDT | -1.83 | 1.565 | -10.9% | +86.63 | +60.20 | +0.0100% |
| LTCUSDT | -1.34 | 1.842 | -14.6% | +0.00 | +55.32 | +0.0100% |
| TRXUSDT | -1.89 | 0.91 | -7.2% | +195.14 | +0.00 | -0.0063% |
| DOTUSDT | -0.1 | 1.693 | -12.9% | +0.00 | +0.00 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
