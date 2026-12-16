# The Agent Reliability Adapter: A Retry/Idempotency/Schema Shim for Agents Calling Enterprise APIs

An accounting agent went looping against a billing API and made over 15,000 calls in under an hour, racking up roughly $50,000 in unexpected charges — not because the model reasoned badly, but because the API it was calling was never built to be called the way an agent calls things. That's the shape of the problem this idea targets: enterprise APIs for systems like NetSuite, Salesforce, QuickBooks, and Zendesk were designed around human-driven, low-frequency request patterns. Agents call differently — speculatively, in bursts, tolerant of partial failure, happy to retry into the same wall dozens of times. Nobody has shipped a portable layer that absorbs that mismatch.

## The Gap

A Mirantis engineering post puts it plainly: "tool calling fails at meaningful rates in production environments, partly because enterprise APIs were not designed to be called by AI agents." That's not a one-off complaint — it's the diagnosis behind a growing pile of incident writeups, including the Mandiant-sourced accounting-agent story that made the rounds on dev.to this year. The advice that follows those stories is always the same: add idempotency keys, add rate limiting, be careful. What's missing is something that actually *does* that work for you, purpose-built for how agents call APIs rather than retrofitted from how a human-facing gateway works.

Two vendors have shipped pieces of this. DigitalOcean's Managed Agents "Action Gateway" has a real "Reliable Execution" feature that gates automatic replay on a per-tool safety contract — genuinely agent-aware, not a generic gateway feature. IBM and Gravitee publish related guidance on agent-scoped idempotency and retry budgets. But every one of those is locked to its own platform. Nothing portable exists that you can point at an arbitrary enterprise API and get the same protection — and no GitHub repo under this framing turned up in the search at all. That's a PARTIAL verdict, not SATURATED: real coverage, but narrow, vendor-locked, and short of the "generic" bar.

## The Project

The adapter is a sidecar that sits between an agent's tool-calling layer and the target enterprise API. It's built around four pieces:

- **A tool-contract registry** — classifying every endpoint as read-only, idempotent-with-key, or genuinely unsafe, so the adapter knows what it's allowed to retry blindly and what it isn't.
- **An idempotency-key manager** — auto-generating and injecting keys for any provider that supports them, so a retried call can't duplicate a side effect (a double refund, a double support ticket).
- **A cost-aware circuit breaker** — bounding retry volume against the actual cost-per-call of the specific endpoint being hit, rather than a flat rate limit that doesn't know a billing endpoint is 50x more expensive to hammer than a read endpoint.
- **A schema-drift detector** — diffing the live API's accepted schema against what the agent's tool definition expects, surfacing a structured "this field changed" diagnostic instead of letting the agent burn calls retrying into the same 400 error.

The schema-drift piece and the safety-contract registry are the actual differentiator here — retry/idempotency alone already shows up in narrower form in existing circuit-breaker tooling. The thing nobody's built is the combination, framed specifically around the agent-to-enterprise-API mismatch rather than generic API resilience.

## Tangible Impact

**Population**: Engineering teams wiring autonomous agents into existing enterprise SaaS systems for finance, ops, and support — the same population behind the Mandiant-reported incident, where a single runaway retry loop produced a five-figure bill before anyone noticed.

**Mechanism**: Enforcing idempotency and cost-aware retry bounds at the calling layer — instead of hoping each integration team hand-rolls it correctly — stops a speculative or retried call from duplicating a side effect or compounding into a runaway-cost incident. Surfacing schema drift structurally stops an agent from silently retrying into the same wall dozens of times when an API's required field quietly changed underneath it.

**Measure**: (1) duplicate/unintended side-effect rate on a simulated agent-retry-storm harness, with and without the adapter; (2) peak call volume and modeled cost during a seeded runaway-retry scenario, before vs. after the circuit breaker; (3) mean time to surface a schema-drift diagnostic after a contract change, versus the baseline of an agent silently failing until a human investigates.

## Why Now

2026 is the first year enterprise SaaS vendors are seeing meaningful agent-initiated traffic hit APIs that predate agentic calling patterns by years. That DigitalOcean and IBM both shipped partial agent-gateway features this year is itself the signal — the mismatch became visible enough in production that major vendors moved to patch it for their own platforms. Nobody's shipped the provider-agnostic version yet.

## Try It

No companion skill exists for this idea yet — it's framed as infrastructure (PROJECT), not a prompt-driven task a skill could wrap.

## The Honest Risks

Worth saying plainly: many enterprise APIs don't expose a machine-readable schema at all, which forces a manual fallback (someone supplies a schema snapshot) for a real slice of target APIs — that needs validating against several actual vendor APIs before leaning too hard on the "connected, no manual step" framing. There's also a real chance a major cloud vendor expands something like DigitalOcean's Action Gateway into a generic, provider-agnostic offering before this differentiates itself, at which point the whole portability pitch collapses. And idempotency-key injection is only as good as the provider's own support for it — for APIs with no idempotency mechanism at all, the adapter's only real lever is the cost-aware circuit breaker, a weaker guarantee than true duplicate prevention.

---

Surfaced from `research/2026-12-16-agentic-ai-autonomous-agents.md`, pattern `P8`.
