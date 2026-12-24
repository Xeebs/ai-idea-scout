# Proof of Origin: A Cryptographic Identity and Code-Integrity Attestation Layer for MCP Servers

- **Status**: PROPOSED
- **Date**: 2026-12-24
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-24-tool-use-mcp-ecosystem.md · P5
- **Maturity verdict**: PARTIAL — real attempts exist (studiomeyer-io/mcp-server-attestation, Ed25519-signed tool manifests plus runtime attestation citing specific CVEs, pushed 2026-12-23, days before this digest; onicarps/mcpcheck, sihoon-0077/MCPShield, Rinkia/bastionsupply, 9zj5yyz6v2-blip/skillscan) but every one is a brand-new, zero-to-single-digit-star solo project with no adoption signal. The gap is real and unclosed by anything mature.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the target MCP server's own published manifest and signature at connect time via the standard MCP protocol (mature, universal — no new integration needed to reach the server itself), plus, where a publisher has adopted one, a transparency-log entry (Sigstore/cosign-style keyless signing) or a DNS-based identity record. The signing/verification cryptographic primitives (Ed25519, Sigstore/cosign) are mature, existing standards being newly applied to MCP, not something this project has to invent from scratch.

## The Gap

The MCP authorization spec makes authentication optional, and the ecosystem has no standard way for a client to verify that a server is who it claims to be or that its code hasn't been tampered with — a dev.to writeup (via WebSearch synthesis) cites roughly 30 CVEs against MCP servers/clients/infrastructure in a 60-day window, explicitly framed by the Cloud Security Alliance and Microsoft Security blog as "no way to verify a server's identity." Every attempt found is weeks old and effectively unadopted: studiomeyer-io's Ed25519-manifest-signing project was pushed the day before this digest was compiled, at zero stars.

## The Project

A signing-and-verification toolkit, not a policy gateway. On the publisher side: a CLI that signs an MCP server's tool manifest (and, where feasible, its container/binary digest) with an Ed25519 key, optionally anchored to Sigstore's existing OIDC-based keyless-signing transparency log so the identity ties back to a real GitHub org or email rather than a self-issued key nobody can trace. On the client side: a lightweight verifier a host calls at first connect and on every reconnect, checking the signature against the manifest actually being served right now and flagging unsigned servers, signature mismatches, or a manifest that no longer matches what was signed. This is deliberately narrower than this repo's existing `mcp-skill-trust-attestation-layer.md` (a broader allow/warn/block policy gateway that explicitly treats cryptographic signing as unavailable and falls back to heuristics) — this project's whole job is building the missing cryptographic primitive that gateway is waiting for, not another layer of policy around today's weak signals.

Components: the signer CLI, the verifier library (callable from any host or gateway, including the existing trust-gateway idea above it), and a reference transparency-log integration via Sigstore so identity doesn't depend on trusting a single project's own key-distribution channel.

## Tangible Impact

**Population**: Developers and security teams connecting to third-party or public MCP servers they don't operate themselves — the population behind the Cloud Security Alliance's finding of 1,862+ publicly reachable MCP instances and the official registry's 20,000–30,000 listed servers, where today any individual developer has no cryptographic basis for confirming "is this actually the real Stripe MCP server, unmodified, or a typosquat/compromised copy with the same name."
**Mechanism**: Without identity verification, trusting a public MCP server rests entirely on reputation signals (star count, who posted it) that carry no tamper-evidence. A signing-and-verification layer lets a publisher cryptographically bind their real identity to a specific manifest/code digest, and lets any client check that binding automatically and deterministically — catching a typosquat, a supply-chain dependency swap, or silent post-approval tampering that no star count or allowlist can detect by itself.
**Measure**: (1) detection rate of planted attack cases (a cloned server with a matching name but different code, a manifest-only claim that doesn't match the code actually served, an unsigned server) in a red-team test set, against a baseline of zero detection today; (2) number of real, distinct MCP servers adopting the signing scheme within 6 months of release; (3) time-to-revoke-and-propagate when a signing key is compromised, measured against a simulated revocation drill.

## Why Now

A real implementation attempt (studiomeyer-io/mcp-server-attestation) appeared literally days before this digest, and the CVE count against MCP infrastructure is rising fast enough that the Cloud Security Alliance and Microsoft's own security blog are now naming unverifiable server identity as a named top-line risk rather than a hypothetical. This repo's own earlier `mcp-skill-trust-attestation-layer.md` idea explicitly flagged cryptographic signing as the piece it couldn't build on because "cryptographic provenance/signing isn't standardized across MCP yet" — that gap is still open and is exactly what this project fills, with an early-mover window before a funded entrant or the official registry absorbs it.

## Skill Angle

Given a URL, repo, or manifest for a specific MCP server a developer is about to connect to, the skill checks for a signature or transparency-log entry (if the publisher has adopted the scheme), reports whether the identity binding is present and valid, and flags the absence of any cryptographic identity as an explicit risk factor in its one-shot report. This differs from the project by being a point-in-time manual check a developer runs before deciding to connect, rather than the always-on verifier a host calls automatically on every connection.

## MVP Sketch

2–4 weeks, 1–2 people: build the signer CLI (Ed25519 signing of a manifest hash, optional Sigstore keyless-signing integration) and the verifier library first, shipped as a reference implementation against a few of `modelcontextprotocol/servers`' example servers. Experiment: sign 5 real servers, then run 10 planted attack cases (typosquat clone, tampered code behind an unchanged manifest, missing signature) through the verifier and measure true-positive/false-positive detection rates.

## Risks & Open Questions

- There is no standard yet for where in the MCP spec a signature or identity claim should live — this project proposes a convention, which risks fragmenting further if the official spec later adopts a different one.
- studiomeyer-io's existing attempt, or a similarly-positioned new entrant, could mature into the de facto standard before this ships — the same early-crowding risk every brand-new PARTIAL pattern in this niche carries.
- Signing proves identity and tamper-evidence, not server behavior — a legitimately signed server can still be malicious by design or request excessive permissions; this complements, but does not replace, the broader policy-gateway idea (`mcp-skill-trust-attestation-layer.md`).
- Day-one value is limited until a critical mass of publishers actually sign — a verifier with nothing to verify against has little to show a new adopter.
