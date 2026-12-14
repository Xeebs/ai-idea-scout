# No Echo Twice: A Provider-Agnostic Reconciliation Layer for Dueling Voice-Agent Interrupt Detectors

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-14-voice-multimodal-agents.md · P1
- **Maturity verdict**: PARTIAL (gap-analyst: GitHub/web search found only narrow, single-vendor fixes — `attenlabs/saa-sdk`'s self-echo detection, a LiveKit-internal race-flag patch, several low-star hackathon repos — no general-purpose, provider-agnostic layer that arbitrates between a provider's native barge-in detector and a developer's own custom interruption handler running at the same time)
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the live event stream a voice-agent framework already exposes (TTS playback state, native barge-in/VAD events, custom interrupt signals) via Pipecat's pipeline hooks or LiveKit Agents' event bus — both mature, actively-maintained open-source frameworks today. No new third-party API needs to be built; this project is a library that plugs into existing, documented event hooks.

## The Gap
Developers who add their own interruption logic on top of a voice platform's built-in barge-in detection hit a specific, reproducible failure: the two systems race. The agent's stale TTS buffer keeps finishing an old sentence while a new response starts, producing overlapping or double audio — a dev.to post on Vapi describes this exact production failure mode, and a related Vaiu post describes the agent mistaking its own echo for the caller and cutting itself off mid-word. Every vendor's own docs frame barge-in as "pick one implementation," never "handle two that might both fire."

## The Project
A small, framework-agnostic reconciliation middleware that sits between a voice agent's audio I/O and its dialogue manager. It owns a single source of truth for "is the agent currently speaking, and from which buffer" and exposes one `interrupt()` call that both the vendor's native barge-in callback and any custom handler must route through — instead of each independently calling "stop and generate." The layer debounces near-simultaneous signals, flushes the correct stale buffer exactly once, and emits a structured event log of which detector fired, in what order, and what it decided, so a team can see why an overlap happened instead of just that it did. Ships as drop-in adapters for Pipecat and LiveKit Agents first, since both already expose the hooks needed.

## Tangible Impact
**Population**: Engineering teams building production voice agents on the frameworks (Vapi, LiveKit Agents, Pipecat-based stacks) that make adding custom interrupt logic on top of native barge-in easy and common — a population sized by the AI voice agent market itself, which Grand View Research puts at roughly $3.5–5B in 2026 (Grand View Research, Meticulous Research), implying thousands of teams actively shipping voice agents this would reach.
**Mechanism**: Removing the double-audio/self-interruption glitch directly improves perceived call quality for every caller who hits a barge-in moment — a known trust-breaker ("the bot sounds broken") that the cited dev.to posts describe as a recurring production incident, not an edge case.
**Measure**: (1) rate of overlapping-audio/stale-buffer incidents per 1,000 calls, before vs. after adoption, measured from call recordings; (2) mean time-to-diagnose a reported "bot talked over itself" ticket using the layer's decision log vs. without it; (3) caller-reported confusion/negative-sentiment rate on calls containing a barge-in event.

## Why Now
Barge-in has become the default expectation for production voice agents in 2026 (per the digest's own P2/P3 evidence), so more teams than ever are layering custom interrupt logic on top of vendor defaults to tune it — which is exactly when this race condition surfaces. Pipecat and LiveKit Agents' hook APIs are mature enough today to build this without waiting on any vendor roadmap item.

## Skill Angle
A companion skill reviews a team's existing interrupt-handling code (and, if available, a call log/transcript showing a suspected double-audio incident) and diagnoses whether the codebase has two independent "stop and respond" paths that can both fire, then drafts the specific reconciliation fix (which call sites to route through a single owner) — a one-shot audit distinct from the runtime library itself, useful even for teams not ready to adopt the full middleware.

## MVP Sketch
A single-file Pipecat plugin: one `InterruptArbiter` object that both the native VAD-triggered barge-in callback and a sample custom "keyword interrupt" handler call into, with a debounce window and a buffer-flush-once guarantee. The validating experiment: reproduce the dev.to-described double-audio bug in a test harness without the arbiter, then show it's gone with it, across 50 scripted near-simultaneous interrupt scenarios.

## Risks & Open Questions
- Each framework's internal buffer/state model differs enough that "one adapter fits all" may understate the porting effort per framework.
- If a team's custom interrupt logic is tightly coupled to their own business rules, a generic arbiter might need per-team configuration beyond a drop-in default.
- It's possible some teams have already solved this informally with a mutex and never written it up — the evidence here is real incidents reported, not an absence of any private fix, so some discount to novelty is warranted.
- Needs validation against at least two frameworks (not just one) before the "provider-agnostic" claim is credible.
