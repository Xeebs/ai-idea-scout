# Rubric Bank: A Bus-Factor-Resistant Rubric-as-Data Standard for Homegrown LLM-Judge Frameworks

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: LLM evaluation & observability
- **Source**: research/2026-12-14-llm-evaluation-observability.md · P3
- **Maturity verdict**: PARTIAL — `delip/autorubric` is a days-old, un-starred Python library encapsulating the rubric-as-data split, and NeMo's evaluator docs separate metric-definition from run-execution conceptually, but nothing widely-adopted packages the maintainability/bus-factor fix the community describes only as a retroactive lesson.
- **Format**: BOTH — the rubric schema plus judge-runner library is infrastructure a team integrates into its eval pipeline; a one-time audit of an existing homegrown framework's bus-factor risk is a separable judgment task.
- **Data Sources**: MANUAL — the user pastes or imports their existing rubric criteria/scoring guide and a handful of example graded outputs for the one-time audit; day-to-day, the library reads the outputs-to-be-judged directly from wherever the team's own pipeline already hands them off, so no new external connector is required.

## The Gap
A DEV Community post, "I built an LLM eval framework from scratch — here's what I wish I had bought instead," describes a homegrown judge engine that became hard to maintain and ended up "living in one person's head" once a second engineer joined — the author's own retroactive prescription is "build only the rubric, buy the runner," implying no widely-adopted product cleanly offers that split today. `delip/autorubric`, created 2026-12-10, is the first concrete attempt found, but it is days old and unadopted, so the bus-factor problem the community describes remains real and unsolved as a maintained product.

## The Project
A versioned rubric specification (criteria, scoring guide, worked examples, a required "last validated by / on" field, and a minimum-review-threshold before a change ships) stored as plain data, decoupled from a separately-maintained, generic judge-execution library that consumes any conforming rubric file and calls an LLM to score outputs against it. Because the rubric is the only thing a domain expert or a second engineer ever needs to touch, and it's documented, versioned, and diffable in git like code, a team's actual evaluation logic stops living in one person's undocumented judge-prompt scaffolding. A CI check blocks a rubric change that doesn't include an updated worked example showing the new criterion fires correctly, converting "tribal knowledge" into an enforced, inspectable artifact.

Components: a rubric file-format spec (YAML/JSON schema); a generic judge-runner library built against the spec (not a specific domain); a CI linter requiring worked examples per criterion; an auto-generated onboarding doc per rubric file.

## Tangible Impact
**Population**: Small-to-mid engineering/ML teams (roughly 2-15 people) who built an in-house LLM-as-judge eval framework in the past year or two — the same cohort the DEV Community author is writing to and warning, and a population this repo's own evidence shows is common (multiple ideas in this index document teams hand-rolling their own eval/observability stacks rather than buying one).
**Mechanism**: Today, a homegrown eval framework's actual evaluation logic — what counts as a good answer, and why — is scattered through the original builder's judge-prompt code with no clean separation from execution plumbing, so a second engineer (or the original builder's replacement) can't safely change a criterion without risking breaking the runner, and often can't even find where a given judgment is made. Encoding rubrics as reviewable, versioned, example-backed data that a generic runner consumes means a new team member can propose and validate a rubric change without touching — or understanding — the execution engine at all.
**Measure**: (1) time for a new engineer with zero prior exposure to successfully modify an existing rubric and ship a validated change, targeting hours instead of the multi-day "relearn the whole framework" baseline the DEV post implies; (2) number of distinct undocumented judgment rules captured as structured rubric metadata instead of living only in code comments or one person's memory, audited before/after adoption on a pilot team's framework; (3) eval-suite pass rate and judge agreement with the team's own prior scores, confirming the migration didn't silently change what "good" means.

## Why Now
`autorubric`'s appearance this week (2026-12-10) shows the underlying technique — rubric as data, separate from judge execution — is now understood and buildable with current LLM APIs; it's narrow and brand-new rather than a maintained, adopted product, which is exactly the PARTIAL window where a more complete, documented, CI-integrated version can take the lesson from "something I wish I'd bought" to something teams actually can.

## Skill Angle
Trigger: a team with an existing homegrown LLM-judge framework wants to know how exposed they are to the bus-factor risk the DEV post describes, or is about to lose the engineer who built it. Inputs: the team's current rubric/criteria descriptions (pasted or summarized) and, ideally, a few example judge prompts or scoring scripts showing how rubric and execution are currently tangled. Output: a bus-factor risk score (how much judgment logic is only inferable from code, not documented anywhere), a prioritized list of which criteria to migrate to the rubric spec first, and a drafted first rubric file in the target format. This is the one-time migration-planning pass; the project is the schema-plus-runner library and CI check a team adopts afterward.

## MVP Sketch
A small Python package defining the rubric YAML schema (criteria list, scoring scale, 2-3 worked examples per criterion, a validator), a generic judge-runner function that loads any conforming rubric and calls an LLM with it, and a CI script that fails if a changed rubric file lacks an updated worked example. Experiment: take one real homegrown eval framework (recruit a pilot team or reconstruct one from the DEV post's description), migrate its top 5 criteria to the schema, and confirm a second person who never saw the original code can correctly add a 6th criterion and have the CI check catch an intentionally-broken example. 2-3 weeks, 1 person.

## Risks & Open Questions
- `autorubric` itself, or a well-resourced eval vendor, could extend into exactly this maintainability layer once the gap is named — the differentiation window is narrow given how new the evidence is.
- Rubric-as-data only helps when judgment criteria are expressible as discrete, example-backed rules; highly holistic "does this feel right" judgments may resist the split and keep leaking into the runner.
- A CI check requiring worked examples adds friction to every rubric change, which a time-pressured team might disable rather than satisfy, undermining the whole bus-factor fix.
- The evidence here is a single retrospective blog post plus one brand-new, un-starred repo — thinner corroboration than most digest patterns, so real-world demand density beyond this one account is unconfirmed.
