# Device Fit: A Quantization and Compatibility Toolchain for Clinical LLMs on Sub-Spec Rural Phones

Half a dozen teams around the world have independently built the same offline clinical AI assistant for community health workers this year — and every single one of them ran into the identical wall: the health worker's phone doesn't have enough RAM to run it. Nobody has built the thing that would stop that from happening a sixth time.

## The Gap

Crane AI Labs' EaseHealth deployment put an offline MedGemma model directly on the phones of 268 community health workers in rural Uganda, in a five-day field test run through Google's Health AI Developer Foundations program. The project's own writeup names "the device gap" — most health workers' phones lacking enough RAM to run the model — as the primary barrier standing between a working pilot and scaling it up. That would be a one-off footnote if it weren't for how many other teams hit the exact same wall on their own, independently: PRANAM/ApnaVaidya's MLX-Swift iPhone proof-of-concept, AfyaPack, Breno Alves's Gemma-4 rapid-test-reader prototype, MAM-AI's Zanzibar research build, and the AMEGA on-device benchmark study all separately rediscover that phone hardware, not model quality, is the bottleneck.

What's missing isn't the model. MedGemma-class clinical small language models and the quantization tooling to shrink them (llama.cpp, MediaPipe's LLM Inference API) are already mature enough to run locally. What's missing is a way to know, before a field team is standing in a clinic with the wrong phone, whether a given model at a given quantization level will actually fit and run usably on the actual device a given health worker owns. Right now every org finds this out the hard way, mid-pilot, and there's no GitHub repo or product that offers a reusable toolchain for packaging and quantizing a clinical model against real low-end device profiles — just discussion-shaped evidence and one-off pilots that each hit the same wall and move on.

## The Project

The idea is a quantization-and-packaging toolchain purpose-built for clinical small language models (starting with the MedGemma family), aimed squarely at the real low-RAM Android devices CHW programs actually hand out. Feed it a candidate model checkpoint, and it recommends a quantization level — int4, int8, or mixed — against a catalog of device profiles drawn from real field deployments like EaseHealth's. It then runs the packaged model through automated on-device testing to confirm it actually clears a usable latency and memory bar, and produces a versioned build plus a compatibility matrix the deploying org can trust before committing to a field pilot, not after one stalls.

Four pieces make this work together: a device-profile catalog seeded from field reports; a quantization-recipe recommender; an automated device-farm test runner; and a published pass/fail compatibility matrix per model-device pair, so the next org doesn't have to rediscover the same wall from scratch.

## Tangible Impact

**Population**: Community health workers whose field phones fall below the RAM threshold current clinical SLMs assume — concretely the 268 health workers in EaseHealth's Uganda field test and the comparable device-constrained cohorts in PRANAM, AfyaPack, and MAM-AI's pilots, situated within the broader ~2-4 million CHWs globally relying on smartphone-based tools in low/no-connectivity regions (WHO/ITU connectivity estimates).
**Mechanism**: Today, each org building a CHW-facing clinical model discovers the RAM wall independently, late, usually during or after a field test. A reusable toolchain with a verified device-compatibility matrix lets an org check and fix model fit before committing field time, turning a late deployment failure into an early, cheap engineering decision.
**Measure**: (1) percentage of a catalogued low-end device list (sourced from real CHW program hardware) that passes a defined memory/latency bar after toolchain-recommended quantization; (2) reduction in field pilots blocked or restarted due to device incompatibility, compared to the status quo EaseHealth and peers describe; (3) number of independent orgs adopting the toolchain's packaged output in a real deployment.

## Try It

A companion Claude Code skill is already available at [`skills/chw-model-device-compatibility-quantizer/`](../skills/chw-model-device-compatibility-quantizer/) — **"Pre-screens whether a clinical (or other resource-constrained) SLM checkpoint will fit and run usably on a specific low-RAM Android device, at a given quantization level, before a field pilot commits time to a device that turns out to be too small."**

It's a one-shot advisory check, not the full maintained toolchain described above: hand it a model's name/parameter count, the context length your use case needs, and the target device's specs (or model name), and it works through a formula-based memory budget, estimates weight and KV-cache memory at three quantization levels, and returns a PASS/BORDERLINE/FAIL verdict table with a recommendation — always with the explicit caveat that a hardware pass says nothing about whether quantization degraded clinical accuracy.

To use it: paste the contents of [`skills/chw-model-device-compatibility-quantizer/README.md`](../skills/chw-model-device-compatibility-quantizer/README.md) into any AI chat tool and describe your model and target device, or drop the whole `chw-model-device-compatibility-quantizer/` folder into `~/.claude/skills/` if you're running Claude Code.

## Risks worth naming

This might already be solved in-house, unpublished, by Google's own Health AI Developer Foundations team, who ran the EaseHealth pilot — that's worth a direct check before anyone invests real engineering time. Device fragmentation across regions may also be too wide for one compatibility matrix to stay useful without constant upkeep, and aggressive quantization can degrade clinical accuracy non-uniformly in ways a pure memory/latency benchmark won't catch — any real build needs a clinical-accuracy regression check running alongside the hardware one, not instead of it.

---

Surfaced from `research/2026-11-19-applied-ai-for-underserved-domains.md`, pattern `P1`.
