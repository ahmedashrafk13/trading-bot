# v9 brief - 2026-12-03 15:18 UTC (signal from the 2026-12-03 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+32.67 (+16.3% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 2.24 | 4.192 | -12.5% | -102.83 | -53.62 | +0.0016% |
| ETHUSDT | 0.58 | 3.107 | -9.5% | +0.00 | +0.00 | +0.0050% |
| SOLUSDT | 2.88 | 4.342 | -11.5% | -89.77 | -73.61 | -0.0077% |
| BNBUSDT | 1.62 | 2.801 | -9.6% | -106.64 | -88.52 | +0.0100% |
| XRPUSDT | -0.4 | 2.792 | -7.6% | +0.00 | +0.00 | +0.0100% |
| DOGEUSDT | 1.12 | 2.712 | -8.7% | +0.00 | -75.37 | -0.0003% |
| ADAUSDT | 0.26 | 2.228 | -8.2% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -1.22 | 1.441 | -8.1% | +0.00 | +0.00 | +0.0002% |
| LINKUSDT | -2.13 | 1.587 | -7.0% | +88.94 | +73.86 | +0.0084% |
| LTCUSDT | -1.26 | 1.843 | -7.1% | +0.00 | +0.00 | +0.0014% |
| TRXUSDT | -0.92 | 1.025 | -3.4% | +0.00 | +0.00 | -0.0269% |
| DOTUSDT | 1.77 | 1.896 | -9.1% | -91.82 | -75.49 | +0.0001% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
