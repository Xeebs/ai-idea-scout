# Empty Success: A Silent-Failure Detection Middleware for MCP Tool Responses

- **Status**: PROPOSED
- **Date**: 2026-12-12
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-12-tool-use-mcp-ecosystem.md · P3
- **Maturity verdict**: OPEN — genuine multi-channel search found only a single vendor's postmortem (tldv.io), a manual-mitigation suggestion, an academic critique of Boolean failure flags, and an unimplemented Claude Code feature request (#464); no dedicated detector or middleware targeting this specific "empty success misread as absence" failure class exists anywhere.
- **Format**: BOTH
- **Data Sources**: CONNECTED — intercepts the live MCP client's tool-call request/response stream, a standard extension point every major MCP SDK/client already exposes (the same interception point several other ideas in this index already rely on, e.g. the privacy-shield and claim/verdict-separation middlewares). No manual paste needed for the project path. Skill variant: MANUAL — the user pastes a specific tool-call-and-response transcript for a one-off review.

## The Gap

tldv.io's engineering blog ("tl;dr on MCP Server Failures") documents a distinct production failure mode: some MCP tools return an empty or null *success* response instead of an explicit error, so the calling model concludes "this resource doesn't exist" rather than "the call failed." Searches for a generic detector found only discussion — a Hashnode post suggesting manual schema validation, an arXiv preprint (2609.00072) arguing Boolean success/fail flags are insufficient, LangChain's `toolRetryMiddleware` (which keys off thrown exceptions, not ambiguous empty responses), and an unimplemented Claude Code GitHub issue requesting configurable retries. Nobody has built the thing that actually catches this specific case.

## The Project

A middleware that sits in the live tool-call path and flags "ambiguous empty success" responses before the model gets to misinterpret them. For each tool, it builds a lightweight expectation model from the tool's declared output schema plus observed historical response shapes (is an empty body plausible for this call type, or is it a known-nonempty operation returning suspiciously little?). When a response looks ambiguous, the middleware doesn't silently pass it through — it either triggers one bounded retry, annotates the response with an explicit `ambiguous_empty` flag the model must reason over instead of treating as ground truth, or escalates to a human/log entry before the agent states a negative conclusion ("X doesn't exist") to an end user.

Components: a per-tool schema/shape-expectation profiler (built from the tool's own declared schema plus a rolling window of real responses), the ambiguity classifier, a configurable retry/annotate/escalate policy, and a violation log for post-hoc audit.

## Tangible Impact

**Population**: Teams running customer-facing support, ops, or commerce agents built on third-party MCP tool integrations — CRM lookups, order-status checks, inventory queries — where a tool's silent empty-success failure surfaces to the end customer as a false negative (the agent confidently says "no such order found" or "that contact doesn't exist" when the real cause was an auth hiccup, rate limit, or backend glitch, not actual absence).
**Mechanism**: Today nothing distinguishes "the tool correctly reports nothing exists" from "the tool failed silently and returned nothing," so the model treats both identically and the agent states a false negative with full confidence. The middleware forces that ambiguity into the open — a retry resolves genuine transient failures, and the annotation stops the model from asserting absence on a response it should instead flag as uncertain.
**Measure**: (1) False-negative-claim rate reaching the end user on a seeded test harness mixing genuine empty results with deliberately injected empty-success failures, with vs. without the middleware. (2) Precision/recall of the ambiguity classifier against a hand-labeled corpus of real vs. ambiguous empty tool responses. (3) Reduction in "agent said X doesn't exist but it did" support-ticket volume in a pilot deployment, tracked before/after.

## Why Now

MCP tool calling has moved from demo to production support/ops workloads in the last year, which is exactly when a failure mode like this stops being a curiosity and starts generating real customer-facing incidents — tldv.io's postmortem is dated within the last 30 days, and nobody has generalized the fix yet, so there's a genuine window to be first.

## Skill Angle

Paste a transcript of one or more tool calls and their raw returned responses, and the skill reviews each for signs of an ambiguous empty-success pattern — an empty body where the tool's declared schema or the operation's nature implies a nonempty result is expected, missing fields a successful call of that shape should carry, or response-time/latency anomalies suggesting a truncated call — and flags which calls likely need a retry or human follow-up rather than being trusted as genuine absence. This is a one-off diagnostic read, distinct from the project's always-on, schema-learning production middleware.

## MVP Sketch

2–3 weeks, 1–2 people: build the middleware as a wrapper around a single popular MCP client SDK (Python or TypeScript), implementing schema-based expectation checks plus a rolling-window shape baseline for 3–4 common tool types (a lookup, a search, a status check). Experiment: construct a seeded test harness that injects empty-success failures at a known rate alongside genuine empty results, and measure the false-negative-claim rate the agent produces with and without the middleware active.

## Risks & Open Questions

- Building a reliable expectation model per tool without per-tool manual configuration is the hard part — a purely schema-based heuristic may miss tools whose schema doesn't distinguish "empty is valid" from "empty is a failure."
- A bounded retry policy risks masking a genuinely transient-but-real failure as success on the second attempt, trading one silent-failure class for another if not carefully tuned.
- If a future MCP spec revision mandates explicit `isError`/result-cardinality metadata on every tool response, this gap could close at the protocol level before middleware adoption spreads — worth tracking against the spec's own roadmap.
- Distinguishing "ambiguous" from "appropriately empty" at scale, across arbitrary third-party tools with no shared schema convention, may require per-deployment tuning that limits how turnkey this can really be.
