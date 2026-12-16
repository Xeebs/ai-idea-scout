# Tiered Degradation: A Reusable Network-Aware Fallback Architecture for Service-Delivery Agents

- **Status**: PUBLISHED
- **Date**: 2026-12-14
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-14-applied-ai-for-underserved-domains-2nd.md · P1
- **Maturity verdict**: PARTIAL — `gh search repos` for "offline agent low bandwidth degrade," "network-aware tiered fallback agent," and "offline-first LLM agent" returned zero shared/maintained libraries; WebSearch found only blog-post design proposals (dev.to's "offline-first AI agents," tianpan.co's "Disconnected Agent Mode") and research papers (JW-ASTClaw's 4-level degradation chain, an AfricArXiv reference architecture) — every match is a single-author post, one-off repo, or single paper, not a reusable shipped library.
- **Format**: BOTH
- **Data Sources**: CONNECTED — device/OS network-quality signals already exposed by mature, existing APIs (Android `ConnectivityManager`, iOS `NWPathMonitor`, or server-side request latency/packet-loss telemetry an app already collects); the project adds a decision/fallback layer on top of signals that already exist, not a new network-sensing capability.

## The Gap
A P&P Care (Nature Health) writeup on a primary-care chatbot describes building "a tiered service backbone that allowed the chatbot to shrink its digital footprint when networks were poor" after the original version became unusable in rural areas. A Purdue thesis proposes a phone-call rural-health voice assistant running fully on local open-source models; an arXiv paper (Arapai) describes an education chatbot "designed to operate entirely without internet connectivity on low-specification, CPU-only devices"; a separate arXiv paper fine-tunes an offline dialogue model for rural Nepal doctor-patient conversations. Each is a one-off research prototype or single-org internal fix — no shared library exists for "network-aware tiered degradation" that a new team could adopt instead of re-deriving it.

## The Project
An SDK (Python/JS) that wraps existing network-quality detection in a decorator/middleware pattern: developers mark functions "online-only," "degraded-ok," or "offline-capable," and the library handles response caching, a sync queue for deferred writes, and automatic mode-switching as connectivity changes — so a chatbot's critical reply path keeps working in degraded or offline mode instead of failing silently the way P&P Care's original version did. It ships a reference 3-tier (online/degraded/offline) state machine and a preset library teams can configure against instead of inventing one from scratch.

## Tangible Impact
**Population**: patients and students relying on rural primary-care and education chatbots deployed over degraded or intermittent mobile connections — concretely the documented deployments in this digest's evidence (P&P Care's rural chatbot users, the Nepal doctor-patient project's rural clinic patients, Arapai's students). GSMA's State of Mobile Internet Connectivity reporting puts the broader "usage gap" population (covered by mobile broadband but not meaningfully using it, often due to reliability/usability) in the billions globally, of which these deployments are direct, named examples.
**Mechanism**: today each team either builds ad hoc connectivity handling or ships nothing, and the tool becomes "unusable in rural areas" exactly as P&P Care found. A shared tiered-degradation library lets a new team adopt a tested fallback architecture instead of re-deriving it, so when the network drops, critical functions keep answering in degraded or offline mode instead of failing silently.
**Measure**: (1) % of sessions completing the critical task (e.g., getting an answer) under simulated poor-connectivity conditions, before vs. after adopting the library; (2) developer time to add graceful degradation to an existing chatbot using the library vs. a from-scratch build (case-study comparison); (3) number of independent projects adopting the shared library within a year.

## Why Now
Edge network-detection APIs are mature and stable, small CPU-only models are now capable enough to serve as an offline fallback tier (as Arapai demonstrates), and three independent orgs built one-off versions of this exact pattern in the last two years — the pattern is proven enough to generalize into a shared library rather than staying a one-off per project.

## Skill Angle
Trigger: a team building a chatbot/agent for a connectivity-poor deployment wants to design its fallback behavior before building. Inputs: a description of the service's critical vs. non-critical functions, the target deployment region's connectivity profile, and the current architecture (cloud-only, hybrid, on-device). Output: a recommended 3-tier design spec — which functions degrade to what, caching/sync strategy, and a checklist mapped to the project's library primitives. This is the one-time design consult; the project is the runtime library that actually executes the degradation.

## MVP Sketch
Build one SDK wrapping existing OS network-quality APIs with the online/degraded/offline decorator pattern, a response cache, and a sync queue. Validate by retrofitting one open-source demo chatbot to use it and running it through network-throttling tooling (e.g., Linux `tc`/`netem`) to measure task-completion rate before and after. 2-4 weeks, 1-2 people.

## Risks & Open Questions
- Every cited example is single-org; without direct access to one of these teams' real failure logs, the library's design has to generalize from published descriptions rather than raw data.
- Adoption risk: teams under deadline pressure may skip "nice to have" resilience work unless the library is near-zero integration cost.
- This idea is complementary to, not a substitute for, FieldCheck's stress-test harness (already in this index) — FieldCheck finds the failures, this library is one way to fix them; they should stay separate products.
- Risk that a mobile SDK vendor (Firebase, AWS Amplify) already ships enough of this generically that the novel value shrinks to "AI-specific presets" rather than new core mechanics — worth a direct feature-comparison check before committing engineering time.
