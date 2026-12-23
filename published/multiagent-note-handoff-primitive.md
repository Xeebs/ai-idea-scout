# Fresh Eyes: Give Your Second Agent Less Context, Not More

Every multi-agent framework shipping a "handoff" feature right now makes the same bet: more shared context between agents is always better. Microsoft Agent Framework and cortexai-crew both just launched handoff primitives that broadcast the full upstream conversation to whichever agent picks up the baton next. It's a reasonable-sounding default. It's also, according to at least one practitioner who actually tried the alternative, backwards for the exact job a second agent is usually hired to do.

## The Gap

The tell came from an r/openclaw thread about getting two agents to collaborate inside Telegram. Someone trying to get a producer/reviewer pair working hit the obvious failure mode — the second agent kept agreeing with the first one instead of catching its mistakes — and posted the fix that actually worked: "Works better if they don't actually chat in real time. Have Agent 1 write a structured note, then trigger Agent 2 to review it fresh with no shared conversation history."

That's a direct contradiction of how the industry is building handoff right now. Full-history pass-through assumes a reviewing agent benefits from seeing everything the first agent saw and said. The practitioner finding says the opposite can be true: inheriting the first agent's framing makes the second agent anchor on it — echoing its blind spots and assumptions instead of independently evaluating the work. A thorough search (`gh search repos` for "agent note handoff" and "multi-agent asynchronous handoff," plus web search) turned up nothing that packages this as a real option. The closest things found were a single personal-project doc describing a manual shared-note convention, and the two mainstream "handoff" features — both of which do the opposite of what the practitioner described. Nobody has shipped context-severing handoff as a selectable, first-class mode.

It's worth being honest about how thin this evidence is: it's one Reddit reply, read via web search rather than the Reddit API directly, with no engagement numbers attached. That's exactly why the project below treats it as a hypothesis to test, not a fact to ship around.

## The Project

Fresh Eyes is a middleware/adapter layer that plugs into crewAI and LangGraph (with a generic interface for other frameworks) and turns handoff into an actual choice instead of a given. Pick `live-context` — today's default, full history passed through — or `note-handoff`: Agent 1's turn ends by writing a structured note (claim, evidence, confidence, open questions), and Agent 2 starts a genuinely fresh context window seeded only with that note, never the raw transcript.

The library does the enforcement work a careless adapter would skip: it verifies no upstream transcript leaks back into a "fresh" call. And it ships with the piece that turns an anecdote into a decision — an eval harness that runs the same two-agent task both ways and scores whether the second agent actually caught an error the first one missed, versus just rubber-stamping it. That score has a name: independent-catch-rate.

The pieces: a mode-switchable handoff adapter for crewAI and LangGraph; a structured note schema (claim/evidence/confidence/open-questions); a context-isolation enforcer; and the two-mode comparison harness itself.

## Tangible Impact

**Population**: Engineering teams building multi-step agentic pipelines on crewAI (~33k GitHub stars, self-reported use across roughly 60% of the US Fortune 500 per the project's own 2026 figures) and LangGraph (reported 34.5M+ monthly PyPI downloads) — specifically the subset running a producer/reviewer or generator/critic pair where the second agent's job is to independently catch what the first agent missed, not just continue its work.

**Mechanism**: Today every mainstream handoff defaults to full-history pass-through, so a reviewing agent inherits the first agent's framing and is measurably more likely to agree with it than catch its errors (the same "echo the upstream agent's hallucination" failure mode that shows up in multi-agent voting contexts, here showing up in sequential handoffs instead). Giving teams a selectable note-handoff mode — with an eval showing when it actually improves independent-catch-rate versus when live context wins — lets them pick deliberately instead of defaulting to "more context is always better."

**Measure**: (1) On the comparison harness, note-handoff mode's independent-catch-rate (does Agent 2 flag an intentionally-seeded error in Agent 1's output) measured against live-context mode's rate on the same seeded-error task set. (2) Time/token cost per handoff for each mode (note-handoff should show materially lower downstream context-window cost). (3) Adoption signal: at least one of the practitioner threads citing this workaround (r/openclaw) or a similar hand-rolled convention switches to the packaged adapter within 90 days of release.

## Try It

There's no packaged skill for this one yet — Fresh Eyes is still at the idea stage, not written as a `skills/` directory you can drop into Claude Code or paste into a chat tool. If a skill version does get synthesized, it'll live at `skills/multiagent-note-handoff-primitive/`.

In the meantime, the design task underneath it is usable on its own, by hand: describe your two-agent pipeline — what Agent 1 produces, what Agent 2 is supposed to evaluate or build on — to any capable AI assistant and ask it to draft (1) a structured note schema for that specific handoff (claim, evidence, confidence, open questions, explicitly excluding raw process narration) and (2) a "fresh-context reviewer" checklist that tells Agent 2 to judge the note on its own merits instead of inferring Agent 1's reasoning trace. That's useful today, independent of whether anyone ever builds the library — it's the fix for anyone currently piping raw conversation history between two agent calls.

Worth flagging before you build on this: framework maintainers could add a much smaller "summarize-only" handoff option natively and absorb most of the value here, and the effect might just be "well-written notes help" rather than "severing context specifically matters" — which is exactly why the eval harness tests a third condition (note-with-history) to isolate the real variable before anyone commits to the full library.

---

Surfaced from `research/2026-11-20-multi-agent-architectures.md`, pattern `P1`.
