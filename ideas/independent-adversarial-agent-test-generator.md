# Red Suite: An Architecturally-Independent Adversarial Test Generator for Autonomous Agent Regression Suites

- **Status**: PUBLISHED
- **Date**: 2026-12-16
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-16-agentic-ai-autonomous-agents.md · P3
- **Maturity verdict**: PARTIAL — the Agent-Testing Agent (ATA, arXiv 2508.17393, github.com/KhalilMrini/Agent-Testing-Agent) is the closest implementation but has only 16 GitHub stars, hasn't been pushed since 2025-08-21, and is scoped to conversational agents only; AdverTest (arXiv 2602.08146) implements the same generator/mutator pattern but scoped to unit-test code generation, not autonomous-agent behavior. No shipped product targets non-conversational agent regression suites.
- **Format**: BOTH
- **Data Sources**: MANUAL — the user pastes/uploads the agent-under-test's tool manifest, system prompt, and a handful of real production transcripts (success and failure examples) to seed adversarial scenario generation. CONNECTED is a viable v2: pulling recent failure transcripts automatically from an existing tracing platform the team already uses (e.g., Langfuse, LangSmith) instead of manual transcript paste — noted as a near-term extension, not the MVP.

## The Gap
A practitioner/vendor blog argues that tests written by the agent under test are "one more thing the agent said" and should never be the test oracle — tests need an architecturally separate generator. A cited survey found manual spot-checks still rank first at 55% of practitioners, with only 6% using any automated trajectory-based evaluation at all. The closest academic match (ATA) is scoped to conversational agents and is over a year stale; the closest code-level match (AdverTest) mutates unit tests, not autonomous-agent behavior. Nobody has shipped this for general autonomous (non-conversational) agents.

## The Project
A second, separately-invoked agent (ideally a different model vendor than the agent-under-test, to avoid shared blind spots) whose only job is generating and running adversarial regression scenarios against a target agent's declared tool contracts and observed behavior — never trusting the target agent's own outputs as ground truth for what "correct" looks like. It reads the target's tool manifest and system prompt, drafts scenarios across named failure categories (ambiguous instructions, conflicting goals, injected tool failures, boundary/edge-case inputs, partial-information requests), runs them against the target in a sandboxed harness, and flags behavioral divergence from a previous baseline run for human triage. Core components: a scenario generator (the adversarial agent), a sandboxed execution harness for the target agent, a divergence/regression comparator, and a human-triage queue for flagged failures.

## Tangible Impact
**Population**: Engineering teams at startups and mid-size SaaS companies shipping production autonomous agents (coding agents, ops/runbook agents, customer-workflow agents) — the same population the cited survey describes, where 55% still rely on manual spot-checks as their primary regression defense and only 6% have any automated trajectory-based evaluation in place.
**Mechanism**: Replacing "the agent wrote its own tests" or "an engineer manually re-checks a few transcripts" with an independent adversarial generator means a prompt change, model swap, or tool update gets caught by scenarios the target agent itself would never think to write against its own blind spots — closing the exact self-grading gap the practitioner blog names.
**Measure**: (1) seeded-bug recovery rate — percentage of deliberately injected behavioral regressions the generated adversarial suite catches, benchmarked against a manual-spot-check control group; (2) time-to-detect a real regression after a prompt or model change in a live pilot team; (3) false-positive rate of flagged divergences, to ensure the suite doesn't just become noise nobody triages.

## Why Now
Agent frameworks (LangGraph, OpenAI Agents SDK, Oracle Locus) now expose stable tool-manifest and trace APIs that make it practical to generate scenarios grounded in a target agent's actual declared capabilities rather than guessing at its behavior from the outside — this project only needs to wire adversarial generation to interfaces that already exist in 2026 agent stacks, not invent new introspection.

## Skill Angle
A Claude Code skill version triggers when a developer hands over an agent's tool manifest/system prompt plus a few real transcripts and asks "generate adversarial regression tests for this agent." The skill drafts N scenarios per named failure category (ambiguous instruction, conflicting goal, injected tool failure, boundary input) with an expected-behavior description for each, output as a reviewable test-case file the developer can wire into their own CI. This differs from the full project: the skill is a one-shot scenario-drafting aid a developer runs on demand inside their existing editor/CLI workflow; the project is the always-on, architecturally-separate harness that actually executes those scenarios against a live sandboxed agent and tracks divergence over time.

## MVP Sketch
Scope: one target-agent framework (e.g., any OpenAI Agents SDK or LangGraph agent with a declared tool schema), a fixed category list of 5 adversarial failure types, and a CLI harness that runs generated scenarios against a sandboxed copy of the target and diffs the outcome against a saved baseline. Stack: the adversarial generator is a Claude/GPT call constrained to the target's tool schema plus a handful of seed transcripts; the harness replays scenarios through the target agent's real tool-calling loop with mocked external effects. The validating experiment: seed 10-15 known behavioral bugs into a test agent and measure how many the generated suite catches versus a human doing a 30-minute manual spot-check of the same agent. Buildable by 1-2 people in 3-4 weeks.

## Risks & Open Questions
- If the adversarial generator shares a model family or training data with the agent under test, it may share blind spots — the strongest version requires a genuinely different model, which adds cost and complexity most teams will be tempted to skip.
- Generated scenarios could drift toward testing what's easy to generate rather than what actually matters for a given agent's real failure modes, producing a suite that looks thorough but misses the regressions that matter.
- ATA's near-zero adoption (16 stars, stale since mid-2025) despite being a reasonable idea is itself a signal worth taking seriously — the differentiator here (non-conversational scope, architecturally separate model, CI-wired) needs to be real, not cosmetic, or this risks the same fate.
- Sandboxing a target agent's real tool-calling loop well enough to safely run adversarial scenarios without side effects is nontrivial engineering, not just a prompting problem.
