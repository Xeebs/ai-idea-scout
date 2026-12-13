# Home Mesh: A Self-Hostable Voice+UI+A2A Personal Life Agent

Anyone running a local voice assistant has already solved the hard part everyone assumes is hard — wake word, STT, local LLM, TTS, all privacy-preserving, all on their own hardware. What they haven't solved is the much smaller, much lonelier problem: that agent only ever talks to itself. Ask it to coordinate with a partner's separate instance, or hand a subtask to a specialized calendar or grocery agent, and it has nowhere to go but back out to the cloud — or nowhere at all.

## The Gap

A Show HN entrant called Zaelar — "self-hostable life agent with voice, UI and network A2A" — is attempting exactly this combination right now, with just 3 points and essentially no traction. That's not evidence the idea is bad; it's evidence nobody has landed it yet. The gap-analyst went looking for a project that cleanly combines all three pieces — self-hosted voice, a UI, and standards-based agent-to-agent (A2A) networking — and came back with three partial builds instead of one finished one: Eidan covers A2A and UI with AGPL self-hosting but no voice; Magec has a full self-hosted voice pipeline (wake word, VAD, STT, TTS) but lists A2A as an unchecked roadmap item; agent-mesh has local voice and text UI but speaks a custom Nostr-flavored protocol instead of standard A2A. Three teams, independently, are reaching for the same missing connector and none has built it.

This isn't a thin signal either — the same underlying gap surfaced independently across three separate research cycles over roughly a week (research digests from November 13, 18, and 21), each time landing on the same unresolved seam. And it's sitting on top of demand that's already proven: the broader move to self-hosted, privacy-preserving voice assistants (Home Assistant's own Assist stack chief among them) is itself a saturated, thoroughly-built pattern. People clearly want their voice agent local. The next thing they want — for it to stop being an island — is the part nobody's shipped.

## The Project

The proposal is a reference "life agent" that pairs a local voice pipeline — wake word, STT, local LLM, TTS, following the already-mature Wyoming-protocol pattern Home Assistant's Assist relies on — with a lightweight local UI and a standards-compliant A2A server and client. The agent can advertise what it can do to other agents via an A2A "agent card," and delegate subtasks to agents it doesn't implement itself: ask the grocery agent what's running low, get the answer spoken back through the same voice front-end that took the original request.

The architecture deliberately reuses rather than rebuilds: the voice front-end comes straight from the mature local-voice-assistant stack, and the UI is a minimal setup/permissioning/history surface, not a new product. The genuine new work — the piece none of the three existing partial builds has — is the A2A gateway translating the agent's internal tool calls into A2A task requests and responses. Everything else here has been built before, separately. The gateway is the connector that's never existed.

## Tangible Impact

**Population**: the self-hosted/home-lab AI community — r/selfhosted (roughly 550K–880K members per third-party trackers) and r/HomeAssistant (roughly 576K members) — specifically the subset already running a local voice assistant (Home Assistant Assist, or a DIY Whisper/Ollama/Piper stack) who hit a wall the moment they want that assistant to coordinate with a second agent — a partner's separate instance, a dedicated calendar or finance agent — without routing everything back through a cloud service.

**Mechanism**: a standard A2A gateway turns an isolated single-household voice bot into a networked peer that can hand off a subtask to another self-hosted agent and speak back the combined result — closing the exact gap Zaelar's early, low-traction attempt and the three piecemeal building-block projects are each independently reaching for but haven't connected.

**Measure**: number of distinct self-hosted agent types successfully interoperating via A2A in a reference household setup (target: 3+ — voice front-end, calendar agent, smart-home agent); end-to-end voice-to-delegated-task-and-back latency; percentage of a defined household-task benchmark (reminders, device control, cross-agent lookups) completed with zero cloud API calls.

## Why Now

Home Assistant's Assist pipeline and the surrounding local-voice tooling — the Wyoming protocol, faster-whisper, Piper — matured enough this year that "self-hosted voice assistant" is now a solved, well-documented starting point rather than an open research problem. That frees a small team to spend its entire budget on the one piece that's genuinely unbuilt: the A2A layer. And Google's A2A protocol is itself an open, published spec with growing adoption across the agent-infra world, which means a voice-first A2A implementation is buildable against an existing standard rather than something that first requires inventing one.

## Try It

No companion Claude Code skill has been written for this one yet — the idea is tagged `Format: BOTH`, and the skill angle (a one-time adoption-planning aid: describe your current self-hosted stack, get back a concrete A2A agent-card draft plus which of your existing tools could be exposed as A2A-callable capabilities) is scoped in the idea file but hasn't been built out as a `skills/` entry. If you want to prototype the project itself, the MVP sketch scopes a buildable first slice: one Raspberry Pi or home-server install, a reused local voice pipeline, a minimal A2A server exposing 2–3 capabilities, and an A2A client delegating a third capability to a toy second agent — validated against a scripted 10-task household benchmark run entirely by voice, with zero outbound cloud calls.

## Why This Might Not Be Easy

A2A adoption outside enterprise agent-infra circles is still thin — this bets that building against the protocol itself (rather than a bespoke format) is worth it for a home-user audience that may not yet care about talking to agents that don't exist for them. Zaelar's near-zero traction and Magec's "unchecked roadmap item" status for A2A both hint at real technical friction wiring a voice pipeline's state machine to an async request/response protocol — that deserves an early prototype, not an assumption it's trivial. And if Home Assistant ships native A2A support before this gets built, the differentiated niche collapses into "just use Home Assistant" — worth a fresh look at HA's own roadmap before committing real effort.

Surfaced from `research/2026-11-21-voice-multimodal-agents.md`, pattern `P7` — independently corroborated by `research/2026-11-13-voice-multimodal-agents-ii.md` P7 and `research/2026-11-18-voice-multimodal-agents.md` P7.
