# Preflight: A Hosted-MCP-Service Readiness Check Before Agents Start Calling It

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-14-tool-use-mcp-ecosystem.md · P6
- **Maturity verdict**: PARTIAL — targeted search for billing/tenant-specific pre-flight checks came up empty, but adjacent narrow implementations exist for the general "validate before executing" shape: a draft "MCP Validation Protocol" (portel-dev/ncp) proposing a standard dry-run `validate` tool, `discord-mcp`'s fail-closed dry-run default, and `koda-core`'s pre-flight parameter validation returned as a tool result. None address billing/tenant-policy misconfiguration specifically — a differentiated build surfacing a clear, actionable pre-flight error for hosted-service billing/tenant state still looks open relative to what exists.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — queries the hosted MCP service's own status/admin/billing API directly (vendor-specific, e.g., a tenant-configuration or billing-policy endpoint the kind WorkIQ exposes internally) to confirm tenant/billing/auth state before enabling the server for production agent traffic. MVP ships adapters for a small number of popular hosted MCP SaaS providers; MANUAL fallback for the rest — the user pastes the vendor's own status/admin-panel output or documented prerequisite list where no adapter exists yet.

## The Gap
GitHub issue `github/app#6412` ("WorkIQ: all tool calls fail with 'tenant does not have a billing policy configured for WorkIQ'") documents every tool call failing outright in production because of a missing tenant/billing policy, confirmed as a regression by the reporter downgrading to a known-working app version. No dry-run or pre-flight validation step is described anywhere in the thread — the failure is only discovered at call time, in production, by whoever happens to be using the agent that day.

## The Project
A pre-deployment and pre-enable readiness check: before an agent is allowed to start making real tool calls against a hosted, multi-tenant MCP server, the project probes the service's actual operational state for that specific tenant — valid auth, a configured billing policy, remaining quota, and any other tenant-scoped prerequisite the vendor documents — and surfaces a specific, actionable error ("no billing policy configured for tenant X — provision one at \<URL\>") instead of letting every subsequent call fail with a generic error a confused end-user discovers first. Ships as a CI/deploy-pipeline step plus a runtime pre-call gate for agent frameworks that connect to hosted MCP servers dynamically at runtime rather than at build time.

Components: per-vendor tenant/billing-state adapters · a prerequisite-check registry (what "ready" means per vendor) · a CI-runnable check command · a runtime pre-call gate for dynamic connections · structured, actionable error output naming the missing prerequisite and how to fix it.

## Tangible Impact
**Population**: platform and ops engineers deploying agents that depend on hosted, multi-tenant MCP SaaS tools — the WorkIQ incident is the concrete documented case this cycle, and the same shape applies to any hosted MCP server billed or provisioned per tenant, particularly teams rolling out a new tenant or a version upgrade who currently only discover a missing billing/tenant prerequisite when a real user's agent run fails.
**Mechanism**: today a missing or misconfigured tenant/billing policy is invisible until an agent actually tries to call the tool, at which point every call fails with an opaque error that gets traced back to production by a confused end-user before anyone on the platform team even knows there's a problem. A pre-flight check moves that discovery to deploy time, with an error message naming exactly what's missing, so the fix happens before anyone downstream hits the failure.
**Measure**: number of tenant-provisioning misconfigurations caught at deploy/CI time versus discovered only via a production incident; mean time-to-resolution for a billing/tenant misconfiguration, before versus after adoption; reduction in "all tool calls suddenly fail" support tickets traced back to this root-cause class.

## Why Now
The WorkIQ incident this cycle is a live, recent example of this exact failure surfacing in production with no pre-flight step described anywhere in the thread; adjacent draft standards — the "MCP Validation Protocol" dry-run `validate` proposal and `discord-mcp`'s fail-closed default — show the community already converging on the general "dry-run before you commit" shape, but nobody has targeted the billing/tenant-provisioning slice specifically yet.

## Skill Angle
"Will this hosted MCP server actually work for my tenant" skill: the user pastes the vendor's documentation or admin-panel screenshot describing tenant/billing requirements, plus whatever error or current config state they have, and the skill checks for commonly-missing prerequisites (billing policy, quota, scope grants) and drafts the specific remediation steps. This differs from the project by being a one-shot pre-launch sanity check a human runs manually, rather than the automated gate wired into a CI/deploy pipeline that blocks a bad rollout automatically every time.

## MVP Sketch
2–4 weeks, 1–2 people: build adapters for two hosted MCP SaaS providers that expose a tenant/billing status API (or, failing that, a documented, scrapeable set of prerequisite checks from their admin UI), wire them into a CLI that runs before a deploy. Experiment: reproduce the WorkIQ "tenant does not have a billing policy configured" scenario as a test fixture and confirm the pre-flight check catches it and names the fix before any real tool call is attempted.

## Risks & Open Questions
- Coverage is adapter-by-adapter; without an API a vendor exposes for tenant/billing state, the check degrades to a MANUAL-only prerequisite list for that vendor.
- Evidence for this specific gap is currently one GitHub issue (7 reactions/5 comments) — real enough to name a concrete, reproducible failure, but thinner than most patterns in this digest; worth validating demand against a couple more hosted-MCP operators before over-investing.
- A hosted vendor could add its own pre-flight check directly — several already do for parameter-shape validation — and close this gap narrowly for their own service alone.
- Overlaps conceptually with admission-time permission-grant validation (see `ideas/agent-tool-grant-admission-validator.md`) but targets operational/billing tenant state rather than declared-permission mismatches — the two checks are complementary, not the same build.
