# v9 brief - 2026-12-13 08:33 UTC (signal from the 2026-12-13 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.93 (+47.0% of budget); from peak $-15.95

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.13 | 2.107 | +2.0% | +0.00 | +0.00 | +0.0024% |
| ETHUSDT | -1.19 | 1.843 | +2.0% | +0.00 | +0.00 | +0.0046% |
| SOLUSDT | -0.84 | 3.207 | +0.4% | +0.00 | +0.00 | +0.0000% |
| BNBUSDT | -0.51 | 2.37 | +1.8% | +0.00 | +0.00 | +0.0058% |
| XRPUSDT | -1.33 | 2.252 | +1.5% | +0.00 | +80.74 | +0.0079% |
| DOGEUSDT | -1.46 | 1.913 | +1.7% | +0.00 | +67.83 | +0.0072% |
| ADAUSDT | -1.98 | 1.839 | -0.6% | +69.64 | +70.93 | +0.0095% |
| AVAXUSDT | 1.07 | 1.76 | -1.1% | +0.00 | +0.00 | +0.0100% |
| LINKUSDT | -1.09 | 1.548 | +0.1% | +0.00 | +0.00 | -0.0027% |
| LTCUSDT | -0.45 | 1.894 | +4.7% | +0.00 | +0.00 | +0.0094% |
| TRXUSDT | 0.85 | 1.183 | +2.1% | +0.00 | +0.00 | -0.0061% |
| DOTUSDT | 1.69 | 1.921 | +1.9% | -62.85 | -64.54 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
