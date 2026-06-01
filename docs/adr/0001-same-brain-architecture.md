# ADR-0001: Same-brain architecture — paper trader executes advisor signals

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Owner decision (foundational scoping)

## Context

The current stage has two visible parts: an LLM **advisor** that gives the owner
trading advice, and an automated **paper trader** that runs in the background "for
benchmark." We had to decide how those relate. If the paper trader runs a
*different* logic than the advisor, its P&L tells us nothing about whether the
advice is any good. We want a clean, attributable measure of advisor quality that
is independent of the owner's emotions and timing in following (or not following)
the advice.

## Decision

**One brain.** The paper trader auto-executes *every* signal the advisor produces.
The paper account's P&L therefore *is* the advisor's track record. We benchmark
that curve against buy-and-hold SPY (total return) to judge whether the advisor
adds risk-adjusted value.

## Consequences

**Positive:**
- Advisor quality is measured directly and continuously, decoupled from owner behavior.
- The live paper curve becomes the binding out-of-sample test before any real capital (see ADR-0012).
- Simplest possible architecture: one signal path, two thin executor adapters (paper now, live later) consuming the same `Intent` objects.

**Negative / costs:**
- The advisor must emit fully-specified, machine-executable signals (entry, size, exit), not vague prose. Forces discipline early — a benefit in disguise.
- The owner's own discretionary deviations are *not* captured by the benchmark; that is by design (we're measuring the system, not the human).

**Follow-ups:**
- Lumibot's paper/live flag makes the two executors a one-line switch (ADR-0003).
- Paper account configured to mirror the intended live setup (ADR-0005).

## Alternatives considered

- **Independent baseline algo:** paper trader runs its own simple strategy (e.g., SMA crossover) as a separate yardstick; advisor is a separate chat tool. Rejected: doesn't validate the advisor; two systems to maintain.
- **Hybrid (both):** paper runs advisor signals *and* a baseline simultaneously. Deferred: richer comparison but more moving parts than the MVP needs; can add the baseline later as a second tagged ledger.

## References

- Plan file §"Tentative decisions" (D1).
