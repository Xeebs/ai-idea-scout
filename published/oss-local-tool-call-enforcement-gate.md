# Open Gate: A Maintained, Fully Local Open-Source Enforcement Gate for Agent Tool Calls

Every "open-source safety layer for AI agents" that launched in the last month does the same trick: it watches your agent's tool calls, writes a tidy offline audit log — and then, the moment you actually want it to *stop* a bad call, it politely points you to a paid hosted dashboard. The logging is free. The enforcement isn't. Nobody seems to be selling the thing teams actually asked for.

## The Gap

On 2026-11-04, Show HN surfaced `shield-kya`, an "open-source audit trail and gate for AI agent tool calls" — and it was immediately joined by a crowded field of near-identical entrants: Veldt Labs' own KYA tool, Aegis, LexShield, ShadowAudit, `toolgovern-cli`, `agent-airlock`. Digging into the actual mechanics of the flagship, `@shield-agent/kya`, turned up the pattern underneath the marketing: its CLI and local MCP gate evaluate every tool call locally, offline, with no network call — and then write it to a record. Real blocking and human-approval enforcement only run through the hosted Shield Agent cloud service. Seven independent projects, seven variations on the same shape: free logging, paid enforcement.

There is exactly one real counter-example, and it's not in great shape. `eqtylab/cupcake` (303 stars, Apache 2.0, backed by Trail of Bits) compiles OPA/Rego policies down to local Wasm and genuinely blocks, modifies, or pauses agent tool calls in-process — no cloud round-trip required. It's the one project proving fully-local enforcement is buildable today. But it hasn't taken a commit since 2026-03-02 — over eight months stale — while the newer, actively-marketed crop of competitors converged on exactly the business model `cupcake` doesn't need: charge for the part that actually matters. `toolgovern-cli` sits at zero stars and unproven; `agent-airlock`'s 18 stars cover argument type-validation, not policy enforcement. Nothing maintained currently closes this gap.

## The Project

The fix isn't a new category of tool — it's reviving the one project that already solved the hard part. A maintained fork or successor to `cupcake`'s Wasm-compilation core, wired directly into the tool-call hooks the major agent frameworks already expose: MCP server middleware first (the fastest-growing integration surface right now), then LangChain and CrewAI callbacks. It runs entirely in-process — no network call, no hosted backend, nothing to subscribe to for the enforcement itself to work.

To make it usable on day one rather than requiring a blank Rego file and a prayer, it ships with a small starter library of the policies teams reach for immediately: a destructive-file-op gate, an outbound-network-call gate, a PII-field-access gate. A lightweight local dashboard surfaces block/allow/pause decisions for audit, so the logging half everyone else already does well isn't lost — it's just no longer the only thing you get. The novel pattern here isn't the dashboard or even the Rego compiler; it's that enforcement itself, the part every current entrant paywalls, is the free, local, in-process default.

## Tangible Impact

**Population**: solo developers and small startups building agentic tools who adopt free OSS safety tooling specifically because they can't justify a paid vendor backend — evidenced directly by Shield KYA's Show HN traction and the crowded field of similarly-scoped free-tier-logging-only entrants, a population in the thousands based on the volume of competing GitHub launches in this single 30-day window alone.

**Mechanism**: gives this population real local blocking/approval enforcement (not just a log they read after the fact) without requiring a paid account, directly closing the "every OSS entrant leaves enforcement as a paid add-on" gap; fewer tool calls that should have been blocked actually execute.

**Measure**: % of policy-violating tool calls actually blocked vs. logged-only (target: 100% blocked for any installed team, vs. 0% today without paying); adoption (stars/installs) relative to `cupcake`'s current 303; time from "policy written" to "enforced" (target: minutes, no deployment of a hosted backend required).

## Try It

A companion Claude Code skill is already written: [`skills/oss-local-tool-call-enforcement-gate/`](../skills/oss-local-tool-call-enforcement-gate/). It doesn't run the gate itself — it's the drafting half: *"Drafts an OPA/Rego policy (default-deny) plus allow/deny test cases and wiring notes for gating a specific agent tool call, from a plain-English safety rule — for anyone adopting a local, fully-free tool-call enforcement gate (e.g. a cupcake-style Wasm gate, MCP server middleware, or a LangChain/CrewAI callback) who doesn't want to hand-write Rego."*

Hand it a rule like "never let the agent delete files outside /workspace without confirmation" plus the tool's argument schema, and it drafts a default-deny Rego policy, paired allow/deny tests, and wiring notes for your integration point — flagging any ambiguity (symlinks? `../` traversal?) rather than quietly guessing. To use it: paste the `README.md` into any AI chat tool, or drop the whole `skills/oss-local-tool-call-enforcement-gate/` folder into `~/.claude/skills/` if you're running Claude Code.

## Worth Knowing Before You Build

Reviving a stale codebase carries real unknowns — technical debt in `cupcake` that hasn't been exercised in eight months, plus a dependency on whether EQTY Labs is still willing to accept contributions or let the project be forked cleanly. And even with the drafting skill's help, writing policy remains a real adoption barrier against a vendor's polished no-code UI — it may be the UX gap, not the enforcement gap, that actually keeps teams paying. The honest failure case: if `cupcake` resumes active maintenance with even a single new commit before this ships, the differentiation narrows down to framework-hook breadth and the starter-template library specifically — worth checking before committing real time to the fork.

---

Surfaced from `research/2026-11-14-ai-safety-and-guardrails-in-production.md`, pattern `P3`.
