# Soft Landing: A Graceful Degradation Controller for Guardrail Latency Budgets

Every production LLM team eventually hits the same wall: the guardrails are working, latency creeps past budget, and someone reaches for the kill switch. Not for one check — for all of them. The industry's own documentation says this plainly, and nobody has shipped the obvious fix: a way to lose the least important coverage first instead of losing all of it at once.

## The Gap

A futureagi.com glossary entry on LLM guardrails puts the pre- and post-processing latency tax at roughly 250–500ms p99 — and states, without much fanfare, that once a team blows past that budget the documented move is to disable guardrails entirely rather than optimize them or push them async. Read that twice: the standard practitioner behavior isn't "degrade gracefully," it's "turn it off." There is no public pattern, product, or even widely-cited blog post describing a middle path.

That's not for lack of ingredients. One vendor, Waxell, claims a deterministic enforcement layer running at roughly 0.045ms p95 — versus the "hundreds of milliseconds" typical of judge-based checks — specifically as an answer to this exact disable-under-pressure problem. The broader detection-and-enforcement literature from Weaviate and Arize implicitly points the same direction: keep cheap deterministic checks in the hot path, push LLM-judge calls to sampled or async review. The pieces for a real degradation controller already exist in scattered form. Nobody has assembled them into something a team can actually adopt, with an audit trail proving what coverage was live at any given moment.

That caveat matters, and it's worth stating up front rather than burying it: this is single-vendor latency marketing plus general best-practice advice, not an independently evaluated, widely-adopted product. The gap is real, but it isn't greenfield — it's a pattern hiding in plain sight across disconnected sources, waiting for someone to name it and build it properly.

## The Project

The idea is a runtime control layer that sits in front of a team's existing guardrail checks — classifiers, LLM judges, rule engines — and watches real-time latency telemetry. When a request is about to breach its latency budget, the controller degrades coverage in a *declared order*: drop the most expensive, lowest-marginal-value checks first, swap in cheaper deterministic fallbacks where one exists, or defer non-blocking checks to async/sampled review. What never happens is the current default — a silent, total shutdown of every check at once.

The centerpiece is a policy language for declaring that degradation order ahead of time, paired with a live dashboard showing exactly what coverage was actually enforced on every request. The goal is to kill the single worst failure mode in guardrail operations today: "guardrails were off" happening with no record anywhere that it happened, or why.

## Tangible Impact

**Population**: engineering teams running latency-sensitive production LLM agents (customer support, voice, real-time chat) who today face the binary choice futureagi describes — full guardrail latency tax or no guardrails — a proxy population is any team on the ~18k combined GitHub-star guardrail-toolkit base (NeMo Guardrails, Guardrails AI, LLM Guard) operating under a hard p99 SLO.
**Mechanism**: without a declared degradation order, a latency spike forces an all-or-nothing decision that either breaches the SLO or drops all safety coverage; a degradation controller keeps the cheapest, highest-value checks running under load instead of zero, and makes the degraded state visible and auditable rather than a silent toggle.
**Measure**: percentage of requests under load that retain at least baseline-tier coverage versus the team's current binary-disable baseline; SLO breach rate with the controller active versus without; number of "silent full-disable" incidents (guardrails off with no record of why) before versus after adoption.

## Try It

A companion Claude Code skill exists at [`skills/guardrail-latency-degradation-controller/`](../skills/guardrail-latency-degradation-controller/):

> Designs a tiered degradation policy for a team's LLM guardrail checks under a latency/SLO budget — which checks drop first, what cheap fallback substitutes for each, and what gets flagged as unprotected. Use when a team has a set of guardrail checks, a measured latency cost per check, and a p99 latency budget they're currently violating or close to violating.

This is the one-time design pass, not the always-on enforcement layer described above — it produces a policy document (including a YAML snippet) that a team then hands to whoever builds the actual runtime controller. To use it: either paste the full contents of `skills/guardrail-latency-degradation-controller/README.md` into any AI chat tool along with your guardrail-check inventory and latency budget, or drop the whole `skills/guardrail-latency-degradation-controller/` folder into `~/.claude/skills/` if you're working in Claude Code. The skill explicitly refuses to invent latency numbers or fallback mechanisms on your behalf — it asks for what's missing instead of guessing, and it will tell you plainly if your SLO is mathematically unreachable even after full degradation.

One honest caveat worth carrying over from the idea file: this concept sits close to two adjacent patterns — severity-tiered guardrail composition and judge-to-deterministic distillation — and the differentiator here is specifically *reacting to real-time load/latency pressure*, not a static severity policy or a one-time judge conversion. It's also worth saying that a gateway vendor could ship adaptive degradation as a built-in feature quickly now that the pattern has a name — this is a gap that's cheap to close once someone decides to close it, which is exactly why it's worth building now rather than waiting.

---

Surfaced from `research/2026-11-12-ai-safety-and-guardrails-in-production-pass2.md`, pattern `P5`.
