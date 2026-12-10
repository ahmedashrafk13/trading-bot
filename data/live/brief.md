# v9 brief - 2026-12-10 06:12 UTC (signal from the 2026-12-10 06:00 bar close)

Budget $200 | vol target 0.8 | gross cap 2.4x | leverage 5x | stop 10%

RISK: P&L since v9 start $+102.11 (+51.1% of budget); from peak $-7.76

Strategy: fade the retail crowd. z_crowd >= +1.5 = crowd long-heavy -> SHORT; <= -1.5 -> LONG. Hold 6h.

| symbol | z_crowd | L/S | 24h | strategy target $ | now $ | funding 8h |
|---|---|---|---|---|---|---|
| BTCUSDT | -2.39 | 1.704 | +2.3% | +71.15 | +48.64 | -0.0040% |
| ETHUSDT | -1.84 | 1.666 | +4.0% | +66.50 | +59.19 | -0.0012% |
| SOLUSDT | -1.5 | 3.092 | +2.0% | +62.97 | +60.78 | +0.0100% |
| BNBUSDT | -1.58 | 2.243 | +0.4% | +71.96 | +67.31 | -0.0039% |
| XRPUSDT | -1.79 | 2.245 | +3.2% | +79.19 | +77.33 | -0.0007% |
| DOGEUSDT | -2.36 | 1.855 | +0.7% | +63.71 | +61.80 | -0.0052% |
| ADAUSDT | -0.96 | 2.03 | +1.9% | +0.00 | +0.00 | +0.0041% |
| AVAXUSDT | -0.8 | 1.423 | +1.7% | +0.00 | +0.00 | -0.0047% |
| LINKUSDT | -1.46 | 1.532 | +3.4% | +0.00 | +71.44 | +0.0035% |
| LTCUSDT | -1.61 | 1.739 | +4.1% | +64.52 | +0.00 | -0.0015% |
| TRXUSDT | 0.16 | 1.104 | +0.9% | +0.00 | +0.00 | -0.0016% |
| DOTUSDT | -1.17 | 1.593 | +5.0% | +0.00 | +0.00 | +0.0006% |

Write data/live/decisions.json (see routines/v9.md), then run `python scripts/v9.py execute`.
