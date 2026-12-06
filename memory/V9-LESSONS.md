# V9 lessons — read every run (kept short by the weekly review)

Evidence-based notes for Claude's judgement. Only the weekly review edits this
file, and only from scorecard numbers, never from a single trade.

- Prior from research (2026-09-24): overriding the signal because "price
  already moved" or "no catalyst" lost money in v1-v8; event risk (hacks,
  delistings, macro prints inside the 6h hold, exchange outages) is where
  discretion can help.
- 2026-12-06 (weeks 1-11, 188 scored runs / 2292 decisions): still 0
  discretionary and 0 NEWS: overrides. Value-add -$1.07 (87 "changes", 38
  helped) is entirely the gate's x0.96 margin scaling, unchanged since 10-19.
  No evidence of skill either way: approve unless there is real event risk
  inside the 6h hold.
- 2026-12-06: drawdowns recover on the strategy's own: live -$40.75 (11-08)
  -> +$98.25 (12-06, new high), scored strategy-alone +$4.75 -> +$72.37, with
  no overrides. Do NOT override to "fix" a drawdown, and do not chase a hot
  streak either.
- 2026-12-06: missed/late runs remain the biggest unmeasured risk. This week
  only 15 of 29 bars traded; live +$72.39 vs scored strategy-alone +$4.46.
  The surplus came from stale holds (BTC/DOT shorts held 27h through the
  12-04/05 crash, 4 longs held 24h+ into 12-06) - unscored luck, not edge;
  on 11-05 the same thing cost ~-$20. On a late run trade straight to the
  current plan, no catch-up trades; log missed bars.
- 2026-11-08: the 5% daily-loss circuit breaker (fired 11-05) is the rail
  working - never route around it; after 00:00 UTC trade straight to plan.
- 2026-10-19..12-05: margin_cap (50%) often blocks a last leg at 5x / 2.4x
  (TRX 11-15, TRX 12-05 13:24); expected, not a fault. BTC lot step 0.001
  rounds BTC below target ($55 vs $90-108 on 12-03).
- 2026-12-06: maker share 78% over 407 groups (backtest assumed 70%); single
  runs dip to 40-50% on fast markets (12-03, 12-04) - maker-first limits
  still work; keep them.
- 2026-12-06: paper (vol 0.80, 2.4x) 30d +97.6% / 60d +54.9% / 90d +60.5%
  (DD -27.4%), far above the tested range's middle. A hot month does not
  change the -40..-50% DD expectation. Keep 9.5% stops and plan sizing.
- 2026-12-06: news_check RED on BNB (12-05, 2 runs) was a false positive (a
  token migration on BNB Chain, not BNBUSDT event risk); approving was right.
  Verify a RED flag is about the traded contract before acting on it.
- 2026-12-06: binance_delist and coindesk feeds were down on several runs
  (8-9/10 sources) - say so when down, and check delistings manually
  (WebSearch) for non-majors.
