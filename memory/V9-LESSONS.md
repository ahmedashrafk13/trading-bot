# V9 lessons — read every run (kept short by the weekly review)

Evidence-based notes for Claude's judgement. Only the weekly review edits this
file, and only from scorecard numbers, never from a single trade.

- Prior from research (2026-09-24): overriding the signal because "price
  already moved" or "no catalyst" lost money in v1-v8; event risk (hacks,
  delistings, macro prints inside the 6h hold, exchange outages) is where
  discretion can help.
- 2026-12-20 (weeks 1-13, 224 scored runs / 2724 decisions): still 0
  discretionary and 0 NEWS: overrides. Value-add -$1.07 (87 "changes", 38
  helped) is entirely the gate's x0.96 margin scaling, unchanged since 10-19.
  No evidence of skill either way: approve unless there is real event risk
  inside the 6h hold.
- 2026-12-13: drawdowns recover on the strategy's own: live -$40.75 (11-08)
  -> +$109.87 (12-09 high) -> +$89.86 (12-11) -> +$93.88 (12-13) -> +$87.21
  (12-16) -> +$93.34 (12-18), all with no overrides. Do NOT override to "fix" a drawdown, and do not chase a hot
  streak either.
- 2026-12-20: missed/late runs remain the biggest unmeasured risk (week 13:
  15/30 bars traded; 7 missed 00/06 UTC bars + 8 lost to the expired key).
  Stale holds are luck both ways: 12-04/05 +$28, 12-08 00/06 about -$10,
  12-11 00/06 about -$8, 11-05 about -$20. On a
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
- 2026-12-20: maker share 77% over 509 groups (backtest assumed 70%); single
  runs dip on fast markets (0% on 12-12 00:12, 43% on 12-09 00:40) - maker-first
  limits still work; keep them.
- 2026-12-27: paper (vol 0.80, 2.4x) 30d +13.7% / 60d +82.5% / 90d +56.5%
  (DD -27.1%), still above the tested range's middle; the 30d pace has cooled
  from +42.5%. A hot quarter does not change the -40..-50% DD expectation.
  Keep 9.5% stops and plan sizing.
- 2026-12-13: news_check RED false positives are common: BNB RED on ~10 runs
  12-05..12-10 (BNB Chain token migration, then Bybit BSC v1.8.2 wallet-side
  upgrade) and SOL RED 12-06 (ZETA token migration onto Solana). Approving
  was right every time. Verify a RED flag is about the traded contract (perp
  trading, delisting, exchange outage) before acting on it.
- 2026-12-20: AMBER flags (FOMC 12-09, CPI 12-10, Retail Sales 12-16, SOL
  app exploit 12-14, ETH research headlines 12-17) were all approved; a handful
  of samples, no evidence either way that skipping helps - keep approving with
  stops on.
- 2026-12-20: coindesk down on every run, binance_delist on several
  (8-9/10 sources) - say so when down, and check delistings
  manually (WebSearch) for non-majors.
- 2026-12-27: Bybit key expired (33004) from 12-19 00:12; the replacement
  (.env changed 12-24 16:16 UTC) is rejected as invalid (10003) - 0 of 56
  bars traded 12-19..12-27. Aborting cleanly (no orders, no raw-API or gate
  workaround, journal entry with OWNER ACTION) is right; keep doing exactly
  that, retry once, do not touch .env. Stops stay on the exchange; once the
  key works, run `status` first to verify legs and stops, then trade straight
  to the current plan (no catch-up). The ~8-day stale ETH long / AVAX+DOT
  shorts drifted ~+$12 on public prices (stops never touched) - luck, not a
  reason to hold stale positions.
