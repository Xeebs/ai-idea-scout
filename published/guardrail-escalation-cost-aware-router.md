# Quota Shield: A Confidence-Aware Safety-Escalation Router for Agent CLIs

If you're on a metered agent-CLI plan, your safety net can quietly become the thing that bankrupts your quota. A background classifier flags a tool call, escalates it to a bigger, pricier review model "just to be safe" — and if that classifier is wrong often enough, you can burn through a week's usage budget at close to 2.6x the normal rate without a single genuinely risky action taking place. Ninety-one reactions and seventy-one comments on one GitHub issue say this isn't a one-off: it's a shared, recurring failure mode for anyone running a safety pre-check on every tool call.

## The Gap

The evidence trail starts with `google-antigravity/antigravity-cli#1886`: a bug report describing exactly this — Antigravity's background safety pre-check re-reviewing every tool call with a larger model, draining a 5-hour and weekly quota at roughly 2.6x the normal burn rate. Two independent commenters, `AnhDuck` and `zou172866`, separately confirmed the same pattern on Windows/Antigravity Desktop — "100% false-alarm" escalation with no 429s involved at all, so it wasn't even rate-limit-triggered defensiveness. Three people converging on the same complaint in one thread, with no shipped fix.

What exists instead is a blunt instrument: an unofficial third-party tool called `agy-sonar-kill` that disables Antigravity's "Sonar" safety reviewer entirely. Not smarter routing — just turning the guard off. Meanwhile, Google's own community forum has unanswered threads asking for adjustable sensitivity, and academic work on confidence-based, cost-aware routing (SafeRoute, SCOUT, and a delegation-value-probe paper) already exists on arXiv — but none of it has been evaluated or deployed against this exact production failure mode. The gap isn't "nobody has thought about cost-aware escalation" — it's that nobody has built it against this specific blanket-escalation-on-every-flag pattern that's now draining real people's weekly budgets.

## The Project

The fix is a thin interceptor that sits between an agent CLI's tool-call loop and its safety-escalation decision, replacing a binary flag-or-don't with a graded response. Instead of every flagged call getting the same expensive full re-review, each one gets scored for escalation confidence using three signals: a cheap local heuristic/classifier pass, a short-window cache of recently-cleared near-identical call signatures (so one false positive doesn't trigger the same costly review ten times in a row on the same shape of call), and live remaining-quota pressure. Based on that score, the call gets auto-cleared, escalated to the large review model, or kicked to the user — instead of the current "flag it, escalate it, charge full price" path for everything that trips the classifier.

The four pieces are the hook interceptor itself, a confidence scorer seeded from SafeRoute's and SCOUT's published routing logic, a rolling signature cache, and a feed from the provider's own quota-status signal. The MVP targets Claude Code first, because its `PreToolUse`/`PostToolUse` hook system is mature and documented today — other CLIs (Antigravity, Gemini CLI, Cursor) have thinner or nonexistent public hook surfaces right now, so broader coverage is a roadmap item, not a launch requirement.

## Tangible Impact

**Population**: developers on usage-capped agent-CLI plans (Claude Code's weekly limits, Google Antigravity's 5-hour/weekly quota, and comparable tools) who run a background safety pre-check on every tool call — the Antigravity issue's 91 reactions/71 comments is itself evidence this is a recurring, not isolated, complaint among that shared population of metered agentic-coding users.
**Mechanism**: instead of every flagged call eating a full large-model re-review regardless of how likely it is to actually be a problem, the router clears the confidently-safe majority locally and reserves the expensive escalation path for calls that genuinely warrant it — stopping a single over-triggering classifier from silently draining a week's usage budget before the user notices.
**Measure**: quota burn rate (tokens or dollar-cost per 5-hour/weekly window) before vs. after, targeting a return from the reported ~2.6x multiplier toward ~1x; escalation precision (% of escalated calls a human reviewer would have actually flagged); catch-rate on genuinely unsafe calls held flat or improved against the no-router baseline.

## Try It

No companion skill has been written for this idea yet — it's tagged `Format: BOTH`, and the standalone-tool half (the live hook/proxy) is still at the idea stage. The skill half, once written, will be a tuning aid: feed it a team's own exported escalation/quota logs and get back a recommended confidence threshold and signature-cache window for their specific false-positive pattern — a one-shot analysis of historical logs, not something that touches live tool calls. Check back at `skills/guardrail-escalation-cost-aware-router/` for the companion skill once it lands; it will be paste-into-any-AI-chat-tool portable, or drop-in-ready for `~/.claude/skills/` if you use Claude Code.

A real caveat worth sitting with before you build this: a confidence scorer tuned too permissively recreates the exact safety regression the pre-check existed to prevent in the first place. Cost savings are easy to measure; not missing something genuinely unsafe is the harder half of this to prove, and it has to be defended at least as hard as the burn-rate number.

Surfaced from `research/2026-12-18-ai-safety-and-guardrails-in-production.md`, pattern `P2`.
