# Memory or Retrieval: A Validated, Vendor-Neutral Decision Checklist for Agent Memory vs. RAG

Ask three different builders whether their agent needs RAG, a memory layer, or both, and you'll likely get three confident, contradictory answers — usually each one anchored to whatever vendor's blog they read last. That's not a knowledge gap so much as a missing tool: nobody has turned "memory vs. RAG" into a checklist you can actually run.

## The Gap

In the same month, Oracle published a blog titled "Agent memory is not RAG," two unrelated dev.to authors independently wrote "what's the difference between RAG and agent memory" explainers, and Amazon Bedrock's AgentCore docs drew their own line between the two ("RAG answers what source evidence should the model use right now; memory answers what should this agent remember across turns"). Four unconnected sources converging on the same confusion in a 30-day window is the tell: this isn't a solved problem with a lagging explainer, it's an unsettled category boundary that keeps getting re-explained instead of resolved. The one real attempt at turning this into a tool — Atlan's "rag-or-memory-picker" skill — is a structured, four-verdict YAML decision procedure, which is more than any of the prose pieces offer. But it's unversioned, has no track record, and ships with a "Book a Demo" CTA baked into its output, which makes it marketing collateral wearing a decision-tool's clothes, not a neutral one.

## The Project

The idea is deliberately unglamorous: no vector store, no retrieval pipeline, just a short, structured decision pass. You describe your agent's use case in plain language — what it does, whether it needs to recall facts about a specific user or session across restarts, whether it needs current external knowledge outside its training data, and roughly how much interaction volume it accumulates per session — and it walks a fixed set of discriminating questions to return one of four verdicts: RAG-only, memory-only, both, or neither.

That fourth verdict is the part the existing artifact doesn't clearly offer, and it matters: a lot of early agent projects don't need either layer yet, because the context window already covers it. A tool that only ever recommends infrastructure isn't neutral, it's a funnel. The output pairs each verdict with the specific architecture pattern to build and the reasoning that produced the call, so a builder gets an auditable decision, not a black box.

## Tangible Impact

**Population**: individual developers and small teams building their first or second agentic AI product (chatbots, coding assistants, customer-support agents) who are confused about whether to add RAG, a memory layer, or both — the population writing and reading the recurring "what's the difference between RAG and agent memory" explainer posts (Oracle's blog, two independent dev.to posts, Amazon Bedrock AgentCore docs) that all surfaced independently within the same 30-day window.
**Mechanism**: Replaces another round of reading a vendor's own framing (which tends to favor whichever product that vendor sells, as Atlan's demo-CTA-laden skill illustrates) with a single vendor-neutral decision pass that asks the discriminating questions directly and returns a concrete, reasoned verdict plus the specific pattern to build — cutting the time spent reading explainer posts and reducing the risk of building the wrong layer (e.g. standing up a vector DB for simple cross-session continuity that a lightweight key-value store would have solved just as well).
**Measure**: time from "I don't know if I need memory or RAG" to a committed architecture decision, self-reported before vs. after using the checklist; rate of agreement between the checklist's verdict and an expert-reviewed ground-truth panel's verdict on a held-out set of realistic use-case descriptions; rate of later architecture reversal (built one, discovered mid-build they actually needed the other) among a cohort that used the checklist versus a baseline cohort that picked from a blog post alone.

## Why Now

Agent memory products (Mem0, Letta, Zep, Cognee, and a steady stream of fresh Show HN launches) and RAG tooling have both become default, easy-to-adopt building blocks over 2025-2026. That maturity is exactly why the confusion is acute now rather than a year ago — builders have two genuinely viable options and no neutral way to choose between them, where before, memory layers barely existed as a packaged choice at all.

## Try It

No skill has been written for this idea yet — it's still at the `EXPLORING` stage. If and when one lands, it'll show up at `skills/agent-memory-vs-rag-decision-checklist/`.

Worth flagging honestly, since it's in the idea's own risk list: Atlan's existing skill already covers real ground here, and Amazon's AgentCore docs already state the RAG-vs-memory distinction clearly in prose. Anyone building this needs to confirm neither already ships the structured, validated, vendor-neutral version before sinking time into a redundant rebuild.

Surfaced from `research/2026-12-12-rag-techniques.md`, pattern `P8`.
