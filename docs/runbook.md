# Operations Runbook

> **Status: DRAFT — forward-looking.** We are in the **paper** stage; no real capital
> is at risk yet, so most incidents below are *benchmark-continuity* concerns now and
> become *capital* concerns at the real-money phase. Drafted now so the controls are
> designed in, not bolted on. Ratify and rehearse before any live funding.

## When this applies

- **Paper stage (now):** an outage means a gap in the benchmark track record — annoying, not dangerous. Use this runbook to build the habits and the tooling.
- **Real-money stage (later):** every incident below can cost money. The pre-flight checklist and the capital-safety layer are **blocking requirements** before funding.

## System overview

- **Daemon** on OCI A1 (PAYG, London/Phoenix), systemd `Restart=always`, `chrony` for time. (ADR-0006)
- **Executor/runtime:** Lumibot → Alpaca (paper now, live later; same code, one flag). (ADR-0001, 0003)
- **Brain:** stat momentum layer + LLM validator via Anthropic Console API key. (ADR-0002, 0007, 0011)
- **Data:** Alpaca free SIP-15min (signals) + Benzinga/Finnhub (context); separate SBF source for backtests. (ADR-0004)
- **Monitoring (to build before live):** Healthchecks.io heartbeat + an external dead-man's-switch (Cloudflare Worker / GitHub Actions) that can flat-cancel and flatten via the broker API.

## Daily rhythm (automated)

1. ~16:05-16:20 ET: after-close scan → rank, apply regime gate, generate `Intent`s. (ADR-0009)
2. Place next-open orders (MOO / marketable limit).
3. Intraday: lightweight event monitor; fire an off-cycle re-eval on a price-confirmed strong signal. (ADR-0011 triggers)
4. Log every signal, LLM verdict+rationale, order, and fill to the journal.

**Daily human check (2 min):** heartbeat green? positions == intended? overnight orders as expected? LLM cost within band?

## Incident playbooks

### I-1 · Daemon down / host unreachable
- **Detect:** Healthchecks.io misses pings.
- **Now (paper):** restart the VM/service; reconcile on boot; note the benchmark gap.
- **Live:** dead-man's-switch should already have flat-cancelled open orders. Promote the warm standby; reconcile against the broker (open orders + fills) before resuming; only then re-enable new entries.

### I-2 · Position running away / unexpected exposure
- **Now:** investigate the signal/log that opened it.
- **Live:** trust broker-side hard stops first; if absent or breached, **manually flatten** via broker UI/API; freeze new entries; root-cause before re-enabling. Never let an unmanaged position ride.

### I-3 · Broker API errors / orders rejected
- Exponential backoff; never blind-retry (idempotent client order IDs prevent double-placement).
- If rejections persist, halt new entries, hold existing positions, alert. Reconcile before resuming.

### I-4 · Data feed outage / stale or corrupt bars
- If bars are missing/stale at scan time: **skip the scan** (no trading on bad data) rather than act on partial data.
- If a corporate-action/adjustment anomaly is detected (R-03): quarantine the symbol, fall back to the reconciliation source, don't trade it until resolved.

### I-5 · LLM cost spike or rate-limit (429s)
- Tripwire fires (daily cost > 2× 7-day avg, or a conversation > 50K input tokens → likely agent-loop bug). (ADR-0007)
- Throttle (token-bucket at 80% OTPM); honor `retry-after`. If still degraded, **fall back to stat-only** (the stat layer is self-sufficient; the LLM is a veto layer) and alert.

### I-6 · OCI reclaim / account issue
- Confirm PAYG still active and within free limits (quarterly check). If the instance is gone: promote standby, re-provision OCI later. (ADR-0006, A-04/A-05)

### I-7 · Suspected key compromise
- Rotate Alpaca + Anthropic keys immediately; keys are trade-only with **withdrawal disabled**; confirm IP allow-list. (R-18)

## Kill-switch

- **Trigger:** automatic on heartbeat loss; **manual** via a documented one-command/endpoint.
- **Action:** cancel all open orders; optionally flatten to cash (configurable); stop new entries until manually re-armed.
- **Test:** part of the monthly drill — confirm it fires within ~2 minutes of heartbeat loss.

## Pre-flight checklist before going live (blocking)

- [ ] Paper-forward gate passed (ADR-0012): ≥2 quarters / ~12mo / ≥30-50 trades, PSR_diff vs SPY > 0.95, live tracks backtest-OOS.
- [ ] Capital-safety layer live: idempotent order IDs, broker-side hard stops, reconciliation-on-boot, dead-man's-switch tested. (R-06)
- [ ] Warm standby provisioned and failover-drilled. (ADR-0006)
- [ ] Keys: trade-only, withdrawal off, off-box, rotated. (R-18)
- [ ] All `assumptions.md` day-1 items VERIFIED.
- [ ] Start small (well under the full $4K); scale only after live behavior matches expectation.

## Routine drills

- **Monthly:** failover drill (stop primary, confirm standby + kill-switch within target RTO ~5 min).
- **Quarterly:** confirm OCI PAYG intact + $0 invoice; review `risk-register.md` and `assumptions.md`.

## Resources

- Broker: Alpaca dashboard + support; paper vs live base URLs.
- Monitoring: Healthchecks.io; dead-man's-switch endpoint.
- Secrets location: (fill in — env/secret store, NOT the repo).
- Decisions: `docs/adr/`; hazards: `docs/risk-register.md`.
