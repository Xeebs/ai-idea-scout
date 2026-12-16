# Clear Path: A Real-Time Voice+Vision Developer Platform for Blind and Low-Vision Assistive Agents

Every team building a real-time voice+vision assistant for blind and low-vision (BVI) users is currently solving the same three hard problems from scratch — and nobody has shipped the shared infrastructure that would let the next team skip that work.

## The Gap

A May 2026 position paper put it bluntly: "assistive agents for Blind and Visually Impaired (BVI) users require accessibility alignment as a first-class design objective" — a bar generic multimodal agents don't clear by default. That's not a vague call for empathy; a formative study with 15 professional BVI assistance providers named exactly what determines whether a user trusts an agent enough to rely on it day to day: low latency, minimal cognitive load in how information is delivered, and resistance to hallucinating objects or obstacles that aren't there. The study's own prototype, VIA-Agent, built around those three constraints, beat Doubao on task-completion time by a wide margin (70.1 seconds versus 116.7 seconds) on the same benchmark.

So the requirements are known and a reference implementation already proves they're achievable with today's models. What's missing is the part that would actually compound: a builder platform. Google's October 2026 "Guided Vision" shipped the idea as a single consumer feature baked into Gemini Live — not something another developer can build on. Everything else in the landscape is either a big-vendor feature, a third-party app still looking for beta testers (WayFinder, PerceiveWorld Assist), or an academic one-off (NaviSense, a University of Michigan thesis project). A targeted search for a BVI-focused developer platform or toolkit — as distinct from a finished end-user app — came back empty. Every team currently re-derives the same latency/cognitive-load/hallucination lessons the 15-provider study already wrote down, in isolation, with nothing to build on but a paper and a handful of prototypes that were never meant to be infrastructure.

## The Project

Clear Path is a builder-facing SDK, not another end-user app — the thing none of the surveyed prototypes or consumer features actually are. It's purpose-built around the three trust-determining requirements the formative study identified, so a team adopting it inherits the hard-won answers instead of rediscovering them:

1. **A low-latency camera-to-speech loop** — streaming scene description, not a request/response round trip that makes a user wait to find out what's in front of them.
2. **A minimal-cognitive-load response format** — terse, prioritized, interruptible narration (obstacle-in-path before background detail), instead of a verbose paragraph that buries the thing that actually matters.
3. **Hallucination-resistant output** — a confidence-gated description layer that abstains or hedges rather than confidently inventing an object or a step that isn't there.

The core loop: camera frame and mic audio come in, a fast scene-understanding pass tuned for latency over exhaustiveness runs, a confidence-gated description generator decides whether to speak or hedge, a terse and interruptible text-to-speech layer narrates by relevance, and the user can barge in with a follow-up at any point. Under the hood that means a low-latency vision pipeline with frame sampling tuned to the latency budget, the confidence-gated abstention layer, a terse-narration prompt/format library, a barge-in-aware voice loop (reusing this project's own already-published interruption-handling work rather than reinventing it), and a reference app with SDK docs so a team can see the three constraints working together before they commit to integrating them.

## Tangible Impact

**Population**: the estimated 285 million people worldwide who are blind or have low vision (WHO), and specifically the builders — accessibility-focused startups, university labs (per the cited UVic and Cornell projects), and nonprofits — currently building isolated BVI assistive prototypes from scratch rather than reaching for shared infrastructure, because none exists today.
**Mechanism**: lets a builder ship a real-time BVI assistive feature (navigation, object-finding, label-reading) in weeks against a platform that already solved the three trust-determining hard problems, instead of each team re-discovering the same latency/cognitive-load/hallucination lessons the 15-provider formative study already documented — shortening time-to-a-trustworthy-prototype and, downstream, giving BVI end users more apps that meet the published trust bar instead of a single-vendor consumer feature or an abandoned thesis prototype.
**Measure**: task-completion time and success rate for a reference BVI task built on the platform versus the already-published VIA-Agent/Doubao benchmark numbers; hallucinated-object rate (confidently wrong descriptions) versus a baseline general multimodal model on the same scene set; number of independent builder teams that adopt the SDK for a real, non-toy project within the first year.

## Try It

There's no companion Claude Code skill for this one yet — it's tagged for both a project and a skill build, but only the project side is written so far. The skill angle, once built, would take a team's planned or shipped feature design (latency budget, sample response wording, how it handles low-confidence detections) and score it against the three trust criteria with concrete rewrite suggestions, citing the same formative-study and VIA-Agent numbers above. Check back on this repo's `skills/` directory for it.

Worth saying plainly, because burying it would be a disservice: this idea comes with real open questions. Accessibility tech has a track record of good intentions producing low adoption when it's built *for* a community rather than *with* it — this needs real BVI-provider and user co-design, not just engineering, or it risks becoming one more well-meaning prototype nobody actually uses. A well-resourced vendor could also fold this straight into a consumer feature at any time, the way Google partially already has with Guided Vision, which would undercut the case for standalone infrastructure. And "minimal cognitive load" is likely to vary a lot by individual user and disability profile — a single reference narration format may not generalize as cleanly as one demo can make it look.

Surfaced from `research/2026-12-16-voice-multimodal-agents.md`, pattern `P8`.
