# Switchboard: An Open Mid-Conversation Modality and Language-Switching Decision Engine for Voice Agents

- **Status**: PROPOSED
- **Date**: 2026-12-17
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-17-voice-multimodal-agents.md · P5
- **Maturity verdict**: OPEN (GitHub search for "modality switching multimodal agent voice text" returned nothing relevant; WebSearch confirmed Sierra's implementation is closed/proprietary with no SDK for the switching logic; the closest named competitors — Voiceflow, ElevenLabs, per ElevenLabs' own comparisons — only cover voice+chat, not autonomous within-conversation modality decisions or mid-call language-following)
- **Format**: PROJECT

## The Gap
Sierra's voice agents autonomously decide, within one ongoing conversation, whether to respond in voice, text, or a visual element, and separately detect and follow a caller's switch to another language mid-call without the caller asking (reported across multiple December 2026 industry roundups, voiceaispace.com and aitoolly.com). Both capabilities are reported exclusively as Sierra's own proprietary product behavior; no open-source framework, paper, or competing vendor offers an equivalent, and no SDK exposes the switching logic itself.

## The Project
A pluggable decision layer that sits at a voice agent's response-generation step and computes two independent scores per turn. First, a modality-fit score: given what the response needs to convey (a short confirmation, a long list, a chart, a form) and the caller's current channel state (is a screen currently active in this session, did they just glance away from audio-only), decide whether to answer in voice, text, or a rendered visual element. Second, a language-continuity score: a streaming language-ID pass watches the ASR output turn by turn, and when it crosses a confidence threshold for a language different from the conversation's current one, the agent switches its own response language and continues — without requiring the caller to explicitly request a switch. Built framework-agnostic so any stack running on LiveKit or Pipecat can add this behavior instead of it being locked to one vendor's platform.

Components: a per-turn content-classifier for modality fit, a client-capability detector (is a screen currently available in this session), a streaming language-ID monitor with hysteresis to avoid flip-flopping on brief code-mixing, a language-switch continuation policy, and a scripted multi-turn, multi-modality, multi-language test suite.

## Tangible Impact
**Population**: bilingual and multilingual callers who code-switch naturally mid-conversation — roughly 68 million U.S. residents speak a language other than English at home per Pew Research Center estimates — interacting with AI voice agents across insurance, healthcare scheduling, and customer-support lines that aren't Sierra customers.
**Mechanism**: today, a caller who switches languages mid-call either gets stuck with a non-Sierra agent responding in the wrong language, has to explicitly ask for a switch, or has the turn fail outright. An open modality/language-switching layer available to any builder — not just enterprises that can afford Sierra — lets a much larger set of smaller vendors and in-house teams serving these populations offer the same lower-friction interaction Sierra currently reserves for its own customers.
**Measure**: task-completion rate on scripted code-switching test conversations; number of explicit "please switch to Spanish"-type requests needed before/after; human-reviewer-rated modality-selection appropriateness on a held-out conversation set.

## Why Now
Sierra's shipped feature (announced September 2026, still referenced in December 2026 roundups) confirms real market demand exists now; open streaming language-ID (Whisper's built-in language detection, other open multilingual ASR) and multimodal LLM APIs now capable of returning structured UI elements (MCP UI, A2UI emerging in this same research cycle) make this newly buildable without proprietary infrastructure for the first time.

## MVP Sketch
Build as a LiveKit/Pipecat pipeline plugin; construct a scripted 20-conversation test set covering code-switching and modality-need scenarios (a mix of short-answer, list, and visual-appropriate requests); single validating experiment: does the layer reduce explicit-switch-requests and improve modality-choice ratings versus a baseline single-modality/single-language agent run on the same scripts. Target: 3–4 weeks for two people.

## Risks & Open Questions
- False-positive language switches on brief loanwords or within-sentence code-mixing (not a true sustained switch) could cause jarring, unwanted behavior — needs careful hysteresis and confidence thresholds, not a naive per-turn language-ID call.
- Reliable modality decisions depend on accurate client-capability signaling, which varies in maturity across voice-platform SDKs.
- Sierra may open its own API/SDK for this capability before an open alternative matures, shrinking the differentiation window.
- Scripted test conversations may not capture real bilingual callers' actual code-switching patterns — validating against real (anonymized) bilingual call data before committing further is a near-term priority, not an afterthought.
