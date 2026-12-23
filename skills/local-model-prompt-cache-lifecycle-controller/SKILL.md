---
name: local-model-prompt-cache-lifecycle-controller
description: Recommends concrete WARM/COMPACT/EXPIRE cache-lifecycle threshold values and the exact backend API calls to wire them to, for a team self-hosting vLLM, llama.cpp, or Ollama with bursty/idle traffic. Use when someone running local-model serving wants to stop keeping every session's prompt cache fully resident (or hand-rolling their own TTL code) and wants a defensible starting config before they build or configure anything.
---

# Cache Clock Threshold Advisor

## When to use this
A developer or small team is already running (or about to run) local-model serving on vLLM, llama.cpp, or Ollama, has traffic that is bursty or has real idle gaps (busy during work hours, idle overnight/weekends, or just low, sporadic usage), and is either (a) keeping every session's cache fully warm and wasting GPU memory, or (b) hand-rolling their own TTL/eviction logic per project. They want a one-time, concrete recommendation — not a running system — for where to set WARM/COMPACT/EXPIRE thresholds and which backend call to attach to each, before they build or wire in any automation.

This is NOT for someone who already has measured cold-restore latency and hit-rate numbers from their own workload and just wants those numbers sanity-checked — tell them their own measurement beats this heuristic and treat this output only as a starting point to refine, not a final answer.

## Inputs
**Data source**: Manual — the user describes their traffic pattern in prose or answers a short checklist; nothing is read from a connector by default. Optional enhancement: if this is run inside Claude Code (or another tool with shell access) and the user's backend is reachable locally, it can pull real numbers instead of estimates by querying vLLM's own `/metrics` Prometheus endpoint (mature, documented, on by default when vLLM is started with metrics enabled) or Ollama's `/api/ps` / `ollama ps` endpoint (mature, documented) directly. llama.cpp's server has no equivalent live-stats endpoint today, so that backend always falls back to manual description.

Required, either volunteered or elicited by direct questions:
1. **Backend(s) in use** — vLLM, llama.cpp, or Ollama. If more than one, produce separate recommendations per backend rather than one blended answer.
2. **Peak concurrent sessions** — the highest number of sessions/conversations the deployment serves at once.
3. **Typical idle-gap length** — how long a session typically sits unused before either returning or being abandoned (minutes vs. hours vs. days).
4. **GPU VRAM budget** — total VRAM available, and roughly how much is already committed to actively-served sessions at peak.
5. *(Optional)* The specific pain point — OOM errors, user-visible cold-start latency complaints, or just a desire to reclaim memory.
6. *(Optional)* Any existing hand-rolled TTL/eviction code they're trying to replace, so the recommendation can be framed as a direct swap-in.

If peak concurrency, idle-gap length, or VRAM budget is missing, ask for it by name rather than guessing — a threshold recommendation built on an assumed VRAM budget risks recommending a WARM window that OOMs the user's actual deployment.

## Procedure
1. Identify the backend(s). If the user runs more than one, repeat steps 2-7 independently per backend and present them as separate blocks — never average across backends.
2. If live metrics access is available and the user agrees to it, pull real numbers (vLLM `/metrics` cache hit rate and active-request count; Ollama `ollama ps` for currently loaded models) instead of relying on the user's estimate. Otherwise use the numbers as given.
3. Classify the traffic shape into one of three archetypes based on the inputs:
   - **Steady-bursty**: predictable high-use windows (e.g. work hours) with predictable idle windows (nights/weekends).
   - **Spiky-unpredictable**: concurrency and idle gaps vary without a clear schedule.
   - **Low-concurrency-dev**: few sessions (1-3), long and irregular idle gaps — typical of a solo project or internal tool.
4. Derive **WARM**: the window a session stays fully resident. Set it to cover the typical active-session duration plus one typical idle gap for steady-bursty traffic (so a session mid-conversation never gets compacted); for spiky-unpredictable, use a shorter fixed window (minutes, not hours) since there's no reliable schedule to lean on; for low-concurrency-dev, WARM can be generous since VRAM pressure is rarely the binding constraint — say so explicitly.
5. Derive **COMPACT**: the point past WARM where keeping the session fully resident stops being worth the GPU memory, but restore latency from the compacted state is still acceptable. Base the threshold on the backend's actual compacted-restore cost (slot-save/restore for llama.cpp is read-from-disk; vLLM has no distinct compacted tier so recommend treating "COMPACT" as cache-hit-rate-triggered eviction rather than a timer; Ollama has no middle tier at all — see step 7).
6. Derive **EXPIRE**: the point past which a session is unlikely to return and should be fully evicted. Default heuristic is 3-5x the typical idle gap, overridden by a hard VRAM-pressure rule: if concurrent WARM+COMPACT sessions would exceed the stated VRAM budget, expire the oldest COMPACT-tier session first regardless of its timer.
7. Map every threshold to the real, current backend mechanism — never invent an API that doesn't exist:
   - **vLLM**: no native TTL/compact tier exists today (prefix-cache eviction is automatic LRU, driven by memory pressure, not a timer). Recommend an external watcher polling `/metrics` for hit rate and active-request count, calling the cache-reset/clear path when a session crosses the EXPIRE threshold, and relying on vLLM's own LRU for the in-between state rather than claiming a COMPACT stage exists.
   - **llama.cpp**: use the server's slot save/restore — WARM means the slot stays loaded; COMPACT means calling `/slots/{id}?action=save` (writes to `--slot-save-path`) and freeing the slot; EXPIRE means deleting the saved slot file.
   - **Ollama**: use the `keep_alive` parameter on `/api/generate`/`/api/chat` plus `ollama ps`/`/api/ps` to see what's loaded. Ollama has only a binary loaded/unloaded state, not three tiers — set `keep_alive` to cover the WARM window, and explicitly tell the user that COMPACT and EXPIRE collapse into the same unload event for this backend; do not present a fictitious middle tier.
8. If the user named a pain point (OOM, cold-start complaints) or an existing hand-rolled TTL/eviction approach, explain concretely how the recommended thresholds address it — e.g. why a VRAM-pressure-aware EXPIRE rule prevents a described OOM incident, or why a watcher-driven rule avoids a coarse fixed-interval cron's mid-session resets. Don't leave this connection implicit.
9. Mark every numeric threshold as a heuristic derived from the stated inputs, not a guarantee, and name the one measurement (real bursty-traffic replay, or just watching cold-restore latency for a week) that would validate or correct it.

## Output format
```
## Cache Clock Thresholds: <deployment name/description>

### Inputs used
Backend(s): <...>
Peak concurrent sessions: <n>
Typical idle gap: <duration>
VRAM budget: <total> (committed at peak: <amount>)
Traffic archetype: Steady-bursty | Spiky-unpredictable | Low-concurrency-dev

### Recommended thresholds — <backend name>
| Stage | Threshold | Backend call | Caveat |
|---|---|---|---|
| WARM | <duration/condition> | <what keeps it resident, e.g. "default — no action needed"> | <any note> |
| COMPACT | <duration/condition> | <exact API call or endpoint> | <note if this tier doesn't really exist for this backend> |
| EXPIRE | <duration/condition> | <exact API call or endpoint> | <note> |

(repeat the table per backend if more than one is in use)

### How these were derived
<1 paragraph tying each number back to the stated peak concurrency, idle gap, and VRAM budget>

### Backend limitations flagged
<plain statement of any fictitious-tier risk avoided, e.g. "Ollama has no COMPACT state — COMPACT and EXPIRE are the same unload event here" or "vLLM has no native TTL — this relies on an external watcher polling /metrics">

### Validate before trusting these numbers
<the one measurement that would confirm or correct this recommendation>

### What this is not
A one-time config recommendation only. It does not install, configure, or run anything, and it is not the running lifecycle controller itself — that's a separate always-on component that would actually enforce these thresholds continuously.
```

## Guardrails
- Never claim vLLM has a native TTL/compact-tier config — as of today it does not (prefix-cache eviction is automatic LRU driven by memory pressure); always route vLLM recommendations through the external-watcher-on-/metrics pattern instead.
- Never present COMPACT as a real distinct stage for Ollama — it has only loaded/unloaded. Say so explicitly rather than inventing a middle tier to make the three-stage framing look uniform across backends.
- Never recommend a WARM window that would exceed the user's stated VRAM budget at their stated peak concurrency — if the numbers don't fit, say so and recommend a shorter WARM window or flag that VRAM needs to grow, rather than quietly producing a config that would OOM.
- Never skip asking for peak concurrency, idle-gap length, or VRAM budget when missing — guessing any of these defeats the purpose of a deployment-specific recommendation.
- Mark every threshold as a heuristic, not a measured fact, and always name the validation step — presenting these numbers with false precision is the same failure mode as the hand-rolled TTL code this skill exists to replace.
- Never claim this skill runs, installs, or maintains the controller itself — it produces a one-time recommendation only; the always-on enforcement is a separate library/project, not something a chat-based skill does.
