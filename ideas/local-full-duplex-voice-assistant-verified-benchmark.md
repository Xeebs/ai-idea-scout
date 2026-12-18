# DuplexCheck: An Independent Verified Benchmark and Shared Core Library for Local Full-Duplex Voice Assistants

- **Status**: PROPOSED
- **Date**: 2026-12-18
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-18-voice-multimodal-agents.md · P4
- **Maturity verdict**: PARTIAL (10+ independently-maintained repos — speakrail/speakrail and forks, HartBrook/dulcet, aspelund/earshot, leo007-htun/full_duplex_assistant, airimonda/me3-full-duplex, smaniktahla/nina-full-duplex-voice-AI, voice2, speech2speech_fullduplex, Vui, Piklu — each reimplement the full turn-taking/echo-cancellation/ASR-TTS stack from scratch with no shared library and only self-reported Full-Duplex-Bench numbers; real and numerous, but none is a trusted, independently-verified standard)
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — the benchmark runner clones and runs each project's own repo directly via git/the GitHub API, which is a mature, already-existing connector; no manual paste is needed for the runner itself. MANUAL (companion skill) — the user pastes the README/benchmark-claim text they want audited.

## The Gap
Speakrail (github.com/speakrail/speakrail) claims a Full-Duplex-Bench score of 93.4 for its 12B build, calling it "the top open-weights score" — a claim from the project's own materials, never independently verified. In the same search pass, at least seven other distinct, similarly-scoped hobby projects surfaced (voice2, speech2speech_fullduplex, Vui, full_duplex_assistant, Piklu, dulcet, earshot), and a direct `gh search repos` pass confirmed 10+ separately-maintained repos, each reinventing the same narrow local-only, full-duplex, barge-in-capable voice-assistant stack with no shared library between any of them. Nobody adjudicates whose numbers are real.

## The Project
Two linked pieces, deliberately kept separable so the first can ship without waiting on the second. First, an independent benchmark runner that clones each candidate project, containers it with its own stated dependencies, and runs a frozen, documented Full-Duplex-Bench-compatible scenario set (barge-in timing, echo rejection under simulated self-talk, multi-turn latency) on fixed reference hardware — publishing reproducible run artifacts and a leaderboard instead of trusting each project's own README. Second, once the runner identifies which implementation's turn-taking/echo-cancellation core is cleanest and most reproducible, extract that core into a permissively-licensed shared library that new and existing projects can adopt instead of re-debugging the same barge-in and echo bugs from scratch.

## Tangible Impact
**Population**: the 10+ identified maintainers of local full-duplex voice-assistant projects (speakrail, dulcet, earshot, voice2, full_duplex_assistant, nina-full-duplex-voice-AI, me3-full-duplex, Piklu, Vui, speech2speech_fullduplex), plus the broader homelab/privacy-conscious self-hosted-voice-assistant community choosing among them — a niche visible across GitHub, Hacker News, and aggregator sites like aiweekly.co, currently picking a multi-hour-setup project based on unverified self-reported numbers like Speakrail's claimed 93.4.
**Mechanism**: independent, reproducible scoring replaces reliance on self-reported leaderboard claims, letting a prospective user compare projects before investing non-trivial setup time (multi-GPU/audio-stack installs that are hard to undo); the shared core library lets new entrants, and existing maintainers doing a rewrite, start from a benchmarked, interruption-tested implementation instead of re-debugging the same eight bugs separately.
**Measure**: number of self-reported scores confirmed vs. contradicted on independent re-run (e.g., does Speakrail's 93.4 hold); adoption count of the extracted shared library (forks/installs referencing it) across the existing project set within 6 months; reduction in time-to-first-working-barge-in for a new project built on the shared library vs. the historical from-scratch baseline estimated from existing repos' own commit history.

## Why Now
Local speech models only became cheap enough to run full-duplex on consumer GPUs in the last few months, which is exactly why this wave of 10+ hobby projects is brand new per this cycle's `gh search repos` pass — the field is still young enough that no single unverified leaderboard claim has calcified into the de facto standard yet, making this the window to introduce independent verification before one does.

## Skill Angle
A companion skill, "benchmark-claim auditor," takes a project README's self-reported benchmark claim (pasted in) and walks it through a checklist — is the test set disclosed, is a run script included, is hardware specified, can a third party actually reproduce the number as stated — flagging exactly what's missing. This is a one-shot triage judgment, distinct from the always-running benchmark/leaderboard infrastructure the project maintains.

## MVP Sketch
Pick 3-4 of the 10+ repos that still build and run cleanly (skip clearly abandoned ones), containerize each with its own stated dependencies, run a frozen 20-scenario test set (barge-in timing, echo rejection, multi-turn latency) inside the sandbox, and publish the results. The single experiment: does Speakrail's claimed "93.4, top open-weights" score reproduce under an independent, documented run, or does it fall significantly — a clear validate-or-debunk answer for the current leaderboard claim everyone else is citing.

## Risks & Open Questions
- Several of the 10+ repos may be too broken or abandoned to actually build and run independently, shrinking the usable comparison set below a credible leaderboard size.
- A reproducible-benchmark site for a hobbyist niche risks low traffic if the community cares more about shipping fast than about verified numbers.
- Hardware variance (GPU model, quantization) could make head-to-head comparison apples-to-oranges unless the harness pins a fixed reference tier.
- Extracting a genuinely reusable "core library" from someone else's from-scratch codebase may require a near-rewrite rather than a clean extraction, understating the real effort.
- If the leading claim (Speakrail) holds up cleanly on independent re-run, the benchmark's main value becomes confirmation rather than correction — still useful, but a weaker adoption story than overturning a bad number.
