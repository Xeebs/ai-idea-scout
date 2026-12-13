# Airlock: A Fail-Closed Admission Gate for Untrusted Data Feeds Entering AI Pipelines

- **Status**: PROPOSED
- **Date**: 2026-12-13
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-13-ai-safety-guardrails-in-production.md · P5
- **Maturity verdict**: PARTIAL — WebSearch found only narrow, unevaluated candidates (`ingest-guard`, `reasongate`, no visible adoption/star data) and Red Hat's own guidance describes a "dual-LLM" quarantine pattern as architectural advice only, not a packaged tool. No off-the-shelf, widely-adopted, explicitly fail-closed ingestion gate was found for general data feeds (as distinct from the narrower, already-well-covered RAG-document-poisoning case).
- **Format**: BOTH
- **Data Sources**: CONNECTED — the gate sits in front of a team's own existing ingestion path (a REST webhook receiver, a Kafka topic consumer, an S3 landing-bucket trigger, or a partner API poll) and intercepts records already flowing through it; this project ships adapters for those three common feed shapes so no new vendor integration is required, but each adapter is new work this project must build, not a reuse of a mature existing connector.

## The Gap

A GitHub PR (`DashFin-FarDb/financial-asset-relationship-db#2084`, 35 comments) shows a single team building their own bespoke, internally-named "fail-closed GRAC dirty-data ingestion airlock" for a financial asset-relationship pipeline — explicit evidence that the gating-by-default-to-block pattern is being hand-rolled from scratch because no general-purpose tool offers it. This is distinct from the already-covered RAG-poisoning-scanner gap in this index (`rag-knowledge-base-poisoning-scanner.md`), which screens document chunks specifically for instruction-shaped adversarial content before they enter a vector index. P5's gap is broader and earlier in the pipeline: a general admission-control layer for *any* AI system's ingestion boundary — financial feeds, partner APIs, scraped web data, sensor streams — that defaults to quarantine/block on "dirty or unverified," not a security-specific prompt-injection filter.

## The Project

A policy-driven admission gate that sits in front of a data-ingestion path and defaults every incoming record to a held "quarantine" state until it clears a configurable validator chain (schema conformance, provenance/source-reputation check, statistical anomaly scoring against the feed's own recent history, and an optional manual-review step for anything above a confidence threshold) — the opposite of today's common default, which is to ingest everything and rely on output-side filtering or downstream monitoring to catch problems after they've already propagated into a model's context or a decision pipeline.

Components: the fail-closed gate core (admit/hold/reject state machine with an auditable decision log), pluggable validators (schema, provenance, anomaly), feed-shape adapters (webhook, Kafka, S3-drop, polled-API), and a quarantine review queue a human or a second, more expensive check can clear.

## Tangible Impact

**Population**: Engineering teams running AI-driven decision pipelines that ingest third-party or user-generated structured data feeds where one bad or manipulated record can silently corrupt an automated downstream decision — fintech pipelines feeding pricing/risk models, e-commerce catalog ingestion feeding a recommendation or pricing AI, and security/threat-intel feeds feeding SOC automation are the three clearest instances of this pattern already visible in the digest and adjacent practitioner writing.
**Mechanism**: Without a fail-closed default, a malformed, stale, or adversarially-planted record is admitted immediately and only caught (if ever) by whatever downstream guardrail happens to look at its effects — by which point it may already have influenced a price, a risk score, or an alert. Flipping the default to "held until verified" means a bad record never reaches the decision layer in the first place, and every admission decision is logged for audit instead of invisible.
**Measure**: time from a bad record entering the feed to detection (target: before admission, not after an incident); false-hold rate (legitimate records incorrectly quarantined, which must stay low enough to not become its own operational burden); percentage of a team's ingestion paths covered by the gate vs. left open.

## Why Now

2026 has seen a wave of demonstrated data-poisoning exploits against AI pipelines (the NDSS semantic-cache poisoning paper cited elsewhere in this index's RAG work, this cycle's own financial-pipeline example) pushing teams from "filter the output" toward "gate the input" as the cheaper place to catch a problem — but every example found this cycle is still a one-off, team-specific build, meaning a packaged, reusable version is timely rather than speculative.

## Skill Angle

A companion skill takes a description of a team's existing ingestion architecture (pasted docs, an architecture diagram description, or a repo pointed at) and drafts a fail-closed policy spec — which feeds need which validators, what quarantine thresholds make sense given the feed's actual error/anomaly history — as a one-shot design/audit task distinct from the project's always-running gate.

## MVP Sketch

Three weeks, one to two people: a webhook-shaped gate implementing schema-conformance and a simple z-score anomaly check against a rolling window of the feed's own history, with a quarantine queue and a CLI to review/release held records. Validate by replaying a real or synthetic feed with injected anomalies (malformed records, out-of-range values, a sudden distributional shift) and confirming the gate holds the injected bad records while passing clean traffic at an acceptably low false-hold rate.

## Risks & Open Questions

- The strongest reason this might stay unbuilt broadly: "fail closed" trades availability for safety, and many teams will resist a gate that can stall a live feed — the false-hold rate has to be demonstrably low before most teams will adopt this over simply ingesting and monitoring.
- Anomaly detection tuned to one feed's statistical profile doesn't transfer to another feed type without re-calibration; this is closer to a toolkit teams configure per-feed than a zero-config drop-in.
- Overlaps conceptually with existing RAG-ingestion-time scanners in this index — must stay positioned as the general, pre-RAG/pre-decision-pipeline admission layer, not a reimplementation of document-poisoning detection, or it collapses into a duplicate.
- A manual quarantine-review step doesn't scale past a certain feed volume; high-throughput feeds need the automated validators to carry nearly all the load, raising the bar on what the anomaly/provenance checks must catch unassisted.
