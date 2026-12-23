# Notice Check: A Defect-Flagging and Mandatory-Routing Assistant for Self-Represented Tenants Facing Eviction

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-23-applied-ai-for-underserved-domains.md · P7
- **Maturity verdict**: PARTIAL (gap-analyst: Stanford Law/Justice Innovation's own Summer 2026 scoping report explored exactly this and states "tools are not ready for immediate, public-facing deployment"; Colorado's Legal Technology Advisory Committee requires mandatory routing to human legal aid for any such tool; no deployed implementation combining notice-defect-flagging with drafted-response-plus-mandatory-routing was found — nearest adjacent products (Alaska's AVA for probate, Bay Area Legal Services' "Bailey B.") are narrower and don't do defect-flagging)
- **Format**: BOTH
- **Data Sources**: MANUAL — the tenant pastes or photographs the actual eviction/notice-to-quit document they received (OCR'd if a photo) plus their state and county. No mature live API exists for this (confirmed by search — LawHelp.org, the Legal Services Corporation, and 211.org all expose only human-facing zip-code search, not a developer API); the legal-aid-office routing step is powered by a maintained static directory built from LawHelp.org's and LSC's own public statewide-site listings, not a live connector, and that directory's freshness is itself a named risk below.

## The Gap

Stanford Law's Justice Innovation program directly scoped "whether AI could flag defects in an eviction notice and help draft an Eviction Answer form" in a Summer 2026 report and concluded plainly that such tools are "not ready for immediate, public-facing deployment." Colorado's Legal Technology Advisory Committee separately mandated (Feb 2026) that any such tool must "affirmatively route to legal aid, court self-help centers, or other human resources rather than simply disclaiming liability" — a requirement written specifically because disclosure-only disclaimers fail the low-literacy, multilingual tenants who most need this help. WebSearch confirmed real, resourced activity (a related Stanford/LA Superior Court staff-facing pilot, Gates-funded legal-aid-staff co-pilots) but nothing matching the specific combination this gap describes: a tenant-facing tool that reads the notice *they* received, flags concrete legal defects in it, drafts the jurisdiction's standard response form, and is structurally required to route to a human before the tenant relies on it.

## The Project

A tenant uploads or pastes the eviction/notice-to-quit they received and selects their state and county. The tool runs the notice against a jurisdiction-specific defect ruleset (cure-period length, required statutory language, service-method claims, amount-demanded arithmetic) and surfaces each potential defect as "possible issue — confirm with legal aid," citing the specific statute, never as a legal conclusion. It then pre-fills the jurisdiction's standard Answer form (e.g. California's UD-105) with the flagged defects as draft response language. Before the tenant can download or file anything, the tool displays the correct local legal-aid office and court self-help center for their county (from the maintained static directory) and requires an explicit acknowledgment click — the mandatory-routing requirement Colorado's committee specified, enforced structurally rather than left as a footer disclaimer. The defect ruleset itself, not a general chatbot, is the centerpiece: a maintained, jurisdiction-by-jurisdiction table of what makes an eviction notice legally defective, built once and reused across every tenant in that state instead of re-derived per query.

## Tangible Impact

**Population**: Self-represented tenants facing eviction in the U.S. — roughly 3.6 million eviction cases are filed annually (Eviction Lab, Princeton), and national civil-justice-gap research finds tenants go unrepresented in the large majority of these cases while landlords are represented in most of them, meaning millions of tenants per year receive and must respond to a notice with no lawyer reading it for them.
**Mechanism**: Many default judgments happen not because the tenant has no defense but because they don't understand the notice or miss the short (often 3-5 day) response window while trying to figure out what to do. A tool that immediately tells them "this notice may be defective, here is specifically why, and here is the legal aid office that can confirm it today" compresses the gap between "received a confusing document" and "took an informed action" from potentially the full response window down to the time it takes to run the tool and make one phone call.
**Measure**: (1) rate at which flagged "possible defects" are confirmed as real, actionable defects by a legal-aid reviewer in a pilot (precision of the ruleset); (2) share of tool users who contact the displayed legal-aid office or self-help center (click/call-through on the mandatory routing step, vs. the near-zero baseline rate at which tenants self-initiate contact today per Stanford's own cited access-gap framing); (3) among a pilot cohort, the share who file a timely Answer at all, compared to the national default-judgment baseline these programs are trying to move.

## Why Now

Stanford Law and Colorado's Legal Technology Advisory Committee both produced primary scoping/governance documents on exactly this question within the last several months of 2026, which means the legal-risk framework (what must a tool do before it's deployable — mandatory routing, not disclaimers) is newly specified and concrete enough to build against, where a year ago it would have been guesswork about what a state bar would accept.

## Skill Angle

A companion skill takes a pasted/photographed notice and a jurisdiction, and in one invocation produces the defect-flag list with statute citations and a draft Answer-form response — the exact "given this input, produce this judgment/draft" task with no persistent state required for a single tenant's single notice. The project differs by owning what must persist and scale across many tenants and jurisdictions: the maintained defect-ruleset table per state, the legal-aid directory, and the audit log proving the mandatory-routing step was actually shown and acknowledged before any output was released — the governance infrastructure Colorado's committee requires, which a one-shot skill invocation alone can't guarantee.

## MVP Sketch

Scope to one state with a well-documented eviction-notice statute (e.g. California) and a single defect ruleset covering the 4-5 most common documented defect types (insufficient cure period, wrong notice type for the alleged violation, improper service claim, miscalculated rent demand). Stack: OCR (for photographed notices) plus a rules engine (not a free-form LLM legal opinion) for defect detection, an LLM only for drafting the plain-language Answer-form text, and a hardcoded interrupt screen for the mandatory legal-aid acknowledgment. The validating experiment: run the ruleset against a batch of real (redacted) eviction notices a legal-aid clinic already has on file and have a supervising attorney score how many flagged defects were real versus false positives, before any tenant-facing release.

## Risks & Open Questions

- Stanford's own report concluding tools aren't ready for "immediate, public-facing deployment" is the strongest reason this might be premature — the MVP must stay in a legal-aid-clinic-supervised pilot, not go direct-to-tenant, until false-positive/false-negative rates are measured.
- A wrong "no defect found" result could give a tenant false confidence to not seek help at all; the UI must frame every output as "a reason to call legal aid," never as "you have no case" or "you're fine."
- The legal-aid-directory data, built from public static listings rather than a live API (none exists, per search), will go stale — needs a maintenance commitment, not a one-time scrape.
- Scope creep risk: the moment this tries to cover more than a handful of statutory defect types or more than one state at MVP, it stops being buildable by a small team in weeks.
