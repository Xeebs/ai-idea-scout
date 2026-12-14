# Hindsight: An On-Device Continual-Personalization SDK for Small Local Models

- **Status**: EXPLORING
- **Date**: 2026-12-14
- **Topic**: Small & local models
- **Source**: research/2026-12-14-small-local-models.md · P6
- **Maturity verdict**: OPEN — two NeurIPS 2026 listings ("Continual On-Device Personalization of Small Language Models from Hindsight" and "Synapse") describe the technique with device-verified persistence, but genuine multi-channel search (GitHub, arXiv-ID search, web) found zero released code or shipped product — this has stayed academic for years with no crossover into a usable feature.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — the host app's own first-party interaction telemetry (accept/reject/edit signals on the embedded model's suggestions), captured via SDK instrumentation hooks integrated into the host app at build time. Nothing leaves the device and no third-party API is involved; this connector doesn't exist as a reusable SDK today (that absence is the gap this idea closes), but it reads data the host app already generates natively rather than asking a user to paste anything.

## The Gap

Two independent NeurIPS 2026 listings describe the same core technique — a small on-device model self-distilling from later user feedback (hindsight), outperforming in-context learning, RAG, and reward-based baselines, with one explicitly verifying persistence after a physical-device app restart. A second listing ("Synapse") stores user-specific conventions in scope-gated low-rank adapters around a frozen backbone specifically to avoid catastrophic forgetting. Despite this, the gap-analyst's GitHub search on both papers' titles and arXiv IDs returned zero repositories, and web search found only more research (a third NeurIPS 2026 paper, a June 2026 arXiv paper on LoRA-personalization instability, a Gartner abstract naming the trend without an example) — no shipped SDK or app feature anywhere.

## The Project

A mobile SDK (targeting iOS's on-device Foundation Models framework and Android's equivalent on-device small-model APIs, both of which already ship a small local LLM to the OS per the same digest's P7 evidence) that lets a host app wrap its embedded model in a continual-personalization layer. The SDK captures the host app's own accept/reject/edit signals on model suggestions, periodically runs a lightweight self-distillation-from-hindsight step to update a per-user LoRA adapter, and persists that adapter to local on-device storage so the personalization survives app restarts — without a training-data round trip to any server. A scope-gated adapter design (per the Synapse approach) and a periodic replay check against a small fixed benchmark are built in specifically to catch and prevent catastrophic forgetting before it degrades the base model's general competence.

Core components: an instrumentation API for the host app to log implicit feedback events, a scheduled on-device distillation job (sized to fit a background-task compute/battery budget), a versioned local adapter store, and a forgetting-detection check that runs a small frozen benchmark after each update and rolls back if general accuracy drops.

## Tangible Impact

**Population**: Indie and small-team mobile developers building local-first writing-assist, note-taking, and keyboard-style apps on top of on-device small-model frameworks (a population plausibly in the thousands, given Apple's on-device Foundation Models framework already ships a 3B on-device LLM to every iOS 26/macOS app per this same digest's P7, and Android ships an equivalent on-device small-model API) — and, through them, the end users of those apps who today re-correct the same autocomplete, phrasing, or formatting mistake in every session because the embedded model has no memory of prior corrections.
**Mechanism**: Without this SDK, an app developer who wants their embedded model to learn a user's habits must either build a bespoke on-device fine-tuning pipeline from scratch (research-stage, as the evidence shows) or send interaction data to a server for retraining, defeating the privacy/latency reason they chose an on-device model in the first place. The SDK gives them the continual-personalization capability as a drop-in layer, so end users see a measurably declining rate of repeated corrections the longer they use the app.
**Measure**: (1) reduction in the repeat-correction rate for the same mistake type over a fixed usage window (e.g., 7 days) compared to a non-personalizing baseline build of the same app; (2) "flip rate" / accuracy on a small fixed general-competence benchmark (e.g., a TriviaQA/GSM8K-style held-out set, mirroring the Synapse paper's own metric) staying flat across updates, proving no catastrophic forgetting; (3) on-device compute/battery cost per personalization update, to confirm it fits a realistic background-task budget.

## Why Now

Both major mobile OSes now ship a small local LLM to every app by default (Apple's on-device Foundation Models framework, Android's on-device AICore/Gemini Nano path), LoRA-based adapter techniques are mature and cheap enough to run on consumer phone hardware today, and the NeurIPS 2026 research already demonstrates the core self-distillation-from-hindsight technique works and persists on a physical device — the only missing piece is packaging it as something a third-party app developer can actually integrate, which requires no new model capability, only engineering.

## MVP Sketch

Scope: an iOS SDK (Swift, built against the on-device Foundation Models framework) supporting one concrete host-app scenario — a text-suggestion/autocomplete feature — with accept/reject/edit event capture, a nightly on-device self-distillation job updating a LoRA adapter, and a small fixed held-out benchmark run after each update with automatic rollback on regression. Stack: Swift, Core ML/on-device Foundation Models APIs, a small LoRA training routine sized for phone hardware. The validating experiment: have a small group of real users use a demo note-taking app for two weeks, and measure whether their repeat-correction rate on recurring phrasing/vocabulary choices actually declines versus a control build of the same app with personalization disabled.

## Risks & Open Questions

- The strongest reason this might be premature: both source papers are 2026 conference listings, not yet peer-reviewed-and-replicated long-term; the MVP should treat the underlying self-distillation technique as not fully de-risked and budget time to reproduce its core claim before building the full SDK around it.
- On-device training compute/battery budgets are tight; if a usable personalization update costs more than a background task budget allows on mainstream phone hardware, the MVP's core hypothesis fails and the idea should be shelved, not scaled down further.
- Apple/Google could ship this as a first-party OS feature before a third-party SDK gets traction, given both already own the on-device model layer — this is a real platform-risk, not a hypothetical.
- Catastrophic forgetting mitigation (scope-gating, replay) is the least proven part of the pattern; the MVP's rollback-on-regression check is a safety net, not a guarantee the adapter stays useful over months of continual updates.
