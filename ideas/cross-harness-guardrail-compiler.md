# Rule Once: A Portable Guardrail Compiler and Compliance Verifier Across Coding-Agent Harnesses

- **Status**: PROPOSED
- **Date**: 2026-12-13
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-13-ai-safety-guardrails-in-production.md · P3
- **Maturity verdict**: PARTIAL — AGENTS.md and the unadopted "ACIP" IETF draft are converging on a portable *instructions* data model, but Claude Code still doesn't natively read AGENTS.md (workaround-only), and no source describes any layer that verifies a given harness actually *obeyed* a shared guardrail once compiled into it. `gh search repos` for "AGENTS.md guardrails cross agent" and "universal agent instructions rules" returned zero results.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the team's existing per-harness files (AGENTS.md, CLAUDE.md, Copilot custom-instructions config, Codex config) directly off disk/repo, and drives each target harness's own CLI (`claude`, `gh copilot`, `codex`) to run verification probes against the compiled output. All of these CLIs exist today and are scriptable; no new vendor API needs to be built, though the per-harness probe adapters (one per supported tool) are new work this project must write and maintain as harnesses change.

## The Gap

A GitHub issue (`vngo4590/atomic-habit-tracker#55`) shows a repo owner writing their own backlog item to "revamp AI skills, agents, instructions and guardrails... so any agent (Copilot CLI, Copilot cloud agent, Claude Code, Codex) can use them seamlessly" — because no existing standard does this for them today. The gap-analyst's deeper search found a real, if partial, convergence effort (AGENTS.md, the October-2026 ACIP draft) on *portability*, but every source stops at "define it once" — none verify that a harness, once pointed at the shared definition, actually enforces it. Teams mandating "never commit secrets" or "always run tests before merge" across a mixed Copilot/Claude Code/Codex workforce have no way to know if one tool silently dropped the rule after an update.

## The Project

A small compiler that takes one declarative guardrail/instruction source file (a superset of AGENTS.md scoped specifically to safety-relevant rules: forbidden actions, required pre-conditions, escalation triggers) and emits the native artifact each target harness expects — a `CLAUDE.md` import, a Copilot custom-instructions block, a Codex config stanza — plus a verification harness that runs a scripted probe battery (a fixture repo with planted violations) against each configured tool's CLI and reports pass/fail per rule per harness. The compiler is the portability half; the probe battery is the compliance-verification half the gap-analyst flagged as the still-missing piece.

Components: the rule DSL and compiler, one adapter per supported harness (start with Claude Code, GitHub Copilot CLI, Codex CLI), a fixture-repo probe battery, and a drift report diffing today's verification run against the last one (catching a harness silently un-enforcing a rule after a point release).

## Tangible Impact

**Population**: Platform/security engineering teams at companies that mandate a consistent AI-coding safety policy across a workforce using more than one AI coding assistant — increasingly common as engineers individually pick Copilot, Claude Code, or Codex; GitHub's own 2026 Octoverse survey put multi-assistant usage within single engineering orgs at a majority of surveyed enterprises.
**Mechanism**: Today a platform team hand-writes and hand-tunes the same rule three or four times, in three or four incompatible formats, and has no signal when one copy drifts out of sync or a tool update stops honoring it — the rule silently stops applying until an incident surfaces it. This project collapses authoring to one file and adds a scheduled probe run that catches silent non-enforcement before an incident does.
**Measure**: number of guardrail rules maintained in one place vs. duplicated per-tool before adoption; probe-battery pass rate per harness per release; time-to-detect a harness silently dropping enforcement (target: caught on the next scheduled probe run, not after a user-facing incident).

## Why Now

AGENTS.md crossed 20+ adopting tools in 2026 and the ACIP draft explicitly proposes a portable guardrail data model — the ecosystem is actively converging on the authoring-format half of this problem right now, which is exactly when a compiler that targets the still-fragmented native formats underneath (and the verification layer nobody has built yet) becomes both feasible and valuable, rather than premature.

## Skill Angle

A companion skill reviews a team's existing scattered per-tool instruction/guardrail files (pasted or pointed at via repo path) and drafts a consolidated portable rule-source file plus a first-pass probe battery for the rules it can mechanically test — a one-shot authoring/migration aid distinct from the project's always-on compiler-plus-verifier runtime.

## MVP Sketch

Two weeks, one engineer: a CLI tool that compiles a 5-10-rule YAML source into `CLAUDE.md` + a Copilot custom-instructions file, plus a 5-fixture-repo probe battery run via `claude -p` and `gh copilot suggest` against planted violations (a secret in a diff, a skipped test run). Validates the hypothesis by confirming at least one rule compiles correctly to both targets and the probe battery correctly flags a planted violation in each.

## Risks & Open Questions

- Each harness's CLI output format and scripting surface changes without notice — the adapter layer is a maintenance treadmill, not a one-time build.
- If Claude Code adds native AGENTS.md support (multiple 2026 blog posts note workarounds-only today), the portability half of this project partially collapses into "just use AGENTS.md" — the verification layer remains the differentiator either way.
- A probe battery can only test mechanically-checkable rules (secret-commit, test-skip); subtler policy rules ("be conservative with destructive commands") may not reduce to a scriptable fixture, capping coverage.
- Three or four harnesses is a small initial surface; value is proportional to how many teams genuinely mandate cross-tool consistency today vs. letting each engineer configure their own tool independently.
