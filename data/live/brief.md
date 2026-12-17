# v9 brief - 2026-12-17 18:12 UTC (signal from the 2026-12-17 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+95.09 (+47.5% of budget); from peak $-14.79

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.69 | 2.253 | +8.4% | +0.00 | +0.00 | +0.0066% |
| ETHUSDT | -2.31 | 1.495 | +13.5% | +68.53 | +0.00 | +0.0085% |
| SOLUSDT | -1.55 | 2.954 | +9.9% | +69.79 | +0.00 | +0.0100% |
| BNBUSDT | -0.95 | 2.292 | +6.7% | +0.00 | +0.00 | +0.0067% |
| XRPUSDT | -1.05 | 2.214 | +8.6% | +0.00 | +0.00 | +0.0080% |
| DOGEUSDT | -1.52 | 1.753 | +11.5% | +69.08 | +73.89 | +0.0100% |
| ADAUSDT | -0.97 | 1.909 | +10.9% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | 2.28 | 1.803 | +10.4% | -74.92 | +0.00 | +0.0039% |
| LINKUSDT | -1.67 | 1.385 | +13.2% | +74.68 | +74.90 | +0.0089% |
| LTCUSDT | 0.74 | 2.089 | +2.1% | +0.00 | +0.00 | -0.0029% |
| TRXUSDT | 1.28 | 1.305 | +1.1% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | 1.54 | 2.011 | +12.1% | -64.61 | +0.00 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
