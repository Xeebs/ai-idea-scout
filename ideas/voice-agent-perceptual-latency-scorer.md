# Felt Latency: A Perceptual Responsiveness Scoring Layer for Voice Agents

- **Status**: PUBLISHED (promoted 2026-12-16 cycle 478: evidence density — ≥2 independent threads, r/AI_Agents-style thread via aiweekly.co, Deepgram's "pauses read as hesitation" piece, and two independent dev.to posts all converging on "p99 hides felt latency"; published cycle 503)
- **Date**: 2026-12-16
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-16-voice-multimodal-agents.md · P1
- **Maturity verdict**: PARTIAL — real but narrow implementations exist (`signalwire/latency_checker`, a `vox-bench` CLI, Telnyx's per-turn perceived-latency display, Deepgram's stage-attributed LatencyReport), but none scores prosody/filler/silence-patterning the way felt responsiveness actually works; they measure timing intervals, not felt conversational quality.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — the voice platform's own call-recording and stage-timing telemetry (LiveKit Egress audio/video recording plus LiveKit Agents' per-stage timing events, or Twilio Voice Insights' call-quality API, or Deepgram's Voice Agent API stage timestamps). These recording/telemetry APIs already exist and are mature; this project adds the perceptual-scoring model on top — no new connector needs to be built from scratch.

## The Gap
A third-party summary cites a voice agent with 280ms p99 "feeling" slower than a competitor's 450ms; a Deepgram piece ("voice-ai-latency-why-pauses-read-as-hesitation") and multiple dev.to posts ("your-voice-agent-has-300ms-before-users-bail") independently converge on "averages hide the tail, and the tail isn't even what users feel." ElevenLabs' own 75ms model-inference figure is explicitly called out as not end-to-end felt latency. Every source frames this as a known tooling gap — teams build ad hoc per-vendor dashboards, not a shared perceptual-scoring layer.

## The Project
A scoring pipeline that ingests per-turn call audio plus existing stage-timing metadata and computes a "felt latency" score combining turn-taking gap length, filler/backchannel presence, prosodic deceleration cues, and silence micro-patterning, calibrated against a small human-labeled "did this feel slow" benchmark set. The output flags turns where raw timing looks fine but the felt score is bad (or vice versa), redirecting engineering effort toward the stages that actually move perceived responsiveness instead of shaving milliseconds off a stage nobody notices.

Core loop: ingest recording + stage timestamps (ASR start/end, LLM TTFT, TTS start, audio-out start) → extract audio features (gap length, fillers, pitch/energy decay, silence clustering) → score against a calibration model tuned on labeled data → emit per-turn score plus a correlation report against raw p50/p99.

Components: audio feature extractor; stage-timing correlator; calibration model; dashboard/report generator; optional real-time scoring mode.

## Tangible Impact
**Population**: engineering teams at the hundreds of companies building production voice agents on platforms like Twilio, LiveKit, Retell, Vapi, and Ultravox who are currently optimizing against p50/p99 dashboards that don't track perceived quality — and, downstream, the callers who experience hesitation or dead air even when those dashboards look green.
**Mechanism**: replaces a misleading timing-only metric with a calibrated felt-latency score, so optimization effort targets turns/stages that actually move perceived responsiveness (eliminating silence clustering, adding filler speech) instead of an inference stage shaving milliseconds that never registers to the caller.
**Measure**: correlation between the tool's felt-latency score and blind human raters' "did this feel slow" judgment on held-out calls; reduction in caller-reported "felt slow/awkward" complaints after a team acts on flagged turns versus a p99-only optimization pass; share of "feels slow despite low p99" flagged turns engineering teams actually act on.

## Why Now
The last 30 days surfaced independent convergence — an aiweekly.co-reported anecdote, Deepgram's own analysis, and multiple dev.to posts — that percentile metrics hide what actually reads as hesitation, with vendor numbers (ElevenLabs' 75ms) explicitly called out as not end-to-end felt latency. This is a currently ad-hoc, per-vendor-dashboard gap ripe for a shared tool.

## MVP Sketch
Batch-analyze a set of recorded calls (via LiveKit Egress exports or user-uploaded WAV+timing-JSON): extract gap/filler/silence features with existing open libraries (webrtcvad, parselmouth for prosody), build a small weighted heuristic score, and validate against ~30 human-labeled call clips ("did this feel slow? 1-5"). Single experiment: does the heuristic score correlate better with human ratings than raw p99 on the same calls?

## Risks & Open Questions
- Felt latency may be too individually variable (caller, language, culture) to calibrate reliably at scale.
- Properly-computed p95 end-to-end latency (see this repo's own "True P95" idea) may already predict perception well, shrinking this layer's unique value.
- A credible human-labeled "felt slow" dataset is itself costly to build; without it the score lacks the calibration rigor that differentiates it from the point tools already found.
- Prosody feature extraction likely needs language/dialect-specific tuning, limiting cross-language generalization at MVP.
