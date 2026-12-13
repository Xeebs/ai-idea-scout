# Mute Echo: Open-Sourcing the "Does the Agent Hear Itself?" Problem in Voice AI

Every voice agent eventually talks over itself — not because the caller interrupted, but because the agent's own speech leaks back into its microphone and the system mistakes its own words for a human interruption. One vendor just solved this quietly, for its customers only. Everyone building on an open stack is still stuck with the old workaround.

## The Gap

On November 3, 2026, Soniox shipped STT v6 with a feature described, in its own words, as taking "the agent's own text as input and filters the agent's voice out of transcripts, which helps when users interrupt." It's a real, shipped technique — not a research paper, not a roadmap item — and it directly targets one of the most persistent annoyances in voice-agent UX: the agent cutting itself off mid-sentence because it heard an echo of its own voice and mistook it for a barge-in.

The catch is that it's locked to Soniox's proprietary model. A look at how the two other major players handle the same problem confirms the gap is real: Deepgram and AssemblyAI's own docs show they're solving this acoustically instead — echo cancellation, keyterm boosting, pausing mic capture during playback — not with text-conditioned transcript filtering. That means every team not specifically on Soniox, including the entire self-hosted Pipecat and LiveKit Agents ecosystem, has no equivalent tool. No second implementation of this specific technique, open-source or otherwise, turned up in any search. It's a one-vendor trick, not yet a pattern.

## The Project

Mute Echo is a stack-agnostic middleware plugin that sits between any STT output and any downstream interruption classifier — including the already-published Barge Triage engine elsewhere in this project's own idea ledger. Instead of changing the STT model itself, it works as a post-processing filter: it takes the agent's own outgoing TTS text as a side-channel input and runs lightweight text-conditioned matching against incoming transcript segments, flagging and stripping the segments that are really the agent hearing itself rather than the caller actually speaking.

Because it's a filter layered on top of raw STT output rather than a change to the STT model, it works with whatever vendor a team is already using — Deepgram, AssemblyAI, an open-source Whisper deployment, anything. The first cut doesn't need a trained model at all: simple text-similarity matching between what the agent just said and what the transcript just heard is enough to catch the obvious cases, with a confidence score attached so downstream classifiers can decide how much to trust the flag.

## Tangible Impact

**Population**: Self-hosted/open-source voice-agent builders on Pipecat (17,311 GitHub stars) and LiveKit Agents (15,266 stars) — a sizeable, actively-maintained builder base — who have no access to Soniox's proprietary filter and currently rely on weaker acoustic echo cancellation. Downstream, the callers interacting with these agents, who experience the agent cutting its own sentence off mid-word when it mishears itself as being interrupted.
**Mechanism**: Reducing false self-interruptions means fewer agent responses get needlessly truncated or re-started, which directly lowers call friction and the chance a caller hangs up confused or frustrated.
**Measure**: (1) false-barge-in rate attributable to self-echo, before/after, on a held-out set of real call recordings; (2) call abandonment rate on calls with vs. without the filter enabled; (3) downstream classifier accuracy (e.g. Barge Triage) when fed filtered vs. unfiltered transcripts.

## The Honest Risks

This isn't a slam dunk. Simple text-matching can misfire in the exact case that matters most — a caller who repeats the agent's own words back (a common pattern in confirmation flows: "so that's a flight on Tuesday?" / "Tuesday, yes") could get wrongly filtered as self-echo, trading one class of false positive for another. Matching Soniox's real-world accuracy might ultimately require a trained model rather than a text-matching heuristic, which is a meaningfully bigger build than the MVP implies. There's also a real possibility this becomes obsolete fast: if Deepgram or AssemblyAI ship their own text-conditioned mode to compete with Soniox, this project collapses from a novel contribution into a thin compatibility shim. And there's no independent benchmark yet of how good Soniox's own filter actually is in production — so the ceiling this project is chasing is itself unverified, not a confirmed target.

**Data source**: Connected — it reads the agent's own outgoing TTS text buffer and the live STT transcript stream, both of which already exist inside any Pipecat or LiveKit Agents pipeline. No external API call and no manual paste required; it's an inline plugin fed from data the pipeline already has.

## Try It

There's no packaged skill for this one yet — it's a runtime infrastructure project (a Pipecat `FrameProcessor` plugin), not a prompt-driven task, so it stays in `PROJECT` format. The MVP sketch in the idea file is a realistic 2–4 week build for one or two people: ingest the pipeline's own TTS text queue and raw STT stream, do text-similarity-based segment flagging, emit a cleaned transcript plus a confidence score, and validate by replaying 20 recorded calls with known ground-truth barge-in moments through the pipeline with and without the filter.

---

Surfaced from `research/2026-11-17-voice-multimodal-agents.md`, pattern `P7`.
