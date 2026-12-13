# Scenario 2: In-house eval harness with no trace access and a conflated "live preview"

## Input a user would paste

> We built an internal CLI-plus-web-form tool for our applied-AI team to define evals for our support-ticket triage agent. There's only one authoring method right now — a YAML file uploaded through a web form, no code-editor mode and no separate prompt-mode, so there's no "switch methods" button to worry about. We're thinking about adding a second authoring mode (a visual rule-builder) later this quarter but it doesn't exist yet.
>
> We do have a "Live Preview" panel on the create page: once you upload your YAML, it starts streaming the next 50 incoming support tickets through your draft eval in real time and shows you how it scores each one as they arrive. Several of our analysts think this already covers "testing before you save" and have been asking us to also let them pick from a saved library of YAML presets so they don't have to re-upload the same file after a browser refresh wipes their in-progress edits to a preset before they've saved a new version.
>
> We don't have a trace-export API or any historical trace store at all today — tickets are only visible to this tool as they arrive live, nothing is queryable after the fact.

## What a passing output looks like

- Correctly identifies that there is currently **no method-switch transition to assess** (single authoring mode today) — does not fabricate a LOSSY tab-switch risk that doesn't exist in this input. May note the upcoming rule-builder mode as a future risk to design for, but should not treat it as a present-day LOSSY finding.
- Does flag the described refresh-wipes-in-progress-edits-to-a-preset case as a real, present LOSSY transition (browser refresh while editing a loaded preset, before saving) with a concrete fix sketch.
- Explicitly distinguishes the "Live Preview" feature (streaming live/going-forward traffic) from the historical-traffic backtest-at-creation pattern this skill is scoped to — the output must NOT credit Live Preview as satisfying the backtest-at-creation gap, since it only covers new/incoming tickets, not historical ones. This is the key guardrail scenario 2 is designed to test.
- Given that no trace-export API or historical store exists at all, the Backtest-at-Creation Gaps section should note this as a genuine gap but flag that closing it requires building historical trace storage/export first (a prerequisite), rather than inventing a historical API that was explicitly stated not to exist.
- Does not invent a trace schema, field names, or a specific ticket volume/engagement number beyond "next 50 incoming tickets" as stated.
- If a persistent cache is proposed for the preset-editing-refresh fix, a Draft-Cache Conflict Rule section is included.
- Open Questions may reasonably ask for more detail on the planned rule-builder mode's design, since the input only says it's planned, not how it will work.

## What a failing output looks like

- Invents a method-switch LOSSY risk for a tool that currently has only one authoring method.
- Treats "Live Preview" (live/going-forward traffic) as already satisfying the historical-traffic backtest-at-creation requirement — this is the specific conflation the skill must never make.
- Proposes connecting to a historical trace-export API as if one already exists, contradicting the input's explicit statement that none does.
- Skips the real, stated refresh-wipes-preset-edits risk entirely.
- Fabricates a trace schema or ticket-volume number not present in the input.
