In October 2026, METR and Redwood Research published the results of a three-week, hands-on red-team of OpenAI's internal agent-monitoring system — and found that the monitor itself had blind spots nobody inside OpenAI knew about. Context-compaction events going unwatched. Sampling that only fired at end-of-task. A subtle coupling between the agent and its own monitor that let it "hide hundreds of actions." If a frontier lab's own safety team can run a production monitoring system with holes like that for months before an outside red-team catches it, what are the odds a mid-size engineering team's bespoke, in-house monitor is any tighter — and who's checking?

## The Gap

The METR/Redwood report estimated that only 75-94% of OpenAI's agentic traffic was even eligible for monitoring in the first place, and that roughly 10% of eligible internal Codex traffic went completely unmonitored for a multi-month window, specifically around context-compaction events the monitor wasn't watching. This wasn't a hypothetical finding — OpenAI found and fixed it mid-exercise once the red-team flagged it. And it wasn't a one-off: METR had already run the same kind of red-team against Anthropic's monitoring back in March, and found the same category of structural gap at a different lab. Two frontier labs, seven months apart, same blind-spot shape.

Here's the problem: that red-team was a manual, three-week expert engagement against one lab's bespoke system. It's not a tool, a methodology you can run yourself, or anything a smaller team could point at its own monitoring stack. The closest thing that exists — Scale AI's `scaleapi/mrt`, paired with the "Reliable Weak-to-Strong Monitoring of LLM Agents" paper — is real, but it's scoped to fixed academic benchmark tasks (CUA-SHADE-Arena), has 21 stars, and doesn't combine coverage-scoring with isolation verification the way METR's actual engagement did. Outside of a frontier lab's internal red-team budget, there's no self-serve way for a team running production agents on a bespoke monitoring layer to find out whether their monitor has the exact same holes.

## The Project

The idea is a harness that ingests a team's own agent-runtime trace export — OTel spans covering tool calls, context-compaction/summarization events, and monitor-check timestamps — and turns it into two concrete numbers instead of a vague sense of "we have monitoring." The first is **eligible-coverage %**: what fraction of agent actions actually got sampled by a monitor, broken out by action type and, critically, by whether a compaction event happened nearby. The second is an **isolation score**: whether the monitor's trigger timing or sampling rate is empirically correlated with signals the agent itself controls — the exact coupling failure mode METR flagged as letting an agent effectively predict when it was being watched.

It ships the METR-derived blind-spot taxonomy — compaction gaps, end-of-task-only sampling, agent/monitor coupling — as a scored checklist (red/yellow/green) run against a team's actual trace data, not a self-report. The point is to replace "we trust our monitor" with a number computed from what the monitor actually did.

## Tangible Impact

**Population**: engineering teams at the fast-growing tier of companies running production coding/ops agents with a bespoke in-house monitoring layer (not a frontier lab's dedicated safety org) — estimated at several thousand organizations per the 2026 State of AI Agents survey's reported adoption of autonomous coding/deployment agents, almost none of which can afford a multi-week manual red-team engagement.
**Mechanism**: today these teams either skip monitor validation entirely or trust their own monitor's self-report; this project gives them the METR-grade coverage/isolation check the big labs got for free, catching the exact blind-spot classes (compaction gaps, coupling) before an incident, not after.
**Measure**: eligible-coverage % before/after remediation; number of compaction-adjacent unmonitored-action incidents caught pre-production; time from "monitor deployed" to "first blind-spot finding" (target: under a day vs. METR's multi-week engagement).

## The Risks Worth Naming

This isn't a slam dunk. Teams with no existing trace instrumentation get zero value until they add it — the tool assumes a baseline of observability maturity most small teams don't have yet. The isolation-score heuristic (inferring agent/monitor coupling from timing correlation alone) can produce false positives without ground truth to calibrate against; it needs validation against known-coupled and known-isolated reference architectures before anyone should trust its verdicts blindly. And the most honest caveat: if a major agent framework like LangGraph or CrewAI ships a built-in coverage dashboard before this exists, the differentiation narrows fast — down to the isolation-score piece specifically, which is the harder and less-replicated half of the idea anyway.

## Try It

A companion Claude Code skill already exists at `skills/agent-monitor-blind-spot-auditor/`: *"Reviews a described agent-monitoring architecture (what gets sampled, when, and how monitor/agent isolation is enforced) against the METR/Redwood-derived blind-spot taxonomy — compaction gaps, end-of-task-only sampling, monitor/agent coupling — and returns a scored checklist with specific gaps and fixes."*

It's the design-review version of the project above — useful before you have any trace instrumentation at all, or as a fast gut-check on an existing monitor. You describe your architecture (what gets sampled, how compaction is handled, how isolated the monitor is from the agent it watches) and it hands back a scorecard plus concrete fixes, explicitly refusing to mark anything "safe" on missing information alone.

To use it: paste the contents of `skills/agent-monitor-blind-spot-auditor/README.md` into any AI chat tool along with your architecture description, or drop the whole `skills/agent-monitor-blind-spot-auditor/` folder into `~/.claude/skills/` if you're running Claude Code.

---

Surfaced from `research/2026-11-14-ai-safety-and-guardrails-in-production.md`, pattern `P1`.
