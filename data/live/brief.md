# v9 brief - 2026-11-29 11:05 UTC (signal from the 2026-11-29 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+25.97 (+13.0% of budget); from peak $-0.90

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.84 | 3.11 | -0.3% | +0.00 | +0.00 | -0.0027% |
| ETHUSDT | -0.03 | 2.708 | -0.3% | +0.00 | +0.00 | -0.0047% |
| SOLUSDT | 0.91 | 3.69 | -0.4% | +0.00 | +0.00 | -0.0027% |
| BNBUSDT | 0.17 | 2.586 | +0.2% | +0.00 | +0.00 | -0.0051% |
| XRPUSDT | 0.92 | 3.011 | -1.1% | +0.00 | +0.00 | -0.0020% |
| DOGEUSDT | 1.14 | 2.676 | -0.4% | +0.00 | +0.00 | -0.0053% |
| ADAUSDT | 1.05 | 2.343 | -0.8% | +0.00 | +0.00 | -0.0019% |
| AVAXUSDT | -1.32 | 1.458 | -0.9% | +0.00 | +0.00 | -0.0050% |
| LINKUSDT | 1.75 | 2.055 | +1.3% | -121.87 | -121.87 | +0.0079% |
| LTCUSDT | 1.75 | 2.303 | -0.9% | -127.94 | -124.87 | +0.0100% |
| TRXUSDT | -1.42 | 1.002 | +0.4% | +0.00 | +0.00 | -0.0323% |
| DOTUSDT | 0.54 | 1.712 | -1.8% | +0.00 | +0.00 | -0.0095% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
