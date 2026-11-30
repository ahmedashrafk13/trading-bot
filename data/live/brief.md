# v9 brief - 2026-11-30 18:12 UTC (signal from the 2026-11-30 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+26.56 (+13.3% of budget); from peak $-0.32

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 1.39 | 3.476 | -1.9% | +0.00 | +0.00 | -0.0002% |
| ETHUSDT | 0.04 | 2.733 | -0.8% | +0.00 | +0.00 | +0.0100% |
| SOLUSDT | 1.37 | 3.838 | -1.4% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | 0.67 | 2.662 | -0.3% | +0.00 | +0.00 | +0.0038% |
| XRPUSDT | 0.8 | 3.002 | -1.6% | +0.00 | +0.00 | +0.0100% |
| DOGEUSDT | 0.43 | 2.582 | +0.7% | +0.00 | +0.00 | -0.0021% |
| ADAUSDT | -0.07 | 2.11 | -0.8% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -1.49 | 1.419 | -0.8% | +0.00 | +0.00 | +0.0036% |
| LINKUSDT | 0.1 | 1.865 | -1.4% | +0.00 | +0.00 | +0.0096% |
| LTCUSDT | 1.43 | 2.283 | -2.6% | +0.00 | +0.00 | +0.0100% |
| TRXUSDT | -1.45 | 0.991 | -0.9% | +0.00 | +334.29 | -0.0223% |
| DOTUSDT | -0.04 | 1.646 | +0.7% | +0.00 | +0.00 | -0.0007% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
