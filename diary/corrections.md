# Corrections

## 2026-12-27 — compounded path cross-term (arithmetic excess)

**What was wrong.** The metric-definitions page and the cumulative chart compounded the
strategy path as (1 + SPY return) × (1 + net excess) per window. The published excess is
an **arithmetic difference** (strategy net return minus the SPY return of the same window;
`pit/tools/measure_run.py`), so the multiplication silently added a third term,
SPY·excess, that belongs to neither definition.

**What is correct.** The whole path compounds (1 + SPY return + net excess) — the excess
enters additively inside the factor. Fixed in `tools/make_site_charts.py` (both the chart
and the terminal-multiple loop), with a regression test (`tools/tests/test_make_site_charts.py`).

**What changed on the site.**

| figure | was | now |
|---|---|---|
| compounded path (CHF 100 start) | 854 | **803** |
| geometric per-window (equiv.) | +5.65% | **+5.49%** |

**What did NOT change.** Every gate statistic is computed on the raw arithmetic excess
stream and was never multiplied into the path: mean +2.48%/window, t = 2.012 (n = 39),
bootstrap CI [+0.0019, +0.0481], DSR 0.756 (bar 0.95), 24/39 positive windows, cost
sensitivity. The trial instrument, windows, costs and criteria are untouched — this was a
rendering-only correction of monitoring-era numbers, caught before the verdict window
(2027-11-30) opens.

**Found by** the operator, who flagged the cross-term inconsistency in the published
compounding formula on 2026-12-27.
