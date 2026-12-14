# Blast Wall: A Write-Time Containment Layer for Error Cascades Across Shared Agent Data Stores

- **Status**: PUBLISHED
- **Date**: 2026-12-14
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-14-multi-agent-architectures.md · P8
- **Maturity verdict**: PARTIAL — WebSearch found abundant practitioner/vendor guidance naming this exact failure mode (Splunk's "Multi-Agent Coordination: 10 Strategies to Prevent System Failures", Galileo's and Arize's cascading-failure write-ups, a dev.to "cascade problem" post citing the MAST failure taxonomy) and prescribing patterns — boundary validation, typed error status, velocity circuit breakers, per-role ACL namespacing — but these are advisory blog content, not an evaluated library or product that implements containment. No GitHub repo search surfaced a dedicated, adopted containment layer.
- **Format**: BOTH
- **Data Sources**: CONNECTED — sits as a proxy/middleware layer in front of the shared data store the agents already write to (Postgres, MongoDB, Redis, etc.), intercepting writes through whatever client library the agents currently use; reads a team-supplied schema and per-role ACL config rather than requiring a new third-party data source. No mature off-the-shelf containment proxy exists yet — this would be built as part of the project, though it reuses the team's existing database connection rather than introducing a new one.

## The Gap
A dev.to-cited builder example describes a multi-agent finance tracker where a MongoDB sub-agent returns fabricated totals "despite explicit schema and routing rules" already in place — meaning the failure occurs even when the obvious guardrails teams already reach for don't catch it. Splunk, Galileo, and Arize have each independently published 2026 guidance naming the same failure class (one agent's bad write silently compounding as downstream agents read and build on it) and prescribing boundary validation, typed error status, velocity circuit breakers, and per-role ACL namespacing as the fix — but none of that guidance ships as code; it's advisory content a team has to implement from scratch every time, and evidently sometimes doesn't catch the failure even when attempted.

## The Project
A write-time containment proxy that sits between agents and their shared data store: every write is checked against a declared schema and plausibility bounds (boundary validation), tagged with a typed status (`OK` / `SUSPECT` / `BLOCKED`) instead of silently succeeding or failing, and subject to a velocity circuit breaker that halts a role's writes if its rate or magnitude of change suddenly spikes outside historical norms. A write that trips a check is quarantined — held in a side table, not the live store — until a human or a designated verifier agent clears it, so a hallucinated total or a runaway write loop can never silently become the "fact" the next three agents in the pipeline build their own outputs on top of.

Components: a schema+plausibility validator per table/collection (team-declared bounds, not inferred); a velocity circuit breaker per writer role (rate and magnitude thresholds); a quarantine side-store for blocked/suspect writes with a review queue; a typed-status wrapper so downstream agents can distinguish a confirmed value from a pending/quarantined one instead of reading the live table blind.

## Tangible Impact
**Population**: Engineering teams operating multi-agent pipelines where several agents read and write a shared backing store — a pattern common enough that Splunk, Galileo, and Arize each independently published failure-prevention guidance for exactly this scenario in 2026, and concrete enough that a cited real builder hit it with a MongoDB finance-tracker agent despite already having schema and routing rules in place.
**Mechanism**: Instead of relying on advisory guidance a team has to correctly implement from scratch (and which the cited finance-tracker example shows can still miss the failure even when attempted), writes pass through an installed containment layer before they're visible to any other agent, so one agent's fabricated or out-of-bounds output is quarantined at the point of write rather than silently read and compounded by every agent downstream.
**Measure**: (1) percentage of injected fabricated/malformed writes caught and quarantined before any downstream agent reads them, run against a fault-injection test suite modeled on the cited finance-tracker failure; (2) reduction in multi-agent "compounded error" incidents (a wrong value appearing in ≥2 downstream agent outputs) in a before/after pilot; (3) false-positive rate — legitimate writes wrongly quarantined, which determines whether teams actually leave the circuit breaker enabled in production.

## Why Now
Splunk, Galileo, and Arize converging on the same prescription independently within 2026 shows the failure mode has become common enough for major observability/AI-ops vendors to each write a guide about it on their own — but none of the three ships the guidance as an installable layer, leaving a gap between "everyone agrees what the fix looks like" and "nobody has built it," which is exactly the gap a small focused team can close before a vendor folds it into a larger platform.

## Skill Angle
Given a description of a multi-agent pipeline's write pattern (which agents write which fields, on what cadence, with what existing schema), draft a starter set of boundary-validation rules and velocity-circuit-breaker thresholds calibrated to that pipeline, instead of a team guessing bounds from scratch — a one-shot design task fully separable from the always-on proxy runtime.

## MVP Sketch
Build the proxy for one data store (start with Postgres via a connection-pooler-style intercept), implement schema/plausibility validation and one velocity circuit breaker, and reproduce the cited MongoDB finance-tracker scenario as a test case: an agent writing fabricated totals despite correct schema. Experiment: run the same fault-injection scenario with and without the containment layer and measure whether the fabricated total reaches a downstream "report" agent's output. 3–4 weeks, 1–2 people.

## Risks & Open Questions
- A sufficiently motivated team could implement the advisory guidance correctly themselves — the gap is "nobody packaged it," not "it's impossible," so the value proposition is adoption speed and tested defaults, not a capability nobody could build.
- Calibrating velocity-circuit-breaker thresholds without excessive false positives requires real production write-volume data per deployment; a one-size-fits-all default may not transfer across teams.
- A proxy sitting in front of every write adds latency and a new operational dependency; teams with strict write-latency SLAs may resist adopting it regardless of the safety benefit.
- If the root cause is model hallucination rather than a data-layer gap, boundary validation catches only out-of-bounds hallucinations, not plausible-looking wrong values within normal ranges — the containment layer has a real, bounded ceiling on what it can catch.
