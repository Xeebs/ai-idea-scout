# Quota Ghost: A Cost-Visibility Circuit Breaker for Hidden Safety Re-Review Loops

You hit a wall mid-task, your quota is gone hours early, and nothing in the product tells you why. For a growing number of agentic-CLI users, the answer isn't that they used too much — it's that a background safety check started silently re-reviewing every tool call with a bigger, more expensive model, multiplying their burn rate without ever showing up as a line item they could see.

## The Gap

A GitHub issue on google-antigravity/antigravity-cli, filed 2026-11-26, named the problem precisely: once the CLI's background safety pre-check hits an HTTP 429, it starts re-reviewing every subsequent tool call with a larger model, draining a plan's 5-hour and weekly quota at roughly 2.6x the normal rate — invisibly. The issue pulled 89 reactions and 67 comments, and three separate commenters corroborated it from different angles: one with log-level data from two CLI versions, a second seeing the identical billing pattern on Google AI Pro with zero 429s ever showing up, and a third confirming the same zero-429 pattern on Antigravity Desktop with "100% false-alarm escalation." Nobody in that thread reports a fix. Nobody reports a visibility tool. The only workaround anyone describes is manually eyeballing `/usage` before and after a run and hoping you notice in time.

A search for anything that actually addresses this came up empty. `gh search repos` for terms like "llm quota circuit breaker," "ai agent cost visibility token burn," and "agent token quota monitor" returned nothing. The closest adjacent tools that exist — `agent-circuit-breaker`, ThumbGate — are deterministic pre-action safety gates built to block risky commands before they run. That's a different problem entirely. None of them are built to detect or cap a background process that's quietly multiplying your spend on calls that already happened.

## The Project

The fix is a watcher that sits alongside an agentic CLI — Antigravity first, generalizable to any CLI whose logs or proxy layer expose enough signal — and classifies each outbound API call as either a primary tool call or a safety-recheck call, using whatever's available: log markers, response metadata, or the timing pattern that shows up right after a 429. From there it tracks a rolling burn-rate multiplier against an explicit baseline, and once that multiplier is confidently elevated, it trips a breaker: a clear, named alert, and — wherever the CLI exposes a way to do it — a throttle or disable on the specific recheck trigger before the quota actually runs dry.

The four pieces that make it work: a per-CLI log/telemetry adapter, a call-classifier separating primary calls from rechecks, a rolling burn-rate tracker measured against a real baseline, and a trip action — alert, throttle, or disable — that always shows the user a before/after accounting of what it caught. The point isn't blocking risky actions; plenty of tools already do that. The point is surfacing an invisible multiplier that today has no name and no dashboard.

## Tangible Impact

**Population**: Individual developers and small teams on metered or quota-capped agentic-CLI plans (Google AI Pro/Ultra subscribers running Antigravity CLI today, and the equivalent userbase of any future agent CLI that ships a similar background safety-recheck architecture). The originating issue's 89 reactions/67 comments plus dozens of parallel "429 despite available quota" threads on discuss.ai.google.dev are a scale signal for a problem most affected users don't even recognize by name — they just see their plan's quota gone hours early with no explanation.

**Mechanism**: Today, a user whose quota is being silently multiplied by a hidden recheck loop has no way to know that's what's happening — they just hit a wall mid-task and either burn a support ticket or quietly abandon the workflow. A visible burn-rate multiplier and an early alert turns a mysterious, demoralizing quota exhaustion into an explained, actionable signal the user can act on (pause the offending workflow, report it, or work around it) well before the plan runs dry.

**Measure**: (1) elapsed time/requests until quota exhaustion for an affected session, before vs. after the breaker is installed and trips. (2) Percentage of a session's total consumed quota the tool attributes to recheck calls vs. primary calls, validated against the user's own before/after `/usage` readings. (3) Number of false-alarm escalations flagged and suppressed per session (directly answering the "100% false-alarm escalation" complaint in the evidence).

## Why Now

Three independent users hit the identical undocumented cost multiplier within days of each other across different platforms — a Windows desktop client and an ACP server — in the last 30 days, with zero mitigation tooling shipped by the vendor or anyone else. The complaint is fresh, corroborated from multiple independent angles, and currently has no answer beyond manually babysitting a usage counter.

## MVP Sketch

A log-tailing watcher scoped to Antigravity CLI first, since it's the one case with enough corroborated detail to build a real classifier against, parsing its verbose/debug output to separate recheck calls from primary calls, with a simple rolling-multiplier alert threshold and a terminal/notification trip action. The validating experiment: reconstruct the reported 429-triggered recheck scenario and check whether the tool correctly attributes the 2.6x burn rate and fires before quota is actually exhausted. If Antigravity's own logs don't expose enough signal to distinguish call types reliably, that's the kill signal for the log-parsing approach — the next step would be a local network proxy instead, before any of this is worth generalizing to other CLIs. Scoped for 2–3 weeks, one person.

## Risks, Honestly

- Google — or any vendor whose CLI has this bug — could patch the underlying re-review loop server-side at any time, removing the motivating case overnight. The broader risk class, an invisible background process quietly multiplying spend, likely recurs in future agent CLIs regardless, but this specific build target could vanish with one patch note.
- Detection quality is entirely bounded by what the target CLI's logs or proxy layer actually expose. A closed CLI with no debug verbosity simply isn't addressable this way.
- The "disable the recheck trigger" trip action risks looking like it's bypassing a vendor's own safety mechanism — which is exactly the kind of framing that could sink adoption or invite pushback. The honest MVP default has to be alert-and-throttle, never silent disable, specifically to avoid that read.
- A sufficiently patient user could just file a support ticket and wait. The tool's actual value is the gap between "bug exists" and "bug fixed" — which could be days or, as the evidence here shows, already stretching toward months with no vendor fix in sight.

---

Surfaced from `research/2026-12-12-agentic-ai-autonomous-agents.md`, pattern `P4`.
