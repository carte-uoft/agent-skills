# Worked example and failure modes

**Load this when:** running the protocol in `SKILL.md` for the first time, diagnosing a bake-off
whose results look wrong, or deciding whether a measured ordering is trustworthy enough to
generalize from.

Models below are named by tier (`free-tier`, `cheap-a`, …) rather than by product name, on purpose.
The ordering and the shape of the result are the transferable content; specific model names and
prices go stale within months, and a named model in a worked example gets copied into a real
decision long after it stopped being the right answer. Populate your own candidate set from your
provider's or gateway's current model list.

---

## The case

**Task.** From long public-body board reports, extract every organization that submitted a bid,
with the amount and the contract it applies to. A backlog of ~2,400 documents, run repeatedly as
new documents are published — so this is repeated selection, and worth the protocol.

**Token shape.** ~4,500 tokens in, ~700 out. Measured ratio **5.9:1**, which is not the ratio the
published cost-per-request figures assume. Pricing the backlog on the real ratio changed the
relative ordering of providers.

**Incumbent.** A hand-written rule-based parser. Free, two years in production, and — importantly
— the thing that generated the existing published dataset. That last fact is what makes it
unusable as a reference set (see below).

## Step 2 — the candidate set

Eight candidates spanning **free to ~$290** for the full backlog, sampled off the price/performance
front of a general index and deliberately extended downward past it. The general index scores
spanned 37.8 → 60.7.

## Step 3 — ground truth

Two people labelled 15 documents from scratch: ~92 organizations with per-contract attribution.
Blind to any machine output, and blind to the incumbent parser's output.

Scoring against the parser instead would have been the fatal shortcut. The parser would score 100%
by construction, and every organization a model correctly found that the parser had missed would
be charged against the model as a false positive — the metric would actively penalize being right.
Because the labels were built independently, the run also produced a second, more valuable finding:
the published dataset had holes in it, which is a backfill problem bigger than the tooling decision.

Recall is the headline number here, because two labellers working from long documents may
under-cover. Every disagreement was adjudicated against the source PDF before any precision figure
was believed.

## Step 4 — the table, per bucket

The bucket is **how many distinct contracts a document covers** — a structural property, chosen
because the task's real demand is "find all N instances in a long document."

| model | index score | recall, overall | recall, multi-contract | $/backlog |
|---|---|---|---|---|
| incumbent parser | — | 59% | **44%** | free |
| free-tier | 37.8 | 99% | 100% | **$0** |
| cheap-a | 41.2 | 99% | 100% | ~$2 |
| **cheap-b** | **49.9** | **74%** | **65%** | ~$4 |
| mid-a | 51.2 | 100% | 100% | ~$4 |
| mid-b | 55.0 | 99% | 100% | ~$10 |
| large-a | 57.1 | 100% | 100% | ~$86 |
| large-b | 60.7 | 100% | 100% | ~$290 |

### What this table shows

**The general index does not predict task performance.** It spans 37.8 → 60.7 and produces a flat
99–100% line with a single outlier — and the outlier is *not* the cheapest model. `cheap-b` at
index 49.9 scores 74%, below two cheaper models at 37.8 and 41.2. Any selection made by reading
down the index would have been wrong.

**The overall column nearly hid the whole result.** Every model scored ~96% on single-contract
documents; those documents dominate the corpus, so they dominate the aggregate. The spread lives
entirely in the multi-contract bucket: 100% for most, 65% for `cheap-b`, 44% for the incumbent.
Without the split, `cheap-b` looks like a 74% model of unclear character. With it, the competence
being bought is named precisely — *find all N instances in a long document*, not *reason well*.

**The incumbent's real error rate became visible.** 44% on multi-contract documents, after two
years in service, is not something the team knew before ground truth existed.

**Practical outcome.** A free model does the task at 99%. The most expensive candidate — 100× the
price — does no better. The measurement paid for itself on step 4 alone.

### Why the index misled: check the composite's own weights

The first place to look for a proxy benchmark is inside the composite you were misled by. This
index weights long-context reasoning at **6.25%** and instruction-following at another **6.25%**.
This task is essentially only those two — **12.5% of the index** — while the other 87.5% measures
agentic work, coding, and scientific reasoning the task never touches. That alone explains the
flat line.

## Where this example stops — and why that matters

**The protocol could not be completed.** Step 6's proxy benchmark needs several models spread
across the measured metric. Here, exactly **one** model discriminated. One failure is not an
ordering; picking the benchmark that happens to rank `cheap-b` low is curve-fitting to a single
point, and with one degree of freedom many benchmarks would "match" by chance.

Completing it would have required deliberately testing candidates *expected to fail* — extending
below `free-tier` in capability until several models separated. That is the same instruction as
step 2, and this run under-did it: eight candidates, but seven of them above the task's floor.

The selection was still correct and still cheap. **A protocol that produces the right pick without
producing a reusable proxy has done most of its job** — the proxy is the amortisation, not the
answer.

---

## Failure modes

### A false ordering from a broken harness

The dangerous one, because it silently selects the wrong proxy benchmark and looks exactly like a
capability difference. A model scoring 0% because it rejected your request format, or 22% because
your retry loop had no backoff, will publish as a finding about model quality.

- **0% is never a capability signature.** A genuinely weak extractor still catches the obvious
  instance in the first paragraph. Zero across every item means no parseable output at all.
- **Make a failed call say so loudly.** An API error caught and scored as zero is the single most
  common source of fake orderings. Assert on the finish/stop reason of every response; route
  anything that is not a clean completion to a retry list rather than into the score.
- **Expect provider-specific request handling**, especially through a single gateway. Some models
  reject JSON-schema mode, some require the literal word "json" in the prompt, some accept a
  response schema and ignore it, some fail only on the long inputs that are the point of the task.
- **Check the shape of the failure before believing it.** 22% spread evenly across every item is a
  skill gradient; 100% on three items and 0% on twelve is a failure mode. Check whether recall
  collapses past a fixed token position — that is truncation, not weakness.
- **Treat any impossible result as an apparatus bug until proven otherwise**: accuracy rising as
  input degrades, or a round number suspiciously equal to the item count.

### Ground truth that is itself incomplete

If your labellers miss things, a model that finds them is penalized. Two checks:

- **Compute inter-annotator agreement** — it is already sitting in your data. If two labellers
  disagreed on 8 of 92, "100% against the merged set" is a claim about a reference that is ~91%
  self-consistent, and the set is implicitly scoped to what two humans reliably agree on. Items
  both labellers missed are invisible: neither a miss nor a false positive.
- **Adjudicate every disagreement against the source** before reporting precision.

A reference set on which every model scores 100% contains no future information. Grow it with hard
cases specifically: the items that were annoying to label, the ones the labellers disagreed on,
unusual formats.

### Too little discrimination

One failing model is enough to select with, not enough to generalize from. Do not pick a proxy
benchmark off it.

### No discrimination at all

Every candidate scores the same. This is a statement about your candidate set, not about the
models. Extend the set downward until something fails, or harden the bucket. You cannot identify a
correlated benchmark from a flat line.

Note the statistics before concluding anything: with 92 items and zero misses, the rule of three
puts the 95% upper bound on the miss rate at ~3.3%, so true recall could be anywhere from ~96.7%
to 100% for every model in the table. Separating 99% from 99.9% needs thousands of labelled items,
not ninety.

### Recall-only scoring is gameable

A model that emits every candidate string in the document scores 100% recall. If recall is your
headline number — and against under-covering labels it should be — you still need the precision
column before shipping, or you have moved the cost from API spend to human triage.

---

## Why the economics work

Direct measurement is *more* accurate than any proxy — the task is its own best benchmark. The
only reason not to measure everything is throughput: there are hundreds of models and they change
weekly.

So the protocol spends measurement once to buy a cheap, reusable predictor. Ground truth is the
expensive part — the inference is not. Once ground truth exists, testing one additional candidate
costs cents and minutes, which is why the disagreement audit in step 6 is usually the right default
and the proxy benchmark is reserved for narrowing hundreds of models to a handful.
