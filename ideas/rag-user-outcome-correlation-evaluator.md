# Ground Truth Check: A User-Outcome Correlation Layer for RAG Evaluation Dashboards

- **Status**: PUBLISHED
- **Date**: 2026-12-15
- **Topic**: RAG techniques
- **Source**: research/2026-12-15-rag-techniques.md · P6
- **Maturity verdict**: PARTIAL (the broader RAG-eval ecosystem — RAGAS, Confident AI/DeepEval, Databricks Agent Evaluation, Redis's eval guidance — is mature and widely adopted, but WebSearch explicitly found none of it validates a specific metric against measured user outcomes with a named tool; only one practitioner dev.to write-up describing an ad hoc internal build closes this narrow angle)
- **Format**: BOTH
- **Data Sources**: CONNECTED for the full version — reads the team's existing RAG eval telemetry (RAGAS score exports, or traces from Langfuse/LangSmith/Arize, all mature and widely-deployed) and a user-feedback channel (in-product thumbs-up/down events, or a support-ticket platform's API such as Zendesk/Intercom). MVP accepts MANUAL: the user pastes a CSV export of per-query automated eval scores (faithfulness/context precision/recall) alongside a CSV of user feedback events for the same query IDs — the two are matched by query/session ID and no connector is required to test the correlation logic itself.

## The Gap
A dev.to practitioner write-up surfaced by WebSearch describes a team whose RAGAS-style faithfulness and context-precision dashboards stayed green while real users kept reporting wrong answers — and the author had to build the correlation check themselves because, as they put it, "most teams measure only retrieval and generation, not end-to-end user success." The gap-analyst confirmed the broader eval-tooling market (RAGAS, DeepEval, Databricks, Redis) is heavily saturated and well-funded, but none of it closes this specific angle: cross-referencing an automated metric against a real user-reported outcome to find where the two disagree. Teams currently either trust their dashboard blindly or, like this one, hand-roll the correlation check from scratch.

## The Project
A correlation-and-triage layer that sits between a RAG system's automated eval output and its real user-feedback stream. Core loop: join the two datasets on query/session ID, compute agreement rates per topic/query-cluster (not just a single global correlation number, which would hide the exact pockets of disagreement that matter), and surface the clusters where automated metrics say "healthy" but user feedback says "wrong" — these are the blind spots in the automated eval suite, not just isolated bad answers. The output is a ranked list of query categories where the team's existing eval metrics are untrustworthy, so engineering effort goes to fixing the actual blind spot (often a missing eval dimension, not a retrieval bug) instead of re-tuning a metric that was already measuring the wrong thing.

## Tangible Impact
**Population**: product and engineering teams (roughly 5-50 people) running a customer-facing or internal RAG assistant in production who already have both an automated eval pipeline and some user-feedback mechanism (even a simple thumbs-up/down) but no way to connect the two — a common shape for any team past the pilot stage of a support bot or internal knowledge assistant, likely numbering in the low tens of thousands given RAG's ubiquity as a first production LLM feature.
**Mechanism**: instead of discovering a systematic RAG quality problem only after enough users complain to escalate, the team gets an early, per-topic signal the moment automated and real-world signals diverge — turning a vague "users are unhappy" complaint into a specific, actionable query cluster to investigate.
**Measure**: correlation coefficient between the automated eval score and real user satisfaction signal, tracked over time and per cluster; count of "silently wrong" support escalations that a prior-week correlation report would have flagged before the escalation happened; time from a systematic regression's introduction to its detection, compared against the team's current (dashboard-only) baseline.

## Why Now
RAG eval tooling (RAGAS, DeepEval) has matured enough in the past year that teams now routinely have automated scores to work with, and in-product feedback widgets/support-ticket integration are similarly standard — the prerequisite data streams this project correlates against each other didn't reliably coexist in most production RAG stacks much earlier than this; the gap is now purely about connecting two already-mature data sources, not building either from scratch.

## Skill Angle
The skill version is the one-shot analysis: given pasted or uploaded CSV exports of eval scores and feedback events, it performs the join, computes per-cluster agreement, and drafts the ranked "where your dashboard is lying to you" report — no persistent infrastructure needed for a single retrospective pass. The project version adds the CONNECTED live pipeline that re-runs this correlation continuously as new production traffic and feedback arrive, which needs a running service and is why the full idea is BOTH.

## MVP Sketch
Two to three weeks, one person: a script that ingests two CSVs (eval scores, feedback events), clusters queries by topic (simple embedding-based clustering is enough for a first pass), computes per-cluster agreement between the automated score band and the feedback sentiment, and outputs a ranked markdown report. Validate against the one real case available — reconstruct a version of the dev.to author's own scenario (or a close synthetic analog) and check whether the tool would have surfaced the same blind spot they found by hand.

## Risks & Open Questions
- The strongest reason this might be thinner than it looks: user feedback itself is noisy and sparse (most users don't click thumbs-down even when an answer is wrong), so the correlation signal may be too underpowered to trust without a meaningfully large feedback volume — the MVP needs an explicit minimum-sample-size check before claiming any cluster is a real blind spot rather than noise.
- Only one practitioner account currently evidences this exact gap; a second independent corroborating source would meaningfully strengthen the case before further investment.
- This could be absorbed as a feature by an existing eval vendor (RAGAS/DeepEval/Arize) faster than it can be built independently — worth checking vendor roadmaps before committing past the MVP.
