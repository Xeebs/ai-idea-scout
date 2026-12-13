# MoE Fast Lane: A Community-Maintained Consumer-GPU Compatibility Layer for New Sparse-MoE Releases

- **Status**: EXPLORING
- **Date**: 2026-12-13
- **Topic**: Small & local models
- **Source**: research/2026-12-13-small-local-models.md · P3
- **Maturity verdict**: PARTIAL — confirmed via WebSearch that vLLM's official day-0 FP8 recipe needs ~39.7GB (doesn't fit a 24GB consumer card; the smallest officially-sized GPU is H100-class) and SGLang's deploy guide targets B200-class cloud instances only. Two community PRs (`syv-ai/HyperQwen` #499, 24 comments; `Niko1221/Strata` #8211, 60 comments, 106 commits) are independently re-solving "run Qwen4-35B-A3B on one 24GB card" with their own patch series, but both are still mid-review/unmerged — no shared, maintained fix exists yet.
- **Format**: BOTH — the maintained patch pipeline is ongoing infrastructure; a one-shot "which config fits my GPU for this specific model" recommendation is a separable advisory task.
- **Data Sources**: CONNECTED — reads a target model's architecture metadata (expert count, active-parameter count, layer sizes) directly from the Hugging Face Hub API (mature, already used by comparable tools) to determine what patching a given sparse-MoE release needs, and detects the user's actual GPU via `nvidia-smi`/`rocm-smi` (mature, OS-native) rather than asking the user to self-report either. No manual data entry beyond picking which model to target.

## The Gap
Two separate, well-resourced community efforts — HyperQwen (its own base/patch series/converter/launcher because the model needs a newer vLLM than the project's main pin) and Strata (a 106-commit, 60-comment consolidated CUDA stack spanning RTX 20-50 series) — are independently re-deriving the same thing within days of each other: how to fit Qwen4-35B-A3B's sparse-MoE architecture onto a single 24GB consumer card. Neither has shipped a stable release; neither is the other's dependency. The practical fallback path today (llama.cpp/Ollama with a manually-selected UD-IQ4_XS quant) needs hand-tuning per machine to avoid spilling into system RAM, per a third-party guide cited in the digest.

## The Project
A maintained compatibility pipeline that tracks new sparse-MoE model releases, auto-detects what single-consumer-GPU support requires (quant level, kernel patches, VRAM-vs-expert-offload tradeoffs), and ships a verified, benchmarked config within days of a model's release instead of leaving it to whichever community PR happens to get unblocked first. Rather than hand-patching one engine's source tree per model, the pipeline wraps existing, mature backends (llama.cpp, vLLM, Ollama) and publishes a tested recipe (quant file, launch flags, expected tokens/sec and VRAM headroom on named consumer cards) plus, where genuinely necessary, a thin, reviewed patch contributed upstream rather than forked indefinitely.

Components: a release-watch job against Hugging Face model releases flagged as sparse-MoE; an automated fit-check (expert count × active params vs. detected VRAM tiers: 16GB/24GB/32GB); a benchmark harness run on real consumer cards before a recipe is published; a recipe registry developers query by model name and GPU.

## Tangible Impact
**Population**: home-lab and enthusiast consumer-GPU owners running large open-weight models locally for coding-assistant or chat use on 16-24GB cards (RTX 3060/3090/4090-class) — the r/LocalLLaMA and r/LocalLLM communities that HyperQwen's and Strata's own PR comment threads (24 and 60 comments respectively, within days of each release) are drawn from — who today either wait on an unmerged PR, hand-tune a quant themselves, or give up and rent cloud GPU time for a model that's theoretically runnable on hardware they already own.
**Mechanism**: replaces "find the right unmerged community PR, or hand-tune a quant and hope it doesn't spill into system RAM" with a published, benchmarked recipe available within days of a new sparse-MoE release — turning a multi-day, patch-series-reading exercise into a lookup.
**Measure**: (1) median days from a new sparse-MoE model's release to a verified single-consumer-GPU recipe being published, targeting under a week versus the HyperQwen/Strata PRs' still-unmerged status weeks after their release; (2) measured tokens/sec and VRAM headroom on named cards (RTX 3090/4090) reproduced independently, not self-reported; (3) number of distinct models covered and recipe-registry lookups within 90 days, as a proxy for whether this replaces the ad hoc PR-hunting it's meant to.

## Why Now
Sparse-MoE architectures (Qwen4-35B-A3B and its class) are now a routine open-weight release pattern specifically sized to tempt consumer-GPU owners (large total params, small active-param compute cost), but official serving-engine support consistently targets datacenter-class GPUs first — creating a recurring, predictable gap this pipeline can get ahead of instead of reacting to after each release.

## Skill Angle
Trigger: a developer has a specific GPU and wants to know whether a newly-released sparse-MoE model will fit, and how, before downloading tens of gigabytes to find out. Inputs: the model name (or its Hugging Face page) and the user's GPU (auto-detected or named). Output: a fit verdict (fits natively / fits with quant level X / needs expert offload / doesn't fit) plus the specific launch command and expected throughput, drawn from the maintained recipe registry where one exists, or a best-effort estimate from the model's architecture metadata where it doesn't yet.

## MVP Sketch
2-4 weeks, 1-2 people: a script that pulls a target model's config.json from the Hugging Face Hub API, computes active-parameter VRAM footprint at common quant levels, and cross-references a small hand-built table of known-working llama.cpp/vLLM flags for 2-3 already-released sparse-MoE models (starting with Qwen4-35B-A3B, validated against the HyperQwen/Strata PRs' own findings). Experiment: reproduce HyperQwen's and Strata's claimed single-24GB-card results independently and publish the first registry entry before either PR merges.

## Risks & Open Questions
- This is a moving target by design — every new model architecture (different MoE routing, different expert granularity) may need genuinely new patching work, not just a config lookup, so the "maintained pipeline" promise requires real ongoing engineering, not just a registry.
- If vLLM or llama.cpp upstream ships day-0 consumer-GPU support for future sparse-MoE releases (closing the gap HyperQwen and Strata are patching around), this project's value shrinks to a historical archive.
- Reproducing claimed throughput numbers independently is essential — self-reported "fits on a 3090" claims are exactly what a sibling idea in this index (`consumer-gpu-world-model-verifier.md`) already exists to distrust in a different domain (world models, not LLM serving); this project should hold itself to the same bar.
- Contributing patches upstream rather than forking indefinitely requires real relationship-building with vLLM/llama.cpp maintainers, which is slower and less certain than just shipping a standalone fork.
