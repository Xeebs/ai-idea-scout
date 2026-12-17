An autonomous agent gets stuck, pages a human, and hands over... a paragraph. Meanwhile the thing that actually knows what went wrong — every tool it called, every fix it already tried and ruled out — sits in a trace file nobody reads until they've wasted ten minutes re-discovering it by hand.

## The Gap

The "repeat yourself after a transfer" complaint is old news in customer support, and the industry has mostly fixed it there: vendor write-ups from eesel.ai and Helply describe it as the dominant handoff complaint, and a Gartner stat cited by Helply puts a number on the cost — only 27% of customers will give a chatbot a second chance after a bad handoff. Products like Fini, Voiceflow, Kommunicate, Hiver, and Fullview have answered that by passing the full chat transcript, customer history, and an AI-written summary to the human agent at takeover. For a scripted support bot handing off a conversation, that's a solved problem.

But none of those products were built for what happens when it's not a chatbot escalating a conversation — it's an autonomous agent escalating a piece of technical work. A coding agent, an SRE agent, a procurement-workflow agent. What the receiving human needs in that case isn't a conversation transcript; it's the actual working history — which tools got called, with what arguments, what came back, and which fixes were already tried and ruled out before the agent gave up. That payload doesn't exist in any of the handoff products found. The sources frame the broader handoff-UX failure as still flooding SaaS forums and Reddit threads in early 2026, and the gap gets sharper, not smaller, as more teams move agents from "chat with a customer" into "do real technical work" — the conversational case is covered; the technical one isn't.

## The Project

The fix is a capture-and-render layer that lives inside an autonomous agent's own execution loop. As the agent works, it logs every tool call — what was called, with what arguments, what it returned — and tracks every distinct fix attempt along the way. The moment the agent escalates, that captured trajectory gets rendered into a structured handoff package: what the user originally asked for, the full tool-call timeline and its outcomes, which fixes were tried and ruled out (and why), and the specific sticking point that triggered the escalation.

The core idea is simple but easy to get wrong: the human should see the agent's *actual* working history, not a prose summary the agent wrote about itself after the fact. Self-written summaries can quietly omit or misrepresent what really happened. A trajectory-grounded package can't.

Four pieces make it work. A trajectory capture hook wraps the agent framework's existing tool-call or callback interface — no new instrumentation layer, just tapping what's already there in LangGraph, AutoGen, CrewAI, or a custom loop. A fix-attempt classifier is the hard part: it has to tell a genuinely distinct attempted fix apart from a retry of the same approach, so the package reads as a clean decision trail instead of a dumped call log. An escalation-package renderer turns that into a structured document — original ask, tool-call timeline, ruled-out fixes with reasons, current sticking point. And a delivery adapter pushes it out over whatever Slack, email, or ticketing webhook a team already uses for escalations.

## Tangible Impact

**Population**: On-call engineers, ops staff, and support specialists at companies running autonomous agents for technical, multi-step work (AI SRE/ops agents, AI coding agents, AI procurement/workflow agents) who get paged or ticketed when the agent escalates — a distinct population from the generic chatbot-to-human-CS-agent case the existing vendor products (Fini, Voiceflow, Kommunicate) target, since those receive a customer conversation, not a technical working trajectory with tool calls and ruled-out fixes.
**Mechanism**: Today when an autonomous agent escalates a stuck technical task, the receiving human either gets a thin AI-written prose summary (which can omit or misrepresent what was actually tried) or has to read raw logs/traces themselves to reconstruct what happened — both cost real time and risk the human re-attempting a fix the agent already ruled out. A structured, trajectory-grounded handoff package lets the human start from exactly where the agent stopped, with the ruled-out paths visibly marked.
**Measure**: (1) Time from escalation to the human's first productive action (not spent re-deriving context), measured on a pilot team's real escalations, vs. a baseline of prose-summary-only handoffs. (2) Rate of the human re-attempting a fix the agent had already tried and ruled out (target: near-zero with the package vs. a measured baseline without it). (3) Human-rated completeness of the handoff package against the agent's actual captured trajectory, on a held-out sample of real escalations.

## Worth Saying Plainly

The weakest point of this idea is also the most honest one: an agent-observability vendor already sitting on the raw tool-call data — LangSmith, Arize, Datadog — could ship an "escalation export" as a fairly natural extension of what they already capture. If that happens, the project's differentiated case for existing isn't instrumentation anymore, it's the fix-attempt classifier and the format discipline around what the human actually sees. That classifier is also the riskiest piece to build well: get it too coarse and retries get mislabeled as distinct attempts, cluttering the package; get it too aggressive and it collapses genuinely different approaches into one, hiding real signal. And there's a quieter risk — teams may just resist adding capture overhead to an agent's hot path for a case that, by definition, is rare.

## Try It

No companion Claude Code skill exists yet for this idea. The "Skill Angle" in the underlying idea file describes what one would do, though: given an escalated agent run's tool-call log or trace export plus the original task, it would reconstruct the attempt timeline, classify genuine fixes from repeats, and produce the same structured handoff package by hand — useful today, without wiring up the full capture middleware, for any team that wants to try the format before building the instrumentation layer.

---

Surfaced from `research/2026-12-17-agentic-ai-autonomous-agents.md`, pattern `P5`.
