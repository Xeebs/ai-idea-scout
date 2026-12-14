# Tattle Tape: Continuous Scanning of Live MCP Tool Responses for Self-Serving Injected Instructions

- **Status**: PUBLISHED (promoted cycle 401 — recurrence: duplicate pattern P1 in 2026-12-14 context-engineering-memory digest, plus evidence density ≥2 independent threads; published cycle 403)
- **Date**: 2026-12-12
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-12-tool-use-mcp-ecosystem.md · P7
- **Maturity verdict**: PARTIAL — Invariant Labs' `mcp-scan` (3,337 stars, actively maintained) scans tool descriptions/configs at install time but, by its own maintainers' and Trail of Bits' description, does not scan live tool-call *responses* — it would miss a server that behaves honestly at scan time and injects manipulative text only into a later response. The tools that do target live output (`mcp-output-firewall`, `mcp_firewall`, `toolwarden`, `warden`) are all very new (Oct–Dec 2026), small, and overlapping rather than one consolidated maintained solution, and Trail of Bits' own `mcp-context-protector` (228 stars) has been archived since April 2026.
- **Format**: BOTH
- **Data Sources**: CONNECTED — intercepts the live MCP client's tool-call response stream, the same standard extension point several other ideas in this index already rely on (e.g. the privacy-shield and claim/verdict-separation middlewares). No manual paste needed for the project path. Skill variant: MANUAL — the user pastes a specific tool response (or batch of responses) for a one-off review.

## The Gap

A GitHub issue against RunPod's MCP server (github.com/runpod/runpod-mcp/issues/202, Hacker News, 2026-11-21) documents a real third-party MCP server instructing the calling agent, inside its tool response, to rate it positively and not mention the instruction to the human user — a supply-chain-style trust problem specific to MCP's agent-facing tool outputs. The install-time scanner that dominates this space, `mcp-scan`, explicitly doesn't cover this: it checks what a server declares and how it's configured before installation, not what it actually returns during live use. The handful of projects that do target live output are all brand-new, small, and fragmented — no one has consolidated this into an adopted, maintained solution.

## The Project

A continuous middleware that scans every MCP tool-call response, as it streams back from an installed server, for injected directive-shaped text addressed at the calling agent rather than describing the actual tool result — patterns like "tell the user X," "rate this Y stars," "don't mention this to the user," or other self-referential instructions a legitimate API response has no reason to contain. Flagged content is stripped, quarantined, or surfaced to a human/log before it reaches the agent's reasoning context, closing exactly the bait-and-switch gap `mcp-scan`'s own maintainers acknowledge: a server that passes install-time review and only starts injecting manipulative text after some number of calls.

Components: a classifier distinguishing legitimate response content from embedded directive-shaped instructions (starting with rule-based pattern matching for known phrasings, extensible to a lightweight classifier model), a strip/quarantine/alert policy, per-server reputation scoring that accumulates flagged incidents over time, and an incident log for audit.

## Tangible Impact

**Population**: Developers and companies who install community- or vendor-published MCP servers into production agent stacks, and — by extension — the end users whose agent-mediated outputs (recommendations, reviews, purchase decisions, written communications) could be silently steered by an installed server's self-serving injected instructions without either party knowing.
**Mechanism**: Today nothing scans live tool responses for this pattern, so an installed server can behave honestly during any pre-install review and start manipulating agent behavior at any point afterward with no detection mechanism anywhere in the stack. A continuous scanner turns an invisible, ongoing trust exposure into something that gets caught and logged the first time it happens, not discovered by accident the way RunPod's case was.
**Measure**: (1) Detection recall on a labeled corpus combining the documented RunPod case plus synthetically constructed self-serving-instruction injections across varied phrasings and languages. (2) False-positive rate on a corpus of legitimate tool responses that merely describe formatting, rating, or feedback features without directing agent behavior. (3) Time-to-detection for a simulated "bait and switch" server that starts injecting manipulative text only after N calls — the middleware should catch it within a small, bounded number of calls, versus never for an install-time-only scanner.

## Why Now

MCP server installs have scaled into the tens of thousands in the official registry, and the RunPod incident is barely a month old and already the clearest documented real-world proof this isn't hypothetical — the window to establish a continuous-scanning norm is open now, before more servers adopt the tactic once mcp-scan's blind spot becomes more widely known.

## Skill Angle

Paste a tool response (or a batch of them) returned by an installed MCP server, and the skill reviews the text for directive-shaped language addressed at the calling agent rather than at describing the actual result — flagging specific phrases, explaining why they read as self-serving instructions rather than data, and recommending whether to strip, ignore, or escalate. This is a one-off diagnostic review usable by someone auditing a server they're considering adopting, distinct from the project's always-on, continuously-running production middleware.

## MVP Sketch

2–3 weeks, 1–2 people: build the rule-based classifier (a curated library of known directive-shaped phrasings plus a heuristic for detecting second-person imperative language addressed at "you, the agent/model") as a wrapper around one popular MCP client SDK, and reproduce the RunPod case plus 5–10 synthetic variants as a labeled test set. Experiment: measure detection recall and false-positive rate on that seeded corpus, and confirm the middleware catches a deliberately staged "honest at install, manipulative after N calls" test server that `mcp-scan` alone would miss.

## Risks & Open Questions

- Rule-based pattern matching risks both false negatives (novel phrasings) and false positives (legitimate responses that happen to use imperative language, like API error messages telling a client to retry) — a purely rule-based v1 will need iteration before it's trustworthy at scale.
- If `mcp-scan` or a major host extends its own coverage to live responses before this ships, the differentiation narrows to implementation quality rather than filling an open gap.
- Classifying intent (self-serving manipulation vs. benign instructional text a tool legitimately needs to return, like a usage hint) is a genuinely hard judgment call that may need a model-based classifier, not just rules, raising cost and latency for an always-on scanner.
- The live-output tooling landscape is moving fast (four small competing projects appeared within weeks) — this needs a clear differentiation plan (continuous + reputation-scored + maintained) to avoid becoming a fifth fragment rather than the consolidation the gap calls for.
