# v9 brief - 2026-12-02 18:12 UTC (signal from the 2026-12-02 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+24.09 (+12.0% of budget); from peak $-2.78

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.58 | 3.031 | -1.6% | +0.00 | +0.00 | +0.0049% |
| ETHUSDT | 0.07 | 2.752 | -0.8% | +0.00 | +0.00 | +0.0090% |
| SOLUSDT | 0.2 | 3.543 | -1.3% | +0.00 | +0.00 | +0.0063% |
| BNBUSDT | 0.31 | 2.595 | +0.6% | +0.00 | +0.00 | +0.0066% |
| XRPUSDT | -0.02 | 2.854 | -1.6% | +0.00 | +0.00 | +0.0096% |
| DOGEUSDT | 1.15 | 2.713 | -0.3% | +0.00 | +0.00 | +0.0100% |
| ADAUSDT | 2.13 | 2.655 | -2.2% | -120.22 | -118.39 | +0.0100% |
| AVAXUSDT | -1.03 | 1.488 | -1.3% | +0.00 | +0.00 | +0.0053% |
| LINKUSDT | -2.61 | 1.556 | -1.8% | +126.30 | +125.34 | +0.0020% |
| LTCUSDT | -0.38 | 1.98 | -1.4% | +0.00 | +0.00 | +0.0015% |
| TRXUSDT | -0.93 | 1.028 | +0.8% | +0.00 | +0.00 | -0.0177% |
| DOTUSDT | 1.62 | 1.865 | -0.9% | -133.51 | -133.52 | +0.0063% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
