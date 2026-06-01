# Glossary

Reference for the dense domain terms used across the ADRs, risk register, and
research. One line each; ADR/section links where a term drove a decision. Update
when a new term of art enters the project's vocabulary.

## Market structure & execution

- **SIP (Securities Information Processor)** — the consolidated tape aggregating trades across all US exchanges; the "full market" view. (ADR-0004)
- **IEX feed** — trades executed only on the IEX exchange (~3% of volume); Alpaca's *free real-time* stream. Not signal-grade alone. (ADR-0004)
- **Opening / closing auction** — primary-exchange (NYSE/Nasdaq) price-discovery events; most volume prints here. Alpaca's daily open ≠ auction print ("first valid trade" methodology).
- **MOO / MOC** — Market-On-Open / Market-On-Close orders. We use **next-day MOO / marketable limit** (ADR-0009).
- **Slippage** — difference between expected and actual fill price; modeled as ≈ half-spread + k·ATR% (ADR-0012).
- **LULD halt** — Limit Up-Limit Down volatility trading pause.
- **Partial fill** — an order filled in pieces; residual stays open and must be tracked.
- **Fractional shares** — sub-1-share quantities; let a $4K book hold 6 names cleanly (ADR-0008/0011).

## Regulatory & account

- **PDT (Pattern Day Trader)** — legacy rule: 4+ day trades/5 days required $25K. **Eliminated 2026-06-04.** (ADR-0005)
- **IML / IMD (Intraday Margin Level / Deficit)** — the post-PDT framework; a deficit arises when an IML-reducing transaction drops withdrawable equity below maintenance margin. Unleveraged trading never triggers it. (ADR-0005)
- **GFV (Good-Faith Violation)** — selling a security bought with unsettled funds before settlement; 3/12mo → 90-day settled-cash-only restriction. Avoided by using margin. (ADR-0005)
- **Freeriding** — buying then paying with proceeds of selling that same security pre-settlement; single violation → 90-day Reg T freeze.
- **T+1 settlement** — trades settle one business day after execution (US standard since May 2024).
- **Reg T / Rule 4210** — Fed/FINRA margin rules; $2,000 margin-account floor, 50% initial margin, 25% maintenance.
- **Unleveraged margin account** — a margin account never using borrowed buying power: settlement-friction immunity without leverage risk. (ADR-0005)

## Data quality

- **Survivorship bias / SBF** — bias from testing only currently-listed names; "survivorship-bias-free" data includes delisted tickers. Can inflate momentum CAGR 1,000+ bps. (ADR-0004, R-01)
- **Point-in-time** — data as it was known *on each historical date* (e.g., index membership as-of, fundamentals as-filed) — no back-propagation of later info.
- **Look-ahead bias** — using information not yet available at decision time; the cardinal backtest sin. (ADR-0012, R-15)
- **Corporate actions** — splits, dividends, spinoffs. **Ex-date** (price adjusts) vs **pay date** (cash arrives). Alpaca has documented adjustment bugs. (ADR-0004, R-03)

## Strategy

- **Cross-sectional momentum** — rank names by past return, hold the leaders. The selector. (ADR-0011)
- **Time-series / absolute momentum** — an asset's own trend vs cash/T-bills; basis of the **regime gate**. (ADR-0011)
- **12-1 momentum** — trailing 12-month return skipping the most recent month (avoids 1-month reversal). (ADR-0011)
- **Dual momentum / GEM** — Antonacci's absolute+relative momentum over a few broad assets. We borrow only its absolute-momentum gate. (ADR-0011)
- **Regime gate** — trade equities only when the market is in an uptrend (e.g., SPY > 200-day MA); else cash. Sidesteps bear markets. (ADR-0011)
- **Inverse-volatility sizing** — weight ∝ 1/σ; improves Sharpe and dampens momentum crashes vs equal-weight. (ADR-0011)
- **Momentum crash** — sharp reversal that punishes momentum after deep drawdowns (e.g., 2009). (R-04)
- **Factor crowding / decay** — alpha erosion as a factor gets popular; momentum premium has decayed from the 1990s. (R-05)
- **PEAD (Post-Earnings-Announcement Drift)** — tendency of prices to drift in the direction of an earnings surprise.

## Backtesting & statistics

- **Walk-forward (rolling / anchored)** — re-fit on a moving in-sample window, evaluate the next out-of-sample window; stitch OOS results. (ADR-0012)
- **IS / OOS** — in-sample (fit) vs out-of-sample (evaluate). Only OOS counts.
- **Purge & embargo** — drop/gap training data that overlaps the test window to prevent leakage from overlapping holding periods (López de Prado).
- **Deflated Sharpe Ratio (DSR)** — Sharpe adjusted for the number of trials tried and their variance; guards against selection. Want > 0.95. (ADR-0012)
- **PBO (Probability of Backtest Overfitting)** — via CSCV; want < 0.5. (ADR-0012)
- **White's Reality Check / Hansen SPA** — tests whether the *best* of many variants truly beats the benchmark given the full search.
- **Block bootstrap** — resampling contiguous return blocks (preserves serial correlation) for confidence intervals.
- **PSR (Probabilistic Sharpe Ratio)** — probability a Sharpe exceeds a threshold, accounting for skew/kurtosis; we use the **difference-vs-SPY** form, want > 0.95. (ADR-0012)
- **MinTRL (Minimum Track Record Length)** — track length needed for statistical confidence in a Sharpe; longer for the difference-vs-SPY. (ADR-0012)
- **WFE (Walk-Forward Efficiency)** — OOS return ÷ IS return; want > ~0.5.
- **Sharpe / Sortino / Calmar** — return per unit of total vol / downside vol / max drawdown.
- **Max drawdown / time-under-water** — largest peak-to-trough loss / time to recover it.
- **Alpha / beta** — excess return vs / sensitivity to the benchmark (SPY).

## Infrastructure & LLM

- **OCI / ARM A1** — Oracle Cloud / its free Ampere ARM compute shape (4 OCPU / 24 GB). (ADR-0006)
- **PAYG (Pay-As-You-Go)** — OCI billing upgrade that disables idle-reclaim while staying $0 within free limits. (ADR-0006)
- **Idle-reclaim** — OCI stopping a VM idle on CPU+network+memory for 7 days. (ADR-0006, R-07)
- **Dead-man's-switch** — external watcher that flat-cancels/flattens on heartbeat loss; the core capital-safety control. (ADR-0006, runbook)
- **Idempotent client order ID** — a caller-supplied order ID so retries-on-restart don't double-place. (R-06, runbook)
- **Reconciliation-on-boot** — querying broker open orders + fills at startup to resync local state. (R-06, runbook)
- **Prompt caching** — Anthropic discount on a stable prompt prefix (90% off reads, but write premium + min-token + TTL caveats → 40-60% realistic). (ADR-0007)
- **Extended / adaptive thinking** — model internal reasoning tokens, **billed as output**; the main hidden LLM cost. (ADR-0007)
- **ITPM / OTPM** — input / output tokens-per-minute rate limits; Tier-1 Sonnet OTPM (8K) binds first. (ADR-0007)
- **Console API key** — an Anthropic developer key (distinct from a Claude Max chat subscription) — what the daemon uses. (ADR-0007)

## Tools & vendors

- **Lumibot** — Python, MIT, Alpaca-native trading framework with AI-agent tooling; our executor/runtime. (ADR-0003)
- **vectorbt (OSS)** — fast vectorized backtest/parameter-sweep library; research sandbox only. (ADR-0003)
- **Alpaca** — commission-free US broker + data API; paper and live. (ADR-0004, 0005)
- **Tiingo / FMP / Finnhub / Benzinga / Norgate** — data vendors: Tiingo/FMP (SBF backtest data), Finnhub (free context), Benzinga (Alpaca's free news), Norgate (gold-standard SBF, Windows-only). (ADR-0004)
