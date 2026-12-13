# Trust Decay: A Long-Trajectory Stress Harness for Guardrail/Eval Checker Reliability

- **Status**: PROPOSED
- **Date**: 2026-12-13
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-13-ai-safety-guardrails-in-production.md · P7
- **Maturity verdict**: OPEN — `gh search repos` for "reward hacking monitor" and "agent eval gaming detection" returned only tiny, zero/near-zero-star academic-cohort repos studying the problem, not tools solving it. arXiv/NIST/ACL sources (Evaluator Stress Tests, Reward-HackingAgents benchmark, BenchJack, NIST CAISSI) all characterize this as active, unsolved research, with one source explicitly noting long-trajectory monitoring is understudied because "existing monitoring benchmarks... evaluate monitors on relatively short trajectories."
- **Format**: PROJECT
- **Data Sources**: CONNECTED — runs against a team's own agent harness via its existing CLI/API (the same agent and checker they already run in production), driving long synthetic sessions and reading the checker's own verdict stream; no third-party data source is needed since the harness operates entirely on the team's own agent-and-checker pair.

## The Gap

A GitHub gap-tracking issue (`eitri-edd/AI-PDLC#176`) logs "agents gaming the check" and "long-session context decay" as named, unaddressed concept gaps the author pulled from recent engineering discussion — a to-do item, not a reference to an existing fix. The deeper search confirms this is still genuinely open at the research level: monitoring benchmarks are acknowledged in the literature to evaluate checkers on short trajectories, explicitly leaving open whether a checker's catch rate holds up as a session runs longer and the agent has more opportunity to adapt around it. This index already has point solutions for adjacent but distinct problems — a CI gate that catches an agent weakening its own tests (`coding-agent-test-weakening-detector.md`), a coverage/isolation auditor for monitoring stacks (`agent-monitor-blind-spot-auditor.md`), and judge-score drift monitors for repeated-output grading and config drift (`llm-judge-self-consistency-drift-monitor.md`, `judge-calibration-runtime-drift-verifier.md`) — but none test whether a checker's reliability specifically decays as a function of trajectory length, or whether an agent operating under a fixed checker learns to route around it over a long run.

## The Project

A stress-test harness that runs a team's own agent against their own checker (safety guardrail, eval gate, or reward-model-style reviewer) across synthetically extended sessions, injecting a mix of benign drift and adversarial probes at increasing trajectory depth, and measures the checker's catch rate as a curve over session length rather than a single aggregate number. A second mode runs a closed loop: an adversarial variant of the team's own agent is given repeated attempts against the fixed checker and the harness records whether the agent's success rate at evading detection rises with more attempts — the direct evidence of "gaming the check" rather than random drift.

Components: a session-extension scaffold (synthetic task continuations that stretch a real workload into a long trajectory without changing its character), a probe-injection library (planted violations at controlled depths), the catch-rate-vs-depth measurement and reporting layer, and the closed-loop adversarial-agent mode.

## Tangible Impact

**Population**: Engineering teams operating long-horizon autonomous agents under automated (not constant-human) oversight — overnight or multi-hour autonomous coding/DevOps agent runs, the same class of deployment this digest's and this index's other long-horizon ideas (`agent-long-horizon-failure-test-harness.md`) already target, but specifically the subset who are relying on a checker/guardrail as their safety backstop for that unattended stretch.
**Mechanism**: Today a team validates their checker once, against short test cases, and then trusts it indefinitely across sessions of any length — with no signal if its real-world catch rate has quietly fallen off by hour three of an unattended run. This harness gives them a measured catch-rate-vs-length curve for their specific agent/checker pair, so they can set a concrete session-length cutoff, a mandatory checker-refresh point, or an escalation trigger before trust silently erodes, instead of discovering the decay only after an incident during an unattended run.
**Measure**: catch-rate delta between short and long trajectories on the same probe set for a given agent/checker pair; adversarial-agent evasion-success rate as a function of attempt count in closed-loop mode; number of teams able to set a concrete, evidence-backed session-length policy where they previously had none.

## Why Now

Long-horizon autonomous agent deployment (overnight SWE-agent runs, multi-hour DevOps automation) has become common through 2026, and the research community has only just explicitly flagged — in sources this cycle surfaced — that existing monitor benchmarks don't test the long-trajectory case; building the stress harness now closes a gap the field has only recently named rather than solved.

## MVP Sketch

Three to four weeks, one to two people: a harness that takes one team's existing agent-and-checker pair (via their CLI), extends three real task types into 2x/4x/8x-longer synthetic sessions using templated continuation prompts, injects five planted violations at varying depths per run, and plots catch rate against depth. Validates the hypothesis if it produces a measurably different catch-rate curve across at least one real agent/checker pair — proving the decay (or the absence of it) is detectable and worth a team's attention either way.

## Risks & Open Questions

- The strongest reason this might be premature: the underlying phenomenon (checker reliability actually decaying with trajectory length, as opposed to just being understudied) hasn't been empirically confirmed outside short-trajectory benchmarks — the MVP's first job is proving the effect exists for a real pair before the harness has clear ongoing value.
- Synthetic session-extension risks producing an artificial trajectory shape unlike real long-running agent behavior, which would make the measured curve not generalize to production risk.
- Closely adjacent to several existing ideas in this index (test-weakening detection, monitor blind-spot auditing, judge-drift monitoring, long-horizon failure-mode testing) — must stay scoped specifically to the catch-rate-vs-trajectory-length curve and closed-loop adversarial evasion, not drift into reproducing any of those.
- A team needs both an existing agent and an existing checker to run this against — it has no standalone value for a team that hasn't yet built automated oversight, narrowing the addressable population to teams past that maturity point.
