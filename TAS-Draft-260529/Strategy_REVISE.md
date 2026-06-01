# Red-Team Critique: Layered Momentum Swing Strategy for a $4,000 Retail Account

**Verdict up front: REVISE.** The core idea (cross-sectional 12-1 momentum + a single trend gate) is defensible and survives 2024-2026 evidence; the rest of the stack is over-engineered, partially redundant, and operationally fragile for a $4,000 account. The strategy as written is unlikely to beat SPY on a risk-adjusted basis, but a simpler, parameter-light variant has a real shot.

## TL;DR
- **Layer redundancy and over-engineering are the biggest theoretical problem**: the portfolio-level 200-day SPY gate, the per-name 200-day filter, and 12-1 relative strength are highly correlated signals. With four overlapping layers plus a discretionary LLM overlay there is heavy researcher-degrees-of-freedom risk on top of a momentum factor that has measurably decayed since the 1990s — Lee (2024, "Not All Factors Crowd Equally," arXiv:2512.11913) estimates the momentum premium has compressed from ~10%/yr in the 1990s to ~2%/yr today and finds "mechanical factors (momentum, reversal) fit the [hyperbolic decay] model … crowding accelerated post-2015."
- **The 200-day gate is provably lag-prone in fast crashes** — it fired after roughly 12% drawdown in Feb 2020 (S&P 500 closed below its 200-day SMA on Feb 27, 2020, peak-to-trough −33.9%), after ~7% in Oct 2018 (CNBC, Oct 11, 2018: *"S&P 500 busts below 200-day moving average — Wall Street's anxieties took a new turn Thursday evening after the stock market broke below a key technical level that has supported the market for the past three years"*), and after ~9% in the April 2025 "Liberation Day" selloff (cross on March 10, 2025; peak-to-trough −18.8% per Innovator ETFs). In all three cases the signal turned back on near recovery highs, encoding round-trip whipsaw losses.
- **Six holdings on $4,000 is too concentrated** even with fractional shares (Statman 1987 puts the diversification minimum at 30-40 names; 2004 update >120), the monthly rebalance does not match the stated "weeks" horizon, and the LLM veto layer is the most unfalsifiable piece of the stack and the most prone to look-ahead and distraction biases documented by Glasserman & Lin (2023, J. Financial Data Science 6(1):25-42). A simpler 2-layer system (sector-ETF dual momentum, or 15 names of residual momentum with a single multi-horizon trend gate) is more likely to dominate.

## Key Findings

### 1. The four-layer stack is over-complex and partially double-counts itself
The spec stacks (a) 12-1 cross-sectional rank, (b) a portfolio-level absolute-momentum gate (SPY > 200d SMA AND SPY 12-1 > T-bill), (c) a per-name 200-day filter, and (d) a sector-ETF breadth sleeve, plus an LLM veto layer. The redundancy is structural, not stylistic:

- The per-name **price > 200-day MA** filter (c) is a near-monotonic function of the **12-1 relative-strength** screen (a). A stock cannot remain in the top decile of trailing 12-1 returns and simultaneously sit well below its 200-day average for any extended period; in a long-only US large-cap universe these screens overlap on the order of 70–90% of names. You are paying for one screen and applying it twice.
- The **portfolio-level 200d SPY gate** (b) and the **per-name 200d filter** (c) are also highly correlated: when SPY is below its 200d, a large majority of S&P 500 names are too (in the Q4 2018 trough only ~11% of S&P 500 stocks were above their 200d per Nasdaq Market Intelligence; in the March 2020 trough, 26% were above). The portfolio gate is therefore mostly a sufficient statistic for the per-name gate.
- This is the canonical setup for **in-sample overfitting**. Lee (2024, "Not All Factors Crowd Equally") documents that **mechanical factors (momentum, reversal) exhibit hyperbolic alpha decay (R² = 0.65 vs. the model), and crowding has accelerated post-2015**, with the momentum premium dropping from ~10%/yr in the 1990s to ~2%/yr today. Stacking four highly-correlated screens does not recover that lost premium; it just narrows the live universe and increases turnover.

### 2. The parameter set is the canonical "published" set — and that's a warning
The 12-1, 200-day, inverse-vol, monthly rebalance, 6-holding configuration is essentially the Jegadeesh-Titman / Faber / Antonacci / AQR canon. That is not in itself bad — those are the parameters with the most out-of-sample evidence — but for a 2026 *retail* trader, that is exactly the parameter set whose excess premium has been most arbitraged:

- **Bouchaud-Bourgeron et al. (arXiv:2001.04185, "Zooming In on Equity Factor Crowding")** showed that "rebalancing of a Momentum portfolio can explain between 1–2% of order flow, and that this percentage has been significantly increasing in recent years." Mechanical 12-1 rebalances on the last trading day of the month are a measurable footprint in execution data.
- **AQR Funds' own factor description** lists crowding as a stated risk: *"Popular momentum names may become over-owned and volatile."* Cliff Asness, in his "Siren Song" piece, has refused to declare momentum dead but notes the non-value factors look expensive on most spread metrics.
- **JP Morgan Asset Management Factor Views, 2Q 2026**: *"the dispersion within the momentum factor (the difference in return between momentum winners and losers) is the widest since 1990. That raises the risk of a period of sharp factor underperformance."* This is precisely the asymmetric-tail regime in which crowded momentum crashes.
- **Baltussen, Dom, van Vliet & Vidojevic (2026, J. Portfolio Management, summarized at CFA Institute Dec 17, 2025)** confirm momentum is durable across 150 years and 40 countries but document **maximum drawdowns as large as −88% for traditional price momentum**, and that **volatility scaling and dynamic risk controls can reduce drawdowns by roughly half**. The canonical published configuration has the worst tail in the momentum family.
- **Morningstar Factor Monitor (Q1 2025, Q2 2025) and MSCI Q1 2025**: momentum was Q1 2025's worst factor in the U.S. (hurt by tilt to cyclicals as Liberation-Day volatility hit), then Q2 2025's best — the documented "whip-flip" signature of post-publication, sentiment-driven momentum.

The strategy as written has no factor-timing or vol-scaling override and is therefore fully exposed to that asymmetric tail.

### 3. Monthly rebalance is mismatched with a "weeks-horizon" mandate
The spec says "weeks to months" then specifies monthly re-rank. That mismatch is more than cosmetic:

- A monthly 12-1 signal has an effective holding period that is *quarters*, not weeks: realized name-level turnover is typically 25–35% per month, implying an average holding life of three to four months. Validea and most academic implementations confirm monthly rebalance is required to capture the 12-1 effect — but that means the strategy is a *medium-term factor sleeve*, not "swing trading."
- **He, Molyboga & Qian (J. Portfolio Mgmt, Nov 2020, "Short-Term Trend: A Jewel Hidden in Daily Returns")** showed that adding a short-duration (weekly) time-series momentum signal materially improves performance at turning points — exactly the regime where 12-1 monthly fails. If the user genuinely wants a weeks horizon, weekly rank with a hysteresis band is the appropriate cadence; if they want monthly, they should call it factor investing, not swing trading.

### 4. The 200-day gate lags badly in fast crashes — quantified
This is the single biggest empirical hole in the spec. Concrete evidence:

- **COVID, Feb-Mar 2020:** S&P 500 peaked Feb 19, 2020 at 3,386.15. The index closed below its 200-day SMA on **Feb 27, 2020** at 2,978.76 — i.e., the gate fired after a **~12% drawdown had already occurred**. Peak-to-trough by March 23, 2020 was **−33.9%** (ScienceDirect, "The COVID crash of the 2020 U.S. Stock Market": *"the S&P 500 index … dropped from 3386.1 on February 19, 2020 to 2237.4 on March 23, 2020, losing 33.9% of its value"*). The gate then flipped back on near the recovery highs, encoding both the down-leg and the missed up-leg.
- **Q4 2018:** S&P 500 peak Sept 20-21, 2018 at 2,940.91. CNBC, Oct 11, 2018: *"S&P 500 busts below 200-day moving average — Wall Street's anxieties took a new turn Thursday evening after the stock market broke below a key technical level that has supported the market for the past three years."* Close that day ~2,728 — a ~7% drawdown before the signal. Peak-to-trough 2,940.91 → 2,351.10 (Dec 24, 2018) = **−19.9%**. Market then recovered to new highs by April 2019 — a classic whipsaw.
- **Liberation Day, April 2025:** SPY peaked Feb 19, 2025 ($613.23). S&P 500 closed below its 200-day SMA on **March 10, 2025** (~5,614, ~8.6% off peak). Peak-to-trough by April 8 was **−18.8%** (Innovator ETFs: *"With its 18.8% max drawdown … the S&P 500 was knocking on the door of another bear market"*). The signal re-engaged in mid-May 2025 after most of the recovery — full whipsaw.
- **August 2024 yen-carry unwind:** Even faster — single-day S&P −3.0%, VIX intraday above 60 per BIS Bulletin No. 90 (*"in off-hours trading, the VIX spiked to levels above 60"*); BIS Bulletin No. 95, "Anatomy of the VIX spike in August 2024," states *"On 5 August 2024, the Cboe volatility index (VIX) … recorded its biggest ever one-day spike, increasing by 180% to almost 66 pre-market,"* with less-liquid put options accounting for "more than 85% of the spike." The TOPIX 500 fell 12.3% in local currency, its largest single-day drop since October 1987 (Avantis Investors). The 200-day signal never fired here (peak-to-trough only ~8%), illustrating that any crash control with monthly cadence is structurally too slow for vol-of-vol events.

Corey Hoffstein (Newfound Research) is the canonical citation: in "Fragility Case Study: Dual Momentum GEM" (2019) he documented "several investors bemoaned that GEM kept them invested in the stock market during the last quarter of 2018" (per Antonacci's OptimalMomentum reply) — i.e., the 200d-class signal failed in real time exactly as the math predicts. QuantifiedStrategies' explicit backtest of an S&P 500 200d strategy from 1960 confirms: CAGR 6.75% vs. buy-and-hold ~7% (ex-dividends), with drawdown reduction but ~7 whipsaw trips in summer 2010 alone, only one profitable.

**Better/complementary crash controls** (all with 2024-2026 support):
- **Faster trend signals or trend-signal ensembles** (50/100/200-day blend, or multi-horizon TSMOM as in Moskowitz-Ooi-Pedersen 2012 and the Dec 2025 "Nonlinear Time Series Momentum" paper by Moskowitz, Sabbatucci, Tamoni & Uhl).
- **Volatility targeting / vol scaling** (Barroso-Santa Clara 2015; restated in Baltussen et al. 2026: *"volatility scaling and dynamic risk controls can reduce drawdowns by roughly half"*).
- **Tail hedging via long puts or VIX calls** — uniquely appropriate for August-2024-style vol-of-vol events that a moving average cannot catch.
- **Breadth-based exits** (% of S&P 500 above 50d/200d), which deteriorated *before* the index breaks in 2018, 2020, and 2025.

### 5. Six holdings on $4,000 is too concentrated
Even with fractional shares (which eliminate odd-lot constraints), 6 names is well below any reasonable diversification threshold:

- **Statman (1987, JFQA 22:353-363): *"a well-diversified portfolio of randomly chosen stocks must include at least 30 stocks for a borrowing investor and 40 stocks for a lending investor."*** Statman's 2004 Financial Analysts Journal update ("The Diversification Puzzle") pushed the figure to **>300 in modern markets**, driven by rising idiosyncratic vol.
- **Behind the Balance Sheet / Ensemble Capital**: "around 25 stocks is the level at which an additional stock provides little additional diversification benefit."
- The momentum sleeve specifically is worse than random selection: by construction it concentrates in recent winners, which are typically clustered by sector (e.g., AI-megacap cluster in 2024-2025). A 6-name momentum portfolio is realistically 2-3 effective bets after sector clustering. Single-name event risk (earnings, regulatory hits, fraud) can produce a 20-40% one-day loss that destroys an entire month of expected portfolio return.
- **The fractional-share argument cuts in the *other* direction**: there is no diversification penalty to going from 6 to 15-20 names on $4,000. The fixed costs are commission-free; the only marginal cost is spread, which on liquid large-caps is ~1bp. There is no defensible reason to stop at 6.

### 6. The LLM overlay is the least falsifiable layer
The veto/resize LLM layer is the most theoretically interesting and the most operationally dangerous piece:

- **Look-ahead bias is documented and severe.** Glasserman & Lin (2023, arXiv 2309.17322; published 2024 J. Financial Data Science 6(1):25–42): *"backtesting produces biased results if the training and backtesting periods overlap. This bias can take two forms: a look-ahead bias, in which the LLM may have specific knowledge of the stock returns that followed a news article, and a distraction effect, in which general knowledge of the companies named interferes with the measurement of a text's sentiment."* For a 2026 model with a 2024-2025 training cutoff, ANY backtest in 2024-2025 is contaminated.
- **Anti-momentum tension is real.** A core momentum thesis is the "wall of worry": stocks with negative recent sentiment but positive 12-1 returns are precisely the names that continue to outperform (Hong-Lim-Stein 2000 on underreaction). An LLM scanning news headlines will systematically downweight or veto these names — that is, the overlay is structurally negatively correlated with the signal it is supposed to validate.
- **Live LLM trading evidence is fragile and adversarially vulnerable.** Iacovides et al. (2026 arXiv:2601.13082, "Adversarial News and Lost Profits") show that **simple homoglyph attacks on headlines can produce a 17.7% cumulative-return loss in a single LLM-driven algorithmic system** (worst case TSLA, Feb 28, 2024). The MDPI 2026 hybrid LLM/FinBERT study claiming 51% excess return p.a. over 16 years includes a 2010-2023 training-cutoff overlap and is therefore contaminated by exactly the Glasserman-Lin bias.
- **Falsifiability is the root issue.** A discretionary LLM veto creates an unbounded researcher-degrees-of-freedom problem: any underperformance can be attributed to "the LLM should have caught it"; any outperformance can be attributed to the LLM. Without pre-registered prompts, locked model versions, deterministic seeds, and strict out-of-training-cutoff data, the alpha contribution of the overlay is **fundamentally unmeasurable in a small-N retail context.**

The honest assessment: an LLM veto layer on a 6-name systematic portfolio is **closer to discretionary trading with a momentum starting point** than to a systematic strategy with a discretionary overlay. The "but the LLM only vetoes" phrasing does not save it, because veto-only is still a binary discretionary action.

### 7. Construction approaches the spec misses
- **(i) Residual / idiosyncratic momentum** (Blitz, Huij & Martens 2011, J. Empirical Finance 18:506-521): rank stocks on Fama-French residual returns rather than total returns. Result: *"residual momentum earns risk-adjusted profits that are about twice as large as those associated with total return momentum; is more consistent over time; and less concentrated in the extremes of the cross-section of stocks."* Confirmed out-of-sample by Huij & Lansdorp (2017, SSRN 2929306) across multiple global universes. Blitz, Hanauer & Vidojevic (2017) "Idiosyncratic Momentum Anomaly" showed iMOM *subsumes* total-return momentum in some tests, with **roughly double the Sharpe ratio of price momentum and substantially lower crash risk**. **Both Robeco and AQR run live iMOM strategies.** Baltussen et al. 2026 confirms residual momentum "isolat[es] company-level news and typically produc[es] smoother, higher-Sharpe results." Its absence here is a meaningful omission.
- **(ii) Factor-neutral or beta-neutral momentum** (Hanauer & Windmüller 2022 J. Banking & Finance, "Enhanced Momentum Strategies", Robeco/neXDos): rank stocks on returns net of size, value, and beta exposures. Reduces the time-varying factor tilt that drives momentum crashes (Daniel-Moskowitz 2016). Approximated for retail by sector-neutralizing the selection (which the spec does not do).
- **(iii) Sector-ETF dual momentum (Antonacci)**: rank the 11 SPDR sectors on 12-month total return, hold the top 1-3 sectors if their absolute momentum exceeds T-bills, otherwise hold bonds. Per CXO Advisory quoting Antonacci directly: *"Over this entire 40-year period [1974-2013], GEM has an average annual return of 17.43% with a 12.64% standard deviation, a 0.87 Sharpe ratio, and a maximum drawdown of 22.7%"* vs. ACWI's 0.22 Sharpe. **But post-publication decay is severe and documented**: per Aissaoui's analysis of GEM, pre-publication (1974-2013) returned 17.43% / 12.64% SD / −22.72% max DD, vs. post-publication (2014-2021) **5.89% / 16.36% SD / −33.72% max DD** — a near-tripling of drawdown and collapse of returns. Antonacci's framework remains more robust than single-name momentum at $4,000 scale, but the published numbers should not be the live expectation.
- **(iv) Time-series / managed-futures momentum** (Moskowitz, Ooi & Pedersen 2012 JFE 104:228-250; AQR live data updated through 2024): 12-month TS momentum across 58 instruments produced *"persistence in returns for 1 to 12 months that partially reverses over longer horizons … A diversified portfolio of time series momentum strategies across all asset classes delivers substantial abnormal returns with little exposure to standard asset pricing factors and performs best during extreme markets."* The 2025 Moskowitz-Sabbatucci-Tamoni-Uhl "Nonlinear Time Series Momentum" extends this with machine-learning enhancements. The retail-implementable version is per-ETF TSMOM (e.g., long SPY if SPY 12-1 > 0, otherwise cash). That single signal captures most of what the spec's gate (b) is trying to do, with cleaner math.

### 8. Transaction-cost mechanics at $300-650 per position
- **Liquid large-cap spreads are tight but not free**: AAPL-class names quote $0.01 (~0.5-1 bp) in calm markets, but spreads widen sharply at the open and at vol spikes. **In March 2020 SPY's spread blew out from $0.01 to 50 cents** (per Stocknear analysis); August 2024 saw single-stock spreads in liquid names widen 3-5x for several hours.
- **Next-open execution is the worst possible execution choice.** The 9:30 AM open is the most-cited high-spread window across multiple practitioner sources. A monthly rebalance executed on the next-open after end-of-month scanning will systematically pay the wide-spread tax.
- **Realistic per-trade drag**: $400 average position, ~3-5 bps round-trip spread = $0.12-0.20 per name per trade. At ~30% monthly turnover (~2 round-trips/month/name × 6 names), this is roughly $1.50-2.50/month, or **~0.04-0.06% per month, ~0.5-0.7% per year** on a $4,000 account. Not crippling — but a real headwind against an already-decayed momentum premium that **Lee (2024) estimates at ~2%/year gross.**
- **The fractional-share infrastructure adds a hidden cost**: brokers route fractional orders through internal inventory at the *next available price*, not at the displayed NBBO, and price improvement is rare. For names traded under 1 share, the effective spread can be 2-3x the displayed spread.

Net: transaction costs are not a deal-breaker, but they tighten the strategy's already-narrow expected edge.

## Concretely Better Specification (the "Revise" proposal)

**Universe.** Same — 40-80 liquid US large-caps + 11 SPDR sectors. Track sector membership to cap clustering.

**Signal layer (replace four layers with two).**
1. **Residual 12-1 momentum** (Blitz-Huij-Martens) computed as 12-1 return minus the market-beta-adjusted return (a CAPM-residual is sufficient for retail; full FF3 residual is better if data permits). This single signal subsumes both the total-return 12-1 and the price>200d filter and has roughly double the published Sharpe of total-return momentum with materially lower crash risk.
2. **Time-series momentum gate at multiple horizons** (replace the 200d binary gate): hold the equity sleeve only if SPY 12-1 excess return > 0 AND SPY 3-month return > 0 (2-of-2 fast/slow trend confirmation; faster signal catches Feb 2020 / April 2025 cases earlier, slower signal filters whipsaws like 2018-2019).

**Position sizing.**
- **15 holdings** (not 6), inverse-volatility weighted with hard 10% per-name cap. Below Statman's 30 but above the 6-name concentration cliff. With fractional shares, 15 × ~$260 = $3,900, leaving a 2-3% cash buffer.
- **Volatility targeting** at the portfolio level: scale gross exposure to target 10-12% annualized vol. This is the single most-supported risk control in the 2024-2026 momentum literature (Baltussen et al. 2026; Barroso-Santa Clara 2015).

**Rebalance cadence.**
- **Bi-weekly rank, monthly forced-rebalance with 20% hysteresis band on rank-drop exits.** Hysteresis is the published cost-mitigation Novy-Marx & Velikov (2016, 2019; restated in "Smart Rebalancing," Financial Analysts Journal 2024) identify as the most effective turnover-reduction lever for momentum. The "weeks horizon" claim is now honest: re-ranks every two weeks.

**Crash control (replace 200d gate).**
- Primary: the multi-horizon TS momentum gate above.
- Secondary: **breadth deterioration trigger** — cut gross exposure by 50% if % S&P 500 above 50-day SMA drops below 30%. Breadth deteriorated before the index break in 2018, 2020, and 2025.
- Optional: **convex tail hedge** — a small (1-2% per quarter) allocation to long ~3-month OTM SPY puts during quarters when momentum dispersion (top-decile minus bottom-decile 12-1 spread) sits in the top quintile of its 5-year distribution. (JP Morgan 2Q 2026 flagged this metric at its widest since 1990, a regime indicator for momentum crashes.)

**LLM overlay (the hardest revision).**
- **Strip the LLM from the live execution path.** Move it to a *monitoring* role: flag earnings within the next 5 days (deterministic, not LLM judgment) and flag SEC filings (deterministic).
- For any genuine discretion, require (a) a pre-registered, locked prompt, (b) a model with a knowledge cutoff at least 6 months before the trade date (eliminates Glasserman-Lin look-ahead), and (c) a published veto log for post-hoc attribution. If the user is unwilling to do all three, cut the LLM entirely.

**Execution.**
- Use VWAP-style spreading over the first 30-60 minutes, not the opening auction, for monthly rotations. Limit orders at midpoint with 10-bp tolerance.

**Realistic expectations.** Even with these changes, beating SPY on Sharpe over the next 5 years requires the momentum premium not to fully collapse. The honest base case is **Sharpe parity with SPY ± 0.2, slightly lower max drawdown, modestly higher tail risk.** A $4,000 account with these mechanics is fundamentally an *educational* allocation; the user should size expectations accordingly.

## Recommendations (staged, with benchmarks)

**Stage 1 (immediate).** Cut layer (c) per-name 200d filter (redundant with 12-1) and the LLM veto layer in its current form. Increase from 6 to 12-15 holdings. Move rebalance to bi-weekly. **Benchmark to revisit:** rolling 12-month return vs. SPY; if the simplified version doesn't track SPY within ±400 bps over 12 months, the universe is broken or vol-targeting is mis-calibrated.

**Stage 2 (within 3 months).** Replace total-return 12-1 ranking with residual (CAPM-beta-adjusted) 12-1 ranking. Add explicit portfolio vol-targeting at 10-12%. **Benchmark:** Sharpe of the live book vs. SPY over a rolling 6 months; if Sharpe gap to SPY exceeds −0.3 with 95% confidence, abandon and switch to dual-momentum-on-sector-ETFs.

**Stage 3 (within 6 months).** Add breadth-based gross-exposure cut and consider a small convex tail hedge in high-dispersion regimes. **Benchmark:** drawdown during the next ≥10% SPY correction; if portfolio drawdown is not at least 30% smaller than SPY's, the crash control is failing.

**Kill criteria (overturn the whole approach).**
- 18-month rolling Sharpe below SPY by more than 0.4.
- Two consecutive 12-month periods of underperformance vs. SPY > 600 bps.
- Documented LLM-induced single-trade loss exceeding 5% of account.
- Momentum-factor dispersion crash coincides with > 25% drawdown despite gates engaged.

**Pivot recommendation.** If the user is a genuine beginner with $4,000 whose actual objective is "beat SPY on Sharpe," the highest-probability strategy is **NOT a single-name momentum book at all** — it is Antonacci-style dual momentum on the 11 SPDR sectors (top 2 sectors if absolute momentum > T-bills, else short-term Treasuries), monthly rebalance, no LLM. Antonacci's 1974-2013 backtest produced 17.43% CAGR / 0.87 Sharpe / −22.7% max DD vs. ACWI 0.22 Sharpe; **users must price in post-publication decay** (2014-2021 GEM ran 5.89% / 16.36% SD / −33.72% max DD per Aissaoui), but it still sidesteps both single-name blowup risk and most of the spread/turnover cost, and is operationally trivial. This is the "OVERTURN" path if the user's true goal is risk-adjusted SPY outperformance with minimum operational complexity.

## Caveats
- All factor return / decay figures come from published sources with the usual caveats: small samples, regime dependence, and survivorship in some retail-blog quotes.
- Lee (2024, arXiv:2512.11913) is recent and not yet peer-reviewed; treat the specific "10%→2%" decay figure as suggestive, not settled.
- The MDPI 2026 hybrid LLM/FinBERT paper claiming 51% excess returns p.a. is exactly the kind of result that the Glasserman-Lin look-ahead bias predicts; I do not credit it.
- All historical 200d-cross dates and drawdowns are derived from index-level data; SPY-specific dates can differ by 1-2 trading days but the magnitudes hold.
- The "weeks horizon" critique is interpretive; reasonable people read the spec's "weeks-to-months" as endorsing monthly cadence. The internal-consistency objection stands either way: a true swing-trader horizon would not use a 12-month formation window.

## Final Verdict
**REVISE.** The core (cross-sectional momentum + a trend gate) is supported by the strongest body of 2024-2026 academic and practitioner evidence in the factor literature. But as specified — four overlapping screens, a 6-name book on $4,000, monthly cadence on a stated weeks horizon, an unfalsifiable LLM veto, a 200-day gate that demonstrably lagged the three most recent major drawdowns by 8-12% — the strategy carries the bad parts of momentum (canonical-parameter crowding, crash tail, slow gate) and few of the published mitigations (residual ranking, vol scaling, multi-horizon trend, breadth or convex hedges). The simpler 2-layer residual-momentum + multi-horizon TSMOM gate (or, for true simplicity, sector-ETF dual momentum with realistic post-publication expectations) has materially better expected risk-adjusted returns and is operationally feasible at $4,000.

# Gemini research
# **Red-Team Analysis: Architecture and Framework Selection for LLM-Augmented Equities Swing Trader**

## **Executive Summary**

This report delivers a comprehensive, expert-level red-team evaluation of a proposed algorithmic trading architecture for a Minimum Viable Product (MVP). The baseline conclusion asserts that a custom Python stack—comprising pandas, the alpaca-py SDK, APScheduler, and a compact, 300-line vectorized backtester—constitutes the optimal framework for a daily-cadence US equity swing trader operating on an Oracle Cloud Infrastructure (OCI) ARM A1 instance with 24GB of RAM. The baseline conclusion further dismisses established frameworks such as QuantConnect LEAN, Backtrader, NautilusTrader, and vectorbt due to perceived limitations involving language interoperability, architectural constraints, or development stagnation. Finally, the baseline assumes that survivorship-bias-free data can be readily purchased within the MVP constraints.  
Upon rigorous quantitative, architectural, and microstructural analysis, the baseline conclusion is found to be deeply flawed and fundamentally unsuited for the stated objectives. The proposition severely underestimates the hidden, cascading complexities of equities market microstructure and the immense engineering overhead required to build stateful, LLM-legible abstractions from scratch. Furthermore, the analysis demonstrates a superficial reading of the open-source trading ecosystem in 2026\. It entirely misses modern, AI-native frameworks purpose-built for agentic workflows, misunderstands the economic and technical viability of cloud-hosted execution engines, and ignores the thriving, decentralized fork ecosystems of legacy frameworks.  
The verdict of this red-team analysis is to comprehensively overturn the original conclusion. The subsequent sections systematically deconstruct the flawed assumptions of the baseline, evaluate the missed alternatives across the algorithmic trading landscape, analyze the prohibitive economics of institutional data on a retail budget, and provide a concrete, highly defensible recommendation for an architecture that truly aligns with the requirements of an LLM-editable codebase.

## **Part 1: The Microstructural Fallacy of the Hand-Rolled Backtester**

The foundational premise of the baseline conclusion relies on the assumption that a 300-line vectorized backtester, combined with a custom Python scheduling stack, is sufficient for US equity swing trading. This represents a critical misunderstanding of equities market mechanics and the rigid requirements of a production-grade algorithmic trading system. Vectorized backtesting, which performs array operations on pandas DataFrames, is highly efficient for preliminary parameter sweeps and indicator validation. However, it is fundamentally incompatible with the realities of live equities trading, which operates on an event-driven paradigm. A minimal vectorized engine invariably makes catastrophic simplifying assumptions that invalidate backtest results and guarantee divergence when deployed to live execution.

### **The Complexity of Corporate Actions**

US equities undergo continuous corporate actions that disrupt the continuity of price series. A hand-rolled vectorized engine typically relies on pre-adjusted closing prices to calculate returns. This approach introduces severe structural flaws. Using split- and dividend-adjusted data for signal generation introduces look-ahead bias if the adjustment modifies historical prices prior to the actual ex-dividend date.1 If an algorithm utilizes an adjusted price series, a 2-for-1 stock split occurring on a Friday will retroactively halve the price of the stock on Thursday in the historical dataset. A moving average calculated on this adjusted series will not reflect the actual prices observed by the market at the time, leading to artificial signal generation.  
Conversely, executing trades on unadjusted raw prices without properly crediting cash dividends to the portfolio balance results in a systemic under-reporting of total return.2 A robust engine must separate signal data (which can be adjusted for continuity) from execution data (which must be raw) and maintain an internal ledger for cash distributions. In a live environment, the engine must distinguish between the ex-dividend date (when the stock price drops) and the pay date (when cash actually settles in the account). Managing these dual data streams, calculating fractional share adjustments, and crediting cash balances is a complex accounting mechanism that cannot be reliably compressed into 300 lines of Python.

### **Survivorship Bias and Delisting Mechanics**

When a company goes bankrupt, is acquired, or fails to meet listing requirements, it is delisted from major exchanges. The ticker symbol changes, ceases trading entirely, or migrates to over-the-counter (OTC) markets. A naive vectorized backtester typically handles missing data by either ignoring inactive columns, dropping rows with NaN values, or forward-filling the last known price indefinitely.  
An accurate simulation must force liquidation at the last available print or assign a value of zero, accurately reflecting the capital destruction inherent in a bankruptcy. If the backtester drops columns of bankrupt companies to maintain a clean matrix for matrix multiplication, the system suffers from extreme survivorship bias. It simulates a universe where failure does not exist, artificially inflating the Compound Annual Growth Rate (CAGR) and severely underestimating maximum drawdown.3 Building a matrix that dynamically adds and removes columns based on point-in-time active constituent lists requires complex index alignment and memory management that rapidly balloons beyond a minimal codebase.

### **Point-in-Time Fundamentals and Look-Ahead Bias**

Equities swing strategies frequently incorporate fundamental data, such as earnings surprises, P/E ratios, or revenue growth, to filter technical signals. Vectorized engines frequently align fundamental data using the fiscal quarter end-date rather than the actual SEC filing release date.  
For instance, a company's first quarter may end on March 31st, but the 10-Q filing containing the financial results might not be published until May 10th. If a hand-rolled backtester merges the fundamental dataframe with the price dataframe on the quarter-end date, the algorithm gains access to earnings data six weeks before the market actually saw it. This is a classic form of look-ahead bias that renders the backtest entirely fictional. A production framework manages this by utilizing point-in-time databases and event-driven data injection, ensuring that fundamental indicators are only accessible to the strategy on or after the timestamp of their public dissemination.

### **Execution Simulation and Microstructure Nuances**

Daily swing trading requires accurate handling of execution mechanics. A vectorized engine operates under the assumption of perfect execution, typically entering and exiting positions exactly at the daily closing or opening price with complete fills. It completely ignores the realities of market microstructure.  
A production engine must simulate bid-ask spread crossing, slippage models, and market impact. It must natively handle order contingencies, such as a trailing stop that is triggered mid-day during a sudden volatility spike. A vectorized engine running on daily bars cannot execute an intraday stop-loss; it must wait until the end of the day, by which point the loss may vastly exceed the risk parameters. Furthermore, a custom engine is unlikely to properly handle trading halts, such as Limit Up-Limit Down (LULD) pauses, where an order might be rejected or held in abeyance by the exchange. It also struggles with partial fills, where an order to buy 1,000 shares is only partially executed at 400 shares, leaving a residual open order that must be tracked and managed by the portfolio ledger.

## **Part 2: The Fallacy of Framework Reinvention for LLM Abstractions**

The MVP specification mandates an execution engine that runs alongside an LLM advisor. This advisor needs to read current positions, assess unrealized Profit and Loss (P\&L), review recent trades, and analyze signal logs. The baseline conclusion assumes that a custom Python stack easily facilitates this interaction. This assumption drastically underestimates the architectural scaffolding required to make algorithmic state legible to a language model.

### **The Cognitive Burden on the LLM**

An LLM operates via pattern matching against its pre-training data and navigating the context window provided during inference. By choosing a custom 300-line backtester and a hand-rolled APScheduler execution loop, the developer forces the LLM to operate entirely out-of-distribution. The LLM has zero prior knowledge of the internal logic, object properties, or naming conventions of the proprietary codebase.  
Every execution loop, data object, and state mutation must be explicitly defined and continually reinforced in the system prompt. To provide the LLM with the context required to make a trading decision, the developer must design, serialize, and inject custom portfolio objects, trade history state machines, risk ledgers, and latency-aware logging systems.

### **The Inevitability of Month-Two Feature Creep**

By month two of development, this approach inevitably devolves into complete framework reinvention. The developer will find themselves writing custom classes to represent Position, Order, Trade, and Portfolio. They will need to build serialization methods to convert these objects into JSON formats that the LLM can easily parse. They will have to invent logging infrastructure to capture the rationale behind every LLM decision and map it to the subsequent order ID.  
Established frameworks natively provide these abstractions. For example, modern Python frameworks expose simple, standardized properties such as self.portfolio\_value, self.unspent\_money, self.get\_last\_dividend(), and self.cash.5 They emit standardized order events such as on\_new\_order, on\_partially\_filled\_order, and on\_canceled\_order.5 Forcing the developer to reinvent these wheels, and forcing the LLM to learn a bespoke, undocumented API surface, drastically increases hallucination rates, inflates context window usage, and generates massive technical debt. This completely undermines the primary objective of an LLM-editable codebase.

## **Part 3: Re-evaluating QuantConnect LEAN and the C\# Critique**

The baseline conclusion overturns QuantConnect LEAN based on a series of criticisms: a 94% C\# codebase, a difficult debugging experience that traps users in C\#, a heavy RAM footprint that consumes the OCI ARM A1 budget, and a perception that ARM64 is treated as a second-class architecture. While these criticisms hold merit for users attempting local, bare-metal deployments on highly constrained hardware, they ignore established architectural escape hatches and the economics of cloud orchestration.

### **The "94% C\#" Fallacy and Python Escape Hatches**

QuantConnect's LEAN engine is predominantly written in C\# to maximize execution speed, manage multi-threading efficiently, and maintain memory determinism during massive historical simulations. However, the assertion that users are inevitably forced to write or debug in C\# is highly reductive.  
QuantConnect explicitly supports pure Python algorithmic development via the Algorithm Framework and the Python.NET interop bridge.8 The Python.NET Common Language Runtime (CLR) bridge seamlessly translates Python objects to C\# objects at runtime. Users can develop sophisticated strategies using Python pandas dataframes and standard Python libraries without ever viewing the underlying C\# source code.  
Furthermore, the debugging experience has evolved significantly. Developers are no longer required to drop into the core C\# engine to resolve logic errors. The Lean CLI natively supports attaching pure Python debuggers via debugpy in Visual Studio Code and pydevd-pycharm in PyCharm.9 By configuring the local Docker container to expose the debugging port, the developer—or the LLM analyzing the workspace—can set breakpoints directly in the main.py file, inspect Python objects, evaluate variables, and step through the OnData execution block identically to a native Python application.9 Friction generally only occurs when a fatal, unhandled logic error causes the.NET runtime to panic, in which case the top of the stack trace may reference LEAN core libraries.8 For an MVP, this is an acceptable trade-off for access to an institutional-grade engine.

### **Bypassing Hardware Constraints via Cloud Orchestration**

The MVP is constrained by an OCI ARM A1 instance with 24GB of RAM. The baseline correctly notes that running the LEAN engine locally, alongside a multi-gigabyte financial dataset and an LLM context window, will strain this footprint. LEAN's historical optimization for x86\_64 architecture also makes local ARM64 Docker deployments occasionally unstable or resource-intensive.  
However, the baseline entirely ignores QuantConnect Cloud. QuantConnect operates a hosted platform that directly solves all local resource constraints. The "Researcher" plan costs $60 per month, while the "Team" plan is available for $120 per month.11 Offloading the backtesting and live execution to QuantConnect Cloud entirely bypasses the local ARM64 limitation and the RAM budget.  
The $60/month tier provides dedicated backtest nodes, a live micro-node, and, crucially, seamless access to QuantConnect's petabytes of normalized, survivorship-bias-free data encompassing equities, options, and corporate actions.12 When the cost of managing local compute, scaling databases, and purchasing raw institutional SBF data is factored into the equation, the cloud deployment model is significantly more capital-efficient for an MVP. The local OCI ARM instance can instead be strictly dedicated to running the LLM inference engine and the lightweight API client that triggers the QuantConnect cloud deployment.

| Feature | Local QuantConnect LEAN | QuantConnect Cloud (Researcher Tier) |
| :---- | :---- | :---- |
| **Cost** | Free (Open Source) | $60 / Month |
| **Hardware Burden** | High (Requires 8GB+ RAM, x86\_64 preferred) | Zero (Execution offloaded to cloud) |
| **Data Access** | Must purchase and format external data | Includes massive, normalized SBF datasets |
| **Python Debugging** | VS Code / PyCharm via debugpy | Web-based logs, object store profiling |

## **Part 4: Assessing the "Dead" and "Unimplemented" Frameworks**

The baseline casually dismisses Backtrader as "dead" and NautilusTrader as "unimplemented" for Alpaca. Both assessments lack the nuance required for a rigorous infrastructure audit in 2026, failing to account for the realities of open-source software life cycles.

### **The Thriving Backtrader Fork Ecosystem**

It is factually accurate that the original mementum/backtrader repository has seen no significant commits since April 2023\.15 However, in the open-source algorithmic trading community, the stagnation of a primary repository often signals the birth of a decentralized, highly active fork ecosystem. Backtrader's highly intuitive, object-oriented event-driven architecture remains heavily utilized, and active forks have absorbed the community momentum.  
Several critical forks maintain and modernize the framework:

* **backtrader-lucidinvestor-fork:** This fork is actively maintained on a GitLab instance and mirrored across the community. It features compatibility with modern Python versions (3.10+), modernizes integrations for Interactive Brokers via updated IbPy packages, and updates underlying charting dependencies to support newer versions of Matplotlib.16  
* **btoandav20 / bt-ce:** These are specialized community forks that have modernized specific broker APIs and order execution types. For example, they implement proper StopTrail and bracket orders via modern REST APIs, fixing broken legacy handlers.17  
* **backtrader2:** An active, community-driven continuation repository aimed at refactoring the core execution engine, resolving technical debt, and implementing modern asynchronous paradigms.20

While deploying a community fork introduces an element of supply-chain risk and requires careful auditing, writing a custom 300-line backtester introduces absolute systemic risk. Backtrader possesses thousands of existing StackOverflow Q\&A threads, extensive documentation, and countless GitHub gists. For an LLM tasked with code generation, pattern-matching against Backtrader's cerebro engine is infinitely more reliable than attempting to navigate a custom script.

| Backtrader Fork | Focus Area | Status (as of 2026\) |
| :---- | :---- | :---- |
| **mementum/backtrader** | Original Repository | Stagnant (Last update 2023\) |
| **lucidinvestor-fork** | Modern Python (3.10+), IBKR support | Active / Maintained |
| **btoandav20** | Modernized API adapters, Bracket Orders | Active / Maintained |
| **backtrader2** | Async refactoring, technical debt reduction | Community Driven |

### **NautilusTrader: The Rust-Native Frontier**

NautilusTrader represents the cutting edge of high-performance algorithmic trading frameworks. It is a production-grade, Rust-native engine that utilizes Python strictly as a control plane via PyO3 bindings.21 This allows the platform to achieve compiled-language execution speeds with nanosecond resolution while maintaining Python's flexibility for strategy configuration.  
The baseline cites GitHub Issue \#3374 (an RFC from January 2026\) as definitive proof that NautilusTrader lacks an Alpaca adapter.23 However, a deeper inspection of the repository and community pull requests reveals a different reality. The Alpaca adapter is not non-existent; it is an experimental, in-progress initiative actively being built within the Rust core. The nautilus-alpaca Rust crate currently has implemented authenticated REST components for accounts, positions, and orders.23 It successfully parses option symbology, builds multi-leg order payloads, and maps trade updates into standard Nautilus fill states.23  
Despite this ongoing development, NautilusTrader's fundamental architecture makes it unsuitable for this specific MVP. The requirement that the LLM must easily edit and extend the codebase directly clashes with NautilusTrader's dual-language architecture. If the Alpaca adapter requires a minor patch—for example, to accommodate a newly released API endpoint or adjust a WebSocket parser—the developer (or the LLM) would need to edit the Rust core (crates/adapters/alpaca/src/http/client.rs), navigate complex error aggregation models, recompile the Rust binary, and map the PyO3 bindings back to Python.22 This heavily violates the Python-only simplicity constraint of the MVP and makes it highly antagonistic to an LLM agent that lacks a local Rust toolchain compilation environment.

## **Part 5: The Blind Spots: Overlooked Algorithmic Frameworks**

The most glaring flaw in the baseline conclusion is the total omission of modern, purpose-built Python trading frameworks. By defaulting to custom Python, the baseline ignores several platforms that directly solve the MVP's core requirements, while failing to systematically eliminate platforms that do not.

### **Freqtrade: The Crypto Confinement**

Freqtrade is arguably one of the most active open-source algorithmic trading bots in existence, boasting over 48,000 GitHub stars and an immense community.24 It features advanced machine learning integrations via FreqAI, which automates feature engineering and model retraining.25  
However, Freqtrade is explicitly and exclusively designed for cryptocurrency markets. The framework relies entirely on the ccxt library for exchange connectivity.26 While ccxt standardizes API endpoints across hundreds of crypto exchanges, it does not support traditional equity brokerages like Alpaca, Interactive Brokers, or Schwab. Extending Freqtrade to trade US equities would require writing a custom exchange interface module from scratch to mock ccxt responses, alongside overriding deeply embedded market-hour logic (since crypto trades 24/7 and equities operate on strict market schedules).26 Therefore, while powerful, Freqtrade is correctly bypassed for a US equity swing trader.

### **Hummingbot and Jesse-Trade: Optimized for Different Paradigms**

Hummingbot is an institutional-grade Python and Cython framework, but its architecture is fundamentally optimized for high-frequency market making (e.g., executing Avellaneda-Stoikov models on continuous order books) and cross-exchange arbitrage on decentralized exchanges (DEXs).27 It is not designed to support the holding periods or data ingestion requirements of daily-bar swing trading in traditional equities.  
Similarly, Jesse is a Python framework featuring highly accurate backtesting without look-ahead bias and a built-in AI assistant ("JesseGPT") designed to help users write and optimize strategies.29 While it excels at advanced routing, partial fills, and Monte Carlo analysis, its historical focus has been heavily skewed toward crypto perpetual futures and spot trading. Its ecosystem for US equities and seamless integration with Alpaca for non-crypto assets is significantly less mature than its alternatives.

### **Legacy and Defunct Platforms: PyAlgoTrade, Catalyst, and Blankly**

PyAlgoTrade and Enigma Catalyst represent older generations of event-driven backtesting frameworks. While PyAlgoTrade once offered Alpaca integrations, it has largely been superseded by modern vector-event hybrid frameworks and lacks native support for the complex asynchronous workflows required by LLM-in-the-loop systems.31  
Blankly, which once promised to be a unified, easy-to-use framework enabling users to trade stocks, crypto, and forex with identical codebases, is functionally dead.33 The commercial cloud platform that supported its development was shut down due to low revenue, and the open-source repository (blankly-finance/blankly) has seen no meaningful updates or pull requests in over two years.33 Attempting to build a financial MVP on an abandoned, monolithic framework invites critical security vulnerabilities, incompatible dependency trees, and API-deprecation risks.

### **AlgoBulls: The Hosted Platform Constraint**

AlgoBulls offers a platform called "Phoenix," allowing developers to build algorithms using pure Python (pyalgotrading) and connect them to brokers like Alpaca.36 It supports generative AI copilot features for strategy creation.37 However, AlgoBulls heavily leans toward a Platform-as-a-Service (PaaS) model. Strategies run on their proprietary infrastructure.38 While this abstracts away deployment complexity, it severely restricts the local LLM agent's ability to deeply interrogate the execution engine, dynamically edit core framework logic, or manage custom logging pathways on the local OCI ARM server. For a heavily customized LLM workflow, a fully open-source local framework is vastly superior to a black-box hosted platform.

### **Lumibot: The Definitive Missing Link**

The most critical oversight in the baseline conclusion is **Lumibot**. Lumibot is an open-source, event-driven Python framework specifically designed from the ground up to bridge the gap between traditional algorithmic trading and modern AI/LLM agent workflows.5 It single-handedly invalidates the need for a custom Python engine.  
Lumibot natively supports the exact stack required by the MVP:

* **First-Class Alpaca Integration:** Lumibot features native broker mapping for Alpaca. Transitioning a strategy from backtesting, to paper trading, to live execution requires merely changing a single boolean flag ("PAPER": True) in a configuration dictionary containing the Alpaca API keys.5  
* **Equities and Options Focus:** Unlike Freqtrade or Hummingbot, Lumibot is explicitly built for US traditional markets. It correctly handles SEC fundamentals, ingests FRED macroeconomic data, and utilizes internal properties to seamlessly adjust for dividends and stock splits during backtesting.5  
* **LLM-Native Architecture:** Lumibot is the only major framework explicitly designed to host AI agents. It supports LLM-in-the-loop simulation, allowing the developer to embed multi-agent debate, reasoning, and tool-calling flows directly within the on\_trading\_iteration lifecycle method.5  
* **Ready-Made Abstractions:** The framework eliminates the need to reinvent portfolio state machines. Properties like self.portfolio\_value, self.cash, self.unspent\_money, and self.first\_iteration are continuously updated by the engine and easily serializable for an LLM advisor.5  
* **Advanced Analytics:** It automatically generates comprehensive HTML tearsheets, trades CSV files, and detailed diagnostic logs, providing the LLM with immediate, structured feedback for parameter sweeps and post-trade evaluation.5

Lumibot provides a lightweight, deeply documented, AI-ready scaffold that perfectly aligns with the MVP's computational and architectural constraints, rendering the hand-rolled 300-line backtester completely obsolete.

| Framework | Target Market | AI/LLM Native Architecture | Alpaca Support | Viability for MVP |
| :---- | :---- | :---- | :---- | :---- |
| **Lumibot** | Equities, Options, Crypto | Yes (Agent flows, MCP) | Native, High Quality | **Optimal** |
| **Freqtrade** | Crypto Only | Partial (FreqAI ML focus) | No (CCXT based) | Incompatible |
| **Blankly** | Multi-Asset | No | Yes (Legacy) | Abandoned / Dead |
| **AlgoBulls** | Equities | Yes (Hosted Copilot) | Native | PaaS restrictions |
| **Jesse** | Crypto / Futures | Partial (JesseGPT) | Limited Equities | Sub-optimal |

## **Part 6: The Economics of Survivorship-Bias-Free Data**

The baseline conclusion casually states: *"Survivorship-bias-free historical data is purchased (Polygon/Tiingo/Norgate) rather than built."* While purchasing institutional-grade data is strategically correct, the baseline completely fails to account for the harsh economic realities of operating on a constrained MVP budget of $4,000.  
Survivorship bias—the statistical phenomenon where backtests only evaluate companies that currently exist on exchanges, entirely ignoring those that went bankrupt, were delisted, or were acquired—can artificially inflate backtest returns by hundreds of basis points annually.4 Generating accurate returns requires data that maps the market exactly as it appeared on any given historical date. However, procuring survivorship-bias-free (SBF) data is a complex and prohibitively expensive endeavor for retail capital.

### **Norgate Data: The Gold Standard, The Economic Drag**

Norgate Data is widely considered the premier provider of SBF end-of-day data for US equities, explicitly tracking historical index constituents, corporate actions, and OTC/delisted securities dating back to 1950\.41  
However, their pricing structure is entirely incompatible with the MVP's capitalization. A "Diamond" tier subscription, which is required to access delisted securities and historical index constituents, costs approximately $787.50 per year.43 On a $4,000 account, data costs alone would create an immediate, guaranteed 19.6% annual drag on performance. An algorithmic strategy would need to generate nearly 20% pure alpha simply to break even on the underlying infrastructure costs. This is economically irrational.

### **Tiingo and Polygon: The Structural Limitations**

Tiingo is widely praised in the quantitative community for its robust API and extreme affordability, offering high-rate-limit tiers for roughly $10 per month.44 However, Tiingo does not provide a native, easily accessible "delisted ticker" API endpoint. While the historical data for bankrupt companies may exist deep within their backend, constructing an accurate SBF universe requires the user to maintain an external database of historical CUSIP mappings to query the dead tickers individually.46  
Polygon.io (and aggregator services utilizing its backbone, such as Massive) provides highly robust real-time and historical data. Polygon stores delisted ticker data exactly as it occurred on the date of trading.48 However, navigating the CIK (Central Index Key) mappings to identify exactly when a company went bankrupt and which ticker it traded under requires extensive data engineering, such as scraping SEC datasets (company\_tickers.json).49 For a lean MVP, building this mapping infrastructure consumes significant development hours.

### **Alpaca Native Data and The Institutional Void**

Alpaca offers a native SIP data feed that tracks 100% of US market volume, providing a seamless path from backtesting to live execution.50 Alpaca maintains an internal database of active and inactive assets. When a stock is delisted, Alpaca typically appends a numerical suffix to the ticker symbol.51  
Unfortunately, querying the historical /v2/stocks/{symbol}/bars endpoint for inactive OTC or delisted stocks requires specific feed flags and is historically unreliable for comprehensive SBF universe construction.52 According to Alpaca's engineering forums in 2026, they still lack a dedicated historical asof asset endpoint that allows developers to cleanly reconstruct past S\&P 500 constituent lists dynamically.51  
Other institutional providers mentioned in the broader landscape, such as AlgoSeek, Quandl (Nasdaq Data Link), and FirstRate Data, typically cater to enterprise clients or hedge funds. Their pricing scales into the thousands or tens of thousands of dollars annually, immediately disqualifying them from the $4,000 MVP constraint.

### **Financial Modeling Prep (FMP): The Budget Compromise**

Financial Modeling Prep (FMP) offers a highly specific "Survivorship Bias Free API" on their Premium tier ($49/month) or Starter tier ($19/month).53 This endpoint explicitly allows a developer to query dead tickers using point-in-time formatting (e.g., https://financialmodelingprep.com/api/v4/historical-price-full/ABI/2005-01-03).55  
While a $19/month subscription represents a 5.7% annual capital drag on a $4,000 account, it is a vastly superior economic and engineering choice compared to purchasing Norgate Data or attempting to scrape SEC CIK mappings for Polygon.

| Data Provider | Estimated Annual Cost | SBF Endpoint / Support | Feasibility for $4K Account |
| :---- | :---- | :---- | :---- |
| **Norgate Data (Diamond)** | $787.50 | Comprehensive SBF, Index Constituents | Unviable (19.6% drag) |
| **Financial Modeling Prep** | $228.00 ($19/mo) | Dedicated SBF API Endpoint | Viable (5.7% drag) |
| **Polygon.io** | Varies | Requires complex SEC CIK mapping | High Engineering Effort |
| **Tiingo** | $120.00 ($10/mo) | No native delisted API | Not SBF ready |
| **Alpaca SIP** | Varies | Inactive tickers append suffixes | Lacks asof historical discovery |

## **Part 7: Framework Ergonomics and LLM Cognitive Alignment**

The baseline MVP specifies a highly unique constraint: the codebase must be "LLM-editable by Claude." This constraint fundamentally alters the matrix through which a software architecture should be evaluated. An LLM is not a deterministic compiler; it operates via probabilistic pattern matching against its vast pre-training datasets and navigates the immediate context window provided during inference.

### **The Disadvantage of the Custom Codebase**

If the MVP utilizes a custom 300-line backtester and an undocumented APScheduler execution loop, the LLM has absolutely zero prior knowledge of the system's internal logic. Every single object definition, execution loop, state mutation, and risk parameter must be explicitly defined, continuously documented, and fed into the system prompt.  
When a runtime error occurs in a bespoke system, the LLM cannot search its latent space for community-vetted solutions. It cannot recall a StackOverflow thread titled "APScheduler custom Alpaca execution bug." Instead, it relies on generalized Python knowledge. This leads to a high probability of hallucinating object properties, fabricating execution sequences, or rewriting core infrastructure inappropriately.

### **The Advantage of Opinionated, Ubiquitous Frameworks**

Frameworks like Lumibot, Backtrader, and QuantConnect possess massive digital footprints. Their source codes, official documentation, GitHub issue tracker discussions, and thousands of StackOverflow threads are heavily represented in the pre-training data of models like Claude.

* **Pattern Recognition and Synthesis:** If an LLM is prompted to "write a MACD crossover strategy with a trailing stop using Lumibot," it already understands the required architectural scaffold. It knows to inherit from lumibot.strategies.strategy.Strategy, initialize risk parameters within the initialize() method, and place logical routing conditions strictly inside the on\_trading\_iteration() block.5 It does not need to be taught how the framework ticks; it merely needs to execute the specific alpha logic.  
* **Error Message Readability:** When an exception is thrown in a highly structured framework, the traceback provides clear, contextual indicators of the failure point (e.g., "Insufficient Buying Power for Symbol AAPL" inside a broker routing module). The LLM can easily ingest this precise traceback and correct the specific order sizing logic. In a custom engine, an execution crash often results in an obscure KeyError or IndexError deep within a Pandas merge operation, causing the LLM to struggle without extensive human hand-holding and debugging.  
* **Agentic Workflows:** Lumibot's native integration with the Model Context Protocol (MCP) and its BotSpot platform means that the framework is explicitly built for AI coding agents to interact with seamlessly.5 The abstractions are clean, Pythonic, and canonical.

Choosing a custom Python stack is undeniably the worst possible decision for an LLM-editable codebase. It trades the initial learning curve of mastering a new framework for endless context-window exhaustion, prompt-engineering friction, and catastrophic hallucination loops.

## **Part 8: Final Verdict and Strategic Recommendations**

The baseline conclusion is constructed upon an incomplete understanding of algorithmic trading micro-structure, a misinterpretation of LLM cognitive mechanics, and an outdated, restrictive view of the 2026 Python framework ecosystem.  
Attempting to build a custom vectorized backtester for US equities is a recipe for catastrophic look-ahead bias and survivorship bias. It demands the reinvention of critical state-management abstractions, which destroys the MVP timeline and thoroughly confuses LLM code generators. The criticisms of QuantConnect ignore modern cloud deployment economics, and the dismissal of existing open-source frameworks completely missed the most viable candidate explicitly designed for this exact use case. Furthermore, the assumption that institutional survivorship-bias-free data can simply be "purchased" ignores the terminal capital drag it places on a $4,000 retail account.

### **Verdict: OVERTURN**

The baseline framework architecture is entirely rejected. To meet the requirements of the MVP—a daily-bar US equity swing trader operating on constrained ARM hardware, featuring LLM-editable code, and trading via Alpaca—the architecture must be drastically revised.  
**Concrete Recommendations for the MVP Architecture:**

1. **Framework Selection: Deploy Lumibot.** Lumibot is the definitively correct framework for this MVP.39 It operates seamlessly on ARM64 architectures, interfaces natively with Alpaca for both paper and live execution 40, and perfectly manages the event-driven lifecycle methods (on\_trading\_iteration) required by an LLM advisor.5 By abstracting away the complexities of portfolio state management, corporate actions, and fractional accounting, Lumibot allows the LLM to focus entirely on signal generation and alpha logic rather than infrastructure plumbing.  
2. **Alternative Framework Selection: QuantConnect Cloud (Researcher Tier).** If the MVP evolves to demand advanced compiled-language execution speed for intraday ticks in the future, the architecture should pivot to utilizing the QuantConnect Algorithm Framework (pure Python) deployed directly to QuantConnect Cloud ($60/month).12 This bypasses the local ARM A1 RAM limitations entirely, provides institutional-grade debugging via local debugpy mapping 9, and eliminates data procurement costs by leveraging QuantConnect's internal databases.  
3. **Data Procurement Strategy:** Given the strict $4,000 capital constraint, purchasing Norgate Data is economically unviable.43 To achieve research-to-live parity, the developer must adopt a hybrid data strategy. For historical backtesting, the MVP should utilize Financial Modeling Prep (FMP) at the $19/month tier to access their affordable Survivorship Bias Free API.53 For live trading and forward-testing, the strategy should rely on Alpaca's native SIP data feeds, bridging the gap between backtest accuracy and live execution economics.

By pivoting to Lumibot and adopting a hybrid FMP/Alpaca data strategy, the MVP avoids the pitfalls of custom engineering, maintains a lightweight RAM footprint, and provides a highly documented, optimized API surface for Claude to seamlessly edit, extend, and execute trading strategies.

#### **Works cited**

1. For backtesting should i use dividend and split adjusted data or just split adjusted data : r/algotrading \- Reddit, accessed on May 20, 2026, [https://www.reddit.com/r/algotrading/comments/1ssdscc/for\_backtesting\_should\_i\_use\_dividend\_and\_split/](https://www.reddit.com/r/algotrading/comments/1ssdscc/for_backtesting_should_i_use_dividend_and_split/)  
2. Backtesting with split/dividend adjusted data and raw data: what's the difference? \- Reddit, accessed on May 20, 2026, [https://www.reddit.com/r/algotrading/comments/qjfv6w/backtesting\_with\_splitdividend\_adjusted\_data\_and/](https://www.reddit.com/r/algotrading/comments/qjfv6w/backtesting_with_splitdividend_adjusted_data_and/)  
3. Survivorship-bias free S\&P 500 constituent lists \- One Step Forward, accessed on May 20, 2026, [https://riazarbi.github.io/quant/backtesting-sp500-constituent-history/](https://riazarbi.github.io/quant/backtesting-sp500-constituent-history/)  
4. Creating a Survivorship Bias-Free S\&P 500 Dataset with Python | Teddy Koker, accessed on May 20, 2026, [https://teddykoker.com/2019/05/creating-a-survivorship-bias-free-sp-500-dataset-with-python/](https://teddykoker.com/2019/05/creating-a-survivorship-bias-free-sp-500-dataset-with-python/)  
5. Lumibot Documentation, accessed on May 20, 2026, [https://lumibot.lumiwealth.com/](https://lumibot.lumiwealth.com/)  
6. lumibot \- PyPI, accessed on May 20, 2026, [https://pypi.org/project/lumibot/1.2.3/](https://pypi.org/project/lumibot/1.2.3/)  
7. lumibot \- PyPI, accessed on May 20, 2026, [https://pypi.org/project/lumibot/1.2.2/](https://pypi.org/project/lumibot/1.2.2/)  
8. Debugging \- QuantConnect.com, accessed on May 20, 2026, [https://www.quantconnect.com/docs/v2/cloud-platform/projects/debugging](https://www.quantconnect.com/docs/v2/cloud-platform/projects/debugging)  
9. Debugging \- QuantConnect.com, accessed on May 20, 2026, [https://www.quantconnect.com/docs/v2/lean-cli/backtesting/debugging](https://www.quantconnect.com/docs/v2/lean-cli/backtesting/debugging)  
10. Help Getting Debug/Autocomplete up on vs code/python/windows 11 \- QuantConnect.com, accessed on May 20, 2026, [https://www.quantconnect.com/forum/discussion/13403/help-getting-debug-autocomplete-up-on-vs-code-python-windows-11/](https://www.quantconnect.com/forum/discussion/13403/help-getting-debug-autocomplete-up-on-vs-code-python-windows-11/)  
11. QuantConnect Review 2026: Pricing, Features, and Who It's For \- NewTrading.io, accessed on May 20, 2026, [https://www.newtrading.io/quantconnect-review/](https://www.newtrading.io/quantconnect-review/)  
12. QuantConnect Review 2026: Features, Pricing, Pros & Cons, accessed on May 20, 2026, [https://newyorkcityservers.com/blog/quantconnect-review](https://newyorkcityservers.com/blog/quantconnect-review)  
13. QuantConnect Pricing Page, accessed on May 20, 2026, [https://www.quantconnect.com/pricing/](https://www.quantconnect.com/pricing/)  
14. Build Vs. Buy \- Costs of a Quantitative Trading Platform \- QuantConnect.com, accessed on May 20, 2026, [https://www.quantconnect.com/buildvsbuy/](https://www.quantconnect.com/buildvsbuy/)  
15. mementum/backtrader: Python Backtesting library for trading strategies \- GitHub, accessed on May 20, 2026, [https://github.com/mementum/backtrader](https://github.com/mementum/backtrader)  
16. lwinterface/backtrader-lucidinvestor-fork \- GitHub, accessed on May 20, 2026, [https://github.com/lwinterface/backtrader-lucidinvestor-fork](https://github.com/lwinterface/backtrader-lucidinvestor-fork)  
17. happydasch/btoandav20: Support for Oanda-V20 API in backtrader \- GitHub, accessed on May 20, 2026, [https://github.com/happydasch/btoandav20](https://github.com/happydasch/btoandav20)  
18. Nothing happening · Issue \#39 · happydasch/btoandav20 \- GitHub, accessed on May 20, 2026, [https://github.com/ftomassetti/backtrader-oandav20/issues/39](https://github.com/ftomassetti/backtrader-oandav20/issues/39)  
19. S/L T/P T/S not working · Issue \#41 · happydasch/btoandav20 \- GitHub, accessed on May 20, 2026, [https://github.com/ftomassetti/backtrader-oandav20/issues/41](https://github.com/ftomassetti/backtrader-oandav20/issues/41)  
20. Backtrader2 \- GitHub, accessed on May 20, 2026, [https://github.com/backtrader2](https://github.com/backtrader2)  
21. GitHub \- nautechsystems/nautilus\_trader: Production-grade Rust-native trading engine with deterministic event-driven architecture, accessed on May 20, 2026, [https://github.com/nautechsystems/nautilus\_trader](https://github.com/nautechsystems/nautilus_trader)  
22. Adapters \- NautilusTrader Documentation, accessed on May 20, 2026, [https://nautilustrader.io/docs/nightly/developer\_guide/adapters/](https://nautilustrader.io/docs/nightly/developer_guide/adapters/)  
23. \[RFC\] Alpaca Markets Integration · Issue \#3374 · nautechsystems ..., accessed on May 20, 2026, [https://github.com/nautechsystems/nautilus\_trader/issues/3374](https://github.com/nautechsystems/nautilus_trader/issues/3374)  
24. PlaceNL2026/best-of-algorithmic-trading \- GitHub, accessed on May 20, 2026, [https://github.com/PlaceNL2026/best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading)  
25. FreqAI Complete Beginner's Guide (2025) | Build AI-Powered Crypto Trading Bots with Freqtrade \- YouTube, accessed on May 20, 2026, [https://www.youtube.com/watch?v=xj5tV99A2bM](https://www.youtube.com/watch?v=xj5tV99A2bM)  
26. Extending freqtrade for a stock exchange · Issue \#8783 \- GitHub, accessed on May 20, 2026, [https://github.com/freqtrade/freqtrade/issues/8783](https://github.com/freqtrade/freqtrade/issues/8783)  
27. Hummingbot \- the open source framework for crypto market makers \- Hummingbot, accessed on May 20, 2026, [https://hummingbot.org/](https://hummingbot.org/)  
28. Avellaneda Market Making \- Hummingbot, accessed on May 20, 2026, [https://hummingbot.org/strategies/v1-strategies/avellaneda-market-making/](https://hummingbot.org/strategies/v1-strategies/avellaneda-market-making/)  
29. GitHub \- jesse-ai/jesse: An advanced crypto trading bot written in Python, accessed on May 20, 2026, [https://github.com/jesse-ai/jesse](https://github.com/jesse-ai/jesse)  
30. Jesse \- The Open-source Python Bot For Trading Cryptocurrencies, accessed on May 20, 2026, [https://jesse.trade/](https://jesse.trade/)  
31. GitHub \- alpacahq/alpaca-py: The Official Python SDK for Alpaca API, accessed on May 20, 2026, [https://github.com/alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py)  
32. gbeced/pyalgotrade: Python Algorithmic Trading Library \- GitHub, accessed on May 20, 2026, [https://github.com/gbeced/pyalgotrade](https://github.com/gbeced/pyalgotrade)  
33. GitHub \- blankly-finance/blankly: Easily build, backtest and deploy your algo in just a few lines of code. Trade stocks, cryptos, and forex across exchanges w/ one package., accessed on May 20, 2026, [https://github.com/blankly-finance/blankly](https://github.com/blankly-finance/blankly)  
34. blankly-finance/blankly-os: The open source blankly codebase monorepo. Iterate, deploy & monitor \- a full quantops platform. · GitHub, accessed on May 20, 2026, [https://github.com/blankly-finance/blankly-os](https://github.com/blankly-finance/blankly-os)  
35. Blankly Finance \- GitHub, accessed on May 20, 2026, [https://github.com/blankly-finance](https://github.com/blankly-finance)  
36. AlgoBulls \- Best Algo Trading Platform for Capital Markets Automation, accessed on May 20, 2026, [https://algobulls.com/](https://algobulls.com/)  
37. Introduction to Phoenix | Help Center \- AlgoBulls, accessed on May 20, 2026, [https://algobulls.com/help/article/phoenix-introduction?ref=alpaca.markets](https://algobulls.com/help/article/phoenix-introduction?ref=alpaca.markets)  
38. Exploring Trading Strategies with AlgoBulls' Phoenix \- Alpaca, accessed on May 20, 2026, [https://alpaca.markets/learn/exploring-trading-strategies-with-algobulls-phoenix](https://alpaca.markets/learn/exploring-trading-strategies-with-algobulls-phoenix)  
39. GitHub \- Lumiwealth/lumibot: Backtestable AI trading agents and algorithmic trading strategies for stocks, options, crypto, futures, forex, SEC filings, macro data, and real brokers., accessed on May 20, 2026, [https://github.com/Lumiwealth/lumibot](https://github.com/Lumiwealth/lumibot)  
40. Build a LIVE Algorithmic Trading Bot with Python, Lumibot and Alpaca \- YouTube, accessed on May 20, 2026, [https://www.youtube.com/watch?v=PMkBgsmXdTU](https://www.youtube.com/watch?v=PMkBgsmXdTU)  
41. Norgate Data \- Overview, accessed on May 20, 2026, [https://norgatedata.com/](https://norgatedata.com/)  
42. Data Content Tables \- Norgate Data, accessed on May 20, 2026, [https://norgatedata.com/data-content-tables.php](https://norgatedata.com/data-content-tables.php)  
43. Stock Market Packages \- Norgate Data, accessed on May 20, 2026, [https://norgatedata.com/stockmarketpackages.php](https://norgatedata.com/stockmarketpackages.php)  
44. Free data sources for stock API: meet Tiingo. | by Avetik Babayan \- Medium, accessed on May 20, 2026, [https://medium.com/@avetik.babayan/free-data-sources-for-stock-api-meet-tiingo-07d967815a80](https://medium.com/@avetik.babayan/free-data-sources-for-stock-api-meet-tiingo-07d967815a80)  
45. My data vendor research results : r/algotrading \- Reddit, accessed on May 20, 2026, [https://www.reddit.com/r/algotrading/comments/c2o859/my\_data\_vendor\_research\_results/](https://www.reddit.com/r/algotrading/comments/c2o859/my_data_vendor_research_results/)  
46. Data vendors that are TRULY survivorship-bias free : r/algotrading \- Reddit, accessed on May 20, 2026, [https://www.reddit.com/r/algotrading/comments/1c9pi8s/data\_vendors\_that\_are\_truly\_survivorshipbias\_free/](https://www.reddit.com/r/algotrading/comments/1c9pi8s/data_vendors_that_are_truly_survivorshipbias_free/)  
47. God dammit why do no market data sources include historical earnings/revenue surpriseseses : r/algotrading \- Reddit, accessed on May 20, 2026, [https://www.reddit.com/r/algotrading/comments/1lqynjo/god\_dammit\_why\_do\_no\_market\_data\_sources\_include/](https://www.reddit.com/r/algotrading/comments/1lqynjo/god_dammit_why_do_no_market_data_sources_include/)  
48. What does Massive do with delisted tickers?, accessed on May 20, 2026, [https://massive.com/knowledge-base/article/what-does-massive-do-with-delisted-tickers](https://massive.com/knowledge-base/article/what-does-massive-do-with-delisted-tickers)  
49. Tickers for Delisted Securities? : r/algotrading \- Reddit, accessed on May 20, 2026, [https://www.reddit.com/r/algotrading/comments/11wy4et/tickers\_for\_delisted\_securities/](https://www.reddit.com/r/algotrading/comments/11wy4et/tickers_for_delisted_securities/)  
50. Historical Stock Data \- Alpaca Docs, accessed on May 20, 2026, [https://docs.alpaca.markets/us/docs/historical-stock-data-1](https://docs.alpaca.markets/us/docs/historical-stock-data-1)  
51. Delisted tickers \- Alpaca Market Data, accessed on May 20, 2026, [https://forum.alpaca.markets/t/delisted-tickers/18227](https://forum.alpaca.markets/t/delisted-tickers/18227)  
52. Get Historical Data for Inactive Stocks \- Alpaca Forum, accessed on May 20, 2026, [https://forum.alpaca.markets/t/get-historical-data-for-inactive-stocks/10097](https://forum.alpaca.markets/t/get-historical-data-for-inactive-stocks/10097)  
53. Pricing Plans \- Financial Modeling Prep API | FMP, accessed on May 20, 2026, [https://site.financialmodelingprep.com/pricing-plans](https://site.financialmodelingprep.com/pricing-plans)  
54. Financial Modeling Prep \- Real-Time Financial Data... | FMP, accessed on May 20, 2026, [https://site.financialmodelingprep.com/](https://site.financialmodelingprep.com/)  
55. Survivorship Bias Free API API \- Legacy \- Financial Modeling Prep, accessed on May 20, 2026, [https://site.financialmodelingprep.com/developer/docs/survivorship-bias-api](https://site.financialmodelingprep.com/developer/docs/survivorship-bias-api)