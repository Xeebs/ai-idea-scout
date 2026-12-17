# One Clinic Stack: An Integrated Offline Triage, Psychological-First-Aid, and Connectivity-Sync System for Refugee and Conflict-Zone Clinics

A refugee camp clinic today can get an offline triage app, or an offline patient-record system, or an experimental psychological-first-aid chatbot — but not all three working together, on the same device, following the same patient. Every piece of that stack has already been built by someone, separately, and none of them talk to each other.

## The Gap

The pattern here isn't a missing capability — it's a missing integration. IRC's Sightline runs mpox screening fully offline on older devices and has been field-tested at 95% accuracy (rescue.org). A UNU-CRIS poster describes a still-hypothesis-stage psychological-first-aid chatbot built on local quantized models with SMS/LoRa fallback for when there's no connectivity at all. WeAreBrain's "Crisis Cognition" prototype runs offline on low-power hardware but is explicitly pre-field-pilot. Each of these proves a different piece of the puzzle is technically workable in a resource-scarce, intermittent-connectivity setting — and the research digest behind this idea states the problem plainly: the available literature "mostly describes narrow tools... and prototypes or studies rather than deployed, integrated clinic systems."

The closest thing to an actual integration attempt is Mist-Labs/shifa, an offline Gemma-based triage tool with WHO/IMCI guardrails and SMS/Bluetooth-mesh alerting — but it's a two-week-old GitHub repo with 0 stars and 0 forks, and it has no LoRa support and no psychological-first-aid component. On the records side, Hikma Health is the real thing: an open-source, offline-first EHR already deployed at 26,000-patient scale in refugee care. But it has no AI triage layer at all. Put those two facts side by side and the gap is obvious — a mature, deployed records system with nothing clinical running on top of it, and a handful of promising clinical prototypes with nowhere mature to plug into.

## The Project

The idea is to stop treating triage, mental-health support, and data sync as three separate products and build them as three legs of one deployed system, on one device, around one patient record.

Leg one is offline-capable clinical triage, built directly on top of Hikma Health's existing EHR and informed by Sightline's and shifa's WHO/IMCI-guardrailed approach — running entirely on-device, no connectivity required to function. Leg two is a psychological-first-aid chat mode for patients showing acute distress, deliberately bounded rather than open-ended: a local quantized model with a hard-coded escalation trigger that hands off to a human the moment risk indicators appear, instead of an unsupervised chatbot having an unstructured conversation about trauma. Leg three is a connectivity ladder — SMS when it's available, LoRa mesh between clinic devices when there's no internet at all, and a full sync to Hikma Health's central record the instant real connectivity returns — so a clinic never loses data to an offline gap, and a patient's record follows them if they're displaced between camp locations.

Every individual piece of this already exists in some form and has been separately shown to be technically feasible. What's missing is the integration engineering and an actual field pilot — not a new capability that has to be invented from scratch.

## Tangible Impact

**Population**: clinic staff and patients in refugee camps and conflict-zone health settings — UNHCR counts over 43 million refugees globally, a large share served by camp or mobile clinics with the exact intermittent-connectivity, resource-scarce profile this gap targets; Hikma Health's own 26,000-patient deployment is a concrete existing user base this system extends rather than displaces.
**Mechanism**: Today a clinic in this setting either runs separate unintegrated point tools (an offline triage app with no psych-first-aid component, a records system with no sync-aware triage) or none at all when a pilot like shifa or Crisis Cognition never reaches real deployment. An integrated stack means one device, one workflow, and one patient record a clinic worker actually uses in practice, with psychological-first-aid support reaching patients who'd otherwise get none in settings with essentially no mental-health staffing, and no record loss when connectivity drops for hours or days.
**Measure**: (1) triage accuracy and time-to-first-clinical-contact, benchmarked against Sightline's published 95% field accuracy; (2) sync completeness and latency once connectivity returns after a measured offline window; (3) rate of appropriate human escalation from the psychological-first-aid mode (sensitivity on known risk indicators, not a bare usage count), reviewed against a clinical advisor's judgment on a held-out set of simulated cases.

## Try It

This one is Format: PROJECT only — no companion Claude Code skill exists for this idea. The MVP sketch in the idea file is the closest thing to a starting point: fork Hikma Health's EHR, add a quantized triage module hardened past shifa's prototype state, add a conservatively-triggered psych-first-aid chat mode, and build out the SMS-then-LoRa-then-full-sync connectivity ladder — piloted on a handful of devices at one partner clinic before expanding.

Two things worth sitting with before anyone builds this. First, the psychological-first-aid leg carries real harm risk if the escalation trigger is tuned wrong in either direction — too conservative and it misses a crisis, too aggressive and it buries scarce human staff in false alarms; this needs clinical and humanitarian mental-health review before any field use, not just an engineering pass. Second, and this is the honest caveat: if Hikma Health, IRC, or another large humanitarian-health org is already building exactly this integration internally and simply hasn't published it, building this from the outside risks duplicating work that's already underway — worth a direct outreach check before committing real engineering time.

---

Surfaced from `research/2026-12-17-applied-ai-for-underserved-domains.md`, pattern `P5`.
