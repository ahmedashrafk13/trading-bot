# v9 brief - 2026-12-13 12:14 UTC (signal from the 2026-12-13 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.62 (+46.8% of budget); from peak $-16.26

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.11 | 2.11 | +0.0% | +0.00 | +0.00 | +0.0075% |
| ETHUSDT | -1.4 | 1.768 | +0.7% | +0.00 | +0.00 | +0.0017% |
| SOLUSDT | -0.97 | 3.17 | -0.9% | +0.00 | +0.00 | -0.0025% |
| BNBUSDT | -0.4 | 2.385 | +0.2% | +0.00 | +0.00 | +0.0037% |
| XRPUSDT | -1.26 | 2.265 | +0.1% | +0.00 | +0.00 | +0.0100% |
| DOGEUSDT | -1.38 | 1.927 | +1.0% | +0.00 | +0.00 | -0.0061% |
| ADAUSDT | -1.99 | 1.831 | -1.1% | +69.64 | +69.97 | -0.0059% |
| AVAXUSDT | 0.48 | 1.636 | +0.6% | +0.00 | +0.00 | +0.0089% |
| LINKUSDT | -1.24 | 1.525 | -0.1% | +0.00 | +0.00 | +0.0032% |
| LTCUSDT | -1.08 | 1.788 | +3.4% | +0.00 | +0.00 | +0.0028% |
| TRXUSDT | 0.96 | 1.198 | +1.2% | +0.00 | +0.00 | -0.0166% |
| DOTUSDT | 1.76 | 1.933 | +3.1% | -62.85 | -63.90 | +0.0099% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
