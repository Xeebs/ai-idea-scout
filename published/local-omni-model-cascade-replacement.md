# Cascade Out: A Benchmarked Local Omni-Model Replacement for the STT+LLM+TTS Voice Pipeline

Six different hobbyists, in the same two-week window, independently ripped the same three vendors out of their voice agents — and every single one of them is now sitting on an unbenchmarked, single-maintainer repo that nobody but its own author would trust in production.

## The Gap

For years, building a voice agent has meant wiring together three separate vendors: a speech-to-text API, an LLM, and a text-to-speech API, with a network hop and a per-minute bill at each seam. That assumption just cracked. A GitHub PR from `ArpanSM/forge-voice` — explicitly flagged "do not merge," a spike, nothing more — showed a local audio-native model (LFM3-Audio-2B) handling STT, reasoning, and TTS in one process, firing native `tool_calls` the moment tools are attached to the agent. The commit note says it plainly: "no API key or per-minute cost." That one spike wasn't an isolated curiosity. In the same two-week window, at least six other independent repos (`MhaWay/lfm3-realtime`, `baka-onii/VoxLoop`, `Red-fuchs/kitsune` with its own tool router, `oki/poc-lfm3-audio`) converged on the identical pattern, each built from scratch by a different person who apparently had the same idea at the same time.

That's the part that makes this interesting rather than just another weekend project: the pattern is clearly real and clearly wanted, but nobody has done the unglamorous work of proving it holds up. Every one of those six-plus repos is brand new, unstarred, and maintained by exactly one person. Meanwhile the vendors who've already solved the structural problem — Gemini 3.1 Flash Live, PolyAI's Dialog-RSN-1 — only sell it back to you as a paid hosted API, which defeats half the point. Nobody has packaged the self-hosted version with an actual benchmark attached, so right now a team deciding whether to drop their vendor cascade has nothing to go on but a handful of "it worked on my machine" commits.

## The Project

The plan isn't to write a seventh hobby repo — it's to productize the pattern the six hobbyists already proved out. That means an adapter layer that exposes the local omni-model's native `tool_calls` through the same interface popular voice-agent frameworks (LiveKit Agents, Pipecat) already use, so swapping out a three-vendor cascade becomes a config change instead of a rewrite. The centerpiece, though, is the thing none of the existing repos have: a reproducible benchmark suite that actually answers the question a team adopting this needs answered — end-to-end latency, tool-call accuracy under barge-in, voice quality (MOS), and cost per 1,000 minutes, measured on the hardware a real team would actually self-host on (one 24GB consumer GPU, not a data-center rack).

Concretely, that's three pieces: an adapter exposing `tool_calls` through the standard agent-framework tool interface; a benchmark harness run against a fixed set of call scenarios so results are comparable across runs instead of anecdotal; and a hosting profile — Docker plus pinned model weights — so a team can actually reproduce the numbers instead of taking someone's word for it.

## Tangible Impact

**Population**: small voice-agent shops and solo builders currently paying Deepgram/Cartesia/ElevenLabs per-minute fees for production call volume — the same population the source evidence is drawn from (builders explicitly citing "no API key or per-minute cost" as the win). Deepgram alone reports tens of thousands of active developer accounts; a meaningful fraction run cost-sensitive, high-volume use cases (appointment booking, order intake) where per-minute vendor fees are the single largest line item after compute.
**Mechanism**: a team currently paying ~$0.01-0.02/min combined STT+TTS vendor fees can self-host the omni-model on hardware they already provision for other inference, eliminating that marginal cost and one network round-trip per turn — provided the benchmark proves parity on tool-call accuracy and MOS, which nobody has independently verified yet.
**Measure**: cost per 1,000 call-minutes (vendor cascade vs. local omni, on identical call scenarios); tool-call accuracy and end-to-end latency delta between the two paths; adoption measured by GitHub stars/forks and number of distinct frameworks the adapter has been wired into within 90 days of release.

## Try It

A companion skill already exists: [`skills/local-omni-model-cascade-replacement/`](../skills/local-omni-model-cascade-replacement/). Per its `SKILL.md`, it "assesses whether a team should migrate a cascaded STT+LLM+TTS voice-agent stack to a self-hosted local audio-native omni-model, producing a go/no-go verdict, cost/latency projection, and a tool-calling compatibility audit." This is the skill side of the idea, distinct from the project above — it's the one-shot analysis a team runs *before* committing engineering time, not the runtime adapter/benchmark itself.

To use it: paste the `README.md` from that folder into any AI chat tool (ChatGPT, Claude, Gemini) along with your current voice-agent architecture — vendor stack, per-minute cost, call volume, and your tool/function list flagged for parallel calls or streaming partial arguments — and it will hand back a go/no-go recommendation. If you use Claude Code, drop the whole `local-omni-model-cascade-replacement` folder into `~/.claude/skills/` and it will pick it up automatically.

Worth sitting with before you act on either the project or the skill: the underlying model ecosystem is moving fast enough that an adapter built today may need frequent rework against breaking upstream changes, and native tool-calling in small audio-native models may be shallower than what LLM function-calling has trained people to expect — no parallel calls being the obvious candidate — which a real benchmark could just as easily disprove the whole pattern as confirm it. That's not a weakness to bury; a clean negative result here would still be useful, and the GPU hosting cost has to be amortized honestly in any comparison or the savings story is fiction. There's also a real chance one of the six parallel hobbyist efforts consolidates into the de facto answer before anyone gets around to packaging this properly.

---

Surfaced from `research/2026-11-14-voice-multimodal-agents.md`, pattern `P1`.
