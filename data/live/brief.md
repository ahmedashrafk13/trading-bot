# v9 brief - 2026-11-29 12:12 UTC (signal from the 2026-11-29 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+25.70 (+12.9% of budget); from peak $-1.17

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 1.11 | 3.277 | -0.2% | +0.00 | +0.00 | -0.0002% |
| ETHUSDT | 0.06 | 2.759 | -0.6% | +0.00 | +0.00 | -0.0019% |
| SOLUSDT | 0.91 | 3.69 | -0.7% | +0.00 | +0.00 | -0.0045% |
| BNBUSDT | 0.74 | 2.674 | -0.4% | +0.00 | +0.00 | -0.0044% |
| XRPUSDT | 0.81 | 2.992 | -1.4% | +0.00 | +0.00 | -0.0037% |
| DOGEUSDT | 1.08 | 2.671 | -1.1% | +0.00 | +0.00 | -0.0088% |
| ADAUSDT | 0.98 | 2.329 | -2.8% | +0.00 | +0.00 | -0.0057% |
| AVAXUSDT | -1.17 | 1.486 | -2.5% | +0.00 | +0.00 | -0.0091% |
| LINKUSDT | 1.28 | 1.998 | +0.1% | +0.00 | -122.66 | +0.0052% |
| LTCUSDT | 1.85 | 2.329 | -2.5% | -132.89 | -124.35 | +0.0100% |
| TRXUSDT | -1.54 | 0.992 | -0.9% | +309.98 | +0.00 | -0.0440% |
| DOTUSDT | 0.43 | 1.698 | -3.2% | +0.00 | +0.00 | -0.0115% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
