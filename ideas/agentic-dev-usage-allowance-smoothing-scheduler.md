# Smooth Burn: A Pre-Emptive Allowance-Smoothing Scheduler for Agentic Dev Workflows

- **Status**: PROPOSED
- **Date**: 2026-12-13
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-13-agentic-ai-autonomous-agents.md · P7
- **Maturity verdict**: OPEN — genuine multi-channel search found monitoring/tracking tools only (`limitai`, `codex-usage`), one reactive queue-and-resume tool (`sehercode`) that reacts after a limit is hit rather than smoothing consumption to avoid hitting it, and two still-open OpenAI community feature requests asking for exactly this capability natively. No credible implementation closes the gap.
- **Format**: BOTH — the live pacing scheduler that watches consumption and throttles/defers tasks is persistent infrastructure; drafting a one-off pacing plan from a pasted usage history is a separable one-shot task.
- **Data Sources**: CONNECTED (project) — reads the provider's own usage/rate-limit telemetry (Anthropic/OpenAI/Codex usage API or the remaining-allowance response headers most providers already expose) to track consumption velocity in real time, and reads/writes the developer's own local queue of pending agentic tasks to decide what to dispatch now vs. defer. Both underlying signals already exist maturely at the provider/CLI level; no third-party "allowance smoothing" layer combining them exists yet — that combination is this project's actual contribution. MANUAL (skill) — user pastes their recent usage-window history (days used vs. allowance remaining) and a rough list of the week's planned agent tasks.

## The Gap
GitHub issue `openai/codex#66233` ("Codex usage limits are becoming a strategic barrier to OpenAI's developer ecosystem," 2026-12-07) describes a self-reported $200/mo Pro subscriber exhausting their weekly allowance in 2-3 days under sustained agentic development, parallel execution, and long-running tasks — a structural mismatch between billing built for bursty interactive use and agentic workflows that consume allowance continuously. Two unresolved OpenAI community forum threads ("Replace Weekly Usage Limits with Daily Rolling Caps for Codex"; "Let users control how their weekly Codex usage limit is distributed") confirm the capability doesn't exist even as a first-party feature. Every existing third-party tool found (`limitai`, `codex-usage`, `sehercode`) only monitors or reacts after exhaustion — none smooths consumption proactively to avoid it.

## The Project
A lightweight daemon/CLI wrapper that sits between a developer and their agentic coding tool, reads the provider's live remaining-allowance signal, and computes a target burn rate for the rest of the usage window (e.g., "60% of your weekly allowance left with 4 days remaining — don't exceed X tokens/day"). Once a new autonomous task launch is projected to blow past that safe rate, it queues or defers the task, or demotes it to a cheaper/smaller model, instead of letting consumption run unmanaged until the hard wall hits mid-week. The proactive smoothing algorithm is the centerpiece — explicitly distinct from the reactive "resume after you've already been cut off" tools gap analysis found.

Components: a per-provider usage-telemetry poller; a burn-rate projector; a local task queue with priority/deferral; a cheaper-model demotion policy; a CLI notification ("at current pace you'll exhaust your weekly cap by Thursday — defer tasks X and Y, or they'll auto-queue into the new window").

## Tangible Impact
**Population**: Solo developers and small teams on metered/capped agentic-coding subscription plans (the $200/mo Pro tier named in the source GitHub issue is one concrete example) running sustained parallel or overnight agentic workflows, who hit their weekly allowance in days rather than using it evenly across the window — a population self-evidenced by the cited issue plus two separate, still-open OpenAI community feature requests asking for native allowance control, indicating paying power users vocal enough to file formal requests but still waiting on a first-party fix.
**Mechanism**: Today exhausting the allowance mid-week forces either stopping agentic work entirely or buying overage/upgrading, with no warning until the wall is hit. A pacing layer turns a hard, surprising cutoff into a visible, manageable budget days in advance, letting the developer make an informed tradeoff (defer, downsize, or consciously burn through) instead of discovering the cutoff mid-task.
**Measure**: (1) reduction in allowance-exhaustion incidents per billing window for pilot users, before vs. after; (2) variance in daily token/request consumption across the week (flatter is the goal) against the pre-adoption baseline; (3) fraction of deferred/demoted tasks the user judged, in a post-hoc check, as correctly deferred rather than wrongly blocked.

## Why Now
The complaint is a December 2026 GitHub issue with two concurrently open, unresolved OpenAI community feature requests for the same capability — a live, unaddressed mismatch rather than a settled one. The raw primitives this project needs (usage-telemetry APIs, per-provider rate-limit headers) have only recently become reliably exposed enough across major agentic-coding providers to build a cross-provider pacing layer on top of them.

## Skill Angle
Given a pasted usage history and a list of planned tasks for the week, draft a day-by-day pacing plan — which tasks to run now, which to defer, which to downsize to a cheaper model — that keeps projected burn under the remaining allowance. Useful as a cheap first pass before installing or building the full live scheduler.

## MVP Sketch
Build the usage-telemetry poller and burn-rate projector for one provider (Codex CLI, matching the source complaint) wrapping its CLI invocation, track one developer's real week of sustained agentic workflow, and compare allowance-exhaustion timing with vs. without the scheduler's deferral nudges active. 2-3 weeks, 1 person.

## Risks & Open Questions
- Providers could ship native daily-rolling-caps or user-controlled allowance distribution themselves — both already requested on OpenAI's own forum — which would directly obsolete a third-party scheduler.
- Usage telemetry granularity/accuracy varies by provider and may not be real-time enough to project burn rate reliably mid-session.
- A developer may reasonably want to consciously burn through allowance for a genuinely urgent task — the scheduler must stay advisory/overridable, not a hard block, or it becomes an obstacle rather than a help.
- Low direct evidence density (one GitHub issue, few comments) — real demand breadth beyond this one reporter is unconfirmed; worth a wider validation pass before committing to the full build.
