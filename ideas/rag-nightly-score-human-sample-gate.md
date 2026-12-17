# Human Checkpoint: A Nightly-Score-Plus-Sample-Review Promotion Gate for RAG

- **Status**: PUBLISHED
- **Date**: 2026-12-17
- **Topic**: RAG techniques
- **Source**: research/2026-12-17-rag-techniques.md · P8
- **Maturity verdict**: PARTIAL — GitHub search ("RAG nightly evaluation human review") returned nothing purpose-built. WebSearch found the exact nightly-scoring-plus-20-to-30-sample-human-review pattern recommended across multiple independent posts (towardsdatascience, DZone, DEV Community, mlflow.org tag pages), and the building blocks exist as maintained tooling (MLflow eval tracking, DeepEval, RAGAS can each run the automated half), but no single product packages "nightly automated score + fixed human-sample gate before promotion" as one workflow — every source describes assembling it themselves.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the team's existing automated RAG eval output (RAGAS or DeepEval score exports, both mature and widely adopted) for the nightly scoring half, and integrates with their CI/CD platform (GitHub Actions or GitLab CI, via each platform's mature, documented API/webhook support) to gate the promotion/deploy step on the human-review outcome. MANUAL fallback for the skill version: the user pastes a batch of automated eval scores plus the raw query/context/answer triples for the borderline cases that need a human look.

## The Gap

A DZone article (now removed from its original location but still indexed) describes exactly this pattern as its recommendation: run automated retrieval/generation scoring nightly and alert on threshold breaches, but still route a small fixed sample (20–30 cases) to a human reviewer before any change is promoted to production — treating the automated score as a filter, not a sign-off. This same combined workflow is independently recommended across towardsdatascience, DEV Community, and mlflow.org content, but every one of them describes a team assembling it themselves from separate pieces (a cron job, a sampling script, a spreadsheet or ticket for the human pass, a manual merge-block). No tool packages the nightly run, the stratified sample selection, the review capture, and the CI/CD promotion gate as one workflow — which matters because this repo's own prior digest (P9, same topic) found most teams don't even measure multiple RAG failure modes continuously, meaning this disciplined gate is rare in practice despite being the recommended default.

## The Project

An automated nightly job that runs the team's existing eval suite against their production query log (or a rolling sample of it), scores drift against a declared baseline, and — instead of auto-promoting on a clean score or auto-blocking on a dirty one — selects a stratified human-review sample (default 20–30 cases, configurable), weighted toward borderline-score, low-confidence, and newly-regressed cases rather than a pure random draw. A lightweight review queue presents each sampled case (query, retrieved context, generated answer, automated score) for a human promote/hold verdict with a one-line reason. The aggregated sample verdicts produce a single promote/hold recommendation that gates the next deploy step via a CI/CD status check — so "did a human actually look at the risky cases before this shipped" becomes an enforced, logged fact instead of an assumption. Every promotion decision is logged with its sample and verdicts for audit.

## Tangible Impact

**Population**: Engineering teams operating production RAG systems who want disciplined, non-blind promotion gating for prompt/retrieval/model changes but today either trust an automated score alone (which can miss or be gamed) or hand-roll this exact nightly-plus-sample workflow themselves — the same audience the DZone, DEV Community, and mlflow.org sources describe directly, a shape of team common to any RAG system past its first production release.
**Mechanism**: Without this, a RAG change ships based purely on an automated metric (which research cited elsewhere in this same digest shows correlates only weakly with human judgment) or with no gate at all, so a regression a human would have caught in 20 minutes of sample review reaches production instead. A mandatory, bounded-cost human pass on a risk-weighted sample catches the kind of silent regression an automated-only gate misses, while keeping review time predictable instead of demanding a full manual re-check of everything.
**Measure**: regression escape rate (production incidents the gate should have caught in its sample) before vs. after adoption; reviewer time spent per promotion decision (target: a bounded, predictable window, e.g. under 30 minutes for a 20–30 case sample); time from "nightly score is ready" to "promote/hold decision logged," compared against teams' current ad hoc cadence.

## Why Now

RAGAS/DeepEval-style automated scoring and GitHub Actions/GitLab CI's webhook-based deploy gating are both mature, widely-adopted pieces today, which is exactly why multiple independent practitioners converged on recommending this combined workflow in the same window — the individual components exist, but nobody has wired the sampling logic and the CI gate together into one install, leaving every team to re-derive the glue.

## Skill Angle

A "Promotion Sample Triage" skill: given a pasted batch of automated eval scores plus the raw query/context/answer for the borderline and regressed cases, it drafts the stratified sample selection and a per-case promote/hold recommendation with reasoning — useful for a team testing whether disciplined sampling actually catches real issues before committing to the full nightly-job-plus-CI-gate infrastructure.

## MVP Sketch

2–4 weeks, 1–2 people: wrap one existing eval framework (RAGAS or DeepEval) for nightly automated scoring against a rolling query sample, implement the stratified sampling logic (prioritize borderline/regressed/low-confidence cases over pure random), build a minimal review interface (even a generated markdown checklist or a single-page form) for the human pass, and wire a GitHub Actions status check that blocks merge/deploy until the sample is marked reviewed with an aggregate promote/hold logged. Validate by replaying a real historical regression (deliberately degrade one RAG component on a copy of the pipeline) and confirming the fixed-size sample actually surfaces it.

## Risks & Open Questions

- A 20–30 case sample may be too small to reliably catch a rare-but-severe regression — this needs an explicit escape-rate validation against real historical incidents, not adoption of DZone's number on faith.
- If the human step becomes a rubber-stamp under reviewer fatigue, the gate degrades to decorative; the design needs built-in friction (individually logged per-case verdicts, not one batch "approve all") to keep it honest.
- Could be absorbed as a feature by an existing eval vendor (RAGAS, DeepEval, MLflow) faster than it can be built independently — worth checking vendor roadmaps before committing past the MVP.
- A strictly nightly cadence may be too slow for teams shipping multiple RAG changes per day; the design should support an on-demand trigger, not only a fixed schedule.
