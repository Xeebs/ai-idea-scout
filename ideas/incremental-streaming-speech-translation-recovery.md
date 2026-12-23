# Live Bridge: An Open Incremental Commit-and-Recover Engine for Streaming Speech-to-Speech Translation

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-23-voice-multimodal-agents.md · P2
- **Maturity verdict**: PARTIAL — the only working implementation of the specific "commit stable transcript early, translate incrementally, speak before the full translation lands, recover from wrong early guesses" pattern is a single opt-in feature flag in one open-source project (`fossasia/voxbento#1465`). GitHub search found research-grade wait-k-policy simultaneous-translation models (`zhaoyx239/S3-S2ST`, `sarthakraj2903/streaming-hindi-english-s2s`) confirming the research direction is active, but neither packages the correction/recovery mechanism as a reusable component — only voxbento ships that exact mechanism, and only as a single feature behind a flag.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — the engine processes live audio arriving over an existing, mature streaming telephony/video SDK (Twilio Media Streams or LiveKit, both production-grade and widely adopted today); there is no pasted-text mode, the entire input is a live caller's speech.

## The Gap
Live interpretation today is dominated by cascades that wait for a full sentence before translating and speaking it, producing several seconds of dead air per turn. `fossasia/voxbento`'s December PR proves a better pattern is implementable right now — commit stable portions of the transcript early, translate them incrementally with rolling source context, and start speaking translated phrases before the source sentence even finishes — but it ships as one opt-in flag in one project, with no evidence anywhere else of this exact commit-and-recover technique packaged as something another team could adopt.

## The Project
A framework-agnostic middleware library that sits between any streaming STT engine and any TTS engine, implementing a confidence-gated commit policy (based on transcript stability across a rolling window) that triggers incremental translation and immediate TTS playback of each committed chunk, plus a lightweight "soft correction" mechanism — a short, natural-sounding audible patch phrase — for the rare case a later chunk invalidates something already spoken, instead of dead silence or a jarring full restart.

Components: a stability-based commit detector sitting on top of streaming ASR output; an incremental, rolling-context translation step; a chunked TTS dispatcher that starts speaking before the sentence ends; and a correction-phrase generator plus an evaluation harness comparing this pipeline against a plain wait-for-full-sentence cascade on recorded bilingual conversation pairs.

## Tangible Impact
**Population**: the ~25.9 million U.S. residents with limited English proficiency (U.S. Census ACS estimate) who increasingly rely on video telehealth consultations, where a live human interpreter often isn't available on short notice and clinicians report that cascaded-translation dead air (5-10+ seconds per turn) breaks clinical rapport and risks patients disengaging mid-call.
**Mechanism**: cutting the per-turn dead-air gap down toward live-interpreter pacing, while a disciplined recovery mechanism (rather than silently speaking an uncertain guess as fact) prevents a wrong early guess from being mistaken for a confident translation, makes AI-mediated live interpretation usable for real clinical back-and-forth instead of only one-way informational playback.
**Measure**: median latency from end-of-speech to start-of-translated-audio versus a plain cascade baseline; rate of corrected/retracted translation chunks per 100 turns, and whether native-speaker listeners rate the recovery phrase as less disruptive than either silence-then-correct or no correction at all; patient-reported comprehension/comfort score on a recorded or simulated bilingual telehealth call set.

## Why Now
`fossasia/voxbento`'s December 2026 PR shows the full pattern is buildable today on top of existing streaming STT/MT/TTS components — no new model training required, only an architectural change in how commit/translate/speak timing is sequenced — and it's the first time this exact mechanism has shown up anywhere in the public record as working code rather than a research proposal.

## MVP Sketch
Build the middleware in Python or TypeScript, wiring an existing streaming STT (e.g., Deepgram or faster-whisper streaming mode) and an existing streaming MT+TTS pair behind the commit-and-recover policy described above; validate against voxbento's own described behavior and against a plain cascade baseline on a recorded bilingual conversation set, scoring latency and native-speaker-rated correction disruption. Target: 3-4 weeks for two people, with the commit-confidence tuning as the hardest remaining variable.

## Risks & Open Questions
- Committing early and correcting later could feel worse than simply waiting, if corrections are too frequent for a given language pair — the commit threshold likely needs per-language-pair tuning, not one global default.
- Building independently risks duplicating voxbento's own effort; contributing upstream or forking explicitly should be evaluated before a from-scratch build.
- Telehealth deployment adds HIPAA-grade privacy/compliance requirements on top of the core latency problem, which the MVP should scope around rather than solve fully.
- A jointly-trained end-to-end streaming S2S model (rather than a cascade with a clever commit policy) could eventually leapfrog this engineering approach, though none is available open-source today.
