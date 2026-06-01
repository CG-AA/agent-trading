# ADR-0010: Momentum/trend-led strategy philosophy

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Owner decision; strongest out-of-sample evidence base of the candidate families.

## Context

The stat layer (ADR-0002) needs a guiding philosophy. A principled prior also guards
against the overfitting risk of "build a big library and keep what backtests best."
Candidate families: momentum/trend, mean-reversion, multi-factor, or agnostic.

## Decision

Build the stat layer **momentum/trend-led**: relative-strength selection + sector
rotation + a trend/regime filter. The LLM validates/vetoes candidates with news,
earnings, and regime context (ADR-0002).

Why momentum/trend:
- Strongest, most-replicated out-of-sample edge across decades and asset classes.
- Fits the weeks-horizon and the sector-ETF universe (ADR-0008) naturally.
- Needs only price data for the core (fundamentals optional) → cheapest to run.
- The classic way retail systematically beats buy-and-hold.

## Consequences

**Positive:** robust evidence base; price-only core; composes well with a regime gate to sidestep bear markets.
**Negative / costs:** momentum is crash-prone (sharp reversals) and decays/crowds — must be run *with* active risk management, not as passive harvesting. These mitigations live in ADR-0011.
**Follow-ups:** concrete construction, parameters, sizing, exits, failure-mode mitigations, and strong-signal triggers are specified in **ADR-0011** (Proposed).

## Alternatives considered

- **Multi-factor blend (momentum + quality + value + low-vol):** more robust/diversified but needs fundamentals data and more engineering. A possible later evolution.
- **Mean-reversion:** shorter holds (tension with weeks-horizon), more trades, hurt in trends.
- **Agnostic / let backtesting decide:** high data-mining risk on limited history; we anchor on a prior instead.

## References

- Plan file §B1; evidence in ADR-0011 references.
