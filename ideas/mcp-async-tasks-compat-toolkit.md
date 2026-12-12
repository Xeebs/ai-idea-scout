# Task Bridge: A Compat Layer Bringing the MCP Spec's Async "Tasks" Feature to Clients That Haven't Implemented It Yet

- **Status**: PROPOSED
- **Date**: 2026-12-12
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-12-tool-use-mcp-ecosystem.md · P8
- **Maturity verdict**: PARTIAL — the official MCP spec gained a "Tasks" call-now/fetch-later feature in its 2025-11-25 revision, plus existing progress-token notifications, and vendors (Hookdeck, Upstash, AWS Bedrock AgentCore gateway) already publish guides/products for async/webhook MCP patterns. But this is very recent spec surface with unclear SDK/client adoption depth across the long tail of MCP clients, and the one concrete builder response found (`callhome`, a zero-auth Show HN project) remains a single-author stopgap, not a hardened, spec-aligned solution a server author can just plug in.
- **Format**: BOTH
- **Data Sources**: CONNECTED — operates directly on the live MCP JSON-RPC transport between server and client (the protocol layer itself, which every MCP server and client already implements) to detect client capability and route Tasks-native versus fallback behavior; no manual paste required. Skill variant: MANUAL — the user pastes their existing ad hoc callback/polling implementation or describes the long-running operation for a one-off migration review.

## The Gap

A builder shipped `callhome` (Hacker News, "Show HN: Callhome – Open-source, zero-auth MCP callback server in Go," 2026-12-08, 8pts/2cmt) specifically to patch a gap in how MCP handles progress/completion callbacks for slow operations — explicitly zero-auth, a stated shortcut rather than a hardened fix. Contrary to the original framing, the official spec did gain a real "Tasks" feature four months ago, but SDK and client adoption of it remains shallow and uneven, so a server author who wants to use the spec-aligned mechanism today can't assume any given connected client actually understands it yet — leaving ad hoc, insecure callback servers as the only thing that reliably works across the real client landscape right now.

## The Project

A server-side compat/polyfill layer for long-running MCP tool calls. When a client connects, it detects whether that client natively supports the spec's Tasks primitives; if so, it uses them directly. If not, it transparently falls back to a hardened notification mechanism — authenticated (not zero-auth like `callhome`), rate-limited, and TTL-bounded — so a server author gets consistent, spec-aligned async behavior today without betting the whole feature on client-side adoption timing, and without reintroducing the security shortcuts the one existing community attempt took.

Components: a client-capability detector (probing for Tasks support at connection time), a Tasks-native pass-through path, a hardened fallback notifier (signed tokens, expiring callback URLs, rate limits), and a unified server-side API so the tool author writes one "notify on completion" call regardless of which path actually fires.

## Tangible Impact

**Population**: MCP server authors building tools whose real-world completion time exceeds a typical client's request timeout — video rendering, deep research, large batch jobs, the exact shape of the `callhome` use case — who today either silently violate the implicit synchronous call-and-wait assumption most clients make, or duct-tape a standalone, often insecure, callback listener themselves. By extension, the end users of agents built on those tools, who currently experience either a hung UI during a long operation or exposure to a weak, unauthenticated notification channel.
**Mechanism**: Without this, a server author faces a binary choice — block past the client's patience, or build their own ad hoc callback infrastructure with whatever security corners get cut under time pressure (as `callhome`'s own zero-auth framing admits). The compat layer collapses that choice into "call one API," automatically getting the spec-aligned behavior where the client supports it and a genuinely hardened fallback where it doesn't, so no server author has to choose between shipping and being secure.
**Measure**: (1) Number of distinct real MCP clients (Claude Code, Claude Desktop, Cursor, and others) the compat layer successfully delivers async task completion to, against a documented baseline of unclear/shallow native Tasks support across the client landscape today. (2) A scripted unauthorized-callback-injection test that succeeds against a `callhome`-style ad hoc zero-auth server but fails against the compat layer's hardened fallback. (3) Developer-hours to wire a genuinely long-running tool call through the compat layer versus hand-building a bespoke callback server from scratch, benchmarked against `callhome`'s own build effort.

## Why Now

The Tasks spec revision is only about a month old at the time of this digest, which means the adoption window — where a compat layer can meaningfully bridge the gap between "spec exists" and "every client implements it" — is open right now; waiting even a few months risks either the gap closing naturally as clients catch up (shrinking the project's value) or more ad hoc insecure callback servers like `callhome` becoming the de facto norm before anything hardened exists.

## Skill Angle

Given a description of a long-running tool call's requirements (expected duration, what "done" looks like, current implementation if any — including existing ad hoc callback/polling code), the skill recommends the Tasks-spec-aligned migration path: whether the operation qualifies for native Tasks support, what the fallback notification contract should look like if targeting clients that don't support it yet, and specific security gaps to close if migrating from something like a zero-auth callback server. This is a one-time migration-planning review, distinct from the project's always-on, protocol-level compat layer that actually serves live traffic.

## MVP Sketch

3–4 weeks, 1–2 people: implement the client-capability detector and the Tasks-native pass-through path first (validating against whichever current client has documented Tasks support), then build the hardened fallback notifier (signed, expiring, rate-limited) as the second milestone. Experiment: reproduce `callhome`'s own use case (a long-running job needing async completion notification) through the compat layer against both a Tasks-supporting and a non-supporting client, and run the unauthorized-callback-injection test against both the fallback path and a reconstructed `callhome`-style baseline to confirm the security improvement is real, not just claimed.

## Risks & Open Questions

- If major MCP clients adopt native Tasks support quickly over the next few months, the compat layer's fallback half becomes unnecessary and its value narrows to a thin convenience wrapper — this needs re-checking against the client landscape before committing significant build time.
- Detecting client capability reliably (rather than assuming or hardcoding per-client behavior) may require protocol-level negotiation the current spec doesn't fully standardize yet, risking a brittle detector that needs frequent updates as clients change.
- A single Show HN project (`callhome`) with single-digit engagement is thin evidence that this specific pain point is widely felt beyond one builder — worth validating against a broader sample of long-running-tool-call use cases before assuming strong demand.
- "Hardened fallback" still means running a notification endpoint exposed to the internet — even with auth and rate limits, this reintroduces some of the operational security surface the spec-native path is meant to avoid entirely, and that tradeoff needs to be explicit to adopters, not hidden behind the "hardened" label.
