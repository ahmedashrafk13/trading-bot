# v9 brief - 2026-12-11 18:12 UTC (signal from the 2026-12-11 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+92.96 (+46.5% of budget); from peak $-16.91

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.8 | 2.303 | -1.1% | +0.00 | +0.00 | +0.0066% |
| ETHUSDT | -0.84 | 2.007 | -1.6% | +0.00 | +0.00 | +0.0048% |
| SOLUSDT | -1.21 | 3.132 | -3.8% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | -0.68 | 2.353 | +0.2% | +0.00 | +0.00 | +0.0028% |
| XRPUSDT | -1.78 | 2.186 | -3.6% | +81.64 | +78.36 | +0.0094% |
| DOGEUSDT | -2.04 | 1.832 | -1.8% | +67.00 | +65.21 | +0.0018% |
| ADAUSDT | -1.96 | 1.873 | -1.6% | +69.64 | +71.33 | +0.0100% |
| AVAXUSDT | -0.4 | 1.492 | -0.2% | +0.00 | +0.00 | +0.0034% |
| LINKUSDT | -1.3 | 1.534 | -1.8% | +0.00 | +0.00 | +0.0047% |
| LTCUSDT | -1.96 | 1.66 | +13.0% | +62.15 | +0.00 | -0.0109% |
| TRXUSDT | 0.14 | 1.098 | -0.3% | +0.00 | +0.00 | -0.0110% |
| DOTUSDT | 1.01 | 1.825 | +3.3% | +0.00 | +0.00 | +0.0100% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
