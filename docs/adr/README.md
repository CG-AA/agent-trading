# Architecture Decision Records

Each ADR captures one decision: its context, the decision, consequences, and the
alternatives we rejected. **Accepted ADRs are immutable** — supersede them with a
new ADR rather than editing. Format is MADR-lite.

`Validation` notes how each decision was stress-tested. "Dual-AI adversarial"
means the conclusion was attacked by both Claude and Gemini via a red-team prompt;
responses are archived in `/space/trading/TAS-Draft-260520/`.

## Index

| ADR | Title | Status | Validation |
|---|---|---|---|
| [0001](0001-same-brain-architecture.md) | Same-brain: paper executes advisor signals | Accepted | Owner decision |
| [0002](0002-stat-llm-ensemble.md) | Stat + LLM ensemble for signal generation | Accepted | Owner decision |
| [0003](0003-lumibot-executor.md) | Lumibot as executor & runtime | Accepted | Dual-AI (overturned LEAN) |
| [0004](0004-data-architecture.md) | Split data: Alpaca-free live, SBF source for backtest | Accepted | Dual-AI |
| [0005](0005-margin-account-unleveraged.md) | Margin account, used unleveraged (not cash) | Accepted | Dual-AI |
| [0006](0006-oci-payg-primary-host.md) | OCI A1 + Pay-As-You-Go as primary host | Accepted | Dual-AI (split, reconciled) |
| [0007](0007-llm-model-routing-and-cost.md) | LLM model routing & cost controls | Accepted | Dual-AI |
| [0008](0008-universe.md) | Universe: ~40-80 large-caps + 11 sector ETFs | Accepted | Owner + cost analysis |
| [0009](0009-cadence.md) | Cadence: daily after-close + event-triggered | Accepted | Owner decision |
| [0010](0010-momentum-trend-philosophy.md) | Momentum/trend-led strategy philosophy | Accepted | Owner + evidence |
| [0011](0011-momentum-strategy-spec.md) | Concrete momentum strategy spec | **Proposed** | Dig done; dual-AI pending |
| [0012](0012-backtest-methodology.md) | Backtest & validation methodology | **Proposed** | Dig done; dual-AI pending |

## Status legend

- **Proposed** — drafted from research; not yet ratified (e.g., awaiting dual-AI review).
- **Accepted** — ratified; in force.
- **Superseded by ADR-NNNN** — replaced; kept for history.

## Numbering

Sequential, zero-padded. Reserve a number when you open a decision; don't renumber.
