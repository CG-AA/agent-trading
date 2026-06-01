# Risk Register

Living document — review at each phase gate (paper start, real-money start) and
whenever a new risk surfaces or a mitigation changes. Likelihood/Impact are H/M/L.
"Phase" notes when the risk becomes active (Paper now / Real-money later).

| ID | Risk | Cat | Lik | Imp | Mitigation | Phase / Status |
|---|---|---|---|---|---|---|
| R-01 | Survivorship bias inflates backtest → false go-live | Data | H | H | SBF data + point-in-time universe (ADR-0004, 0012) | Backtest / mitigated-by-design |
| R-02 | Overfitting on thin, regime-clustered history | Model | H | H | ≤3-5 params; walk-forward + purge/embargo; DSR>0.95, PBO<0.5; **paper-forward is the binding gate** (ADR-0012) | Backtest / open |
| R-03 | Alpaca corporate-action adjustment bugs corrupt signals | Data | M | H | Reconcile `adjustment=all` vs a 2nd source across split/spinoff/special-div events (ADR-0004) | Build / open |
| R-04 | Momentum crash (sharp reversal, 2009-style) | Model | M | H | Absolute-momentum regime gate + inverse-vol sizing + LLM blow-off veto (ADR-0011) | Live / mitigated-by-design |
| R-05 | Momentum decay / factor crowding erodes edge | Model | M | M | Modest return expectations; LLM crowding veto; monitor live-vs-backtest tracking | Live / monitor |
| R-06 | Mid-trade host disappearance → orphaned/unmanaged position | Infra | M | H | Idempotent client order IDs; broker-side hard stops; reconciliation-on-boot; external dead-man's-switch kill-all (ADR-0006) | **Real-money** / deferred |
| R-07 | OCI idle-reclaim or account purge takes daemon down | Infra | M | M | PAYG upgrade + hourly keep-busy task + warm standby before real money (ADR-0006) | Paper / mitigated |
| R-08 | LLM cost runaway (agent-loop bug, retry storm) | Cost | M | M | effort=medium; tiered routing; cost tripwires (daily >2× 7-day avg; convo >50K tok); budget alert (ADR-0007) | Build / mitigated-by-design |
| R-09 | LLM hallucinates a ticker or makes a bad veto | Model | M | M | LLM bounded to the stat shortlist (cannot invent names); validate every symbol against a live security master (ADR-0002, 0011) | Build / mitigated-by-design |
| R-10 | Alpaca free lookback shorter than needed for backtest window | Data | M | M | Day-1 verify (A-01); fall back to FMP/Tiingo for long history (ADR-0004) | Build / open |
| R-11 | Settlement lockout (GFV/freeriding) freezes the account | Reg | L | H | Margin account used unleveraged immunizes against this (ADR-0005) | Live / mitigated-by-design |
| R-12 | Broker/API change breaks integration (e.g., legacy PDT fields deleted 2026-07-06) | Infra | M | M | Build against new `buying_power` field; never reference deprecated fields (ADR-0005); pin SDK versions | Build / mitigated |
| R-13 | Drawdown exceeds tolerance; capital loss | Capital | M | H | Regime gate to cash; inverse-vol sizing; 6-name diversification; start small after paper gate (ADR-0011, 0012) | Real-money / open |
| R-14 | Vendor lock-in / abandonment (Lumibot, OCI free, data vendor) | Infra | L | M | Pin & fork Lumibot; portable aarch64 binaries; data layer behind an abstraction so providers are swappable | Ongoing / monitor |
| R-15 | Look-ahead/timing bug in live signal generation | Model | M | H | Compute after close, execute next open; assert features ≤ decision time; no `end=now` reads near close (ADR-0009, 0012) | Build / mitigated-by-design |
| R-16 | Short-term-gains tax + wash-sale drag | Capital | M | L | Track tax lots; model after-tax; revisit at real-money phase | Real-money / deferred |
| R-17 | Single-source research error propagates into a decision | Process | M | M | Dual-AI adversarial on high-stakes decisions; primary-source verification (caught the LEAN "2024" date error) | Ongoing / mitigated |
| R-18 | API key / secret exposure on the host | Security | L | H | Secrets off-box (env, not repo); trade-only keys with **withdrawal disabled**; rotate; IP-whitelist (ADR-0006) | Real-money / open |

## Top risks to watch

1. **R-02 overfitting** — the central threat to a momentum strategy on thin data. The paper-forward gate (ADR-0012) exists specifically to catch what the backtest can't.
2. **R-01 survivorship bias** — the most common way a retail backtest lies; addressed by design but verify the data actually delivers it.
3. **R-06 mid-trade host failure** — the way an automated system loses real money even with a good strategy; mandatory controls before any live capital.
