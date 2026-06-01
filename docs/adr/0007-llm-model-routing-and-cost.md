# ADR-0007: LLM model routing & cost controls

- **Status:** Accepted
- **Date:** 2026-05-27
- **Deciders:** Owner & Claude
- **Validation:** Dual-AI adversarial (Claude → REVISE, Gemini → OVERTURN). Both confirmed the original cost estimate was ~10× too low; one disputed fact (Max≠API) resolved in favor of using the API.

## Context

The first estimate put LLM cost at "$2-5/mo." Adversarial review showed that
undercounts adaptive/extended-thinking output tokens and agentic tool-use overhead
by roughly an order of magnitude, and over-credited prompt caching (90% assumed;
40-60% realistic). Base pricing (Sonnet 4.6 $3/$15, Opus 4.7 $5/$25, Haiku 4.5
$1/$5; Opus 4.7 ~35% tokenizer inflation) was confirmed correct.

## Decision

- **Authentication:** the daemon uses an **Anthropic Console API key**. Claude Max is
  a chat subscription, **not** API access (Anthropic blocked Max-OAuth API use on
  2026-04-04). The Max-via-Claude-Code-CLI arbitrage is ToS-gray and actively clamped —
  **do not build the capital-handling daemon on it.** Max stays useful for the owner's
  *manual* advisor chats.
- **Model routing:** **Sonnet 4.6** default orchestrator/validator, with **`effort:
  medium` set explicitly** (don't let it default to high — thinking is billed as
  output). **Haiku 4.5** for high-volume/simple validation once daily evals exceed ~100
  names. **Opus 4.7** only for the weekly deep briefing + signals flagged "uncertain";
  **hard-cap ≤10% of calls**, alert if it exceeds ~25-30% of spend.
- **Caching:** static prefix (system prompt + tools + schemas) ≥2,048 tokens with
  `cache_control` on the last static block; put volatile vars (timestamps, prices) in
  the *user* message, never the system prefix; log `cache_read_input_tokens` to verify.
- **Budget:** ~**$30-50/mo** MVP envelope (not $2-5). Plan for Tier 2 ($40 deposit)
  before live — Tier 1 Sonnet OTPM (8K) throttles bursts once thinking is on.

## Consequences

**Positive:** realistic budget the dashboard is built against; tiered routing keeps cost sane as the universe grows; caching engineered to actually hit.
**Negative / costs:** more routing logic than "one model"; must monitor spend.
**Scaling note (bounds ADR-0008):** ~$100/mo is crossed at ~100-130 names evaluated daily on Sonnet; 500 names ≈ $450-700/mo (Sonnet) — never bulk-eval on Opus ($1.5-4K/mo).
**Tripwires:** alert if daily cost > 2× 7-day avg; a single conversation > 50K input tokens (agent-loop bug); cache-hit rate < 50%; 429 rate > 1%.

## Alternatives considered

- **Opus-everywhere:** rejected — cost-prohibitive at any scale and unnecessary (Sonnet 4.6 ≈ Opus on Finance Agent v1.1).
- **Max-subscription via CLI wrapper (Gemini's OVERTURN):** fixed $100/mo, but ToS-gray for automated use and being blocked. Rejected for the daemon; noted as a fallback lever only.
- **No caching / single model:** simpler but leaves cost and rate-limit headroom on the table.

## References

- `/space/trading/TAS-Draft-260520/LLM_trade_cost.md`; plan file §A5.
