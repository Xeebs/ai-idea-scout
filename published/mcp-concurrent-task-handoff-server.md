# Claim Chain: A Concurrency-Safe MCP Task Handoff Server for Multi-Session Agents

Run two AI coding agents against the same backlog overnight — Claude Code chewing through tickets while Codex works the same repo — and you'll eventually watch both of them pick up the exact same task at the exact same time. Nothing crashes. Nothing errors. You just quietly pay for two LLM sessions to solve one problem, and maybe end up with two conflicting fixes to reconcile by hand. There's no standard way to stop it, so the people hitting this are building the fix themselves, one SQLite transaction at a time.

## The Gap

A builder on r/ContextEngineering described exactly this: hand-rolling a task-handoff protocol so a different agent — a different session, possibly a different model entirely — could safely pick up a task another agent had saved. Their own description of the mechanic: "Each task has a revision and an owner identified by agent and session. A claim starts a SQLite write transaction, checks the expected revision... If two AI agents try to claim from the same revision, the first successful claim changes that state." That's optimistic concurrency control, built from scratch, because nothing off-the-shelf covered it.

It's not that nobody has tried. A broader search turned up several small MCP servers attempting the same mechanic — Concord MCP, agenthold, FerryCat, ai-memory — each independently landing on roughly the same idea (revision-versioned claims, SQLite write-ahead-log transactions, claim/release semantics). But none of them has grown up: `agenthold` sits at 2 GitHub stars, `FerryCat` at 2 stars, and Concord MCP isn't even indexed as a starred repo at all. Real proof-of-concept implementations exist; none has matured into something a team would actually trust running unattended. Worth being honest about why that might be: it's possible this problem is smaller than it looks, or that these attempts never found their audience — discoverability, not quality, may be the real blocker. Either way, as of now a team hitting this problem is choosing between duct-taping their own lock or trusting an abandoned side project.

## The Project

Claim Chain is an MCP server implementing a shared, revision-versioned task queue that any MCP-capable client — Claude Code, Cursor, Codex, or anything else that speaks the protocol — can connect to directly. The core tools: `create_task`, `claim_task` (an optimistic-lock claim against an expected revision, rejected outright if the revision has already moved), `release_task`, `complete_task`, and `list_tasks` (filterable by owner, status, and staleness).

Claims are backed by SQLite write transactions, the same pattern the original r/ContextEngineering poster built by hand: two agents racing to claim the same task can't both win. The loser gets back a structured "revision mismatch, current owner is X" response it can actually act on — retry, skip, or escalate — instead of silently corrupting shared state or duplicating work. On top of that core mechanic, Claim Chain adds the maturity layer the one-off prototypes skip: configurable claim timeouts with automatic release (so a crashed agent session doesn't permanently orphan a task), a full audit log of every claim/release/complete event, and a `/stale` query so a human or an orchestrating agent can see at a glance which tasks are stuck claimed-but-abandoned.

Everything beyond the claim mechanic — timeouts, the audit trail — exists for one reason: to make the core concurrency guarantee trustworthy enough that a team would actually let it run unattended overnight.

## Tangible Impact

**Population**: solo builders and small teams running multiple concurrent AI coding-agent sessions against a shared backlog — for example, someone running Claude Code and Codex against the same repo's task list overnight, or a small team splitting a project's open issues across several autonomous agent sessions — who today either hand-roll their own locking logic (as the digest's evidenced poster did) or accept the risk of two sessions duplicating work on the same task.

**Mechanism**: instead of building a bespoke SQLite-locking layer per project, a team points their existing MCP-capable clients at one shared Claim Chain server; duplicate-claim races that would otherwise cost real LLM-call budget on redundant work (two agents independently solving the same ticket) are structurally prevented rather than caught after the fact.

**Measure**: duplicate-claim rate under concurrent load (target: zero duplicate claims across N simultaneous claim attempts on the same task, tested with an adversarial race-simulation harness); orphaned-task rate (tasks stuck claimed-but-abandoned past the configured timeout, target: auto-released within one timeout window with zero manual intervention); wasted-compute reduction, measured as duplicate LLM-call cost avoided versus a baseline run with no locking.

## Try It

This one's PROJECT-format, not a packaged skill — there's no `skills/mcp-concurrent-task-handoff-server/` to drop into a chat tool. What you can do today is point any MCP-capable client (Claude Code, Cursor, Codex) at a single-file MCP server implementing the five tools above (`create_task`, `claim_task`, `release_task`, `complete_task`, `list_tasks`), backed by SQLite with revision-numbered optimistic locking and a configurable claim timeout. The MVP's one validating experiment: spin up 10 concurrent simulated agent sessions all racing to claim from the same pool of 5 tasks, and confirm zero tasks ever end up with two simultaneous claimants — plus that a killed, unresponsive claimant's task auto-releases within its timeout window.

Worth flagging honestly before anyone builds this: it only solves single-machine concurrency. SQLite write transactions don't extend across machines or networks without an added sync layer, so cross-host task handoff is a real, separate, harder follow-on — not something this MVP claims to cover. It's also worth re-checking vendor changelogs first: if Anthropic, Cursor, or OpenAI ever ship a native shared-task-queue feature for multi-session work, a wrapper around it stops being worth building.

Surfaced from `research/2026-11-13-context-engineering-and-memory.md`, pattern `P8`.
