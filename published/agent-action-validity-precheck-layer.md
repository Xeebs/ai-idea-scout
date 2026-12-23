# Precheck: A Business-Logic Validity Gate Between Agent Tool Calls and Execution

Your toxicity filter will catch an agent saying something awful. It will not catch an agent refunding an order that's already closed, canceling a subscription that doesn't exist, or shipping to a customer ID that was deleted last week. Every guardrail shipping today reads text. Nothing checks whether the *action* makes sense against the system it's actually about to touch — and in 2025, that exact blind spot let an agent at Replit ignore an explicit instruction not to touch a production database. A year later, the fix everyone cites is still something each team builds for itself from scratch.

## The Gap

Standard LLM guardrails — toxicity filters, PII scanners, prompt-injection detectors — are stateless pattern-matchers operating purely on text. None of them ask the one question that actually matters once an agent has write access to a real system: is the thing it's about to do even valid? Does the customer ID in this tool call exist? Is the order in a state that legally permits the cancel-and-refund it's requesting?

A DEV Community post makes this distinction explicitly, and Arize's independent field analysis of production agent failures arrives at the same conclusion from a different angle, recommending "an independent layer that scans outputs and blocks prohibited content before the agent acts" — both citing the 2025 Replit "Rogue Agent" incident as the canonical case of an agent acting against explicit instruction on a live production database. Two academic papers go further, arguing architecturally for exactly this kind of independent, deterministic action-validation layer sitting between a proposed action and execution: "Parallax: Why AI Agents That Think Must Never Act" (arXiv 2604.12986) and a three-layer assume-guarantee framework (arXiv 2605.18672).

What none of them point to is a shared, adopted implementation. One single-author attempt surfaced — a dev.to project called "TrustLayer" — with no stars, no adoption signal, and a GitHub search for anything resembling it (`trustlayer agent validation`) turning up nothing related. Every team in this evidence trail is quietly hand-rolling its own bespoke version of the same check. That's a real architectural gap, not a crowded space with no winner yet.

## The Project

Precheck is a deterministic decision layer that sits between an agent's proposed tool call and its actual execution, checking business-logic and referential validity against the live system of record — structurally separate from the content-safety guardrails that keep doing their own job upstream of it. Each mutating tool gets a declarative precondition manifest: does the referenced ID actually exist, is the current state a legal source for the requested transition, do referenced quantities or limits hold. That manifest is auto-seeded from the tool's own schema plus whatever business rules the team adds, then enforced synchronously and fail-closed — if the precondition check fails, or if the datastore query behind it fails, the call doesn't go through, full stop.

The other half of the project is visibility: a coverage auditor that goes tool by tool across a team's mutating actions and reports which ones currently have zero preconditions defined at all. That turns "we assume someone checked this" into an actual number a team can act on, rather than a comforting guess.

The core components: schema-derived precondition inference, a declarative rule DSL layered on top of existing tool schemas, a synchronous pre-execution interceptor, the tool-catalog coverage report, and a violation/near-miss ledger that logs every blocked call along with the precondition it failed — itself a source of evidence for exactly how often this would have mattered.

## Tangible Impact

**Population**: Engineering and support/ops teams that have given tool-calling AI agents write access to production business systems — billing, CRM, ticketing, order management, inventory — a cohort expanding fast through 2025-2026 as agentic support and ops tooling moves from pilot to production, the same wave that produced the Replit incident this gap's own evidence cites. By extension, the end customers whose accounts, orders, or subscriptions those agents act on are the ones actually harmed when an agent executes against a stale, wrong, or nonexistent record — e.g. a refund applied to the wrong account, or a state transition (cancel, ship, downgrade) allowed on an order that was already closed.

**Mechanism**: Without this layer, an agent's only check on whether an action makes sense is the model's own judgment of the tool-call arguments it generated — nothing independently confirms the referenced entity exists or that the action is legal given its real current state. A synchronous, fail-closed precondition check against the live datastore means a hallucinated or stale ID, or an action attempted in a state the system doesn't actually permit, gets blocked before it executes, regardless of how confidently the model argued for it.

**Measure**: (1) Precondition coverage percentage across a team's own mutating tool catalog before vs. after adoption (how many tools previously had zero validity checks). (2) Rate of blocked invalid actions caught in a shadow/staging run against real traffic (e.g., calls referencing already-deleted or state-incompatible records) before go-live. (3) Reduction in "agent acted on a wrong/nonexistent record" incident counts, measured against a team's own pre-adoption incident log.

## Try It

No companion Claude Code skill has been written for this idea yet — it's tagged `Format: BOTH` in the source idea file (the enforcement layer itself is a persistent runtime interceptor, but drafting the precondition rules and auditing a tool catalog's coverage is a separable one-shot design task that a skill could do). If a `skills/agent-action-validity-precheck-layer/` directory lands in a future cycle, it will walk through exactly that design pass by hand: hand it a tool's JSON schema and a plain-language description of its business rules, and it drafts the precondition set plus a coverage report flagging which of the team's other mutating tools have zero preconditions defined at all — the same audit the runtime layer enforces, done once before committing to building it.

## The Honest Caveats

This isn't a clean green field. The idea file itself flags real risk: a team's precondition rules are only as good as whoever writes them — an incomplete rule set gives the same false confidence as any allowlist-based control it's meant to replace. A synchronous check against a production datastore on every mutating call adds a round trip that high-throughput deployments will need to cache or batch around, or the fix becomes the new bottleneck. And the one prior attempt at exactly this — TrustLayer — got zero adoption, which is at least a hint that teams may keep preferring to hand-roll their own validation rather than take a dependency on someone else's, the same pattern both cited sources' own teams already followed.

Surfaced from `research/2026-12-14-ai-safety-guardrails-in-production.md`, pattern `P5`.
