# Tiny Stack: A CPU-Only, Zero-Cost Reference Voice Agent Stack

Somewhere in the last few weeks, three different hobbyists independently proved that a usable voice agent no longer needs a GPU, a cloud API key, or a monthly bill. Nobody has put the pieces together into something you can actually install.

## The Gap

The evidence is scattered across three separate Show HN-style launches from a single 30-day window. A 4.5-million-parameter text-to-speech model, `tiny-voca`, runs 70x real-time on CPU and reportedly cost just $10 to train — and it's not a toy; a `gh api` check confirms it carries 1,030 GitHub stars and 121 forks, with a push as recent as December 6, 2026. A second hobbyist, working solo, turned the open Qwen model into an interactive voice agent called `speakrail`. And underneath both sits a widely discussed essay from Pete Warden on local AI, open models, and the future of voice hardware, which pulled 274 points and 254 comments — a sign the appetite for this is well beyond a niche of tinkerers.

What doesn't exist is the thing that turns three separate demos into one deployable system. A wider search turned up more pieces in the same shape — `skadoosh` wires a VAD into Whisper into a streaming LLM into an ONNX TTS model and claims 5-10ms barge-in response; `madcato/voicebot` pairs Whisper and Silero VAD with the Kokoro TTS model and handles interruptions explicitly; there's a `speech-to-speech` fork built on Parakeet TDT and Qwen3-TTS, and a RoomKit/sherpa-onnx writeup doing something similar. Every one of them is a single-maintainer side project. Several are unstarred or hard to verify at all. None of them specifically targets the cheapest possible tier — a sub-5-million-parameter TTS model, CPU-only inference, zero GPU assumed — the exact tier the `tiny-voca` evidence is actually about. This is also a distinct problem from building a bigger local voice stack on a dedicated 24GB GPU to undercut vendor API fees; this is for builders who have no GPU budget at all, not builders trying to shrink one.

## The Project

The pitch is an integration, not an invention: a maintained, packaged reference implementation that wires a tiny CPU-only ASR model (Moonshine or Whisper-tiny, both already proven on Raspberry Pi-class hardware) to the cheapest viable open TTS model in the `tiny-voca` class, with a lightweight voice-activity-detection barge-in handler on top — the same combination `skadoosh` and `madcato/voicebot` have each half-proven on their own, assembled here as one thing with a documented hardware floor instead of two unrelated hobby repos. The target hardware isn't a beefy workstation; it's a Raspberry Pi 4 or 5, or a laptop that's been sitting in a drawer for five years.

The centerpiece isn't any single model — it's proof that the combination actually holds up on hardware someone might already own, something none of the cited projects currently demonstrates end to end. Concretely: a pinned-version bundle wiring VAD, tiny ASR, tiny TTS, and barge-in into one call loop; a hardware-tier benchmark across a Pi 4, a Pi 5, and an old laptop CPU reporting real end-to-end turn latency and intelligibility, not just a single cherry-picked number; a swap-in adapter layer so the inevitable next generation of tiny models can replace any one piece without breaking the whole pipeline; and a one-command setup script aimed at someone who is not a systems engineer.

## Tangible Impact

**Population**: hobbyist and indie developers building fully offline voice agents, and — by direct extension — resource-constrained community organizations that cannot afford recurring cloud API bills or lack reliable connectivity: community health clinics, rural agricultural advisory lines, and volunteer disaster-response coordination groups. No single public count exists for this population, but `tiny-voca`'s confirmed 1,030 GitHub stars/121 forks and the 254-comment Pete Warden thread are direct evidence of active, broad interest beyond a handful of tinkerers.

**Mechanism**: today, anyone wanting a genuinely free, offline, cloud-independent voice agent has to either settle for one scattered, unmaintained hobby repo that may not combine cleanly with the others, or give up and pay a cloud STT/TTS vendor. This reference stack removes that integration tax, letting a deployer with zero GPU budget and possibly no reliable internet stand up a working voice agent on hardware they may already own.

**Measure**: end-to-end turn latency and ASR word-error-rate on the documented hardware tiers (Pi 4/5, old-laptop CPU), reported against the three scattered reference repos as a baseline; total dollar cost of a working deployment (target: $0 recurring beyond one-time hardware); adoption measured by GitHub stars/forks and the number of distinct downstream projects (e.g. a clinic intake bot, a farm advisory line) built on top within 90 days of release.

## The Honest Caveats

This isn't a clean greenfield gap, and the idea file doesn't pretend otherwise. Sub-5-million-parameter TTS models trade voice quality and multilingual coverage for their tiny size — a reference stack that only reports latency wins while glossing over how it actually sounds would be overselling what "works" means. The tiny-model ecosystem is also moving fast enough that six-plus independent attempts surfaced in a single 30-day window; a different combination of models could consolidate around community favor before this reference stack gets traction, which is worth rechecking at the 90-day mark. And `tiny-voca` itself is TTS-only, not a full stack — meaning this project's real value sits entirely in the integration and hardware validation work. If wiring these pieces together turns out to be easier than expected, the honest differentiator shrinks from "an integrated reference stack" down to "a tested benchmark" — still useful, but a smaller claim.

## Try It

No packaged skill exists yet for this idea — it's currently scoped as a project build (reference runtime plus hardware benchmark), with a companion "hardware fit" skill sketched for later: given a deployer's target hardware and language needs, it would recommend which specific ASR/TTS model variants will realistically run within an acceptable latency budget, and flag where the defaults need adjusting for weaker-coverage languages.

---

Surfaced from `research/2026-12-13-voice-multimodal-agents.md`, pattern `P4`.
