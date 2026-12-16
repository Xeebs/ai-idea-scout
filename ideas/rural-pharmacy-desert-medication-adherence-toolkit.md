# RxReach: A Rural-Specific Medication-Adherence Stack with a Published Evaluation Protocol

- **Status**: PUBLISHED
- **Date**: 2026-12-15
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-15-applied-ai-for-underserved-domains.md · P6
- **Maturity verdict**: PARTIAL — `gh search repos` for "rural pharmacy medication adherence AI", "medication adherence rural AI", "remote pharmacist AI dispensing" returned zero results. WebSearch found a crowded general medication-adherence-AI market (Hyphen in 6,000+ NY/NJ pharmacies, MedAdvisor/BEN, UPMC, Gentry Health's OLLIE) plus one rural-specific industry pilot (Ōmcare/PharMerica, outcomes still prospective); a July 2026 *Rural and Remote Health* scoping review and ASHP's 2026 Midyear report both explicitly name the rural-specific evidence gap as open.
- **Format**: BOTH
- **Data Sources**: CONNECTED — SMS/basic cellular messaging via a mature telephony API (Twilio or a comparable provider) for reminders and scheduling, chosen specifically because it works without reliable broadband; medication-list pull via a FHIR-based API where a clinic or pharmacy already has one (a mature standard, though real adoption at small rural pharmacies is uneven — noted explicitly below). MANUAL — fallback entry of a patient's medication list and connectivity situation where no FHIR integration exists yet, which is likely the common case for a first deployment.

## The Gap

A PharMerica/Ōmcare six-month pilot (announced May 2026) pairs an in-home automated-dispensing device with 24/7 remote pharmacist access, explicitly framed as addressing rural pharmacy deserts — nearly 46% of US counties lack convenient pharmacy access, affecting over 16 million Americans. But its own stated outcomes ("possible reductions in ER visits and hospitalizations") are prospective, not reported. A July 2026 *Rural and Remote Health* scoping review on AI for medication safety "identifies a gap in evidence specific to rural medication-error reduction," and ASHP's 2026 Midyear report separately states there is "a lack of strong clinical research on applications of AI in pharmacy." Two independent reviews name this specific gap as still open.

## The Project

Rather than another industry pilot whose results are prospective by design, build the adherence-support stack and the independent evaluation protocol the reviews say is missing, purpose-built for the rural profile — unreliable broadband, infrequent in-person pharmacist access, long drive times — instead of assuming the urban/suburban design of the existing crowded market (Hyphen, MedAdvisor, UPMC) translates unchanged. Core loop: (1) an adherence-support layer that works over basic cellular/SMS, not a broadband-dependent app, for reminders and refill tracking; (2) a scheduling layer that batches remote-pharmacist video/phone consults around a patient's real drive-time and connectivity constraints instead of assuming on-demand access; (3) a published, replicable rural-specific outcome-evaluation protocol — adherence rate, ER visit/hospitalization rate, consult-completion rate — that independent researchers can run against this or any other adherence tool, closing the exact evidence gap the scoping review and ASHP name, rather than relying on a vendor's self-reported, prospective pilot framing.

## Tangible Impact

**Population**: patients in "pharmacy desert" counties — nearly 46% of US counties lack convenient pharmacy access, affecting over 16 million Americans per the digest's cited figure — who face both unreliable connectivity and long drive times to the nearest pharmacy or remote-consult infrastructure.

**Mechanism**: Closes the specific "no rural-specific evidence base" gap ASHP and the scoping review name, by making adherence support actually usable without broadband or frequent in-person access, and by generating independent, rural-specific outcome data the field says doesn't exist yet — rather than trusting an industry-sponsored pilot's still-prospective framing of its own results.

**Measure**: (1) medication adherence rate (e.g., proportion of days covered) among rural pharmacy-desert patients using the tool vs. a clinic's existing baseline cohort; (2) ER visit/hospitalization rate, directly answering the "possible reductions" the PharMerica/Ōmcare pilot claims but hasn't yet reported; (3) remote-pharmacist consult-completion rate despite connectivity and drive-time constraints.

## Why Now

The PharMerica/Ōmcare pilot (May 2026), the *Rural and Remote Health* scoping review (July 2026), and ASHP's 2026 Midyear report are all freshly published 2026 sources that together newly and explicitly name this as an open, citable evidence gap rather than an assumption about rural healthcare generally.

## Skill Angle

An "Adherence Plan Drafter" skill: given a patient's medication list, rural connectivity profile, and drive time to the nearest pharmacy, the skill drafts a personalized adherence-support plan — reminder cadence, consult-scheduling approach, fallback channel if SMS fails — a one-shot judgment task a clinic could use even before any full stack is deployed. The full project additionally runs the ongoing SMS/scheduling infrastructure and the multi-patient evaluation data collection, which needs to persist and accumulate over time in a way the skill alone doesn't.

## MVP Sketch

Partner with one rural clinic or independent rural pharmacy already serving a pharmacy-desert county; build the SMS-based reminder-and-scheduling layer requiring no app install, and run a 3-month pilot comparing adherence rates to the clinic's existing baseline. 1-2 people, 3-4 weeks for the SMS/scheduling MVP, plus the 3-month pilot window to gather real outcome data.

## Risks & Open Questions

- The evidence-gap framing could be overtaken by events — PharMerica/Ōmcare's six-month pilot may report results before this project could, potentially closing the gap first; worth checking the pilot's completion timeline.
- Rural pharmacy and clinic IT systems' FHIR maturity is genuinely uneven; MANUAL entry will likely be the default at most real target sites for a while, not an edge case, and the project should budget for that rather than assume the CONNECTED path.
- The crowded general medication-adherence-AI market (Hyphen, MedAdvisor, UPMC) could extend into rural coverage incidentally without ever publishing a rural-specific evaluation, which would undercut the "no one has done this" framing without the actual evidence gap ever getting closed — the project's real differentiator has to be the published evaluation protocol, not just another delivery mechanism.
- Remote-pharmacist access itself (licensure across state lines, pharmacist supply) may be the harder bottleneck than the adherence app; an app-layer project alone might not move outcomes much if pharmacist capacity is the real constraint.
