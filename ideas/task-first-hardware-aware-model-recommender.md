# Right Fit: A Task-First, Hardware-Aware Local Model Recommender

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Small & local models
- **Source**: research/2026-12-23-small-local-models.md · P7
- **Maturity verdict**: OPEN — GitHub search for "hardware aware model selector llm" and "llm model recommender ram constraint" returned zero repos; WebSearch for a task-first, hardware-aware model-picker tool returned only manually-curated SEO-style blog tables listing which models fit which RAM tiers, not a queryable tool.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the Hugging Face Hub API (mature, widely used) to pull model size/architecture/quantization metadata for candidate models, plus a local hardware-detection routine reading the user's own device's available RAM/CPU/GPU specs directly (a local capability, not a third-party API) to match candidates against the user's actual machine rather than a self-reported spec.

## The Gap
An aggregator digest of r/LocalLLaMA describes a user asking for "a compact LLM for bookmark tagging on low-RAM systems," and a separate post runs Gemma 4 e4b on a Raspberry Pi 5 (8GB). A separate arXiv paper on education access in underdeveloped regions independently confirms the same hardware ceiling from a different use case: above 4B parameters, "very few model-device combinations maintain a generation speed above 10 tokens per second" on comparable hardware. Nobody has built a tool that takes a task and a device and returns a recommendation — people hand-assemble model + quant + runtime per device, guided only by static blog comparison tables.

## The Project
A tool that takes a plain-language task description and the user's actual device specs (detected locally, not guessed) and returns a ranked, benchmarked shortlist of model + quantization + runtime combinations likely to work — turning the current trial-and-error (download, try, fail, try a smaller quant) into one informed first attempt. It is grounded in a small, honestly-scoped benchmark corpus the project runs and grows itself, rather than repackaging vendor-claimed specs.

Components: a local hardware-detection routine, a candidate-model filter against Hugging Face Hub metadata, a benchmark corpus (tokens/sec and a basic task-accuracy check across a handful of representative device tiers), and a ranking/recommendation report with expected performance and a one-line rationale per candidate.

## Tangible Impact
**Population**: Hobbyists and resource-constrained builders deploying a narrow-task local model on genuinely low-RAM/edge hardware — Raspberry Pi-class boards, older or budget laptops, phones — the same population visible in the digest's cited r/LocalLLaMA bookmark-tagging request and Gemma-on-Raspberry-Pi post, plus education-access deployments in low-resource regions where a wrong model/quant pick wastes scarce setup time and real deployment budget.
**Mechanism**: Today this population hand-assembles a model+quantization+runtime choice from scattered blog comparison tables and trial-and-error — the exact gap the cited r/LocalLLaMA bookmark-tagging request shows someone asking for help with instead of finding a tool. A tool that detects the actual device and matches it against a real benchmark corpus turns multi-attempt trial-and-error into one informed first try.
**Measure**: (1) percentage of the tool's top recommendation that actually meets a defined usability bar — runs, produces acceptable task accuracy, sustains a minimum tokens/sec — on first try across a test panel of real low-RAM devices, vs. a baseline of users picking from blog tables alone; (2) median number of download/try/fail cycles avoided per user, self-reported via a short in-tool survey; (3) coverage — number of distinct task-type/device-tier combinations the tool can confidently recommend for, tracked as the benchmark corpus grows.

## Why Now
Sub-4B models are now good enough for many narrow tasks, and low-RAM/edge deployment (Raspberry Pi 5, budget phones) is common enough that "which model fits my device" is recurring across both hobbyist (r/LocalLLaMA) and higher-stakes (education-access) contexts simultaneously, while the only existing resources are static blog tables nobody has turned into a queryable, benchmarked tool.

## Skill Angle
Given a one-line task description and the user's device specs — pasted, or auto-detected if run as a local script — a companion skill queries the project's own growing benchmark corpus and Hugging Face model metadata to return a ranked shortlist of 2-3 model+quantization+runtime combinations with expected tokens/sec and a one-line rationale. This is a one-time recommendation distinct from the project, which is the maintained benchmark database and detection tooling the skill's recommendation is grounded in.

## MVP Sketch
3-4 weeks, 1-2 people. A CLI that detects the local machine's RAM/CPU/GPU, takes a short task description, filters a seed set of 15-20 popular sub-4B models (pulled via the Hugging Face Hub API) by device fit, and recommends the best-fit combo based on a small benchmark corpus the team runs themselves across 3-4 representative device tiers (Raspberry Pi 5 8GB, a budget laptop, a mid-range phone). Validating experiment: have 5-10 real users recruited from r/LocalLLaMA run the tool against their actual hardware and self-report whether the top recommendation worked on the first try, compared against their prior experience picking from blog tables.

## Risks & Open Questions
- The strongest reason this might stay thin: benchmarking every model/quant/runtime combination against every real device tier doesn't scale cheaply — the MVP must scope to a small, honestly-labeled set of covered device tiers rather than imply universal coverage it can't back with real data.
- Task-accuracy fit is harder to benchmark generically than raw tokens/sec — a model that "runs fast" but fails the actual narrow task (the r/LocalLLaMA bookmark-tagging request's real concern) needs task-specific eval data the tool won't have for every possible narrow task a user might name.
- If Hugging Face or Ollama ship a first-party hardware-aware recommender, a natural feature extension for either, this project's differentiation narrows to whatever benchmark corpus and task-fit data it has that they don't.
- Self-reported or misdetected device specs on an unusual device (e.g., a Raspberry Pi variant) could produce a confidently wrong recommendation; the tool needs to clearly flag low-confidence detections rather than present false certainty.
- The r/LocalLLaMA and r/LocalLLaMA-aggregator evidence for this pattern is known only via secondary citation, not a directly-read original thread, per the digest's own thin-signal flag — worth re-verifying the original post before over-anchoring the MVP's scope on it.
