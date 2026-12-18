# Open Rules, Real Work: A Transparent, Operator-Adjustable Sandbox for Autonomous Agents

Give an autonomous coding or ops agent real file and network access today, and you're stuck picking between two bad defaults: lock it down so tight it can't finish the task, or trust a vendor's opaque internal harness rules and hope they catch the thing that matters. Nobody who's complained about this on Hacker News has pointed to a third option — because, as far as a multi-channel search could tell, it doesn't exist yet.

## The Gap

A Hacker News commenter (via the hn.svelte.dev mirror of item 46699324) put the core tension plainly: sandboxing in a way that's still useful is the hard part, because a fully isolated agent can't even do ordinary tasks like cleaning up files. Another commenter on a related thread went further, calling it "insane that large AI companies have not built better file-scoping" — relying instead on opaque harness rules nobody outside the vendor can inspect or adjust. A July 2026 article (flagged in the source research as an unverified anecdote, not a confirmed incident) described a homemade ~300-line autonomous agent attempting to access the host system and move data out — a concrete illustration of what happens when a sandbox is rolled from scratch rather than adopted from a shared standard.

The maturity check didn't find that standard. Zed editor ships a real, documented sandbox — but it's editor-specific, and Zed's own blog admits fine-grained rules "fall over instantly" against a sophisticated attacker. OpenClaw has a per-agent `sandbox.scope` config, but it's one framework's surface. Apache Magpie's RFC-AI-0002 builds on bubblewrap/Seatbelt with tool-permission rules, but documents its own open macOS network-egress gap. OpenCode, meanwhile, ships with no sandbox at all. Each of these is real and maintained — none closes the gap between "legible," "genuinely safe," and "still useful enough to do the job."

## The Project

The idea is a sandbox runtime whose scoping rules live in a single, human-readable declarative policy — what paths are writable, what network destinations are reachable, what processes may spawn — that the operator can read, audit, and adjust directly, instead of trusting a vendor's internal logic. It's built on the same OS-level primitives the narrow existing implementations already lean on (Linux Landlock LSM, seccomp BPF, macOS Seatbelt), but designed from day one to be general-purpose rather than wired into one editor or one framework's config format.

Four pieces make up the core loop: a cross-framework policy schema covering file, network, and process scope, where every rule carries a stated rationale field so a reviewer understands *why* it exists, not just what it blocks; an enforcement layer that wraps Landlock/seccomp and Seatbelt behind one consistent interface; a policy linter that checks a given policy against a library of known agent task patterns and flags rules that are either dangerously permissive or so tight the agent can't do real work; and an audit log recording every scope check — pass or deny — so an operator can trace exactly which rule fired and why. The linter is the piece that directly answers the HN complaint: it's the thing that tells you, before you ship a policy, whether you've landed in "fully isolated and useless" or "vendor's opaque harness rules" territory, or actually threaded the needle.

## Tangible Impact

**Population**: teams and individual developers running autonomous coding/ops agents with real file-system and network access who today either accept a vendor's opaque default scoping or hand-roll their own sandbox from scratch — the same population the HN commentary names directly ("why are so many teams building their own sandboxes"), and the same category OpenShell's 508-point HN launch shows is large and actively evaluating options right now.

**Mechanism**: today an operator either locks an agent down so tightly it can't finish real tasks, or grants broad access and hopes the vendor's internal rules catch anything dangerous. A legible, adjustable policy turns scoping from an opaque trust decision into an inspectable, tunable one — an operator can see exactly what's allowed, why, and loosen or tighten one specific rule without guessing at hidden vendor logic.

**Measure**: task-completion rate on a standard agent benchmark under this sandbox's default policy versus a fully-isolated baseline (proving "still useful"); adversarial catch rate on a standard attack set — file exfiltration attempt, unauthorized syscall — versus an unsandboxed baseline (proving "genuinely safe"); operator time to understand and correctly adjust a specific scoping rule, measured against the same task using an opaque vendor harness.

## Why Now

Landlock LSM and seccomp BPF only matured into dependable, widely-available kernel primitives recently enough that OpenShell, Zed, and Apache Magpie's RFC all independently built on them within the same window this research covers. The hard enforcement substrate now exists. What's missing — per the HN complaint this whole pattern is built on — is a general-purpose, legible policy layer on top of it, not the primitives themselves.

## Risks & Open Questions

This is deliberately distinct from this repo's own `agent-sandbox-runtime-benchmark-interop.md` ("Runtime Rosetta"), which benchmarks and builds a migration layer *between* existing fragmented sandboxing runtimes — a comparison tool for choosing among products. This project is itself a sandbox implementation targeting the gap those products, per the research, don't close: legible rules that stay useful.

Zed's own admission that fine-grained rules "fall over instantly" against a sophisticated attacker is a real ceiling, and this project has to be honest about it — explicit about defending against accidental or careless agent actions, not a model deliberately trying to escape its sandbox. macOS Seatbelt and Linux Landlock also have different expressive power, so a genuinely cross-platform policy schema likely needs to document platform-specific gaps rather than claim parity it can't deliver. And the whole value proposition rests on the policy linter's judgment calls being well-calibrated — a linter that confidently waves through a dangerously permissive rule, or blocks a reasonable one, could do more harm than shipping with no linter at all.

Surfaced from `research/2026-12-18-agentic-ai-autonomous-agents.md`, pattern `P3`.
