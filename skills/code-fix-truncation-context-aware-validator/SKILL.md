---
name: code-fix-truncation-context-aware-validator
description: Reviews an LLM-judge-based code-review or auto-fix tool's "is this fix truncated" structural check (bracket/brace-balance logic) for the inherited-imbalance false-positive class — where a fix correctly replaces a mid-block code slice that was already unbalanced on its own, and a naive isolated-balance check wrongly rejects it as truncated. Use when a team building or auditing a checkFix-style validator wants to know if it has this specific bug before more LLM re-generation round-trips get burned on correct fixes.
---

# Truncation-Check Context-Awareness Review

## When to use this
Reach for this when a team is building, auditing, or debugging an LLM-judge-based code-review or auto-fix pipeline's structural validity check — the piece of logic that decides whether a proposed fix is "truncated" (incomplete, missing a closing bracket/brace/paren) before accepting it. Specifically useful when:
- Someone reports a correct fix getting repeatedly rejected as "truncated" when it isn't, and the fix in question replaces only part of a multi-line block (not a whole self-contained statement).
- A team is writing a `checkFix`/`isStructurallyBroken`-style function from scratch and wants to know if their design already has this gap before shipping it.
- Someone is reviewing a PR that patches this behavior (as in the real kodustech/kodus-ai case this skill is modeled on) and wants a second opinion on whether the patch actually generalizes.

This is a one-shot design review, not a monitoring system or a drop-in library — it produces a verdict and a fix sketch in a single pass. It does not call any external API or run code; the model performing this skill traces the bracket logic by hand against whatever is pasted in. It is scoped narrowly to one failure mode (inherited structural imbalance from a replaced code span) — it is not a general diff-correctness or AST-validity reviewer.

## Inputs
**Data source**: Manual — the user pastes a description or code excerpt of their current truncation/validity-check logic, plus one or two example (proposed-fix, original-replaced-code) pairs. There is no connector involved: the validator logic under review is something the team wrote and must hand over directly, and the example pairs are whatever specific cases triggered or might trigger the bug.

Required:
1. The team's current truncation-check logic — ideally actual code (any of JS/TS, Go, Java, or another C-family bracket-delimited language), but a precise prose description of the logic is accepted with a stated confidence penalty.
2. At least one example: the exact original lines of code a fix is meant to replace (`existingCode`/the replaced span), and the proposed fix text itself.

Optional:
3. A second example pair, ideally one that is genuinely truncated (to confirm the corrected logic would still catch real truncation, not just stop flagging false positives).
4. The language/stack the validator runs against, if not obvious from the code.

If no code is provided at all (prose description only) and no example pairs are provided, state this plainly in the output as a confidence limitation and proceed using hypothetical illustrative cases, explicitly labeled as not drawn from the team's own code.

## Procedure
1. **Classify what was actually provided**: real validator code, prose-only description, example pairs (how many, and whether any is a known-genuine-truncation case), or some subset. State this in the report's confidence line.

2. **Classify the validator as NAIVE, CONTEXT-AWARE, or UNKNOWN.** Read the submitted logic and check whether the truncation/balance computation ever reads anything about the *replaced span* (variable names like `existingCode`, `originalLines`, `context`, or equivalent) as part of the actual accept/reject decision — not just for logging or error messages.
   - **NAIVE**: balance is computed from the fix text alone and compared against a fixed bar (e.g., "net open brackets must be 0").
   - **CONTEXT-AWARE**: balance is computed as a delta relative to the replaced span's own balance.
   - **UNKNOWN**: not enough code shown to tell from static reading alone — say so explicitly rather than guessing from a prose description.

3. **Trace every provided example pair by hand**, bracket-by-bracket, type-aware (track `{}`, `()`, `[]` as separate stacks; skip characters inside string literals, template literals, regex literals, and comments — note explicitly if a given example makes this skippable-content judgment ambiguous):
   - Compute `spanDelta`: for each bracket type, how many opens are left unresolved after scanning only the replaced span text (an opener with no matching closer inside the span counts as +1 for that type; a closer with no matching opener inside the span counts as -1).
   - Compute `fixDelta`: the same computation over the proposed fix text alone.
   - Determine the **correct** verdict: the fix is structurally sound if `fixDelta` matches `spanDelta` exactly, per bracket type (the fix inherits exactly the imbalance the span it replaces already had — no more, no less). It is genuinely truncated only if `fixDelta` diverges from `spanDelta` for some bracket type.
   - Determine what the **submitted (naive or unknown) logic would output** for the same example, based on its actual decision rule.
   - Record both verdicts side by side per example.

4. **If no real example pairs were given**, construct 2-3 hypothetical illustrative pairs in the team's apparent language (default JS/TS) that specifically target this failure mode — a replaced span that opens a block without closing it inside the span (the closer lives in code outside the span, e.g., a `for` loop's closing `}` sitting two lines after the quoted span ends), paired with a fix that correctly inherits that same open brace. Label every such case plainly: "Illustrative — not drawn from your submitted code."

5. **Write the corrected balance-delta algorithm sketch**, scoped strictly to bracket-delimited languages:
   - Tokenize span and fix text, skipping string/comment/regex literal contents, tracking a type-aware (separate per bracket kind) open/close stack.
   - `spanDelta[type]` = net unresolved opens of that type left on the stack after scanning the span.
   - `fixDelta[type]` = net unresolved opens of that type left on the stack after scanning the fix.
   - Flag TRUNCATED only when, for some bracket type, `fixDelta[type] != spanDelta[type]`.
   - Note explicitly that when `spanDelta` is all-zero (the replaced span was itself fully self-balanced), this reduces exactly to the naive check — the corrected logic is a strict generalization, it never accepts a fix that the naive check would correctly reject.

6. **Flag scope limits explicitly, every time**:
   - If the submitted code/language is Python or another indentation-significant language, state that this bracket-delta model does not directly generalize (indentation depth needs a different tracking model) and do not attempt to design that extension.
   - If any traced example involves nested string/template-literal/regex content that could itself contain bracket-like characters, flag tokenization (distinguishing literal content from real structural brackets) as the actual risk area — do not recommend full AST parsing as a requirement unless the submitted examples demonstrate a case a token-level scan would genuinely miscount.

7. **Produce the report** per Output format below.

## Output format
A single markdown report, in this order:

```
# Truncation-Check Context-Awareness Review

**Confidence**: [full / limited — state exactly why, e.g. "logic described in prose only, no code shown" or "no example pairs provided, illustrative cases used"]
**Language scope**: [bracket-delimited language named — in scope] | [indentation-based language named — out of scope, see Scope Notes]
**Classification of submitted validator**: NAIVE | CONTEXT-AWARE | UNKNOWN — [one-line reason]

## 1. What the submitted logic actually checks
[1-3 sentences describing the decision rule as written/described, quoting the relevant lines if code was given]

## 2. Traced Examples
| Case | Source | Span delta (by type) | Fix delta (by type) | Naive/submitted verdict | Correct verdict | False positive? |
|---|---|---|---|---|---|---|
| 1 | real / illustrative | {+1} | {+1} | TRUNCATED | OK | YES |
| ... | | | | | | |

## 3. Failure Cases This Would Mis-Flag
[For each case marked "false positive? YES" above, a short bracket-by-bracket walkthrough of why the naive check gets it wrong]

## 4. Corrected Balance-Delta Algorithm Sketch
[the tokenize → per-type span/fix delta → compare algorithm, in prose/pseudocode, generalized across the examples traced]

## 5. Scope Notes
- [language scope statement]
- [tokenization/literal-content risk, if any example showed one; otherwise state none observed]
- This is a design review and algorithm sketch, not a drop-in library — wiring it into your actual `checkFix` call site is on your team.
```

## Guardrails
- Never state "your validator has this bug" as a bare assertion without having actually traced real submitted code against a real or clearly-labeled-illustrative example — if no code was given, the classification must be UNKNOWN or state the prose-based inference explicitly, never dressed up as a confirmed finding.
- Never skip tracing any provided example pair — if two pairs are given, both get a row in the table; don't trace only the first and summarize the second.
- Never eyeball a bracket count as "looks balanced" — walk the stack character by character (string/comment-skipping noted) for every traced case.
- Never expand scope into full AST-based diff-correctness review (unused variables, type errors, semantic correctness) — this skill is scoped to the single inherited-structural-imbalance truncation failure mode and nothing else.
- Never claim the bracket-delta algorithm applies to Python or other indentation-significant languages — flag and stop rather than improvising an indentation model.
- Never recommend full AST parsing as a requirement unless a submitted example actually demonstrates a tokenization miscount (e.g., a brace inside a string literal) — default to token-level bracket scanning.
- Always include the "what this doesn't cover" scope-notes section — never omit it even when the validator classifies cleanly as CONTEXT-AWARE already.
