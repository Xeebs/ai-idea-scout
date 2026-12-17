# Pattern Break: A Tool-Use Behavioral Anomaly Detector for Production Agents

- **Status**: PROPOSED
- **Date**: 2026-12-17
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-17-ai-safety-guardrails-in-production.md · P2
- **Maturity verdict**: PARTIAL (the gap-analyst found a commercial point product (Lakera Agent Behavior Defense), one maintained-but-rule-based OSS firewall (Aegis, 509 stars), several low-adoption OSS attempts (3-24 stars), and research-stage papers (TraceAegis, Trajectory Guard, Praetor) — real attempts exist but none is a widely-adopted, evaluated, production-proven frequency/pattern-shift anomaly detector)
- **Format**: BOTH
- **Data Sources**: CONNECTED — the agent framework's own tool-call trace stream, read via the framework's existing callback/middleware hooks (LangGraph callbacks, OpenAI Agents SDK hooks, CrewAI step callbacks) or an OpenTelemetry GenAI span exporter if one is already wired up (mature today — OTel GenAI semantic conventions and most major frameworks already emit these events; this project adds a consumer, not a new instrumentation layer). No manual log pasting required for the PROJECT; the companion skill accepts a MANUAL paste of an exported trace for one-off incident review.

## The Gap

An Optimizely field-notes post argues behavioral monitoring of an agent's tool-call sequence — catching sudden spikes/drops in calls to a given tool or unexpected tool combinations — "barely exists" compared to the crowded output/input content-filtering guardrail space (NeMo Guardrails, Guardrails AI, LLM Guard, Lakera all came up repeatedly for content filtering, none for sequence-level anomaly detection). On re-verification this was overstated — Lakera, Aegis, and three 2026 papers do exist — but every real attempt is either a narrow rule-based firewall, a single-digit-star hobby project, or an unreplicated research prototype. No production-proven, generally-adopted tool exists that learns a per-agent-task baseline and flags frequency/pattern shifts as a distinct signal from content filtering.

## The Project

A lightweight sidecar that subscribes to an agent's tool-call event stream and builds a rolling statistical baseline per task type: call frequency per tool, typical tool-call ordering, and co-occurrence of tool pairs. It flags three concrete anomaly classes — a tool suddenly called far outside its normal rate, a tool combination never seen in the baseline window, and a sequence that matches a known goal-hijack signature (e.g., a read-only task suddenly chaining into a write/delete tool). Flags route to a configurable action: log-only, soft-block pending human review, or hard-block. Crucially this runs independent of what the agent said or read — it only watches what it *does* — so it catches a successful prompt injection or goal hijack even when the injected content itself evaded every content filter.

Core components: a trace ingestion adapter per framework, a per-task-type baseline model (simple frequency/n-gram statistics first, not a heavyweight ML model — keeps it auditable and cheap to run), and a policy layer mapping anomaly class to response action.

## Tangible Impact

**Population**: Engineering and security teams operating production LLM agents with real tool/API access — the same population the digest's own cited Omdia survey covers: 400 organizations running agentic AI in production, of which only 14% gate every action behind human approval, meaning the other 86% rely on some degree of autonomous execution with, per this gap, no behavioral-pattern layer watching for it going wrong.

**Mechanism**: Today a goal-hijacked or injection-compromised agent that stays within its content filters' blind spots runs unnoticed until a human reviews logs after the fact or a destructive action is already done. A behavioral baseline catches the hijack at the moment its *execution pattern* deviates — before the 50th anomalous call, not after.

**Measure**: (1) detection rate and time-to-flag on a seeded red-team suite of goal-hijack scenarios (e.g., a research agent injected with a hidden instruction to start exfiltrating via an email tool) run against a baseline agent with content filters only vs. content filters plus this layer; (2) false-positive rate against legitimate operational variance (batch jobs, seasonal spikes) measured on real production traces; (3) median actions-taken-before-detection, compared pre/post adoption.

## Why Now

Agent frameworks now ship first-class tool-call callback APIs and OTel GenAI trace emission as standard (not a 2026 novelty, but now mature enough that a consumer-side anomaly layer no longer needs to build its own instrumentation). The digest's own P9 confirms continuous, scheduled adversarial probing of agents (garak, PyRIT) is now a crowded, mature space — this project is the runtime complement: catching drift that shows up live, between red-team runs.

## Skill Angle

A one-shot "trace reviewer" skill: given a pasted export of an agent's tool-call sequence for an incident window, it compares the sequence against a stated or inferred normal baseline (the user describes the agent's intended task) and produces a structured verdict — which calls look anomalous, why, and whether the pattern resembles a known goal-hijack shape. This differs from the project: the skill is a one-off forensic aid for an incident that already happened; the project is the always-on runtime layer that would have caught it live.

## MVP Sketch

Scope: one framework adapter (LangGraph, the most-cited in this cycle's broader digest set), frequency + co-occurrence baselines only (skip ordering/sequence modeling for v1), log-only mode. Stack: a Python middleware package plus a small SQLite baseline store. Single validating experiment: run the seeded goal-hijack suite against a LangGraph agent with and without the sidecar and report detection rate and time-to-flag.

## Risks & Open Questions

- Lakera's commercial product already screens "whether tool use serves user intent" — this project must differentiate on being framework-native, self-hosted, and auditable (simple statistics, not an opaque model), not just reinvent it.
- Baselines need enough traffic per task type to be statistically meaningful; a low-volume agent may never build a usable baseline — the MVP should degrade gracefully (flag nothing, not false-flag everything) under sparse data.
- Risk of alert fatigue mirrors the digest's own P1 complaint about blanket human-in-the-loop — the policy layer's severity tiering needs real discipline, not another "block on any anomaly" default.
- Agent frameworks' callback APIs vary enough that each adapter is real integration work, not a thin shim — scope creep risk if more than one framework is attempted in the MVP.
