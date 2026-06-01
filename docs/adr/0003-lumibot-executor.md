# ADR-0003: Lumibot as executor & runtime

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Dual-AI adversarial (Claude + Gemini); both independently overturned the initial LEAN pick and converged on Lumibot.

## Context

We need an execution + backtest framework that: trades via Alpaca (paper and
live), runs daily-bar swing strategies, fits a modest ARM host, and — critically —
is **editable and legible to an LLM agent** that must read positions/P&L/trades and
extend the code. An initial shallow research pass recommended QuantConnect LEAN.
Adversarial review demolished that for this use case.

## Decision

Adopt **Lumibot** (Lumiwealth, MIT-licensed, Python-native) as the executor and
runtime. Use **vectorbt OSS** as a research/parameter-sweep sandbox only (no live
path). **Do not hand-roll a backtester.**

## Consequences

**Positive:**
- Native Alpaca broker class; paper↔live is a single flag → realizes ADR-0001's same-brain design for free.
- Ships the primitives a custom stack would force us to reinvent by month two: order state machine, position tracking with adjusted basis, P&L attribution, market-calendar scheduling, trade/signal journal, tearsheets.
- Built-in AI-agent tooling (account/state tools, news, SEC fundamentals, FRED, MCP) maps directly onto ADR-0002's "LLM reads positions/P&L/trades" need.
- Pure Python with a large training-data footprint → Claude can pattern-match it; a bespoke codebase would be out-of-distribution and inflate hallucination + token cost.

**Negative / costs:**
- A soft dependency on Lumiwealth (they sell a hosted product). Mitigation: pin a version and fork the OSS repo.
- Backtest fidelity still depends on the data we feed it (see ADR-0004) — Lumibot doesn't manufacture survivorship-bias-free history.

**Follow-ups:**
- QuantConnect *Cloud* remains an optional later **parallel validation harness** (run the same strategy, compare fills) — not the primary executor.

## Alternatives considered

- **QuantConnect LEAN (local):** 94% C#/.NET with a Python wrapper; debugging drops the LLM into C#; ARM64 is second-class; multi-GB footprint. Overturned. (Note: a sub-agent "fact" that LEAN's last release was 2024 was wrong — it was 2017; LEAN ships via rolling Docker tags. Doesn't change the verdict.)
- **Custom Python (pandas + alpaca-py + APScheduler + ~300-LOC backtester):** the initial post-research pick. Overturned — a *credible* equities backtester is 2,000-6,000 LOC once corporate actions, survivorship bias, point-in-time fundamentals, and fills are handled honestly; Lumibot already ships the surrounding machinery.
- **Backtrader** (upstream dead since Apr 2023), **NautilusTrader** (no Alpaca adapter — Jan 2026 RFC only). Rejected.

## References

- `/space/trading/TAS-Draft-260520/LLM_trade_stack_REVISE.md`; plan file §A1.
