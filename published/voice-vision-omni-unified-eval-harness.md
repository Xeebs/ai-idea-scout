# Omni Check: A Unified Voice+Vision Quality Eval Harness for Multimodal Agents

Your agent hears the question right. It even answers in a tone that sounds appropriately concerned. And it's looking at the wrong thing on screen the entire time. Run that session through a typical eval pipeline — transcribe it, grade the text — and it passes with flying colors, because nothing in that pipeline ever checks whether what the agent said matched what it actually saw.

## The Gap

Arize's own glossary spells out the trap plainly: "captioning or transcribing media and then running a text evaluation evaluates the caption pipeline and the text behavior combined" — not the thing you actually shipped. That's the default practice today for teams building voice+vision agents, and it quietly launders a whole category of failure into a passing grade.

The strongest signal that this is a real, unsolved gap isn't one paper calling it out — it's three. FOCAL, MultiVox, and VoiceAssistant-Eval all landed in 2026, independently, each stating that prior benchmarks only cover a slice of listening, speaking, or viewing, never all three evaluated together. Three separate teams racing to fix the same blind spot in the same few months is a stronger tell than any single paper could be: this isn't solved, and everyone building in the space already knows it. Two of the three — MultiVox (`ramaneswaran/multivox`) and VoiceAssistant-Eval (`mathllm/VoiceAssistant-Eval`) — ship real, runnable public code, not just a paper. FOCAL's repo couldn't be independently located. All three, though, are research-stage: built to produce a leaderboard number, not to run against a specific team's own production agent, and none is cited as adopted tooling inside any actual eval harness in the wild.

## The Project

Omni Check is a harness a team runs against its own omni voice+vision agent — not another academic benchmark to chase a number on. It has four moving pieces. A scenario seeder builds paired audio+image/video test cases that genuinely require joint listening, speaking, and seeing, bootstrapped from the public MultiVox and VoiceAssistant-Eval datasets and extended with a team's own recorded sessions. A session importer pulls those real sessions in through whatever egress mechanism the team's voice+vision stack already has — LiveKit Egress for combined audio+video capture, or a vendor's native session export — so there's no new recording infrastructure to stand up. A joint scorer then grades acoustic and paralinguistic appropriateness, visual grounding, and conversational coherence together, as one judgment, instead of three separate single-modality checks that can each pass while the combination fails. And a regression report tracks that joint score over time, flagging exactly the conflation Arize warns about: the session where the agent sounds right but saw wrong.

That joint-or-nothing scoring is the actual bet of the project. A caption-then-text pipeline can't catch a visually-misidentified object if the transcript reads fine; Omni Check is built around the premise that the failure only shows up when you refuse to split the modalities apart before judging them.

## Tangible Impact

**Population**: engineering teams shipping production omni voice+vision agents — customer-support video-call assistants, AR-glasses assistants, in-car assistants — a few hundred teams across the Gemini Live / OpenAI Realtime / LiveKit-Pipecat-plus-vision builder ecosystem, who today run either text-only evals on transcribed captions or academic benchmarks that don't reflect their own product's scenarios.
**Mechanism**: catches a regression that only appears when sound and sight are evaluated jointly (e.g., the agent correctly hears "what's wrong with this" but visually misidentifies the object) before release, instead of passing two separately-graded, isolated checks.
**Measure**: number of joint-modality regressions the harness catches that a caption-then-text-eval pipeline missed on the same release candidate; agreement rate between the harness's joint score and a small human-rated panel on the same sessions; time-to-detect a deliberately injected regression compared to the team's prior eval process.

## The Honest Risks

LLM-judge-based scoring across vision and audio simultaneously is itself unproven at scale — there's a real chance this harness just relocates the reliability problem one layer up rather than solving it, trading "is the agent right" for "is the judge right." Scenario coverage also leans on only two verified public datasets, since FOCAL's repo couldn't be confirmed to exist publicly, so a given product's scenario mix — AR glasses versus an in-car assistant versus a video-call agent — may not generalize cleanly from what MultiVox and VoiceAssistant-Eval happen to cover. For teams without an existing multimodal session-recording pipeline, the real bottleneck becomes data collection, not evaluation — the harness doesn't help until that's solved first. And without a clear "run against your own data" positioning, this risks reducing to just another benchmark variant in a field that already has three of them this year.

A companion single-invocation triage skill — paste a suspicious session's transcript, a few frames, and the agent's response, get a joint verdict back — is planned for teams who want a quick read before committing to the full harness; it hasn't been written yet.

Surfaced from `research/2026-12-16-voice-multimodal-agents.md`, pattern `P4`.
