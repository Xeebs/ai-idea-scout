# Ground Truth Check: A User-Outcome Correlation Layer for RAG Evaluation Dashboards

Your RAG eval dashboard is green. Faithfulness score: healthy. Context precision: healthy. And your users are still opening support tickets because the bot gave them a wrong answer. That contradiction isn't a bug in your eval suite — it's a blind spot nobody's dashboard is built to find, because almost nothing on the market checks whether an automated metric and a real human's judgment actually agree.

## The Gap

A dev.to practitioner write-up tells the story plainly: a team's RAGAS-style faithfulness and context-precision dashboards stayed green while real users kept reporting wrong answers, and the author had to build the correlation check themselves — in their own words, "most teams measure only retrieval and generation, not end-to-end user success." That's the whole gap in one sentence. A search across the broader RAG-eval landscape found the opposite of a vacuum: RAGAS, Confident AI/DeepEval, Databricks Agent Evaluation, and Redis's eval guidance are all mature, well-funded, actively maintained products. But none of them closes this specific angle — cross-referencing an automated metric against a real, user-reported outcome to find exactly where the two disagree. Teams are left trusting a dashboard that only measures itself, or hand-rolling the correlation check from scratch, like this one practitioner did.

## The Project

The idea is a correlation-and-triage layer that sits between a RAG system's automated eval output and its real user-feedback stream — not a replacement for RAGAS or DeepEval, but a check on whether they're telling the truth. The core loop: join the two datasets on query or session ID, compute agreement rates per topic or query cluster — deliberately not a single global correlation number, which would wash out exactly the pockets of disagreement that matter — and surface the clusters where the automated metric says "healthy" but user feedback says "wrong." Those clusters are the actual blind spots in the eval suite, not isolated bad answers. The payoff is that engineering effort goes toward fixing the real gap — often a missing eval dimension, not a retrieval bug — instead of re-tuning a metric that was measuring the wrong thing all along.

## Tangible Impact

**Population**: product and engineering teams (roughly 5-50 people) running a customer-facing or internal RAG assistant in production who already have both an automated eval pipeline and some user-feedback mechanism (even a simple thumbs-up/down) but no way to connect the two — a common shape for any team past the pilot stage of a support bot or internal knowledge assistant, likely numbering in the low tens of thousands given RAG's ubiquity as a first production LLM feature.
**Mechanism**: instead of discovering a systematic RAG quality problem only after enough users complain to escalate, the team gets an early, per-topic signal the moment automated and real-world signals diverge — turning a vague "users are unhappy" complaint into a specific, actionable query cluster to investigate.
**Measure**: correlation coefficient between the automated eval score and real user satisfaction signal, tracked over time and per cluster; count of "silently wrong" support escalations that a prior-week correlation report would have flagged before the escalation happened; time from a systematic regression's introduction to its detection, compared against the team's current (dashboard-only) baseline.

## Try It

No companion Claude Code skill has been written for this idea yet — it's tagged for one (**Format: BOTH**), with the one-shot version meant to take pasted or uploaded CSV exports of eval scores and feedback events, join them, and draft the ranked "where your dashboard is lying to you" report without needing any persistent infrastructure. Once that skill exists, this section will link it. For now, the project itself — described above — is the way to act on this.

## The Honest Caveats

This one's thinner than most ideas that make it this far, and it's worth saying so plainly rather than letting the framing oversell it. Only one practitioner account currently evidences the exact gap — a second independent corroborating source would meaningfully strengthen the case before further investment. User feedback itself is notoriously noisy and sparse (most users don't click thumbs-down even on a wrong answer), so the correlation signal may be underpowered without real volume — any serious build needs an explicit minimum-sample-size check before calling a cluster a real blind spot instead of noise. And there's a real chance this gets absorbed as a feature by an existing eval vendor — RAGAS, DeepEval, or Arize — faster than it could be built independently; it's worth checking vendor roadmaps before committing past a small MVP.

Surfaced from `research/2026-12-15-rag-techniques.md`, pattern `P6`.
