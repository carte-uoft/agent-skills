---
name: choosing-a-model-by-measurement
description: Select an LLM for a repeated task by empirical evaluation on task data rather than general leaderboards — pricing on real token shape, building a separating candidate set, creating independent ground truth, evaluating by structural difficulty bucket, diagnosing flat/anomalous results, and re-selecting cheaply when new models release.
---

# Choosing a Model by Measurement

General leaderboards weight broad capabilities (coding, math, agents) that often misrank models for a narrow workload. Settle model choice with a task measurement designed to separate candidates.

**Never hardcode or recall model IDs, prices, or context limits.** Pull live model lists, pricing, and API capabilities from the provider/gateway at evaluation time.

## When to Use / Skip
- **Use:** Repeated task with real cost/error stakes and obtainable ground truth (at least a few dozen items).
- **Skip:** One-off tasks (use the best affordable model and inspect output), or tasks with no ground truth (build ground truth first).

## Protocol

### 1. Price Backlog on Measured Token Shape
- Measure actual `input_tokens : output_tokens` on a real sample and calculate full-backlog cost per candidate (output typically costs 5–10× input, changing rankings across providers).
- Check whether reasoning/thinking tokens bill as output and whether batch APIs discount cost.
- Use this step as a sampling frame across price bands, not a shortlist.

### 2. Build a Separating Candidate Set
- Enumerate models from the live provider/gateway catalogue (not memory), sorted by **output** $/M tokens.
- Sample across the full price range and multiple vendors (≥10× price span): free tier, cheapest paid, mid, upper-mid, frontier.
- **Mandatory floor probe:** Include ≥1 small/older model expected to **fail**. If every candidate clears the task, you have not found the capability floor and cannot rank models.
- **Avoid the affordability trap:** Budget headroom does not justify skipping cheap/free models. Measure capability first; apply deployment constraints (SLA, data retention, latency) afterward to winning candidates.

### 3. Build Independent Ground Truth
- Label from source documents blind to all candidate outputs.
- **Never score against an incumbent system's output** (it scores 100% by construction and penalizes challengers for catching incumbent misses).
- If human labels may under-cover, use **recall** as headline metric, adjudicate disagreements against the source before trusting precision, and still verify precision before shipping to rule out over-prediction.

### 4. Evaluate Per Structural Bucket (Never Aggregate Alone)
Aggregate scores hide the discriminating axis because easy items dominate volume. Split on a **structural** difficulty property (instance count, document length, cross-section span, tabular layout — not topic) and report `n` per bucket:

| model | $/backlog | overall | \<hard bucket\> | \<easy bucket\> | n |
|---|---|---|---|---|---|
| | | | | | |

Respect sample uncertainty (e.g., rule of three: 0 misses in `n=90` still allows a ~3.3% true miss rate at 95% confidence).

### 5. Interpret Results
- **Clear spread across candidates:** Pick the best cost/quality point; proceed to Step 6.
- **All candidates within CI of each other:** Candidate floor is above task difficulty. Extend downward (smaller/cheaper models) or harden the bucket. Report as "test lacks separation," not "models are equivalent."
- **Exactly one candidate fails:** Sufficient to select now, insufficient to fit a proxy benchmark.
- **0% score or anomalous round count:** Treat as a harness/API/parsing bug until proven otherwise (`worked-example.md`).

### 6. Re-Select Cheaply on New Releases
- **Default — Disagreement audit:** Run incumbent and challenger on 100–200 unlabelled items; human-review only disagreements.
- **Proxy benchmark (only with multi-model spread from Step 4):** Require both (1) a mechanistic link between the benchmark and the hard bucket's competence, and (2) an equal-effort search for disagreeing benchmarks to avoid cherry-picking. If either fails, stick to disagreement audits.
- Re-validate against ground truth periodically and after input-distribution shifts.

## Red Flags (Re-Open Evaluation)
- Selecting frontier solely because budget allows it
- Candidate set from one vendor, <10× price span, or missing a floor probe
- Single aggregate accuracy column with no structural bucket or `n`
- Flat table reported as model equivalence
- 0% score recorded as capability without inspecting raw completions
- Precision reported against un-adjudicated, potentially incomplete labels
- Proxy benchmark chosen without mechanism or counter-search

## Reference
Load **`worked-example.md`** when running this protocol the first time, debugging suspicious/flat results, or auditing harness and ground-truth failure modes.
