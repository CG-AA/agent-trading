# ADR-0002: Stat + LLM ensemble for signal generation

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Owner decision (foundational scoping)

## Context

Signals can come from a pure statistical/ML model, a pure LLM "brain," or a
combination. Pure-LLM picking is flexible but hard to backtest and prone to
look-ahead bias and ticker hallucination. Pure-stat misses qualitative,
event-driven context — which is exactly what the owner wants the system to react
to ("exit/buy if the signal is strong"). We want each layer doing what it is best at.

## Decision

**Stat layer proposes, LLM disposes.** A deterministic statistical/technical layer
scans the universe and produces a ranked candidate shortlist. An LLM (Claude) then
reviews each candidate with qualitative context — recent news, earnings, sector
regime — and **approves / vetoes / resizes**, with a written rationale. The stat
layer owns sizing math and order routing; the LLM never places trades directly and
may only approve names already on the stat shortlist (bounds hallucination).

## Consequences

**Positive:**
- Reproducible, backtestable core (the stat layer) with a qualitative safety/veto layer on top.
- Matches the reactivity goal: the LLM catches earnings landmines, blow-off tops, and regime shifts a price-only model can't see.
- Hallucination is bounded — the LLM cannot invent tickers; it can only veto or trim within the shortlist.

**Negative / costs:**
- Adds LLM cost and latency to the hot path (bounded and budgeted — see ADR-0007).
- Two layers to keep in sync; the LLM's vetoes must be logged so backtests/paper can attribute their effect.

**Follow-ups:**
- Concrete stat construction in ADR-0011; LLM validator scope detailed there.
- LLM cost/model routing in ADR-0007.

## Alternatives considered

- **Pure stat (LLM only explains):** cheapest, fully reproducible, but blind to catalysts. Rejected for missing the reactivity goal.
- **Pure-LLM brain:** most flexible, but hardest to backtest, highest hallucination/look-ahead risk, most expensive. Rejected.
- **Multi-agent LLM (research/analyst/risk/PM debate):** most sophisticated, most fragile and expensive. Deferred — possibly an *offline* weekly research aid later, never the live loop.

## References

- Plan file §"Tentative decisions" (D2); framework research (ADR-0003) endorses the "stat brain owns trades, LLM validates" pattern as the dominant successful 2024-26 approach.
