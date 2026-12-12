# v9 brief - 2026-12-12 00:12 UTC (signal from the 2026-12-12 00:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+91.90 (+46.0% of budget); from peak $-17.97

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.72 | 2.336 | +0.1% | +0.00 | +0.00 | -0.0043% |
| ETHUSDT | -0.87 | 1.99 | +0.0% | +0.00 | +0.00 | +0.0020% |
| SOLUSDT | -1.05 | 3.17 | -1.1% | +0.00 | +0.00 | +0.0084% |
| BNBUSDT | -0.77 | 2.339 | +1.1% | +0.00 | +0.00 | -0.0067% |
| XRPUSDT | -1.86 | 2.154 | -0.8% | +81.64 | +79.23 | -0.0024% |
| DOGEUSDT | -2.06 | 1.816 | +0.8% | +67.00 | +65.71 | +0.0100% |
| ADAUSDT | -1.89 | 1.879 | +0.6% | +69.64 | +70.99 | +0.0083% |
| AVAXUSDT | -0.23 | 1.525 | +1.7% | +0.00 | +0.00 | -0.0038% |
| LINKUSDT | -1.28 | 1.534 | +0.7% | +0.00 | +0.00 | +0.0002% |
| LTCUSDT | -1.16 | 1.78 | +7.5% | +0.00 | +57.53 | +0.0022% |
| TRXUSDT | 0.22 | 1.107 | -0.2% | +0.00 | +0.00 | -0.0282% |
| DOTUSDT | 1.59 | 1.889 | +1.9% | -62.85 | +0.00 | -0.0230% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
