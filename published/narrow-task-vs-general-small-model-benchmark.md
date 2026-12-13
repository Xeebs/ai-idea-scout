Every narrow-task small model ships with the same implicit pitch: "we scoped this to one job, so it's better at that job than the general model you're already running." Nobody has actually checked. Not the model card, not a third-party benchmark, not a single production writeup — the claim just sits there, untested, while developers pick between a brand-new 4B autocomplete model and the general chat model everyone already trusts based on nothing but a release blog post.

## The Gap

In the last 30 days, two small models shipped with exactly this pitch: Hence-mini (4B and 9B, Apache 2.0, built specifically for autocomplete) and Olmicro (a small, efficient hybrid model, built in the open). Both are scoped-down, "do one thing well" releases rather than general-purpose chat models — and both landed with zero independent benchmarking behind them. A WebSearch check of BenchLM's own tracking pages for Hence-mini 4B and 9B turned up no sourced benchmark rows at all ("no public score or rank"), and no independent adoption writeups surfaced for either model, or for Olmicro under that name. So the actual question a developer needs answered — does scoping a small model to one task really beat using a general small model at that same task? — is live, answerable with real shipped artifacts, and currently unaddressed by anyone.

That's a genuinely open gap, not a gray area: two fresh releases, zero third-party verification, and an industry habit of taking "built for this task" at face value.

## The Project

The fix isn't another leaderboard chasing general chat-quality scores — it's a benchmark harness that runs on a developer's *own* real work. Concretely: it takes a narrow-task model (the Hence-mini class) and a comparably-sized general small chat model (a Qwen, Llama, or Gemma small variant at matched parameter count) and scores them side by side against the developer's actual completion history — not a synthetic eval set, but real prompt-context-and-accepted-completion pairs pulled straight from their editor. It reports acceptance-rate-equivalent quality, latency, and resource footprint together, because a narrow model winning on speed while losing on quality (or vice versa) is exactly the kind of result a single composite score would hide.

The harness is seeded once per task category — autocomplete first, since that's what both of this window's releases target — and designed to be re-run every time the next narrow-task model shows up claiming the same thing. Four pieces make it work: a task-example store built from the user's own prompt/completion pairs; a model runner that executes both candidates at matched size; a scorer combining exact/fuzzy match against the user's accepted completion with an LLM-judge pass for near-misses; and a public leaderboard page, so the first real numbers on Hence-mini- or Olmicro-class releases come from a measured source instead of a vendor's own framing.

## Tangible Impact

**Population**: developers building or choosing editor/IDE autocomplete integrations for local-first coding tools (plugin authors for Continue.dev, Zed, JetBrains AI Assistant-style local backends, and indie local-LLM-coding-tool builders on r/LocalLLaMA) who currently have to guess between a brand-new narrow-task release and a general small model with no independent evidence either way; downstream, the end users of those editor plugins whose completion quality and latency depend on that guess.

**Mechanism**: replaces "trust the narrow model's own framing, or default to the general model everyone already uses" with a measured answer on the developer's own real completion examples, so the choice between a 4B autocomplete-only model and a general small chat model stops being a coin flip made from a model card's marketing copy.

**Measure**: (1) completion-acceptance-equivalent score (match rate against the user's own accepted completions) for narrow vs. general model at matched size; (2) latency and VRAM/RAM footprint at matched quality, since a narrow model's only real advantage case is winning on both; (3) number of distinct task types (beyond autocomplete) the harness gets extended to and re-run count, as a proxy for whether the "is narrow actually better" question keeps recurring as new scoped releases ship.

Worth being honest about the risks here too. Ten to twenty examples per developer may simply be too few to reliably separate two similarly-capable small models — the MVP has to surface that limitation rather than quietly assume it away, and the same sample-size concern already shows up elsewhere in this project's own idea backlog for a related general-purpose eval tool. There's also a real chance a narrow model wins cleanly on latency and footprint while losing on quality, which any single composite score would paper over — the harness has to keep those numbers separate. And if either Hence-mini or Olmicro picks up real independent benchmarking on its own within the next few cycles, this project's first-mover edge simply shifts to whichever narrow-task model ships next; it doesn't disappear, but the target moves.

## Try It

No companion Claude Code skill exists for this idea yet — it's tagged Format: BOTH in the pipeline, meaning a skill version (a design-and-interpretation aid for setting up a fair one-off comparison, separate from the maintained benchmark tool itself) is a plausible future addition, but none has been written. For now, the project itself — the benchmark harness — is the thing to build or watch for.

Surfaced from `research/2026-12-13-small-local-models.md`, pattern `P4`.
