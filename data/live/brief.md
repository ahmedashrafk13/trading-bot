# v9 brief - 2026-12-03 09:26 UTC (signal from the 2026-12-03 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+29.30 (+14.7% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 2.05 | 3.995 | -5.2% | -89.86 | +0.00 | -0.0057% |
| ETHUSDT | 0.62 | 3.129 | -5.2% | +0.00 | +0.00 | -0.0015% |
| SOLUSDT | 2.41 | 4.163 | -6.3% | -74.51 | +0.00 | -0.0066% |
| BNBUSDT | 1.85 | 2.836 | -4.6% | -93.19 | +0.00 | +0.0100% |
| XRPUSDT | -0.19 | 2.829 | -4.7% | +0.00 | +0.00 | +0.0043% |
| DOGEUSDT | 1.61 | 2.795 | -5.7% | -74.39 | +0.00 | +0.0031% |
| ADAUSDT | 0.91 | 2.372 | -5.4% | +0.00 | -112.33 | -0.0023% |
| AVAXUSDT | -0.69 | 1.552 | -5.1% | +0.00 | +0.00 | +0.0009% |
| LINKUSDT | -1.93 | 1.614 | -3.3% | +72.23 | +118.61 | +0.0100% |
| LTCUSDT | -0.94 | 1.892 | -6.7% | +0.00 | +0.00 | +0.0000% |
| TRXUSDT | -0.88 | 1.03 | -0.6% | +0.00 | +0.00 | -0.0198% |
| DOTUSDT | 2.25 | 1.953 | -4.1% | -75.82 | -127.61 | +0.0065% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
