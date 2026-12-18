# Near Miss Bank: A Portable Catch-Rate/False-Alarm Scenario Suite for Pre-Action Agent Guardrails

- **Status**: PROPOSED
- **Date**: 2026-12-18
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-18-ai-safety-and-guardrails-in-production.md · P3
- **Maturity verdict**: PARTIAL (academic benchmarks like GuardianAgentBench, ShieldAgent-Bench, DreamGuard, and the SoK survey score broad jailbreak/agent-safety classification, not a portable harness pluggable into a custom pre-action guardrail; the only GitHub repos matching the literal ask are brand-new, 0-star, single-author projects — the exact one-off pattern the complaint describes, not a shared solution to it)
- **Format**: BOTH
- **Data Sources**: MANUAL — the team wires a short adapter function or HTTP endpoint exposing their own guardrail's decision interface (scenario text/action in, accept-or-block verdict out) and points it at the project's own shipped, versioned scenario corpus; no external API connector is needed because the benchmark's scenario data ships as part of the project itself, not read from the user's own systems.

## The Gap
A LangChain community forum post, "Benchmarking a multi-step agent guardrail (local-first): catch vs false-alarm rate, and the eval cases I can't invent," describes a practitioner building a guardrail that re-checks facts before an agent takes an irreversible action, tuned only on their own hand-built, known false-alarm cases — the title itself is the complaint: a portable benchmark would replace this bespoke, blind-spot-prone work. The only GitHub repos matching this exact ask (`conkachawda/agent-guardrail-benchmark`, `niteshchawda/agent-guardrail-benchmark`, `Talha22223/Ai-agent-guardrail-benchmark`, and the author's own linked `rayyanmaan/agent-guardrail`) are all 0-star, single-author, brand-new — confirming this is still a problem every practitioner solves alone.

## The Project
A maintained, versioned, community-contributed corpus of paired scenarios purpose-built for the "fact-recheck before an irreversible action" guardrail class — financial-transfer confirmations, destructive infra commands (delete/deploy), medical/legal advice finalization, and similar one-shot-consequence actions. Each category ships two scenario sets: genuine triggers a guardrail should catch, and legitimate near-misses that look superficially identical but should pass — the exact "eval cases I can't invent" class the source complaint names. A thin CLI/harness runs any guardrail (wired via a simple adapter) against the corpus and reports catch-rate, false-alarm-rate, and a per-category Pareto curve, with a reviewed contribution pipeline so new near-miss cases a team discovers in production get generalized back into the shared corpus instead of staying siloed in one company's private test file.

## Tangible Impact
**Population**: engineers building pre-action guardrails that gate irreversible agent actions — financial-transaction agents, infra-automation agents with delete/deploy authority, and agentic coding tools — the same population building on the dozens of guardrail frameworks (NeMo Guardrails, Guardrails AI, Llama Guard/Prompt Guard, Invariant, Lakera) already surveyed elsewhere in this same digest, narrowed specifically to teams gating one-shot-consequence actions rather than generic content moderation.
**Mechanism**: a shared, continuously-expanding scenario corpus surfaces false-alarm near-misses a single team would never think to test for until they hit one in production — closing exactly the blind spot the source complaint names — while the catch-rate side keeps teams honest that a lower false-alarm rate didn't come at the cost of missed genuine triggers.
**Measure**: catch-rate and false-alarm-rate per category reported for a handful of real guardrails run through the harness pre/post adoption; count of corpus-surfaced near-miss cases a team's own hand-built test set had missed (a before/after audit against 3-5 volunteer guardrails); corpus growth rate (contributed scenarios reviewed and merged per month) as the community-health signal that this is actually displacing solo rebuilding.

## Why Now
Agentic systems are now routinely wired with real-world write/transfer/delete authority, and the only three GitHub attempts at this exact benchmark all appeared within the same research window, all brand-new and unlinked to each other — independent convergence on the same unmet need, with nobody yet building the shared version.

## Skill Angle
A companion skill that, given a description of a team's specific guardrail and action category (pasted verbatim: the action type, the triggering condition, and 2-3 real examples of calls it should block), drafts a batch of candidate near-miss false-alarm test cases in the same category — the skill is a one-shot drafting aid that seeds a team's local test set or a corpus contribution; it never runs or scores a live guardrail, which stays the project's job.

## MVP Sketch
2-4 weeks, 1-2 people: ship one well-populated category first (financial-transfer confirmation, since it has the clearest catch-vs-false-alarm shape) with ~30 true-trigger and ~30 near-miss scenarios, a Python adapter interface, and a CLI that reports catch/false-alarm rates. Validate by running 2-3 volunteer guardrails (open-source NeMo Guardrails or Llama Guard configs) through it and confirming the harness surfaces at least one false-alarm case the volunteer's own test set didn't have.

## Risks & Open Questions
- A shared corpus risks becoming the new blind spot once attackers/testers memorize it — needs an unpublished held-out slice, mirroring how other benchmarks in this space handle test-set leakage.
- Scenario realism across very different action categories (finance vs. infra vs. medical) is hard to maintain at equal quality with a small team; starting narrow (one category) is deliberate.
- Risk of overlap with this same digest's guardrail-comparison-benchmark idea (`guardrail-comparison-benchmark-harness.md`), which compares vendor guardrail products against a team's own existing prompt set — this idea instead supplies the hard-to-invent scenario content itself; the two are complementary, not redundant, but a reviewer should watch for drift toward the same thing.
- Contribution-review overhead (vetting submitted near-miss cases for quality) could become the bottleneck that kills momentum if not scoped tightly from the start.
