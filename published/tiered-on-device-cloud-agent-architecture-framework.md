# Split Stack: A Model-Agnostic Tiered On-Device/Cloud Agent Architecture Framework

Three different research groups shipped roughly the same architecture in the same window, and not one of them shipped it as something you could actually install. That gap — between "the industry clearly agrees this is the right design" and "there's a library for it" — is the whole opportunity here.

## The Gap

If you're building an AI-assistant feature today — personal note search, calendar automation, on-device task management — and you want both the privacy/latency benefits of running small models on-device *and* the reasoning power of a frontier cloud model for the hard parts, you have exactly two bad options. Option one: Google's Gemini Nano agentic workflows, which just shipped a real guardrail for this pattern (a `maxTurns` cap, defaulting to 10, that stops an on-device agent loop from running away) — but it's Alpha-stage and Android-only. Option two: go fully cloud-dependent and give up the privacy and latency wins entirely.

Meanwhile, the research side has already converged on the answer. Three independent 2026 arXiv papers — "Tiered Embedded Agent Architecture" (2606.02862), "Tri-Spirit" (2604.13757, simulation-only, reporting a 75.6% latency reduction versus cloud-only), and HERA (2504.00434) — all propose the same tiered on-device/cloud split: push privacy- and latency-sensitive steps to a local model, route complex planning and open-domain reasoning to the cloud. Stanford Hazy Research's OpenJarvis/Minions lineage gets closer to something usable. A Microsoft Foundry Local case study even measured the real tradeoff in production terms: a hybrid setup raised answer quality from 92.39 to 95.63 out of 100, at the cost of latency rising from 63 to 93 seconds.

So the pattern isn't speculative — it's being independently rebuilt, piecemeal, by multiple parties at once. What's missing is the thing that turns "everyone agrees this is right" into "you can `pip install` it": a cross-vendor, model-agnostic, production-ready open-source reference implementation. Right now it's research code, one vendor's Alpha SDK, and a single case-study blog post.

## The Project

Split Stack is a pluggable framework that lets a developer declare, per capability, whether a step runs on-device (privacy- or latency-sensitive: contact lookups, calendar reads, device control) or in the cloud (complex planning, open-domain reasoning, web-scale knowledge) — and then routes each step through whichever backend adapter is configured for that tier. It ships with two reference adapters out of the box: a local-runtime adapter for llama.cpp/MLC-class on-device models, and a generic cloud-API adapter that isn't locked to any single vendor's API shape.

The second piece is the part that's easy to skip and dangerous to skip: a portable loop-termination safety cap, modeled directly on Gemini Nano's `maxTurns`, enforced identically across both tiers. An on-device agent loop shouldn't be able to run away just because you swapped in a different vendor's model — the guardrail should travel with the framework, not live inside one company's SDK.

Concretely, that's three components: a declarative per-capability policy schema (on-device / cloud / either, tagged with sensitivity and a latency budget), the two swappable backend adapters as a reference implementation, and the step-count/time-budget guardrail that wraps both.

## Tangible Impact

**Population**: Indie and small-team mobile/desktop developers building personal AI-assistant features — the people already working with open on-device runtimes like llama.cpp, MLC, and Core ML, which collectively carry tens of thousands of combined GitHub stars. Today they're forced to choose between Google's Android-only, Alpha-stage Gemini Nano SDK, or a fully cloud-dependent design with no middle ground.

**Mechanism**: Split Stack collapses what's currently either a from-scratch research reimplementation or single-vendor Alpha SDK lock-in into a drop-in, swappable-backend library. A developer declares sensitivity and latency requirements once, per capability, and the framework handles routing and loop safety the same way whether the on-device model underneath is a llama.cpp GGUF file or an Apple Core ML model.

**Measure**: (1) end-to-end latency reduction against a cloud-only baseline across a fixed set of representative mobile-agent tasks, targeting a Foundry-Local-style quality/latency tradeoff curve built entirely on open components; (2) the percentage of task steps the framework's policy routes to the tier a human reviewer would independently choose, measured on a labeled task-step dataset; (3) adoption across more than one on-device runtime within six months of release — the real test of whether "model-agnostic" holds up outside the reference implementation.

## Why Now

Google just shipped the first real guardrail primitive for this exact pattern — proof the industry is actively building toward it, not just discussing it. At the same time, three independent arXiv papers converged on the same architecture inside the same few months. That's the signature of a pattern that has crossed from "interesting idea" to "being built piecemeal by multiple parties," with nobody yet occupying the shared, cross-vendor implementation that all of them are implicitly reaching for.

## Try It

No companion skill has been written for this idea yet — it's tagged `Format: BOTH` in the idea file, but the runtime framework itself is the priority; a design-aid skill (scoring a developer's planned agent capabilities against a privacy/latency rubric and drafting a starter tier-assignment policy) is the next step once the reference implementation exists.

## The Honest Risks

Before building this, it's worth checking whether Stanford Hazy Research's OpenJarvis/Minions lineage already ships something closer to a usable, documented splitting framework than research code — if so, the right move is to fork or extend it, not rebuild it from scratch. There's also a real possibility that Google graduates Gemini Nano's agentic workflows out of Alpha with cross-platform ambitions, which would narrow this framework's differentiated audience down to non-Android platforms fast. And the hardest problem isn't architectural at all: the right sensitivity/latency split is task- and device-specific, and a one-size-fits-all rubric risks being just as unreliable as a developer's own ad hoc guess — which would quietly undermine the framework's whole value proposition. The Microsoft Foundry Local numbers are a reminder of the real tradeoff lurking underneath all of this: on-device routing buys latency, but it can cost quality, and a framework that only reports the latency win without an honest quality-regression measure isn't reporting an improvement — it's reporting half of one.

---

Surfaced from `research/2026-12-15-small-local-models.md`, pattern `P8`.
