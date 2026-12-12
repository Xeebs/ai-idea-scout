# Truncation-Check Context-Awareness Review

Paste this whole document into any AI chat tool (ChatGPT, Claude, Gemini, etc.), then add your validator logic and example(s) at the bottom where marked. No installation, no API keys, no code execution required — the chat model does the bracket-tracing work by hand, in the conversation.

## What this is for

If you're building or auditing an LLM-judge-based code-review or auto-fix tool, somewhere in it there's probably a function that decides "is this proposed fix truncated/incomplete?" — usually by checking whether brackets/braces/parens balance out in the fix text. There's a specific, real bug class in this kind of check: when a fix replaces only *part* of a multi-line block — a mid-block slice — the slice of original code being replaced can be legitimately unbalanced on its own (it opens a brace that only closes further down, outside the replaced span). A correct fix inherits that same open brace. A naive balance check that only looks at the fix text in isolation will wrongly reject that correct fix as "truncated," because it never looks at what shape the code it's replacing actually had.

This is a documented real bug: the kodustech/kodus-ai project hit exactly this in a PR with 17 comments of back-and-forth, where `checkFix` returned `'truncated'` whenever an opener in the fix never closed, without ever looking at `existingCode` (the original replaced lines). This skill is a one-shot review that checks whether your own validator has this same gap, traces concrete examples through it by hand, and sketches the corrected version.

This only covers this one failure mode. It is not a general code-review quality check, not a full AST-correctness validator, and it does not apply to indentation-based languages like Python (bracket balance isn't the right model there).

## What you need to hand over

Everything here is pasted in directly — there's no connector reading your repo or your validator automatically.

1. **Your current truncation/validity-check logic** — ideally the actual code (JS/TS, Go, Java, or similar bracket-delimited language), but a precise written description works too (the report will just note reduced confidence).
2. **At least one example**: the exact original lines of code a fix is meant to replace, and the fix text itself. If you don't have a real example handy, say so — the review will build illustrative ones instead and label them clearly as not from your code.
3. *(Optional, recommended)* A second example that you know is genuinely truncated — this lets the review confirm the corrected logic would still catch real truncation, not just stop over-flagging.
4. *(Optional)* The language/stack, if it's not obvious from the code.

## What happens next (the procedure)

1. The model notes exactly what you gave it — real code vs. description, how many examples, whether any is a known-genuine-truncation case — and uses that to set a confidence level for the whole report.
2. It classifies your validator as **NAIVE** (balance computed from the fix text alone, checked against a fixed "must be 0" bar), **CONTEXT-AWARE** (balance computed as a delta relative to what the replaced code span itself required), or **UNKNOWN** (not enough shown to tell). This comes from reading whether your logic ever actually uses the original replaced lines in the accept/reject decision — not just in a log message.
3. For every example you gave, it hand-traces the brackets: separately for `{}`, `()`, and `[]`, it counts how many are left open-and-unclosed in the *original replaced span* alone, and how many are left open-and-unclosed in the *fix text* alone (skipping anything inside string/comment/regex content). The correct answer is: the fix is fine if its unclosed-bracket count matches the span's, type by type — anything else is genuine truncation. It then compares that correct answer against what your actual logic would have output for the same example, and calls out any mismatch as a false positive (or confirms there isn't one).
4. If you didn't supply a real example, it builds two or three made-up ones in your apparent language that specifically hit this failure mode (a fix replacing a span that opens a block closed only outside the span) — and marks every one of them "illustrative, not from your code."
5. It writes out the corrected algorithm as a sketch: track bracket types separately, skip literal content, compute the net-unclosed count for the original span and for the fix, and only flag truncation when those two counts don't match for some bracket type. If the span was already fully balanced on its own, this sketch behaves identically to a naive check — it's a strict upgrade, not a loosening of real truncation detection.
6. It flags scope limits every time: if your code is in an indentation-based language (Python, etc.), it says this bracket-counting approach doesn't apply and stops rather than guessing at an indentation model. If any traced example has bracket-like characters inside a string or regex, it calls that out as the real risk area — not a reason to jump to full AST parsing.

## What you get back

A single report, in this order:

- **Confidence and scope line**: what was actually provided, the language/scope this review applies to, and a classification — NAIVE, CONTEXT-AWARE, or UNKNOWN — with a one-line reason.
- **What the submitted logic actually checks**: a short, plain description of the decision rule as given.
- **Traced examples table**: one row per example (real or illustrative), showing the original span's unclosed-bracket count by type, the fix's unclosed-bracket count by type, what your logic would have output, what the correct verdict is, and whether that's a false positive.
- **Failure cases this would mis-flag**: a bracket-by-bracket walkthrough for every example flagged as a false positive above.
- **Corrected balance-delta algorithm sketch**: the tokenize-and-compare logic described above, written out clearly enough to implement.
- **Scope notes**: always present — states the language scope, any tokenization/literal-content risk actually observed, and that this is a design review and sketch, not a drop-in library you can copy-paste as-is.

## Rules this review follows (don't let it skip these)

- It should never say "your validator has this bug" as a flat claim without having actually traced real code against a real or clearly-labeled-illustrative example. If you only gave a description with no code, it should say the classification is UNKNOWN or explicitly prose-based, not present that as a confirmed finding.
- It must trace every example you give it — if you give two, both get a row in the table, not just the first.
- It shouldn't eyeball-estimate "looks balanced" — ask it to actually walk through the bracket stack character by character if the walkthrough looks glossed over.
- It should stay scoped to this one bug (inherited structural imbalance). If it starts commenting on unrelated code quality, type errors, or general diff correctness, redirect it back to the truncation-check question.
- It should never claim this bracket-counting approach works for Python or other indentation-based languages — that's explicitly out of scope.
- It shouldn't tell you to rewrite everything with a full AST parser unless one of your actual examples shows a case where simple bracket counting would get fooled (like a brace sitting inside a string literal).

---

### Your turn — paste below this line

**My validator's current logic** (code or description):
```
<paste here>
```

**Example 1 — original code being replaced** (`existingCode`):
```
<paste here>
```

**Example 1 — proposed fix**:
```
<paste here>
```

**Example 2** *(optional — ideally a genuinely truncated case)*:
```
<paste here>
```

**Language/stack** *(optional, if not obvious)*:
