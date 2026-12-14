# The Real Number: A Barge-In-Gap SLO Layer for Voice Agent Observability

- **Status**: EXPLORING (promoted 2026-12-14 cycle 406: recurrence — the same gap, "barge-in-gap is the real metric, not end-to-end latency," independently resurfaced as P1 in the 2026-11-20 digest 24 days earlier, including the same named practitioner source (dev.to's "Marcus Chen"/realmarcuschen) making the identical 380ms-vs-280ms-class argument in both occurrences)
- **Date**: 2026-12-14
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-14-voice-multimodal-agents.md · P2
- **Maturity verdict**: PARTIAL (gap-analyst: several new, single-maintainer OSS eval harnesses — `Gjusev/voice-evals`, `AQIB-NAWAB/voice-eval-toolkit`, `BishBish123/voice-eval-lab`, `Simranbhagat/voxgate` — already track barge-in as a metric, but none show adoption or maintenance, and no major commercial platform — Cekura, Coval, Roark — surfaces barge-in-gap as a first-class, alertable SLO distinct from end-to-end latency)
- **Format**: PROJECT
- **Data Sources**: CONNECTED — ingests call-event telemetry (TTS-start/stop timestamps, STT partial-transcript timestamps, barge-in trigger events) via whatever the team already emits — a voice platform's own webhook/API (Vapi, Retell, LiveKit) or OpenTelemetry traces if already instrumented. These event sources already exist maturely per-vendor; this project's job is normalizing them into one computed metric and alert, not building a new connector.

## The Gap
Practitioners report that end-to-end response latency — the number every vendor dashboard surfaces (e.g., p50 680ms / p95 1,180ms cited for 2026 production deployments) — is the wrong thing to optimize. One developer measured a barge-in/interrupt gap of 380ms against a 280ms end-to-end p99 on the same system: the metric that predicts whether a call actually feels responsive is how fast the agent reacts to being interrupted, not how fast it answers when nobody interrupts. Commercial eval tools track latency and transcription accuracy but, per the gap-analyst's search, none treat barge-in-gap as a first-class, alertable number.

## The Project
A metric-and-alerting layer that computes barge-in-gap (time from detected interruption signal to audible TTS stop) as its own tracked distribution — p50/p95/p99, trended over time, alertable on regression — sitting alongside whatever end-to-end latency dashboard a team already has, not replacing it. It ingests the same event streams most voice platforms already emit (TTS state changes, VAD/barge-in triggers) and requires no model or pipeline change to adopt — just instrumentation of an existing signal nobody currently surfaces as its own SLO. A companion lightweight synthetic-caller harness lets teams generate barge-in events on demand to validate the measurement before relying on live traffic.

## Tangible Impact
**Population**: The engineering/ops teams operating production voice agents across the roughly $3.5–5B 2026 AI voice agent market (Grand View Research, Meticulous Research) — specifically the subset (per the digest's own evidence, a recurring complaint shape across multiple independent dev.to posts) who have already discovered their end-to-end latency dashboard is lying to them about call quality and are currently flying blind on the metric that actually predicts a bad call.
**Mechanism**: Surfacing barge-in-gap as its own trended, alertable metric lets a team catch a regression (a code change, a model swap, a provider update) that degrades interrupt responsiveness while end-to-end latency stays flat or even improves — closing exactly the blind spot the cited 380ms-vs-280ms mismatch demonstrates.
**Measure**: (1) correlation between barge-in-gap spikes and downstream signals that already exist — call abandonment rate, negative post-call sentiment, human-escalation rate; (2) number of real regressions caught by a barge-in-gap alert that an end-to-end-latency-only dashboard missed, over a 90-day pilot; (3) time-to-detect a deliberately injected regression in a staging environment, with vs. without the metric.

## Why Now
Barge-in has become table-stakes UX for 2026 voice agents (the digest's own P1/P3 evidence), so the gap between "latency looks fine" and "the call felt bad" is now a recurring, named complaint rather than a theoretical concern — and the raw event data needed (TTS state, VAD triggers) is already emitted by every mainstream voice framework, so this is an instrumentation problem, not a research one.

## MVP Sketch
A small ingestion library (Python) that subscribes to a Pipecat or LiveKit Agents pipeline's existing TTS-state and interrupt events, computes barge-in-gap per turn, and exports it as a Prometheus metric alongside a synthetic-caller script that injects 50 scripted mid-sentence interruptions to validate the number is being computed correctly. The validating experiment: run the same test suite before and after a deliberately-introduced regression (e.g., adding 300ms of unnecessary buffering) and confirm the metric flags it while a standard end-to-end p95 dashboard does not.

## Risks & Open Questions
- "Barge-in-gap" needs a precise, implementation-agnostic definition (from which event to which event) that holds across frameworks with different internal timestamp semantics — getting this wrong would make the metric itself untrustworthy.
- Correlating the metric against real call-abandonment data requires access to a team's own downstream outcomes, which a self-serve open-source tool can't validate on its own — the strongest version of this idea needs at least one design partner with real traffic.
- It's plausible a major vendor ships this as a native dashboard feature before this gets traction, given how clearly the gap is named in public vendor-adjacent writing already.
- Risks being perceived as "yet another voice-agent observability tool" in an already crowded space unless it's positioned narrowly around this one specific, underserved metric.
