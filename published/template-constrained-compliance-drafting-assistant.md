# Fill the Gaps: A Template-Constrained Drafting Assistant for Compliance Documents

A teacher sits down to write an Individualized Education Program at 9pm, again, because there was no time during the school day. She opens a generic AI chatbot, pastes in some notes, and asks it to write the IEP. It writes one — confidently, fluently, and in places, convincingly wrong, because it doesn't know what it doesn't know about this student. One district figured out the fix two years ago. Nobody else has it.

## The Gap

EdWeek's reporting on a Mesquite, Texas school district is the clearest evidence this problem has a real solution — and that almost nobody has it. The district built a tool with Panorama Education that "cut IEP drafting from up to three hours to about 45 minutes," and the reason given is specific: "the tool was trained on an IEP template, so it can highlight areas a teacher may have forgotten to fill out, rather than making up information." That's the whole trick. Don't ask an AI to write the document. Ask it to check the document against the template it's legally supposed to follow, and tell you what's missing.

Everyone else is improvising. A Wisconsin special-education teacher, Tim Ranis, got frustrated enough to build his own one-off tool (KAIIT) and now tells other teachers, in Closing the Gap's newsletter, not to ask a generic AI to "write a complete IEP" — because "you will lose specificity." That's a practitioner independently re-deriving the same lesson Mesquite already learned, with no shared tool to point to. Meanwhile CDT's own survey data shows the problem is getting bigger, not smaller: 57% of special-education teachers used generic AI for IEPs in 2024-25, up from 39% the year before. Mass informal adoption of exactly the tool that doesn't know when to stay quiet, while the one documented fix sits locked inside a single district's custom build.

And the category has a documented failure mode on the other side, too. Georgetown's own research flags a competing product, Playground IEP's CoPilot, for failing this exact constraint — generating content even when required inputs are missing. That's not a hypothetical risk. It's the thing that happens when you don't build the "flag it, don't fabricate it" constraint in from the start.

## The Project

The idea is a Claude Code skill — deliberately not a platform, not a new IEP system, not anything that touches a district's existing special-education software. It takes two things a teacher already has: the template field structure for their district's IEP (or a related compliance document — a 504 plan, a behavior intervention plan), pasted once and reused across every student afterward, and the in-progress draft for one student, de-identified per district policy before it's pasted anywhere.

From there it does exactly what Mesquite's tool does and nothing more. It compares the draft against the required fields and tells the teacher precisely what's missing — not "this section seems incomplete" but "Present Levels of Performance for Reading is blank — needs current assessment data." Vague-but-technically-filled answers get flagged for a human to judge, rather than silently waved through as complete. And it never invents required substantive content on its own initiative. Only if the teacher explicitly asks does it suggest draft language, and even then it's labeled clearly as a suggestion the teacher has to verify and edit before it goes anywhere near the actual record. The novel pattern — template-constrained gap-flagging instead of free-text generation — is the entire product, not a feature bolted onto something bigger.

## Tangible Impact

**Population**: the roughly 500,000 U.S. special-education teachers (BLS estimate) who collectively complete IEPs for the ~7.3 million U.S. students with an active IEP (NCES, 2023-24) — 57% of whom CDT's 2025-26 survey found already using generic AI tools for this task, with no constrained-drafting alternative available outside Mesquite's single custom district build.
**Mechanism**: Mesquite's district-specific tool cut IEP drafting from up to three hours to about 45 minutes precisely because it was constrained to flag missing template fields rather than freely generate content; teachers using generic chatbots instead risk losing specificity (per KAIIT's creator's own warning) or getting fabricated content for blank fields (per Georgetown's flagged CoPilot failure). A generalized, district-agnostic version of the Mesquite pattern lets any teacher get comparable time savings without district procurement or a custom build, and without the legal exposure of AI-fabricated required content.
**Measure**: (1) time to complete a draft IEP using the skill vs. the teacher's prior unassisted or generic-AI-assisted baseline, benchmarked against EdWeek's 3hr-to-45min comparator; (2) precision/recall of correctly flagged missing/incomplete fields against a human compliance reviewer's independent check on a held-out set of anonymized real IEP drafts; (3) rate of fabricated/invented content on fields the teacher left blank — a guardrail metric that must stay at zero, the exact failure mode Georgetown flagged in a competing product.

## Try It

There's no companion `skills/` build for this idea yet — it's tagged for a Skill format but hasn't gone through skill synthesis. Once it has, this section will point to it and explain how to drop it straight into a Claude Code setup, or paste its README into any AI chat tool. For now, the idea file itself (linked above) lays out the trigger, inputs, and procedure in enough detail to prompt an AI tool manually: hand it your district's required-field checklist once, then your current draft, and ask it to flag what's missing without inventing anything for the blanks.

Worth noting up front, because the idea file is explicit about it and this isn't a caveat to bury: compliance templates vary by state and district, so anything beyond a single-template pilot needs either a template-upload mechanism or per-state template packs — real added scope, not a detail. And there's a real risk this slides toward solved if more districts license Panorama or something like it broadly; that's worth rechecking before anyone commits to building this.

---

Surfaced from `research/2026-12-14-applied-ai-for-underserved-domains-2nd.md`, pattern `P3`.
