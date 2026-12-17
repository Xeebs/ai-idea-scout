# Migration Line: A Staged Diagnostic Playbook for Moving Classic RAG to Agentic Retrieval

Every team with a classic single-shot RAG assistant in production eventually hits the same wall: the pipeline answers simple lookups fine but falls apart on multi-hop questions, "what's happening right now" queries, and anything that needs a second look after the first retrieval comes back thin. The fix — moving to an agentic, iterative retrieval loop — is well understood in theory. What's missing is anyone telling you *how* to get there from where you already are, without betting the farm on a rewrite.

## The Gap

In early December, Hacker News surfaced "From Classic RAG to Agentic RAG" (deepsense.ai), a writeup covering how Slack rearchitected its own AI assistant's retrieval approach. It's a good read, but it's a case study of one company's ad hoc evolution — not something another team can follow step by step. A broader search turned up roughly fifteen more articles in the same window, from dzone.com, blog.n8n.io, algolia.com, towardsdatascience.com, IBM, progress.com, and hackernoon.com. Every one of them explains *what* agentic RAG is — iterative retrieval, tool-augmented grounding, multi-hop decomposition. None of them explain how a team that already has a classic pipeline in production should move it forward. A direct search (`gh search repos "classic RAG to agentic RAG migration"`) returned zero results. The conceptual explainers are everywhere; the migration methodology doesn't exist. Every team currently making this move is independently re-deriving Slack's experience from scratch, with no shared playbook and no shared vocabulary for what's actually broken.

## The Project

The idea is a diagnostic-plus-playbook tool, built in two phases.

Phase one is diagnosis. You feed it a description of your current pipeline — retriever type, chunking strategy, reranker if you have one — plus a batch of real production queries where the classic pipeline gave a wrong or incomplete answer. It classifies each failure by root cause: does this need multi-hop decomposition, does it need a second retrieval pass after seeing partial results, does it need a tool call for live state no static index can hold, or is this actually a chunking/embedding problem that has nothing to do with "classic vs. agentic" at all? That last category matters — it's easy to misdiagnose an indexing bug as a reason to go agentic.

Phase two is the playbook. Instead of a big-bang cutover, it produces a staged rollout plan: feature-flag the agentic loop behind a confidence gate, run both pipelines in shadow mode, and promote incrementally per query category — each stage with an explicit success metric and a rollback trigger. The centerpiece of the whole idea is treating "should we go agentic, and where" as a diagnosable, staged engineering decision, not folklore passed down from one company's blog post.

## Tangible Impact

**Population**: engineering teams at mid-size SaaS and internal-tools companies (roughly 5-50 engineers) running a classic RAG assistant already in production — the same shape of team Slack's own case study describes, estimated in the low tens of thousands globally given how commonly "RAG chatbot" appears as a first production LLM feature.
**Mechanism**: instead of a team either staying stuck on a classic pipeline that keeps failing on multi-hop questions, or attempting a risky full rewrite with no staged rollback plan, this gives them a diagnosis of exactly which query categories need the agentic loop and a staged, measurable path to ship it incrementally.
**Measure**: percentage of previously-failing query categories resolved after each rollout stage; time from "we have a RAG problem" to a shipped, measured fix (target: weeks, not the multi-month ad hoc evolution Slack describes); rollback rate (stages that had to be reverted) as a proxy for whether the staging actually de-risked the migration.

## Try It

There's no companion Claude Code skill shipped for this one yet, even though the idea is tagged `Format: BOTH`. The intended skill version is the diagnosis-and-playbook-drafting step alone: given a pasted pipeline description and a batch of failing queries, it classifies each failure's root cause and drafts the staged rollout plan with per-stage success/rollback criteria — a one-shot judgment task that needs no infrastructure to run. The full project adds the connected log-pulling and an actual shadow-mode harness that runs both pipelines side by side, which is why the idea is tagged BOTH rather than SKILL alone.

## The Honest Risks

The strongest objection to this idea is that it might not be needed at all: once a team tries LangGraph's or a similar framework's built-in agentic-retrieval templates, the "migration" could just be swapping a library call, and the hard part dissolves. This idea is betting that the actual hard part isn't the retrieval code — it's the staged rollout and rollback discipline around changing a production system people depend on — but that bet needs validating against a second real migration account before anyone commits further. Right now there's exactly one public case study (Slack's) to check the root-cause taxonomy against, which is thin. There's also a practical adoption risk on the diagnostic side: teams may be reluctant to paste production failure queries even in redacted form, which is why the connected version of this (pulling failure-shaped queries straight from a tracing platform like Langfuse, LangSmith, or Arize) needs an anonymization step before it's viable for most orgs.

Surfaced from `research/2026-12-15-rag-techniques.md`, pattern `P2`.
