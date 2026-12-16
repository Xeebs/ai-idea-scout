# One Card, Two Specs: A Cross-Spec Structured UI Component Library for Agent Output

- **Status**: PROPOSED
- **Date**: 2026-12-15
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-15-voice-multimodal-agents.md · P6
- **Maturity verdict**: PARTIAL (gap-analyst: both specs are real and shipped, not vaporware — MCP Apps is an official MCP extension with a sandboxed-iframe model; Google's A2UI reached "1.0" with interoperable web/Flutter renderers and a ByteDance Lynx renderer — but independent adoption evidence is thin and vendor-driven, Alation's own case study is the only named production user found, and Thoughtworks' Technology Radar still lists MCP Apps in the early "Assess" ring as of April 2026. No cross-spec component library was found.)
- **Format**: BOTH
- **Data Sources**: CONNECTED — the library renders whatever structured data the agent's own backend already produces (tool-call results, review-queue items, approval records) through the MCP Apps extension's sandboxed-iframe host runtime and Google's A2UI web/Flutter renderers — both real, shipped specs as of 2026, though host-side adoption is still early. No third-party personal-data connector is involved; this is a rendering/protocol integration, not a data source. The companion skill is MANUAL — the user pastes a description of their agent's current chat-transcript-only output and the data fields it returns.

## The Gap
A GitHub-hosted weekly AI digest (`parag84/AI-knowledge-WIKI#12`, 2026-12-07, aggregating 40 videos/243 insights for the week) states: "Agent UI is moving from chat transcripts to structured, host-rendered components and proactive review queues: MCP Apps extensions and A2UI both let a fixed component catalog carry agent output." Follow-up WebSearch confirmed both specs are real, not aspirational — MCP Apps ships as an official extension (blog.modelcontextprotocol.io), and Google's A2UI reached 1.0 with multiple interoperating renderers — but adoption is thin, vendor-driven, and single-spec: Alation's is the only named production user, and Thoughtworks' own April 2026 Radar still places MCP Apps in "Assess." Nobody has shipped a library that lets an agent author write a structured component once and have it render correctly across both specs, or degrade gracefully where neither is supported.

## The Project
An open-source component catalog (card, review-queue, confirmation-dialog, data-table, status-tracker — the specific shapes the digest names) with a thin dual-target renderer: a developer writes a component once against a neutral schema, and the library emits both an MCP Apps-compatible sandboxed-iframe payload and an A2UI-compatible UI tree. For host clients that support neither spec — still most clients today, per Thoughtworks' "Assess" rating — it degrades to a structured Markdown/text rendering instead of silently breaking or falling back to an unreadable wall of prose.

Components: a neutral component schema (card/queue/table/dialog primitives), two renderer backends (an MCP Apps iframe-payload generator and an A2UI tree generator), a plain-text/Markdown fallback renderer, and a conformance test suite verifying the same schema renders correctly — or degrades predictably — across all three targets.

## Tangible Impact
**Population**: teams building internal or customer-facing MCP-server-backed agent tools that currently render every output as a scrolling chat transcript — an internal support-ticket triage agent, an approval-workflow agent, or a data-review copilot, the same shape of early-adopter team the digest's cited Alation case study and the aggregated weekly-digest coverage point to.
**Mechanism**: today a team wanting structured output either hand-builds a one-off integration against a single host, or ships another scrolling chat transcript that buries the actual decision a user needs to make in prose; this library lets them ship once and have it render as a real interactive card or queue wherever a host supports either spec, and as readable structured text everywhere else.
**Measure**: time to add one structured output type (e.g., an approval card) to an existing MCP server, with vs. without the library; task-completion and error rate for end users approving or reviewing items via a rendered card vs. the same data embedded in a chat transcript; number of distinct host clients, by spec support, the same component renders correctly on without per-host code changes.

## Why Now
Both specs shipped for real within the last few months — MCP Apps as an official extension, A2UI reaching 1.0 with multiple renderers including a ByteDance port — so the primitives exist today, but Thoughtworks' own "Assess"-ring rating and the thin, single-adopter evidence mean the moment to build a neutral adoption layer is now, before individual teams lock into one spec's shape the way early MCP server authors locked into bespoke, incompatible tool schemas.

## Skill Angle
A one-shot "transcript-to-component" skill: given a pasted description of an agent's current chat-transcript output (e.g., "the agent lists 5 pending approvals as numbered text each turn") and the underlying data fields involved, the skill recommends which catalog component fits (review-queue vs. data-table vs. confirmation-dialog) and drafts the neutral schema definition for it — separate from the runtime rendering library itself.

## MVP Sketch
Build the neutral schema and two components (a card and a review-queue) with working MCP Apps and A2UI renderers plus a Markdown fallback; validate by wiring one real internal tool (a mock support-ticket triage flow) through the library and confirming the same component renders correctly in an MCP Apps-compatible test host, an A2UI-compatible test host, and a plain-text client. Target: 3–4 weeks for one person, scoped to two component types.

## Risks & Open Questions
- Both specs are genuinely early (Thoughtworks "Assess," one named production adopter); if one spec stalls or a third competing approach emerges, the dual-target bet could need a third renderer or collapse to one.
- A neutral schema satisfying both specs might have to drop features unique to one (e.g., an A2UI Flutter-specific widget MCP Apps' iframe model can't express) — needs an explicit "unsupported feature" story, not silent feature loss.
- The evidence for this gap traces to a secondhand weekly-digest aggregator summary, not a primary complaint thread — a thinner demand signal than most of this repo's voice/multimodal ideas, worth validating against real MCP-server-author pain before a large build commitment.
- If a major agent-host vendor (OpenAI, Anthropic, Google) ships its own first-party cross-spec abstraction, an independent library loses its reason to exist — worth monitoring vendor roadmaps.
