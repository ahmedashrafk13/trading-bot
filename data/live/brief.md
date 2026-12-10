# v9 brief - 2026-12-10 01:10 UTC (signal from the 2026-12-10 00:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+104.66 (+52.3% of budget); from peak $-5.22

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -3.2 | 1.475 | +6.6% | +69.21 | +49.74 | -0.0054% |
| ETHUSDT | -2.1 | 1.585 | +5.7% | +64.68 | +44.83 | +0.0019% |
| SOLUSDT | -1.93 | 2.998 | +4.4% | +64.96 | +55.17 | +0.0100% |
| BNBUSDT | -2.06 | 2.182 | +2.6% | +70.00 | +58.76 | -0.0095% |
| XRPUSDT | -1.77 | 2.26 | +3.3% | +77.03 | +67.11 | +0.0100% |
| DOGEUSDT | -2.22 | 1.897 | +1.7% | +61.97 | +53.71 | -0.0294% |
| ADAUSDT | -1.08 | 2.006 | +2.4% | +0.00 | +0.00 | -0.0002% |
| AVAXUSDT | -0.63 | 1.463 | +1.7% | +0.00 | +0.00 | -0.0129% |
| LINKUSDT | -1.67 | 1.506 | +4.0% | +72.15 | +62.61 | +0.0014% |
| LTCUSDT | -1.36 | 1.777 | +2.7% | +0.00 | +56.90 | -0.0118% |
| TRXUSDT | 0.15 | 1.102 | +0.9% | +0.00 | +0.00 | -0.0145% |
| DOTUSDT | -1.16 | 1.593 | +2.6% | +0.00 | +0.00 | -0.0137% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
