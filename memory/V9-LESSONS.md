# V9 lessons — read every run (kept short by the weekly review)

Evidence-based notes for Claude's judgement. Only the weekly review edits this
file, and only from scorecard numbers, never from a single trade.

- Prior from research (2026-09-24): overriding the signal because "price
  already moved" or "no catalyst" lost money in v1-v8; event risk (hacks,
  delistings, macro prints inside the 6h hold, exchange outages) is where
  discretion can help.
- 2026-11-29 (weeks 1-10, 172 scored runs / 2088 decisions): still 0
  discretionary and 0 NEWS: overrides. Value-add -$1.07 (87 "changes", 38
  helped) is entirely the gate's x0.96 margin scaling, unchanged since 10-19.
  No evidence of skill either way: approve unless there is real event risk
  inside the 6h hold.
- 2026-11-29: drawdowns recover on the strategy's own: live -$40.75 (11-08)
  -> +$25.86 (11-29), scored strategy-alone +$4.75 -> +$67.91, with no
  overrides. Do NOT override to "fix" a drawdown - not overriding through
  weeks 5-7 is what captured weeks 8-10.
- 2026-11-29: missed/late runs remain the biggest measurable cost: live
  +12.9% vs paper 60d +38.9% (gap ~26 pts; 19.5 at 11-22). This week 18 of
  28 bars traded (was ~12) and live +$20.91 ~= scored strategy-alone
  +$22.42, so when a run happens live tracks the strategy. On a late run
  trade straight to the current plan, no catch-up trades; log missed bars.
- 2026-11-08: the 5% daily-loss circuit breaker (fired 11-05) is the rail
  working - never route around it; after 00:00 UTC trade straight to plan.
- 2026-10-19..11-15: margin_cap (50%) often blocks a last leg at 5x / 2.4x
  (e.g. TRX 11-15); expected, not a fault. BTC lot step 0.001 rounds BTC below
  target.
- 2026-11-29: maker share 79% over 360 groups (backtest assumed 70%):
  maker-first limits work; keep them.
- 2026-11-29: paper (vol 0.80, 2.4x) 30d +63.3% / 60d +38.9% / 90d +34.5%
  (DD -27.0%), above the tested range's middle. A hot month does not change
  the -40..-50% DD expectation. Keep 9.5% stops and plan sizing.
- 2026-11-29: the binance_delist feed is down again (URLError on most runs
  11-24..11-29, 9/10 sources ok) - say so when it is down, and check
  delistings manually (WebSearch) for non-majors.
