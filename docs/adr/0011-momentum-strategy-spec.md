# ADR-0011: Concrete momentum strategy spec

- **Status:** **Proposed** — drafted from research; **awaiting dual-AI adversarial review** before ratification (per the "dual-AI where it pays" policy for high-stakes design).
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Research dig complete (background agent); dual-AI red-team pending.

## Context

ADR-0010 fixed the philosophy (momentum/trend-led). This ADR proposes the concrete,
parsimonious construction for the ~40-80 large-cap + 11 sector-ETF universe
(ADR-0008), weeks-horizon, $4K, executed via Lumibot (ADR-0003) on the daily
after-close cadence (ADR-0009).

## Decision (proposed)

**One role per construction, not four competitors:**
- **Cross-sectional relative strength** = the ranker/selector across the universe.
- **Absolute-momentum regime gate** = bear-market sidestep (trade equities only if
  SPY > 200-day SMA *and* SPY 12-1 return > T-bill; else move to cash).
- **Per-name trend** = entry confirmation (price > 200-day MA).
- **Sector-ETF sleeve** = breadth/diversification.

**Parameters (precedent-based, not curve-fit):**
- Momentum lookback: **12-1** (trailing 12-mo return, skip last month), optionally
  blended with 6-mo to reduce single-window fragility.
- Rebalance: **monthly** re-rank; the daily scan only checks the regime gate, exits,
  and off-cycle triggers. (Weekly re-ranking = whipsaw at this horizon.)
- Concurrent holds: **6** (range 5-8) for a $4K book.
- Sizing: **inverse-volatility** (weight ∝ 1/σ, 20-60d realized vol), single-name cap
  ~20-25%, 5-10% cash buffer; 100% cash when the gate is off.
- Exits: drop out of top-N rank (with hysteresis, e.g. sell only below ~N+2) OR
  per-name trend break OR regime gate flips; optional ~3-4×ATR trailing stop.

**LLM validator (ADR-0002) scope:** per shortlisted candidate → APPROVE / VETO /
RESIZE. Veto on: binary earnings inside the holding window, idiosyncratic landmines
(guidance cut, litigation, M&A break, regulatory), parabolic/exhaustion blow-offs,
sector leadership rolling over. May only approve names already on the stat shortlist.

**"Strong signal" off-cycle triggers (ADR-0009):** regime flip (SPY through 200d);
held-name gap > ~2-2.5σ; 50-day breakout/breakdown on volume; large earnings
surprise; sector regime flip; major idiosyncratic news. Require a **price-confirmed**
trigger (not headline alone) before acting.

## Consequences

**Positive:** parsimonious (~3-5 free parameters — backtestable on limited history); regime gate + inverse-vol + LLM veto directly counter momentum's known failure modes.
**Negative / costs:** momentum still crashes and decays (AQR momentum funds were +27.8%/2024, +15.9%/2025, so it's alive — but risk-managed, not passive); raw SPY-beat isn't guaranteed, risk-adjusted beat is the realistic target.
**Open (for the dual-AI round):** exact lookback blend, hold count, stop policy, and whether to add a small fundamentals tilt.

## Alternatives considered

- Dual-momentum/GEM as the *selector* (too coarse for 80 names — we take only its absolute-momentum gate); weekly rebalancing (whipsaw); equal-weight sizing (inverse-vol improved Sharpe and cut drawdown materially in cited tests).

## References

- Research: `~/.claude/plans/i-m-planning-to-build-fancy-kurzweil-agent-a59d7c44c2a4dfa89.md`.
- Sources incl. Jegadeesh-Titman (skip-month), Antonacci GEM, Daniel-Moskowitz "Momentum Crashes", AQR trend-following, "Not All Factors Crowd Equally" (arXiv 2512.11913, Dec 2025).
- Plan file §B1.
