---
name: choosing-a-model-by-measurement
description: Use when picking which LLM to run a repeated task on and the pick should be settled by measurement — designing a bake-off or pilot, comparing candidates on your own documents, reading an evaluation that came back flat or tied, deciding whether a cheaper model would do, justifying a model choice to someone, or being tempted to pick from a leaderboard. Not for model IDs, current prices, or API parameters.
---

# Choosing a model by measurement

## Overview

You have one task, run many times, and many models. General indices (Artificial Analysis
Intelligence Index, LMArena, and similar) rank models by a weighted average of capabilities —
agentic work, coding, scientific reasoning, long-context retrieval. **Your task uses a few of
them.** A composite that puts 6% of its weight on the one competence you need will rank models in
an order that has nothing to do with your workload, and a price/performance frontier computed on
it recommends the wrong model in either direction: overspending on capability you never exercise,
or shipping a model that fails on the only axis that matters.

The fix is not a better leaderboard. It is a measurement on your own task — **designed so that it
can actually separate models.** Most bake-offs cannot, and return a flat table that gets misread
as "they're all the same."

This skill is the *selection method*. It deliberately names no models. Model IDs, prices, context
limits, and request parameters change on a scale of weeks — read them from your provider's current
rate card and API documentation, or from your gateway's own model list, at the moment you build the
candidate set. Never from memory, and never from this file.

## When to use / not

- **Use** when the task will run more than once, a wrong pick has a real cost (money, review
  hours, published errors), and you can obtain ground truth for at least a few dozen items.
- **Skip** for a genuinely one-off job — just run the best model you can afford and read the
  output. The whole apparatus below pays off across repeated selection, not once.
- **Skip** if you cannot get ground truth. Then you have no foundation, and building ground truth
  is the right first investment anyway — it is what makes every later claim checkable.

## Step 1 — Price the whole backlog on *your* token shape

Published "$/M tokens" and "cost per 100 requests" assume an input:output ratio that is probably
not yours. Measure yours (`in_tokens / out_tokens` over a sample) and price the full backlog per
candidate. Output typically bills at 5–10× input, so a long-input/short-output extraction task and
a short-input/long-output generation task rank providers differently.

Two things to check before you trust the number: whether reasoning/thinking tokens bill as output
(they usually do, and they are not in your 700-token estimate), and whether a batch tier halves it.

**The output of this step is a sampling frame, not a shortlist.** Its job is to hand you models
that are *spread out* in price and capability, cheaply. It does not tell you which one to use.

## Step 2 — Build a candidate set that can produce an ordering

**REQUIRED: your candidate set MUST include at least one model you expect to fail.**

Not one you expect to be *slightly worse* — one you expect to break. If every candidate clears the
bar, you have not measured capability, you have measured that your task sits below the floor of
the range you sampled, and you cannot rank anything.

Sample **across the whole price range, including free and near-free tiers**, not down one vendor's
product ladder. Adjacent models from one family fail together and succeed together; they tell you
nothing about where the floor is. Five models spanning 100× in price is a measurement. Three
models spanning 3× is a formality.

Build the set **by enumerating a real catalogue, never from memory** — models you can recall are a
biased sample weighted toward one vendor and toward whatever was prominent at training time. The
mechanical version, which takes about five minutes:

1. Pull your gateway's or provider's current model list with prices.
2. Sort by **output** price per million tokens (output dominates spend on most tasks; sorting by
   input price misorders the candidates).
3. Take one model from each band: free tier, cheapest paid, mid, upper-mid, frontier.
4. Add a deliberate floor probe — the smallest or oldest instruct model still served.

### The affordability trap

The most common failure is not picking a bad model. It is deciding the question is closed *before*
measuring, because everything fits the budget:

| Rationalization | Reality |
|---|---|
| "Every model fits the budget, so take the best one." | Affordability tells you what you *can* buy, never what you *need*. The measured answer is frequently that a free model matches the frontier one. You cannot know that without testing the free model. |
| "The spread is only $77 — don't optimize the dimension that doesn't matter." | Then it costs you nothing to include the cheap models in the bake-off. The argument for indifference is an argument *for* testing them, not against. |
| "The pilot tunes the run; it doesn't decide the model — that's already decided." | Then it is not a pilot, it is a ceremony. If no result would change the pick, don't spend the labelling effort. |
| "Free-tier models have no SLA / unclear retention — not worth the conversation." | Those are real deployment constraints and they are decided *after* measurement, on the models that actually won. Ruling a tier out a priori is how you never learn the task was easy. |
| "The premium buys down review hours." | A hypothesis about error rates, stated as a conclusion. It is exactly what the measurement produces. Measure, then make that argument with the numbers in it. |

The frontier model may well win. Let it win *on the table*.

## Step 3 — Ground truth, built independently

Labelled from the source by people who have not seen any candidate's output, and — critically —
**not the incumbent system's output.** Scoring against the thing you are replacing makes the
incumbent 100% by construction and charges every correct catch it missed against the challenger.

Where labels may under-cover, **recall is the sound headline number**; precision against
incomplete ground truth punishes a model for being right. Adjudicate disagreements against the
source document before believing any precision figure.

## Step 4 — Report per bucket, never in aggregate

**REQUIRED: fill in this table. The bucket columns start unnamed — you cannot complete it without
choosing a structural property of the input and splitting on it.**

| model | $/backlog | overall | ______ (hard bucket) | ______ (easy bucket) | n |
|---|---|---|---|---|---|
| | | | | | |

The bucket is a **structural** property of the input, not a topic: how many instances the item
contains, how long it is, whether the answer spans sections, whether the layout is tabular. Pick
the one your task's competence actually loads on.

Aggregate accuracy hides the discriminating axis, because easy items dominate the count. A table
that reads 96 / 99 / 99 / 97 overall routinely decomposes into *everything scores ~96% on
single-instance items, and the entire spread lives in the multi-instance ones.* That decomposition
is the finding — it names the competence you are buying ("find all N instances in a long
document") instead of the vague one you assumed ("reasons well").

Report `n` per bucket. With ~90 items, a 3-point gap is inside the confidence interval and is not
a ranking.

## Step 5 — Read the table

- **A clear ordering with real spread.** You are done selecting. Go to step 6 if you will re-select
  later.
- **Everything within the confidence interval of everything else.** Your candidate set was too
  narrow — the front's floor is above your task. **Extend the set downward** (cheaper, smaller,
  older models) until something fails, or make the bucket harder. Do not report this as "the models
  are equivalent"; report it as "this test cannot tell them apart."
- **Exactly one model fails.** One failure is not an ordering. It is enough to *pick* with, and not
  enough to generalize from — see step 6.
- **A 0%, or a suspiciously round number equal to the item count.** Treat as an apparatus bug until
  proven otherwise. See `worked-example.md`.

## Step 6 — Re-selecting cheaply when a new model ships

Models release continuously and re-labelling every time is not viable. Two options, in order of
what usually applies:

**The disagreement audit (default).** Run the incumbent choice and the challenger over 100–200
*unlabelled* items, diff the outputs, and human-review only the disagreements. No new labelling,
scales with backlog rather than annotation effort, and it concentrates review exactly where the
models differ. This is usually an hour or two per new model.

**A proxy benchmark (only with real spread).** If step 4 produced several models genuinely spread
across your metric, look for a published benchmark that ranks those same models the same way, and
re-compute the frontier on *that* benchmark instead of the composite. Then selection costs a lookup.

Two hard conditions, because this is the step most likely to mislead you:

1. **Require a mechanistic reason** the benchmark should track your task — it measures the
   competence your bucketing identified. With few models and many ties, several benchmarks will
   match your ordering by chance. Ordering agreement is corroboration, never evidence on its own.
2. **Go looking for benchmarks that disagree**, with equal effort. Finding one that agrees and
   stopping is selection, not validation.

If neither condition holds, keep the disagreement audit and skip the proxy. A benchmark name in a
decision document becomes the thing the team watches next quarter regardless of the caveats you
attached to it.

Re-validate against ground truth periodically, and whenever the input distribution shifts.

## Red flags — stop and re-open the measurement

- "Every model fits the budget" as the *reason* for the pick
- A candidate set that spans one vendor, or under ~10× in price
- No candidate you expected to fail
- A results table with one accuracy column
- A flat table read as "the models are equivalent"
- A model scored 0% and it was recorded as a capability result
- Precision reported against labels that may under-cover
- A proxy benchmark chosen after one search, with no mechanism

## Reference

`worked-example.md` — a full worked case with the measured table, how the discriminating axis was
found, the failure modes in detail (broken harnesses, incomplete ground truth), and an honest
account of where the protocol could not be completed.
