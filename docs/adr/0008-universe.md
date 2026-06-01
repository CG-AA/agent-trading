# ADR-0008: Trading universe — ~40-80 liquid large-caps + 11 sector ETFs

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Owner decision, bounded by ADR-0007 cost analysis.

## Context

The universe sets data scope, which strategies are viable, and LLM cost. ADR-0007
showed LLM cost crosses ~$100/mo at ~100-130 names evaluated daily — an upper bound.
We want enough cross-section for relative-strength/rotation (ADR-0010) without
broad-S&P infrastructure or runaway cost on a $4K account.

## Decision

A curated **~40-80 liquid US large-caps + the 11 SPDR sector ETFs** (XLK, XLF, XLE,
XLV, XLI, XLY, XLP, XLU, XLB, XLRE, XLC).

## Consequences

**Positive:**
- Comfortably under the LLM cost ceiling.
- Sector ETFs enable a sector-rotation sleeve and give a clean risk-on/off read for the regime gate (ADR-0010/0011).
- Liquid names keep slippage low and data clean.

**Negative / costs:**
- Curating the large-cap list introduces selection choices; document the inclusion rule (e.g., S&P 100 membership + liquidity threshold) to avoid ad-hoc bias, and use point-in-time membership in backtests (ADR-0012).
- Smaller cross-section than full S&P 500 → fewer simultaneous opportunities (acceptable for a 6-name book).

**Follow-ups:**
- Fix the exact constituent list and its inclusion rule before backtesting; version it.

## Alternatives considered

- **Tight watchlist (~15-30):** too few names for cross-sectional ranking; concentration risk.
- **Broad S&P 500 (~500):** needs Haiku + a stat pre-filter to stay affordable; more infrastructure than the MVP warrants. A possible later expansion.
- **ETFs only (~20-40):** simplest, but less dispersion to exploit — harder to beat SPY meaningfully.

## References

- Plan file §B2; cost ceiling in ADR-0007.
