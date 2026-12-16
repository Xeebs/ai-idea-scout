# Pick the Rail: A Decision Linter for CLI vs. Skills vs. MCP Integration Choices

Every team building agent tooling right now is making the same choice over and over, with no shared rubric: should this integration be a CLI script, a Claude Skill, an MCP server, or code execution? The answer keeps getting decided ad hoc, under deadline pressure, by whoever happens to be writing the integration that day — and nobody has built the tool that would make that decision repeatable.

## The Gap

The signal is clear and it's coming from multiple directions independently. An HN commenter described building a Kubernetes diagnosis agent entirely without MCP, wiring it up with direct subprocess calls to `kubectl` instead. Another developer described building small CLI tools — complete with their own `--help` flag — in a local `./tools` directory specifically "instead of MCP." Armin Ronacher, writing on his blog, goes further and argues that complex agent-integration problems are "usually better solved with just AI agent + curl + SKILL.md," reserving MCP's heavier stateful-session machinery (he built a `pexpect-mcp` experiment to test this) for the narrower set of cases that genuinely need it. A 2026 analysis on slavadubrov.github.io takes the next step and proposes an explicit taxonomy: Skills for expertise, CLI as the default, MCP for external services, code execution for multi-step orchestration.

What's striking is that every one of these sources describes the choice the same way: an individual, uncodified judgment call — "we hacked together" — never a decision someone can point to and defend later. A taxonomy has already been proposed in prose. Nobody has turned it into something you can actually run. A broad WebSearch for decision-framework content turned up plenty of blog posts and decision tables (Arize, Parallel.ai, CircleCI among them) — all discussion, none of them a tool. A `gh search repos` sweep for anything resembling a scaffolding tool, linter, or interactive chooser implementing this taxonomy came back empty except for one project's own internal decision tree baked into its README — not something anyone else could reuse. The gap isn't a lack of thinking about the problem. It's that nobody has shipped the artifact that operationalizes the thinking.

## The Project

Pick the Rail is a combined decision-advisor CLI and static linter built directly on the four-way taxonomy that's already been proposed in the community — it doesn't invent a new framework, it's the missing implementation of the one that exists. It runs in two modes.

**Interactive mode** is for the moment you're about to start building an integration. You describe the task in plain language, answer a short structured questionnaire — does this hold state across calls? does it need its own auth against a third-party service? how many steps does a typical use take? is the core value expertise or drafting rather than execution? — and get back a scored recommendation (Skill, CLI, MCP, or code execution) that cites the specific taxonomy criteria behind it, not just a label.

**Static mode** is for everything you've already built. Point it at a repo or a `./tools` directory, and it scans for places where the taxonomy's own rules are being violated: a hand-rolled CLI wrapper sitting on top of a stateful, externally-authenticated API that the taxonomy would classify as "should be MCP," or an MCP server standing up all that session overhead for a command that's genuinely stateless and local and "should be CLI."

Under the hood it's a versioned, editable taxonomy ruleset (deliberately editable, since the taxonomy itself is still a community proposal rather than a settled standard), an interactive questionnaire CLI, an AST/heuristic-based repo scanner looking for session objects, OAuth/auth imports, and subprocess/curl call shapes, and a scored report that always cites which taxonomy criterion drove each recommendation.

## Tangible Impact

**Population**: Developers and small teams building agent-tool integrations who are currently making this choice ad hoc — the builders represented directly by the digest's own evidence (the HN commenter hand-rolling Kubernetes diagnosis via raw `kubectl` subprocess calls instead of MCP, another building `./tools` CLI scripts "instead of MCP") — and more broadly, any team maintaining a growing mix of MCP servers, Skills, and CLI wrappers with no documented rationale for why a given integration took the shape it did.

**Mechanism**: Today this is a one-off judgment call made under time pressure with no shared rubric, so teams end up with an inconsistent mix — some integrations carry MCP's stateful-session overhead needlessly, others miss MCP's benefits because a CLI wrapper was faster to write that day — with no way to audit or correct the inconsistency later. A linter that flags taxonomy violations after the fact, plus a questionnaire that applies the rubric consistently before the next integration is built, turns an ad hoc, undocumented decision into a documented, revisitable one.

**Measure**: (1) agreement rate between the tool's recommendation and the taxonomy's own criteria on a labeled set of real integrations (built from the digest's own cited examples plus held-out cases); (2) number of taxonomy-violating integrations flagged in a real codebase scan, confirmed by manual review; (3) for teams adopting the questionnaire going forward, whether newly-built integrations show fewer taxonomy violations on a later re-scan than their pre-adoption baseline.

## Try It

No companion skill has been written for this idea yet — it's still a PROJECT-track pick, though it's tagged `Format: BOTH` in the idea file, so a conversational "which rail should this be" skill variant is a live candidate for a future cycle (same taxonomy, applied to one described task rather than scanning a codebase). Check back on `skills/cli-skill-mcp-decision-linter/` in this repo for when that lands.

Worth being upfront about the risks here, same as the idea file: the taxonomy this tool implements is one blogger's proposal, not a settled community standard, so codifying it as a scored rubric risks baking in a single person's opinion as if it were consensus. The static linter's heuristics for "is this stateful" or "is this genuinely external" are necessarily approximate, and false positives or negatives on the flagging side could burn trust fast. There's also a real chance a major MCP host — or Anthropic itself — ships an official decision guide that absorbs this entire space, since "when do I actually need MCP" is squarely in their documentation's interest to answer well. And it's possible the core value is thinner than it looks once internalized: a team that reads the taxonomy once may just remember it, making this a one-time adoption aid rather than something anyone keeps running.

---

Surfaced from `research/2026-12-16-tool-use-mcp-ecosystem.md`, pattern `P7`.
