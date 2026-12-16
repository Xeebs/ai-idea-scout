# Scoped Access: A Schema + RLS/FLS-Aware MCP Data Gateway Replacing Raw-SQL Agent Tools

Every team that wants to let an AI agent "just ask the database" runs into the same fork in the road: either hand it a raw SQL tool and hope the prompt never gets tricked into a cross-tenant query, or burn weeks hand-building a bespoke per-table authorization layer before anyone will let the agent near production data. Nobody has shipped the thing that should exist in between — a data-access layer that already knows who's asking and what they're allowed to see, the way the rest of the app already does.

## The Gap

The clearest signal here is how small it still is: a Show HN post titled "Entity MCP for AI agents – schema, UI, and RLS/FLS, not raw SQL" named this exact problem and got 15 points and a single comment. That's a real architectural complaint with almost no traction behind it — which is usually a sign either nobody needs it or nobody's built it well yet. The gap-analyst's search points to the latter. Supabase's own official MCP server ships an RLS-adjacent `get_advisors` tool, but its own docs scope it to dev/test only — not something you'd trust in front of production data. A handful of community projects (`supabase-mcp-server`, `airis-mcp-supabase-selfhost`, `supabase-schema-mcp` with its `rls_list_policies` tool, "Supabase User MCP") claim schema and RLS awareness, but they're self-described, narrow, and unverified third-party efforts — not a dominant or broadly-adopted standard anyone would build a production feature on. The pattern lands as PARTIAL, not SATURATED: the building blocks (Postgres RLS, standard DB drivers, OIDC identity) are mature, but nobody has wired them into a general-purpose MCP gateway that teams can actually trust.

## The Project

The idea is a drop-in MCP data-access gateway that sits in front of a team's existing database and swaps the SQL escape hatch for a scoped schema. It introspects the real schema, maps each table and column to row-level and field-level policies — reusing a team's existing Postgres RLS policies where they already exist, or a declarative policy file where they don't — and generates typed, UI-aware tools like `get_customer` or `list_open_invoices_for_account` whose results are already filtered to what the calling principal is allowed to see. Nothing resembling a raw `execute_sql` tool is ever exposed. Every query resolves against the caller's actual identity — an OIDC claim, a JWT scope, an app-level role — at call time rather than a static config baked in at server startup, and every denial gets logged with the specific policy that fired.

Four pieces do the work: a schema introspector that detects existing RLS policies and flags unprotected tables before launch, a tool-generation layer that turns schema-plus-policy into named typed MCP tools, a per-caller identity resolver pluggable against common identity providers, and an audit log of every allow/deny decision. The differentiator is specifically the MCP tool-generation layer sitting on top of a team's existing authorization machinery — not a new authorization framework built from scratch, which is the scope-creep trap this idea is explicitly trying to avoid.

## Tangible Impact

**Population**: Engineering teams at SaaS and internal-tools companies building customer-facing or employee-facing AI agents that need live database access — support-bot builders, internal ops-copilot teams, and vertical-SaaS companies adding an "ask your data" agent feature — who today either ship an unscoped SQL tool (a real breach risk) or spend weeks hand-building a bespoke per-table authorization layer before they'll let an agent anywhere near production data.

**Mechanism**: A team that would otherwise either delay the agent-database feature for weeks of in-house authz work, or ship it fast with a dangerously broad SQL tool, instead gets a gateway that enforces the same per-caller scoping as their existing app in front of the agent, cutting the time-to-safe-launch and removing the SQL-injection-via-agent class of incident entirely.

**Measure**: (1) time from "we want an agent reading our DB" to a production-safe tool surface, versus the multi-week bespoke builds the gap evidence describes; (2) a red-team test suite result — percentage of cross-tenant/cross-row data-leak attempts the gateway blocks versus a raw-SQL-tool baseline (target: 0% leak rate on a standard multi-tenant test fixture); (3) number of tables launched with an explicit RLS/FLS policy versus left accidentally unprotected, caught by the introspector's pre-launch report.

## Try It

No companion skill has been written for this idea yet — it's tagged for both a full gateway build and a skill, but only the project side exists so far. The skill angle, once built, would be a one-shot design review: paste a database's schema DDL plus a proposed set of MCP tool definitions, and it flags which tables or columns lack row- or field-level coverage, which proposed tools still leak a raw-SQL-shaped escape hatch, and which existing Postgres RLS policies the generated tools should reuse instead of re-deriving. Check `skills/mcp-schema-rls-data-access-gateway/` in this repo later — if it's not there yet, it hasn't been written.

One honest caveat worth sitting with before anyone builds this: Supabase, a well-resourced vendor, looked at this exact problem and chose to scope its own RLS-adjacent tooling to dev/test only rather than claim production-grade enforcement. That's a signal that "production-grade" here is harder than the schema-introspection pitch makes it sound — fail-closed behavior on ambiguous policy and a complete audit trail aren't optional extras, they're the whole point, and any build of this needs to prove it handles the database-with-no-existing-RLS-policies case too, not just the happy path where the policies are already there.

---
Surfaced from `research/2026-12-13-tool-use-mcp-ecosystem.md`, pattern `P7`.
