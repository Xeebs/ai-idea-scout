# Stall Watch: A True Deadlock Detector for Multi-Agent Task-Handoff Chains

Your multi-agent run just went quiet. No error, no stack trace — just silence, a rising token bill, and a timeout counter you set arbitrarily weeks ago. Was it stuck, or just slow? Right now, for teams running LangGraph, CrewAI, or AutoGen in production, there's no way to tell the difference until the clock runs out.

## The Gap

An open GitHub issue on [Shinraya-Tech-Labs/AgentWatch](https://github.com/Shinraya-Tech-Labs/AgentWatch/issues/750) — filed 2026-10-19, three comments, still unresolved — asks for exactly this: a tool that inspects a running multi-agent swarm and tells an operator, in real time, that two or more agents are genuinely stuck waiting on each other. What makes the gap worth noting isn't just that nobody's built it — it's *who* hasn't built it. AgentWatch exists specifically to solve agent-observability problems, and even it doesn't have this.

The closest thing on the market, AgentSonar, already ships a `cyclic_delegation` detector for LangGraph, CrewAI, and Claude Code — it catches handoffs that loop back on themselves. But a benign cycle (an agent re-routing through the same node with a decrementing retry counter) and a true deadlock (two agents each blocked waiting for the other to respond) are not the same failure, and AgentSonar's own product page lists real mutual-wait deadlock detection as "coming soon." It's also closed beta. So the state of the art today is: one vendor can tell you your agents looped, nobody can tell you they're actually dead.

## The Project

Stall Watch is a lightweight instrumentation library that hooks into a running orchestration framework's own event or callback stream — LangGraph callback handlers first, then CrewAI task-event listeners, AutoGen message-log tailing, and a generic OpenTelemetry GenAI span consumer as a framework-agnostic fallback. It builds a live directed task-handoff graph as the run progresses and classifies suspicious patterns into one of two buckets: a benign cycle (already AgentSonar's territory) or a genuine mutual-wait deadlock, where two or more agents are each blocked on the other with no forward progress possible.

When it detects the latter, it fires a configurable policy instead of leaving the operator staring at a frozen dashboard: alert immediately, auto-timeout-and-retry one leg of the stuck handoff, or apply a tie-breaking priority rule that forces one agent to yield. The core novelty is the classifier itself — distinguishing "this is looping but making progress" from "this is truly stuck" using wait-state semantics, not just cycle detection in the handoff graph.

Because OpenTelemetry's GenAI semantic conventions now give these frameworks a shared trace vocabulary, building this without a bespoke integration per framework is newly realistic — a year ago it would have meant reverse-engineering each framework's internal event bus from scratch.

## Tangible Impact

**Population**: Engineering teams running production multi-agent systems on LangGraph, CrewAI, or AutoGen — frameworks with hundreds of thousands of combined monthly downloads and GitHub stars — who today, per AgentWatch's own open issue, have no tooling for this and only find out a run stalled via a fixed timeout or a cost spike on the invoice.

**Mechanism**: Consuming the framework's own trace in real time means the mutual-wait condition is caught the moment it forms, not thirty minutes later when a hardcoded timeout finally fires. An auto-break policy can resolve a meaningful share of stalls without ever paging a human.

**Measure**: median time-to-detect a genuine deadlock against current timeout-based detection (often 5–30 minutes today); false-positive rate against benign cyclic-delegation patterns on a synthetic benchmark; wasted compute and API spend avoided per incident.

## Try It

A companion Claude Code skill, [`multiagent-handoff-deadlock-detector`](https://github.com/Xeebs/ai-idea-scout/tree/main/skills/multiagent-handoff-deadlock-detector), does the static-review half of this idea: "Statically reviews a multi-agent system's declared handoff/delegation structure (LangGraph graph, CrewAI task dependencies, AutoGen speaker transitions, or a plain-English description of who hands off to whom) to find mutual-wait deadlock risk before the system ever runs, distinguishing it from benign cyclic delegation that just loops with an exit condition."

It's a design-review tool, not a live monitor — it never reads a running trace, only a pasted-in handoff structure, so it's the thing you run *before* you ship the orchestration, not while it's running. To use it: paste your LangGraph graph definition, CrewAI task/dependency list, AutoGen speaker-transition setup, or a plain-English description of who hands off to whom into any AI chat tool using the `README.md` prompt template, or drop the `skills/multiagent-handoff-deadlock-detector/` folder into `~/.claude/skills/` for Claude Code. The runtime detector described above — the thing that watches a *live* run — is the still-unbuilt project half; the skill is the part you can use today.

## A Known Risk Worth Naming

AgentSonar's closed beta may ship full deadlock detection before anyone builds this independently, which would close the gap from underneath it — worth checking its public roadmap before committing real effort here. Separating "genuinely stuck" from "just slow" is also a real heuristic problem in its own right: get the timeout threshold wrong and you either trigger false alarms on legitimately long-running agents or miss real stalls entirely. And any auto-break policy that kills or retries a stuck leg needs to be paired with idempotency guarantees, or it risks firing the same side effect twice — this likely needs to compose with a separate side-effect-idempotency layer rather than ship alone.

Surfaced from `research/2026-11-13-multi-agent-architectures-ii.md`, pattern `P1`.
