# V9 weekly reviews

One entry per week, written by `routines/v9-weekly.md`. PROPOSALS here need lab
evidence and the owner's OK. Scheduled runs never enact them.

## 2026-09-27 — week 1 (v9 live since 2026-09-24 15:54 UTC, ~2.7 days)

**P&L**
- Since v9 start (= this week): **+$0.38 (+0.2% of budget)** at review time. That
  includes open SOL uPnL of +$1.69. At the last run (07:25) it was -$1.56.
- Drawdown: $0.00 from peak (review time is the new peak, +$0.38). Worst point
  logged was -$2.05 (-1.0%) at the 09-26 12:12 run.
- Closed trades: DOT +$2.68, LINK -$0.75, ADA -$3.07 (gross). 1 win out of 3.
  SOL long still open ($87, SL 111.52). Fees $0.14 in total.

**Edge re-check (`revalidate`, frozen strategy, vol 0.55, 2.4x cap, 70% maker)**
- 30d +0.4% (DD -9.6%) | 60d -13.1% (DD -19.2%) | 90d **-18.9%** (DD -26.5%).
- Last check (09-24): 30d +1.8% | 60d -8.6% | 90d -20.1%.
- Still inside the tested range (EDGE ALERT would be 90d below about -25%), near its
  bottom. 60d got worse by 4.5 pts.

**Live vs paper**
- Paper over the v9 window (18:00 close 09-24 to 06:00 close 09-27, 11 bars, fees
  and funding included): -0.81% = **-$1.61**. Live at the 06:00-bar run: **-$1.56**.
  The gap of +$0.05 is noise. Execution and overrides cost nothing so far.
  (Scratch computation using `v9.build_panel` + `lab.sim.run_weights`. No tool
  prints this yet, see P2.)

**Claude's decisions (`scorecard`)**
- 96 decisions scored over 8 runs, plus 1 run not scored yet: **108/108 approve,
  0 overrides, value-add $0.00**. No action types to break down.
- 8 runs is below the 60-run minimum, so there is no verdict on skill.
- One factual slip: the runs on 09-25 cited "August PCE Sep 26", but Sep 26 was a
  Saturday. The 09-26 run caught and corrected it. It changed no decision.

**Maker fills**
- **75%** over 8 order groups. The backtest assumed 70%, and the alert line is 40%.
  Entries were 5/5 maker. Exits were 1/3 maker: the DOT and LINK closes filled as
  taker. With only 8 groups this sample is small.

**Alerts**
- No EDGE ALERT. No maker alert. No live-vs-paper alert (needs 4+ weeks).
- **OPS ALERT: schedule adherence.** The bot should have acted on 11 bars (18:00
  09-24 through 06:00 09-27). It acted on 8 of them. **All three 00:00-UTC bars
  were missed**:
  - 09-25: no run at all.
  - 09-26: the 00:11 run wrote decisions but never executed or committed.
  - 09-27: no run at all.

  Also, 5 of the 8 scheduled runs started more than 30 min late (+32m, +68m, +78m,
  +99m, +122m), and there was one off-schedule re-run (09-25 23:18).
  - Cost so far: two of the missed bars would not have changed the book. The 09-26
    one would have closed DOT, which stayed open ~8h longer. It happened to gain
    ~$0.37: paper would have closed at ~1.2128, live closed at 1.2215.
  - Why it matters: the lab's timing-luck test found that the 6h candle alignment
    alone moves lockbox results between -21% and +66%/yr. Runs 1-2h late trade an
    alignment that was never tested.
  - Owner action: check why the 00:07 UTC (05:07 PKT) run fails, and why runs start
    late. The repo does not show the cause. Check the scheduler and whether the PC
    sleeps or the app is closed overnight. This is not a strategy change.

**Proposals (owner decides; none enacted)**
- Strategy (signal, threshold, vol target, universe): **no change proposed.** 2.7
  live days give no evidence. Keep the pre-committed rule: if the 90d paper return
  drops below -25%, write an EDGE ALERT and recommend lowering the risk level or
  pausing.
- P1 (tooling, `scripts/v9.py`, owner edit): make `scorecard`/`status` report
  **missed and late bars**. Count the bars since start with no logged run, plus
  each run's delay after the bar close. Today the scorecard only scores the runs
  that happened, so the cost of missed runs is invisible. Test: on the current
  log it should report 3 missed bars (00:00 on 09-25, 09-26, 09-27).
- P2 (tooling, `scripts/v9.py`, owner edit): add `revalidate --since-start`. It
  would print the paper return over the live window next to live P&L, so the
  weekly live-vs-paper gap is reproducible without a scratch script. Test: it
  should reproduce -$1.61 for the 11 bars ending at the 09-27 06:00 close.

## 2026-10-04 — week 2 (v9 live since 2026-09-24 15:54 UTC, ~9.7 days)

**P&L**
- Since v9 start: **-$7.26 (-3.6% of budget)** at review time (08:4x UTC). That
  includes the open XRP short's uPnL of -$1.46.
- This week: **-$7.64**. The 09-27 review stood at +$0.38.
- Drawdown: **-$7.65 from the peak** (-3.8%). The worst logged run was -$9.18
  (-4.6%) at 10-02 07:42.
- Fees: $0.66 in total since start. Risk level was raised to vol 0.80 on 10-02.
  The first run at the new level was 10-02 18:13.

**Edge re-check (`revalidate`, frozen strategy, vol 0.80, 2.4x cap, 70% maker)**
- 30d -4.0% (DD -14.3%) | 60d -9.3% (DD -18.6%) | 90d **-15.5%** (DD -22.5%).
- Last week (vol 0.55): 30d +0.4% | 60d -13.1% | 90d -18.9%. The 90d figure
  improved even at the higher vol. The 30d figure turned negative.
- **No EDGE ALERT.** The line is 90d below about -25%, so it is 9.5 pts inside the range.

**Live vs paper** (scratch: `v9.build_panel` + `lab.sim.run_weights`, vol 0.55
until the 10-02 12:00 close and 0.80 after; it reproduces last week's -$1.61 at
the 09-27 06:00 close)
- Paper from the 09-24 18:00 close to the 10-04 06:00 close: **-2.07% = -$4.13**
  (DD -4.6%). This week alone: -$2.52.
- Live: **-$7.26**. The gap is about **-$3.1**. Claude made 0 overrides, so
  overrides did not cause it. Likely sources:
  - Missed and late runs (below). Paper changed position on bars that live
    skipped. Examples: LINK close and XRP open at 10-03 00:00/06:00, which live
    did at 12:45.
  - BTC qty floor: the 10-02 target of 0.0018 BTC was floored to 0.001.
  - Market-fallback fills.
- The pre-committed live-vs-paper alert needs 4+ weeks, so this is not an alert
  yet. Watch item.

**Claude's decisions (`scorecard`)**
- 360 decisions over 30 runs: **360/360 approve, value-add $0.00**. No action types
  to break down. news-driven line: 0 overrides, $0.00.
- 30 runs is below the 60-run minimum, so there is still no verdict on skill.

**Maker fills**
- **81% over 37 order groups** (assumed 70%; alert below 40%). Market fallback
  mostly happens on exits (10-01 00:00 run 0/2 maker, 10-03 18:13 run 1/2).

**Alerts**
- No EDGE ALERT, no maker alert, no live-vs-paper alert (needs 4+ weeks).
- **OPS ALERT (worse than week 1): schedule adherence.**
  - 39 bars since start (09-24 18:00 → 10-04 06:00). **10 had no run**:
    - 00:00 on 09-25, 09-26, 09-27, 09-28, 10-03, 10-04
    - 18:00 on 09-27
    - 06:00 on 09-28, 10-03, 10-04
  - Of the 29 bars that did get a run, **10 started more than 30 min late**:
    +75, +106, +129, +39, +85, +320, +227, +102, +227 and +45 min.
  - The 00:00-UTC slot (05:07 PKT) fails most often: 6 of 10 since start.
- **OPS ALERT: position off strategy right now.**
  - The frozen strategy's target has been **flat since the 10-04 00:00 close**,
    and it is still flat at 06:00.
  - Live still holds an **XRP short of 89.4 (~$134, SL 1.6318)** because neither
    run happened.
  - This review places no orders. The 12:07 UTC run should close it. If that run
    is missed too, the owner may want to close it by hand.
- **CONFIG NOTE: uncommitted live config.**
  - Several files have uncommitted working-tree edits: `scripts/v9.py`,
    `scripts/checks.py`, `CLAUDE.md` and both routines.
  - The live code runs vol 0.80, **gross cap 2.4x, leverage 5x, stop 9.5%**.
    `checks.py` MARGIN_CAP was changed 0.50 → **0.60**.
  - CLAUDE.md says gross ≤ 2.0x, 4x leverage, 12% stop, margin ≤ 50%.
  - The STOP_PCT comment cites "25% liquidation distance at 4x", but LEVERAGE = 5.
  - 9.5% at 5x passes the gate (half of 20% = 10%), but the lab's stop study
    tested 8% and 12%, not 9.5%.
  - This review did not touch these files. The owner should decide the intended
    setup and commit it.

**Proposals (owner decides; none enacted)**
- Strategy (signal, threshold, vol target, universe): **no change proposed.**
  - 9.7 live days is noise.
  - The paper 90d is inside the tested range.
  - The pre-committed EDGE ALERT rule stands.
- P3 (config, owner): make the documented and the running config the same.
  - Either restore the lab-tested 4x / 12% / 2.0x setup (2.0x at 4x = 50%
    margin, so MARGIN_CAP can go back to 0.50), or document 5x / 9.5% / 2.4x /
    0.60.
  - If keeping 9.5%, confirm it in the lab: rerun
    `backtest/lab/strategies/_stop_study.py` with a 9.5% stop at 5x / 2.4x on
    dev (walk-forward), then make one lockbox look.
  - Then commit `scripts/v9.py` and `scripts/checks.py`, and run
    `python scripts/test_checks.py`.
- P1 (still open): `scorecard`/`status` should report missed and late bars.
  - Test: on the current log it should report 10 missed bars of 39.
- P2 (still open): `revalidate --since-start`, so the live-vs-paper figure is
  reproducible. Test: it should print -$4.13 to the 10-04 06:00 close, with
  vol switching to 0.80 at 10-02 18:00.
- Ops (owner): fix the scheduler, the most urgent item this week. Find out why
  the 00:07 UTC run fails and why runs start late: PC sleep, the app being
  closed, or task queueing. Missed bars are now the largest measurable cost
  (~-$3 vs paper).

## 2026-10-11 — week 3 (v9 live since 2026-09-24 15:54 UTC, ~16.7 days)

**Measure**
- P&L since v9 start: **-$3.14 (-1.6% of budget)**; this week **+$4.12** (from -$7.26 at the 10-04 review). From peak: -$3.53.
- Open: AVAX long $72, LTC long $108, SOL short $120, all with stops.
- Scorecard: 54 runs / 648 decisions. Strategy alone +$8.80 gross, with Claude +$8.66, **value-add -$0.14**.
  - All 30 "changed" decisions are `approve*0.96` = execute's margin scaling of the book (2.0x gross at 4x = 50% margin, scaled to 96%), not Claude's judgement. 16/30 helped. Real discretionary overrides: 0. NEWS: overrides: 0.
- Maker-fill share **78% over 88 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.0x): 30d **+0.5%** (DD -12.5%), 60d **+3.2%** (DD -14.2%), 90d **-5.9%** (DD -18.6%). All improved vs 10-04 (-4.0 / -9.3 / -15.5).
- Live vs paper: scorecard strategy-alone is +$8.80 gross over scored runs vs live -$3.14 net; the gap is fees + bars with no/late run (24 runs this week vs 28 bars; several 2-5h late), not overrides.

**Judge**
- 90d paper -5.9% > -25% → inside tested range. **No EDGE ALERT.**
- Maker share 78% ≥ 40% → fee assumption holds.
- Claude value-add: -$0.14 over 54 runs, below the 60-run minimum and caused by margin scaling only → no lesson yet.
- NEWS-driven line: 0 overrides, $0.
- Config: the 10-04 CONFIG NOTE is resolved — code now matches CLAUDE.md (vol 0.80, gross 2.0x, 4x, 12% stop, MARGIN_CAP 0.50) and is committed. P3 closed.
- Ops: missed/late runs continue (e.g. 10-10 00:00 missed, 06:00/12:00 runs ~2.5h late). Still the largest measurable cost.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** (16.7 live days; paper inside range and recovering).
- P1 (open): scorecard/status should report missed and late bars.
- P2 (open): `revalidate --since-start` for a reproducible live-vs-paper figure.
- P4 (new, tooling): scorecard should not count the gate's uniform `*0.96` scaling as a Claude override (it inflates "changed decisions" with non-judgement noise). Test: on the current log, changed decisions → 0, value-add → $0.00.
- Ops (owner): fix the scheduler (late/missed 00:07 and 06:07 UTC runs).

## 2026-10-19 — week 4 (v9 live since 2026-09-24 15:54 UTC, ~24.8 days; review ran Mon, a day late)

**Measure**
- P&L since v9 start: **-$0.09 (-0.0% of budget)**; this week **+$3.05** (from -$3.14 at 10-11). From peak: -$4.08.
- Open: shorts TRX $180, BNB $87, BTC $82, XRP $53, SOL $52, all with SL (uPnL ~+$0.04).
- Scorecard: 77 runs / 948 decisions. Strategy alone +$22.47 gross, with Claude +$21.40, **value-add -$1.07** (87 changed, 38 helped) - all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **79% over 149 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.4x): 30d **+3.9%** (DD -8.4%), 60d **-3.8%** (DD -14.3%), 90d **-10.4%** (DD -20.8%).
- Live vs paper: scored strategy-alone +$22.47 gross vs live -$0.09 net. Gap ~$22 = fees/funding + missed/late bars, not overrides (none).

**Judge**
- 90d paper -10.4% > -25% → inside tested range. **No EDGE ALERT.**
- Maker share 79% ≥ 40% → fee assumption holds.
- Claude value-add negative over 77 runs, but entirely margin-scaling noise (see P4) → no "override less" lesson; there are no overrides.
- NEWS-driven line: 0 overrides, $0.
- **OPS ALERT:** last run 2026-10-17 00:20 UTC; no runs for ~2.4 days (~9 bars). Positions held stale with stops. Scheduler/PC problem is worse than before.
- Config 10-16 (5x / 9.5% / 2.4x) is committed and matches CLAUDE.md; margin_cap blocked top-ups 4 times this week (expected at 2.4x/5x vs 50% cap).

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed.**
- Ops (owner, URGENT): restore the 6h runs - check whether the PC/app was off or asleep since 10-17.
- P1 (open): scorecard/status report missed and late bars.
- P2 (open): `revalidate --since-start` for a reproducible live-vs-paper figure.
- P4 (open): scorecard must not count the gate's uniform x0.96 scaling as a Claude override.
- P5 (new, lab): explain the ~$22 live-vs-scored gap - split into fees, funding, and missed bars. Test: reconstruct from `fills` + funding history for 09-24..10-19.

## 2026-10-25 — week 5 (v9 live since 2026-09-24 15:54 UTC, ~30.7 days)

**Measure**
- P&L since v9 start: **-$23.99 (-12.0% of budget)**; this week **-$23.90** (from -$0.09 at 10-19). From peak: -$27.98.
- Open: shorts XRP $95, SOL $91, BTC $161; longs ADA $62, AVAX $56; all with SL (uPnL ~+$0.69).
- Scorecard: 95 runs / 1164 decisions. Strategy alone **+$3.31** gross (was +$22.47), with Claude +$2.25, **value-add -$1.07** (87 changed, 38 helped) - unchanged; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **79% over 196 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.4x): 30d **-14.5%** (DD -20.5%), 60d **-12.8%** (DD -20.5%), 90d **-20.5%** (DD -26.0%).
- Live vs paper: live -12.0% over ~31d vs paper 30d -14.5% → live is not lagging paper this month; the week's loss is the strategy's (scored strategy-alone -$19 gross), not execution or overrides.

**Judge**
- 90d paper -20.5% > -25% → still inside tested range, **no EDGE ALERT**, but within ~4.5 pts of the line (was -10.4% a week ago). WATCH: if next week's 90d falls below -25%, the routine requires an EDGE ALERT and a recommendation to lower risk or pause.
- Maker share 79% ≥ 40% → fee assumption holds.
- Claude value-add negative over 95 runs, but entirely margin-scaling noise (P4) → no "override less" lesson; there are no overrides.
- NEWS-driven line: 0 overrides, $0.
- Ops: 18 scored runs this week vs ~28 bars; several 3-4.7h late, 06:00/12:00 bars missed repeatedly; last run 10-24 10:37 UTC (~4 bars missed before this review). Better than week 4's 2.4-day outage, still the main ops cost.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - a 1-month -12% is within the stated -40..-50% DD expectation; no lab evidence for a change.
- Owner FYI (not a proposal to act now): paper 90d is approaching the pre-committed alert line at the "very high" risk level (vol 0.80). Size menu (`backtest/lab/results/_size_menu_*.json`) shows vol 0.55 as the tested lower-risk option if the owner prefers to de-risk pre-emptively.
- Ops (owner): restore reliable 6h runs (06:07 / 12:07 UTC most often missed).
- P1, P2, P4, P5 (open, unchanged).

## 2026-11-01 — week 6 (v9 live since 2026-09-24 15:54 UTC, ~37.7 days)

**Measure**
- P&L since v9 start: **-$25.54 (-12.8% of budget)**; this week **-$1.55** (from -$23.99 at 10-25). From peak: -$29.53.
- Open: longs DOGE $115, DOT $69; short BTC $156; all with SL (uPnL ~-$1.76).
- Scorecard: 112 runs / 1368 decisions. Strategy alone **+$7.66** gross (was +$3.31), with Claude +$6.59, **value-add -$1.07** (87 changed, 38 helped) - unchanged; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **80% over 251 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.4x): 30d **-15.4%** (DD -26.2%), 60d **-13.7%** (DD -26.2%), 90d **-23.1%** (DD -29.6%).
- Live vs paper: live -12.8% over ~38d vs paper 30d -15.4% → live not lagging paper; strategy-alone gross +$7.66 vs live net -$25.54 gap still unexplained in detail (P5).

**Judge**
- 90d paper -23.1% > -25% → inside tested range, **no EDGE ALERT**, but only 1.9 pts from the line (was -20.5%). Next week below -25% triggers an EDGE ALERT.
- Maker share 80% ≥ 40% → fee assumption holds.
- Value-add negative over 112 runs, entirely margin-scaling noise (P4) → no "override less" lesson; no overrides exist.
- NEWS-driven line: 0 overrides, $0.
- Ops: 17 scored runs this week vs ~28 bars; 10-28 00/06/12 missed, 10-29 none logged, last run 10-30 16:25 UTC (~6 bars missed before this review).

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - no lab evidence for one.
- Owner FYI: paper 90d is at the edge of the tested range at vol 0.80; vol 0.55 is the tested lower-risk option in `_size_menu_*.json` if the owner wants to de-risk before the alert fires.
- Ops (owner, URGENT): runs keep missing for 1-2 days; check PC sleep / app uptime.
- P1, P2, P4, P5 (open, unchanged).

## 2026-11-08 — week 7 (v9 live since 2026-09-24 15:54 UTC, ~44.6 days; review ran 17:15 UTC, ~8.6h late)

**Measure**
- P&L since v9 start: **-$40.75 (-20.4% of budget)**; this week **-$15.21** (from -$25.54 at 11-01). From peak: -$44.74.
- Open: shorts BTC $227, SOL $142; both with SL (uPnL ~+$2.36).
- Scorecard: 124 runs / 1512 decisions. Strategy alone **+$4.75** gross (was +$7.66), with Claude +$3.69, **value-add -$1.07** (87 changed, 38 helped) - unchanged since 10-19; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **79% over 280 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.4x): 30d **-22.9%** (DD -27.0%), 60d **-20.3%** (DD -27.0%), 90d **-22.7%** (DD -27.0%).
- Live vs paper: live -20.4% over ~45d vs paper 60d -20.3% / 30d -22.9% → live tracks paper; execution and overrides are not the cost.
- The week's loss: 11-05 the signal's ETH long (~2420 → 2252) and LTC long (56.05 → 51.84) lost ~-$23 into a -6% day while held 00:12 → 15:54 through two missed bars; 9.5% stops not hit. Realized -$14.15 tripped the 5% daily circuit breaker; the strategy's 6 shorts at 18:12 were blocked until 00:00 UTC (small cost: ETH fell 2252 → ~2224 by the next run).

**Judge**
- 90d paper -22.7% > -25% → inside tested range, **no EDGE ALERT**, 2.3 pts from the line (third week within 5 pts: -20.5, -23.1, -22.7). 30d (-22.9%) is now as bad as 90d.
- Loss guard: -20.4% vs the -35% REVIEW flag → not triggered.
- Maker share 79% ≥ 40% → fee assumption holds.
- Value-add negative over 124 runs, entirely margin-scaling noise (P4) → no "override less" lesson; no overrides exist.
- NEWS-driven line: 0 overrides, $0. AMBER flags were stale hack/KOSPI headlines; `binance_delist` feed down 11-03..11-05.
- **OPS:** 12 runs this week vs ~28 bars (missed: 11-05 06/12, 11-06 00/06, 11-07 00/06/12, 11-08 00/06/12; 11-02/03/05 runs 2-5h late). Worst week since week 4. Last run 11-07 18:10 UTC.
- P5 evidence: scored strategy-alone fell only -$2.91 this week while live fell -$15.21. `scorecard` scores each decision over its 6h window only, so losses during stale holds after missed runs (11-05 06:00 → 15:54) are unscored. That, plus fees/funding, explains most of the +$4.75 scored vs -$40.75 live gap.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - a -20% 6-week drawdown is inside the stated -40..-50% DD expectation and there is no lab evidence for a change.
- Owner FYI (repeated): paper 90d has hovered just above the -25% alert line for 3 weeks at vol 0.80. Vol 0.55 is the tested lower-risk option (`backtest/lab/results/_size_menu_*.json`) if the owner wants to de-risk before the alert fires.
- Ops (owner, URGENT): fix the scheduler / PC uptime - 16 of ~28 bars missed this week, and this review itself ran ~8.6h late.
- P5 (update, tooling): make `scorecard` also score the stale-hold hours (from the 6h window end to the next run) for both strategy and live, so the scored-vs-live gap closes. Test: on the current log the stale-hold line for 11-05 should show about -$20 for the ETH/LTC longs.
- P1, P2, P4 (open, unchanged).

## 2026-11-15 — week 8 (v9 live since 2026-09-24 15:54 UTC, ~51.7d; review ran ~08:40 UTC, on time)

**Measure**
- P&L since v9 start: **-$2.59 (-1.3% of budget)**; this week **+$38.16** (from -$40.75 at 11-08). From peak: -$6.58.
- Open: DOGE long $104, BNB long $124, ADA short $92; all with SL (uPnL ~+$0.84).
- Scorecard: 140 runs / 1704 decisions (+16 runs). Strategy alone **+$42.64** gross (was +$4.75), with Claude +$41.58, **value-add -$1.07** (87 changed, 38 helped) - unchanged since 10-19; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **79% over 309 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.4x): 30d **-2.7%** (DD -23.4%), 60d **+0.4%** (DD -27.0%), 90d **+1.3%** (DD -27.0%).
- Live vs paper: live -1.3% over ~52d vs paper 60d +0.4% → gap ~1.7 pts (fees/funding + stale holds); execution and overrides are not the cost.

**Judge**
- 90d paper +1.3% > -25% → inside tested range, **no EDGE ALERT** (was 2.3 pts from the line last week; now 26 pts clear).
- Loss guard: -1.3% vs -35% REVIEW → not triggered.
- Maker share 79% ≥ 40% → fee assumption holds.
- Value-add negative over 140 runs, entirely margin-scaling noise (P4) → no "override less" lesson.
- NEWS-driven line: 0 overrides, $0. `binance_delist` feed down most runs this week.
- **OPS:** ~16 runs vs ~28 bars; 00:00/06:00 bars missed most days (11-08/09/10/11), several late runs (1-5h). Improved vs week 7 (12) but still ~40% missed.
- Note: still below +22%/yr pace (~+3%/yr would need ~+$6.4 over 52d); one good week does not change the expectation of -40..-50% DDs.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - no lab evidence.
- Owner FYI: de-risk prompt from weeks 6-7 is no longer pressing (paper 90d +1.3%).
- Ops (owner, URGENT, repeated): fix scheduler / PC uptime - early-UTC bars keep missing.
- Ops: `binance_delist` feed down since ~11-03; worth a look at `scripts/news_check.py` source URL (owner/dev task, not a scheduled-run edit).
- P1, P2, P4, P5 (open, unchanged).

## 2026-11-22 — week 9 (v9 live since 2026-09-24 15:54 UTC, ~58.7d; review ran ~08:40 UTC, on time)

**Measure**
- P&L since v9 start: **+$4.95 (+2.5% of budget)**; this week **+$7.54** (from -$2.59 at 11-15). From peak: -$9.15.
- Open: ADA short $144 (uPnL +$5.49, SL 0.1523), SOL short $156 (uPnL -$2.97, SL 75.89).
- Scorecard: 152 runs / 1848 decisions (+12 runs). Strategy alone **+$45.49** gross (was +$42.64), with Claude +$44.43, **value-add -$1.07** (87 changed, 38 helped) - unchanged since 10-19; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **78% over 324 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.4x): 30d **+40.9%** (DD -11.5%), 60d **+22.0%** (DD -27.0%), 90d **+18.7%** (DD -27.0%).
- Live vs paper: live +2.5% over ~59d vs paper 60d +22.0% → gap **~19.5 pts**, up from ~1.7 last week.

**Judge**
- 90d paper +18.7% > -25% → inside tested range, **no EDGE ALERT**.
- Loss guard: not triggered.
- Maker share 78% ≥ 40% → fee assumption holds.
- **Live far below paper (4+ weeks: -1.3 vs +0.4 last week, now +2.5 vs +22.0).** Not overrides (value-add only -$1.07, no discretionary overrides) and not maker fills (78%). The cost is **missed runs**: paper trades every 6h bar; live missed ~16 of ~28 bars this week (only 12 scored runs; e.g. 11-16..17 partial, 11-18 00/06, 11-19 12/18 several late, and **nothing since 11-20 18:13** - ~7 bars missed before this review). The 30d paper +40.9% mostly came from trades live never placed. Scored strategy-alone (+$45.49 gross, only scored windows) vs live net +$4.95 = ~$40 of fees/funding + stale holds (P5).
- Value-add negative over 152 runs, entirely margin-scaling noise (P4) → no "override less" lesson.
- NEWS-driven line: 0 overrides, $0. Feeds 10/10 ok on recent runs.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - paper is well inside (above) the tested range; no lab evidence for a change.
- Ops (owner, URGENT, repeated 4 weeks): the scheduler / PC uptime is now the measurable cost - ~19 pts of return vs paper over 60d. No runs since 11-20 18:13 UTC. Options: keep the PC awake, or move the 6h routine to an always-on host / cloud schedule.
- P5 (tooling, open): score stale-hold hours and missed bars in `scorecard` so the live-vs-paper gap is attributed in $.
- P1, P2, P4 (open, unchanged).

## 2026-11-29 — week 10 (v9 live since 2026-09-24 15:54 UTC, ~65.7d; review ran ~08:40 UTC, on time)

**Measure**
- P&L since v9 start: **+$25.86 (+12.9% of budget)**; this week **+$20.91** (from +$4.95 at 11-22). From peak: -$1.01 (new high this week).
- Open: LINK short $122 (uPnL +$5.23, SL 9.88), LTC short $125 (uPnL +$1.91, SL 47.9).
- Scorecard: 172 runs / 2088 decisions (+20 runs). Strategy alone **+$67.91** gross (was +$45.49; week +$22.42), with Claude +$66.84, **value-add -$1.07** (87 changed, 38 helped) - unchanged since 10-19; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **79% over 360 groups** (assumed 70%).
- Paper (frozen, vol 0.80, 2.4x): 30d **+63.3%** (DD -7.7%), 60d **+38.9%** (DD -27.0%), 90d **+34.5%** (DD -27.0%).
- Live vs paper: live +12.9% over ~66d vs paper 60d +38.9% → gap **~26 pts** (was ~19.5). This week live +$20.91 ≈ scored strategy-alone +$22.42 → when runs happen, live tracks the strategy; the gap is bars never traded (+ fees/funding, P5).

**Judge**
- 90d paper +34.5% > -25% → inside (above) tested range, **no EDGE ALERT**.
- Loss guard: not triggered (+12.9%).
- Maker share 79% ≥ 40% → fee assumption holds.
- **Live far below paper (5th week).** Not overrides (-$1.07, all margin scaling) and not fills (79% maker). Cause: missed runs. This week 18 of 28 bars traded (was ~12): missed 11-22 18, 11-24 00/06, 11-26 00/06, 11-27 00, 11-28 00/06/12, 11-29 06; several runs 1-5h late (11-23 00/12, 11-24 12, 11-25 00/12, 11-26 12, 11-27 06). Improving, still ~36% missed.
- Value-add negative over 172 runs, entirely margin-scaling noise (P4) → no "override less" lesson; no overrides exist.
- NEWS-driven line: 0 overrides, $0. `binance_delist` feed down again (URLError on most runs 11-24..11-29; 9/10 sources ok at review).
- Note: a hot month (paper 30d +63%) does not change the plan of ~+20-25%/yr with -40..-50% DDs.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - paper is well above the tested range's middle; no lab evidence for a change.
- Ops (owner, URGENT, repeated 5 weeks): missed bars are the measurable cost (~26 pts vs paper over 60d). 00:00/06:00 UTC bars are missed most (PKT 05:00/11:00 - PC asleep / app closed?). Options: keep the PC awake, or move the 6h routine to an always-on host / cloud schedule.
- Ops (dev task, not a scheduled-run edit): `binance_delist` source in `scripts/news_check.py` failing again (URLError) - check the URL / endpoint.
- P5 (tooling, open): score stale-hold hours and missed bars in `scorecard` so the live-vs-paper gap is attributed in $.
- P1, P2, P4 (open, unchanged).

## 2026-12-06 — week 11 (v9 live since 2026-09-24 15:54 UTC, ~72.9d; review ran ~18:00 UTC, ~9.4h LATE)

**Measure**
- P&L since v9 start: **+$98.25 (+49.1% of budget)**; this week **+$72.39** (from +$25.86 at 11-29). From peak: $0.00 (new high; includes ~+$26 uPnL).
- Open (all with SL): TRX long $200 (uPnL +4.63), LINK long $89 (+5.02), XRP long $98 (+6.73), DOGE long $84 (+9.75) = $471 gross (2.36x budget), opened 12-05 13:24/18:12 and held stale since 12-05 18:12 (no run since).
- Scorecard: 188 runs / 2292 decisions (+16 runs). Strategy alone **+$72.37** gross (was +$67.91; week **+$4.46**), with Claude +$71.30, **value-add -$1.07** (87 changed, 38 helped) - unchanged since 10-19; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **78% over 407 groups** (assumed 70%); single runs dipped to 40% (12-03 15:18) and 50% (12-04 09:34) in the sell-off.
- Paper (frozen, vol 0.80, 2.4x): 30d **+97.6%** (DD -7.7%), 60d **+54.9%** (DD -27.0%), 90d **+60.5%** (DD -27.4%).
- Live vs paper: live +49.1% over ~73d vs paper 60d +54.9% / 90d +60.5% → gap **~6-11 pts** (was ~26). The gap did not close through better execution: live +$72.39 this week vs scored strategy-alone +$4.46 - the ~$68 surplus is **unscored stale-hold P&L** (BTC/DOT shorts + LINK long held ~27h from 12-04 09:34 to 12-05 13:24 through the BTC drop to ~$42K: +$28; the 4 longs held since 12-05 18:12 into 12-06: ~+$20 more). Same mechanism lost ~-$20 on 11-05. Luck, not edge.
- Market: BTC sell-off 12-03..12-05 (quantum-security headlines + liquidations, 28-month low); strategy faded crowd longs into the drop, then crowd shorts (XRP z -4.75) into the bounce.

**Judge**
- 90d paper +60.5% > -25% → inside (far above) tested range, **no EDGE ALERT**. Paper 30d +97.6% is a hot streak above the tested range's upper side; it does not change the -40..-50% DD expectation.
- Loss guard: not triggered (+49.1%).
- Maker share 78% ≥ 40% → fee assumption holds.
- Live vs paper: no longer "far below" (gap ~6-11 pts), but only because stale holds happened to pay. Not overrides (-$1.07, margin scaling) and not fills (78%).
- Value-add negative over 188 runs, entirely margin-scaling noise (P4) → no "override less" lesson; no overrides exist.
- NEWS-driven line: 0 overrides, $0. RED flag on BNB (12-05 13:24 and 18:12) was a false positive (0G token migration on BNB Chain, not BNBUSDT) - correctly approved. Feeds: binance_delist and coindesk down on several runs (8-9/10 sources).
- **OPS (worse):** 15 of 29 bars traded (11-29 12:00 → 12-06 12:00), vs 18/28 last week. Missed: 11-30 00/06, 12-01 06, 12-02 00/06, 12-03 00, 12-04 00/12/18, 12-05 00/06, 12-06 00/06/12. Late (≥45m): 11-30 12 (4h), 12-01 12 (3.3h), 12-01 18, 12-02 12, 12-03 06 (3.3h), 12-03 12 (3.3h), 12-04 06 (3.5h), 12-05 12 (1.3h). Two gaps of 24h+ with 2.4x gross on. This review itself ran ~9.4h late.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - paper far above the tested range; no lab evidence for a change.
- Ops (owner, URGENT, repeated 6 weeks): fix the scheduler / PC uptime. Missed bars now mean 24h+ unmanaged holds at ~2.4x gross (stops are the only protection). This week they paid; on 11-05 they cost ~-$20. Options: keep the PC awake 24/7, or move the 6h routine to an always-on host / cloud schedule.
- Ops (dev task, not a scheduled-run edit): `scripts/news_check.py` - (a) BNB RED false positive: "BNB Chain" token news should not match BNBUSDT event risk; (b) binance_delist and coindesk sources keep failing.
- P5 (tooling, open, more pressing): score stale-hold hours and missed bars in `scorecard`. Test: this week's stale-hold line should show ~+$28 for 12-04 09:34→12-05 13:24 and the 11-05 line ~-$20.
- P1, P2, P4 (open, unchanged).

## 2026-12-13 — week 12 (v9 live since 2026-09-24 15:54 UTC, ~79.7d; review ran ~08:40 UTC, on time)

**Measure**
- P&L since v9 start: **+$93.88 (+46.9% of budget)**; this week **-$4.37** (from +$98.25 at 12-06). From peak: **-$15.99** (peak ~+$109.87 on 12-09 18:12; low +$89.86 on 12-11 14:56).
- Open (both with SL): ADA long $71 (uPnL +1.59, SL 0.1107), DOT short $65 (uPnL -1.66, SL 0.5953).
- Scorecard: 208 runs / 2532 decisions (+20 runs). Strategy alone **+$51.17** gross (was +$72.37; week **-$21.20**), with Claude +$50.10, **value-add -$1.07** (87 changed, 38 helped) - unchanged since 10-19; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS: (V9-LOG.csv: every row this week `approve`).
- Maker-fill share **78% over 473 groups** (assumed 70%); single runs 0% (12-12 00:12) and 43% (12-09 00:40).
- Paper (frozen, vol 0.80, 2.4x): 30d **+79.1%** (DD -10.4%), 60d **+52.6%** (DD -27.0%), 90d **+53.3%** (DD -28.5%).
- Live vs paper: live +46.9% over ~80d vs paper 60d +52.6% / 90d +53.3% → gap **~6 pts** (was ~6-11).
- Market: crowd stayed short-heavy all week (up to 8 longs, z down to -3.6) through the FOMC (12-09) / sticky CPI (12-10) sell-off (BTC -6.5% 24h on 12-10); book was mostly long, gave back ~$20 from the 12-09 high, then flattened to 2-4 legs.

**Judge**
- 90d paper +53.3% > -25% → inside (far above) tested range, **no EDGE ALERT**.
- Loss guard: not triggered (+46.9%; DD from peak -$16 = -8% of budget).
- Maker share 78% ≥ 40% → fee assumption holds.
- Live vs paper: not "far below" (~6 pts). Not overrides (-$1.07, margin scaling) and not fills (78%).
- Scored vs live do not reconcile this week (scored strategy-alone -$21.20 gross vs live -$4.37 net, though the journal shows the stale windows LOST ~-$15: 12-08 00/06 ~-$10, 12-11 00/06 ~-$8, 12-07 00/06 ~+$2). Likely causes in `cmd_scorecard`: (a) late runs are marked to the FULL bar (close→next close) even when fills came hours later (12-08 16:49 scored from 12:00, 12-11 14:56 from 12:00); (b) two runs in one bar (12-06 18:06 + 18:13) are both scored, doubling that bar. Measurement issue, folded into P5.
- Value-add negative over 208 runs, entirely margin-scaling noise (P4) → no "override less" lesson; no overrides exist.
- NEWS-driven line: 0 overrides, $0. RED false positives on ~10 runs (BNB: BSC v1.8.2 wallet-side upgrade 12-07..12-10; SOL: ZETA migration 12-06) - correctly approved each time. Feeds: binance_delist / coindesk (and decrypt at times) down on most runs (7-9/10 sources).
- **OPS (better, not fixed):** 20 of 27 bars traded (12-06 18:00 → 12-13 06:00), vs 15/29 last week. Missed: 12-07 00/06, 12-08 00/06, 12-11 00/06, 12-13 00 - **all 7 are 00:00/06:00 UTC bars (05:00/11:00 PKT)**. Late (≥30m): 12-07 12 (56m), 12-08 12 (4.7h), 12-09 00 (33m), 12-10 00 (1.2h), 12-11 12 (2.9h), 12-13 06 (2.4h). Stale holds this week cost ~-$15 (8 longs ~23h on 12-07/08). Also 2 accidental `execute` re-runs (12-07, 12-08) wrote duplicate zero-fill rows that had to be removed from V9-LOG.csv.

**Proposals (owner decides; none enacted)**
- Strategy: **no change proposed** - paper far above the tested range; no lab evidence for a change.
- Ops (owner, URGENT, repeated 7 weeks): fix the scheduler / PC uptime for the 00:07 and 06:07 UTC runs (05:07/11:07 PKT) - every missed bar this week was one of those. Options: keep the PC awake overnight/morning, or move the 6h routine to an always-on host / cloud schedule.
- Ops (dev task, not a scheduled-run edit): `scripts/news_check.py` - (a) chain/wallet notices (token migrations, BSC network upgrades) should not raise RED for the BNBUSDT/SOLUSDT perps (~10 false REDs this week); (b) binance_delist and coindesk sources keep failing.
- P5 (tooling, open, extended): `scorecard` should (a) score stale-hold hours and missed bars, (b) mark late runs from their actual fill time, not the bar close, (c) score a bar once when two runs hit it. Test: week 12 scored strategy-alone should move from -$21.20 toward live -$4.37 net + fees/funding; the 12-08 00/06 stale window should show ~-$10.
- P6 (tooling, new, small): make `execute` idempotent per bar (skip logging zero-qty rows when the book is already at target for a bar already executed), so accidental re-runs cannot pollute V9-LOG.csv.
- P1, P2, P4 (open, unchanged).

## 2026-12-20 — week 13 (v9 live since 2026-09-24 15:54 UTC, ~87.1d; review ran ~18:10 UTC, ~9.5h LATE)

**Measure** (Bybit API key EXPIRED since the 12-19 00:12 run: `status` and `scorecard` fail on retCode 33004. Scorecard was run read-only with the wallet/drawdown_guard call stubbed out; P&L is the last journal mark + a public-price estimate for the unmanaged book.)
- P&L since v9 start: last verified **+$93.34 (+46.7%)** at 12-18 18:12; estimated now **~+$94.7 (~+47.3%)** (stale book marked on public Bybit 1h bars, funding not counted). This week **~+$0.8** (-$0.54 verified to 12-18 18:12, ~+$1.35 since). From peak (+$109.87, 12-09): **~-$15**. Peak/loss guard could not be checked live.
- Book unmanaged since 12-18 18:12 (~48h): ETH long 0.04 (entry 1499.47, now ~1543.7), AVAX short 12.3 (6.037, now ~6.014), DOT short 111.1 (0.5805, now ~0.5889). Highs/lows since then never reached the ~9.5% stops (ETH SL ~1357, AVAX ~6.61, DOT ~0.636), so all three are most likely still open; not verified on the account.
- Scorecard: 224 runs / 2724 decisions (+16 runs). Strategy alone **+$38.87** gross (was +$51.17; week **-$12.30**), with Claude +$37.81, **value-add -$1.07** (87 changed, 38 helped) - unchanged since 10-19; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS: (every V9-LOG row this week `approve`).
- Maker-fill share **77% over 509 groups** (assumed 70%); several taker market fallbacks on opens (12-14 XRP/SOL/LTC/ADA, 12-15 DOT/DOGE/ADA).
- Paper (frozen, vol 0.80, 2.4x): 30d **+42.5%** (DD -12.7%), 60d **+78.6%** (DD -12.7%), 90d **+57.5%** (DD -27.1%); ~20 trades/wk.
- Live vs paper: since start +47% (~87d) vs paper 90d +57.5% → gap **~10 pts**. Last ~30d live ~+$90 (11-22 +$4.95 → ~+$94.7) ≈ +45% vs paper 30d +42.5% → on par. Last ~60d live ~+49 pts (10-21 ~-$4) vs paper +78.6% → ~30 pts, the late-Oct/Nov missed bars already reported.
- Scored vs live still do not reconcile (scored strategy-alone -$12.30 vs live ~-$0.5 verified): same P5 causes (late runs marked to the full bar; stale-hold and missed bars unscored).
- Market: crowd short-heavy on alts most of the week (ADA z to -2.42, DOGE/LINK/ETH long signals), DOT crowd long (z to +3.17); book oscillated $90-95, flat week.

**Judge**
- 90d paper +57.5% > -25% → inside (above) tested range, **no EDGE ALERT**.
- Loss guard: last known +46.7%, far from -35% REVIEW; but `drawdown_guard` cannot run while the key is expired.
- Maker share 77% ≥ 40% → fee assumption holds.
- Live vs paper: not "far below" over the last 30d (on par); over 60d still the old missed-bar gap. Not overrides (-$1.07, margin scaling) and not fills (77%).
- Value-add negative over 224 runs, entirely margin-scaling noise (P4) → no "override less" lesson; no overrides exist.
- NEWS-driven line: 0 overrides, $0. AMBERs this week (SOL Hylo app exploit 12-14, Retail Sales 12-16, ETH EF research 12-17) correctly approved; 0 RED. Feeds: coindesk down every run, binance_delist on several (8-9/10 sources).
- **OPS ALERT (new, blocking): Bybit DEMO API key expired** - runs 12-19 00:12, 06:11, 18:12 and 12-20 18:08 aborted cleanly (no orders, no raw-API workaround - correct); 12-19 12:07 and 12-20 00/06/12 have no journal entry at all. 8 bars lost, book unmanaged ~48h at ~1.0x gross with only exchange-side stops.
- **OPS (scheduler, unchanged):** before the expiry, 15 of 22 bars traded (12-13 12:00 → 12-18 18:00). Missed: 12-15 00/06, 12-16 00, 12-17 00/06, 12-18 00/06 - **again all 00:00/06:00 UTC bars**. Late (≥3h): 12-14 12, 12-15 12, 12-16 12, 12-17 12, 12-18 12 (~5h) - the 12:00 bar is now late every day. Week total 15/30 bars traded. LTC long (12-14 18:00) closed while unattended and was not found in fills - unexplained.

**Proposals (owner decides; none enacted)**
- **Ops (owner, URGENT, blocking): renew the Bybit DEMO API key in `.env`** (api-demo.bybit.com). Until then no run can trade, exit, verify stops, or run the loss guard. After renewing: run `python scripts/v9.py status` to confirm the ETH/AVAX/DOT legs and their stops, then let the next 6h run trade straight to plan.
- Strategy: **no change proposed** - paper above the tested range; no lab evidence for a change.
- Ops (owner, URGENT, repeated 8 weeks): scheduler/PC uptime for 00:07 and 06:07 UTC (05:07/11:07 PKT), and now the 12:07 UTC run firing ~3-5h late daily. Options: keep the PC awake, or move the 6h routine to an always-on host / cloud schedule. Consider a key-expiry reminder (Bybit keys without IP whitelist expire after ~90 days).
- Ops (dev task, not a scheduled-run edit): `scripts/news_check.py` coindesk / binance_delist sources keep failing.
- P5 (tooling, open): `scorecard` should score stale holds / missed bars, mark late runs from actual fill time, score a bar once; and should not hard-fail on the wallet call (it needs only the log + public prices - print the scorecard and skip the drawdown line when the key is bad).
- P6, P1, P2, P4 (open, unchanged).

## 2026-12-27 — week 14 (v9 live since 2026-09-24 15:54 UTC, ~94.3d; review ran ~17:31 UTC, ~8.9h LATE)

**Measure** (Bybit DEMO key still unusable: expired 33004 from 12-19 00:12, replacement in `.env` since 12-24 16:16 UTC rejected with 10003 "API key is invalid". `status` and `scorecard` fail; scorecard re-run read-only from a scratch wrapper with `drawdown_guard` stubbed - no repo script edited. P&L = last verified journal mark + public-price estimate.)
- P&L since v9 start: last verified **+$93.34 (+46.7%)** at 12-18 18:12; estimated now **~+$105 (~+52.7%)** - unmanaged book marked on public Bybit 1h bars, funding not counted. This week **~+$10.7** (from last week's ~+$94.7 estimate). From peak (+$109.87, 12-09): **~-$5**. Peak/loss guard could not be checked live.
- Book unmanaged since 12-18 18:12 (~8.9 days): ETH long 0.04 (entry 1499.47, now ~1597, low 1445 vs SL ~1357) **~+$3.9**; AVAX short 12.3 (6.037, now ~5.77, high 6.22 vs SL ~6.61) **~+$3.3**; DOT short 111.1 (0.5805, now ~0.537, high 0.604 vs SL ~0.636) **~+$4.8**. No stop touched on 1h highs/lows, so all three most likely still open - not verified on the account.
- Scorecard: **224 runs / 2724 decisions (+0 runs)**. Strategy alone **+$38.87** gross, with Claude +$37.81, **value-add -$1.07** (87 changed, 38 helped) - unchanged; all `approve*0.96` margin scaling, 0 discretionary, 0 NEWS:.
- Maker-fill share **77% over 509 groups** (unchanged, no fills this week).
- Paper (frozen, vol 0.80, 2.4x): 30d **+13.7%** (DD -13.7%), 60d **+82.5%** (DD -13.7%), 90d **+56.5%** (DD -27.1%); ~19 trades/wk.
- Live vs paper: since start ~+53% est (~94d) vs paper 90d +56.5% → gap **~4 pts**, but only because the stale book happened to drift in our favour; the bot captured none of the paper's last-30d +13.7% (0 bars traded).

**Judge**
- 90d paper +56.5% > -25% → inside (above) tested range, **no EDGE ALERT**.
- Loss guard: last known +46.7% (est ~+52.7%), far from -35% REVIEW; `drawdown_guard` cannot run while the key is invalid.
- Maker share 77% ≥ 40% → fee assumption holds (no new data).
- Live vs paper: not "far below" in total; the frozen book's drift masks a full week of missed trading. Not overrides (-$1.07, margin scaling), not fills.
- Value-add negative over 224 runs, entirely margin-scaling noise (P4) → no "override less" lesson; no overrides exist.
- NEWS-driven line: 0 overrides, $0 (no runs reached the news check).
- **OPS ALERT (blocking, week 2): no trading since 12-18 18:12.** 0 of 28 bars traded this week (0 of ~56 since 12-19). ~24 runs aborted cleanly with a journal entry (correct: no orders, no raw-API/gate workaround); a few slots (e.g. 12-25 06:00, 12-26 00:00) have no journal entry at all; 12:07 UTC runs still fire ~3-5h late. Book has carried ~1.0x gross with only exchange-side stops for ~9 days.

**Proposals (owner decides; none enacted)**
- **Ops (owner, URGENT, blocking): fix the Bybit key.** The key put in `.env` on 12-24 is rejected as invalid (10003). Create it with Bybit in **Demo Trading** mode (it must work on api-demo.bybit.com, not mainnet/testnet), Contract/Derivatives read+write, paste with no stray spaces/quotes. Then run `python scripts/v9.py status` to confirm the ETH/AVAX/DOT legs and stops; the next 6h run trades straight to plan.
- Strategy: **no change proposed** - paper above the tested range; no lab evidence for a change.
- Ops (owner, repeated 9 weeks): scheduler/PC uptime (00:07/06:07 UTC misses; 12:07 UTC 3-5h late). Add a key-expiry reminder (~90 days for keys without an IP whitelist).
- Ops (dev task): `scripts/news_check.py` coindesk / binance_delist sources keep failing.
- P5 (tooling, open): `scorecard` should score stale holds / missed bars, mark late runs from fill time, score a bar once, and **not hard-fail on the wallet call** (this review needed a scratch stub again). Test: this week's stale-hold line should show ~+$12.
- P6, P1, P2, P4 (open, unchanged).
