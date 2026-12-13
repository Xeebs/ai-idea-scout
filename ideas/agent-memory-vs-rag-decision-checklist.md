# Memory or Retrieval: A Validated, Vendor-Neutral Decision Checklist for Agent Memory vs. RAG

- **Status**: PUBLISHED (promoted 2026-12-12 cycle 318: evidence density — 4 independent posts cited in research/2026-12-12-rag-techniques.md P8: Oracle's "Agent memory is not RAG" blog, two separate dev.to posts, Amazon Bedrock AgentCore docs)
- **Date**: 2026-12-12
- **Topic**: RAG techniques
- **Source**: research/2026-12-12-rag-techniques.md · P8
- **Maturity verdict**: PARTIAL — WebSearch found one actual packaged artifact, Atlan's "rag-or-memory-picker" skill (atlan.com/skills), confirmed via WebFetch to be a real structured YAML-metadata decision procedure with four verdicts and a conflict-resolution section — not just a blog post. But it is unversioned, untested, has no track record, and doubles as an Atlan marketing asset ("Book a Demo" CTA baked into the output). Every other source found (Oracle's "Agent memory is not RAG" blog, two dev.to "what's the difference" posts, Amazon Bedrock AgentCore docs, mem0/Hindsight/Supermemory docs) is a prose explainer or comparison guide, not a tool.
- **Format**: SKILL
- **Data Sources**: MANUAL — the user describes their agent's use case in a short prompt: what the agent does, whether it needs to recall facts about a specific user/session across restarts, whether it needs current external knowledge not present in its training data or prompt, and roughly how much interaction volume accumulates per session. No external system is read, because the verdict is derived from a requirements description, not live data — there is nothing yet to connect to before the architecture itself exists.

## The Gap

Builders keep conflating long-term agent memory systems with RAG, repeatedly writing "what's the difference" explainers instead of having a simple, tool-backed way to decide whether their agent needs a memory layer on top of (or instead of) RAG. Oracle's "Agent memory is not RAG" blog, two independent dev.to posts asking the identical question, and Amazon Bedrock AgentCore's own docs (framing RAG as "what source evidence should the model use right now" versus memory as "what should this agent remember across turns") all surfaced within the same month from unrelated authors and vendors — the recurrence itself is the signal that the category boundary is unsettled enough that no simple checklist has stuck as the default answer. The one real packaged attempt found, Atlan's rag-or-memory-picker, is untested and vendor-branded rather than a neutral, validated tool.

## The Project

A short, structured decision procedure — not a search over a vector store, just applied judgment against a fixed set of discriminating questions — that takes a plain-language description of an agent's use case and returns one of four concrete verdicts (RAG-only, memory-only, both, or neither — a "you don't need either yet, your context window is enough" option the single existing artifact doesn't clearly offer) along with the specific architecture pattern to build for that verdict and the reasoning that produced it, so the answer is auditable rather than a black-box recommendation.

## Tangible Impact

**Population**: individual developers and small teams building their first or second agentic AI product (chatbots, coding assistants, customer-support agents) who are confused about whether to add RAG, a memory layer, or both — the population writing and reading the recurring "what's the difference between RAG and agent memory" explainer posts (Oracle's blog, two independent dev.to posts, Amazon Bedrock AgentCore docs) that all surfaced independently within the same 30-day window.
**Mechanism**: Replaces another round of reading a vendor's own framing (which tends to favor whichever product that vendor sells, as Atlan's demo-CTA-laden skill illustrates) with a single vendor-neutral decision pass that asks the discriminating questions directly and returns a concrete, reasoned verdict plus the specific pattern to build — cutting the time spent reading explainer posts and reducing the risk of building the wrong layer (e.g. standing up a vector DB for simple cross-session continuity that a lightweight key-value store would have solved just as well).
**Measure**: time from "I don't know if I need memory or RAG" to a committed architecture decision, self-reported before vs. after using the checklist; rate of agreement between the checklist's verdict and an expert-reviewed ground-truth panel's verdict on a held-out set of realistic use-case descriptions; rate of later architecture reversal (built one, discovered mid-build they actually needed the other) among a cohort that used the checklist versus a baseline cohort that picked from a blog post alone.

## Why Now

Agent memory products (Mem0, Letta, Zep, Cognee, and several fresh Show HN launches) and RAG tooling have both matured into default, easy-to-adopt building blocks in 2025-2026, which is exactly why the category-boundary confusion has become acute now: builders have real, viable options for both and no neutral way to pick, rather than one obvious default from a year ago when memory layers barely existed as a packaged choice.

## Skill Angle

The entire project *is* the skill: given a short description of an agent's use case (what it does, whether it needs cross-session user-specific recall, whether it needs current external knowledge, roughly how much interaction volume accumulates), it walks the fixed set of discriminating questions and returns one of the four verdicts with the specific architecture pattern and the reasoning behind it — a one-shot judgment task with no persistent infrastructure, state, or running service involved, which is why this stays Format: SKILL rather than BOTH.

## MVP Sketch

2-4 weeks, 1 person: encode the decision logic as a structured question set (does the agent need to recall facts about a specific user/session across restarts? does it need current external-world knowledge not in its training data or available context? how much raw interaction volume accumulates per session? is the needed knowledge static and queryable, or does it require the agent to *remember being told something*?) mapped to the four verdicts, validate against Atlan's existing skill's own test cases plus 10-15 freshly written realistic scenarios reviewed by a practitioner for face validity, and refine the question set until verdicts match expert judgment on the validation set before calling it done.

## Risks & Open Questions

- Atlan's own skill already covers a lot of this ground; differentiation has to be real — vendor-neutral framing, versioned, and validated against a documented test set — not just a rebrand of the same four-verdict structure, or this doesn't clear the novelty bar a skill-synthesis pass would apply later.
- A four-verdict checklist risks oversimplifying genuinely ambiguous cases (an agent that would benefit from both at a scale too small to justify either's engineering cost); the "neither, your context window is enough" verdict needs real teeth, not just a nominal fourth option, or the tool will over-recommend infrastructure the way vendor-branded guidance tends to.
- Assembling expert-reviewed ground truth on ambiguous use-case descriptions is more human effort than it looks for a "2-4 week MVP" — validation quality depends on getting real practitioner review, not just internal plausibility checks.
- The strongest counter-evidence this might already be adequately solved: Amazon Bedrock AgentCore's docs already state the RAG-vs-memory distinction clearly in prose — worth confirming their docs don't already ship an interactive or structured version of this before building a competing one.
