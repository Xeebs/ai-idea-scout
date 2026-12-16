# Split Stack: A Model-Agnostic Tiered On-Device/Cloud Agent Architecture Framework

- **Status**: PUBLISHED (promoted cycle 462 — evidence density: ≥2 independent threads/sources within the digest converging on the same tiered on-device/cloud split; published cycle 485)
- **Date**: 2026-12-15
- **Topic**: Small & local models
- **Source**: research/2026-12-15-small-local-models.md · P8
- **Maturity verdict**: PARTIAL — multiple research papers propose exactly this tiered split (arXiv 2606.02862 "Tiered Embedded Agent Architecture"; arXiv 2604.13757 "Tri-Spirit," simulation-only, 75.6% latency reduction vs. cloud-only; HERA arXiv 2504.00434) plus one closer-to-real framework, Stanford Hazy Research's OpenJarvis/Minions lineage, and a Microsoft Foundry Local case study (hybrid setup raised quality 92.39→95.63/100 but latency rose 63s→93s). None is a cross-vendor, model-agnostic, production-ready open-source framework — it's research code, one vendor's Alpha SDK (Gemini Nano's `maxTurns`), and a single case-study blog post.
- **Format**: BOTH
- **Data Sources**: CONNECTED — wraps the app's own existing on-device model runtime (any locally-served GGUF/MLC/Core ML model, already mature and widely used) and the app's own existing cloud model API calls; no third-party connector is needed since it operates on the application's own live request pipeline, the same pattern the no-leak-failclosed-privacy-router idea already in this index uses for its single-request privacy router.

## The Gap
A 2026 arXiv paper proposes exactly this tiered split (privacy/latency-sensitive tasks on-device, higher-level reasoning in the cloud), and Google's ML Kit GenAI docs for Gemini Nano agentic workflows already ship a concrete guardrail for it — a `maxTurns` cap (default 10, Alpha status) that bounds runaway on-device agent loops. But the architectural split itself is proposed only in research papers and partially implemented inside one vendor's Alpha-stage, Android-only SDK — no cross-vendor, model-agnostic reference implementation exists for developers who aren't building exclusively on Gemini Nano.

## The Project
A pluggable framework that lets an agent's capabilities be declared, per capability, as on-device (privacy- or latency-sensitive steps: contact lookups, calendar reads, device control) or cloud (complex planning, open-domain reasoning, web-scale knowledge), routing each step through whichever backend adapter is configured. It ships with two reference backend adapters (a local runtime adapter for llama.cpp/MLC-class on-device models, and a generic cloud-API adapter) and a portable loop-termination safety cap — a cross-vendor equivalent of Gemini Nano's `maxTurns` — so an on-device agent loop can't run away regardless of which vendor's model is behind it.

Core components: a declarative per-capability policy schema (on-device/cloud/either, with a sensitivity and latency-budget tag), two swappable backend adapters as a reference implementation, and a portable step-count/time-budget guardrail enforced identically across both tiers.

## Tangible Impact
**Population**: Indie and small-team mobile/desktop developers building personal AI-assistant features (task management, personal note search, on-device automations) who want the privacy and latency benefits of on-device models for routine steps but need cloud-scale reasoning for complex planning — today forced to choose between Google's Android-only, Alpha-stage Gemini Nano SDK or a fully cloud-dependent design with no in-between. The realistic early-adopter pool anchors to developers already building on open on-device runtimes (llama.cpp, MLC, Core ML collectively carry tens of thousands of combined GitHub stars).
**Mechanism**: The framework collapses what's currently either a from-scratch research reimplementation or single-vendor Alpha SDK lock-in into a drop-in, swappable-backend library — a developer declares which steps are sensitive/latency-bound once, and the framework handles routing and loop safety identically whether the on-device model is a llama.cpp GGUF or an Apple Core ML model.
**Measure**: (1) end-to-end latency reduction vs. a cloud-only baseline on a fixed set of representative mobile-agent tasks, aiming to reproduce a Foundry-Local-style quality/latency tradeoff curve on fully open components; (2) percentage of task steps the framework's policy routes to the tier a human reviewer would independently pick, on a labeled task-step dataset; (3) number of independent apps adopting the framework across more than one on-device runtime (proving real portability) within 6 months of release.

## Why Now
Google's Gemini Nano agentic workflows just shipped the first real guardrail primitive for this exact pattern (`maxTurns`, Alpha) proving the industry is actively building toward it, while three independent 2026 arXiv papers propose the same tiered architecture in the same window — the pattern has moved from "interesting idea" to "being built piecemeal by multiple parties" with no shared, cross-vendor implementation yet to converge on.

## Skill Angle
Given a plain-language description of an agent's planned capabilities or task steps, a companion skill scores each step against a privacy/latency-sensitivity rubric derived from the framework's own policy schema, and drafts a starter tier-assignment policy config plus a recommended loop-termination cap — giving a developer a concrete starting architecture instead of designing the on-device/cloud split from scratch. This is a design aid distinct from the runtime framework itself, which is the actual routing and execution infrastructure that runs in production.

## MVP Sketch
3-4 weeks, 1-2 people: a Python/TypeScript library wrapping two pluggable backends (a local-runtime adapter for llama.cpp first, a generic cloud-API adapter), with a declarative per-capability policy file and a portable max-step-count/time-budget safety cap modeled on Gemini Nano's `maxTurns`. Validate by reconstructing a comparable 10-15 task mobile-agent test set (informed by the arXiv papers' described task categories) and measuring latency/quality against both a cloud-only and an on-device-only baseline, aiming to reproduce a Foundry-Local-style tradeoff curve on fully open components.

## Risks & Open Questions
- The strongest reason this might already be solved: the gap-analyst's notes describe Stanford Hazy Research's OpenJarvis/Minions lineage as "closer to real" than the research papers — if it already ships a usable, documented splitting framework rather than research code, this idea should fork/extend it rather than rebuild it; needs a direct check before build.
- Google could graduate Gemini Nano's agentic workflows out of Alpha with cross-platform ambitions of its own, narrowing this framework's differentiated audience to non-Android platforms.
- The right sensitivity/latency split is task- and device-specific; a one-size-fits-all rubric risks being as unreliable as a developer's own ad hoc guess, undermining the framework's core value proposition.
- Latency gains from on-device routing can be offset by weaker small-model quality on the routed steps, per the Microsoft Foundry Local case study's own measured quality/latency tradeoff — the framework needs an honest quality-regression measure, not just a latency win, to avoid shipping a false improvement.
