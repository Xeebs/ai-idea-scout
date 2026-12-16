# Tool Call Cliff: A Shared Cross-Model Benchmark Harness for Small-LLM Tool-Calling Reliability

Ask four different people where small local models stop being reliable enough to act as an agent's "hands," and you'll get four different, mutually contradicting answers — each backed by its own one-off test rig nobody else can rerun. That's not a knowledge gap, it's a measurement gap, and right now every team picking a local model for tool-calling is quietly re-litigating a question four other teams already tried and failed to settle.

## The Gap

In the last 30 days, the disagreement has been remarkably public. A dev.to benchmark on Llama-3B places the tool-calling reliability cliff "around 7 billion parameters." A separate dev.to write-up testing a Rust coding agent across seven models found that the qwen3/qwen2.5 boundary predicted success far better than raw parameter count did — and it documented three distinct failure styles along the way: the model refusing to act at all, garbling the output format, or getting stuck retrying. Docker ran its own sweep — 21 models, 3,570 tests — and found models invoking tools for plain greetings and picking the wrong tool outright, landing on Qwen 8B/14B as its favorite. And a fourth dev.to comparison of 9B models found something that cuts against the whole "just go bigger" instinct: prompt-based tool parsing (describe the tools in text, parse the reply yourself) beat native function-calling on an easy task tier.

Four credible, independently-run benchmarks. Four different conclusions about where the line is and which approach wins. None of them share a test harness, a scenario set, or a scoring method, which means none of their results are actually comparable to each other — they're four snapshots of four different tests, not four data points on the same curve. An arXiv paper (2510.00229) even proposes a fine-tuning fix that gets +46% on MCP-Bench for Qwen-2.5-7B, which tells you the underlying problem is real and unsolved, not a benchmarking artifact. What's missing isn't more one-off evaluation — it's a shared, re-runnable instrument everyone can point their own model-and-tool-catalog combination at and get an answer that means the same thing it meant when someone else ran it.

## The Project

The idea is a maintained, versioned benchmark harness, not another blog-post test. It runs a fixed battery of tool-calling scenarios — spanning a single trivial tool all the way up to large multi-tool catalogs — against any locally-served candidate model, and it scores both native function-calling and the prompt-based "describe tools in text, parse the reply" fallback side by side on the identical scenarios. The output is a reliability-vs-model-size curve plus a concrete native-vs-prompted recommendation per model, published to an open, re-runnable leaderboard so a new model release can be slotted into the comparison without anyone re-deriving the whole test suite from scratch.

Three pieces make it work: a scenario library built around the three failure styles the evidence actually documented (refusing to act, format confusion, retry loops) across trivial, moderate, and large tool catalogs; a dual-mode test runner that fires the same scenarios at both native tool-calling and prompt-based parsing; and a scoring and leaderboard layer that makes results from different runs and different models actually comparable — the one thing none of the four cited benchmarks currently offer each other.

## Tangible Impact

**Population**: Developers building local-first agentic tools — coding agents, home-automation assistants, MCP-based utilities — who must pick a small/local model to act as the agent's "hands." These are the exact builders cited in the digest's evidence already running their own bespoke, non-comparable test rigs (Docker's team, the two independent dev.to authors, the Goose/MCP and QuantaMind write-ups) to answer the same question separately.

**Mechanism**: Instead of each team burning days re-running an ad hoc comparison (and getting a different, uncorroborated answer each time, as the evidence shows), they point the harness at their own tool catalog and candidate models and get a comparable score and a native-vs-prompted recommendation, cutting the decision down from a bespoke research project to a single repeatable run.

**Measure**: (1) time-to-decision for model selection on a new project, measured against the multi-day bespoke test builds in the cited evidence; (2) correlation between the harness's predicted reliability score and a team's real-world tool-call success rate after deploying the recommended model; (3) number of independent teams/projects adopting the shared harness instead of writing a new one-off rig (tracked via repo stars/forks/issues once published).

## Try It

There's no companion skill for this one yet — the core value here is the re-runnable benchmark infrastructure itself, not a one-shot prompt task, so it's filed as a build-it project rather than a Claude Code skill. (A different idea in this pipeline, the small-model tool-call failure diagnostics skill, solves an adjacent but distinct problem — triaging a single already-failed tool call — rather than running this comparative benchmark; don't confuse the two.)

## Worth Knowing Before You Build

The strongest reason this might already be solved: Docker's 21-model/3,570-test benchmark is substantial. If it turns out to be actively maintained and extended rather than a one-time post, the right move is to fork and extend it, not duplicate it — that needs a direct check before anyone writes a line of harness code. Beyond that, tool-calling reliability may simply be too version-sensitive for a leaderboard to stay useful; frequent model updates could make last month's results stale faster than the harness can be rerun. And the arXiv fine-tuning fix suggests the durable answer may be fine-tuning rather than model selection at all — which means this harness should be framed as a selection-and-diagnosis tool, not a claim that any off-the-shelf small model is "reliable enough" as-is. There's also no ground-truth measure of "reliability" shared across the four cited sources, so the harness's own scoring rubric needs to stay transparent and contestable rather than presented as a final word.

---

Surfaced from `research/2026-12-14-small-local-models.md`, pattern `P3`.
