# Flush Check: A Barge-In Integration Conformance Harness for Voice Agent Apps

- **Status**: EXPLORING (promoted cycle 464: evidence density — raised independently in 2 separate GitHub issue threads, `openbot-hub/openbot#19426` and `krusta-ai/krusta#428`)
- **Date**: 2026-12-15
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-15-voice-multimodal-agents.md · P1
- **Maturity verdict**: PARTIAL (gap-analyst: GitHub search found only narrow, low-adoption pieces — `rogerchappel/bargekit` (1 star), `rmsdev0/telnyx-onset` (single-vendor reference + latency harness), and Agora's vendor-specific `recipe-agent-interruptions` cookbook recipe. Cekura sells barge-in test scenarios commercially but that's paid QA, not an open integration-conformance tool. No maintained, cross-stack "interruption-safe" conformance harness exists, despite the underlying SDK primitive — `livekit/agents`, 15,571 stars — being mature.)
- **Format**: BOTH
- **Data Sources**: CONNECTED — the harness drives and reads the live event hooks a voice-agent framework already exposes (TTS playback state, the native barge-in/VAD callback, the `AudioSource` frame queue) via Pipecat's pipeline hooks or LiveKit Agents' event bus — both mature, actively-maintained open-source frameworks today, with no new third-party API required. The companion skill is MANUAL — the user pastes their own interrupt-handling integration code (the call site that wires into the framework's stop/flush APIs).

## The Gap
Two recent GitHub issues show the same bug class recurring at the app-integration layer, not the SDK layer: `openbot-hub/openbot#19426` (2026-11-29, 4 comments) bundles three near-duplicate reports of "message-then-read delay" and broken live interrupt; `krusta-ai/krusta#428` (2026-12-06, 1 comment) names the exact pitfall — "Aborting the LLM/TTS stream isn't enough — flush the LiveKit `AudioSource` frame queue too." LiveKit's own adaptive interruption handling is a mature, documented SDK feature, confirming the primitive itself works; the bug is that app teams building on top of it keep wiring the stop-and-flush contract incorrectly and re-discovering the same stale-buffer/overlapping-audio failure independently.

## The Project
A conformance test harness plus a thin middleware wrapper that sits around a voice agent's interrupt-handling call sites. The harness runs a scripted matrix of interrupt-timing scenarios (early-word, mid-sentence, immediately after a tool call completes, rapid double-interrupt) against a real agent integration and asserts, mechanically, that (a) the LLM/TTS generation stream actually stopped and (b) the downstream audio frame queue was actually flushed — not just that a "stop" call was issued. The middleware wrapper enforces a single `interruptAndFlush()` entry point so a team can't accidentally call "stop generation" without also clearing the buffer. Ships as a Pipecat plugin and a LiveKit Agents adapter, since both already expose the hooks needed.

Components: an interrupt-timing scenario matrix (CI-runnable), a buffer-flush/stream-abort assertion library, a `interruptAndFlush()` wrapper enforcing the combined contract, and a decision log showing exactly which half of the contract (abort vs. flush) failed when a scenario fails.

## Tangible Impact
**Population**: engineering teams building production voice-agent apps on top of LiveKit Agents or Pipecat — the same population already shipping the overlapping-audio bugs described in the two cited GitHub issues, drawn from the tens-of-thousands-of-teams base implied by `livekit/agents`' 15,571 GitHub stars.
**Mechanism**: today, "did my interrupt handler actually stop the agent cleanly" is verified by manually listening for overlapping audio after shipping; the harness catches the specific, reproducible buffer-flush-not-happening bug class in CI, before a real caller ever hears double audio or a delayed response.
**Measure**: (1) number of distinct interrupt-timing scenarios caught red in CI vs. the bug classes described in the two cited GitHub issues; (2) rate of overlapping/double-audio incidents per 1,000 calls, before vs. after adopting the wrapper, from call recordings; (3) time-to-diagnose a reported "bot talked over itself" ticket using the harness's abort-vs-flush decision log vs. without it.

## Why Now
Barge-in is now a default expectation for shipped voice agents, and the SDK-level primitive (LiveKit's adaptive interruption handling) matured enough in 2026 that the remaining failures are provably at the integration layer, not the SDK — exactly what the two fresh GitHub issues (Nov–Dec 2026) show. Pipecat and LiveKit Agents' hook APIs are stable enough today to wrap without waiting on either framework's roadmap.

## Skill Angle
A one-shot code-review skill: given a user's pasted interrupt-handling integration snippet (the call site that stops generation on barge-in), the skill flags whether it also flushes the audio frame queue, names the specific API call missing if not, and drafts the corrected wiring against LiveKit Agents' or Pipecat's current hooks — a quick audit distinct from the always-on CI harness.

## MVP Sketch
Build the scenario matrix and assertion library as a single Pipecat plugin; reproduce the exact bug described in `krusta-ai/krusta#428` (abort-without-flush) in a test agent, confirm the harness flags it, then apply the `interruptAndFlush()` wrapper and confirm it goes green. Target: 2–3 weeks for one person, scoped to Pipecat first with a LiveKit Agents adapter as a fast-follow.

## Risks & Open Questions
- Cekura already sells barge-in test scenarios commercially; this project must stay differentiated as a free, open, CI-integrated conformance tool rather than competing on QA-service breadth.
- Both frameworks' internal buffer/event APIs can change release to release, creating an ongoing maintenance tax to keep the harness accurate.
- The two cited GitHub issues are low-engagement (4 and 1 comments) — real evidence of the bug recurring, but thin community validation of demand for a dedicated tool versus teams just writing their own one-off test.
- Some teams may have already solved this informally with an internal test script never published, which would understate true novelty.
