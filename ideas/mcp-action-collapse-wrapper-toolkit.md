# Dispatch Kit: A Reusable SDK Helper for Collapsing Many API Actions Behind Few MCP Tools

- **Status**: EXPLORING
- **Date**: 2026-12-12
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-12-tool-use-mcp-ecosystem.md · P4
- **Maturity verdict**: PARTIAL — the pattern is real and recurring (LinkedIn MCP server collapsing 190 actions behind 3 tools; Amplitude consolidating 9 cohort tools into 1 action-routed tool; Storyblok's search/describe/execute dispatcher; a dev.to post collapsing 76 tools into 12), but every instance is a bespoke, one-off reimplementation. No shared SDK helper, codegen library, or official MCP guidance for doing this exists in `modelcontextprotocol/servers` or elsewhere.
- **Format**: BOTH
- **Data Sources**: MANUAL — the user uploads or pastes the target API's OpenAPI/Swagger spec (or a list of the existing granular MCP tool definitions they want consolidated). Each target API is different, so there's no single named connector to read from by default; an optional CONNECTED enhancement can fetch a published OpenAPI spec directly from a URL the user supplies, when the target API publishes one at a stable endpoint.

## The Gap

Builders are manually collapsing dozens-to-hundreds of underlying API actions behind a small number of MCP tool entries (one tool, multiple "operation" arguments) specifically to fight the tool-count degradation that ambiguous, overlapping tool catalogs cause once a context holds more than ~20 tools. Hacker News' "Show HN: A LinkedIn MCP server that puts 190 actions behind three tools" is the headline example, but Amplitude's engineering blog, Storyblok's documented search/describe/execute dispatcher pattern, and an independent dev.to post collapsing 76 tools into 12 confirm this is a recurring, validated need — yet every one of these is a from-scratch reimplementation. No shared library or official SDK guidance exists for the action-routing/dispatch pattern itself.

## The Project

A code-generation SDK helper that takes an API's OpenAPI spec (or an existing list of granular MCP tool definitions) and automatically emits a small number of consolidated, action-routed MCP tools: one dispatcher tool per logical resource group, with a structured `operation` argument, per-action JSON-schema validation drawn from the source spec, consistent naming conventions, and tool descriptions written to disambiguate sibling operations (directly answering the sibling-description-collapse failure mode this topic's sister pattern, P1, already has a maintained competing idea for — this project assumes well-written per-action descriptions as an input, not something it generates itself). The output is a ready-to-deploy server scaffold a team can extend, not a black-box runtime dependency.

Components: an OpenAPI/tool-list parser, the action-grouping heuristic (clustering related operations into one dispatcher by resource/verb similarity), the codegen templates (Node and Python), and a validation step that confirms the generated dispatcher's combined schema round-trips correctly against the source spec.

## Tangible Impact

**Population**: Solo and small-team developers publishing MCP wrappers around APIs with 50+ distinct operations — the exact shape of the four independently-documented cases in this cycle's evidence (LinkedIn, Amplitude, Storyblok, and the dev.to 76-to-12 case) — who today each spend real engineering time re-deriving the identical dispatcher pattern from a blank file.
**Mechanism**: Without shared tooling, every team re-invents the same action-routing scheme, naming convention, and per-action validation logic independently, with no guarantee two independently-built dispatchers behave consistently or are equally model-friendly. A codegen helper collapses "design and hand-build a dispatcher" into "point the tool at your API spec," cutting implementation time and producing a more consistent, tool-selection-friendly result than four separate bespoke reimplementations.
**Measure**: (1) Developer-hours to go from a 50+-operation API to a working action-routed MCP server using the helper, benchmarked against reproducing the Amplitude (9→1) and Storyblok dispatcher cases from scratch. (2) Downstream agent tool-selection accuracy on a fixed task set calling the few consolidated tools (via the helper) versus the original many-tool baseline, using the AWS ML blog's cited ~20-tool degradation threshold as the comparison point. (3) Adoption — number of independent MCP servers built with the helper within 6 months, against a documented baseline of zero shared tooling found in this search.

## Why Now

Four independent teams built the identical pattern by hand within the same research window, which is exactly the signal the pipeline's methodology treats as validated demand without a shared solution — and MCP's own tool-count degradation problem (documented by AWS and the DEV Community roundup) makes this pattern more urgent every month as more large-API wrappers get published to the registry.

## Skill Angle

Given an API's OpenAPI spec (or a list of its existing granular operations), the skill drafts a proposed action-routed tool design: which operations group into which dispatcher tool, a suggested `operation` enum and per-action argument schema, and flagged ambiguity risks (operations whose names or parameters are similar enough to confuse a model's routing). This is a one-shot design task usable by a developer who wants the consolidation plan before committing to generating or hand-writing any code — distinct from the project, which actually emits the deployable server scaffold.

## MVP Sketch

3–4 weeks, 1–2 people: build the OpenAPI parser and the Node codegen template first, validated against one real target spec (e.g., a public SaaS API with 50+ endpoints). Experiment: reproduce the Amplitude-style 9-tools-to-1 or Storyblok-style dispatcher consolidation using the helper, and measure both the generation time and whether the resulting tool catalog passes a basic agent tool-selection test (a fixed set of natural-language task prompts, checking the model picks the right action/arguments) at a rate comparable to the hand-built reference implementations.

## Risks & Open Questions

- The action-grouping heuristic is the hard, judgment-heavy part — an automated clustering of 190 LinkedIn-style actions into exactly 3 sensible dispatchers may not generalize cleanly across arbitrarily different APIs without manual override.
- If the official MCP SDK ships its own action-routing helper or convention, this project's value narrows to being an early, differently-opinionated alternative rather than filling an open gap.
- A generated dispatcher is only as good as the source OpenAPI spec's quality — poorly documented or inconsistent specs will produce poorly-disambiguated tool descriptions, inheriting rather than solving the description-quality problem this pattern sits adjacent to.
- Four documented cases is real but thin evidence for the specific clustering heuristic; broader validation against more API shapes is needed before claiming the heuristic generalizes well.
