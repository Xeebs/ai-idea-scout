# Regression Watch: An Accessibility-Regression Gate Wired Into the AI Coding Agent's Own Merge Loop

Screen-reader users are telling anyone who'll listen that the web is getting less accessible, not more — and they're pointing at the thing that's supposed to be making software better. On an AppleVis forum thread from June 2026, one commenter asked plainly whether accessibility has been "in a concerning general decline," and another didn't hedge about why: "especially with the rise of vibe coding, we're seeing a lot more breakage." A separate AFB 2025 survey respondent reported AI-generated tax forms that weren't screen-reader accessible at all. This isn't a complaint about accessibility never having existed — it's a complaint about things that *used to work* breaking, specifically because an AI coding agent touched the code.

## The Gap

That's a regression story, not a static-scan story, and the distinction matters. Plenty of tools will tell you whether a page passes a WCAG check today. Almost nothing checks whether an AI coding agent's latest PR just broke something that was fine yesterday — at the exact moment that PR is being reviewed for merge. There are early attempts: the `a11y-loop` npm package does audit/diff/regression-detection in CI (per socket.dev, "4 stable fingerprints power regression detection"), the `community-access/accessibility-agents` project takes a similar swing, and a handful of dev.to writeups describe agents running axe-core plus screenshots plus an LLM reviewer per deploy. All of them are small — low weekly downloads, single-author, run manually or bolted onto generic CI — and their own authors are upfront that they "miss things" and can't replace a real screen-reader user. None of them sits at the specific decision point that matters: the moment a Claude Code, Cursor, or Copilot-authored PR is about to merge.

## The Project

The idea is a merge gate purpose-built for AI-coding-agent-authored PRs. Before that PR merges, the gate snapshots the rendered DOM of affected pages and components and diffs it against a stored baseline from the last known-good state — not a one-time pass/fail scan, but a semantic diff that isolates what specifically got *worse*: a removed ARIA label, a focus target that's now unreachable, a live region that stopped announcing. Axe-core does the heavy lifting on detection; the regression framing is the part nobody's built into an agent's own loop. When it finds something, it either blocks the merge or routes the specific regression straight back to the same coding agent as a fix-it prompt — closing the loop without waiting for a human to notice first, which today usually means a screen-reader user noticing first.

It's deliberately narrower than two ideas already in this pipeline's backlog: `accessibility-gap-closer-middleware` patches missing ARIA/caption semantics live in production DOM, and `ai-chatbot-screen-reader-accessibility-harness` targets AI chat-UI-specific failures like streaming live regions. This one lives specifically at the AI-coding-agent PR-merge decision point, comparing against a tracked per-component baseline — a different moment in the pipeline than either.

## Tangible Impact

**Population**: Screen-reader and other assistive-technology users of any web application whose codebase is increasingly maintained by AI coding agents — directly evidenced by the AppleVis thread's and AFB survey's first-hand reports of fresh regressions, against a backdrop of WHO's estimate of over 2.2 billion people globally with some form of vision impairment and the 245,000+ U.S. screen-reader users WebAIM's own survey series has tracked, a share of whom interact with sites now being rapidly iterated on by "vibe coding."

**Mechanism**: Today, an AI coding agent can silently regress a working accessible component while shipping an unrelated feature, and nothing in its own review/merge pipeline catches it before a real screen-reader user does — the AppleVis thread's "a lot more breakage" is exactly this failure mode repeating at scale, uncaught because the existing point tools aren't wired into the moment an agent's PR gets merged. A regression-aware gate at that exact point catches the break before it ships, instead of after a user loses access and maybe reports it, maybe doesn't.

**Measure**: (1) accessibility regressions caught pre-merge on a repo that adopts the gate, compared to that repo's own prior rate of post-merge accessibility bug reports; (2) false-positive rate — flagged changes a human accessibility reviewer confirms weren't actually regressions, which determines whether teams keep the gate on or disable it as noise; (3) time from regression introduction to fix when the gate routes feedback directly back to the authoring agent, versus the team's prior time-to-fix for accessibility bugs caught after merge.

## Why Now

AI coding agents are now routinely authoring and merging production PRs at a volume no human accessibility reviewer can keep pace with manually — the exact condition the AppleVis thread and AFB survey describe as already underway. Meanwhile the underlying detection primitives — axe-core, Playwright-driven DOM snapshotting — are mature and already being assembled ad hoc by the small existing point tools. The missing piece isn't new detection capability; it's wiring a baseline-aware regression diff into the agent's own merge decision.

## MVP Sketch

Scope to one component category first — interactive widgets (buttons, forms, modals), since that's where the AFB tax-form report and most screen-reader blockers concentrate — and one CI integration point: a GitHub Action triggered on every agent-authored PR, identified via a commit-author or PR-label convention. Stack: Playwright for DOM snapshotting, axe-core for the scan, a lightweight per-component-per-branch baseline store, and a diff step classifying each violation as pre-existing or newly introduced. The single validating experiment: instrument one real repo with active AI-coding-agent PR activity for two weeks, and compare regressions the gate catches pre-merge against that repo's own accessibility-bug-report history from the prior two weeks.

## Risks & Open Questions

- Automated scanners, axe-core included, are well known to miss issues only a real screen-reader user would catch. The regression-diff framing reduces false confidence versus a one-time scan, but it doesn't replace real assistive-tech user testing, and the project needs to say so explicitly rather than imply full coverage.
- A noisy false-positive rate would get this disabled within weeks — the same failure mode the existing small point tools' own authors have already flagged. The false-positive rate is the real gate on whether this is worth building further, not a secondary metric.
- Storing a per-component baseline snapshot adds real CI time and storage overhead to every PR; it has to stay fast enough that teams don't disable it for being slow.
- A major AI coding agent vendor could plausibly build this directly into their own agent's self-review step faster than a third-party gate could reach adoption — worth checking each vendor's roadmap before assuming this stays a third-party-tool opportunity.

---

Surfaced from `research/2026-12-12-applied-ai-for-underserved-domains.md`, pattern `P8`.
