# v9 brief - 2026-12-12 12:12 UTC (signal from the 2026-12-12 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+94.08 (+47.0% of budget); from peak $-15.80

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -0.76 | 2.311 | +1.6% | +0.00 | +0.00 | +0.0032% |
| ETHUSDT | -0.94 | 1.949 | +0.3% | +0.00 | +0.00 | +0.0031% |
| SOLUSDT | -1.08 | 3.156 | +1.0% | +0.00 | +0.00 | +0.0084% |
| BNBUSDT | -0.62 | 2.358 | +1.5% | +0.00 | +0.00 | +0.0011% |
| XRPUSDT | -1.82 | 2.146 | +0.1% | +81.64 | +80.00 | +0.0100% |
| DOGEUSDT | -1.8 | 1.854 | +0.5% | +67.00 | +66.12 | +0.0031% |
| ADAUSDT | -1.88 | 1.869 | -0.4% | +69.64 | +70.99 | +0.0100% |
| AVAXUSDT | 0.18 | 1.602 | +2.8% | +0.00 | +0.00 | +0.0042% |
| LINKUSDT | -1.26 | 1.531 | +1.6% | +0.00 | +0.00 | +0.0100% |
| LTCUSDT | 0.11 | 1.997 | +6.4% | +0.00 | +0.00 | -0.0254% |
| TRXUSDT | 0.21 | 1.106 | +0.7% | +0.00 | +0.00 | +0.0100% |
| DOTUSDT | 2.0 | 1.942 | -2.5% | -62.85 | -62.04 | -0.0159% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
