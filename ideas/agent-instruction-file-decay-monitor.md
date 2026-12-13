# Context Decay: A Degradation Benchmark and Token-Budget Gate for Agent Instruction Files

- **Status**: EXPLORING
- **Date**: 2026-12-13
- **Topic**: Context engineering & memory
- **Source**: research/2026-12-13-context-engineering-memory.md · P2 (also absorbs P7 from the same digest — see "The Gap")
- **Maturity verdict**: PARTIAL (gap-analyst: a dozen+ 0-star CLAUDE.md/AGENTS.md linters exist — aw3-technology/claude-md-linter, Council-of-AI-CSOAI-org/csoai-agents-md-lint-mcp, amarships/agents-md-linter, dmf6009/agents-md-linter, Kav-png/engram — plus narrow tools like `context-hygiene`, `claudemd-audit`, `ctxharness`/`ctxweight`, and an eBPF-based `md-sentry`. All are single-author, unmaintained-looking, and none ships a degradation benchmark or a CI-enforced token budget; the aiweekly.co aggregator item explicitly states "no published benchmarks exist for how quickly markdown memory degrades.")
- **Format**: BOTH
- **Data Sources**: CONNECTED — primarily the user's own local git history (`git log`, `git blame` on the instruction file) to compute age, churn, and author-count signals; this needs no external API, since git exposes it locally and is mature today. Secondarily, the GitHub API (mature, read-only, already used for code search) to pull a cross-repo sample for building and periodically refreshing the public degradation benchmark described below.

## The Gap

Two convergent complaints surfaced in the same WebSearch pass: (P2) markdown instruction files (`CLAUDE.md`, `AGENTS.md`, `memory.md`) "degrade silently in production, causing agents to ignore context without throwing any errors or alerts" (aiweekly.co), with multiple independent dev.to authors ("Why a Single Markdown File Can't Be Your AI Agent's Memory," "The memory.md Problem," "Markdown is Not Agent Memory, It's a Sticky Note") converging on the same diagnosis, and Addy Osmani's "Audit your Agent files" documenting these files routinely growing past Anthropic's own ~200-line guidance; and (P7) that same bloat "crowds out" task-relevant context, with a developer reporting observed quality loss "in real time" once a file exceeds its effective budget. Every proposed fix found is a blog post telling a human to reread and manually trim the file — a dozen+ linter repos exist but sit at 0 stars, and nobody has published a benchmark proving how fast, or by what signal, these files actually degrade.

## The Project

A two-part tool built on one shared signal pipeline. First, a **CI-integrated budget gate**: a GitHub Action that runs on every PR touching `CLAUDE.md`/`AGENTS.md`, computes a token count and a bloat score (duplicate-rule detection, dead-reference detection, line-count vs. the file's own historical baseline), and fails the build — or posts a review comment with a suggested trim — when the file crosses a configurable budget. Second, a **degradation benchmark**: a small, maintained task suite (a fixed set of realistic coding tasks run against a fixed model) scored against progressively larger/staler synthetic instruction files, producing the first published curve of "task success rate vs. instruction-file size/age" — the exact number the aiweekly.co source says doesn't exist yet. The CI gate ships the moment the project exists; the benchmark is what tells a team what budget number to actually configure, instead of guessing at Anthropic's ~200-line rule of thumb.

Components: a git-history scanner (age/churn/author-count per rule block), a token-budget calculator pinned to the target model's context window, a staleness heuristic (rules never referenced in the last N commits' diffs), and a small hosted leaderboard publishing the benchmark curve and letting teams submit their own file for a score.

## Tangible Impact

**Population**: Teams and solo developers maintaining a repo-level agent instruction file for Claude Code, Codex, Cursor, or a similar tool. The New Stack reported (December 2026) roughly 719,000 repositories carrying a root-level `AGENTS.md` and CLAUDE.md file counts growing from ~700,000 to ~1.1 million between September and November 2026; a separate 2,200-repo sample found Claude Code files in 18% of popular active repos and agent instruction files in 52 of the top 100 most-starred repos. That is a population in the hundreds of thousands, nearly all currently flying blind on whether their file is helping or quietly hurting.
**Mechanism**: Today a team only discovers their instruction file is bloated when an engineer notices degraded agent behavior and decides, unprompted, to reread the file by hand (the remedy every source in the digest describes). The CI gate catches budget overrun automatically before it ships; the benchmark replaces a guessed 200-line rule of thumb with an evidence-backed one calibrated to the team's own model. Together they turn an invisible, incident-driven failure mode into a visible, CI-enforced one.
**Measure**: (1) task success rate on the published benchmark's fixed suite, plotted against instruction-file token count and age, with a clear inflection point identified; (2) PR-level adoption — how many bloat-flagged PRs get trimmed before merge vs. ignored; (3) before/after agent task success rate for a pilot repo that adopts the configured budget, compared to its own pre-adoption baseline.

## Why Now

The complaint is dated — multiple independent dev.to posts and an aggregator item all surfaced in the same 30-day window, alongside Addy Osmani's high-visibility "audit your agent files" post — but the fix has never shipped because nobody ran the actual experiment. Running a small fixed task suite against a frontier coding model at varying context-file sizes is now cheap and fast enough (a few dollars, minutes, with current model APIs) that the benchmark that's been missing for over a year of markdown-memory complaints is now a weekend build, not a research project.

## Skill Angle

A Claude Code skill that takes a single `CLAUDE.md`/`AGENTS.md` file (and, optionally, its `git log`) pasted or referenced, and produces an immediate one-shot audit: token count against the target model's context window, flagged duplicate/contradictory rules, flagged rules with no recent git activity (likely stale), and a trim recommendation ranked by estimated token savings. This differs from the project: the project is the always-on CI gate and the maintained benchmark infrastructure; the skill is a point-in-time review a developer runs manually before the CI integration exists, or on a one-off file a team hasn't wired into CI at all.

## MVP Sketch

Two weeks, one person: (1) a Python CLI that tokenizes a CLAUDE.md/AGENTS.md file, flags lines untouched by the git blame in the last 90 days, and computes a duplicate-rule score via embedding similarity between rule blocks; (2) wrap it as a GitHub Action that comments on PRs; (3) a fixed 10-task coding benchmark (bug fix, feature add, refactor) run three times each against a baseline 50-line file, a realistic 300-line file, and a bloated 800-line file, scored pass/fail by unit tests, to produce the first real degradation curve. Publish the curve and the CLI together — the curve is the marketing, the CLI is the product.

## Risks & Open Questions

- The degradation curve might not be monotonic or might be highly model-specific (what degrades Haiku-class models may not degrade a frontier model the same way) — the benchmark needs to state its model and be re-run per major model release, not treated as a permanent number.
- Duplicate-rule and staleness heuristics are necessarily approximate; a false-positive trim suggestion that deletes a rarely-triggered but critical rule could be worse than no tool at all — the CI gate should warn and suggest, not auto-delete, by default.
- The existing 0-star linter glut (claude-md-linter, agents-md-linter, engram, etc.) suggests either thin demand for the *linting* half alone, or that none of them differentiated — this project's bet is that the *benchmark* half (actual evidence of degradation, not just a style check) is what's been missing and worth paying attention to.
- Git-history signals (churn, author count) are a proxy for staleness, not a direct measure of whether a rule still matters to the agent's actual behavior — worth validating against the benchmark's own task suite before trusting the heuristic.
