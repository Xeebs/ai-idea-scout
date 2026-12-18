# Bridge Standard: A Reusable Enterprise-IdP-to-MCP OAuth Compatibility Layer

- **Status**: PUBLISHED
- **Date**: 2026-12-18
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-18-tool-use-mcp-ecosystem.md · P5
- **Maturity verdict**: PARTIAL — `gh search repos` found a dozen+ independently-built OAuth bridge/proxy repos (allardy/mcp-oauth-proxy, Nyrest/mcp-oauth-bridge, Glavin001/mcp-oauth-bridge, AthenZ/mcp-oauth-proxy, exalsch/mcp-oauth-proxy, hyprmcp/mcp-gateway) — exactly the "every team hand-builds their own" pattern the digest describes. Stars checked are all 0–2 except hyprmcp/mcp-gateway (92 stars, now archived); none is a widely-adopted standard bridge. This is the textbook PARTIAL case: real, if narrow/fragmented, implementations exist, so a consolidated/maintained version would be differentiated.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — reads from the organization's existing identity provider's OIDC discovery/admin API (Okta, Auth0, Azure AD, or any standard-compliant OIDC IdP) to auto-derive its actual OAuth capabilities and provision clients; these management APIs are mature and widely documented today. On the MCP side it reads/writes the protocol-standard `.well-known/oauth-authorization-server` metadata endpoint, also already implemented by MCP SDKs. Skill Angle: MANUAL — the user pastes their IdP's documented OAuth/OIDC metadata (or a link to it) plus the specific MCP client error they're hitting.

## The Gap

Per Speakeasy's analysis, "the MCP Specification expects authorization servers to support a specific set of OAuth features that many servers lack," and MCP's automatic-discovery flow breaks entirely when a client's `.well-known` discovery endpoint is missing or misrouted. A developer's post titled around spending "a week building OAuth plumbing that shouldn't exist" calls the move to proper OAuth "great for security but a nightmare for everything else." An OpenAI community thread describes a ChatGPT MCP connector failing with "Failed to resolve OAuth client" after a full proxy setup, resolved only by an nginx `.well-known` path fix after multiple nights of debugging. Several independent write-ups (Upstash, Speakeasy, WorkOS, the "plumbing that shouldn't exist" post) each describe solving the same discovery/registration/revocation gaps themselves rather than pointing to one adopted standard solution; Microsoft's Protected Resource Metadata approach is presented as a recent partial fix, not yet the norm.

## The Project

A reusable bridging service that sits in front of an organization's existing, already-deployed identity provider (Okta, Auth0, Azure AD, or any OIDC-compliant IdP) and auto-generates the MCP-expected OAuth surface that IdP doesn't natively provide: a `.well-known/oauth-authorization-server` metadata document, a dynamic-client-registration (DCR) shim that translates incoming MCP client registration requests into that IdP's real client-provisioning API calls, and a token-revocation relay that normalizes revocation semantics across IdPs. A team points the bridge at their existing IdP's admin API credentials once; from then on, any MCP server behind it inherits a spec-compliant OAuth front end without hand-written plumbing. Components: an IdP capability-detector (probes the IdP's own OIDC discovery doc to find what's already supported), a metadata-document generator, a DCR-to-provisioning-API translator per supported IdP, and a revocation relay.

## Tangible Impact

**Population**: Platform/backend engineering teams at organizations that already run a standard enterprise identity provider (Okta, Auth0, Azure AD, or a generic OIDC IdP — the SSO stack the large majority of midsize-and-up organizations already have) who are now trying to put that same IdP behind MCP server authorization for internal or employee-facing agent tools, rather than an individual OAuth-gated consumer SaaS integration (the latter is the gap a sibling idea in this index, `mcp-oauth-handoff-broker.md`, already covers from the client-host side).
**Mechanism**: Today each team independently reverse-engineers which MCP-expected OAuth feature their IdP is missing (DCR, `.well-known` discovery, revocation) and hand-builds a one-off bridging proxy — evidenced by a dozen-plus near-identical, unmaintained GitHub attempts converging on the same fix within the same window. A maintained bridge collapses that reverse-engineering-and-build cycle into pointing an existing IdP's admin credentials at a config, turning a week of plumbing-and-debugging into a one-time setup step.
**Measure**: Time from "we need MCP OAuth in front of our existing IdP" to a working, authenticated first MCP tool call, before vs. after adoption; number of IdPs (Okta/Auth0/Azure AD/generic OIDC) that work out of the box without custom code; rate of auth-flow failures (failed discovery, DCR rejection, stuck token refresh) in production after adoption vs. the hand-built-bridge baseline teams report today.

## Why Now

A dozen-plus independent teams have hand-built near-identical bridges in the same 30-day window, all unmaintained and unadopted beyond their own org — real, urgent, unconsolidated demand, with only Microsoft's Protected Resource Metadata approach cited as a recent partial fix that hasn't become the norm yet. The window to ship a maintained, multi-IdP version before one of these forks or a vendor absorbs the space is open now.

## Skill Angle

A "diagnose and draft our MCP-OAuth bridge config" skill: given a description of the org's IdP's documented OAuth/OIDC capabilities (pasted from the IdP's own metadata endpoint or docs) plus the specific MCP client error being hit (e.g. "Failed to resolve OAuth client"), Claude identifies exactly which MCP-expected feature is missing — DCR, `.well-known` discovery, revocation — and drafts the specific proxy rule or config needed to bridge it. This is a one-time diagnostic/config-generation task usable standalone without deploying the full bridge service, and differs from the project by being a point-in-time fix rather than an always-running service.

## MVP Sketch

2–4 weeks, 1–2 people: a reverse-proxy/sidecar in front of one real IdP to start (Auth0 or Okta, the two most common), auto-generating the `.well-known/oauth-authorization-server` metadata document, implementing a DCR shim that translates registration requests into that IdP's real client-provisioning API, and relaying revocation calls. Experiment: stand up one MCP server behind each of two real IdPs (an Okta trial and an Auth0 free tier), confirm a real MCP client (Claude Desktop or Cursor) completes discovery → registration → token → revocation against the bridge with no custom code beyond config, and time the setup against a hand-rolled baseline.

## Risks & Open Questions

- Microsoft's Protected Resource Metadata approach, or a future MCP spec revision, could standardize this directly, shrinking the bridge's long-term value to "reference implementation."
- Revocation semantics vary significantly across IdPs; a generic relay may not achieve true immediate revocation everywhere, a security-relevant limitation that needs to be stated plainly rather than papered over.
- This sits directly in the OAuth trust path for every subsequent tool call — a bug here is a worse outcome than the fragmentation problem it's solving, so the MVP needs real security review before any production use.
- Multiple independent teams are already mid-build on near-identical bridges; whichever one gets adopted first (or a vendor shipping an equivalent) could become the de facto standard before this reaches users.
