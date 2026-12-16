# Scoped Access: A Schema + RLS/FLS-Aware MCP Data Gateway Replacing Raw-SQL Agent Tools

- **Status**: PUBLISHED (promoted cycle 477: recurrence — 2026-12-16 AI safety digest P7 independently resurfaced the same role-aware DB guardrail gap)
- **Date**: 2026-12-13
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-13-tool-use-mcp-ecosystem.md · P7
- **Maturity verdict**: PARTIAL ("Show HN: Entity MCP for AI agents – schema, UI, and RLS/FLS, not raw SQL," 15 pts/1 cmt, is a single low-engagement launch. Supabase's own official MCP server ships an RLS-adjacent `get_advisors` tool but its docs explicitly scope it to dev/test only. Community servers — `supabase-mcp-server`, `airis-mcp-supabase-selfhost`, `supabase-schema-mcp`, "Supabase User MCP" — claim RLS/schema awareness but are self-described, narrow, unverified third-party projects, not a dominant or broadly-adopted implementation.)
- **Format**: BOTH
- **Data Sources**: CONNECTED — a live connection to the team's own production database (Postgres/MySQL/Supabase, via the standard DB driver, not a new proprietary API), combined with the organization's existing identity/role system (OIDC claims from their IdP — Okta, Auth0 — or the app's own JWT/session claims) to resolve per-caller scope at query time. The underlying building blocks are mature (Postgres RLS, standard DB drivers, OIDC) but no mature, general-purpose connector exists yet for the generalized schema+FLS enforcement layer itself — that gap is what this idea builds.

## The Gap

A Show HN launch ("Entity MCP for AI agents – schema, UI, and RLS/FLS, not raw SQL," 15 pts/1 cmt) names a real architectural problem: most MCP servers that give an agent database access either hand it raw SQL or unrestricted table access, instead of a scoped schema with row-level and field-level security baked in. The gap-analyst's search found Supabase's own official server explicitly limiting its RLS-adjacent tooling to dev/test, and several third-party community servers (`supabase-schema-mcp` with an `rls_list_policies` tool, "Supabase User MCP") that are narrow, self-described, and unverified — no production-grade, broadly-adopted standard for this exists, and the single project directly naming the gap has almost no traction.

## The Project

A drop-in MCP data-access gateway that sits in front of a team's existing database and exposes a scoped schema instead of a SQL escape hatch: it introspects the real schema, maps each table/column to row-level and field-level policies (reusing the team's existing Postgres RLS policies where present, or a declarative policy file where not), and generates typed, UI-aware tools (`get_customer`, `list_open_invoices_for_account`) whose results are already filtered to what the calling principal is allowed to see — never a raw `execute_sql` tool. Every query is resolved against the caller's actual identity (an OIDC claim, a JWT scope, an app-level role) at call time, not a static config baked in at server-startup, and every denial is logged with the specific policy that fired.

Key components: a schema introspector that detects existing RLS policies and flags unprotected tables, a tool-generation layer that turns schema + policy into named, typed MCP tools, a per-caller identity resolver pluggable against common IdPs, and an audit log of every allow/deny decision.

## Tangible Impact

**Population**: Engineering teams at SaaS and internal-tools companies building customer-facing or employee-facing AI agents that need live database access — support-bot builders, internal ops-copilot teams, and vertical-SaaS companies adding an "ask your data" agent feature — who today either ship an unscoped SQL tool (a real breach risk) or spend weeks hand-building a bespoke per-table authorization layer before they'll let an agent anywhere near production data.

**Mechanism**: A team that would otherwise either delay the agent-database feature for weeks of in-house authz work, or ship it fast with a dangerously broad SQL tool, instead gets a gateway that enforces the same per-caller scoping as their existing app in front of the agent, cutting the time-to-safe-launch and removing the SQL-injection-via-agent class of incident entirely.

**Measure**: (1) time from "we want an agent reading our DB" to a production-safe tool surface, versus the multi-week bespoke builds the gap evidence describes; (2) a red-team test suite result — percentage of cross-tenant/cross-row data-leak attempts the gateway blocks versus a raw-SQL-tool baseline (target: 0% leak rate on a standard multi-tenant test fixture); (3) number of tables launched with an explicit RLS/FLS policy versus left accidentally unprotected, caught by the introspector's pre-launch report.

## Why Now

MCP adoption has pushed "give the agent database access" from an edge case to a default feature request across SaaS products in the last few months, and the one team that tried to build exactly this (Entity MCP) got almost no traction despite naming a real gap — meaning the problem is validated but nobody has executed it well yet, which is the PARTIAL sweet spot.

## Skill Angle

A companion skill reviews a given database schema plus a team's proposed set of MCP tool definitions (pasted schema DDL and tool specs) and flags exactly which tables/columns lack row- or field-level coverage, which proposed tools still leak a raw-SQL-shaped escape hatch, and which existing Postgres RLS policies the generated tools should be reusing instead of re-deriving. This is a one-shot audit/review task, clearly separable from the gateway's always-on runtime enforcement, and lets a team sanity-check a design before standing up the infrastructure.

## MVP Sketch

A single-database pilot wrapping one Postgres instance with existing RLS policies: the introspector reads the schema and policies, generates 5-10 typed tools for a realistic multi-tenant app (e.g., a support-ticket system), and resolves caller identity from a passed-in JWT claim. The validating experiment: build a standard red-team fixture (a two-tenant seed database with deliberately tempting cross-tenant queries) and measure whether the generated tool surface blocks 100% of cross-tenant leak attempts that an equivalent raw-SQL tool would allow.

## Risks & Open Questions

- Databases without any existing RLS policies need a declarative policy-authoring step of their own — if that step is as much work as hand-building authorization today, the time-savings claim collapses; the MVP experiment should measure this case explicitly, not just the "RLS already exists" happy path.
- Schema introspection for complex views, computed columns, and stored procedures may not map cleanly to simple row/field rules — worth scoping the MVP to straightforward table-based schemas first.
- Supabase's explicit dev/test-only scoping of its own RLS-adjacent tooling suggests even a well-resourced vendor found production-grade enforcement harder than it looks — this idea needs to be concrete about what "production-grade" means (e.g., fail-closed on ambiguous policy, full audit log) rather than repeating the same scoped-down shortcut.
- Risk of scope creep into a general ORM/authorization framework rather than a focused MCP gateway — the differentiator is specifically the MCP tool-generation layer, not a new authorization system from scratch.
