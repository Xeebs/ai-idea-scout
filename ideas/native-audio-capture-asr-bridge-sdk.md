# Clean Tap: A Native Capture-Tap-to-Local-ASR Bridge SDK for Offline Dictation Apps

- **Status**: EXPLORING
- **Date**: 2026-12-13
- **Topic**: Small & local models
- **Source**: research/2026-12-13-small-local-models.md · P2
- **Maturity verdict**: PARTIAL — mature generic building blocks exist and are actively maintained (`dscripka/openWakeWord`, 3,014★, updated today; `KoljaB/RealtimeSTT`, 10,276★, updated 2026-12-11; `livekit/livekit-wakeword`), but none ships the specific native, zero-app-event-loop capture-tap integration layer that `maus-inc/mausVoice`, `Smash-Dash/WonderWhisper-macOS`, `anomalyco/hex`, and `handy-computer/transcribe.cpp` are each independently hand-rolling — the generic libraries solve wake-word/ASR, not the native-OS-integration wiring.
- **Format**: BOTH — the capture-tap daemon and its routing protocol are a runtime component an app links against or runs alongside; drafting the integration manifest for a specific app's existing command surface is a separable one-shot task.
- **Data Sources**: CONNECTED — the SDK taps the OS's own native audio subsystem directly (CoreAudio on macOS, WASAPI on Windows — mature, first-party OS APIs, no third-party connector needed) and feeds captured frames to a local wake-word detector (openWakeWord, mature) and a local ASR engine (RealtimeSTT/whisper.cpp, mature) over a local socket. No cloud API and no user-pasted transcript data are involved; the only manual input is the one-time app-integration manifest a developer writes once per app.

## The Gap
Four independent repos in the last 30 days are each solving the identical sub-problem from scratch: `maus-inc/mausVoice` PR #422 (83 comments) built a native capture tap feeding a recognition worker that posts to "the existing local transcription sidecar" without routing audio through the app's own event loop; `Smash-Dash/WonderWhisper-macOS` PR #87 (11 comments) added a second on-device ASR model via Core ML/Neural Engine "without a second runtime"; `anomalyco/hex` issue #2989 and `handy-computer/transcribe.cpp` PR #285 both independently added GigaAM-v4 for local dictation within two days of each other. Mature wake-word and ASR libraries exist, but the native-OS wiring that keeps capture off the app's main thread and routes frames into one of those libraries is being rebuilt by hand every time.

## The Project
A small, embeddable SDK that owns the native-audio-tap-to-local-recognizer wiring: a thin native layer (Swift/C on macOS, C++/WASAPI on Windows) that opens a low-latency capture tap off the app's main event loop, runs it through a pluggable wake-word stage (openWakeWord by default), and hands detected utterances to a pluggable local ASR backend (RealtimeSTT, whisper.cpp, or a vendor model like GigaAM-v4) over a lightweight IPC channel. An app integrates by writing a short manifest (which backend, which wake phrase, where to deliver the transcript) instead of writing its own native capture code, worker thread, and sidecar wiring from scratch.

Components: a native capture-tap library per OS; a backend-adapter interface so swapping ASR engines doesn't touch app code; a reference IPC protocol for delivering transcripts without blocking the host app's UI thread; a conformance test suite the four cited repos' own PRs can be checked against.

## Tangible Impact
**Population**: the maintainers and users of the four independent repos this pattern is drawn from (mausVoice, WonderWhisper-macOS, hex, transcribe.cpp — each with active PR/issue threads of 7-83 comments in the last 30 days alone), plus the broader population of indie and small-team developers building offline-first dictation apps on GitHub who would otherwise face the same rebuild. Downstream, the end users of these apps — people who dictate for RSI/motor-impairment reasons, or who specifically choose offline dictation because they won't send voice data to a cloud STT vendor — get whatever reliability and latency improvement a shared, tested capture layer delivers over four separately-debugged ones.
**Mechanism**: a developer integrates offline dictation by writing a manifest instead of a native capture tap, a worker thread, and sidecar wiring, cutting the rebuild each of the four cited teams did independently down to a configuration step; end users get a capture layer that's been conformance-tested across four real app shapes instead of four independently-debugged ones, reducing dropped-audio and main-thread-stutter bugs specific to hand-rolled taps.
**Measure**: (1) integration time for a new app (manifest-only vs. a from-scratch native capture tap, in developer-hours, benchmarked by re-integrating one of the four cited apps against the SDK); (2) dropped-frame/missed-utterance rate under main-thread load, compared against each cited repo's own reported bug reports; (3) number of the four seed repos (or their forks) that adopt the SDK within 6 months of release.

## Why Now
Lightweight local ASR (whisper.cpp-class, GigaAM-v4) and wake-word detection are now cheap enough to run continuously on consumer laptop CPUs/NPUs, which is exactly why four unrelated teams converged on building the same native-tap wiring in the same 30-day window — the generic recognition libraries matured faster than the OS-integration glue around them.

## Skill Angle
Trigger: a developer has an existing app with some input surface (a menu-bar app, a text field, a CLI) and wants to add offline voice dictation without writing native audio-tap code. Inputs: a pasted description or snippet of the app's current input-handling code (what function or callback currently receives typed text). Output: a drafted SDK integration manifest (wake phrase, target ASR backend, delivery callback wiring) plus the specific native capture-tap initialization call the developer needs to add — a one-time setup aid, separate from the SDK/daemon itself, which runs continuously once integrated.

## MVP Sketch
2-4 weeks, 1-2 people: a macOS-only first cut (CoreAudio capture tap + openWakeWord + RealtimeSTT backend adapter), a JSON manifest format, and a reference integration against one real open-source app (fork `handy-computer/transcribe.cpp` or a toy menu-bar app). Validate by measuring dropped-utterance rate and integration time against transcribe.cpp's own hand-rolled tap under identical test audio.

## Risks & Open Questions
- If Apple or Microsoft ships a first-party system-level dictation-tap API that any app can register with, this SDK's cross-platform value narrows fast — worth checking OS roadmaps before over-investing in the native layer.
- The four cited repos may each have backend-specific quirks (Core ML/Neural Engine vs. generic CPU inference) that resist a single pluggable adapter interface without real engineering effort.
- Adoption risk: each of the four teams already shipped a working (if bespoke) solution, so the SDK has to be meaningfully less work to integrate than maintaining their existing code, not just theoretically cleaner.
- Native audio-tap code is inherently OS-version-sensitive; a maintenance commitment is required or the SDK itself becomes exactly the kind of narrow/stale dependency this idea is trying to replace.
