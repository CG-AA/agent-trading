# Assumptions & Validation Log

Things we are currently taking on faith. Each has a verification method and status.
**Do not build load-bearing logic on an `UNVERIFIED` assumption without flagging it.**
Update status as items are checked. Status: UNVERIFIED / SUPPORTED (evidence but not
self-confirmed) / VERIFIED / FALSIFIED.

| ID | Assumption | Why it matters | How / when to verify | Status |
|---|---|---|---|---|
| A-01 | Alpaca free tier gives ≥5yr daily history | Bounds the backtest window | Day 1: query 7yr SPY & AAPL daily bars, see what returns | UNVERIFIED (marketing says 7yr; 3rd-party reports ~2yr cap) |
| A-02 | Alpaca free SIP-15min historicals equal paid-tier bar values | Live signals must match what a paid user sees | Spot-check a sample of daily closes vs a known-good source | SUPPORTED (Alpaca staff statements) |
| A-03 | FMP $19 "Starter" SBF endpoint exists & works in 2026 | Cheapest SBF backtest data path | Trial the endpoint before relying; pull a known delisted ticker | UNVERIFIED (listed under FMP "legacy" docs) |
| A-04 | OCI PAYG disables 7-day idle-reclaim | Keeps the daemon alive cheaply | Oracle FAQ + run a keep-busy task as backstop regardless | SUPPORTED (Oracle 2023 email; not a contractual SLA) |
| A-05 | A 4 OCPU / 24 GB A1 is provisionable in London/Phoenix now | Primary host viability | Actually provision at signup; keep a capacity-retry script; have standby ready | UNVERIFIED (capacity fluctuates) |
| A-06 | Alpaca ships the new margin framework 2026-06-04 and deletes legacy PDT fields 2026-07-06 | Drives account type & API field usage (ADR-0005) | Check Alpaca changelog/blog right before build | SUPPORTED (Alpaca blog) |
| A-07 | A risk-managed momentum edge persists net of decay/crowding for our universe | The whole strategy thesis | Walk-forward + the live paper-forward gate (ADR-0012) | ASSUMED — to be tested, not assertable upfront |
| A-08 | Sonnet 4.6 @ effort=medium is good enough for the validator (won't force constant Opus escalation) | Cost model (ADR-0007) | Measure quality delta vs Opus on a sample of validations early | SUPPORTED (Finance Agent v1.1 ≈ Opus) |
| A-09 | Lumibot's Alpaca integration + AI-agent tooling work as documented on ARM64 | Executor choice (ADR-0003) | Smoke-test paper trade + agent tools on the OCI A1 box | UNVERIFIED |
| A-10 | Finnhub free still provides news + earnings calendar at useful limits | LLM context layer (ADR-0004) | Test the free key; confirm `/stock/candle` 403 so we don't design around bars | SUPPORTED (terms in flux since 2022) |
| A-11 | The chosen large-cap list + 11 sector ETFs have clean SBF history | Backtest validity (ADR-0008, 0012) | Data-quality audit of the finalized constituent list | UNVERIFIED |
| A-12 | Claude Max cannot (compliantly) power the automated daemon | Auth/cost decision (ADR-0007) | Settled: use a Console API key; Max-CLI arbitrage is ToS-gray & being blocked | VERIFIED |

## Day-1 verification checklist (run before/at first build)

- [ ] A-01 Alpaca lookback depth (single API call)
- [ ] A-03 FMP SBF endpoint trial
- [ ] A-05 OCI A1 provision in chosen home region (+ PAYG upgrade)
- [ ] A-06 Alpaca new-framework changelog confirmation
- [ ] A-09 Lumibot smoke test on ARM64
- [ ] A-11 SBF data audit on the finalized universe
- [ ] Reconcile FMP/EODHD vs Alpaca adjusted closes across 20 tickers × corporate-action events (R-03)
