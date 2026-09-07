---
name: spec-first-tdd
description: Write a behavioral specification BEFORE writing a failing test, and write the test from the spec only — never from the implementation. Use this skill at the exact moment you are about to say "I'll first create a failing test before implementing X", "let me write the test first", "TDD", "red-green-refactor", or any time you are about to write a test for code that already exists (a stub, a partial implementation, a sibling method, a previous attempt, or a bug fix). Also use it whenever you are tempted to write a test by reading the code and asserting what it currently returns. Existing code — including your own half-formed plan — steers tests toward validating whatever the code does, bugs included.
---

# Spec-First TDD

## Why this exists

A 2026 ISSTA study (Zhao, Zhou & Cohen, University of Toronto) measured what happens when an LLM writes tests while looking at buggy code: across 11 frontier models, tests that *validated the bug* rose roughly 8x, and tests that would have *caught it* fell by about two-thirds. The model's own token probabilities shift toward asserting the erroneous behaviour — it is not carelessness, it is a bias in what "looks right" once the implementation is in view.

Two findings shape this skill:

1. **Replacing the code with an LLM-written specification fixed most of it.** Merely adding a spec *alongside* the code did almost nothing. Removing the code *without* a spec made things worse (tests matched neither correct nor buggy behaviour). The code must leave the behavioural input and a spec must take its place.
2. **A spec written after a deliberate audit for logical mistakes and robustness gaps** (null handling, boundaries, error paths, escaping) was markedly better than a naive summary — at a small cost in invented behaviour that never existed, which you guard against below.

In TDD the same trap exists even with no code on disk: the "implementation" you are about to write is already in your head, and a test derived from it is tautological. It will pass the moment you write what you were going to write anyway. The spec step breaks that loop.

## The moment this fires

You have just thought or written something like *"I'll first create a failing test before implementing X."* Stop before writing the test. Run the four steps below. They add one short artifact (the spec) and typically under a minute.

## Step 1 — Inventory what could misguide you

Name, briefly, every source of "what the code does" currently in your context:

- an existing implementation, stub, or `TODO` body of the target
- a previous attempt you or the user made
- a sibling or copied method with similar logic
- the diff of a bug you were asked to fix
- your own planned algorithm for X

Anything on that list is **not** allowed to be the source of an assertion. It may inform the spec (Step 2) only through the audit.

## Step 2 — Write the specification first

Write a behavioural contract for X as a docstring or short bulleted contract, *before* any test code. Derive intent from: the user's request, the name and signature, callers and call sites, the issue or ticket, domain conventions, and existing documentation. Do **not** quote or paraphrase the implementation's logic.

Before finalizing it, do the two-part audit the study found most effective:

**a. Logical mistakes.** Given the name and context, does the (existing or planned) approach actually achieve the apparent goal? Where would it give a wrong answer on an ordinary "happy path" input? (Example pattern: a method named `equals(CharSequence, CharSequence)` whose approach only works when both arguments are the same concrete type.)

**b. Robustness omissions.** What would production-quality code do that is missing: null/empty inputs, boundary values, error handling, encoding or escaping, concurrency, idempotency, resource cleanup?

Then write the spec for the **correct and robust** version — the behaviour the developer plainly intends, with those fixes applied.

Spec format (adapt to language):

```
Purpose: one sentence — what X is for.
Inputs: each parameter, its domain, what happens at its edges (null/empty/max).
Output / effects: exactly what is returned or changed, including on edge inputs.
Errors: which inputs raise/return-error, and which exception/code.
Invariants: properties that must always hold (ordering, idempotency, no mutation of args...).
Assumptions: behaviours you inferred that the request/context does not explicitly settle.
```

### Guard against invented behaviour

The audit raises the risk of asserting behaviour that was never intended (the study saw a ~2 pp rise in tests that matched neither version). So: every line of the spec that is not directly supported by the request, signature, callers, or docs goes under **Assumptions**. If an assumption would change what the tests assert (e.g. "null → empty string" vs "null → throws"), surface it to the user in one line before proceeding, or pick the more conservative option and label the test accordingly. Never silently commit to a fabricated contract.

## Step 3 — Write the failing test from the spec only

Now write the test. Rules that operationalize "the code is not the behavioural input":

- **Every assertion traces to a spec line.** If you cannot point to the spec sentence it checks, delete or rewrite it.
- **Expected values come from the spec or from first principles**, never from running or mentally executing the implementation. Compute `expected` by hand from the contract. If you find yourself thinking "it returns X, so assert X" — that is the misguidance effect; go back to the spec.
- **Do not re-open the implementation while writing assertions.** If you need a signature or type, read only the signature.
- **Cover the audit findings.** Each logical-mistake and robustness item from Step 2 gets at least one test. These are the tests most likely to catch a real bug and the ones a code-derived test would have missed.
- **Include at least one input where a plausible wrong implementation and the correct one would disagree** (the study's misguided tests were all on exactly such inputs — e.g. mixed concrete types, boundary lengths, unescaped characters).

Run the test. Confirm it fails **for the right reason** — an assertion failure or the expected "not implemented" error, not a compile/import error. A test that fails to compile has verified nothing.

## Step 4 — Implement, then resolve disagreements against the spec

Implement X. If a test now fails:

1. Re-read the **spec**, not the code, and decide which one is wrong.
2. If the spec is wrong, fix the spec first (and say so), then the test.
3. Never edit an `expected` value to match the observed output without a spec-based reason. That is the misguidance effect arriving late.

In a multi-round loop (compile error → fix → rerun), keep feeding error messages back, but keep the spec — not the current implementation — as the behavioural input. The study found spec-driven refinement roughly doubled the gain in bug-finding tests per round compared with code-driven refinement, while adding far fewer bug-validating tests.

## Anti-patterns to catch yourself in

| You are about to... | Why it fails | Do instead |
|---|---|---|
| Read the function, then assert what it returns | Codifies current bugs as expected behaviour | Spec first; expected values from the spec |
| Paste the spec above the code and test "with both" | Study: adding spec beside code gave ~no benefit | Remove the code from what you reason about; spec only |
| Skip the spec because "the function is obvious" | Obvious functions are where mixed-type / null / boundary bugs hide | 30-second spec + audit anyway |
| Write only happy-path tests that the planned impl trivially passes | Tautological; adds no information | Include audit-driven edge and disagreement cases |
| Tweak `expected` after seeing the real output | Late-stage misguidance | Decide against the spec; fix spec/test/code in that order |
| Assert every inferred detail as fact | Invents behaviour nobody asked for | Label inferences under Assumptions; ask if it changes assertions |

## Minimal example

Request: *"Add `slugify(title)` to `utils.py` — I'll write a failing test first."*

Step 1 inventory: no code yet; planned approach in head = lowercase + replace spaces with hyphens. That plan is not the spec.

Step 2 spec (after audit):

```
Purpose: produce a URL-safe slug from a human title.
Inputs: title: str. May be empty, may contain punctuation, unicode, repeated/leading/trailing whitespace.
Output: lowercase ASCII; words joined by single '-'; no leading/trailing '-'; punctuation removed;
        accented letters transliterated (é → e); empty or all-punctuation input → "".
Errors: None raises TypeError.
Invariants: idempotent (slugify(slugify(t)) == slugify(t)); output matches ^[a-z0-9]+(-[a-z0-9]+)*$ or is "".
Assumptions: transliteration rather than dropping non-ASCII; underscores treated as separators.
```

Step 3 tests derived from the spec: `"Hello World" → "hello-world"`; `"  Hello,   World!  " → "hello-world"` (audit: whitespace collapse, punctuation, trimming); `"Café Déjà Vu" → "cafe-deja-vu"` (assumption, flagged); `"---" → ""`; `"" → ""`; `None` raises `TypeError`; idempotency property. The naive plan passes only the first — the rest are the ones that matter.

Step 4: implement against the spec; any failure is adjudicated by the spec.
