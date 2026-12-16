# Overflow Breaker: A Circuit Breaker for the Context-Overflow-Loop Failure in Inter-Agent Messaging

- **Status**: PROPOSED
- **Date**: 2026-12-16
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-16-multi-agent-architectures.md · P4
- **Maturity verdict**: PARTIAL — the `swink-agent` Rust crate has an overflow-recovery routine (re-runs context transformers on a context-window rejection, one recovery attempt per turn, errors on a second overflow) and `loop-context` tracks overflow/stagnation/no-progress as distinct failure modes with escalation, but both are small, single-maintainer projects with no evidence of wide adoption. A direct search confirmed "no single standard framework that combines overflow detection, error-loop detection, and a circuit breaker" for the specific compounding failure named below.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — hooks the orchestration framework's own inter-agent message-passing surface (LangGraph channel writes, AutoGen's GroupChat message bus, CrewAI's task-output passing) to inspect each outgoing message before it's forwarded to the receiving agent. These message-passing hook points already exist maturely in each framework; the new build is the overflow-signature detector and breaker sitting on top of them. MANUAL (skill) — the user pastes the code/config for one inter-agent messaging point plus a sample of the overflow error message it has produced.

## The Gap
A framework-failure comparison piece (dev.to/crabtalk) names a specific, recurring failure cycle: an overflow/context-length error from one agent gets appended into the receiving agent's context as part of the conversation history, which then causes the *same* overflow again on the next turn, because the error message itself adds to the bloat it's complaining about — a self-perpetuating loop with no named mitigation in current frameworks. The source frames this explicitly as an absence, not merely a hard-to-use existing feature.

## The Project
A circuit-breaker middleware that watches the outgoing side of an inter-agent message channel for the specific overflow-error signature (a context-length/token-limit error being forwarded as message content) and intervenes before it compounds: on the first detected overflow, it strips or truncates the error payload down to a minimal diagnostic summary rather than forwarding the full raw error (which is often itself large); if a second overflow occurs on the same channel within a short window, it trips — halting that handoff, rolling the conversation back to the last pre-overflow checkpoint, and escalating to a human or a supervisor agent instead of letting the loop repeat a third time.

Components: a message-channel interceptor (framework adapter for LangGraph/AutoGen/CrewAI); an overflow-signature classifier (distinguishing "this message IS an overflow error" from ordinary long content); a one-strike-then-break policy with configurable thresholds; an escalation hook (human notification or supervisor-agent handoff) on trip.

## Tangible Impact
**Population**: Engineering teams running production multi-agent pipelines on LangGraph, AutoGen, or CrewAI whose agents exchange messages through a shared channel or group chat — the same architecture shape the dev.to comparison piece evaluated across multiple frameworks and found lacking this specific protection in every one it tested.
**Mechanism**: Today, an overflow error with no circuit breaker means the same failure repeats turn after turn, burning API calls on a conversation that cannot recover on its own (each retry sends a slightly larger, already-overflowing context); breaking the loop after one compounding occurrence converts an unbounded failure into a single bounded incident with a clear escalation point.
**Measure**: (1) Number of repeated overflow turns before the system halts (target: ≤1, i.e. broken on the second occurrence, vs. unbounded repetition today). (2) Wasted API calls avoided per incident, measured against a replayed trace of the compounding failure with and without the breaker. (3) False-trip rate on ordinary long-but-legitimate messages in a benchmark of real multi-agent conversation logs (target: near-zero).

## Why Now
Multi-agent frameworks matured enough in 2026 that teams are running deep, multi-hop message chains in production rather than toy demos, which is exactly when a self-perpetuating overflow loop becomes an expensive, recurring incident rather than a rare glitch — and the message-passing hook points needed to intercept this (LangGraph channel writes, AutoGen's message bus) are now stable, documented extension points rather than internal implementation details.

## Skill Angle
Given the code or config for one inter-agent messaging point and a sample overflow error it has produced, identify whether that error payload would get forwarded as message content (the specific failure mode named above), and draft a minimal-diagnostic truncation template plus a recommended trip threshold for a circuit breaker at that handoff — a one-shot design review useful before adopting the middleware.

## MVP Sketch
2–3 weeks, 1 person: build a LangGraph channel-write interceptor that classifies outgoing messages as overflow-error-shaped (via a simple signature match on known context-length error strings plus a size/entropy heuristic), truncates on first detection, and halts-and-escalates on a second occurrence within the same handoff. Experiment: reproduce the compounding failure (send progressively larger payloads until overflow, then forward the error as the next message) with and without the breaker, and confirm the wrapped run stops after one repeat instead of looping.

## Risks & Open Questions
- The strongest reason this might already be solved: a framework vendor could add overflow-aware message filtering directly to its channel/message-bus primitive, since they already control that code path.
- Classifying "this is an overflow error being forwarded" vs. "this is legitimately long but valid content" reliably, without a bespoke rule per framework's error format, is the hardest part of the detector.
- A rollback-to-last-checkpoint response on trip needs to compose with this repo's existing checkpoint/rollback work rather than duplicate it — the breaker should detect and halt, not reinvent recovery.
- Single-maintainer prior art (`swink-agent`, `loop-context`) suggests real but thin demand; validating with a few practitioner interviews before a heavier build would reduce risk.
