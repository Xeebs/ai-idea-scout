# SNAP/Medicaid Co-Pilot: An Applicant-Controlled Benefits Navigator

A California pilot of an AI tool that helps caseworkers process SNAP applications reportedly cut processing time 73%. That's a real win — for the agency. The person on the other end of that same process, the one actually filling out the form, still gets a dense notice, a confusing checklist, and nobody to explain either one to them. Every AI benefits tool anyone has shipped so far points the same direction: at the caseworker's desk, not the applicant's kitchen table.

## The Gap

Every notable AI benefits tool found during research points the same direction: at the agency, not the applicant. Nava Labs built a "Form-Filling Assistant" and a "Caseworker Empowerment Toolkit." Code for America and Anthropic built an MCP-based "SNAP Policy Navigator" that gives caseworkers real-time access to verified federal, state, and county SNAP guidance. Pyx Health built a Medicaid/SNAP navigator aimed at compliance outreach. All three are caseworker- or agency-facing. The one applicant-facing bot that turned up, SNAP Screener, only answers pre-application eligibility questions — it doesn't help anyone fill out a form or make sense of a notice they've already received.

Nava's own numbers make the asymmetry concrete: a 73% reduction in application-processing time in a California pilot, a genuinely large improvement, and it flows entirely to agency staff. Propel has documented one-off experiments where general-purpose agents like ChatGPT Agent and Claude were able to start a SNAP application on someone's behalf in California and Florida — proof the underlying capability works — but nobody has turned that into a maintained, dedicated product an applicant can actually rely on. The caseworker-side pilots already prove the hard part (LLM-based document understanding and guided form-fill) works well enough for government deployment. The applicant-facing half of the exact same workflow is sitting untouched.

## The Project

The core idea: an applicant uploads whatever they're holding — a notice, a denial letter, a blank application — and answers a short set of plain-language questions about their situation. The tool explains what the notice actually means and what's being asked of them, pre-fills the application from their answers, flags the documentation likely to be requested (pay stubs, ID, a lease), and drafts whatever response or appeal letter the situation calls for, written in the applicant's own words rather than boilerplate legalese.

Because SNAP and Medicaid rules vary significantly state to state, the system runs on state-specific rule packs that drive what gets flagged and when. A deadline tracker sits underneath the whole thing, watching multiple pending actions at once — a recertification due here, a verification request due there, an appeal window closing somewhere else — because the single most common way people lose benefits they're actually eligible for isn't a bad case, it's a missed 10-day window they never understood they were on.

## Tangible Impact

**Population**: The ~42 million people receiving SNAP and ~79 million Medicaid enrollees nationally (USDA/CMS program data) who must personally interpret notices and complete applications, most without an advocate or caseworker relationship — disproportionately low-income households, non-native English speakers, and people with limited reading time due to multiple jobs or caregiving.

**Mechanism**: Plain-language notice translation and guided form completion reduce the two most common failure points applicants hit alone — not understanding what a notice requires, and missing a procedural deadline because the requirement wasn't clear — both of which can trigger a procedural termination unrelated to actual eligibility.

**Measure**: (1) completion rate of started applications/recertifications among pilot users vs. a baseline cohort; (2) rate of procedural (non-eligibility) denials or terminations among users vs. agency-reported baseline rates; (3) median time from receiving a notice to submitting a compliant response.

## Try It

A companion Claude Code skill already exists: [`skills/applicant-facing-benefits-navigator/`](../skills/applicant-facing-benefits-navigator/) — the "Notice Explainer & Response Drafter." Per its `SKILL.md`: *"Explains a confusing SNAP/Medicaid (or similar means-tested benefits) notice in plain language, lists exactly what's required and by when, and drafts a response or appeal letter. Use when someone has received a benefits notice, denial, reduction, or recertification/verification request they don't fully understand and needs to know what to do next."*

It's deliberately scoped to the single-document version of the problem — one notice in, one explanation and (if warranted) one drafted letter out — not the full multi-deadline tracker described above, which needs persistent state a one-shot skill doesn't carry.

To use it: paste the full README into any AI chat tool (Claude, ChatGPT, etc.) along with the text of your notice, your state and program, and a few sentences on your situation. If you use Claude Code, drop the `skills/applicant-facing-benefits-navigator/` folder into `~/.claude/skills/` and it will trigger automatically the next time you mention a confusing benefits notice.

Worth noting before you rely on it for anything high-stakes: it's built to never invent a deadline, fact, or requirement the notice itself didn't state, and it explicitly declines to draft an appeal letter for a notice that's just a plain approval. It also carries a standing disclaimer — this explains a notice and drafts a response, it is not legal advice, and anything with real consequences (fraud flags, loss of benefits) deserves a second look from a caseworker or legal aid before you act on it.

That last caveat matters beyond liability-speak: a well-resourced incumbent like Code for America or Propel could extend their existing caseworker-side tooling to applicants directly, and if they do, they'd likely close this gap faster than an independent effort could. The gap exists today — it may not stay open indefinitely.

---

Surfaced from `research/2026-11-13-applied-ai-underserved-domains-5th.md`, pattern `P1`.
