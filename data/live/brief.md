# v9 brief - 2026-12-07 12:56 UTC (signal from the 2026-12-07 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+101.71 (+50.9% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -2.79 | 1.86 | +5.8% | +63.40 | +0.00 | -0.0006% |
| ETHUSDT | -2.52 | 1.534 | +5.2% | +57.60 | +0.00 | -0.0007% |
| SOLUSDT | -3.09 | 2.87 | +3.7% | +56.68 | +73.78 | -0.0145% |
| BNBUSDT | -1.56 | 2.313 | +3.1% | +62.17 | +0.00 | -0.0043% |
| XRPUSDT | -2.11 | 2.3 | +7.0% | +66.62 | +100.05 | -0.0159% |
| DOGEUSDT | -2.75 | 1.986 | +6.4% | +53.60 | +76.13 | -0.0069% |
| ADAUSDT | -0.65 | 2.058 | +5.3% | +0.00 | +0.00 | +0.0011% |
| AVAXUSDT | -0.98 | 1.414 | +3.7% | +0.00 | +0.00 | -0.0048% |
| LINKUSDT | -1.54 | 1.573 | +2.7% | +62.41 | +88.17 | +0.0015% |
| LTCUSDT | -1.92 | 1.74 | +6.7% | +57.52 | +79.97 | -0.0043% |
| TRXUSDT | -0.84 | 1.002 | +2.5% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | -1.07 | 1.592 | +0.6% | +0.00 | +0.00 | -0.0467% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
