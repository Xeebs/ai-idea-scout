# Repair Match: Classifying Multi-Agent Failures Against a Verified-Repair Dataset

Every team running a multi-agent system in production has, at some point, stared at a failed run and started the diagnosis from zero — tracing tool calls, re-reading agent messages, guessing at a cause, and trying a fix with no idea whether anyone else has already seen this exact failure shape and solved it. That's not a tooling gap anyone invented for effect: it's just how multi-agent debugging works today, everywhere, for every team, every time. A dataset now exists that could change that. Almost nobody knows it's there, and nothing has been built on top of it yet.

## The Gap

In October 2026, a preprint called ARIA introduced something multi-agent debugging has never had: a data-driven framework pairing 3,953 failed multi-agent run/verified-repair pairs, drawn from over 24,000 raw trajectories. It's a genuinely new kind of artifact — not another failure taxonomy telling you *what kind* of failure you hit, but a dataset of failures matched to fixes that are actually confirmed to work. The catch is that it landed as exactly that and nothing more: a research snapshot. Its GitHub repo sits at one star, last pushed the day it came out. No GitHub project and no commercial product built on the dataset turned up in either search pass behind this. The related academic corpora — AgentFail (307 logs), StateMAS, and SymFail — confirm this is a live research niche with real momentum, but every one of them is the same story: data, no tool.

That's the actual gap. The raw material for a repair-lookup service exists for the first time ever, and the lookup service itself does not exist.

## The Project

The project is a classifier-plus-lookup tool: feed it a multi-agent run's failure trace, it extracts a structured failure signature using the taxonomies ARIA and its sibling datasets (AgentFail, StateMAS, SymFail) established, and it retrieves the nearest matching verified-repair pattern(s) — with an explanation of why that repair worked in the case it's matched against, not just a bare suggestion.

The part that actually matters is what ARIA itself doesn't do: ARIA is frozen the moment it was published. This tool's centerpiece is a feedback loop — teams that try a suggested repair record whether it actually worked, and that signal grows a living, de-duplicated, community-corrected corpus that keeps getting more accurate instead of going stale the way a one-time research dataset inevitably does.

Under the hood: trace ingestion adapters for OpenAI/Anthropic SDK call logs and LangGraph/CrewAI state dumps, a failure-signature extractor, nearest-neighbor retrieval over the combined deduped corpus, ranked repair suggestions, and the outcome-recording loop that closes it all.

**Data Sources**: Manual for the MVP — a user pastes a failed run's trace (tool calls, messages, error state) into the CLI matcher. A later always-on version would need connected ingestion adapters for OpenAI/Anthropic SDK call logs and LangGraph/CrewAI state dumps — none of which exist yet; building them is part of the project, not a dependency it can assume away.

## Tangible Impact

**Population**: Engineering teams operating multi-agent systems in production who currently debug new failures via ad hoc, from-scratch post-mortems — the pattern ARIA was explicitly built to replace — realistically the same large population of LangGraph/CrewAI production users whose inter-agent-misalignment failures already show up at scale in existing failure taxonomies (32.3% of 1,642 annotated traces per the Ema/Redis/orq.ai data cited elsewhere in this pipeline's research).

**Mechanism**: Today a multi-agent failure means manually tracing logs, hypothesizing a cause, and trying a fix with no record of whether a similar failure elsewhere was already solved. Matching against a maintained, growing verified-repair corpus turns "diagnose from scratch" into "check if this failure shape has a validated fix first," cutting time-to-repair for the likely large share of failures that are variations on previously-seen patterns.

**Measure**: (1) Share of a pilot team's new failures that match an existing repair above a confidence threshold, vs. requiring fresh diagnosis. (2) Median time-to-repair for matched vs. unmatched failures. (3) Repair-suggestion acceptance/success rate reported back by users, tracked as a corpus-quality signal over time.

## Try It

There's no companion Claude Code skill for this one — and that's worth being upfront about rather than glossing over. An earlier pass at packaging this as a skill returned a novelty failure: diagnose-and-repair for multi-agent traces is already covered by existing marketplace offerings (an "AI Agent Debugging & Repair Engineer" skill on Agensi, an "AI Orchestration Debugger" on findskill.ai, "When Agents Fail" on skills.sh, plus several adjacent triage/langgraph-error-handling skills). A thin prompt wrapper around trace diagnosis wasn't differentiated enough to be worth shipping. What's genuinely novel here — the verified-repair dataset and the living feedback loop on top of it — is infrastructure, not a prompt. It needs to be built as a real project with persistent storage and ingestion adapters, which is exactly what the project sketch above describes.

## Risks & Open Questions

- ARIA's dataset may skew toward failure types from its specific collection methodology and frameworks, and may not generalize to a given team's stack.
- A one-star, month-old repo is an easy target for a vendor's observability product to absorb before an independent tool gets traction — this could be moot within a quarter.
- Matching failure traces across different frameworks' log formats requires real per-framework adapter work, not a thin universal parser.
- Without real user feedback loops closing quickly, the corpus risks staying frozen and stale, which is the exact fate this project exists to avoid ARIA repeating.

Surfaced from `research/2026-11-12-multi-agent-architectures.md`, pattern `P2`.
