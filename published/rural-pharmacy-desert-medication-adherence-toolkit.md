# RxReach: Closing the Rural Medication-Adherence Evidence Gap, Not Just Shipping Another Reminder App

Nearly 46% of US counties are "pharmacy deserts" — no convenient pharmacy access for an estimated 16 million people. In May 2026, PharMerica and Ōmcare announced a six-month pilot pairing an in-home automated-dispensing device with 24/7 remote pharmacist access, explicitly pitched as a fix for exactly this problem. It's a real, well-funded attempt. It's also, by its own description, unproven: the pilot's stated outcomes — "possible reductions in ER visits and hospitalizations" — are prospective language, not reported results. Two separate, independent reviews published the same month agree there's a hole here: a July 2026 *Rural and Remote Health* scoping review says it "identifies a gap in evidence specific to rural medication-error reduction," and ASHP's 2026 Midyear report flatly states there is "a lack of strong clinical research on applications of AI in pharmacy." When two independent clinical-literature reviews and one industry pilot's own cautious framing all point at the same hole, that's not an assumption about rural healthcare in general — it's a named, citable gap.

## The Gap

The medication-adherence-AI market itself is not thin. Hyphen's pharmacy assistant already runs in over 6,000 New York and New Jersey pharmacies. MedAdvisor's BEN, UPMC's virtual assistant, and Gentry Health's OLLIE are all live, general-purpose adherence tools. None of them, per a `gh search repos` sweep for "rural pharmacy medication adherence AI," "medication adherence rural AI," and "remote pharmacist AI dispensing" (zero results across all three) and a broader web search, has been built or validated specifically for the rural pharmacy-desert profile — unreliable broadband, infrequent in-person pharmacist contact, long drive times to the nearest dispensing point. The one project that explicitly targets that population, PharMerica/Ōmcare, is still mid-pilot with no reported outcomes yet. That combination — a crowded general market, one unproven rural-specific pilot, and two independent clinical reviews naming the evidence gap as still open — is what makes this a PARTIAL verdict rather than a dead end: there's real activity here, just nothing that's closed the loop with actual rural outcome data.

## The Project

RxReach isn't pitched as a better dispensing device or a new adherence app competing with Hyphen or MedAdvisor on features. It's the stack and the evaluation protocol the reviews say doesn't exist yet, built around the rural constraint set instead of assuming an urban/suburban design translates unchanged:

1. **An adherence-support layer that runs over basic cellular/SMS**, not a broadband-dependent app — reminders, refill tracking, and scheduling that work on the connectivity rural patients actually have, not the connectivity vendors assume.
2. **A scheduling layer that batches remote-pharmacist video or phone consults around real drive-time and connectivity windows**, instead of assuming on-demand access the way urban deployments can.
3. **A published, replicable rural-specific outcome-evaluation protocol** — adherence rate, ER visit/hospitalization rate, consult-completion rate — that independent researchers could run against this tool or any competitor's, directly closing the gap ASHP and the scoping review both named, rather than leaning on a vendor's self-reported, still-prospective pilot framing.

The third piece is the actual differentiator. An SMS reminder tool alone is not novel; a published, reusable rural evaluation protocol that outlives any one vendor's pilot is the part nobody has shipped.

## Tangible Impact

**Population**: Patients in "pharmacy desert" counties — nearly 46% of US counties lack convenient pharmacy access, affecting over 16 million Americans per the cited figure — who face both unreliable connectivity and long drive times to the nearest pharmacy or remote-consult infrastructure.

**Mechanism**: Closes the specific "no rural-specific evidence base" gap ASHP and the scoping review name, by making adherence support actually usable without broadband or frequent in-person access, and by generating independent, rural-specific outcome data the field says doesn't exist yet — rather than trusting an industry-sponsored pilot's still-prospective framing of its own results.

**Measure**:
1. Medication adherence rate (e.g., proportion of days covered) among rural pharmacy-desert patients using the tool vs. a clinic's existing baseline cohort.
2. ER visit/hospitalization rate — directly answering the "possible reductions" the PharMerica/Ōmcare pilot claims but hasn't yet reported.
3. Remote-pharmacist consult-completion rate despite connectivity and drive-time constraints.

## Why It's Credible Right Now, and Where It Could Fall Apart

The timing argument is straightforward: the PharMerica/Ōmcare pilot (May 2026), the *Rural and Remote Health* scoping review (July 2026), and ASHP's 2026 Midyear report are all fresh 2026 sources that converge on naming this gap explicitly, rather than it being an inference from general rural-healthcare disadvantage.

But the risks are real and worth stating plainly rather than burying them:

- **The gap could close before this project ships.** PharMerica/Ōmcare's own pilot may report results first, and if those results are good, the specific "no evidence base" framing weakens — worth tracking the pilot's completion timeline.
- **FHIR maturity at real rural sites is uneven**, likely the common case rather than the exception for a first deployment — manual medication-list entry has to be budgeted as the default path, not an edge case.
- **The crowded general market could extend into rural coverage incidentally**, without ever publishing a rural-specific evaluation — which would blunt the "nobody's done this" framing without the actual evidence gap getting closed. The project's differentiator has to stay the published protocol, not the delivery mechanism.
- **Remote-pharmacist capacity — licensure across state lines, pharmacist supply — may be the harder bottleneck than the app layer.** An adherence tool alone might not move outcomes much if pharmacist availability is the real constraint.

## Data Sources

CONNECTED: SMS/basic cellular messaging via a mature telephony API (Twilio or comparable) for reminders and scheduling — chosen specifically because it works without reliable broadband — plus a medication-list pull via a FHIR-based API where a clinic or pharmacy already has one (mature as a standard, though real small-rural-pharmacy adoption is uneven). MANUAL: fallback entry of a patient's medication list and connectivity situation where no FHIR integration exists yet — likely the common case for a first deployment.

## The Smallest Version That Tests This

Partner with one rural clinic or independent rural pharmacy already serving a pharmacy-desert county. Build the SMS-based reminder-and-scheduling layer requiring no app install, and run a 3-month pilot comparing adherence rates to the clinic's existing baseline cohort. Scoped for 1-2 people: 3-4 weeks to build the SMS/scheduling MVP, plus the 3-month pilot window to gather the first real outcome data against the evaluation protocol above.

---

Surfaced from `research/2026-12-15-applied-ai-for-underserved-domains.md`, pattern `P6`.
