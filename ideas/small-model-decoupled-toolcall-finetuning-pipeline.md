# Split Objective: A Maintained Decoupled Fine-Tuning Pipeline for Small-Model Tool Calling

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Small & local models
- **Source**: research/2026-12-23-small-local-models.md · P1
- **Maturity verdict**: PARTIAL — the arXiv paper (2510.00229, "AgentFlux"/DualTune) reporting a 46% tool-calling accuracy improvement from decoupled tool-selection/argument-generation fine-tuning has a companion implementation, `github.com/efeslab/agentflux`, but it has only 21 stars and hasn't been pushed in over a year — a research-accompanying repo, not an adopted tool. No other GitHub search for "tool calling fine-tuning decoupled" / "function calling small model fine-tune" surfaced anything closer.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the user's own already-running local inference endpoint (Ollama or an OpenAI-compatible vLLM/llama.cpp-server, both mature and widely adopted today) to run the teacher model for synthetic data generation. MANUAL — the user's own tool/MCP schema definitions and a handful of example invocations as seed data, since the specific tool catalog being fine-tuned for is bespoke per project.

## The Gap
An arXiv paper reports that splitting small-model tool-calling fine-tuning into two separate objectives — one for picking the tool, one for generating its arguments — improved Qwen-2.5-7B accuracy by 46% over joint fine-tuning. Independently, Docker's 21-model benchmark and a dev.to Rust-coding-agent test both found model family mattered more than parameter count for tool-calling reliability, meaning practitioners are still doing ad hoc model selection rather than adopting this training fix. The one implementation of the fix is a stalled, 21-star research repo untouched for over a year.

## The Project
A maintained, config-driven fine-tuning pipeline that implements the decoupled tool-selection/argument-generation objective for open small models, picking up where the stalled AgentFlux repo left off. A developer points it at their own tool/MCP schema and a local teacher model, and it generates synthetic training data, runs the two-objective LoRA fine-tune, and evaluates the result against the stock model on held-out tool-calling scenarios — turning a one-paper research result into something a team actually reaches for instead of rebuilding from scratch or picking models by trial and error.

Components: a synthetic-data generator (teacher-model-driven, reusing the original paper's approach), a dual-objective LoRA training loop (selection head + argument-generation head), and an evaluation harness comparing decoupled-fine-tuned vs. stock-weight tool-calling accuracy on the user's own tool catalog.

## Tangible Impact
**Population**: Small teams building offline-first or cost-sensitive agentic tools on open-weight 3B–8B class models — coding assistants, home-automation hubs, embedded/robotics controllers — who need reliable tool-calling without paying cloud frontier rates. These are the exact builders visible in Docker's 21-model benchmark and the dev.to Rust-agent write-ups, currently doing ad hoc model-family selection instead of fine-tuning.
**Mechanism**: Today these teams either accept the accuracy ceiling of off-the-shelf small models (picking one model family over another by trial and error) or would need to reimplement AgentFlux's stale approach themselves from a research repo. A maintained pipeline collapses that into a config-driven fine-tune, making the paper's +46% improvement margin something a team can actually capture.
**Measure**: (1) tool-calling accuracy delta (decoupled-fine-tuned vs. stock weights) on a team's own held-out tool/task set; (2) reproduction of the published +46% improvement on the original MCP-Bench benchmark as a sanity check; (3) number of independent teams/projects adopting the pipeline vs. hand-rolled ad hoc model selection, tracked via repo stars/forks/issues.

## Why Now
Open small models (Qwen2.5/3, Llama-3 class) are now routinely deployed as agent "hands," consumer GPUs and LoRA tooling (Unsloth, axolotl) make fine-tuning cheap, and the one paper proving a decoupled-objective fix (+46%) has a companion repo that's already stalled at 21 stars and a year with no push — the fix exists in principle but nobody has matured it into something teams reach for instead of rebuilding ad hoc.

## Skill Angle
Given a user's existing tool/MCP schema and a sample of their current tool-calling failures (misrouted calls, malformed arguments), a companion skill diagnoses whether the failures are selection errors (wrong tool picked) or generation errors (right tool, bad arguments) — the exact split the decoupled training approach addresses — and recommends whether decoupled fine-tuning is likely to help before a user commits GPU time to the full pipeline. This is a one-time diagnostic judgment call; the project is the actual training infrastructure that executes the fix.

## MVP Sketch
3-4 weeks, 1-2 people. Fork/extend `efeslab/agentflux`'s synthetic-data-generation and LoRA-per-tool decoupled training approach into a maintained, config-driven CLI (Python, Unsloth for LoRA, Ollama/vLLM for serving). Validate by reproducing the paper's MCP-Bench Qwen-2.5-7B result as a regression test, then running the same pipeline against a second, different tool catalog to confirm the improvement generalizes rather than just replicating the one published number.

## Risks & Open Questions
- The strongest reason this might not be worth building: if the +46% result doesn't replicate cleanly outside MCP-Bench, the core value proposition collapses to a research curiosity — the MVP's first job is checking this before investing in packaging.
- Decoupled training adds pipeline complexity (two training signals instead of one); if a newer small-model generation closes most of the gap on its own (model-family effects the digest's evidence shows already dominating parameter count), the marginal benefit may shrink faster than the project can mature.
- A well-resourced open-model lab (e.g., Alibaba's Qwen team) could fold a decoupled-training recipe directly into their own fine-tuning cookbook, pre-empting a standalone tool's differentiation.
- The approach has only ever been validated on Qwen-2.5-7B; generalization to other model families and smaller (<3B) sizes is unverified and could fail differently on each architecture.
