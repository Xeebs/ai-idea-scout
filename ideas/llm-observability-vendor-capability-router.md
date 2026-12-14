# Capability Split: A Requirements-Scored, Vendor-Agnostic Telemetry Router for LLM Observability Platforms

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: LLM evaluation & observability
- **Source**: research/2026-12-14-llm-evaluation-observability.md · P2
- **Maturity verdict**: PARTIAL — vendor-comparison content and OTel/OpenInference-based instrumentation reduce re-instrumentation cost on switch, but no product or aggregation layer converges the fragmented feature sets teams keep churning between.
- **Format**: BOTH — the telemetry router is persistent runtime infrastructure (relays live spans to multiple backends); a one-time requirements-to-coverage audit is a separable judgment task.
- **Data Sources**: CONNECTED — ingests via the OpenTelemetry GenAI semantic-conventions standard (already emitted by LangChain/LangGraph, CrewAI, and other major agent frameworks — a mature, broadly adopted substrate) and relays to named vendor backends (Datadog LLM Observability, Arize Phoenix, Langfuse, LangSmith) through their existing ingestion SDKs/APIs; a MANUAL fallback (paste your current requirements checklist and whatever vendor docs/feature pages you have) powers the one-time audit mode before any live instrumentation is wired up.

## The Gap
An Ask HN thread (surfaced via WebSearch HN mirror) describes a company that churned through three LLM observability vendors, each failing to deliver "the one simple thing they wanted." Abundant vendor-comparison content (Datadog/Arize/Langfuse/LangSmith/Portkey alternative guides, a dev.to "I switched away from Portkey" post) confirms this churn is common, and OpenTelemetry/OpenInference-based instrumentation has emerged as a mitigation that lowers re-instrumentation cost on switch — but no tool helps a team find the right vendor (or combination) before committing, or lets them run two backends side-by-side during an evaluation window instead of migrating blind each time.

## The Project
A declarative capability checklist (cost attribution, PII redaction, eval-dataset export, alerting webhooks, trace retention window, judge integration, etc.) that a team fills in once, paired with a thin OTel-based telemetry router that can fan a live sample of real production spans out to two or more candidate vendor backends simultaneously during an evaluation window. The router runs synthetic capability probes against each configured backend's actual API (not its marketing page) and produces a scored coverage matrix — what's covered, what's missing, and what a hybrid setup (e.g. cost-tracking from vendor A, alerting from vendor B) would look like — so a team makes one informed decision, or deliberately runs a split setup, instead of three sequential all-or-nothing migrations.

Components: a capability-requirements schema; an OTel-based dual/multi-write telemetry proxy; a per-backend capability probe library (one probe module per supported vendor); a coverage-matrix report generator.

## Tangible Impact
**Population**: Engineering teams building production LLM/agent features who adopt a third-party observability platform — a population large enough that vendor-comparison content (Datadog vs. Arize vs. Langfuse vs. LangSmith vs. Portkey "alternative" guides) is now its own recurring content genre, and whose scale is indirectly evidenced by this same digest's P4 finding that 89% of surveyed teams (LangChain's State of Agent Engineering survey) have agent tracing instrumented — i.e., nearly every production LLM team has made, or will remake, this vendor choice.
**Mechanism**: Today a team picks one vendor, discovers a missing capability only after integrating deeply, and re-migrates — paying the integration cost three times over, per the cited Ask HN account. A requirements-scored coverage matrix surfaces the gap before the first migration, and the dual-write router lets a team trial a second vendor on real traffic without ripping out the first, cutting the number of full migrations needed to reach adequate coverage.
**Measure**: (1) number of full platform migrations a pilot team needs before reaching declared-requirement coverage, targeting a drop from the evidenced baseline of three toward one; (2) share of a team's declared capability checklist satisfied by their final choice, pre- vs. post-adoption of the tool; (3) engineering hours spent on observability re-integration per year, before and after.

## Why Now
OTel's GenAI semantic conventions matured enough in 2026 that major frameworks emit standardized spans by default, making a vendor-agnostic multi-write router newly cheap to build (no bespoke per-framework instrumentation needed); the vendor-churn evidence and the instrumentation-portability mitigation both surfaced in the same 30-day window, but nobody has connected them into a decision tool yet.

## Skill Angle
Trigger: a team is choosing (or reconsidering) an LLM observability vendor and wants to know, before committing, which of their specific requirements each candidate actually satisfies. Inputs: the team's capability checklist (in their own words) and whatever they can hand over about each candidate vendor — public docs/pricing pages pasted in, or names of vendors to research directly. Output: a scored coverage matrix per vendor, a flagged list of requirements no single candidate satisfies, and a recommended split-vendor or single-vendor verdict with reasoning. This is the one-time decision-support pass; the project is the router that keeps running traffic to whichever backend(s) the team actually picks.

## MVP Sketch
A CLI that reads a YAML capability checklist, spins up an OTel Collector config that dual-writes a sampled percentage of real spans to two configured vendor endpoints, runs a handful of scripted capability probes (does a cost field appear in exported spans, does a PII-redaction toggle exist, does an eval-dataset export endpoint respond) against each, and prints a coverage table. Experiment: run it against two real candidate vendors for one pilot team's actual requirements list and confirm the probes correctly flag a capability that team already knows one vendor lacks. 3 weeks, 1-2 people.

## Risks & Open Questions
- A well-resourced vendor could ship a "bring your own second backend" comparison mode first, since OTel compatibility is already a competitive talking point for several of them.
- Capability probes are necessarily per-vendor and brittle to API changes — maintaining probe coverage across 4-5 vendors is ongoing work, not a one-time build.
- Dual-writing real production spans to a second vendor during evaluation raises the same data-residency/contract questions as the original integration — some teams may not be allowed to trial a second vendor on live data at all.
- The underlying evidence here is thinner than most digest patterns (one Ask HN anecdote plus general vendor-comparison content, not a quantified churn rate) — real demand density is plausible but not tightly measured.
