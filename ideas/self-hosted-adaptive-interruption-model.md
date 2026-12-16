# Free Turn: An Open-Weights, Fully Self-Hostable Adaptive Interruption Model for Voice Agents

- **Status**: PROPOSED
- **Date**: 2026-12-16
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-16-voice-multimodal-agents.md · P6
- **Maturity verdict**: PARTIAL — LiveKit's own `livekit-plugins-turn-detector` "v1-mini" model is open-weights and free to self-host, softening a pure OPEN read; but the full/adaptive model is metered even when self-hosted, no non-LiveKit open-weights adaptive-interruption model exists, and `open-cascade` still depends on LiveKit's room/turn layer. The specific gap — a fully free, vendor-independent adaptive interruption model — remains unclosed.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — at runtime the model consumes the live audio frame stream from the self-hosted voice pipeline itself (LiveKit Agents' or Pipecat's own frame pipeline), a mature substrate every self-hosted voice agent already runs on; no new external API needs to be built for inference. Training data is a one-time MANUAL curation step (the team assembles/licenses a conversational-audio training corpus), not a live connected source.

## The Gap
LiveKit's own docs, per a Community forum thread ("Roadmap for adaptive interruption handling in self-hosted LiveKit workers?"), state adaptive interruption mode "currently runs on LiveKit Cloud inference infrastructure" — a direct admission of the self-hosted gap, with a developer asking the roadmap question rather than finding an existing answer. This is structurally distinct from the general barge-in-classification pattern already covered elsewhere in this index: it's specifically about the self-hosting/cloud-dependency gap on an otherwise-existing capability.

## The Project
Train and release a genuinely free, vendor-independent, open-weights adaptive interruption/turn-detection model — learned, not a static-threshold VAD — that adapts to speaker pace, pauses, and backchannel patterns, runnable entirely offline on commodity hardware (CPU or a small GPU) with no usage metering, and usable from any framework via a small inference server exposing a simple "is this a real turn-end or a pause" API per audio-frame window.

Core loop: stream audio frames in → extract prosodic/pause features over a rolling window → a learned classifier (trained on diverse multilingual pause-pattern data, not a fixed silence threshold) predicts turn-end probability → emit a turn-end/continue signal any voice framework can consume.

Components: training pipeline (dataset curation + fine-tune, starting from LiveKit's own open v1-mini weights or a comparable small speech model); packaged CPU-friendly inference server with a documented framework-agnostic API; benchmark against LiveKit's metered adaptive mode and static VAD baselines on the same call set; LiveKit and Pipecat integration adapters.

## Tangible Impact
**Population**: self-hosting voice-agent developers and small, budget-constrained teams running LiveKit or Pipecat-based agents who explicitly cannot or will not pay LiveKit Cloud's metered adaptive-interruption usage — exactly the population behind the cited forum thread — an estimated hundreds to low thousands of active self-hosted voice-agent deployments, including hobbyists, students, and cost-sensitive startups in regions where per-minute cloud inference pricing is prohibitive.
**Mechanism**: gives this population adaptive (not just static-threshold) interruption handling with no per-minute metering and no cloud dependency, closing the exact gap LiveKit's own docs admit exists, removing a recurring cost line item and a vendor lock-in point.
**Measure**: turn-detection accuracy (false-interrupt and missed-interrupt rate) versus LiveKit's metered adaptive mode and plain VAD, on a shared held-out call set; monthly inference cost avoided for a reference deployment (e.g., 10,000 minutes/month) versus the metered alternative; adoption (stars, forks, integration PRs) as a proxy for actual self-hoster switching.

## Why Now
LiveKit's own open-weights v1-mini release establishes that a small, CPU-runnable turn-detection model is technically feasible today — this project extends that proof point to the adaptive/full-capability tier LiveKit still keeps metered, rather than requiring any new model capability.

## MVP Sketch
Fine-tune a small existing speech model — or extend LiveKit's own released v1-mini weights — on a modest curated set of permissively-licensed multi-speaker conversational audio with labeled turn-boundaries, wrap it in a CPU-friendly ONNX inference server, and benchmark it head-to-head against LiveKit's metered adaptive mode and plain VAD on 50-100 held-out calls. Stack: PyTorch for fine-tuning, ONNX Runtime for inference, a thin WebSocket/gRPC server, LiveKit's `livekit-plugins-turn-detector` interface as the integration target. Single experiment: does the fine-tuned open model's interrupt-accuracy come within an acceptable margin of LiveKit's metered mode, at zero per-minute cost?

## Risks & Open Questions
- LiveKit may have a structural data advantage (proprietary training data, cloud-scale feedback loop) a small open project can't close, leaving this permanently "good enough, not great."
- Licensing suitable multilingual conversational training data is a real constraint; results may be strongest in English and weak elsewhere.
- LiveKit could respond by lowering the metered tier's price or open-sourcing more of it, shrinking the gap this project exists to close.
- Maintaining a model release (retraining as drift occurs, adding language support) requires ongoing commitment a one-small-team MVP doesn't guarantee.
