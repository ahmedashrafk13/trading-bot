# v9 brief - 2026-12-10 18:13 UTC (signal from the 2026-12-10 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+97.75 (+48.9% of budget); from peak $-12.13

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.52 | 2.008 | -6.5% | +72.47 | +0.00 | +0.0048% |
| ETHUSDT | -1.49 | 1.786 | -2.4% | +0.00 | +0.00 | -0.0031% |
| SOLUSDT | -1.04 | 3.196 | -4.3% | +0.00 | +0.00 | -0.0229% |
| BNBUSDT | -1.4 | 2.262 | -3.4% | +0.00 | +0.00 | +0.0016% |
| XRPUSDT | -1.68 | 2.256 | -1.4% | +81.64 | +0.00 | -0.0044% |
| DOGEUSDT | -2.47 | 1.801 | -2.3% | +67.00 | +66.80 | -0.0068% |
| ADAUSDT | -0.83 | 2.056 | -1.8% | +0.00 | +0.00 | -0.0157% |
| AVAXUSDT | -0.52 | 1.478 | -2.2% | +0.00 | +0.00 | -0.0239% |
| LINKUSDT | -1.4 | 1.533 | -1.8% | +0.00 | +0.00 | +0.0100% |
| LTCUSDT | -1.46 | 1.753 | -0.5% | +0.00 | +0.00 | +0.0068% |
| TRXUSDT | 0.01 | 1.085 | -0.6% | +0.00 | +0.00 | -0.0400% |
| DOTUSDT | -0.52 | 1.665 | +0.3% | +0.00 | +0.00 | +0.0054% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
