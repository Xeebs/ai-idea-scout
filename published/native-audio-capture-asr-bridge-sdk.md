# Clean Tap: A Native Capture-Tap-to-Local-ASR Bridge SDK for Offline Dictation Apps

Four different teams building offline dictation apps just spent the last month independently reinventing the exact same piece of native audio plumbing — and none of them knew the others were doing it.

## The Gap

In a single 30-day window, `maus-inc/mausVoice` shipped a PR (#422, 83 comments) adding "an offline phrase core and native audio tap" that feeds a recognition worker without routing audio through the app's own event loop. Days later, `Smash-Dash/WonderWhisper-macOS` landed a PR (#87, 11 comments) wiring in a second on-device ASR model through Core ML/Neural Engine, explicitly "without a second runtime." Almost simultaneously, `anomalyco/hex` (issue #2989, 12 comments) asked for GigaAM-v4 support for local dictation on macOS — and two days later, `handy-computer/transcribe.cpp` (PR #285, 7 comments) shipped that exact same GigaAM-v4 integration independently.

None of these teams were short on good building blocks. Wake-word detection and local speech recognition are both mature and well-maintained — `dscripka/openWakeWord` (3,014 stars, updated the same day this was researched) and `KoljaB/RealtimeSTT` (10,276 stars, updated days prior) are not niche or stale projects. What's missing is the unglamorous part in between: the native, off-the-main-thread audio capture tap that keeps recognition from stuttering the app's UI, and the wiring that hands captured frames to whichever recognizer you've chosen. That layer has no shared implementation — so four separate teams each built their own, from scratch, in the same month.

## The Project

Clean Tap is a small, embeddable SDK that owns exactly that missing layer: the capture-tap-to-recognizer wiring, and nothing else. A thin native component — Swift/C on macOS, C++/WASAPI on Windows — opens a low-latency audio capture tap outside the host app's main event loop, pipes it through a pluggable wake-word stage (openWakeWord by default), and routes detected utterances into a pluggable local ASR backend — RealtimeSTT, whisper.cpp, or a specific model like GigaAM-v4 — over a lightweight IPC channel.

Integrating it means writing a short manifest — which backend, which wake phrase, where the transcript gets delivered — instead of writing a native capture thread, a worker, and sidecar wiring from scratch, the way all four cited teams just did. The components: an OS-specific capture-tap library, a backend-adapter interface so swapping recognition engines never touches app code, a reference IPC protocol that won't block the host app's UI thread, and a conformance test suite the four cited repos' own PRs can be checked against directly.

It's worth being honest about where this sits: the gap here is narrower than "nothing exists in this space." The maturity verdict on this pattern is PARTIAL, not OPEN — the recognition and wake-word libraries are genuinely solved problems. What's unsolved is the native-OS integration glue holding them together, and that's a real but more modest claim than inventing a whole new category.

## Tangible Impact

**Population**: the maintainers and users of the four independent repos this pattern is drawn from (mausVoice, WonderWhisper-macOS, hex, transcribe.cpp — each with active PR/issue threads of 7-83 comments in the last 30 days alone), plus the broader population of indie and small-team developers building offline-first dictation apps on GitHub who would otherwise face the same rebuild. Downstream, the end users of these apps — people who dictate for RSI/motor-impairment reasons, or who specifically choose offline dictation because they won't send voice data to a cloud STT vendor — get whatever reliability and latency improvement a shared, tested capture layer delivers over four separately-debugged ones.

**Mechanism**: a developer integrates offline dictation by writing a manifest instead of a native capture tap, a worker thread, and sidecar wiring, cutting the rebuild each of the four cited teams did independently down to a configuration step; end users get a capture layer that's been conformance-tested across four real app shapes instead of four independently-debugged ones, reducing dropped-audio and main-thread-stutter bugs specific to hand-rolled taps.

**Measure**: (1) integration time for a new app (manifest-only vs. a from-scratch native capture tap, in developer-hours, benchmarked by re-integrating one of the four cited apps against the SDK); (2) dropped-frame/missed-utterance rate under main-thread load, compared against each cited repo's own reported bug reports; (3) number of the four seed repos (or their forks) that adopt the SDK within 6 months of release.

## Try It

No companion skill has been written for this idea yet — it's currently tagged `Format: BOTH` in the idea file (the SDK itself as a runtime component, plus a separable one-shot "integration manifest" drafting task), but the skill side hasn't been synthesized. Check back, or if you're building one of these apps yourself, the idea file's Skill Angle section sketches exactly what that aid would do: take a description of your app's existing input-handling code and hand back a drafted integration manifest plus the specific native capture-tap call to add.

---

Surfaced from `research/2026-12-13-small-local-models.md`, pattern `P2`.
