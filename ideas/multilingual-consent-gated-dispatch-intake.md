# Every Language, One Dispatch: A Reusable Multilingual Consent-Gated Intake Layer for Emergency Dispatch

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-23-voice-multimodal-agents.md · P8
- **Maturity verdict**: PARTIAL — `Resgrid/Core#605` ships a real "first phase" implementation combining department-controlled language processing, dispatcher language matching, private-number routing, and consent-gated integrations, but it's explicitly early and narrow to one open-source dispatch project. WebSearch found mature commercial multilingual transcription/translation for dispatch (RapidSOS HARMONY AI, Motorola's Dispatcher Assist Suite) but no public documentation of the consent-disclosure + private-number-routing + dispatcher-language-matching bundle as a reusable component anywhere.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — reads live call audio through a department's existing CAD/telephony infrastructure (a SIPREC tap or equivalent call-recording integration, a mature, standard capability in modern PSAP telephony); real deployment requires department-level partnership and access, not a generic public API, but the underlying connector class already exists and is in production use today.

## The Gap
`Resgrid/Core`'s December PR is building, piece by piece, the specific bundle a 911 dispatch center needs for multilingual intake: knowing what language a caller speaks, matching them to a dispatcher who speaks it when one is on shift, routing private/unlisted numbers consistently with department policy, and logging consent whenever AI-mediated translation (not a human) handles part of the call. Commercial products already solve raw multilingual transcription/translation for dispatch, but no public source — commercial or open — documents this governance/routing bundle around it as something reusable, leaving every department to either go without it or build it from scratch like Resgrid is doing now.

## The Project
An open middleware layer that a PSAP (public safety answering point) can run alongside its existing CAD and telephony stack rather than inside it: automatic language detection from the first seconds of caller audio, a department-configurable dispatcher-language roster with preferential matching/holding logic, a private-number routing rule that respects the department's existing privacy policy, and an append-only consent/disclosure log that records the exact moment AI translation (versus a human interpreter) handles any segment of a call, reviewable after the fact.

Components: a language auto-detector on top of an existing mature multilingual ASR API; a department-maintained dispatcher-skill roster and matching engine; a private-number routing policy module; and a tamper-evident consent/disclosure event logger.

## Tangible Impact
**Population**: limited-English-proficiency (LEP) 911 callers in the U.S. — the Census ACS estimates roughly 25.9 million U.S. residents (8.2%) are LEP, and public-safety operations literature documents that these callers today typically wait through a manual multi-minute "conference in a third-party interpreter" step (e.g., Language Line) before substantive communication begins.
**Mechanism**: pairing immediate language detection with a same-department dispatcher match (when one is available) removes that manual conference-in step as the default path in many calls, and the logged consent event creates an auditable record for after-action review of whether AI mediation was properly disclosed in a domain where an undisclosed or unverified AI translation of a medical or location detail could mean dispatching the wrong resource or losing critical time.
**Measure**: time from call start to first substantive caller-dispatcher exchange in the caller's own language, versus the current conference-in-interpreter median reported in PSAP operations literature (typically 1-3+ minutes); rate of calls where an available same-language dispatcher was found and matched versus missed; completeness of consent/disclosure logging across AI-mediated calls in a post-deployment audit.

## Why Now
`Resgrid/Core`'s "first phase" PR shows the individual building blocks — language processing, dispatcher matching, private-number routing, consent gating — being wired together publicly for the first time this cycle, while RapidSOS's and Motorola's shipped commercial products already prove the underlying multilingual ASR/MT layer is mature enough to build on top of; the open gap is specifically the governance and routing bundle, not the base transcription technology.

## MVP Sketch
Build an open middleware service (not a CAD replacement) a PSAP or dispatch-training lab can run alongside its own telephony: language auto-detect on the first several seconds of caller audio using an existing multilingual ASR API, a configurable dispatcher roster/matching rule, a consent/disclosure event logger, and a private-number routing rule. Validate with one willing department or a dispatch-training simulation environment running scripted multilingual test calls, measuring time-to-match and audit-log completeness against the department's current manual process. Target: 4 weeks for two people for the middleware itself; the validation partnership will take longer to arrange than the build.

## Risks & Open Questions
- Real PSAP deployment requires government partnership, security clearance, and liability review that moves far slower than typical software development — the MVP should target a training/simulation environment first, not a live 911 line.
- False language detection on noisy or distressed-caller audio could misroute rather than help; a human-override path must remain the default fallback, never AI-first.
- Whether pausing for consent disclosure is ever appropriate mid-genuine-emergency is a real tension that needs domain-expert and legal input before any live deployment, not just an engineering default.
- Resgrid's own "first phase" framing signals even that team doesn't consider this solved; any build should track their public progress rather than duplicate blind.
