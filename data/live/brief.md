# v9 brief - 2026-12-02 12:55 UTC (signal from the 2026-12-02 12:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+22.78 (+11.4% of budget); from peak $-4.09

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.51 | 2.984 | -1.9% | +0.00 | +0.00 | +0.0100% |
| ETHUSDT | 0.04 | 2.737 | -1.6% | +0.00 | +0.00 | +0.0059% |
| SOLUSDT | 0.44 | 3.602 | -1.4% | +0.00 | +0.00 | +0.0004% |
| BNBUSDT | 0.26 | 2.588 | +0.1% | +0.00 | +0.00 | -0.0005% |
| XRPUSDT | 0.82 | 3.016 | -1.5% | +0.00 | +0.00 | -0.0130% |
| DOGEUSDT | 1.21 | 2.724 | -0.3% | +0.00 | +0.00 | +0.0051% |
| ADAUSDT | 1.71 | 2.536 | -1.6% | -120.22 | +0.00 | +0.0100% |
| AVAXUSDT | -1.06 | 1.485 | -2.0% | +0.00 | +0.00 | -0.0160% |
| LINKUSDT | -2.27 | 1.599 | -3.2% | +126.30 | +0.00 | +0.0024% |
| LTCUSDT | -0.06 | 2.033 | -2.9% | +0.00 | +0.00 | +0.0074% |
| TRXUSDT | -1.03 | 1.019 | +0.9% | +0.00 | +0.00 | -0.0009% |
| DOTUSDT | 1.63 | 1.865 | -1.4% | -133.51 | +0.00 | +0.0050% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
