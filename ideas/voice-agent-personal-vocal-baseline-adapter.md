# Match My Pace: A Per-Caller Vocal-Baseline Adapter for Voice Agents

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-23-voice-multimodal-agents.md · P6
- **Maturity verdict**: PARTIAL — `ferni-ai/voiceai#5945` ships a real, narrow implementation (a rolling per-user personal vocal baseline wired into the live call path, behind an off-by-default flag `PERSONAL_VOCAL_BASELINE`), but it's unevaluated and experimental. WebSearch found speaker-adaptive and zero-shot prosody-transfer research papers, and a 2024 prosody-manipulation survey that explicitly lists "personalized TTS that adapts to individual speaking styles" as a future research direction, not solved or adopted work. No mature, general technique exists.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — reads the caller's live speech via the voice agent's existing telephony/SIP integration (e.g., Twilio Voice or a LiveKit-based stack, both mature today); the rolling baseline is built and updated from that live audio stream, not from anything pasted or uploaded.

## The Gap
`ferni-ai/voiceai`'s December PR extends its live `AudioProsodySubtextTracker` with a rolling per-caller personal vocal baseline, adapting the agent's own delivery to the specific person on the line — but it ships off-by-default and unevaluated, and nothing else in the public record implements live per-caller prosody/pacing adaptation in a telephony setting. A 2024 academic survey names this exact capability as still-future work, not something any shipped product has delivered.

## The Project
A reusable middleware layer that infers a rolling per-caller vocal baseline — speaking rate, pause length, pitch range, and articulation clarity — from the first few turns of a call, and feeds it into the voice agent's own TTS delivery: slowing down and adding pause buffer for a caller whose speech suggests they need more processing time, breaking replies into shorter chunks with more explicit confirmations for a caller whose pattern suggests difficulty keeping up with fast or dense speech. This is distinct from affect-conditioned response engines (which react to a caller's detected emotional state); this adapts to how a specific caller naturally communicates, for comprehension, not mood-matching.

Components: a per-call feature extractor running on streaming STT output (rate, pause, pitch-range estimation); a rolling-update baseline model that refines its estimate turn-by-turn rather than freezing after one measurement; and a TTS-delivery adapter exposing a simple rate/pause/chunking API the response layer calls each turn.

## Tangible Impact
**Population**: older adults and people with mild-to-moderate hearing loss or processing-speed-affecting conditions who interact with voice-AI customer-service, IVR, or telehealth lines — roughly 37.5 million U.S. adults report some trouble hearing (CDC/NIDCD estimate), a population that skews toward older callers who disproportionately rely on phone channels rather than apps.
**Mechanism**: an agent that slows its pace, shortens its turns, and leaves longer pause buffers for a caller who needs that extra time reduces mid-call "can you repeat that / slower please" requests and barge-in-driven misunderstanding, without requiring the caller to disclose a disability or manually ask for accommodation.
**Measure**: rate of repeat/slow-down requests per call versus a non-adaptive baseline agent; task completion rate and call duration for the oldest-caller cohort; caller-reported ease-of-understanding score on a labeled call set with simulated slow/fast/clear/unclear speakers.

## Why Now
`ferni-ai/voiceai`'s December PR proves the plumbing — extending a live prosody tracker with a rolling per-user baseline wired into the real call path — is achievable today with current streaming STT/TTS stacks; no vendor has generalized it beyond one internal, off-by-default flag, leaving the field genuinely open for a reusable, evaluated version.

## MVP Sketch
Build a framework-agnostic sidecar sitting on an existing voice-agent stack's STT output: estimate speaking-rate/pause/pitch-range features from a caller's first 2-3 turns, derive a target pacing profile, and update it as the call continues; expose a simple API the TTS layer calls to adjust rate, pause length, and sentence chunking per response. Validate on a recorded call set with simulated slow/fast/clear/unclear speakers, scoring whether adapted responses reduce a rater panel's "did this caller sound like they struggled to keep up" score versus a non-adaptive baseline. Target: 3 weeks for two people.

## Risks & Open Questions
- A baseline inferred from only 2-3 early turns may be noisy, especially over degraded phone audio, and needs a genuinely rolling update rather than a one-shot measurement.
- A caller whose own pace shifts mid-call (nervous at first, relaxed later) could get served a stale profile if the update window is too slow.
- Miscalibrated adaptation risks reading as patronizing rather than helpful — the MVP's evaluation should explicitly score for that failure mode, not just speed/accuracy.
- `ferni-ai/voiceai`'s own team shipping this off-by-default suggests even the originating team isn't confident it's ready; any build should track their eventual public results rather than duplicate blind.
