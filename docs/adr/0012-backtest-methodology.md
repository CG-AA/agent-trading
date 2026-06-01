# ADR-0012: Backtest & validation methodology

- **Status:** **Proposed** — drafted from research; **awaiting dual-AI adversarial review** before ratification.
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Research dig complete (background agent); dual-AI red-team pending.

## Context

A weeks-horizon strategy over ~50-90 names yields *few independent trades*, and they
cluster by regime — so in-sample statistics are necessary but not sufficient. The
methodology must make a "beats buy-and-hold" claim trustworthy before real capital,
and lean on the live paper curve (ADR-0001) as the binding test.

## Decision (proposed)

**1. Point-in-time correctness (gates everything):** SBF data with delisted names
(ADR-0004); reconstruct the universe as-of each date; total-return-adjusted series
with correct ex-dates; strict lag rule (features ≤ t, execute t+1 open).

**2. Walk-forward (Pardo):** rolling primary (IS ≈ 2-3 yr, OOS ≈ 6-12 mo, 5-8 folds
over ≥5-8 yr), anchored as robustness check; **purge + embargo** (López de Prado) to
kill overlap leakage; evaluate the **stitched OOS curve only**. Want Walk-Forward
Efficiency > ~0.5.

**3. Overfitting controls:** ≤**3-5 free parameters**, ≥10-20 effective trades each,
prefer robust plateaus; **White's Reality Check / Hansen SPA** over the full set of
variants tried; **Deflated Sharpe Ratio > 0.95** (count every trial); **PBO < 0.5**
via CSCV. With <~30-50 trades, treat these as *directional*, defer to step 6.

**4. Fills/costs (next-open, $4K):** market-on-open then degrade; slippage ≈
half-spread + k·ATR% (~2-5 bps base, **stress at 10-15 bps**); model real commissions;
no optimistic fills (assume non-fill on limit gap-through, count the missed winner).
"Beats SPY" must survive **stressed** costs.

**5. Benchmark + metrics:** SPY total return, costs applied symmetrically; report
CAGR, Sharpe, Sortino, MaxDD, Calmar, time-under-water, alpha/beta. Headline test:
**Probabilistic Sharpe Ratio of the difference vs SPY > 0.95**. Lead with
risk-adjusted, not raw return.

**6. Significance with few trades:** **Minimum Track Record Length** (difference-vs-SPY
version); **block bootstrap / Monte Carlo** on OOS returns + trade-shuffle MC; credible
only if the 5th-percentile Sharpe-vs-SPY stays positive. Practical bar: ≥~100 trades
over ≥2-3 yr spanning ≥1 regime shift.

**7. Live paper-forward = binding OOS gate (ADR-0001):** frozen parameters (any change
resets the clock); **min 2 quarters, target ~12 months, ≥30-50 live trades**. **Pass:**
live tracks backtest-OOS within bootstrap CIs; PSR_diff vs SPY > 0.95; live MaxDD ≤
backtest × ~1.5; DSR > 0.95 with N updated. Only then allocate real capital — start small.

**Tooling:** `mlfinlab`/LdP code (purged CV, CSCV/PBO, DSR, MinTRL), `arch`
(SPA/Reality Check, stationary bootstrap), `quantstats`/`pyfolio` (metrics + SPY).

## Consequences

**Positive:** a defensible, staged gate from backtest → frozen paper-forward → small real capital; explicitly handles the thin-sample problem.
**Negative / costs:** rigorous and slow — likely ~12 months of paper before real money. That patience *is* the risk control.
**Open (for the dual-AI round):** exact fold sizes, stress-cost level, and the precise paper-forward pass thresholds.

## Alternatives considered

- Simple train/test split (no walk-forward) — too leakage-prone and overfit on regime-clustered data.
- Raw-return benchmarking — rejected; higher return at higher beta isn't edge.
- Going live straight off a strong backtest — rejected; in-sample stats can't carry the claim at this sample size.

## References

- Research: `~/.claude/plans/i-m-planning-to-build-fancy-kurzweil-agent-ad191f02e8067a1ea.md`.
- Sources: López de Prado *Advances in Financial ML*; Bailey & LdP *Deflated Sharpe Ratio* / *Probability of Backtest Overfitting*; Pardo walk-forward; Hansen SPA; Politis-Romano stationary bootstrap.
- Plan file §B5.
