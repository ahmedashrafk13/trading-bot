# v9 brief - 2026-12-01 15:19 UTC (signal from the 2026-12-01 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+24.02 (+12.0% of budget); from peak $-2.85

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.61 | 2.425 | +3.1% | +0.00 | +0.00 | +0.0100% |
| ETHUSDT | -0.53 | 2.401 | +3.2% | +0.00 | +0.00 | +0.0100% |
| SOLUSDT | -0.87 | 3.283 | +3.7% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | -0.69 | 2.454 | +2.3% | +0.00 | +0.00 | +0.0074% |
| XRPUSDT | 0.09 | 2.86 | +2.1% | +0.00 | +0.00 | +0.0100% |
| DOGEUSDT | 2.08 | 2.86 | +2.3% | -131.41 | +0.00 | -0.0067% |
| ADAUSDT | 0.47 | 2.228 | +5.1% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -0.76 | 1.556 | +3.8% | +0.00 | +0.00 | +0.0036% |
| LINKUSDT | 0.55 | 1.918 | +2.3% | +0.00 | +0.00 | +0.0095% |
| LTCUSDT | 1.12 | 2.236 | +1.4% | +0.00 | +0.00 | +0.0016% |
| TRXUSDT | -1.18 | 1.01 | -2.0% | +0.00 | +387.35 | -0.0262% |
| DOTUSDT | 0.92 | 1.77 | +5.4% | +0.00 | +0.00 | +0.0093% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
