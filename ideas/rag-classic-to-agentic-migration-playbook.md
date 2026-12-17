# Migration Line: A Staged Diagnostic Playbook for Moving Classic RAG to Agentic Retrieval

- **Status**: PUBLISHED
- **Date**: 2026-12-15
- **Topic**: RAG techniques
- **Source**: research/2026-12-15-rag-techniques.md · P2
- **Maturity verdict**: PARTIAL (bordering OPEN — gap-analyst found ~15 explainer articles on what agentic RAG is, but zero repos or packaged tools framed as a migration methodology for an existing classic-RAG system; `gh search repos "classic RAG to agentic RAG migration"` returned zero results)
- **Format**: BOTH
- **Data Sources**: MANUAL for the MVP — the user pastes their current RAG pipeline's architecture description (retriever type, chunking, reranker if any) plus 10-20 real production queries where the classic single-shot pipeline gave a wrong or incomplete answer, each with the expected/correct answer if known. CONNECTED upgrade path: once an org has a tracing platform wired up (Langfuse, LangSmith, Arize, or raw OTel GenAI spans — all mature, widely-deployed products), the diagnostic step can pull failure-shaped queries directly from production logs via their APIs instead of the user hand-selecting examples.

## The Gap
Hacker News surfaced "From Classic RAG to Agentic RAG" (deepsense.ai, covering Slack's own AI assistant rearchitecture), framed purely as one company's case study — not a reusable methodology. WebSearch found ~15 further explainer articles (dzone.com, blog.n8n.io, algolia.com, towardsdatascience.com, IBM, progress.com, hackernoon.com) that all explain *what* agentic RAG is, but none give a migration checklist, staged rollout plan, or tooling for a team that already has a classic pipeline in production and needs to move it forward without a rewrite-and-pray. Every team currently doing this is independently re-deriving Slack's ad hoc evolution from scratch.

## The Project
A diagnostic-plus-playbook tool. Phase one is diagnosis: feed it a description of the current classic pipeline and a set of queries the pipeline got wrong, and it classifies each failure by root cause — needs multi-hop decomposition, needs a second retrieval pass after seeing partial results, needs a tool call for live state the index can't hold, or is actually a chunking/embedding problem unrelated to "classic vs agentic" at all. Phase two is the playbook itself: a staged rollout plan (feature-flag the agentic loop behind a confidence gate, run both pipelines in shadow mode, promote incrementally per query category) with an explicit success metric and rollback trigger at each stage, instead of a single big-bang cutover. The centerpiece is treating "should we go agentic, and where" as a diagnosable, staged decision — not folklore passed down from one company's blog post.

## Tangible Impact
**Population**: engineering teams at mid-size SaaS and internal-tools companies (roughly 5-50 engineers) running a classic RAG assistant already in production — the same shape of team Slack's own case study describes, estimated in the low tens of thousands globally given how commonly "RAG chatbot" appears as a first production LLM feature.
**Mechanism**: instead of a team either staying stuck on a classic pipeline that keeps failing on multi-hop questions, or attempting a risky full rewrite with no staged rollback plan, this gives them a diagnosis of exactly which query categories need the agentic loop and a staged, measurable path to ship it incrementally.
**Measure**: percentage of previously-failing query categories resolved after each rollout stage; time from "we have a RAG problem" to a shipped, measured fix (target: weeks, not the multi-month ad hoc evolution Slack describes); rollback rate (stages that had to be reverted) as a proxy for whether the staging actually de-risked the migration.

## Why Now
Agentic RAG patterns (iterative retrieval, tool-augmented grounding) only became a common production target in the last year as frameworks like LangGraph and MCP-based tool calling matured enough to be reliably composed with retrieval — teams are hitting this exact fork in the road right now, which is why the Slack case study and ~15 explainer posts all appeared within the same recent window with no consolidated answer yet.

## Skill Angle
The skill version is the diagnosis-and-playbook-drafting step alone: given a pasted pipeline description and a batch of failing queries, it classifies each failure's root cause and drafts the staged rollout plan with per-stage success/rollback criteria — a one-shot judgment task, no infrastructure required. The project version adds the CONNECTED log-pulling and an actual shadow-mode harness that runs both pipelines side by side and reports the comparison — that part needs a running service and is why the full idea is BOTH, not SKILL alone.

## MVP Sketch
Two weeks, one person: a CLI/notebook that takes the pasted architecture description and failing-query set, runs a fixed taxonomy of root-cause checks (does the query require information not visible after one retrieval pass? does it reference "now"/"current" data a static index can't hold?), and emits a markdown playbook with 3-4 staged rollout steps. Validate against the one real case study available (Slack's own writeup) by checking whether the taxonomy would have flagged the same failure categories Slack reports hitting.

## Risks & Open Questions
- The strongest reason this might not be needed: once a team tries LangGraph's or similar framework's built-in agentic-retrieval templates, the "migration" may just be swapping a library call — this idea bets the actual hard part is the staged rollout/rollback discipline, not the retrieval code itself, which needs validating against a second real migration case before committing further.
- Only one public case study (Slack's) currently exists to validate the root-cause taxonomy against; a second independent migration account would meaningfully de-risk this.
- Teams may resist pasting production failure queries even in redacted form — the CONNECTED path needs to support anonymization before log-pulling is viable for most orgs.
