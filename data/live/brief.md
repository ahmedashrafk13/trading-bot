# v9 brief - 2026-12-17 15:13 UTC (signal from the 2026-12-17 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.47 (+46.7% of budget); from peak $-16.41

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.42 | 2.392 | +4.1% | +0.00 | +0.00 | +0.0053% |
| ETHUSDT | -1.45 | 1.743 | +4.3% | +0.00 | +0.00 | +0.0100% |
| SOLUSDT | -1.05 | 3.092 | +3.1% | +0.00 | +0.00 | +0.0072% |
| BNBUSDT | -1.06 | 2.279 | +2.2% | +0.00 | +0.00 | +0.0100% |
| XRPUSDT | -1.11 | 2.201 | +4.2% | +0.00 | +0.00 | +0.0100% |
| DOGEUSDT | -1.64 | 1.728 | +5.7% | +69.08 | +72.76 | +0.0100% |
| ADAUSDT | -1.19 | 1.862 | +7.6% | +0.00 | +80.28 | +0.0100% |
| AVAXUSDT | 1.2 | 1.65 | +6.3% | +0.00 | +0.00 | +0.0064% |
| LINKUSDT | -1.6 | 1.402 | +7.2% | +74.68 | +0.00 | -0.0001% |
| LTCUSDT | 1.18 | 2.177 | -0.4% | +0.00 | +0.00 | -0.0019% |
| TRXUSDT | 1.41 | 1.321 | -1.4% | +0.00 | +0.00 | -0.0009% |
| DOTUSDT | 0.98 | 1.922 | +5.1% | +0.00 | -73.16 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
