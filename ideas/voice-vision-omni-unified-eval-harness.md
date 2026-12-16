# Omni Check: A Unified Voice+Vision Quality Eval Harness for Multimodal Agents

- **Status**: EXPLORING (promoted 2026-12-16 cycle 478: evidence density — ≥2 independent threads, three concurrently-published 2026 benchmarks (FOCAL, MultiVox, VoiceAssistant-Eval) plus Arize's glossary warning all independently naming the same conflated-eval gap)
- **Date**: 2026-12-16
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-16-voice-multimodal-agents.md · P4
- **Maturity verdict**: PARTIAL — MultiVox (`ramaneswaran/multivox`) and VoiceAssistant-Eval (`mathllm/VoiceAssistant-Eval`) are real, evaluable, public-code benchmarks, not just papers; FOCAL's repo could not be independently located. All remain research-stage, each covering a different modality slice, and none is cited as adopted tooling by any production eval harness.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — ingests a team's own recorded multimodal sessions via their voice+vision agent's existing session-recording/egress mechanism (e.g., LiveKit Egress for combined audio+video track capture, or a vendor's own session export), both mature today; seeds scenarios from the public MultiVox and VoiceAssistant-Eval datasets. MANUAL (skill) — the user pastes a session transcript, a few representative frames, and the agent's response directly.

## The Gap
Arize's glossary warns that "captioning or transcribing media and then running a text evaluation evaluates the caption pipeline and the text behavior combined" — today's common practice conflates the two. Three separate 2026 papers (FOCAL, MultiVox, VoiceAssistant-Eval) independently state prior benchmarks cover only a subset of listening/speaking/viewing, and three concurrently-published attempts at closing the same gap in the same few months is itself the strongest signal nobody has the production version yet.

## The Project
A harness builders run against their own omni voice+vision agent — not an academic benchmark replication — combining a scenario generator producing paired audio+image/video test cases requiring joint listening, speaking, and seeing (seeded from MultiVox/VoiceAssistant-Eval, extended with the team's own recorded sessions), a joint scorer evaluating acoustic/paralinguistic appropriateness, visual grounding, and conversational coherence together rather than in isolation, and a regression report flagging exactly the "sounds right but saw wrong" conflation Arize warns about.

Components: scenario/dataset seeder adapting public MultiVox + VoiceAssistant-Eval data; session recorder/importer; joint cross-modal faithfulness scorer; regression report generator comparing runs over time.

## Tangible Impact
**Population**: engineering teams shipping production omni voice+vision agents — customer-support video-call assistants, AR-glasses assistants, in-car assistants — a few hundred teams across the Gemini Live / OpenAI Realtime / LiveKit-Pipecat-plus-vision builder ecosystem, who today run either text-only evals on transcribed captions or academic benchmarks that don't reflect their own product's scenarios.
**Mechanism**: catches a regression that only appears when sound and sight are evaluated jointly (e.g., the agent correctly hears "what's wrong with this" but visually misidentifies the object) before release, instead of passing two separately-graded, isolated checks.
**Measure**: number of joint-modality regressions the harness catches that a caption-then-text-eval pipeline missed on the same release candidate; agreement rate between the harness's joint score and a small human-rated panel on the same sessions; time-to-detect a deliberately injected regression compared to the team's prior eval process.

## Why Now
Three independently-published 2026 benchmarks attacking the same gap in the same months is confirmed by the gap-analyst as the clearest "unsettled" signal available; two of the three (MultiVox, VoiceAssistant-Eval) already ship usable public datasets/code this project builds on rather than inventing from scratch — buildable now, not blocked on anything new.

## Skill Angle
Trigger: a developer has one suspicious session from a multimodal voice+vision agent and wants a quick joint-quality read before committing to the full harness. Inputs: the session transcript, 2-4 representative frames, and the agent's actual response. Output: a structured verdict scoring acoustic/paralinguistic appropriateness, visual grounding, and conversational coherence separately and jointly, flagging specifically where a "sounds right but saw wrong" conflation applies, with concrete fix suggestions. The skill is a single-invocation triage judgment; the project is the persistent, scheduled, CI-integrated harness with its own scenario dataset and report history.

## MVP Sketch
Clone MultiVox's public dataset/runner, wire a joint-faithfulness LLM-judge prompt scoring all three axes from a single transcript+frame+response triple, run it against 20 of a team's own recorded sessions, and compare flagged issues against an independent human reviewer's read of the same 20. Stack: Python, MultiVox/VoiceAssistant-Eval repos as seed, a vision-capable LLM judge, a lightweight report. Single experiment: does the joint score catch the human reviewer's flagged issues at usable precision/recall, especially cross-modal conflation cases a text-only eval would miss?

## Risks & Open Questions
- LLM-judge-based joint scoring on vision+audio is itself unproven at scale; the harness may relocate the reliability problem rather than solve it.
- Rests on only two verified public datasets (FOCAL's repo wasn't found), so scenario coverage may not generalize to a given product (AR glasses vs. video call).
- Teams without an existing multimodal session-recording pipeline face data collection, not evaluation, as the real bottleneck.
- Risks reducing to "yet another benchmark variant" unless clearly positioned as run-against-your-own-data, not a leaderboard submission.
