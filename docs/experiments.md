# Experiment Log

Append-only record of backtests and strategy experiments. The point is to make the
overfitting risk (R-02) visible: **every configuration tried is a trial that must be
counted** when computing the Deflated Sharpe Ratio (ADR-0012). Logging dead ends is
as important as logging winners — un-logged search is how data-mining sneaks in.

> No experiments yet — backtesting begins after ADR-0011/0012 are ratified (dual-AI
> review) and the day-1 data checks (assumptions.md) pass.

## Entry template

```
### EXP-NNNN — <short title>
- Date:
- Hypothesis: <what edge are we testing, stated falsifiably>
- Setup: universe / parameters / data window / costs assumed
- Trials so far (cumulative N for DSR): <running count of configs tried>
- Result: CAGR / Sharpe / Sortino / MaxDD / Calmar / alpha-beta vs SPY / PSR_diff
- Overfitting checks: WFE / SPA p-value / DSR / PBO (or "N too small — directional only")
- Verdict: PURSUE / PARK / KILL
- Learnings:
- Links: code commit, tearsheet, data snapshot
```

## Ground rules (from ADR-0012)

- Evaluate the **stitched out-of-sample** walk-forward curve only — never in-sample.
- Run every candidate at **baseline and stressed (10-15 bps) costs**; "beats SPY" must survive stressed.
- Keep a cumulative **trial counter** across all experiments for the Deflated Sharpe Ratio.
- The binding test is the **frozen-parameter live paper-forward** (min 2 quarters / ~12 mo / ≥30-50 trades). Changing any parameter resets that clock.

## Index

| ID | Title | Date | Verdict |
|---|---|---|---|
| — | (none yet) | — | — |
