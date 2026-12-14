# Membership Mirror: A Cross-Provider MCP Credential Revocation Layer Tied to Org Membership

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-14-tool-use-mcp-ecosystem.md · P4
- **Maturity verdict**: PARTIAL — vendor-specific admin controls exist (Notion's `revoke-mcp-client-connection`, Speakeasy's MCP Gateway connection management, Scalekit's CIMD-based employee-access revocation, WorkOS's AI-agent deprovisioning blog), and MCP has a draft "Enterprise-Managed Authorization" extension to let an IdP centrally cut MCP access — but no evidence that extension is widely deployed, and practitioners warn removing the MCP-layer route often leaves the underlying OAuth token or JWT live against the real service. A general, cross-provider credential-lifecycle-follows-org-membership layer remains unbuilt.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads org-membership change events from the organization's identity provider via standard SCIM 2.0 deprovisioning webhooks (mature, widely supported by Okta, Azure AD, Google Workspace today), and calls the revocation endpoint of whichever MCP server/gateway holds the departed member's grant (Notion's `revoke-mcp-client-connection`, Speakeasy's MCP Gateway API, Scalekit's CIMD API, or a generic OAuth token-revocation endpoint). The IdP side is mature and standardized; the MCP-server side is not — building adapters for the handful of gateways/servers that already expose a revocation API is part of this project's scope, with the long tail falling back to a manual alert until an adapter exists.

## The Gap
GitHub PR `PostHog/posthog#140673` ("fix(mcp): cut off mcp credentials of members who lose access") states the problem verbatim: "A member who leaves an organization, or loses access to a project, keeps lending their MCP credentials there. Teammates and agent runs keep calling third-party servers as that person." The fix in that thread (3 reactions / 12 comments) is a point patch inside one product's own codebase — not a general layer any org can drop in regardless of which MCP servers they've connected.

## The Project
A small service that subscribes to an org's IdP for membership/access-change events (SCIM deprovisioning webhooks, or a scheduled reconciliation pull where webhooks aren't available) and maintains its own registry of which MCP server/gateway grants are tied to which identity. On a departure or project-access-loss event, it calls each connected provider's revocation endpoint automatically and logs the outcome; for providers with no revocation API, it raises an actionable alert naming exactly which grant needs manual cleanup instead of leaving it silently live. A reconciliation job also runs on a schedule to catch any grant whose issuing event was missed.

Components: IdP webhook listener + SCIM reconciliation poller · a provider-grant registry mapping identity → MCP server/gateway → grant ID · per-provider revocation adapters (Notion, Speakeasy, Scalekit, generic OAuth) · an alerting fallback for unsupported providers · an audit log of every revocation attempt and outcome.

## Tangible Impact
**Population**: platform/security teams at organizations that connect MCP servers to multiple employees' agents and already run (or want to run) a formal access-approval process around it — the PostHog engineering team is a concrete documented case, and the same shape applies to any org using MCP-integrated SaaS tools (Notion, GitHub, Speakeasy-fronted APIs) with normal staff turnover or project reassignment.
**Mechanism**: today a departed employee's MCP credential keeps authenticating third-party calls until someone notices and manually patches it per server; this layer ties revocation directly to the IdP event that already fires on offboarding, so the gap between "person loses access" and "their MCP grant actually stops working" shrinks from however long it takes someone to notice, to the time it takes one webhook to process.
**Measure**: time from an IdP offboarding/access-removal event to the corresponding MCP credential being revoked (target: minutes, not the status quo of "whenever someone notices"); count of stale/orphaned MCP grants an org's existing deployment surfaces on first reconciliation run; number of third-party API calls made under a departed member's identity after their official offboarding date (target: zero post-adoption).

## Why Now
MCP's own draft "Enterprise-Managed Authorization" extension shows the protocol maintainers see this as a real gap worth standardizing, SCIM-based IdP deprovisioning is already mature and near-universal among orgs with any formal identity management, and the missing piece — wiring that existing signal to each MCP provider's own (newly-shipping) revocation API — is exactly what nobody has built generically yet.

## Skill Angle
A one-shot "audit my org's MCP grants against current membership" skill: the user pastes or exports their org's current active-member list (from their IdP admin panel) and a list of active MCP server/gateway grants (from whichever admin panels they use), and the skill cross-references them, flagging any grant tied to someone no longer on the list and producing a remediation checklist. This is useful standalone, without any integration work, and differs from the project by being a point-in-time manual audit rather than an always-on automated revocation pipeline.

## MVP Sketch
2–4 weeks, 1–2 people: wire one IdP's SCIM deprovisioning webhook (e.g., Okta or Google Workspace) to automatically call revocation endpoints on two popular MCP providers that already expose one (e.g., Notion and a generic OAuth-token-revocation flow). Experiment: simulate an employee offboarding event and measure time-to-revocation across the connected providers versus the team's prior manual process.

## Risks & Open Questions
- Removing the MCP-layer grant often leaves the underlying OAuth token or self-contained JWT live against the real downstream service (per practitioner warnings cited in the digest) — a true fix needs coordination with the token's actual issuer, not just the MCP-facing route.
- No universal revocation API exists across MCP servers/gateways; coverage will always lag the long tail of servers an org happens to connect.
- If MCP's draft Enterprise-Managed Authorization extension sees fast, broad adoption, this project's scope narrows to the orgs/providers that haven't adopted it yet.
- Relies on an org actually having centralized IdP-driven membership events; smaller teams without SCIM-based identity management get no benefit from the automated half.
