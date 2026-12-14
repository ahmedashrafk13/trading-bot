# v9 brief - 2026-12-14 06:15 UTC (signal from the 2026-12-14 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+94.24 (+47.1% of budget); from peak $-15.64

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.86 | 2.199 | -2.0% | +0.00 | +0.00 | +0.0042% |
| ETHUSDT | -1.3 | 1.8 | -0.6% | +0.00 | +0.00 | +0.0035% |
| SOLUSDT | -1.5 | 3.018 | -0.2% | +69.93 | +0.00 | -0.0059% |
| BNBUSDT | -0.61 | 2.352 | -2.0% | +0.00 | +0.00 | +0.0100% |
| XRPUSDT | -1.37 | 2.21 | -0.6% | +0.00 | +82.93 | +0.0008% |
| DOGEUSDT | -1.41 | 1.899 | -0.7% | +0.00 | +0.00 | +0.0061% |
| ADAUSDT | -2.15 | 1.776 | +0.4% | +69.64 | +71.61 | -0.0031% |
| AVAXUSDT | 0.38 | 1.592 | -0.8% | +0.00 | +0.00 | -0.0002% |
| LINKUSDT | -1.44 | 1.486 | +0.4% | +0.00 | +0.00 | +0.0054% |
| LTCUSDT | -0.34 | 1.907 | -1.3% | +0.00 | +0.00 | +0.0088% |
| TRXUSDT | 1.36 | 1.257 | +1.0% | +0.00 | +0.00 | -0.0122% |
| DOTUSDT | 1.88 | 1.96 | +2.5% | -63.88 | -64.87 | -0.0004% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
