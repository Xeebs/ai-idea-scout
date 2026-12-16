# Pattern Mine: Teaching Your Eval Failures to Recognize Each Other

Every team running LLM evals eventually builds the same pile: a spreadsheet, a Braintrust comment thread, or a LangSmith feedback log full of failed outputs, each one annotated by a human with a free-text note like "wrong tone for investor" or "dropped the unit conversion." That pile is where the team's actual judgment lives — and today, nobody reads it back. Ten differently-worded notes that describe the exact same underlying failure mode just sit there as ten separate rows, until someone has to re-read all of them by hand to answer the one question that actually matters: what are we getting wrong, and how often?

## The Gap

Hamel Husain and Shreya Shankar's widely-read "Evals FAQ" names this directly as a gap most eval tooling leaves for the team to solve on their own: practitioners manually annotate failed outputs, but get no help recognizing that a dozen differently-phrased notes describe one recurring failure mode. The FAQ frames this as something teams have to build themselves, and tells readers to watch for vendors eventually addressing it — which is itself a tell that it's still commonly unsolved.

The handful of things that do exist in this space don't close the gap. `faultmap` on PyPI does embedding-space clustering plus statistical hypothesis testing to surface failing input slices, but it's a one-star, narrowly-scoped package. Snorkel AI has a commercial `ErrorAnalysis` API, but it's paywalled inside a much larger platform most teams aren't buying just for this. Atla AI has written about the problem but shipped nothing standalone. None of these is a widely-adopted, independently evaluated tool a team can just point at their own annotation export and use.

The gap isn't theoretical, either. The clearest real-world evidence surfaced since: PostHog actually built heavyweight, Temporal-worker-based evaluation-clustering infrastructure in production — and then fully retired it (PR #147546, "remove retired evaluation clustering workers"). A team that tried to build exactly this at scale shipped it, found it too heavy, and pulled it back out. That's not evidence the need disappeared; it's evidence that the lightweight version — note-level clustering rather than full pipeline infrastructure — is still nobody's solved problem.

## The Project

Pattern Mine ingests a team's existing annotated-failure export — whatever format they already have, from Braintrust comments to a plain CSV — and does the one thing no annotation tool does on its own: it embeds the free-text notes (not the raw model output; the note is where the human's judgment already lives), clusters those embeddings, and asks an LLM to propose a short, human-readable label for each cluster along with representative examples pulled from the data.

A human reviewer then approves, merges, or splits clusters in a lightweight CLI or UI. Once approved, those clusters become a persistent taxonomy — and that persistence is the part that actually compounds: every future annotation pass gets matched against the existing taxonomy before anything new gets created, so the same underlying failure mode doesn't get silently re-discovered and re-named under a slightly different label every review cycle. Over time, a team ends up with a deliberately curated, growing list of named failure categories instead of an ever-expanding junk drawer of near-duplicate tags.

The pieces: a note-embedding and clustering stage (HDBSCAN over sentence embeddings of the free-text notes), an LLM cluster-labeling pass that cites representative examples instead of hand-waving a label, a persistent taxonomy store with new-vs-existing-cluster matching, and a review CLI/UI for the merge/split/approve step that keeps a human in the loop on the one part of this that's inherently judgment-call territory.

**Data Sources**: Manual. The user exports or pastes a CSV/JSON file of already-annotated eval failures — one row per failed output with its free-text reviewer note and the output text, from whatever annotation surface they already use. No single annotation platform is dominant enough to build one deep connector against without excluding most of the actual audience; the whole gap the Evals FAQ names is that annotation stores are heterogeneous and homegrown, so a tool-agnostic file import is the realistic entry point.

## Tangible Impact

**Population**: ML/eval engineers and product teams who already manually annotate failed LLM outputs with free-text notes — the same practitioner audience hamel.dev's FAQ is written for, realistically any team running a human-in-the-loop eval review process (a standard practice recommended across eval literature, not a fringe one) once their annotation volume exceeds what one person can mentally pattern-match (roughly 50+ annotated failures, per practitioner reports of when manual review analysis starts breaking down).

**Mechanism**: Today a team's hard-won annotation notes sit as isolated free text — nobody can answer "what are our top 3 failure modes this month" without a person re-reading every note by hand. Automatic clustering turns that pile of notes into a ranked, named taxonomy the team can prioritize fixes against, and the persistent taxonomy means the same underlying failure doesn't get re-discovered and re-named every review cycle.

**Measure**: (1) time to produce a "top failure categories this month" report, from hours of manual note re-reading to minutes; (2) cluster-label precision — percentage of proposed cluster labels a human reviewer approves without editing, targeting ≥70% on a pilot team's real annotation history; (3) reduction in duplicate/near-synonymous category tags across review cycles, measured by taxonomy size growth rate before and after adoption.

---

Worth saying plainly: this isn't a lock. A well-resourced eval vendor like Braintrust or Galileo could ship this as a feature inside their existing annotation UI tomorrow, which would undercut a standalone tool's reason to exist — the differentiator has to be working against whatever annotation export a team already has today, not requiring a platform migration first. And cluster granularity is inherently subjective (is "wrong tone" one failure mode or three?), which is exactly why the human merge/split review step in the loop isn't optional. The evidence base here is also thinner than a trending community thread — one credible practitioner source plus a scattering of unmaintained or narrow attempts — which is why this idea sat in exploration until a second, independent real-world signal (PostHog building and then retiring its own heavyweight version) showed up.

Surfaced from `research/2026-11-13-llm-evaluation-observability.md`, pattern `P5`.
