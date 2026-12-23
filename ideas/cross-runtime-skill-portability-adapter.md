# Run Once, Anywhere: A Cross-Runtime Compatibility Layer for Agent Skills

- **Status**: PUBLISHED (promoted cycle 605: evidence density, 4 independent sources; published cycle 605, corrected for infra_index_vs_idea_file_status_drift cycle 626)
- **Date**: 2026-12-18
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-18-agentic-ai-autonomous-agents.md · P2
- **Maturity verdict**: PARTIAL — two academic prototypes (SKCC, arXiv 2605.03353; SkVM/SkillRT, arXiv 2604.03088) de-risk the approach, and the AAIF's own v1.0 spec explicitly sets only "a small interoperability floor," leaving per-runtime plumbing unsolved. No shipped, adopted cross-runtime adapter product was found; a skills.sh community listing sketching per-tool adapters has only 3 GitHub stars.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads a skill's own SKILL.md (frontmatter + body) as the source artifact, and reads/writes through each target runtime's own loader/storage mechanism directly: Claude Code's `.claude/skills/` directory convention, Cursor's rules/commands loading path, Gemini CLI's extension mechanism, and Goose's extension API. Each of these per-runtime loading mechanisms already exists and is documented on its own today; this project's novelty is the mapping/adapter layer connecting one authored skill to all of them, not any single runtime's own plumbing.

## The Gap
A DEV Community post on the "SkillNet interchange format" and a SyncChain post on "the SKILL.md standard" both note the file format (frontmatter + body) is shared across clients, but "each agent stores and loads skills differently" — forcing a re-package per client today. The Agentic AI Foundation's own August 2026 spec post states its v1.0 only sets "a small interoperability floor," and a framework-marketplace writeup states flatly "you can't share the skill across frameworks without refactoring," naming constant wheel-reinvention as the direct consequence.

## The Project
An adapter layer that takes one authored skill (a SKILL.md-format file plus any bundled scripts/assets) and compiles or maps it into the loading/invocation shape each target runtime actually expects — a directory structure, a manifest field, an invocation trigger convention — without the skill author rewriting the skill's own logic per client. Rather than a universal intermediate representation that tries to abstract every runtime's quirks away (the heavier approach the academic SKCC/SkVM prototypes take), this ships as pragmatic, maintained per-runtime adapters plus a conformance checker that verifies a given skill actually loads and triggers correctly in each target client before a team relies on it.

Components: a SKILL.md parser/normalizer; per-runtime adapter packages (Claude Code, Cursor, Gemini CLI, Goose to start); a conformance test harness that installs an adapted skill into each real client and verifies it loads, triggers on its intended cue, and runs its bundled scripts; a compatibility matrix published and kept current as each runtime's loading mechanism evolves.

## Tangible Impact
**Population**: individual skill authors and small teams who write a reusable AI-assistant skill once and want it usable across the AI coding tools they or their teammates actually use day to day (Claude Code, Cursor, Gemini CLI, Goose) — the exact audience the AAIF spec post, SkillNet, and SyncChain all independently describe as currently stuck re-packaging the same logic per client.
**Mechanism**: today, a skill author either picks one client and abandons the others, or hand-maintains N near-duplicate copies that drift out of sync as the skill's logic evolves; an adapter layer turns "write once" into "actually runs everywhere," with the conformance checker catching plumbing breakage (a storage path change, an invocation-trigger convention change) before a user hits it.
**Measure**: number of target runtimes a single authored skill runs correctly in without manual re-packaging, before vs. after adoption; conformance-check pass rate across runtime version bumps over a 90-day window; time for an author to add support for a new runtime to an existing skill (target: hours, not a rewrite).

## Why Now
The SKILL.md format itself only stabilized into a shared, cross-vendor convention in 2026 (per the AAIF's own v1.0 spec and the "25+ products shipped compatible implementations within 12 weeks" claim) — giving this project a real, converged source format to adapt from for the first time, where a year earlier there wasn't yet a shared format worth building a portability layer on top of.

## Skill Angle
A companion "portability audit" skill: given an existing skill's SKILL.md and bundled files, it checks which target runtimes it would load correctly in today, names the specific plumbing gap for each runtime that fails (a missing manifest field, an incompatible trigger convention), and drafts the minimal adapter changes needed — a one-shot review distinct from the adapter packages themselves, useful the moment an author is deciding whether a new skill is worth porting.

## MVP Sketch
2–4 weeks, 1–2 people: build the SKILL.md parser and one adapter pair (Claude Code to Cursor), with a conformance test that installs a sample skill in both real clients and verifies identical trigger behavior and bundled-script execution. Validating experiment: take 3 existing skills from this repo's own `skills/` directory, port them via the adapter, and measure whether all 3 pass the conformance check in both clients without hand-editing the skill's own logic.

## Risks & Open Questions
- Per-runtime loading mechanisms are a moving target (per the AAIF's own admission its spec only covers a "small floor") — the adapter packages need an update cadence, or they go stale exactly like the skills.sh listing's unmaintained per-tool adapters.
- A universal-IR approach (SKCC/SkVM's academic path) might prove more durable long-term than per-runtime adapters, trading more upfront engineering for less ongoing adapter maintenance — worth revisiting once one of those prototypes ships real code.
- Some runtime-specific features (a client's own proprietary tool-calling extension) may be genuinely non-portable, meaning the honest answer for some skills is "partial portability, with a documented gap," not full parity.
- Different population from this repo's existing `portable-context-handoff-protocol.md` ("Carryover"), which ports conversation context/state, not a skill's own definition and invocation plumbing — the two are complementary, not overlapping.
