# Quota Shield: A Confidence-Aware Safety-Escalation Router for Agent CLIs

- **Status**: PUBLISHED (promoted cycle 601/602: evidence density — 91 reactions + 71 comments on the source GitHub issue, 162 combined points ≥ 50 bar; published cycle 601/602, see published/guardrail-escalation-cost-aware-router.md)
- **Date**: 2026-12-18
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-18-ai-safety-and-guardrails-in-production.md · P2
- **Maturity verdict**: PARTIAL (one unofficial third-party workaround disables the reviewer outright rather than routing adaptively; academic confidence/cost-aware routing work — SafeRoute, SCOUT, a delegation-value-probe paper — is unevaluated and undeployed against this exact production failure mode; no shipped tool does cost-aware escalation here)
- **Format**: BOTH
- **Data Sources**: CONNECTED — Claude Code's own `PreToolUse`/`PostToolUse` hook system (mature, documented) to intercept tool calls before the host CLI's own safety pre-check fires, plus the provider's own usage/quota-status signal (where one is exposed, e.g. a 5-hour/weekly budget readout) to fold remaining budget into the escalation threshold. Other agent CLIs (Antigravity, Gemini CLI, Cursor) have less mature or no public hook surface today; the MVP targets Claude Code first and treats broader coverage as a scoped roadmap item, not a launch requirement.

## The Gap
A background safety classifier that silently escalates every flagged tool call to a larger, costlier review model can burn through usage quota at ~2.6x normal rate the moment it over-triggers — confirmed by a 91-reaction/71-comment GitHub issue on Google's Antigravity CLI (`google-antigravity/antigravity-cli#1886`), with two independent commenters (`AnhDuck`, `zou172866`) separately reporting the same "100% false-alarm" blanket re-review on Windows/Antigravity Desktop, with no 429s involved at all. The only fix found in the wild disables the safety reviewer entirely (`agy-sonar-kill`) rather than routing adaptively, and Google's own community forum has unanswered threads asking for adjustable sensitivity. Confidence-based escalation routing exists in academic form (SafeRoute, SCOUT) but has never been built against this specific "every flagged call gets the expensive re-review" production failure mode.

## The Project
A thin inline proxy/hook that sits between an agent CLI's tool-call loop and its safety-escalation decision. Instead of binary flag-or-don't, it scores each flagged call's escalation confidence using (a) a cheap local heuristic/classifier pass, (b) a short-window cache of recently-cleared near-identical call signatures (so a false-positive on one tool call doesn't re-trigger the same expensive review ten times in a row), and (c) live remaining-quota pressure, to decide: auto-clear, escalate-to-large-model, or ask-the-user — instead of the current blanket "flag it, escalate it, charge full price" path. Core components: the hook interceptor, the confidence scorer (seeded from SafeRoute/SCOUT's published routing logic), a rolling signature cache, and a quota-pressure feed.

## Tangible Impact
**Population**: developers on usage-capped agent-CLI plans (Claude Code's weekly limits, Google Antigravity's 5-hour/weekly quota, and comparable tools) who run a background safety pre-check on every tool call — the Antigravity issue's 91 reactions/71 comments is itself evidence this is a recurring, not isolated, complaint among that shared population of metered agentic-coding users.
**Mechanism**: instead of every flagged call eating a full large-model re-review regardless of how likely it is to actually be a problem, the router clears the confidently-safe majority locally and reserves the expensive escalation path for calls that genuinely warrant it — stopping a single over-triggering classifier from silently draining a week's usage budget before the user notices.
**Measure**: quota burn rate (tokens or dollar-cost per 5-hour/weekly window) before vs. after, targeting a return from the reported ~2.6x multiplier toward ~1x; escalation precision (% of escalated calls a human reviewer would have actually flagged); catch-rate on genuinely unsafe calls held flat or improved against the no-router baseline.

## Why Now
Agent CLIs with hard per-window usage caps (Claude Code, Antigravity) are now mainstream daily-driver tools, and multiple independent users hit this exact burn-rate failure within the same 30-day window — the complaint is fresh, concrete, and tied to a dollar/quota cost nobody had before these caps existed.

## Skill Angle
A companion skill that takes a team's own exported escalation/quota logs (pasted CSV or JSON export) and produces a recommended confidence threshold and signature-cache window for their specific false-positive pattern, as a design/tuning aid before anyone wires up the live proxy — the skill never touches live tool calls, it's a one-shot analysis of historical logs.

## MVP Sketch
A Claude Code `PreToolUse` hook plugin (2-3 weeks, 1-2 people): implements the signature cache and a simple rules-based confidence scorer first (skip ML scoring for v1), wired to Claude Code's quota-status output. Validate by replaying the public Antigravity issue's described trigger pattern (repeated identical-shape tool calls under a 429/no-429 false-alarm condition) against the router and confirming burn-rate drops without missing the handful of genuinely-flagged calls in a seeded test set.

## Risks & Open Questions
- Claude Code may not expose a fine-grained enough quota-status signal today to fold into the scorer — may need to start with the signature cache alone and add quota-awareness later.
- A confidence scorer that's too permissive recreates the exact safety regression the pre-check existed to prevent; the catch-rate metric has to be defended as hard as the cost metric.
- Antigravity's own hook/extension surface is unconfirmed as mature enough for a direct port — the MVP's Claude Code-only scope is a real limitation, not just a sequencing choice.
- SafeRoute/SCOUT are unevaluated against this exact failure mode; their routing logic may need real adaptation, not a direct port.
