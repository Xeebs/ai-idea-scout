# Dispatch Kit: A Reusable SDK Helper for Collapsing Many API Actions Behind Few MCP Tools

Four different teams, working independently over the same 30-day window, solved the exact same problem by hand. None of them knew about the others. None of them had to — because the fix each one built was, in every case, a bespoke, from-scratch reimplementation of the same pattern: take a sprawling API and collapse it behind a handful of dispatcher-style tools before handing it to an AI agent. That's not four different solutions converging on one idea. That's one idea with zero shared tooling, reinvented four times.

## The Gap

The trigger is a now well-documented failure mode: once an agent's context holds more than roughly 20 tools, its ability to pick the right one degrades — AWS's Machine Learning blog traces this directly to descriptions that don't disambiguate sibling operations. For an MCP server wrapping an API with 50, 100, or 200 distinct operations, that's not an edge case, it's the default state. So builders are manually collapsing dozens-to-hundreds of underlying API actions behind a small number of MCP tool entries — one tool, many "operation" arguments — specifically to route around that degradation.

The evidence for how common this has become is concrete and traceable to a single research pass: Hacker News' "Show HN: A LinkedIn MCP server that puts 190 actions behind three tools" is the headline case. Amplitude's engineering blog independently describes consolidating 9 cohort tools into 1 action-routed tool. Storyblok documents its own search/describe/execute dispatcher pattern. An independent dev.to post walks through collapsing 76 tools into 12. Four unrelated teams, same architecture, same reasoning, none of them citing a shared library because there isn't one. A search of `modelcontextprotocol/servers` and the wider ecosystem turned up no shared SDK helper, no codegen library, and no official MCP guidance for the action-routing/dispatch pattern itself — just four instances of the same wheel, reinvented.

## The Project

Dispatch Kit is a code-generation helper that takes an API's OpenAPI spec — or an existing list of granular MCP tool definitions — and automatically emits a small number of consolidated, action-routed MCP tools. One dispatcher tool per logical resource group. A structured `operation` argument. Per-action JSON-schema validation drawn straight from the source spec. Consistent naming conventions. Tool descriptions written to disambiguate sibling operations, which is worth being precise about: this project assumes well-written per-action descriptions as an *input*, not something it generates — that sibling-description-quality problem is already the subject of a separate, maintained idea in this pipeline. Dispatch Kit's job is purely the architecture of collapsing many actions into few tools; it leans on good descriptions, it doesn't write them.

The output is a ready-to-deploy server scaffold a team extends, not a black-box runtime dependency they're stuck depending on forever. Under the hood: an OpenAPI/tool-list parser, an action-grouping heuristic that clusters related operations into one dispatcher by resource and verb similarity, codegen templates for both Node and Python, and a validation step confirming the generated dispatcher's combined schema round-trips correctly against the source spec.

## Tangible Impact

**Population**: Solo and small-team developers publishing MCP wrappers around APIs with 50+ distinct operations — the exact shape of the four independently-documented cases in this cycle's evidence (LinkedIn, Amplitude, Storyblok, and the dev.to 76-to-12 case) — who today each spend real engineering time re-deriving the identical dispatcher pattern from a blank file.
**Mechanism**: Without shared tooling, every team re-invents the same action-routing scheme, naming convention, and per-action validation logic independently, with no guarantee two independently-built dispatchers behave consistently or are equally model-friendly. A codegen helper collapses "design and hand-build a dispatcher" into "point the tool at your API spec," cutting implementation time and producing a more consistent, tool-selection-friendly result than four separate bespoke reimplementations.
**Measure**: (1) Developer-hours to go from a 50+-operation API to a working action-routed MCP server using the helper, benchmarked against reproducing the Amplitude (9→1) and Storyblok dispatcher cases from scratch. (2) Downstream agent tool-selection accuracy on a fixed task set calling the few consolidated tools (via the helper) versus the original many-tool baseline, using the AWS ML blog's cited ~20-tool degradation threshold as the comparison point. (3) Adoption — number of independent MCP servers built with the helper within 6 months, against a documented baseline of zero shared tooling found in this search.

## Try It

No companion skill has been built for this idea yet — it's tagged `Format: BOTH` in the idea file, meaning a design-aid skill (take an API's operation list and draft the proposed dispatcher groupings, operation enum, and ambiguity flags, without generating deployable code) is planned but not yet synthesized. Check back in `skills/mcp-action-collapse-wrapper-toolkit/` once it exists; when it does, the intended usage is either pasting its README into any AI chat tool for a one-off design pass, or dropping the whole folder into `~/.claude/skills/` for repeated use inside Claude Code.

## A reason for caution

This isn't risk-free territory. The action-grouping heuristic — clustering 190 LinkedIn-style actions into exactly 3 sensible dispatchers — is the genuinely hard, judgment-heavy part of this project, and an automated version may not generalize cleanly across arbitrarily different APIs without manual override. And if the official MCP SDK ships its own action-routing convention before this ships, the project's value narrows to being an early, differently-opinionated alternative rather than filling an open gap — worth watching, not ignoring.

Surfaced from `research/2026-12-12-tool-use-mcp-ecosystem.md`, pattern `P4`.
