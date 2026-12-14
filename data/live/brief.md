# v9 brief - 2026-12-14 18:12 UTC (signal from the 2026-12-14 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+92.69 (+46.3% of budget); from peak $-17.19

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.54 | 2.346 | -3.0% | +0.00 | +0.00 | +0.0062% |
| ETHUSDT | -0.45 | 2.081 | -2.8% | +0.00 | +0.00 | +0.0000% |
| SOLUSDT | -0.7 | 3.218 | -2.1% | +0.00 | +0.00 | -0.0068% |
| BNBUSDT | -0.66 | 2.341 | -1.8% | +0.00 | +0.00 | +0.0015% |
| XRPUSDT | -1.36 | 2.2 | -3.4% | +0.00 | +0.00 | -0.0179% |
| DOGEUSDT | -1.57 | 1.843 | -2.9% | +69.08 | +0.00 | -0.0065% |
| ADAUSDT | -1.87 | 1.812 | -2.7% | +74.84 | +68.32 | +0.0100% |
| AVAXUSDT | -0.71 | 1.442 | -2.1% | +0.00 | +0.00 | +0.0031% |
| LINKUSDT | -1.41 | 1.484 | -2.6% | +0.00 | +0.00 | +0.0100% |
| LTCUSDT | -1.61 | 1.692 | -0.3% | +65.24 | +0.00 | +0.0100% |
| TRXUSDT | 1.46 | 1.278 | +0.5% | +0.00 | +0.00 | -0.0564% |
| DOTUSDT | 3.17 | 2.159 | -1.6% | -63.88 | -62.45 | +0.0000% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
