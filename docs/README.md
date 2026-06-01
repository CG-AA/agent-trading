# Trading Agent — Project Knowledge Base

Durable project memory for the mid-term US-equity trading agent. The working
scratchpad (live planning, open questions) lives in the plan file at
`~/.claude/plans/i-m-planning-to-build-fancy-kurzweil.md`; **this `docs/` tree is
the canonical, durable record.**

## What lives here

| Artifact | File | Answers |
|---|---|---|
| **Architecture Decision Records** | `adr/` | *Why* we decided each thing, and what we rejected |
| **Risk register** | `risk-register.md` | *What could go wrong* + mitigation + owner |
| **Assumptions / validation log** | `assumptions.md` | *What we're taking on faith* + how/when to verify |
| **Experiment log** | `experiments.md` | *What we tried and learned* in backtesting |
| **Glossary** | `glossary.md` | *What the terms mean* (reference) |
| **Operations runbook** | `runbook.md` | *What to do when it breaks* (draft; live-phase) |

## How these relate

ADRs are immutable once **Accepted** — you don't edit them, you supersede them
with a new ADR. The **living documents** (risk register, assumptions log, experiment
log, runbook) are updated in place as risks change, assumptions get verified,
experiments run, and ops procedures mature. The **glossary** is a reference — extend
it as new terms of art enter the vocabulary.

A decision flows: open question (plan file) → research/dig → conclusion →
(for high-stakes items) dual-AI adversarial review → **ADR**. Things that
aren't decisions but matter — unverified beliefs, hazards, results — land in the
assumptions log, risk register, and experiment log respectively.

## Decision provenance

Tier-A and Tier-B research that informed these ADRs:
- Tier-A adversarial (Claude + Gemini) responses: `/space/trading/TAS-Draft-260520/`
- Original sub-agent research + full plan: `~/.claude/plans/i-m-planning-to-build-fancy-kurzweil*.md`

## Project snapshot (2026-05-27)

- **Goal:** mid-term (weeks) US-equity trading that beats buy-and-hold SPY, risk-adjusted.
- **Current stage:** LLM advisor + same-brain paper-trading benchmark. No real capital yet.
- **Capital (when live):** $4,000.
- **Maintenance discipline:** review the risk register and assumptions log at each
  phase gate (paper start, real-money start) and whenever an assumption is verified
  or a new risk surfaces.
