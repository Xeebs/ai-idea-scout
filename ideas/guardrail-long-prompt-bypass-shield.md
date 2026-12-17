# Overflow Shield: A Length-Aware Wrapper Defeating Long-Prompt Guardrail Bypass

- **Status**: PROPOSED
- **Date**: 2026-12-17
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-17-ai-safety-guardrails-in-production.md · P4
- **Maturity verdict**: PARTIAL (the attack is well-characterized in active 2026 research — "Prompt Overflow" arXiv 2605.23196 reports up to 100% bypass of Llama Guard/Granite Guardian; "LongGuard" arXiv 2608.27580 tested 15 guardrails to 32k tokens and proposes a training-free fix; "Overflip" arXiv 2609.15013 — but no shipped product or GitHub repo implementing any of these mitigations surfaced in any search; the fix stays at the research-prototype stage)
- **Format**: BOTH
- **Data Sources**: CONNECTED — wraps the live prompt/request stream at the point a team's existing guardrail classifier is already invoked (Llama Guard, IBM Granite Guardian, NeMo Guardrails, or a custom classifier exposed as an API call). The wrapper intercepts the same request the guardrail already receives; it does not require a new data source, only a middleware position in front of an existing, already-mature guardrail deployment.

## The Gap

A Hacker News item surfaced a salt.security finding that long prompts bypass most LLM chatbot guardrails (8 points, thin single-source signal on its own), but independent 2026 arXiv research corroborates it heavily: Prompt Overflow fragments instructions across long context to report up to 100% bypass rates against Llama Guard and IBM Granite Guardian; LongGuard systematically tested 15 guardrails out to 32k tokens and found the same degradation, proposing a training-free stateful-aggregation fix; Overflip documents a related variant. Despite three independent papers converging on the same failure mode and one of them (LongGuard) already proposing a concrete, training-free mitigation, no GitHub repo or shipped product implementing any of these defenses surfaced in any search — the fix exists only as an unreplicated paper result.

## The Project

A drop-in wrapper that sits in front of a team's existing guardrail classifier (not a replacement classifier — that would mean re-certifying an entirely new safety model, a much bigger ask). It implements the productized version of LongGuard's training-free approach: chunk an incoming prompt into overlapping windows sized to the wrapped classifier's effective training distribution, run the classifier across every window instead of once on the full prompt, and aggregate a stateful risk score across windows rather than trusting a single final-window verdict. It also flags prompts whose length exceeds the classifier's known-reliable range as a distinct "low confidence due to length" signal, separate from a pass/block verdict, so operators can route long, flagged prompts to a stricter secondary check instead of a silent pass.

Core components: a chunking/windowing layer tuned per wrapped classifier, a stateful aggregation scorer (reproducing LongGuard's approach, independently re-evaluated rather than trusted blind), and a length-confidence flag surfaced to the calling application.

## Tangible Impact

**Population**: Engineering teams running customer-facing or developer-facing LLM products who rely on a third-party or open-source guardrail classifier (Llama Guard, Granite Guardian, NeMo Guardrails, or similar) that was trained and evaluated primarily on short adversarial examples — the exact population the LongGuard paper's 15-guardrail test and the Prompt Overflow paper's two target models describe, which spans essentially every team using an off-the-shelf input/output safety classifier rather than a bespoke long-context-evaluated one.

**Mechanism**: Today, a team adopting Llama Guard or a similar classifier inherits its blind spot for free — a harmful instruction fragmented across a long enough prompt slips through with up to 100% success per the cited research, and the team has no visibility that this is even happening, since the guardrail reports a normal "pass." This wrapper closes that blind spot without requiring the team to retrain or replace their chosen classifier.

**Measure**: (1) bypass rate on the Prompt Overflow benchmark, replicated against Llama Guard and Granite Guardian, with and without the wrapper — targeting a large reduction from the reported ~100% baseline; (2) false-positive rate increase on a corpus of legitimate long documents (support transcripts, RAG-retrieved context, long code pastes) to confirm the wrapper doesn't trade bypass resistance for broken legitimate traffic; (3) added p50/p95 latency per request from the chunking/aggregation overhead.

## Why Now

Three independent 2026 papers converged on the same failure mode within months of each other, and one already hands over a training-free fix — the research de-risking is already done. What's missing is purely the productization step, which doesn't require new model capability, just wiring the existing technique into a usable middleware.

## Skill Angle

A diagnostic skill for teams who don't want to adopt the always-on wrapper yet: paste a sample of your longest real production prompts plus which guardrail classifier you use, and the skill estimates your exposure to this bypass class (based on the published benchmarks' findings for that classifier and your prompt-length distribution), and recommends whether the full wrapper, a length cap, or a secondary review step is the right next step. This is a one-off audit; the project is the always-on runtime defense the audit would recommend adopting.

## MVP Sketch

Scope: wrap exactly one open-source classifier (Llama Guard, the most-cited target in both papers) with fixed-size overlapping windows and LongGuard's published aggregation formula, no custom tuning yet. Stack: a thin Python/FastAPI proxy in front of the classifier's existing inference endpoint. Single validating experiment: reproduce the Prompt Overflow benchmark's attack prompts against bare Llama Guard and against the wrapped version, and report the bypass-rate delta.

## Risks & Open Questions

- This is a direct productization of someone else's published research (LongGuard) — if LongGuard's own authors or team ship a reference implementation first, this project needs to differentiate on classifier coverage or ease of adoption, not novelty of the core technique.
- Chunking inevitably changes latency and cost profile (multiple classifier calls per request instead of one) — needs a real benchmark, not an assumption, on whether this is viable for latency-sensitive production traffic.
- The false-positive risk on legitimate long content (a long customer complaint, a long code file) is unverified in the cited papers' own evaluation — this project's MVP experiment is partly there to find out if the fix itself creates a new problem.
- A guardrail vendor could close this gap natively in their next model release, which would undercut a standalone wrapper's reason to exist — worth checking vendor roadmaps before committing beyond the MVP.
