# ADR-0009: Cadence — daily after-close scan + event-triggered re-eval, next-open execution

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Owner decision; consistent with the data architecture (ADR-0004).

## Context

The owner wants mid-term (weeks) holds but the ability to "exit/buy if the signal is
strong." Cadence drives data tier and execution mechanics. The 15-min data delay
(ADR-0004) means the true close isn't readable until ~16:15, so same-day
market-on-close execution isn't viable on the free feed.

## Decision

- **Heartbeat:** one scan after each close (~16:05-16:20 ET), orders placed for the
  **next-day open** (MOO or marketable limit).
- **Reactivity:** a cheap intraday monitor (news + price gaps, checked a few times/day)
  can fire an **off-cycle re-evaluation** on a strong event; execution still next-open.
- No paid real-time data; no intraday streaming loop.

## Consequences

**Positive:** matches weeks-horizon holding; reactive enough to catch catalysts within a day; needs only the free delayed feed; avoids whipsaw/noise of intraday trading.
**Negative / costs:** worst-case ~1 trading-day lag reacting to an event (acceptable at this horizon); requires a lightweight event monitor in addition to the daily job.
**Follow-ups:** the concrete "strong signal" trigger thresholds are defined with the strategy spec (ADR-0011 §strong-signal triggers).

## Alternatives considered

- **Daily after-close only:** simplest; "strong signal" handled at next daily scan (≤1-day lag). Acceptable fallback if the event monitor proves noisy.
- **Intraday (hourly):** needs paid real-time SIP data, more cost, more whipsaw — overkill for weeks-horizon.
- **Weekly:** lowest effort but can't react for up to a week; contradicts the reactivity goal.

## References

- Plan file §B3; data constraints in ADR-0004.
