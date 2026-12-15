# v9 brief - 2026-12-15 15:36 UTC (signal from the 2026-12-15 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+88.90 (+44.4% of budget); from peak $-20.98

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.23 | 2.499 | -3.3% | +0.00 | +0.00 | -0.0007% |
| ETHUSDT | 0.16 | 2.294 | -4.5% | +0.00 | +0.00 | +0.0000% |
| SOLUSDT | -0.81 | 3.179 | -2.6% | +0.00 | +0.00 | +0.0021% |
| BNBUSDT | -0.5 | 2.367 | -3.7% | +0.00 | +0.00 | +0.0096% |
| XRPUSDT | -1.4 | 2.167 | -3.5% | +0.00 | +0.00 | -0.0020% |
| DOGEUSDT | -1.55 | 1.826 | -4.9% | +69.08 | +65.74 | +0.0016% |
| ADAUSDT | -2.42 | 1.687 | -2.9% | +74.84 | +74.34 | +0.0005% |
| AVAXUSDT | -1.17 | 1.386 | -3.1% | +0.00 | +0.00 | +0.0054% |
| LINKUSDT | -1.54 | 1.453 | -3.6% | +81.19 | +0.00 | +0.0100% |
| LTCUSDT | -0.42 | 1.881 | -1.7% | +0.00 | +0.00 | -0.0029% |
| TRXUSDT | 1.34 | 1.272 | +0.1% | +0.00 | +0.00 | -0.0263% |
| DOTUSDT | 1.9 | 2.007 | -2.4% | -67.92 | -62.44 | -0.0017% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
