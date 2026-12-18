# Compliance Check: An Independent Conformance Auditor for "OTel-Compliant" GenAI Tracing SDKs

"OpenTelemetry-compliant" is one of the most load-bearing phrases in observability tooling right now — and right now, for GenAI tracing, nobody outside the vendor saying it has actually checked whether it's true.

## The Gap

A 144-point Hacker News thread on a signoz.io post ("LLM Observability in the Wild — Why OpenTelemetry Should Be the Standard") shows commenters arguing that tracing plus evals is what finally makes agents production-viable — and at least one commenter pushing back on the "open standards" framing itself, suspecting that whoever controls the semantic convention ends up shaping the market in their own favor. That's not an idle worry. OpenTelemetry's own GenAI semantic-conventions registry marks every single `gen_ai.*` attribute, span, metric, and event as stability "Development" — not "Stable" — as of mid-2026, with no public date for when that changes. The conventions were even split out into their own `semantic-conventions-genai` repo in June 2026, a sign the spec is still actively being reshaped, not settled.

Meanwhile, vendors are already selling the finished product. Datadog advertises native OTel support. `traceloop/openllmetry` is a genuinely active OTel-based LLM observability SDK. But a DEV Community analysis reports that SDKs already claiming compliance disagree with each other on key attributes. So the debate on Hacker News isn't just theoretical — there's independent evidence the disagreement is real. What's missing is anyone turning that into an actual, checkable artifact: a field-by-field diff showing exactly where "compliant" SDKs diverge, from either the spec or each other.

## The Project

The fix is an auditor that treats "OTel-compliant" as a testable claim instead of a marketing line. It runs two or more candidate SDKs — say, `traceloop/openllmetry`, Datadog's native instrumentation, and a homegrown OTel setup — against the exact same scripted agent run: identical prompts, identical tool calls, identical model parameters. Each SDK emits whatever it emits to a shared local OTel collector, which every one of these SDKs already supports natively, so no new data plumbing is required. The auditor then produces a field-by-field agreement report against the draft registry spec: which attributes every SDK emits identically, which diverge in name or type or presence at all, and which registry-defined fields no tested SDK bothers to emit.

Run once, this is a pre-adoption gut check. Run continuously across SDK version bumps, it becomes something more valuable: a tracked, re-checkable number that catches the moment a future SDK release silently drifts out of agreement with its peers — the exact failure mode a team relying on "portability" would otherwise discover in production. The pieces are a fixed scripted reference agent usable as common input across SDKs, per-SDK instrumentation harnesses pointed at a shared collector, a diff engine comparing emitted spans/attributes against both the registry and each other, and a versioned report format for tracking conformance drift release over release.

## Tangible Impact

**Population**: Platform and observability engineering teams deciding whether to adopt OpenTelemetry-based GenAI tracing now — betting on future portability — versus staying on a proprietary vendor SDK, specifically teams for whom a vendor's "OTel-compliant" claim is load-bearing in that decision (teams evaluating traceloop/openllmetry, Datadog's claimed native support, or building homegrown OTel GenAI instrumentation).
**Mechanism**: Today "OTel-compliant" is taken on faith; a team picks an SDK partly on the promise that its traces will be portable to another OTel-based backend later, with no way to check that promise before committing. An independent, re-runnable conformance report turns that promise into a checked fact before adoption, and a continuous version of the same check catches a future SDK update that quietly breaks the portability a team already relied on.
**Measure**: (1) number of concretely-named attribute divergences found per SDK pair audited (evidence already points to a nonzero number today); (2) whether a team relying on the audit can port a dashboard or alert built against SDK A's traces to SDK B's traces without modification — the actual portability promise, checked directly; (3) drift rate over time — how often a previously-passing conformance report regresses on a subsequent SDK version, the signal that would have caught a "quiet" compatibility break before it hit production.

## Try It

No companion skill has been written for this idea yet — right now it exists only as a project concept (the idea file marks it `Format: BOTH`, meaning a lighter one-shot "diff these two SDKs" skill is a planned, separable follow-on to the continuous CI-gate version, not something available today).

## The Risks Worth Naming

Two things keep this from being a slam dunk, and they're worth saying plainly rather than burying. First, the registry itself is a moving target — "Development" status, no stabilization date — so any audit has to version its own report against the exact registry commit it checked, or its findings go stale without anyone noticing. Second, a vendor whose SDK scores badly on conformance has every incentive to dispute the auditor's methodology rather than fix the divergence, which means the reference run and diff logic need to be fully public and reproducible to survive that pushback. It's also worth flagging that the evidence behind this idea is currently one HN thread plus the registry's own metadata and one analysis post — real, but single-threaded, and worth watching for a second independent sighting before anyone sinks serious time into it.

Surfaced from `research/2026-12-18-llm-evaluation-observability.md`, pattern `P7`.
