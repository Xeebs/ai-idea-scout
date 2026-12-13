# Flag the Fork: Contradiction-Aware Retrieval for Conflicting Document Versions

- **Status**: PUBLISHED (promoted cycle 338: evidence density — ≥2 independent threads, Towards AI production-failure writeup plus three independent arXiv papers on the same unsolved gap; published cycle 350, commit f34a660)
- **Date**: 2026-12-13
- **Topic**: RAG techniques
- **Source**: research/2026-12-13-rag-techniques.md · P4
- **Maturity verdict**: PARTIAL — Active academic research cluster, not a shipped library: ConflictRAG (arXiv 2605.17301, 88.7% conflict-detection F1), Conflict-Aware RAG with ingestion-time reranking (arXiv 2611.41367, cuts contaminated contexts from 85%→18%), and an evaluation paper showing GPT-4/GPT-3.5/LLaMA-3 barely beat random chance at this (arXiv 2504.00180). GitHub search for "ConflictRAG"/"conflict aware RAG" returned 10+ repos (`Arshadiqball/conflictrag`, `febinrenu/ScopeCompose`, `nati2126/rag-sentinel`, etc.) but all are 2026 student/demo projects with 0 stars and no production hardening.
- **Format**: BOTH
- **Data Sources**: CONNECTED for the Project — operates on chunks and metadata (timestamp, version tag, source path) already flowing through the team's existing retrieval pipeline and vector DB; where the source system exposes richer version history (Confluence page history via its REST API, SharePoint via Microsoft Graph, or `git log` for git-tracked docs — all mature, already-queried APIs per this track's other metadata-driven ideas), the layer uses that to determine which version is authoritative instead of guessing from content alone. The Skill companion is MANUAL: the user pastes two or more retrieved passages that appear to disagree, and the skill drafts the disclosure/resolution.

## The Gap

A Towards AI enterprise-RAG-failure writeup (surfaced via WebSearch on "RAG production problems hallucination") notes that "even good retrieval and ranking can produce wrong answers if the model ignores the evidence," specifically citing cases where a model doesn't flag contradictions when retrieved chunks conflict, such as an old vs. a new policy document. This is described purely as a known failure mode across multiple production post-mortems, with no named product or library offered as the fix — a plain "why is there no" gap. The academic cluster above (ConflictRAG, the ingestion-time-reranking paper, the GPT-4/GPT-3.5/LLaMA-3 benchmark) confirms the gap is real and hard — general-purpose models "barely beat random chance" at spotting the conflict unaided — but every implementation found is an unevaluated, 0-star student project, not something a team could adopt today.

## The Project

A post-retrieval, pre-generation pass that checks whether the chunks a query pulled back actually agree with each other before the generator ever sees them. It clusters retrieved chunks by the claim they make about the same entity/fact, runs a lightweight contradiction classifier (fine-tuned NLI-style model or a cheap LLM call) over same-topic chunk pairs, and when it finds disagreement, either (a) resolves it automatically using available version/timestamp metadata (the newer or higher-authority source wins, logged) or (b) when no reliable tie-breaker exists, injects an explicit "these sources disagree" flag into the context so the generator surfaces the conflict to the user instead of confidently picking one side.

Components: a same-topic chunk-clustering step (cheap, embedding-distance-based); a contradiction classifier over clustered pairs; a resolution policy using source metadata (version/timestamp/authority tier) where available; and a context-injection format that hands the generator an explicit conflict notice instead of two silently-concatenated contradictory chunks.

## Tangible Impact

**Population**: Engineering teams running RAG assistants over documents that get revised over time and have both an old and a new version live somewhere in the index at once — policy manuals, pricing sheets, SOPs, compliance rules — the same population named in the multiple 2026 production-RAG-failure post-mortems (DigitalOcean, Redis, Towards AI) cited in this cycle's digest. No formal census exists, but this overlaps heavily with the thousands of teams already targeted by this track's other version-drift ideas (the RAG Freshness Watchdog and Credence source-credibility ideas), since any team with that drift problem also has the conflicting-chunks problem the moment the old version hasn't been purged yet.
**Mechanism**: Without this layer, when retrieval surfaces both an outdated and a current chunk for the same question, the generator silently picks whichever one happens to dominate the prompt and answers with full confidence — the user has no way to know two sources disagreed, let alone which one is right. Flagging the conflict (or auto-resolving it with a logged, auditable reason) turns a silent wrong-or-right-by-luck answer into either a correctly resolved one or a visibly flagged one the user can investigate, instead of trusting a confident-sounding guess.
**Measure**: conflict-detection precision/recall against a labeled set of known-conflicting document-version pairs (benchmarked against the published ConflictRAG 88.7% F1 figure as a target); rate of silently-wrong answers on conflicting-source queries, before vs. after (compared against the arXiv 2504.00180 finding that general models answer near chance on this); % of flagged conflicts a human reviewer confirms were genuine (to keep false-positive flagging from becoming noise).

## Why Now

The academic cluster establishing both the failure's severity (near-chance detection by frontier models) and a workable detection approach (ConflictRAG's 88.7% F1) is all from the last several months, meaning the building blocks for a production-grade version are now available even though nobody has assembled them into an adopted tool — the gap is integration and hardening, not invention.

## Skill Angle

A "Does This Conflict?" skill: the user pastes two or more retrieved passages (plus timestamps/version tags if they have them) that seem to disagree, and the skill determines whether they're a genuine factual contradiction or just differently-worded agreement, states which source should likely win if a tie-breaker is available (newer/higher-authority), and drafts the exact disclosure language to show the end user when no confident resolution is possible — useful for a team spot-checking a suspected conflict before committing to wiring in the full automated pipeline.

## MVP Sketch

3-4 weeks, 1-2 people: build the same-topic chunk-clustering step and a contradiction classifier (start with a strong off-the-shelf NLI model or a single LLM-judge call, not a custom fine-tune) over one real corpus known to contain superseded document versions (e.g., a policy-manual set with at least one tracked revision). Validate by injecting known old-vs-new conflicting pairs into the corpus, confirming the classifier flags them at a rate approaching ConflictRAG's published benchmark, and checking that the resolution policy picks the newer/higher-authority version correctly when metadata is available.

## Risks & Open Questions

- Distinct from this track's existing "Credence" source-credibility idea, which down-ranks stale/low-authority chunks in search results generally — this project specifically detects when two *retrieved-together* chunks disagree and either resolves or discloses that disagreement, a narrower and more specific mechanism than general credibility re-ranking.
- Contradiction classification on genuinely ambiguous or partially-overlapping claims (not clean old-vs-new swaps) is the hard case the academic benchmark shows models still struggle with; the MVP should scope tightly to clear version-conflict cases first.
- False-positive flagging risk: if the classifier over-triggers on paraphrase differences that aren't real contradictions, the "these sources disagree" notice becomes noise users learn to ignore, defeating the point.
- Depends on source systems exposing usable version/authority metadata to auto-resolve; for corpora without it, the layer degrades to flag-only, which is still useful but less valuable than silent correct resolution.
