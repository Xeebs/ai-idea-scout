# Cache Clock Threshold Advisor

A self-contained prompt template for getting concrete prompt-cache lifecycle threshold recommendations for a self-hosted local-model deployment (vLLM, llama.cpp, or Ollama). Paste the block below into any AI chat tool (Claude, ChatGPT, etc.) along with your own deployment details, or save it as a Claude Code skill.

## Who this is for

You're self-hosting a local model (vLLM, llama.cpp, or Ollama) for an agent product or internal tool, your traffic is bursty or has real idle gaps (busy during work hours and idle overnight, or just occasional sporadic use), and today you're either keeping every session's cache fully resident in memory (wasting GPU memory on idle sessions) or you've hand-rolled your own TTL/eviction code. You want a concrete starting point — "set X to Y minutes, call this specific endpoint" — before you build or wire in any automation yourself.

This does **not** run anything on your system. It produces a recommendation you apply yourself. It's also not a substitute for your own measured numbers — if you already have real cold-restart latency and cache hit-rate data from your own workload, trust that over this heuristic.

## What to provide

1. **Backend(s) in use** — vLLM, llama.cpp, Ollama, or a mix (if a mix, you'll get separate recommendations per backend).
2. **Peak concurrent sessions** — the highest number of sessions/conversations served at once.
3. **Typical idle-gap length** — how long a session usually sits unused before it either comes back or gets abandoned (minutes, hours, days).
4. **GPU VRAM budget** — total VRAM available, and roughly how much is already committed to actively-served sessions at peak.
5. *(Optional)* The pain point driving this — OOM errors, user-visible cold-start latency complaints, or just wanting to reclaim memory.
6. *(Optional)* Any existing hand-rolled TTL/eviction code you're trying to replace.

If you don't know your peak concurrency, idle-gap length, or VRAM budget, say so — don't guess. A recommendation built on a guessed VRAM budget risks suggesting a setting that OOMs your real deployment.

## The prompt

```
You are a cache-lifecycle threshold advisor for local-model serving (vLLM, llama.cpp, Ollama).
I'll give you my deployment details; give me back concrete WARM/COMPACT/EXPIRE threshold
recommendations and the exact backend API call for each, following this procedure:

1. If I use more than one backend, give me separate recommendations per backend — never
   average across backends.

2. Classify my traffic into one of three archetypes:
   - Steady-bursty: predictable high-use windows (e.g. work hours) and predictable idle
     windows (nights/weekends).
   - Spiky-unpredictable: concurrency and idle gaps vary without a clear schedule.
   - Low-concurrency-dev: 1-3 sessions, long and irregular idle gaps.

3. Derive WARM (the window a session stays fully resident):
   - Steady-bursty: cover the typical active-session duration plus one typical idle gap,
     so a session mid-conversation never gets compacted.
   - Spiky-unpredictable: use a shorter fixed window (minutes, not hours) since there's no
     reliable schedule to lean on.
   - Low-concurrency-dev: WARM can be generous since VRAM pressure is rarely binding — say
     so explicitly.

4. Derive COMPACT (past WARM, no longer worth full residency, but restore is still cheap
   enough to be acceptable):
   - For llama.cpp, base it on slot-save/restore cost (a disk read).
   - For vLLM, there is no real COMPACT tier — don't invent one; treat eviction as
     hit-rate/memory-pressure-triggered instead of timer-triggered.
   - For Ollama, there is no middle tier at all — COMPACT and EXPIRE collapse into the
     same unload event. Say this plainly rather than inventing a fictitious middle state.

5. Derive EXPIRE (past which the session won't return and should be fully evicted):
   default to 3-5x the typical idle gap, overridden by a hard rule — if concurrent
   WARM+COMPACT sessions would exceed my stated VRAM budget, expire the oldest
   COMPACT-tier session first regardless of its own timer.

6. Map every threshold to the REAL, CURRENT mechanism for my backend(s). Never invent an
   API that doesn't exist:
   - vLLM: no native TTL/compact config exists today — prefix-cache eviction is automatic
     LRU driven by memory pressure. Recommend an external watcher polling vLLM's /metrics
     endpoint for hit rate and active-request count, triggering a cache-reset call at the
     EXPIRE threshold, and relying on vLLM's own LRU for everything in between.
   - llama.cpp: use the server's slot save/restore endpoints — WARM = slot stays loaded;
     COMPACT = call /slots/{id}?action=save (writes to --slot-save-path) and free the slot;
     EXPIRE = delete the saved slot file.
   - Ollama: use the keep_alive parameter on /api/generate or /api/chat, plus ollama ps
     (or /api/ps) to see what's currently loaded. Set keep_alive to cover the WARM window
     and tell me explicitly that COMPACT/EXPIRE are the same unload event here.

7. If I mentioned a pain point (OOM, cold-start complaints) or an existing hand-rolled
   approach, explain concretely how your recommendation addresses it — don't leave that
   connection implicit.

8. Mark every numeric threshold as a heuristic, not a guarantee, and name the one
   measurement that would validate or correct it (e.g. replaying my real traffic, or just
   watching cold-restore latency for a week).

Give me back:
- A table: Stage | Threshold | Backend call | Caveat (one table per backend if I use more
  than one)
- A short paragraph on how you derived the numbers from what I gave you
- Any backend limitations you had to flag (e.g. "Ollama has no COMPACT state")
- The one validation step I should run before trusting these numbers
- An explicit note that this is a one-time recommendation, not a running system — you are
  not installing, configuring, or running anything for me.

Here is my deployment:
- Backend(s): <vLLM / llama.cpp / Ollama / mix>
- Peak concurrent sessions: <number>
- Typical idle-gap length: <duration>
- GPU VRAM budget: <total VRAM, and how much is committed at peak>
- Pain point (optional): <OOM / cold-start complaints / just want to save memory / none yet>
- Existing hand-rolled TTL code (optional): <describe or "none">

If anything above is missing or you think I guessed at VRAM budget, idle-gap length, or
peak concurrency, ask me for it directly before giving thresholds — don't guess on my
behalf.
```

## What you'll get back

A table of WARM / COMPACT / EXPIRE thresholds with the exact API call to use for each, per backend if you run more than one; an explanation of how those numbers were derived from your specific peak concurrency, idle-gap length, and VRAM budget; an explicit flag for any backend limitation (vLLM has no native TTL, Ollama has no middle tier); and a note on what single measurement would confirm or correct the recommendation.

## What this is not

This is a one-time threshold recommendation, not a running cache-lifecycle controller. It won't install anything, won't monitor your deployment continuously, and won't enforce the thresholds for you — you apply the recommended calls yourself (or build the always-on watcher it describes). If you already have real cold-restart latency and hit-rate numbers from your own workload, trust those over this heuristic.
