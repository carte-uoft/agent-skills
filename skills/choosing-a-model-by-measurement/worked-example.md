# Worked Example and Failure Modes

Reference for `choosing-a-model-by-measurement/SKILL.md`. Load when diagnosing suspicious/flat evaluations or reviewing harness and ground-truth traps. Models are anonymized by tier so stale model IDs are never copied into live decisions.

## Worked Case

- **Task:** Extract every bidding organization, amount, and contract from ~2,400 recurring public board reports.
- **Measured token shape:** ~4,500 input / ~700 output (5.9:1 ratio), which changed relative provider cost rankings versus published per-request estimates.
- **Incumbent:** Rule-based parser that produced the existing dataset (therefore unusable as ground truth).
- **Candidate set:** 8 models spanning $0–$290/backlog (general index 37.8–60.7).
- **Ground truth:** 2 annotators independently labelled 15 documents (~92 organizations), blind to parser and model outputs. Recall used as headline metric; disagreements adjudicated against source PDFs.
- **Structural bucket:** Multi-contract vs single-contract documents (isolates "find all N instances in a long document").

| model | general index | recall (overall) | recall (multi-contract) | $/backlog |
|---|---|---|---|---|
| incumbent parser | — | 59% | 44% | $0 |
| free-tier | 37.8 | 99% | 100% | $0 |
| cheap-a | 41.2 | 99% | 100% | ~$2 |
| cheap-b | 49.9 | 74% | 65% | ~$4 |
| mid-a | 51.2 | 100% | 100% | ~$4 |
| mid-b | 55.0 | 99% | 100% | ~$10 |
| large-a | 57.1 | 100% | 100% | ~$86 |
| large-b | 60.7 | 100% | 100% | ~$290 |

**Key findings:**
1. **Composite index failed to predict performance:** `cheap-b` (index 49.9) scored 74%, worse than `free-tier` (37.8, 99%). Checking index weights explained why: only 12.5% of the composite measured long-context + instruction following.
2. **Aggregate masked the signal:** All models scored ~96% on single-contract docs (which dominated corpus volume); all separation occurred in the multi-contract bucket.
3. **Selection succeeded, proxy failed:** `free-tier` matched a 100× pricier model, and independent labels exposed major holes in the incumbent dataset (44% multi-contract recall). However, because only **one** candidate (`cheap-b`) failed, there was no multi-model ordering to validate a proxy benchmark — Step 6 required disagreement audits instead.

## Failure Modes

### Broken Harness Producing Fake Orderings
- **0% is never capability:** Even weak models catch obvious items. 0% means rejected requests, unparseable output, or swallowed exceptions.
- **Assert clean completions:** Check finish/stop reasons on every API response; route errors, rate limits, and truncations to retry queues instead of scoring them as 0.
- **Expect provider/gateway schema quirks:** Models differ on JSON-schema mode support, requiring literal `"json"` in prompts, ignoring response schemas, or failing only on long inputs.
- **Inspect per-item failure shape:** 22% spread evenly across items indicates capability limits; 100% on 3 items and 0% on 12 indicates a harness/limit bug. Check whether recall drops past a fixed token position (truncation).
- **Flag impossible results:** Accuracy rising as inputs degrade, or counts matching exact item totals, indicate apparatus bugs.

### Incomplete Ground Truth
- **Compute inter-annotator agreement:** If two labellers disagree on 8/92 items, the merged set is ~91% self-consistent and items missed by both remain invisible.
- **Adjudicate every disagreement against the source** before reporting precision.
- **Harden saturated eval sets:** Add difficult, edge-format, and annotator-disagreement cases once models hit 100%.

### Statistical & Metric Traps
- **Insufficient discrimination:** One failing model supports a one-time pick, not a proxy benchmark. Flat results mean the candidate floor is above task difficulty — sample cheaper/older models or harden the bucket.
- **Small-`n` limits (rule of three):** 0 misses in `n=92` implies a 95% upper bound of `3/92 ≈ 3.3%` miss rate (true recall anywhere in 96.7–100%). Distinguishing 99% from 99.9% requires thousands of items.
- **Recall-only gaming:** Emitting every candidate string yields 100% recall. Always verify precision before shipping so cost isn't shifted from API spend to human triage.
