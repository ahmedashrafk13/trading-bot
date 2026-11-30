# v9 brief - 2026-11-30 16:11 UTC (signal from the 2026-11-30 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+26.52 (+13.3% of budget); from peak $-0.35

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.69 | 3.055 | +0.5% | +0.00 | +0.00 | -0.0022% |
| ETHUSDT | -0.36 | 2.498 | +1.1% | +0.00 | +0.00 | -0.0015% |
| SOLUSDT | 0.93 | 3.712 | +0.8% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | 0.55 | 2.644 | +0.8% | +0.00 | +0.00 | -0.0078% |
| XRPUSDT | 0.57 | 2.949 | +1.1% | +0.00 | +0.00 | +0.0100% |
| DOGEUSDT | 0.57 | 2.601 | +3.3% | +0.00 | +0.00 | +0.0016% |
| ADAUSDT | 0.12 | 2.147 | +1.2% | +0.00 | +0.00 | -0.0051% |
| AVAXUSDT | -1.4 | 1.438 | +1.1% | +0.00 | +0.00 | +0.0076% |
| LINKUSDT | 0.81 | 1.95 | -1.0% | +0.00 | +0.00 | -0.0032% |
| LTCUSDT | 1.46 | 2.285 | +0.4% | +0.00 | -124.90 | +0.0073% |
| TRXUSDT | -1.56 | 0.983 | -0.1% | +334.08 | +0.00 | -0.0218% |
| DOTUSDT | -0.36 | 1.605 | +2.1% | +0.00 | +0.00 | -0.0137% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
