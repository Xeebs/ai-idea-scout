# Regression Watch: An Accessibility-Regression Gate Wired Into the AI Coding Agent's Own Merge Loop

- **Status**: PUBLISHED
- **Date**: 2026-12-12
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-12-applied-ai-for-underserved-domains.md · P8
- **Maturity verdict**: PARTIAL — `a11y-loop` (npm, per socket.dev "4 stable fingerprints power regression detection") and `community-access/accessibility-agents` already attempt automated audit/diff/regression-detection in CI, plus dev.to writeups of agents running axe-core + screenshots + an LLM reviewer per deploy. All are small, single-author or very-low-download, and their own authors note they "miss things" and can't replace real screen-reader testing — real attempts exist but none is validated, widely adopted, or specifically wired into an AI coding agent's own review/merge decision.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — reads the actual pull request diff and commit history via the GitHub/GitLab API (mature, standard) and runs a headless browser (Playwright, mature) with axe-core plus a before/after DOM snapshot comparison against the pre-change baseline stored for that branch; no manual paste of HTML is required once installed as a CI check or agent hook.

## The Gap

An AppleVis forum thread (June 2026, cited in the digest's research) asks "whether screen reader accessibility has been in a concerning general decline," with one commenter naming the mechanism directly: "especially with the rise of vibe coding, we're seeing a lot more breakage." An AFB 2025 survey respondent separately reported AI-generated tax forms that were not screen-reader accessible. This is first-hand complaint signal naming AI-assisted coding itself as the cause of a *regression* — not a static "is this accessible" scan, but a decline relative to a previously-working state — and the digest's research found no accessibility-regression gate integrated into an AI coding agent's own review/merge loop: existing attempts (`a11y-loop`, `community-access/accessibility-agents`) are unmaintained-at-scale point tools run manually or in generic CI, not wired into the moment an agent's own PR gets evaluated for merge.

## The Project

A merge-gate check purpose-built for AI-coding-agent-authored PRs: before a PR from Claude Code, Cursor, Copilot, or similar is allowed to merge, the gate snapshots the rendered DOM of affected pages/components against the pre-change baseline stored from the last known-good state, runs axe-core plus a semantic diff (not just a static scan) to isolate what specifically got *worse* — a removed ARIA label, a now-unreachable focus target, a live region that stopped announcing — and either blocks the merge or feeds the specific regression back to the same coding agent as a fix-it prompt, closing the loop without requiring a human to notice the regression first. This differs from a generic one-time accessibility scan (already covered elsewhere, including this index's own `accessibility-gap-closer-middleware.md` and a crowded field of existing pre-release review skills) by being regression-aware — comparing against a tracked baseline specific to each component — and by sitting at the exact decision point (agent-authored-PR merge) where current point tools don't reach.

## Tangible Impact

**Population**: Screen-reader and other assistive-technology users of any web application whose codebase is increasingly maintained by AI coding agents — directly evidenced by the AppleVis thread's and AFB survey's first-hand reports of fresh regressions, against a backdrop of WHO's estimate of over 2.2 billion people globally with some form of vision impairment and the ~245,000+ U.S. screen-reader users WebAIM's own survey series has tracked, a share of whom interact with sites now being rapidly iterated on by "vibe coding."

**Mechanism**: Today, an AI coding agent can silently regress a working accessible component while shipping an unrelated feature, and nothing in the agent's own review/merge pipeline catches it before a real screen-reader user does — the AppleVis thread's framing of "a lot more breakage" is exactly this failure mode repeating at scale, uncaught because the existing point tools (`a11y-loop` et al.) aren't wired into the specific moment an agent's PR gets merged. A regression-aware gate at that exact point catches the break before it ships, instead of after a user reports it (or doesn't, and simply loses access).

**Measure**: (1) number of accessibility regressions caught pre-merge on a repo that adopts the gate, compared to the repo's own prior rate of post-merge accessibility bug reports; (2) false-positive rate — flagged changes that a human accessibility reviewer confirms were not actually regressions, which determines whether teams keep the gate enabled or disable it as noise; (3) time from regression introduction to fix when the gate's feedback loop routes directly back to the authoring agent, vs. the team's prior time-to-fix for accessibility bugs reported after merge.

## Why Now

AI coding agents are now routinely authoring and merging production PRs at a volume no human accessibility reviewer can keep pace with manually — the exact condition the AppleVis thread and AFB survey are describing as already happening — while the underlying detection primitives (axe-core, Playwright-driven DOM snapshotting) are mature, well-maintained, and already being assembled ad hoc by the small existing point tools; the missing piece is wiring a baseline-aware regression diff into the agent's own merge decision, not inventing new detection capability.

## MVP Sketch

Scope to one component category (interactive widgets — buttons, forms, modals, since these are where the AFB tax-form report and most screen-reader blockers concentrate) and one CI integration point (a GitHub Action that runs on every agent-authored PR, identified via a commit-author or PR-label convention). Stack: Playwright for DOM snapshotting, axe-core for the scan, a lightweight baseline store (one snapshot per component per branch), and a diff step that classifies each axe-core violation as pre-existing or newly introduced. Single validating experiment: instrument one real repo with active AI-coding-agent PR activity for two weeks, and compare the number of accessibility regressions the gate catches pre-merge against that repo's own accessibility-bug-report history from the prior two-week period.

## Risks & Open Questions

- Automated scanners (axe-core included) are well known to miss issues that only a real screen-reader user would catch — this gate's regression-diff framing reduces false confidence versus a one-time pass/fail scan, but it does not replace real assistive-tech user testing, and the project needs to say so explicitly rather than imply full coverage.
- A noisy false-positive rate would get the gate disabled within weeks, the same failure mode the existing small point tools' own authors already flagged ("miss things," per the digest's research) — the MVP's false-positive measurement is the real gate on whether this is worth building further, not a secondary metric.
- Storing a per-component baseline snapshot adds real CI time and storage overhead to every PR; this needs to stay fast enough that teams don't disable it for being slow, which is an engineering constraint as real as the detection accuracy itself.
- An AI coding agent vendor (Anthropic, Cursor, GitHub Copilot) could plausibly build this directly into their own agent's self-review step faster than an independent third-party gate could reach adoption — worth checking each vendor's own roadmap before assuming this stays a third-party-tool opportunity.
