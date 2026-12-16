# Author's Aid: An Authoring-Time Accessibility Co-Pilot Closing the "Deaf Multimedia Authoring Tax"

- **Status**: PROPOSED
- **Date**: 2026-12-15
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-15-applied-ai-for-underserved-domains.md · P1
- **Maturity verdict**: OPEN — `gh search repos` for "deaf multimedia authoring", "DHH accessible video creation", "accessible presentation generator deaf" returned zero results. WebSearch found only the Gallaudet arXiv position paper describing and quantifying the gap (no tool), DCMP's consumption-side captioning/audio-description suite, and generic AI-captioning tools (Visme, Clipchamp) with no DHH-specific authoring features. No product, repo, or paper addresses the authoring-side employment gap.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the Canva Connect API (a mature, public developer platform) to read and write slide/deck content directly instead of re-pasting it, for the presentation-authoring half of the workflow. MANUAL — for draft video/audio narration (no mature third-party API exposes script/timeline data from common video tools like Loom or CapCut), the creator uploads or pastes their draft script/narration text once per project.

## The Gap

Vogler et al. (Gallaudet, arXiv:2505.01030, ACM W4A 2025) name the "Deaf Multimedia Authoring Tax" directly: "the process of content creation itself remains highly inaccessible, creating barriers to employment in all stages of recruiting, hiring, and carrying out assigned job duties." They quantify one case precisely — a 15-minute ACM CHI 2024 presentation required ~13 extra person-hours beyond normal planning and editing — and conclude DHH people face "significant competitive disadvantages in modern employment contexts." The paper names "enhancing the technical capabilities of content creation tools" as the needed direction, not an existing fix. Every tool found in search (DCMP, Visme, Clipchamp) targets consumption-side captioning, not the authoring-side work of building a presentation, portfolio, or demo video in the first place.

## The Project

A content-creation-time accessibility co-pilot that plugs into common authoring tools and generates captions, audio-description suggestions, alt-text, and an ASL-interpretation-ready formatted script simultaneously as the DHH creator builds the content — not as a separate post-hoc remediation pass done by hand or outsourced. Core loop: the creator drafts a script or narration and a slide/visual outline; the tool returns a timed caption track, a flagged list of visuals that need an audio-description sentence, alt-text for images/diagrams, and a structured script formatted for either booking ASL interpretation or auto-dubbing — exported in formats common platforms (LinkedIn, YouTube, an internal LMS) already accept. Key components: (1) a Canva Connect API integration for the slide-deck half, so content is read/written in place rather than copy-pasted; (2) a video/audio-script intake for the narration half; (3) a built-in time estimator benchmarked against the Gallaudet paper's 13-hours-per-15-minutes baseline, so a user can see hours actually saved.

## Tangible Impact

**Population**: Deaf and hard-of-hearing job seekers and employees who must produce multimedia content as part of applying for or doing a job — portfolios, interview video segments, presentations, demo/instructional videos. NIDCD estimates roughly 37.5 million American adults report some trouble hearing, with the National Association of the Deaf and allied estimates placing several million working-age Americans as culturally Deaf, ASL-using, or hard-of-hearing — a population large enough to have organized advocacy (NAD, Gallaudet) but with no authoring-side tool built for this specific gap today.

**Mechanism**: Generating captions, audio-description, alt-text, and an interpretation-ready script concurrently with content creation — instead of as a manual add-on after a video or deck is finished — cuts the extra-hours burden the Gallaudet paper measured, and removes a competitive disadvantage at exactly the recruiting/hiring/job-duty stages the paper names.

**Measure**: (1) person-hours per minute of finished, fully-accessible content before vs. after, benchmarked against the paper's 13-hours-per-15-minutes figure; (2) adoption and repeat-use rate among DHH professionals in a pilot; (3) completion rate of video-based application/interview components among DHH job applicants using the tool vs. a baseline.

## Why Now

The Gallaudet position paper's 2025 publication (ACM W4A 2025, funded by NIDILRR grant 90REGE0027) is the first concrete, citable quantification of this specific authoring-side cost — giving this project a defined baseline to beat — and 2026-era AI caption/alt-text/TTS generation has matured enough to combine into one authoring-time workflow at a cost that wasn't practical to assemble before.

## Skill Angle

A "DHH Content-Authoring Aid" skill: a DHH professional pastes their draft script/narration and slide outline for a presentation, portfolio piece, or demo video. The skill returns a captions file (SRT), an alt-text list, an audio-description script for flagged visuals, and an ASL-interpretation-ready formatted script — a one-shot drafting task. This differs from the full project, which additionally maintains a live Canva integration and a running time-savings benchmark across many users over time — persistent infrastructure the skill alone doesn't need.

## MVP Sketch

Build the skill-first version with no infrastructure: a web form where a user pastes a script and slide outline and gets back the four accessibility outputs. Validate with 5-10 DHH professionals via a partner org (NAD, a Gallaudet alumni network, or a Deaf employment nonprofit), comparing time-to-produce an accessible presentation with vs. without the tool against the paper's 13-hour baseline. 2-3 weeks for the skill MVP; the Canva-integrated project version follows once the drafting workflow is validated.

## Risks & Open Questions

- The paper quantifies the cost but doesn't prescribe a tool shape — the real bottleneck may be editing-software limitations rather than drafting, so a drafting-only tool might not close the full 13-hour gap.
- Deaf-community co-design is essential; building without direct DHH creator input risks missing real workflow pain points, not just the paper's framing of them.
- Existing captioning vendors (Visme, Clipchamp, DCMP) could extend into authoring-time integration before this does; differentiation must stay the authoring-time, employment-context framing, not just another caption generator.
- Framing risk: positioning this as something a DHH employee opts into for their own benefit, not as shifting a fix-burden that should sit with employers onto the disabled worker.
