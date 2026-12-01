# v9 brief - 2026-12-01 00:37 UTC (signal from the 2026-12-01 00:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+26.55 (+13.3% of budget); from peak $-0.32

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 1.23 | 3.392 | -0.7% | +0.00 | +0.00 | +0.0049% |
| ETHUSDT | -0.06 | 2.674 | +0.6% | +0.00 | +0.00 | +0.0100% |
| SOLUSDT | 1.0 | 3.742 | +1.7% | +0.00 | +0.00 | +0.0100% |
| BNBUSDT | 0.74 | 2.674 | -0.1% | +0.00 | +0.00 | -0.0027% |
| XRPUSDT | 0.42 | 2.923 | +0.4% | +0.00 | +0.00 | +0.0086% |
| DOGEUSDT | 0.98 | 2.667 | +3.2% | +0.00 | +0.00 | +0.0100% |
| ADAUSDT | -0.16 | 2.093 | +2.2% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -1.42 | 1.429 | +3.0% | +0.00 | +0.00 | -0.0101% |
| LINKUSDT | 0.27 | 1.885 | +0.6% | +0.00 | +0.00 | +0.0055% |
| LTCUSDT | 1.3 | 2.264 | +0.5% | +0.00 | +0.00 | +0.0094% |
| TRXUSDT | -1.51 | 0.984 | -1.9% | +390.16 | +0.00 | -0.0916% |
| DOTUSDT | 0.16 | 1.674 | +4.7% | +0.00 | +0.00 | -0.0049% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
