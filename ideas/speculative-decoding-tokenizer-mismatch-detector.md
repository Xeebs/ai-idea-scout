# Draft Check: A Tokenizer-Compatibility Pre-Flight Detector for Speculative Decoding Draft Models

- **Status**: PROPOSED
- **Date**: 2026-12-15
- **Topic**: Small & local models
- **Source**: research/2026-12-15-small-local-models.md · P4
- **Maturity verdict**: PARTIAL — WebSearch for a dedicated detector/warning tool came up empty; only research methods that work around cross-vocabulary mismatch exist (TokenTiming, github.com/SeabirdShore/TokenTiming, using DTW to re-map draft/target distributions across vocabularies; OmniDraft, arXiv 2507.02659, an online n-gram cache for cross-vocab drafting). Both solve a different problem (making mismatched tokenizers work) rather than detecting/warning about the mismatch before anyone wastes a benchmark on it, and both are research-code releases, not integrated tooling in LM Studio/Ollama/llama.cpp.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the Hugging Face Hub API (mature, widely used today) to fetch `tokenizer.json`/`tokenizer_config.json` metadata for candidate draft/target model pairs without downloading the full weights; MANUAL fallback — the local file path to an already-downloaded GGUF/safetensors model's embedded tokenizer metadata, for pairs not hosted on the Hub.

## The Gap
LM Studio's own docs document the main/draft pairing and a sizing table (roughly a ~1B draft for a 7B main model), and practitioner write-ups report real speedups (one anecdote: Qwen3-14B Q4_K_M going from ~13 tok/s to ~35 tok/s with an Eagle3 draft) — but a tokenizer mismatch between draft and target silently kills the speedup with the server still running and no error raised. One guide notes Ollama "despite several community requests" still doesn't offer speculative decoding as a standard option — direct evidence people are actively hand-rolling this pairing and hitting exactly this gotcha without tooling to catch it up front.

## The Project
A pre-flight compatibility checker for draft/target model pairs. Given two model identifiers (local GGUF/safetensors paths or Hugging Face repo IDs), it extracts each model's tokenizer fingerprint — vocab size, special-token IDs, and a hash of the sorted vocabulary — and returns a PASS/WARN/FAIL verdict before a user downloads anything or runs a benchmark. A small crowd-seeded registry of known-good and known-bad pairings (drawn from LM Studio's documented ratios and community reports) lets the tool attach a rough expected-speedup estimate to common pairings, not just a binary compatibility flag.

Core components: a tokenizer-fingerprint extractor (reads HF `tokenizer.json`/config or local GGUF metadata), a compatibility-verdict engine (exact match = PASS, same family/different fine-tune = WARN, different vocab size or family = FAIL), and a small known-pairs registry seeded at launch and growing from community-submitted results.

## Tangible Impact
**Population**: Hobbyist and indie local-LLM users running GGUF models via Ollama, llama.cpp, or LM Studio who want faster local inference through speculative decoding — the exact audience named in this cycle's evidence (the DEV Community "I made my local LLM 3x faster" post, the Micro Center guide, and the Ollama feature-request threads). LM Studio alone reports millions of downloads, and draft-model pairing is a commonly attempted optimization among its power-user segment.
**Mechanism**: Today, discovering a tokenizer mismatch requires downloading two multi-gigabyte models and running a full benchmark, only to find the "speedup" never materializes — with nothing telling the user why. A few-second pre-flight lookup against public Hub metadata turns this into a check performed before any download, so bandwidth and time go only toward pairings that can actually work.
**Measure**: (1) time-to-first-successful-pairing for a new user, self-reported before vs. after adopting the tool; (2) false-positive/false-negative rate of the PASS/WARN/FAIL verdict against a held-out set of known-good and known-bad pairings drawn from documented tables and forum reports; (3) CLI downloads/GitHub stars and community-submitted registry entries within 3 months of release.

## Why Now
Speculative decoding adoption is accelerating — LM Studio documents it natively, Eagle3-style drafts are reporting real 2-3x speedups in practitioner write-ups — at the exact moment Ollama's own users are repeatedly asking for the feature and independently discovering this exact silent-failure mode by trial and error. The gap is active and growing, not speculative.

## Skill Angle
Given two model identifiers a user is considering pairing as draft+target (local paths or HF repo IDs), a companion skill fetches each model's tokenizer config from the Hub without downloading the full weights, compares vocab size/family/special tokens, and returns a plain-language verdict (compatible / likely degraded / incompatible) plus, where available, a known community-reported speedup for that exact or a similar pairing. This differs from the project: the skill is a quick advisory lookup before committing to a multi-gigabyte download; the project is the full pre-flight tool that also validates already-downloaded local models and maintains the growing known-pairs registry.

## MVP Sketch
2-3 weeks, 1 person: a Python CLI that reads two local GGUF files' embedded tokenizer metadata (or two HF repo IDs via the `huggingface_hub` API) and diffs vocab size, special-token IDs, and a SHA-256 of the sorted vocabulary, printing PASS/WARN/FAIL. Validate against roughly 15 known pairings (5 confirmed-fast from LM Studio's docs/community reports, 5 confirmed-mismatched from forum complaints, 5 untested) and check the tool's verdicts line up with reported real-world outcomes.

## Risks & Open Questions
- The strongest reason this might already be solved: if LM Studio or llama.cpp quietly performs this exact check internally without surfacing it as a user-facing feature, a standalone tool would be redundant — worth checking their source directly before building.
- A PASS verdict on tokenizer compatibility doesn't guarantee a high acceptance rate; real speedup also depends on how well-aligned the draft and target output distributions are, which tokenizer matching alone can't capture.
- GGUF embedded tokenizer metadata isn't always complete or consistent across different quantization tools, which could produce false verdicts from metadata-extraction bugs rather than genuine incompatibility.
- A separate tutorial found in this cycle's research suggests Ollama may have since added native MTP-based speculative decoding support — if Ollama ships its own built-in compatibility check soon, this tool's audience narrows to llama.cpp/LM Studio users.
