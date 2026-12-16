# Flush Check: A Barge-In Integration Conformance Harness for Voice Agent Apps

The barge-in primitive in modern voice-agent SDKs works. Teams building on top of it keep shipping broken interrupt handling anyway — and they're re-discovering the exact same bug, independently, on different stacks, weeks apart. That's not a hard research problem. It's a missing test.

## The Gap

Two recent GitHub issues tell the same story from two different codebases. `openbot-hub/openbot#19426` (2026-11-29, 4 comments) bundles three near-duplicate reports of a "message-then-read delay" and broken live interrupt — users just want the agent to stop talking when they start talking. `krusta-ai/krusta#428` (2026-12-06, 1 comment) names the actual mechanism behind that symptom: "Aborting the LLM/TTS stream isn't enough — flush the LiveKit `AudioSource` frame queue too." Stopping generation and clearing the audio buffer are two separate steps, and teams keep shipping the first without the second.

This isn't an SDK gap. LiveKit's adaptive interruption handling is a mature, documented feature, and `livekit/agents` carries 15,571 GitHub stars — the primitive itself is solid. The bug lives one layer up, at the app's own integration call site, and a search for anything that catches it mechanically comes up thin: `rogerchappel/bargekit` has one star, `rmsdev0/telnyx-onset` is a single-vendor reference implementation, and Agora's `recipe-agent-interruptions` is a vendor-specific cookbook recipe. Cekura sells barge-in test scenarios commercially, but that's a paid QA service, not something a team can drop into CI. Nothing maintained, cross-stack, and open checks for this specific failure before a real caller hears double audio.

## The Project

Flush Check is a conformance test harness plus a thin middleware wrapper that sits around a voice agent's interrupt-handling call sites. The harness runs a scripted matrix of interrupt-timing scenarios — early-word, mid-sentence, immediately after a tool call completes, rapid double-interrupt — against a real agent integration, and it asserts mechanically that (a) the LLM/TTS generation stream actually stopped and (b) the downstream audio frame queue was actually flushed, not just that a "stop" call was issued somewhere in the code. The middleware half enforces a single `interruptAndFlush()` entry point, so a team structurally can't call "stop generation" without also clearing the buffer — the two halves of the contract get coupled instead of living as two things a developer has to remember separately.

It ships as a Pipecat plugin with a LiveKit Agents adapter, since both frameworks already expose the hooks this needs: TTS playback state, the native barge-in/VAD callback, and the `AudioSource` frame queue. When a scenario fails, a decision log states plainly which half of the contract broke — abort or flush — instead of leaving a developer to diagnose "the bot talked over itself" from a call recording after the fact.

## Tangible Impact

**Population**: engineering teams building production voice-agent apps on top of LiveKit Agents or Pipecat — the same population already shipping the overlapping-audio bugs described in the two cited GitHub issues, drawn from the tens-of-thousands-of-teams base implied by `livekit/agents`' 15,571 GitHub stars.
**Mechanism**: today, "did my interrupt handler actually stop the agent cleanly" is verified by manually listening for overlapping audio after shipping; the harness catches the specific, reproducible buffer-flush-not-happening bug class in CI, before a real caller ever hears double audio or a delayed response.
**Measure**: (1) number of distinct interrupt-timing scenarios caught red in CI vs. the bug classes described in the two cited GitHub issues; (2) rate of overlapping/double-audio incidents per 1,000 calls, before vs. after adopting the wrapper, from call recordings; (3) time-to-diagnose a reported "bot talked over itself" ticket using the harness's abort-vs-flush decision log vs. without it.

## Try It

No companion Claude Code skill has been written for this idea yet — the idea file is tagged `Format: BOTH` with a planned skill angle (a one-shot code-review skill that audits a pasted interrupt-handling snippet and flags a missing flush call), but the build itself is still ahead of us. Check back at `skills/voice-agent-bargein-integration-conformance-harness/` once it lands.

Worth being direct about the risk here too: Cekura already sells barge-in test scenarios commercially, so this only stays worth building if it stays a free, open, CI-integrated tool rather than drifting into competing with a QA service on breadth. And the evidence behind the gap is real but thin — two GitHub issues with 4 and 1 comments respectively — genuine signal that the bug recurs, not proof of broad demand for a dedicated tool over a team just writing its own one-off test. Both frameworks' internal buffer and event APIs can also change release to release, which means this harness carries an ongoing maintenance tax just to stay accurate.

Surfaced from `research/2026-12-15-voice-multimodal-agents.md`, pattern `P1`.
