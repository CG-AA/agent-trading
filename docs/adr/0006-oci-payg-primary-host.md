# ADR-0006: OCI A1 + Pay-As-You-Go as primary host

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Dual-AI adversarial — the two **disagreed** (Claude → OCI-PAYG primary; Gemini → Hetzner primary). Reconciled by workload + stage analysis.

## Context

We need a 24/7 host for the daemon. The debate: free-but-stochastic OCI Always Free
vs. paid-but-deterministic Hetzner. Gemini argued Hetzner-primary on storage I/O
(OCI 55 MB/s NFS vs Hetzner 2.5 GB/s NVMe) and clock-drift grounds. Claude argued
OCI-PAYG-primary and surfaced Hetzner's own 2024-26 capacity incidents + EU-only
footprint + unappealable-ban history.

## Decision

**OCI VM.Standard.A1.Flex (4 OCPU / 24 GB), upgraded to Pay-As-You-Go**, home region
**London or Phoenix** (NOT Frankfurt/Singapore — now capacity-starved). Single host
for the paper stage.

**Reconciliation:** Gemini's storage/clock arguments are real but bind **HFT/MFT**
workloads, not ours — we pull daily bars once a day and trade next-open; 55 MB/s and
50 ms clock drift are irrelevant. And the current stage is **paper trading — no
capital at risk** — so host reliability is a benchmark-continuity concern, not a
loss one. Both reasons collapse the debate in OCI's favor for now.

## Consequences

**Positive:** $0/mo within Always-Free limits; PAYG disables idle-reclaim and removes the abandoned-account risk; 24 GB RAM leaves ample room for the LLM layer + caches.
**Negative / costs:** PAYG requires a $100 card auth (immediately reversed); idle-reclaim exemption is documented but not a contractual SLA → also run a light hourly keep-busy task; capacity can still be scarce at signup (home region is permanent — choose carefully).
**Cost correction:** "$7/mo is a rounding error" was **wrong** — at $4K it's ~2-3%/yr drag (10-20% of realistic gross profit). Cap total infra at ~1 month of expected gross profit (~$3-6/mo).

**Before real money (deferred to the real-capital phase, not the paper MVP):**
- Warm standby in a different provider/country: **AWS Lightsail $5** (us-east-1) or **Hetzner CAX21** (€7.99-8.49/mo, non-crypto only; Netcup an option).
- **Capital-safety layer (host-independent, the real point):** external dead-man's-switch (Cloudflare Worker / GitHub Actions cron) that flat-cancels all orders + flattens positions on heartbeat loss; idempotent client order IDs; broker-side hard stop-losses; reconciliation-on-boot; `chrony`; systemd `Restart=always`.

## Alternatives considered

- **Hetzner CAX21 primary (Gemini):** better raw determinism, but EU-only ARM, a 17-month rolling capacity incident (Jun 2024–Nov 2025) + a fresh Apr 2026 one randomly throttling existing customers, and a history of final bans. Better as *standby*. Its determinism edge doesn't bind a daily-bar workload.
- **Self-hosting at home:** viable only as a third-tier watchdog (no ISP SLA, dynamic-IP whitelist pain).
- **Scale-to-zero (fly.io auto-stop, Cloudflare Workers as host, Render free):** break persistent sessions. Rejected.

## References

- `/space/trading/TAS-Draft-260520/Daemon_hosting_REVISE.md`; plan file §A4.
