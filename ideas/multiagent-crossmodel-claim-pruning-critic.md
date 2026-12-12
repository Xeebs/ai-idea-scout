# Fact Prune: A Reusable Cross-Model Claim-Pruning Critic Against External Ground Truth

- **Status**: PROPOSED
- **Date**: 2026-12-12
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-12-multi-agent-architectures.md · P6
- **Maturity verdict**: PARTIAL — related fragments exist (`mgbec/multi-agent-runtime-with-evals` has critic scores + retries but no pruning; `csgen/SafeSieve` has progressive communication pruning research but no critic-vs-truth grading; an arXiv 2026 paper covers heterogeneous-LLM critics for math reasoning but no pruning/general framework) but no combined, general-purpose library packages a different-model critic grading against external ground truth with automatic claim-pruning as a reusable component.
- **Format**: BOTH — the always-on pipeline integration (wrap every primary-agent output with a cross-model critic pass before it ships) is infrastructure; a standalone skill that takes one draft output plus a named ground-truth source and returns the pruned, citation-backed version is a separable one-shot task.
- **Data Sources**: CONNECTED — the critic reads (a) the primary agent's generated output directly from the pipeline it sits in (no manual paste needed once integrated), and (b) an external, named ground-truth source per deployment: Wikipedia's API, a web search API, or a team's own documentation/knowledge-base API. All of these are mature, existing connectors; the project's own contribution is the grading-and-pruning logic that sits between the critic's verification call and the final pruned output, not the ground-truth lookup itself.

## The Gap
A GitHub PR in `anoushm/movie-tracker-api` ("014: multi-agent turn - resolver + Copilot critic (Haiku 5.5) via MAF workflow", 2026-12-04, 1 reaction/6 comments) shows a hand-rolled implementation: a Copilot-backed critic running a *different* model (Claude Haiku 5.5) grades the primary agent's generated content against Wikipedia and drops claims it can't support. This is real, working evidence of the pattern's value, but it's a one-off hack inside a single small side project — no packaged, reusable version of "different model + external ground truth + automatic claim pruning" exists anywhere in the gap-analyst's search.

## The Project
A middleware critic that wraps any primary agent's text output with a second pass, run by a deliberately different model family than the primary agent, that: (1) extracts the individual factual claims from the output, (2) looks each one up against a configured external ground-truth source, (3) classifies each claim as supported, contradicted, or unverifiable, and (4) returns the output with unsupported/contradicted claims stripped or flagged inline, rather than letting the whole output stand or fall as one blob. The cross-model requirement is deliberate — a same-model critic shares the primary model's blind spots and confabulation patterns, where the PR's evidence shows a different model catching things the primary model's own self-review would miss.

Components: a claim extractor that segments output into checkable factual assertions versus opinion/style content (so pruning doesn't mangle non-factual text); a ground-truth adapter layer (Wikipedia API, web search, or a team's own KB, pluggable per deployment); a cross-model grading call that scores each claim supported/contradicted/unverifiable with its evidence citation; a pruning policy (strip, flag-inline, or escalate-to-human per claim-type and confidence) instead of one blanket pass/fail.

## Tangible Impact
**Population**: Small teams and solo builders shipping agent-generated content that makes checkable factual claims — the exact shape of the `anoushm/movie-tracker-api` builder's own project (a feature that generates "funny facts" about movies) and the broader population of builders adding LLM-generated trivia, summaries, or explanatory content to an app who today either skip verification entirely or hand-roll a version of this PR's pattern from scratch per project.
**Mechanism**: Today, a false or confabulated claim either ships as-is or an engineer re-derives the cross-model-plus-ground-truth-plus-pruning loop by hand, as this PR did. A packaged critic turns that into a drop-in pipeline stage: the primary agent's output gets independently fact-checked by a model that doesn't share its blind spots, and only unsupported claims get removed or flagged, rather than discarding or trusting the whole output.
**Measure**: (1) Precision/recall of the critic's supported/contradicted/unverifiable classification against a hand-labeled claim set with known ground truth. (2) Reduction in unsupported claims shipped to end users, before vs. after adoption, on a fixed content-generation benchmark. (3) False-prune rate — how often a genuinely correct claim gets wrongly stripped, since over-pruning is its own failure mode worth tracking separately from under-pruning.

## Why Now
Cheap, fast "different model" options (small/distilled models like Haiku-class and Copilot-backed critics) are now genuinely usable as a second-pass critic without doubling a project's primary-model cost, and mature ground-truth APIs (Wikipedia, general web search) are stable, well-documented targets to grade against — the PR evidence shows this is already cheap enough for a side-project builder to hand-roll today, which means packaging it removes the only remaining barrier, which is effort.

## Skill Angle
Given a draft output plus a named ground-truth source (a pasted reference document, or "check against Wikipedia"), run the claim-extraction-and-grading procedure once and return the pruned or flagged version with citations — useful standalone for anyone who wants this fact-check pass without wiring up the full always-on pipeline integration.

## MVP Sketch
2–3 weeks, 1–2 people: build the claim extractor and a single ground-truth adapter (Wikipedia API), wire a cross-model grading call (a cheap/fast model grading a different primary model's output), and test against a constructed set of 20–30 generated passages with deliberately injected false claims mixed with true ones. Experiment: measure precision/recall of the prune decision against the known-injected ground truth; if the cross-model critic doesn't meaningfully outperform a same-model self-review baseline on this set, that's worth knowing before building the rest.

## Risks & Open Questions
- Claim extraction itself is an unsolved-in-general NLP problem at the edges (implicit claims, hedged language) — the pruning policy needs to degrade gracefully (flag rather than silently strip) when extraction confidence is low.
- Ground-truth sources like Wikipedia are themselves imperfect and can lag reality, so the critic needs its own confidence/staleness signal rather than treating a ground-truth miss as automatically false.
- A major agent framework could ship a built-in "verify against source" node and absorb this before it gets packaged, since the underlying generator/critic building blocks are already common.
- The narrow prior art (one PR, no general library) means real demand density is thin — this is closer to "genuinely unbuilt and plausibly useful" than "proven high-demand," and should be validated against a second independent builder hitting the same wall before over-investing.
