# v9 brief - 2026-12-06 18:06 UTC (signal from the 2026-12-06 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+99.41 (+49.7% of budget); from peak $+0.00

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.41 | 2.724 | +4.6% | +0.00 | +0.00 | -0.0089% |
| ETHUSDT | -1.17 | 2.099 | +6.1% | +0.00 | +0.00 | -0.0084% |
| SOLUSDT | -2.76 | 2.986 | +8.5% | +78.68 | +0.00 | -0.0089% |
| BNBUSDT | -1.3 | 2.355 | +6.2% | +0.00 | +0.00 | -0.0125% |
| XRPUSDT | -2.24 | 2.311 | +3.8% | +93.93 | +98.18 | +0.0012% |
| DOGEUSDT | -2.97 | 2.003 | +9.5% | +76.32 | +84.77 | +0.0081% |
| ADAUSDT | -0.89 | 2.008 | +4.5% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -1.4 | 1.339 | +5.0% | +0.00 | +0.00 | +0.0100% |
| LINKUSDT | -1.75 | 1.557 | +2.4% | +85.73 | +89.29 | -0.0098% |
| LTCUSDT | -1.68 | 1.789 | +2.9% | +78.46 | +0.00 | -0.0168% |
| TRXUSDT | -1.0 | 0.989 | +2.4% | +0.00 | +200.15 | -0.0018% |
| DOTUSDT | -0.0 | 1.708 | +3.5% | +0.00 | +0.00 | -0.0053% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
