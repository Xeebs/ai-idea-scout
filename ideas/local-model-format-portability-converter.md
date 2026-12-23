# One Model, Every Runtime: A Unified Conversion Layer Across GGUF/MLX/ONNX/LiteRT-LM/MLC

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Small & local models
- **Source**: research/2026-12-23-small-local-models.md · P5
- **Maturity verdict**: PARTIAL — one narrow point solution, `acampkin95/gguf-to-mlx` (1 star, stale since July 2026), does a one-way GGUF→MLX conversion only. Google's LiteRT unifies only within its own ecosystem. A `microsoft/onnxruntime-genai` GitHub discussion shows a user explicitly requesting GGUF support, declined because the project is ONNX-native. No cross-format abstraction layer across GGUF/MLX/ONNX/LiteRT-LM/MLC exists.
- **Format**: PROJECT — a conversion/deployment pipeline that needs to track each target runtime's own format changes over time, not a one-shot judgment task.
- **Data Sources**: CONNECTED — the Hugging Face Hub API (mature, widely used) and/or a local filesystem path to fetch the source model's weights and config, plus each target runtime's own open conversion tooling (llama.cpp's GGUF converter, Apple's mlx-lm, Microsoft's ONNX exporter, Google's LiteRT converter, MLC's model-builder) as the actual conversion backends this project orchestrates rather than reimplements.

## The Gap
2026 comparison guides (MLX vs GGUF on Apple Silicon, GGUF vs AWQ vs GPTQ vs MLX) independently report MLX running 15-40% faster with ~10% less memory than GGUF at the same quant level on Apple Silicon, but explicitly note "MLX being Apple-only is fine until it is not" — portability is the cited pain point. A mobile case study separately notes LiteRT-LM, MLC LLM, and Gemini Nano each require different, incompatible deployment paths for the same underlying task. Every source confirms the fragmentation; none describes or links to a converter spanning GGUF, MLX, ONNX, and mobile runtimes.

## The Project
An orchestration layer that takes one source model (from Hugging Face Hub or a local path) and, in one pass, produces validated artifacts for every requested target runtime format by invoking each ecosystem's own native converter — llama.cpp for GGUF, mlx-lm for MLX, the relevant exporter for ONNX — rather than reimplementing conversion logic itself. Each output is validated against the source model on a fixed eval set before being reported as ready, so a developer gets a cross-platform model build the way `docker buildx` gives a cross-architecture container build, instead of learning and running each ecosystem's toolchain separately.

Components: a format-detection/dispatch layer routing to each native converter, a validation harness comparing output quality/perplexity per target against the source model, and a manifest reporting which targets succeeded, failed, or degraded.

## Tangible Impact
**Population**: Indie and small-team developers building a local-model feature that must run across more than one hardware target in the same product — for example, a macOS build wanting MLX's Apple Silicon speed alongside a cross-platform Windows/Linux build needing GGUF, or a mobile app wanting LiteRT-LM on Android alongside a desktop MLC build. Not hobbyists picking one format for one machine, but builders shipping to more than one.
**Mechanism**: Today this population either picks one format and accepts a worse experience on other platforms, or manually reconverts and re-validates the model once per target format using each ecosystem's own separate toolchain and quirks — the exact situation the `onnxruntime-genai` discussion shows a user hitting and being turned away from. A single orchestration layer producing validated artifacts for every target format in one pass removes that per-platform manual-reconversion tax.
**Measure**: (1) number of target formats successfully produced and validated from one source model in one run, vs. the current one-tool-per-format status quo; (2) wall-clock time to add support for a new target platform to an already-shipped model, tool vs. manual reconversion; (3) number of independent projects adopting the layer across more than one target format — the real test of whether it solves the cross-platform case, not just wraps one converter.

## Why Now
2026's comparison guides confirm format fragmentation is now a mainstream pain point rather than an edge case, mobile runtimes (LiteRT-LM, MLC, Gemini Nano) have multiplied the number of incompatible deployment paths for the same underlying model, and every individual conversion tool is mature enough on its own that the only missing piece is the orchestration layer tying them together.

## MVP Sketch
3-4 weeks, 1-2 people. A Python CLI that takes a Hugging Face model ID or local path, runs it through the relevant native converter for each requested target format (starting with GGUF, MLX, and ONNX — the three with the most mature standalone tooling), validates each output against the source model on a small fixed eval set (perplexity or task accuracy, whichever is cheaper per format), and reports pass/fail plus any quality degradation per target. Validating experiment: take one popular open model, produce all three target formats, and confirm the resulting GGUF and MLX artifacts actually match the quality/speed characteristics the existing comparison guides report for hand-converted versions of the same model.

## Risks & Open Questions
- The strongest reason this might be unworkable: if the underlying formats' feature sets have genuinely diverged (quantization schemes, architecture support) such that a given model simply can't convert cleanly to a given target, no orchestration layer can paper over that — the MVP's validation step exists specifically to surface this early rather than claim universal conversion.
- `microsoft/onnxruntime-genai`'s explicit refusal to add GGUF support signals real technical or philosophical resistance from at least one ecosystem's maintainers; this project orchestrates existing open converters rather than needing upstream cooperation, but should verify no license/API restriction blocks doing so for each target.
- Mobile targets (LiteRT-LM, MLC) require a heavier toolchain than desktop GGUF/MLX per the cited case study; the MVP intentionally excludes them for v1 scope, but the project's stated value proposition (universal portability) stays incomplete until they're added.
- A major vendor (Google extending LiteRT, or Hugging Face itself) could ship first-party cross-format conversion — a stronger, better-resourced version of the same idea — and should be checked for at build time.
