# Live Board: A Cross-Framework Real-Time Choreography View for Multi-Agent Fleets

- **Status**: EXPLORING
- **Date**: 2026-12-14
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-14-multi-agent-architectures.md · P3
- **Maturity verdict**: PARTIAL — GitHub search turned up only narrow/demo entries (`jlee056/agent-mission-control`, a solo pixel-art Claude Code session dashboard; `cryptomx1/Shed-CLI`, last pushed Sept 2025 and not clearly maintained) plus generic project-management "agent dashboard" templates (Taskade, ClickUp, monday.com) that are task-tracking boards, not live choreography/handoff views. WebSearch found no product using "choreography view" terminology. Combined with the single flagged-off Maestro plugin cited in the digest (`RunMaestro/Maestro#2318`, 183 comments, off-by-default settings flag on one project), there is no settled cross-framework convention.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the OpenTelemetry GenAI spans major multi-agent frameworks already emit (AG2's native OTel spans, LangGraph/CrewAI OTel-compatible exporters) through a standard OTel collector, the same mature, already-adopted instrumentation layer `agent-handoff-context-schema`'s sibling idea "Breadcrumb" (`multiagent-handoff-correlation-tracer.md`) builds its correlation layer on top of — this project adds a live rendering layer on top of that same substrate, not a from-scratch connector per framework.

## The Gap
GitHub PR `RunMaestro/Maestro#2318` (2026-12-12, 183 comments) describes a "Crew HQ & 4-Way Choreography Stages: Live FlashMob board & multi-agent orchestration view" — shipped off-by-default behind a settings flag on a single project, with a comment count suggesting active disagreement, not a settled pattern. No cross-framework equivalent exists: search turns up only solo demo dashboards and generic task-tracking templates repurposed for agents, none of which show live handoff/choreography state across a running swarm.

## The Project
A thin rendering layer on top of existing OTel GenAI spans (the same substrate Breadcrumb's correlation-ID/heartbeat layer uses) that draws a live board of a running multi-agent fleet: which agent is active, what stage of a declared multi-agent "choreography" (a named sequence of handoff stages, e.g. research → draft → review → publish) each run is in, and where a handoff is currently blocked or waiting. Unlike Breadcrumb, which reconstructs a failure point after the fact, this is a live, continuously-updating view meant to sit on an operator's second monitor while a fleet runs — closer to a flight-ops board than a post-incident timeline.

Components: a choreography-stage declaration format (named stages, which agent owns each, expected handoff order); an OTel collector plugin mapping incoming spans to stage transitions; a live web board (agent avatars/lanes, current stage, time-in-stage, stuck-handoff highlighting); a framework adapter per supported runtime (start with LangGraph, CrewAI).

## Tangible Impact
**Population**: Engineering teams operating fleets of 5+ concurrently running LLM agents in production — the same population the Maestro PR's 183-comment thread and the repurposed Taskade/ClickUp/monday.com "agent dashboard" templates are both independently chasing, evidenced by both trying to solve the same visibility need without a shared cross-framework answer.
**Mechanism**: Today, knowing "what's happening right now" across a running swarm means tailing separate per-agent logs; a live choreography board lets an operator see a stuck handoff and intervene (pause, redirect, kill) while the swarm is still running, instead of discovering the stall only once a timeout or cost-spike alarm fires minutes or hours later.
**Measure**: (1) median time between a handoff actually stalling and a human operator noticing it, with vs. without the board; (2) percentage of stalls an operator catches via the board before any automated timeout/cost alarm fires; (3) operator-reported situational-awareness score in a before/after pilot on a real multi-agent deployment.

## Why Now
OTel GenAI semantic conventions matured in 2026 and major frameworks now emit standardized spans natively — the live-telemetry substrate this board needs exists today in a way bespoke per-framework logging didn't a year ago, and the Maestro PR's 183-comment debate shows active, current demand for exactly this visibility with no converged answer yet.

## Skill Angle
Given a description of a multi-agent pipeline's existing handoff code (which agents call which next, in what order), draft a choreography-stage declaration — named stages, stage ownership, expected transition order — ready to feed into the board, instead of an operator hand-authoring the stage map from scratch. This is a one-shot drafting task fully separable from the live-rendering runtime.

## MVP Sketch
Wrap LangGraph's node transitions with a stage-mapping adapter, write a minimal web board (one HTML page, polling a SQLite-backed span store) showing current stage per active run with a stuck-handoff highlight after a declared time-in-stage threshold. Experiment: run a 4-stage demo pipeline, inject 5 synthetic stalls at random stages, and measure whether a human watching the board notices each stall faster than a human only tailing raw logs. 2–3 weeks, 1–2 people.

## Risks & Open Questions
- Mature observability vendors (Langfuse, Arize Phoenix) could ship a live view as a feature once named explicitly, since the OTel data already flows through their pipelines.
- A per-framework stage-mapping adapter is required; this isn't a single universal hook across LangGraph, CrewAI, and AutoGen/AG2.
- The Maestro PR's 183 comments could reflect rejection of the choreography-view concept itself, not just implementation disagreement — worth reading the actual thread before committing to the UI metaphor.
- Live board value drops sharply for small fleets (2-3 agents) where tailing logs is already manageable; the population claim depends on fleets large enough that visibility is genuinely hard.
