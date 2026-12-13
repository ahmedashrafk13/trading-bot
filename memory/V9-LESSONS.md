# V9 lessons — read every run (kept short by the weekly review)

Evidence-based notes for Claude's judgement. Only the weekly review edits this
file, and only from scorecard numbers, never from a single trade.

- Prior from research (2026-09-24): overriding the signal because "price
  already moved" or "no catalyst" lost money in v1-v8; event risk (hacks,
  delistings, macro prints inside the 6h hold, exchange outages) is where
  discretion can help.
- 2026-12-13 (weeks 1-12, 208 scored runs / 2532 decisions): still 0
  discretionary and 0 NEWS: overrides. Value-add -$1.07 (87 "changes", 38
  helped) is entirely the gate's x0.96 margin scaling, unchanged since 10-19.
  No evidence of skill either way: approve unless there is real event risk
  inside the 6h hold.
- 2026-12-13: drawdowns recover on the strategy's own: live -$40.75 (11-08)
  -> +$109.87 (12-09 high) -> +$89.86 (12-11) -> +$93.88 (12-13), all with no
  overrides. Do NOT override to "fix" a drawdown, and do not chase a hot
  streak either.
- 2026-12-13: missed/late runs remain the biggest unmeasured risk. Stale holds
  are luck both ways: 12-04/05 +$28, but 12-08 00/06 missed (8 longs held
  ~23h) about -$10 and 12-11 00/06 missed about -$8; 11-05 about -$20. On a
  late run trade straight to the current plan, no catch-up trades; log missed
  bars.
- 2026-12-13: run `execute` ONCE per bar. Accidental re-runs (12-07, 12-08)
  traded 0 but wrote 12 duplicate zero-fill rows to V9-LOG.csv each, which had
  to be deleted so the bar is scored once. If it happens, dedupe and say so.
- 2026-11-08: the 5% daily-loss circuit breaker (fired 11-05) is the rail
  working - never route around it; after 00:00 UTC trade straight to plan.
- 2026-10-19..12-13: margin_cap (50%) often blocks a last leg at 5x / 2.4x;
  expected, not a fault. BTC lot step 0.001 rounds BTC below target (stuck at
  $47-51 vs $61-80 targets on 6 runs 12-07..12-10) - expected, not a fault.
- 2026-12-13: maker share 78% over 473 groups (backtest assumed 70%); single
  runs dip on fast markets (0% on 12-12 00:12, 43% on 12-09 00:40) - maker-first
  limits still work; keep them.
- 2026-12-13: paper (vol 0.80, 2.4x) 30d +79.1% / 60d +52.6% / 90d +53.3%
  (DD -28.5%), far above the tested range's middle. A hot quarter does not
  change the -40..-50% DD expectation. Keep 9.5% stops and plan sizing.
- 2026-12-13: news_check RED false positives are common: BNB RED on ~10 runs
  12-05..12-10 (BNB Chain token migration, then Bybit BSC v1.8.2 wallet-side
  upgrade) and SOL RED 12-06 (ZETA token migration onto Solana). Approving
  was right every time. Verify a RED flag is about the traded contract (perp
  trading, delisting, exchange outage) before acting on it.
- 2026-12-13: scheduled macro prints inside the hold (FOMC 12-09 19:00, CPI
  12-10 13:30) were approved as AMBER; 1-2 samples, no evidence either way
  that skipping helps - keep approving with stops on.
- 2026-12-13: binance_delist, coindesk and sometimes decrypt feeds were down
  on most runs (7-9/10 sources) - say so when down, and check delistings
  manually (WebSearch) for non-majors.
