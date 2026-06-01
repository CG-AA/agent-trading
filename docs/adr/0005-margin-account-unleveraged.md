# ADR-0005: Alpaca margin account, used unleveraged (not a cash account)

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Dual-AI adversarial (both → REVISE; both independently flagged the original "use cash" advice as dangerous).

## Context

The initial conclusion said "default to a cash account — it sidesteps the Pattern
Day Trader rule." Adversarial review confirmed the PDT facts but showed the cash-account
recommendation is actively harmful for an automated, sometimes-reactive strategy.

PDT facts (verified vs SEC/FINRA primary sources): SEC approved elimination of the
$25K PDT minimum on 2026-04-14; FINRA effective 2026-06-04; phase-in deadline
2027-10-20; replaced by an Intraday Margin Deficit (IMD) framework.

## Decision

Use an Alpaca **margin account, operated UNLEVERAGED** (never borrow). Paper account
mirrors this setup.

Rationale — best of both:
- **Margin** immunizes against the cash-account trap: under T+1 settlement, cash
  accounts incur **Good-Faith Violations** (3/12mo → 90-day settled-cash-only) and
  **Freeriding** (single violation → 90-day Reg T freeze). For an account that recycles
  capital or reacts to strong signals, these bite *faster* than PDT ever did. Margin
  extends provisional credit and removes that friction.
- **Unleveraged** means we never generate an Intraday Margin Deficit → no real-time
  trade blocks, no forced liquidation, no 90-day IMD freeze. The new framework becomes
  near-irrelevant to us.
- $4K clears the $2,000 Reg-T / Rule 4210(b)(4) margin floor.

## Consequences

**Positive:** no settlement-timing landmines; PDT is moot (gone 2026-06-04); no leverage risk.
**Negative / costs:** must stay disciplined about never using borrowed buying power; instrument a guard that rejects any order exceeding settled+available cash.
**Engineering (hard requirement):** build against Alpaca's new dynamic `buying_power` field. The legacy fields `pattern_day_trader`, `daytrade_count`, `daytrading_buying_power` are **deleted 2026-07-06** — never reference them. We build post-June, so we hit the new API cleanly.
**Defensive:** poll real-time `buying_power` before any same-day position change (cheap insurance even unleveraged).

## Alternatives considered

- **Cash account** — original pick. Rejected: T+1 GFV/freeriding exposure for an active strategy; PDT (its only advantage) is being eliminated anyway.
- **Margin with leverage** — rejected: introduces IMD triggers, liquidation risk, and margin interest for no benefit to a long-only swing strategy.
- **Wait for per-broker rollout / IBKR** — Alpaca commits to 2026-06-04 day-one; IBKR has announced no date. Stick with Alpaca.

## References

- `/space/trading/TAS-Draft-260520/PDT_Rule_REVISE.md`; plan file §A3.
