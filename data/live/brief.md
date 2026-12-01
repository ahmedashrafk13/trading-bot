# v9 brief - 2026-12-01 18:47 UTC (signal from the 2026-12-01 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+22.77 (+11.4% of budget); from peak $-4.10

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -1.27 | 2.15 | +2.7% | +0.00 | +0.00 | +0.0046% |
| ETHUSDT | -0.56 | 2.382 | +2.2% | +0.00 | +0.00 | +0.0022% |
| SOLUSDT | -1.01 | 3.252 | +2.9% | +0.00 | +0.00 | +0.0038% |
| BNBUSDT | -0.5 | 2.479 | +1.5% | +0.00 | +0.00 | +0.0061% |
| XRPUSDT | -0.1 | 2.824 | +2.5% | +0.00 | +0.00 | +0.0087% |
| DOGEUSDT | 1.37 | 2.745 | +1.3% | +0.00 | -132.89 | +0.0033% |
| ADAUSDT | 1.08 | 2.364 | +4.0% | +0.00 | +0.00 | +0.0100% |
| AVAXUSDT | -0.8 | 1.545 | +2.3% | +0.00 | +0.00 | +0.0028% |
| LINKUSDT | 0.62 | 1.927 | +0.1% | +0.00 | +0.00 | +0.0011% |
| LTCUSDT | 0.7 | 2.162 | +0.6% | +0.00 | +0.00 | +0.0017% |
| TRXUSDT | -1.12 | 1.014 | -2.3% | +0.00 | +0.00 | -0.0470% |
| DOTUSDT | 0.98 | 1.778 | +4.8% | +0.00 | +0.00 | +0.0038% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
