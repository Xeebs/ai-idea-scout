# Narrow or General: An Evaluated Production Benchmark for Task-Scoped vs. General Small Models

- **Status**: EXPLORING
- **Date**: 2026-12-13
- **Topic**: Small & local models
- **Source**: research/2026-12-13-small-local-models.md · P4
- **Maturity verdict**: OPEN — WebSearch confirmed BenchLM's own tracking pages for Hence-mini 4B/9B show zero sourced benchmark rows ("no public score or rank"), and no independent adoption write-ups surfaced for either Hence-mini or Olmicro under that name. No existing tool or writeup answers whether a narrow-task small model actually beats a general small model at the one task it's scoped for, in production.
- **Format**: BOTH — the maintained, re-runnable benchmark/leaderboard is a persistent artifact; a one-shot "which should I pick for my specific autocomplete workflow" recommendation is a separable advisory task.
- **Data Sources**: MANUAL (the user's own real completion examples: a handful of actual code-context-plus-accepted-completion pairs pulled from their own editor history, pasted or exported) + CONNECTED (candidate models are enumerated via the Hugging Face Hub API and/or a local Ollama install's `/api/tags` endpoint, both mature) — the task-specific examples must come from the user, since no generic API can substitute for "what my own autocomplete workflow actually looks like."

## The Gap
Hacker News surfaced two fresh, narrowly-scoped small model releases in the last 30 days — Hence-mini 4B/9B (Apache 2.0, autocomplete-only) and Olmicro (small, efficient hybrid, built in the open) — both released within the digest's window with zero independent benchmarking or adoption reports. The implicit claim behind every narrow-task release is that scoping a small model to one job beats using a general small chat model at that same job, but nobody has actually measured it: not the model cards, not a third-party benchmark, not a production adoption writeup.

## The Project
A reusable, task-specific benchmark harness that runs both a narrow-task model (Hence-mini-class) and a comparably-sized general small chat model (Qwen/Llama/Gemma small variants) against a developer's own real completion examples, scoring acceptance-rate-equivalent quality (does the completion match or get accepted over the reference), latency, and resource footprint side by side — instead of trusting either model's own framing of "built for this task" as proof it's actually better at it. The harness is seeded once per task type (autocomplete first, since that's what the digest's releases target) and is re-runnable against future releases in the same narrow-task category.

Components: a task-example store (the user's own prompt-context + accepted-completion pairs); a model runner against both narrow-task and general candidates at matched parameter size; a scorer (exact/fuzzy match against the accepted completion, plus a secondary LLM-judge pass for near-misses); a public leaderboard page so the first published numbers for Hence-mini/Olmicro-class releases come from this tool, not a vendor's own unverified claim.

## Tangible Impact
**Population**: developers building or choosing editor/IDE autocomplete integrations for local-first coding tools (plugin authors for Continue.dev, Zed, JetBrains AI Assistant-style local backends, and indie local-LLM-coding-tool builders on r/LocalLLaMA) who currently have to guess between a brand-new narrow-task release and a general small model with no independent evidence either way; downstream, the end users of those editor plugins whose completion quality and latency depend on that guess.
**Mechanism**: replaces "trust the narrow model's own framing, or default to the general model everyone already uses" with a measured answer on the developer's own real completion examples, so the choice between a 4B autocomplete-only model and a general small chat model stops being a coin flip made from a model card's marketing copy.
**Measure**: (1) completion-acceptance-equivalent score (match rate against the user's own accepted completions) for narrow vs. general model at matched size; (2) latency and VRAM/RAM footprint at matched quality, since a narrow model's only real advantage case is winning on both; (3) number of distinct task types (beyond autocomplete) the harness gets extended to and re-run count, as a proxy for whether the "is narrow actually better" question keeps recurring as new scoped releases ship.

## Why Now
Purpose-built small models scoped to one narrow task are now a routine release pattern (two in this single 30-day window), explicitly positioned as superior to general small models at their one job — but every release so far has shipped with zero independent verification of that claim, making this the first cycle where the question is both live and answerable with real released artifacts to test.

## Skill Angle
Trigger: a developer is deciding between a newly-released narrow-task small model and a general small model they already use, for a specific recurring task. Inputs: 5-15 of the user's own real task examples (prompt/context plus what a good output looks like) and the names of the two candidate models. Output: a recommended evaluation protocol (what to hold constant, what counts as a fair win, what sample size is defensible) plus, if the user can run both models locally, a drafted comparison report — a one-time design-and-interpretation aid, separate from the maintained, re-runnable benchmark/leaderboard itself.

## MVP Sketch
2-3 weeks, 1-2 people: a CLI that takes a user's exported autocomplete-acceptance log (or a small hand-built set of 10-20 examples), runs Hence-mini-4B and a matched-size general model (e.g. Qwen2.5-Coder-3B or similar) against each, scores exact/fuzzy match plus latency, and prints a side-by-side table. Validate by recruiting a handful of r/LocalLLaMA users already using local autocomplete to run it against their own real editor history and checking whether the harness's verdict matches their own prior hands-on impression.

## Risks & Open Questions
- Ten to twenty examples per user may be too few to reliably distinguish two similarly-capable small models — the MVP experiment needs to surface this rather than assume it away, echoing the same sample-size risk this index's `personal-hardware-aware-eval-set-generator.md` already flags for its own general-purpose version of this problem.
- A narrow-task model could legitimately win on latency/footprint while losing on quality (or vice versa) — the benchmark must report both, not collapse them into one misleading composite score.
- If Hence-mini or Olmicro gets real independent adoption and benchmarking within the next few cycles anyway, this project's first-mover value narrows to the next narrow-task release instead.
- Olmicro and Hence-mini may not actually share a comparable "general model equivalent" at the exact same parameter count, complicating a strictly matched-size comparison.
