# ADR-0004: Split data architecture — Alpaca-free for live, dedicated SBF source for backtests

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Dual-AI adversarial (Claude → REVISE, Gemini → OVERTURN; reconciled). Both independently surfaced the same critical miss the original conclusion ignored.

## Context

The original data plan ("Alpaca free + Finnhub free is enough") was directionally
fine for *live signals* but silently ignored the single biggest backtest distortion
for an equity strategy — **survivorship bias** — and trusted Alpaca's historical
feed despite documented corporate-action adjustment bugs.

## Decision

Separate the two data jobs:

1. **Live signals:** Alpaca **free** tier, using the **SIP-15-min-delayed historical
   endpoint** (the full consolidated tape, identical to the paid tier, just delayed),
   NOT the IEX-only real-time stream. Compute signals after the close, execute next-day
   open. Do **not** buy Alpaca Algo Trader+ ($99/mo ≈ 30% annual drag at $4K).
2. **News/context for the LLM:** Alpaca's **free Benzinga news** (200/min) as primary;
   Finnhub free for earnings calendar + light fundamentals. Finnhub is a *thin context
   feed only* — its `/stock/candle` 403s on free and its news is 1-year-capped.
3. **Backtest data:** a dedicated **survivorship-bias-free (SBF)** source — a one-time
   **FMP $19** month (pull delisted + current names + point-in-time constituents, then
   cancel), or **Tiingo Power $30/mo** ongoing once the strategy proves out — plus free
   GitHub S&P constituency history. Reconcile against Alpaca to catch adjustment bugs.

## Consequences

**Positive:** near-zero live data cost; backtests rest on SBF, point-in-time-correct data; a clean upgrade path (FMP one-shot → Tiingo ongoing).
**Negative / costs:** two data sources to wire and reconcile; SBF source is a small recurring or one-time spend.
**Follow-ups (day-1 empirical checks, see assumptions log):** verify Alpaca free historical lookback depth (7yr marketing vs ~2yr third-party reports); confirm FMP SBF endpoint currency; reconcile EODHD/FMP vs Alpaca adjusted closes across split/spinoff/special-div events.

## Alternatives considered

- **Alpaca free for everything incl. backtests** — rejected: survivorship bias can inflate momentum CAGR by 1,000+ bps and Alpaca has documented spinoff/split adjustment bugs (APD, CAG, GE…).
- **Pay Alpaca Algo Trader+ $99/mo** — rejected at $4K: ~30% annual drag, zero signal benefit at weekly cadence.
- **Tiingo Power $30/mo from day 1 (Gemini's pick)** — defensible "zero rework" path; chosen as the *upgrade*, not the MVP start, to keep initial spend near zero.

## References

- `/space/trading/TAS-Draft-260520/Swing_trade_MVP_REVISE.md`; plan file §A2.
