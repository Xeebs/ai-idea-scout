# Same Character: A Persistent Persona-State Layer for Voice Agents

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-14-voice-multimodal-agents.md · P4
- **Maturity verdict**: PARTIAL (gap-analyst: a cluster of hobbyist persona-plus-memory voice/chat companion repos exist — `Lynpoint/CyberVerse`, `phantomyard/phantombot`, `AlanY1an/echovessel`, several persona-chat clones — but none specifically targets or evaluates behavioral/persona drift over 50+ turns and across sessions, distinct from vocal-ID consistency; the PERMA arXiv benchmark (2603.23231) independently confirms this remains an open research problem for memory-equipped agents generally)
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads conversation turns directly from the host voice-agent runtime's own session stream (a LiveKit, Pipecat, or vendor webhook event, all mature today) and writes to a persona-state store the project builds and owns; no third-party persona data API is needed, since the input is the live conversation itself.

## The Gap
Users explicitly want a voice agent's persona — tone, character, relationship context — to persist across separate calls and remain stable over a single long conversation, rather than resetting or drifting as context fills up. The OpenAI community forum thread "Voice Chats Should Support Persistent Character Roles" is a direct, unmet feature request; a vendor guide notes that leaning on the LLM alone loses persona information past 50+ turns, and that locking a voice ID solves vocal consistency but not behavioral consistency. The PERMA benchmark confirms current memory-equipped agents still measurably fail at this.

## The Project
A dedicated persona-state layer, separate from general fact/working memory, that tracks a small structured profile per persona (tone descriptors, relationship history markers, standing commitments, forbidden behaviors) and re-injects a compact, explicit persona summary at every turn and every new session — instead of hoping either the LLM's context window or a generic fact-recall memory vendor (e.g., mem0-style retrieval) happens to preserve it. The layer includes a drift detector: it periodically samples recent turns against the stored persona profile and flags when the agent's actual tone/behavior has diverged, so an operator can see degradation before a user complains "this doesn't feel like the same character."

## Tangible Impact
**Population**: Builders and operators of voice-first AI companion, roleplay, and branded-assistant products — a population anchored by companion apps like Character.AI, which has reported roughly 20 million monthly users at points in 2024–2026 (company figures, widely reported), a meaningful share of whom use its voice mode; also relevant to any brand deploying a named, persona-consistent customer-service voice agent across repeat calls.
**Mechanism**: A persistent, explicitly-tracked persona profile stops a character from "forgetting who it is" between sessions or drifting mid-conversation, directly addressing the exact complaint named in the OpenAI forum thread — this is a user-retention lever for companion products (inconsistency breaks the illusion that drives engagement) and a brand-consistency lever for commercial voice agents.
**Measure**: (1) a persona-consistency score (annotated rate of in-character violations per 100 turns) before vs. after adopting the layer, on a held-out long-conversation test set; (2) user-reported "doesn't feel like the same character" complaint rate in a pilot deployment; (3) cross-session persona-recall accuracy (does the agent correctly reference persona-relevant history from a prior call) measured against a scripted multi-session test suite.

## Why Now
Voice-first companion and persona products have scaled to tens of millions of users in 2026 (per the digest's own evidence and the companion-app population above) at exactly the moment the forum thread, vendor guidance, and the PERMA benchmark all converge on naming this as unresolved — the demand signal and the admitted gap are both freshly dated, not stale.

## Skill Angle
A companion skill takes a batch of pasted conversation transcripts from the same persona/bot across multiple sessions and produces a persona-consistency audit: specific turns where tone, stated facts about the character, or stated relationship history contradict an earlier session, plus a drafted persona-profile spec (the compact fields a runtime layer should track) a team could hand to an engineer — valuable standalone for teams not yet ready to adopt the full runtime layer.

## MVP Sketch
A small persona-state service (SQLite-backed to start) keyed on caller/user ID, storing a <500-token persona summary updated after each session by a cheap LLM call that diffs new persona-relevant statements against the stored profile. The validating experiment: run a scripted 3-session, 150-turn conversation through an off-the-shelf voice agent with and without the layer, and have human raters score persona consistency blind to which transcript used it.

## Risks & Open Questions
- "Persona drift" is inherently fuzzier to measure than factual memory accuracy — the drift-detector's own judgment calls need validation against human raters before teams can trust its alerts.
- Risk that a sufficiently long context window (as frontier model context grows) partially substitutes for this within a single session, narrowing the layer's value to the cross-session case specifically.
- Overlaps conceptually with general agent-memory products (mem0, Letta) already in this index — this idea needs to stay scoped to persona/behavioral state specifically, not re-build general fact memory, to stay distinct.
- Unclear whether companion-app vendors would adopt a third-party layer versus building this in-house once they recognize the gap themselves.
