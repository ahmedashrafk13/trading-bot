# v9 brief - 2026-11-28 18:02 UTC (signal from the 2026-11-28 18:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+23.53 (+11.8% of budget); from peak $-3.34

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | 0.64 | 2.99 | -0.9% | +0.00 | +0.00 | +0.0009% |
| ETHUSDT | -0.13 | 2.652 | -1.6% | +0.00 | +0.00 | -0.0017% |
| SOLUSDT | 0.57 | 3.591 | -2.5% | +0.00 | +0.00 | -0.0069% |
| BNBUSDT | -0.31 | 2.516 | -0.2% | +0.00 | +0.00 | -0.0002% |
| XRPUSDT | 0.46 | 2.912 | -1.3% | +0.00 | +0.00 | +0.0041% |
| DOGEUSDT | 0.92 | 2.663 | -2.7% | +0.00 | +0.00 | -0.0044% |
| ADAUSDT | 1.23 | 2.378 | -3.1% | +0.00 | -108.53 | -0.0085% |
| AVAXUSDT | -1.52 | 1.426 | -3.2% | +104.10 | +0.00 | -0.0149% |
| LINKUSDT | 1.55 | 2.021 | -2.8% | -108.81 | -103.00 | -0.0006% |
| LTCUSDT | 1.39 | 2.265 | -0.5% | +0.00 | +0.00 | -0.0015% |
| TRXUSDT | -1.37 | 1.004 | -0.5% | +0.00 | +0.00 | -0.0401% |
| DOTUSDT | 0.94 | 1.766 | -4.9% | +0.00 | +0.00 | -0.0156% |

DATA WARNINGS:
- BTCUSDT: ratio for the bar close not published yet - using an older 5-min value
- SOLUSDT: ratio for the bar close not published yet - using an older 5-min value
- BNBUSDT: ratio for the bar close not published yet - using an older 5-min value
- DOTUSDT: ratio for the bar close not published yet - using an older 5-min value

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
