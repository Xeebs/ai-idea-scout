Most LLM eval advice assumes you have the appetite for a dataset, a judge pipeline, and a dashboard. Most solo developers and small teams shipping an LLM feature don't — they tweak a prompt, skim a few outputs, think "looks good to me," and ship. That's not laziness; it's a rational response to setup costs that don't match how fast they actually iterate. The interesting part is that a real argument has broken out over whether that's a problem at all — and nobody has built the thing that would settle it.

## The Gap

Two pieces turned up independently in the same research pass arguing, explicitly, that formal eval frameworks are overkill for most day-to-day LLM app iteration: "In defense of vibes-based evaluations" and "Vibe Checks Are All You Need." Both push back directly against the standard "you need formal evals" advice that circulates everywhere else in the same conversation. That pushback is itself the evidence of a gap — if a lightweight, structured alternative already existed and worked, there'd be nothing to defend.

A few tools have tried to occupy that middle ground — a YAML-first CLI, a "minimal evaluation framework for AI agents," a small eval helper among them — but none shows signs of real adoption or active maintenance. One sits at a single GitHub star. Their shared failure mode isn't a missing feature; every one of them was abandoned. That's a sharper signal than "nobody's tried this" — it means the bar isn't building the feature, it's building something that survives contact with how these teams actually work.

## The Project

The project is a dependency-light CLI, paired with a matching Claude Code skill, that formalizes the "vibe check" without turning it into a framework. Point it at a handful of recent prompt+response pairs, and it scores each one against a short, team-defined rubric — three to five dimensions, like "correctness," "tone," "actionability" — with an LLM doing the first pass and a human confirming or overriding each score in under a minute per item. The result gets written to a single plain file that lives next to the code and gets committed like anything else. Run it again next week, and it diffs against the last committed run, flagging any dimension that slipped — a regression you'd read in the same breath as a `git diff`, not discover three weeks later when a user complains.

No dataset to curate, no judge-model pipeline to maintain, no dashboard to check. The whole tool lives in files the team already version-controls: a plain YAML rubric, a scoring pass, a results file per run, and a diff reporter comparing the current run to the last one.

## Tangible Impact

**Population**: Solo developers and 2–6 person teams building LLM-powered features who today do pure ad hoc manual review ("looks good to me") with zero persistent record, explicitly because they've tried or looked at formal eval frameworks and judged the setup cost not worth it for their iteration speed — the exact audience the two pieces defending vibes-based evaluation are written for.

**Mechanism**: Right now this population has two options: a formal eval framework they've already judged not worth the setup cost, or no record at all, where a regression someone half-noticed last week is simply forgotten by this week. A git-native structured ritual gives them a middle rung they'll actually keep using, because it costs about as much time as the ad hoc review they're already doing — but it leaves a diffable trail that catches a regression a pure memory-based vibe check would miss.

**Measure**: (1) week-over-week continued usage on a pilot team after the first two weeks — the specific failure mode of the prior attempts was near-zero sustained adoption, so beating that bar is the core test; (2) time per run, targeting under 5 minutes for a 10-sample check; (3) at least one real regression caught by the diff report that a pilot developer confirms they would have missed with pure ad hoc review.

Worth saying plainly: the biggest risk here isn't technical. Every prior attempt at this exact middle ground didn't fail because it lacked a feature — it failed because people stopped running it. A disciplined, low-friction build that still gets abandoned in week three would just be prior attempt number four. And a sufficiently motivated team could sketch a rough version of this themselves in an afternoon, which caps how much a packaged tool can add beyond convenience and a shared starting rubric. The evidence behind this idea is real but comparatively thin — two opinion pieces and three unmaintained tools, not an engagement-dense community thread — so validating directly with the population before heavy investment matters more than usual here.

## Try It

A matching Claude Code skill already exists: [`skills/structured-vibe-check-eval-ritual/`](../skills/structured-vibe-check-eval-ritual/).

> Runs a fast, rubric-scored "structured vibe check" on a handful of LLM prompt+response pairs and writes a git-trackable results block, flagging any dimension that regressed against the user's last saved run. Use right after a prompt or model-config change, before committing, when the user wants more signal than "looks good to me" but has no formal eval harness and doesn't want to build one.

Two ways to use it: paste the full prompt template from [`skills/structured-vibe-check-eval-ritual/README.md`](../skills/structured-vibe-check-eval-ritual/README.md) into any AI chat tool along with your samples and rubric, or — if you use Claude Code — drop the whole `structured-vibe-check-eval-ritual/` folder into `~/.claude/skills/` and it loads automatically next time you want a check.

Data note: this is deliberately manual-input only. You paste in samples and a rubric you already have open; nothing connects to an observability platform. That's a design choice, not a limitation — the whole motivating complaint is that formal eval tooling feels like too much setup overhead, so requiring a connector before first use would just reproduce the friction this pattern is reacting against.

Surfaced from `research/2026-11-13-llm-evaluation-observability.md`, pattern `P8`.
