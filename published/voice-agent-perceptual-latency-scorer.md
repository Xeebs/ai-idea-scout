# Felt Latency: A Perceptual Responsiveness Scoring Layer for Voice Agents

A voice agent can post a 280ms p99 and still feel slower to a caller than a competitor sitting at 450ms. That's not a typo or a measurement bug — it's the gap between what a latency dashboard reports and what a human actually experiences on the call, and right now almost nobody is scoring the second thing.

## The Gap

The anecdote above is from a third-party summary comparing two production voice agents, and it isn't an outlier. In the same window, Deepgram published its own analysis — "voice-ai-latency-why-pauses-read-as-hesitation" — making essentially the same point from the vendor side: raw timing intervals and felt hesitation are different signals, and optimizing one doesn't guarantee you've moved the other. Multiple independent dev.to posts ("your-voice-agent-has-300ms-before-users-bail") converge on the same framing from the builder side. Even ElevenLabs' own widely-cited 75ms model-inference number gets explicitly called out across these sources as *not* an end-to-end felt-latency figure — it's a component benchmark being read, incorrectly, as a user-experience guarantee.

What's notable is that every one of these sources treats this as a known, unsolved tooling gap, not a settled problem. Teams building on Twilio, LiveKit, Retell, Vapi, and similar platforms are left stitching together their own per-vendor latency dashboards, each one reporting p50/p99 on stage timings — ASR, LLM time-to-first-token, TTS, audio-out — with no shared layer that scores what a human would actually report as "that felt slow."

## The Project

The core idea is a scoring pipeline that sits on top of data teams already have: per-turn call audio and existing stage-timing metadata. Instead of reporting raw millisecond intervals, it computes a *felt latency* score built from turn-taking gap length, the presence of filler/backchannel speech, prosodic deceleration cues (pitch and energy decay), and silence micro-patterning — then calibrates that composite score against a small human-labeled benchmark set of "did this feel slow?" judgments.

The payoff is a report that flags the turns where raw timing looks clean but the felt score is bad — or the reverse, a turn with mediocre p99 that nobody actually perceived as slow. That's the redirect this tool is for: pointing engineering effort at the stages that move perceived responsiveness (closing a silence gap, adding a filler cue) instead of shaving milliseconds off an inference stage that never registers with the caller at all.

The pipeline itself is a straightforward loop: ingest recording plus stage timestamps → extract audio features (gap length, fillers, pitch/energy decay, silence clustering) → run them through a calibration model tuned on labeled data → emit a per-turn score alongside a correlation report against the team's existing p50/p99 numbers. An audio feature extractor, a stage-timing correlator, the calibration model itself, a dashboard/report generator, and an optional real-time scoring mode round out the component list — none of it exotic, all of it assembled around a scoring idea nobody in the current tooling landscape has shipped yet.

## Tangible Impact

**Population**: engineering teams at the hundreds of companies building production voice agents on platforms like Twilio, LiveKit, Retell, Vapi, and Ultravox who are currently optimizing against p50/p99 dashboards that don't track perceived quality — and, downstream, the callers who experience hesitation or dead air even when those dashboards look green.
**Mechanism**: replaces a misleading timing-only metric with a calibrated felt-latency score, so optimization effort targets turns/stages that actually move perceived responsiveness (eliminating silence clustering, adding filler speech) instead of an inference stage shaving milliseconds that never registers to the caller.
**Measure**: correlation between the tool's felt-latency score and blind human raters' "did this feel slow" judgment on held-out calls; reduction in caller-reported "felt slow/awkward" complaints after a team acts on flagged turns versus a p99-only optimization pass; share of "feels slow despite low p99" flagged turns engineering teams actually act on.

## Why Now

This isn't a new observation in the abstract — teams have always known averages lie — but the last 30 days produced a genuine convergence: an aiweekly.co-reported anecdote, Deepgram's own public analysis, and multiple independent dev.to posts all landing on the same specific framing within weeks of each other, with a concrete vendor number (ElevenLabs' 75ms) getting called out by name as insufficient. That's a live, current signal that the gap between timing metrics and felt experience has become visible enough to write about, not just grumble about — and nobody writing about it has shipped the scoring layer yet.

## Honest Caveats

Felt latency may simply be too individually variable — caller, language, cultural pacing norms — to calibrate reliably at any real scale, which is the strongest reason this might not fully work as a general-purpose tool. It's also possible that a properly-computed, honest end-to-end p95 (as opposed to the vendor-reported component numbers this piece is built on) already predicts perception well enough that a separate perceptual layer adds less than it costs to build. And the calibration step itself depends on a credible human-labeled "did this feel slow" dataset, which is genuinely expensive to assemble — without it, the score risks being just another heuristic dressed up as something more rigorous than the point tools that already exist. Prosody feature extraction will also likely need language- and dialect-specific tuning, which narrows cross-language generalization considerably at MVP.

The existing point tools in this space — `signalwire/latency_checker`, a `vox-bench` CLI, Telnyx's per-turn perceived-latency display, Deepgram's own stage-attributed LatencyReport — are real and maintained, but all of them measure timing intervals. None of them scores prosody, filler presence, or silence patterning as a proxy for felt conversational quality, which is the specific gap this project targets.

## MVP Sketch

The smallest version of this is a batch job, not a live system: take a set of recorded calls (via LiveKit Egress exports, or user-uploaded WAV plus a timing JSON), extract gap/filler/silence features with existing open libraries (webrtcvad for voice activity, parselmouth for prosody), and build a small weighted heuristic score. Validate it against roughly 30 human-labeled call clips rated "did this feel slow?" on a 1–5 scale. The single experiment that validates or kills the idea: does the heuristic score correlate better with human ratings than raw p99 does, on the same set of calls? That's buildable by one or two people in two to four weeks, and it either proves the core hypothesis or doesn't.

---

Surfaced from `research/2026-12-16-voice-multimodal-agents.md`, pattern `P1`.
