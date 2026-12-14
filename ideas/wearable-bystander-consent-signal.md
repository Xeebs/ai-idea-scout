# Heads Up: A Bystander-Consent Signal Layer for Always-On Wearable AI Pendants

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-14-voice-multimodal-agents.md · P9
- **Maturity verdict**: PARTIAL (gap-analyst: real but narrow manual mitigations exist — Limitless required audible bystander consent at launch, HTC Vive Eagle stops recording on the spoken command "stop recording," Plaud alerts via a light/audio cue — and a CHI '26 paper discusses automatic bystander detection+blurring but flags significant usability burden; an industry analysis states no reviewed framework gives bystanders an independent, built-in notice/consent mechanism; the core automatic-consent-detection problem remains unsolved)
- **Format**: PROJECT
- **Data Sources**: CONNECTED — the wearable's own on-device microphone/camera feed (processed locally, not uploaded) for detecting nearby-person presence, plus a short-range broadcast protocol (Bluetooth LE advertisement) that any nearby phone can passively scan for; no third-party API involved — this is built directly into the device's own firmware/companion app and other people's existing phone Bluetooth stack.

## The Gap
Always-on wearable pendants (vision + voice) that continuously listen or record face an unsolved design problem: how to let bystanders — people who didn't choose to wear the device — know they're being captured and give them a way to object, instead of the current default of recording everyone nearby indiscriminately. 2026 press coverage of the "Friend" pendant describes bystanders recorded without consent, on-device-processing marketing claims contradicted by uploaded transcripts found by reviewers, and terms of service reportedly allowing that data for model training. A Digital Trends CES 2026 piece frames this as an open, industry-wide question that no shipped device actually resolves — vendors ship around it (marketing claims, an audible "stop recording" command bystanders don't know exists) rather than solving it.

## The Project
A standard, lightweight consent-signal protocol any wearable maker can implement: the device continuously broadcasts a short-range Bluetooth LE advertisement announcing "recording/listening active" whenever its mic or camera is capturing, and ships a free, open companion app (or a simple web page via NFC/QR tap) that lets any bystander with an ordinary phone — no app install required for the baseline notice — see that a nearby device is active and, if the maker opts in, send a "please pause" signal the wearable respects. On the wearer's side, the device locally flags faces/voices of people who have sent a pause signal recently and suppresses capture of them specifically, rather than requiring the wearer to manually remember and comply.

## Tangible Impact
**Population**: Bystanders — not wearers — who come into regular contact with an always-on AI wearable, a population already in the tens of millions given Plaud alone has sold over 2 million devices as of mid-2026 (TechCrunch) and Meta is separately targeting roughly 10 million combined wearable units (including a planned AI pendant) in the second half of 2026; each device owner routinely interacts with coworkers, family, and strangers who never consented to being recorded.
**Mechanism**: A passive, no-install-required broadcast gives a bystander the chance to even know capture is happening (today's status quo per the cited coverage is that most don't), and a respected pause signal gives them a concrete way to opt out in the moment — converting an invisible, unenforceable harm into a detectable, actionable one.
**Measure**: (1) bystander awareness rate in a usability study — what fraction of people correctly identify that a nearby device is active, with vs. without the broadcast; (2) pause-signal compliance rate — how often the wearable actually suppresses capture of a bystander who sent one, measured against ground truth in a controlled test; (3) false-negative rate (device capturing without broadcasting) under real-world interference/range conditions.

## Why Now
2026 press coverage of bystander-recording controversies (Friend, and the broader "black-mirror problem" framing cited by Digital Trends) has made this a named, urgent reputational risk for wearable makers right as device shipments scale into the millions — and Bluetooth LE advertisement is mature, low-power, and already supported on every modern phone, so the baseline notice mechanism needs no new hardware standard to exist.

## MVP Sketch
A reference BLE advertisement schema ("recording-active" + device-type flag) plus a minimal open-source companion scanner (a single web page using the Web Bluetooth API, so no install is required) that shows any detected active device nearby and offers a one-tap "request pause" signal. The validating experiment: have 20 participants carry a prototype pendant broadcasting the signal through a public space and measure how many passersby who scan for it correctly notice and understand it, compared to a control group given only existing shipped mitigations (an audible cue or a spoken command they weren't told about).

## Risks & Open Questions
- A voluntary protocol only works if wearable makers adopt it — this needs either regulatory pressure or a reputational-risk pitch strong enough that at least one maker ships it, since nothing compels adoption otherwise.
- The CHI '26 paper's finding that automatic bystander detection carries real usability burden for the wearer suggests the pause-compliance mechanism needs careful design to not simply get disabled by frustrated wearers.
- Determined bad actors can simply not implement the broadcast or wearers can disable it, so this raises the floor for good-faith vendors rather than solving the adversarial case — worth being explicit about that limit rather than overselling it as a full fix.
- Bluetooth LE range and interference in crowded public spaces may create gaps where bystanders are in capture range but outside detection range, undermining the core guarantee.
