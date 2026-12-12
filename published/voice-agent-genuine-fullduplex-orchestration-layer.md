# Genuine Duplex: An Open Orchestration Layer That Actually Exploits Full-Duplex Voice Models

For as long as voice agents have existed, "listening" and "speaking" have been treated as mutually exclusive states. The moment the model starts talking, the microphone effectively stops mattering — any incoming speech has to cancel the output and restart the turn from scratch. That's not a law of physics, it's an artifact of how cascaded speech-to-text → LLM → text-to-speech pipelines are built. And for the first time, the models underneath that assumption have quietly stopped needing it.

## The Gap

In a single 10-day window in November 2026, three separate vendors shipped voice models that can genuinely listen while they're still talking: OpenAI's GPT-Live-1.1, Microsoft's MAI Realtime 1, and the open, self-hostable Haru-4B. That's not a rumor or a roadmap slide — it's three independent Hacker News launches landing almost on top of each other. None of them need the stop-cancel-restart dance that every mature barge-in tool is built around.

And that's the catch: the orchestration layer hasn't caught up. LiveKit Agents and Pipecat — the two frameworks most teams actually ship on — are mature and widely adopted, but every barge-in implementation found in this research run, from maintained frameworks down to one-off GitHub repos (`quantumCF/voice-agent-barge-in-tests`, `Divabhattacharya/livekit-barge-in-agent`, `skx56/Echo`), is built on the same cancel-and-restart premise: detect voice activity, kill the current generation, start a new turn. There's a secondhand claim floating around that LiveKit/Pipecat already "shipped full-duplex support," but a second source directly contradicts it, and GPT-Live's own public API availability is itself unconfirmed — one account describes it as consumer-ChatGPT-only. So even the loudest claim that this gap is already closed doesn't hold up cleanly. Even this repo's own prior ideas on the subject — the six-way interruption classifier and the self-echo filter — were built for a world where the model has to stop to listen. A model that doesn't need to stop changes the shape of the problem entirely.

## The Project

The pitch is a session manager built from the ground up around full-duplex semantics rather than a turn-state machine bolted onto a model that happens to support overlap. Instead of toggling between "agent speaking" and "agent listening," the core primitive is a single continuous bidirectional audio stream: incoming speech gets transcribed and scored for relevance *while* the model is still generating its own output, and the model is allowed to actually do what it's capable of — backchannel with a quiet "mm-hm," absorb a mid-sentence correction without a hard stop, or keep talking straight through a non-salient interjection.

Three pieces make that real. A session manager wraps the native bidirectional stream of MAI Realtime or Haru-4B directly, instead of simulating duplex behavior on top of a turn-based API. A relevance-scoring hook replaces today's binary barge-in decision with a three-way call — interrupt, soft-blend, or ignore — based on what the overlapped speech actually is. And an adapter shim lets teams already running LiveKit or Pipecat swap in a full-duplex backend without tearing out their existing call-flow logic.

## Tangible Impact

**Population**: small and mid-size teams building AI phone-support and intake agents on the current generation of voice platforms — RingCentral-cited industry data puts autonomous task completion at 69% across 191 production voice-AI deployments, and vendor surveys report 80% of businesses planning AI voice integration by 2026 — plus the much larger downstream population of people who call those lines and currently experience the perceptible stop-and-restart lag of cascaded barge-in even on "state of the art" platforms.
**Mechanism**: a genuinely full-duplex orchestration layer removes the stop-cancel-regenerate round trip entirely for interruptions and corrections, so a caller correcting a detail ("no, next Tuesday, not Thursday") gets absorbed mid-utterance rather than triggering a visible restart; this closes the natural-conversation gap cascaded pipelines structurally cannot close no matter how fast their VAD gets.
**Measure**: time-to-acknowledge an overlapping correction (target: sub-300ms, vs. the multi-hundred-ms cancel-regenerate round trip typical of cascaded barge-in); rate of "false restart" events (agent audibly truncating speech unnecessarily) on a scripted 30-call benchmark; blind-listener naturalness score (MOS-style A/B) against the same scenarios run through a conventional cascaded cancel-and-restart pipeline.

## Try It

No companion skill exists for this idea yet — it's tagged `Format: BOTH` in the idea file, with a described skill angle (a design-review aid that takes a description of a team's existing voice-agent pipeline and drafts a migration plan toward a full-duplex backend), but the skill itself hasn't been written to `skills/` as of this writeup. If that changes, this section will be updated to link it.

In the meantime, the idea file's MVP sketch is concrete enough to build from directly: a Python session manager wrapping MAI Realtime 1 (or Haru-4B if preview access to MAI doesn't come through), a keyword/intent relevance-scoring hook, wired into one real phone call over Twilio/SIP, validated against a 15-scenario scripted call set.

## The honest risks

Two of the three provider bets underneath this are not fully in hand yet. MAI Realtime 1 is confirmed preview/limited-access as of this writing — Azure Foundry gated, with Agoda and Reservations.ai named as the current testers — so the MVP may be forced onto Haru-4B alone if that access doesn't come through, narrowing what gets validated at launch. GPT-Live's public API status is genuinely unconfirmed; if it never ships one, the addressable provider set for this project stays limited to Microsoft and open-model options. And the contradicted claim about LiveKit/Pipecat already shipping full-duplex support deserves a second, harder look before anyone commits real engineering time to this — if it turns out to be true, the differentiation here narrows sharply. Underneath all of that sits the actual hard problem: scoring overlapped speech for relevance in real time — telling a real correction apart from a filler word — is itself unsolved, not a detail this project can borrow pre-solved from existing barge-in classification work.

Surfaced from `research/2026-11-21-voice-multimodal-agents.md`, pattern `P1`.
