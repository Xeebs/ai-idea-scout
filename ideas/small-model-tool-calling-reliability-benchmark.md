# Tool Call Cliff: A Shared Cross-Model Benchmark Harness for Small-LLM Tool-Calling Reliability

- **Status**: PUBLISHED
- **Date**: 2026-12-14
- **Topic**: Small & local models
- **Source**: research/2026-12-14-small-local-models.md · P3
- **Maturity verdict**: PARTIAL — Docker's own 21-model/3,570-test benchmark and an arXiv fine-tuning fix (2510.00229) exist, but multiple independent practitioner benchmarks (Docker, two separate dev.to authors, a Goose/MCP post, QuantaMind, PromptQuorum) disagree on where the reliability cliff actually sits and whether native tool-calling ever beats prompt-based parsing — no shared, re-runnable harness exists across them.
- **Format**: BOTH
- **Data Sources**: CONNECTED — any Ollama-served or OpenAI-compatible local inference endpoint (vLLM, llama.cpp-server; both mature, widely adopted today) to run candidate models against the harness's test battery, plus the user's own MCP tool-definition JSON (MANUAL fallback if the tools aren't already being served live by a running MCP server the harness can introspect).

## The Gap

Independent benchmarks keep landing on different, uncorroborated thresholds: a dev.to Llama-3B write-up places the cliff "around 7 billion parameters"; a separate dev.to Rust-coding-agent test found the qwen3/qwen2.5 boundary a better predictor than raw parameter count; Docker's own blog (21 models, 3,570 tests) reports tools invoked even for plain greetings and the wrong tool selected; a further dev.to comparison of 9B models found prompt-based tool parsing beating native tool-calling on an easy task tier. Each is a one-off test rig built by a different author with different scenarios — there is no shared benchmark a team can point their own model-and-tool-catalog combination at and get a comparable answer.

## The Project

A maintained, versioned benchmark harness that runs a battery of tool-calling scenarios (ranging from a single trivial tool to large multi-tool catalogs, per the related tool-catalog-size evidence in the same digest) against any locally-served candidate model, scoring both native function-calling and a prompt-based "describe tools in text, parse the reply" fallback side by side. It produces a reliability-vs-model-size curve and a recommendation (native vs. prompt-based) per model, publishing results to an open, re-runnable leaderboard so a new model release can be slotted in without re-deriving the whole test suite from scratch.

Core components: a scenario library (trivial/moderate/large-catalog tool sets, modeled on the three distinct failure styles the digest's evidence names — refusing to act, format confusion, retry loops), a dual-mode test runner (native tool-calling vs. prompt-based parsing against the same scenarios), and a scoring/leaderboard output comparable across runs and models.

## Tangible Impact

**Population**: Developers building local-first agentic tools — coding agents, home-automation assistants, MCP-based utilities — who must pick a small/local model to act as the agent's "hands." These are the exact builders cited in the digest's evidence already running their own bespoke, non-comparable test rigs (Docker's team, the two independent dev.to authors, the Goose/MCP and QuantaMind write-ups) to answer the same question separately.
**Mechanism**: Instead of each team burning days re-running an ad hoc comparison (and getting a different, uncorroborated answer each time, as the evidence shows), they point the harness at their own tool catalog and candidate models and get a comparable score and a native-vs-prompted recommendation, cutting the decision down from a bespoke research project to a single repeatable run.
**Measure**: (1) time-to-decision for model selection on a new project, measured against the multi-day bespoke test builds in the cited evidence; (2) correlation between the harness's predicted reliability score and a team's real-world tool-call success rate after deploying the recommended model; (3) number of independent teams/projects adopting the shared harness instead of writing a new one-off rig (tracked via repo stars/forks/issues once published).

## Why Now

Ollama and vLLM already standardize local model serving behind a common API, MCP has become the dominant tool-definition format agents are tested against, and the raw disagreement in the last 30 days' evidence (four independent benchmarks, four different conclusions) shows the community is actively trying to answer this question right now with no shared instrument — the harness just needs to exist to end the fragmentation.

## Skill Angle

A companion skill takes a user's MCP tool-definition JSON and a shortlist of candidate local models, and — using the harness's published scenario results as reference data — produces a one-shot diagnostic: likely failure mode per candidate (refusal, format confusion, retry loop), a native-vs-prompted-parsing recommendation, and a confidence-weighted pick. This differs from the project: the project is the actual re-runnable test infrastructure that generates new reliability data; the skill is a quick judgment call for someone who wants a recommendation now without running the full harness themselves.

## MVP Sketch

Scope: a CLI harness supporting 5–8 candidate local models and 3 tool-catalog sizes (1 tool, 5 tools, 20+ tools), testing both native tool-calling and prompt-based parsing, scoring against the three named failure styles. Stack: Python, Ollama's REST API, a fixed MCP-shaped tool-definition fixture set. The validating experiment: run the same fixed scenario set against models already disagreed-upon in the cited evidence (e.g., a Qwen2.5 vs. qwen3 pair, plus a sub-3B model) and check whether the harness's results corroborate, refine, or contradict the existing fragmented claims.

## Risks & Open Questions

- The strongest reason this might already be solved: Docker's 21-model/3,570-test benchmark is substantial — if it's actively maintained and extended rather than a one-time post, a harness project should extend/fork it rather than duplicate it; this needs a direct check before build.
- Tool-calling reliability may be too model-version-sensitive to produce a stable leaderboard — frequent model updates could make last month's results stale faster than the harness can be re-run.
- The arXiv fine-tuning fix (2510.00229, +46% on MCP-Bench) suggests the "right" long-term answer is fine-tuning, not model selection — the harness should be framed as a selection/diagnosis tool, not a claim that any off-the-shelf small model is reliable enough as-is.
- No single ground-truth measure of "reliability" exists across the four cited sources; the harness's scoring rubric itself needs to be transparent and contestable, not presented as the final word.
