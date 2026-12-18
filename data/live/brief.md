# v9 brief - 2026-12-18 18:12 UTC (signal from the 2026-12-18 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+93.45 (+46.7% of budget); from peak $-16.42

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.05 | 2.58 | -1.3% | +0.00 | +0.00 | +0.0043% |
| ETHUSDT | -2.0 | 1.53 | +0.2% | +65.96 | +0.00 | +0.0081% |
| SOLUSDT | -0.95 | 3.097 | -1.7% | +0.00 | +0.00 | +0.0041% |
| BNBUSDT | -1.11 | 2.263 | -0.7% | +0.00 | +0.00 | +0.0100% |
| XRPUSDT | -0.82 | 2.262 | -1.7% | +0.00 | +0.00 | -0.0223% |
| DOGEUSDT | -1.27 | 1.798 | -1.1% | +0.00 | +0.00 | +0.0054% |
| ADAUSDT | -0.54 | 1.999 | -0.6% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | 2.15 | 1.817 | -0.8% | -74.92 | -74.00 | +0.0033% |
| LINKUSDT | -1.11 | 1.462 | +0.9% | +0.00 | +0.00 | -0.0034% |
| LTCUSDT | 0.79 | 2.099 | -0.6% | +0.00 | +0.00 | +0.0093% |
| TRXUSDT | 0.91 | 1.251 | -0.2% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | 2.61 | 2.248 | -0.4% | -64.61 | -64.88 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
