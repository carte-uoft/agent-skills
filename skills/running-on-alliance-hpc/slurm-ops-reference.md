# Slurm jobs, data movement, resumability, and forensics

Companion to `SKILL.md`. GPU/vLLM specifics live in `gpu-vllm-reference.md`.

## Access points

Hostnames follow `<cluster>.alliancecan.ca`; the Nibi values below are the example — swap in `fir`, `narval`, `rorqual`, etc. (confirm a cluster's exact endpoints via the `alliance-docs` MCP page for that cluster).

- SSH / rsync / scp / sftp: `nibi.alliancecan.ca` (login nodes double as transfer nodes).
- Non-interactive automation, where offered (separate key setup): `robot.nibi.alliancecan.ca`.
- Globus collection (very large or inter-cluster): `alliancecan#nibi`.
- Web shell / desktop / JupyterLab: Open OnDemand (Nibi: `ondemand.sharcnet.ca`; other clusters have their own portal).

Login nodes: editing, git, short data prep, job submission — **no GPU, no heavy/long processes** (they get killed). All real compute goes through Slurm to compute nodes.

## Moving code and data

**Code = git; gitignored data/secrets = rsync.**

**First time — set up a git checkout on the cluster** (don't assume one exists). On a login node — login nodes always have internet, even on air-gapped clusters — clone your repo into `/project` (durable) or `/scratch`, authenticating git once. Two options:

```bash
ssh <user>@<cluster>.alliancecan.ca       # (MFA — a human does this)
mkdir -p ~/projects/def-<pi>/$USER        # on Nibi, /project subdirs are self-created — don't assume it exists
cd ~/projects/def-<pi>/$USER              # durable; or ~/scratch/$USER

# Option A — HTTPS + a GitHub Personal Access Token (create one at GitHub > Settings >
# Developer settings > Personal access tokens, `repo` scope; paste it when prompted for
# a password), cached so you aren't re-prompted every pull:
git config --global credential.helper 'cache --timeout=86400'
git clone https://github.com/<owner>/<repo>.git

# Option B — an SSH key generated ON the cluster, added to GitHub > Settings > SSH keys:
ssh-keygen -t ed25519 -C "<cluster>"      # accept defaults
cat ~/.ssh/id_ed25519.pub                 # paste this into GitHub, then:
git clone git@github.com:<owner>/<repo>.git
```

A private repo needs one of these once; a public repo clones with no auth. Set your `user.name`/`user.email` on the cluster too if you'll commit there.

**Verify the code is actually pushed before telling anyone to pull.** A cluster-side `git pull --ff-only` that silently gets stale code costs a full round-trip (submit → fail → diagnose → discover the commit was local). One command, run on your laptop:

```bash
git fetch origin && git rev-list --count origin/main..HEAD   # must print 0
```

Do not substitute an inference ("the hook auto-pushes", "I saw it push last time") for that count. Two adjacent traps in the same class:

- **String-replacement patches fail silently.** `str.replace()` returns the original string on no match, and `sed -i` exits 0 having changed nothing. If a formatter reflowed the target line, both replacements no-op and your patch script still prints "done". Assert the substitution took (`assert new != old`, or diff the file), or use a real editor.
- **`chmod +x` never reaches the index when `core.fileMode=false`** — the common setting on exFAT/case-insensitive checkouts. The sbatch script lands non-executable on the cluster. Fix: `git update-index --chmod=+x scripts/job.sbatch` (or always invoke it as `sbatch script.sbatch`, which doesn't need the bit).

**Every time after — tracked → git, gitignored → rsync.** Pull with `--ff-only` (fails loudly instead of merging over cluster-local edits); rsync only the gitignored files git can't carry.

```bash
# CODE / CONFIG (tracked) — git steps run on your laptop, then on the cluster
git commit -am "..."; git push           # on your laptop
ssh <user>@<cluster>.alliancecan.ca      # (MFA — a human does this)
cd <proj> && git pull --ff-only          # on the cluster

# DATA + RESULTS (gitignored): rsync only — git will NOT carry these.
# rsync runs FROM YOUR LAPTOP (the login node is also the transfer node):
rsync -av --exclude '.venv' --exclude env --exclude __pycache__ \
  --exclude .pytest_cache --exclude results \
  ./ <user>@<cluster>.alliancecan.ca:<proj>/             # push data up
rsync -av <user>@<cluster>.alliancecan.ca:<proj>/results/ results/   # pull results down
```

**The stale-data trap:** `git pull` updates code but cannot touch gitignored `data/`, so the cluster runs new configs against an **old dataset** and dies (e.g. `KeyError` on a filename that only exists in the new data). When data changes you must rsync it.

**Resume-safe rsync of one huge file** (e.g. a big dataset/checkpoint); run **from your laptop**, under `tmux`/`screen` so a dropped SSH session doesn't restart the transfer:
```bash
rsync -ah --partial --append-verify --mkpath --no-inc-recursive --info=progress2 \
  /local/path/big.parquet  <user>@<cluster>.alliancecan.ca:/scratch/$USER/<proj>/data/big.parquet
```
`--partial`+`--append-verify` resume then checksum the whole file; `--mkpath` makes missing dirs (rsync ≥ 3.2.3); `--no-inc-recursive --info=progress2` give one aggregate progress line. **Always verify after transfer** — size *and* semantics (e.g. `pq.read_metadata(f).num_rows`).

**Recover a deleted `$HOME`/`$PROJECT` file** from 30-min snapshots: `oops [dir]`, then `cp` the returned (read-only) path. Copying scratch→project with symlinks leaves links pointing at scratch — use `tar -cf - ./* | tar -C /project/.../dest -xf -`.

## sbatch template

Defaults sized for the smallest tier; override per run on the CLI (CLI flags beat `#SBATCH`).

```bash
#!/bin/bash
#SBATCH --account=def-<pi>
#SBATCH --gpus=h100_2g.20gb:1      # a 20 GB MIG slice by default
#SBATCH --cpus-per-task=4          # match the slice (see gpu-vllm-reference.md table)
#SBATCH --mem=62G
#SBATCH --time=0-06:00             # right-size: shorter backfills sooner
#SBATCH --output=slurm-%j.out      # (or %x_%j.out / .err to split by job name)
set -euo pipefail

module load StdEnv/2023 gcc python/3.12 opencv cuda   # SAME modules as setup
source env/bin/activate
export HF_HOME="${HF_HOME:-$SCRATCH/hf}"
# ... vLLM + cache env vars from gpu-vllm-reference.md ...
srun python scripts/run_eval.py --config "$1"          # srun so Slurm tracks the step
```

```bash
# smoke test: few items, short time -> backfills fast
sbatch --time=0-00:30 scripts/eval.sbatch configs/qwen3vl-4b.yaml 5
# a bigger tier
sbatch --gpus=h100_3g.40gb:1 --cpus-per-task=6 --mem=124G --time=0-12:00 scripts/eval.sbatch configs/qwen3vl-8b.yaml
# pass params without editing the template
sbatch --export=ALL,CONFIG_FILE=$CFG,VARIANT=fp8 scripts/eval.sbatch
```

## Ask the cluster what's free before guessing

```bash
partition-stats                        # idle/total nodes + queued jobs, per walltime partition
sshare -l -A <account>_cpu -u $USER    # your fairshare position
diskusage_report                       # quota headroom before you write 500 GB of output
```

- **The `_cpu`/`_gpu` suffix on the account is mandatory** for `sshare` — `-A def-smith` shows nothing useful, `-A def-smith_cpu` shows the real association.
- **An idle account reports meaningless fairshare.** With nothing queued or running you'll see `RawShares 1` and a `LevelFS` pinned near `0.0001`. Read `sshare` ~15 minutes *after* queueing something, not before.
- **Don't script `partition-stats` in a polling loop** — it's expensive for the scheduler. Run it when you're deciding, not on a timer.
- **Walltime partitions nest like Matryoshka dolls.** A job requesting ≤3 h is eligible for every node that serves the 12 h, 24 h, 72 h and 7 d partitions; a 7 d job only gets the 7 d nodes. The practical effect is large — on Nibi the ≤3 h CPU partition covered all 699 regular nodes with a single queued by-core job in front. Cutting `--time` under a partition boundary is often a bigger scheduling win than any priority tuning.

## Right-sizing `--time`

```
wall-clock ≈ (n_items × work_per_item) / throughput + model-load overhead
e.g. 2154 images × 2 perms × 4.4 s/call ≈ 5.3 h  →  request --time=0-07:00
```
Pad ~20–30% for per-call variance, **not** 50% — a 5.3 h job at 8 h backfills later than at 7 h. Because resumable jobs just continue on resubmit, under-budgeting costs one resubmit, not lost work; err short. Calibrate throughput on a few-thousand-item subsample, not a tiny one (ramp-up/drain skews small samples). If GPU utilization isn't pinned high during calibration, the GPU is CPU/IO-starved (e.g. JPEG decode) — add `--cpus-per-task`, don't add GPUs.

## Resumability + output hygiene

Append one row per unit and skip already-done units, so `TIMEOUT`/preemption loses nothing — resubmit the *same* command to continue:

```python
done = read_completed(results_path)                   # {(item, perm), ...}
todo = [p for p in range(cfg.n_perm) if (item, p) not in done]
for perm in todo:
    append_row(results_path, score(...))              # one JSON line per unit
```

Guard the output file against silent corruption — write a header hashing config + input set, and **refuse to append on mismatch**, before paying model-load cost:
```python
def ensure_header(path, cfg, input_hash):
    if path.exists():
        h = read_header(path)
        if h["config_hash"] != config_hash(cfg) or h["input_hash"] != input_hash:
            raise ValueError(f"{path}: produced by different config/inputs; delete or rename first")
```
Design results filenames around the *experiment* (distinct config name → distinct output file) so A/B variants never collide; make experiment knobs part of the config so the hash distinguishes them. Hash only **non-default** fields so adding a new optional knob doesn't invalidate existing files. **Clear stale checkpoints/parts before a fresh run** — leftover parts get merged into the new output. Because `rsync` excludes `results/`, the cluster's `results/` is *not* refreshed by a code sync; a stale same-named file there will either trip the guard (good) or, if you `rsync … results/ results/`, get pulled down and overwrite local expectations (sanity-check what you sync).

## Parameter sweeps and job arrays

For N independent configs needing *different* resources, submit N resumable jobs via a thin submitter; re-running it after a failure just resubmits and skips completed units. For homogeneous work, Slurm **job arrays** are idiomatic:
```bash
sbatch --array=0-511 ...     # 512 shards; inside: SHARD=$SLURM_ARRAY_TASK_ID
```

### Sizing the array — arithmetic, not taste

**The smoke trial is the measurement that sizes the array.** Run one shard first; it gives you three numbers you cannot get from your laptop:

1. **Per-unit cost on the real hardware.** Cluster CPUs are often much faster than a workstation — a Nibi Xeon 6972P beat a local box by ~35% on the heavy arms, turning a locally-extrapolated 33 CPU-hours into 21. Extrapolating from your laptop over-sizes the request.
2. **Startup overhead** = `task elapsed − summed unit work` (module load + venv activate + data load). Measured example: 3 m 49 s elapsed − 3 m 27 s of unit work ≈ **22 s**.
3. **Whether the environment actually works end to end** (see the preflight caveat below).

Then:

```
overhead_fraction = shards × startup / total_work
wall_clock       ≈ total_work / shards + startup
```

Worked from real numbers — 17,632 units × ~20 s ≈ **98 CPU-h**, startup 22 s:

| shards | wall clock | overhead |
|---|---|---|
| 64 | ~92 min | 0.4% |
| 512 | ~12 min | 3.2% |
| 900 | ~7 min | 5.6% |

**Overhead stays trivial far longer than intuition suggests — default to many small tasks.** The real ceiling is the scheduler's `MaxSubmit` (pending-or-running jobs per user; **1000** on Nibi — confirm yours via the `alliance-docs` MCP or `sacctmgr show assoc user=$USER format=account%30,MaxSubmitJobs`). **Each array task counts as one submission**, so leave headroom rather than pinning the limit — you'll want room to submit anything else.

### Never default a `%N` concurrency throttle

`--array=0-511%32` rations **your own** tasks against each other. That's justified when each task holds something genuinely scarce (a full H100 at ~12.2 RGU). It does **not** transfer to 2-core CPU tasks — fairshare, partition limits and `MaxSubmit` already arbitrate contention, so a copied `%32` just idles 480 of your shards behind 32 running ones.

**The tell:** `(JobArrayTaskLimit)` in the `%R` reason column of `squeue`. That means *you* are the constraint, not the cluster. Fix it in flight, no resubmit needed:

```bash
scontrol update JobId=<arrayjobid> ArrayTaskThrottle=0    # 0 = unlimited
```
(All held tasks become eligible immediately.) Throttle only to ration something genuinely scarce, and say in a comment what you're rationing.

### Make arrays resubmittable, not just restartable

Restartable = "resubmit the same command after a `TIMEOUT`." Resubmittable = "submit a *second, larger* array while the first is still running, and lose nothing." Three properties buy that:

1. **Namespace outputs by `$SLURM_ARRAY_JOB_ID`.** Otherwise resubmitting mid-flight means two arrays appending to the same file.
   ```bash
   OUT="$RESULTS/run_${SLURM_ARRAY_JOB_ID}_task_${SLURM_ARRAY_TASK_ID}.jsonl"
   ```
2. **Resume against *all* output files, not just this task's.** When the grid grows, shard assignment shifts — a unit computed by task 7 of the old array may land on task 231 of the new one. Globbing every output file is what let a grid expand 3,990 → 17,632 units without discarding a running array.
   ```python
   done = set().union(*(read_keys(p) for p in RESULTS.glob("run_*_task_*.jsonl")))
   ```
3. **Key results by semantic identity — `(arm, k, seed, rowset)` — never by position.** Then growing the grid is purely additive and every old result stays valid.

### Preflight must be able to fail the way the cluster fails

**If your local environment is a superset of the cluster venv, your local test cannot fail the way the cluster will.** The costliest instance: code that unpickled objects whose class lived in a package the cluster venv deliberately lacked. Every local test passed (the package exists locally); two cluster jobs died identically before the failure was reproduced locally by installing a `sys.meta_path` blocker that made the module unimportable.

Two responses, in order of preference:

- **Remove the dependency from the boundary.** Prefer dependency-free interchange formats for anything crossing to the cluster — replacing a 324 MB pickle with a 124 MB `.npz` deleted the entire failure class (and shrank the transfer). Parquet and JSONL do the same job for tables and records.
- **Simulate the difference** when you can't remove it — block the module in a local test so the import failure surfaces off-cluster:
  ```python
  import sys
  class Blocker:                       # deny-list one package, simulating the cluster venv
      def __init__(self, pkg): self.pkg = pkg
      def find_spec(self, name, path=None, target=None):
          if name == self.pkg or name.startswith(self.pkg + "."):
              raise ImportError(f"blocked (not installed on the cluster): {name}")
          return None                  # defer to the real finders
  sys.meta_path.insert(0, Blocker("mypkg"))
  ```
  (`find_spec`, not the `find_module`/`load_module` pair — that API was removed in Python 3.12, which is what the cluster runs.)

Otherwise, accept explicitly that **the cluster is your first real test** — and budget a round-trip for it rather than promising the human it's green.

## Monitoring and forensics

```bash
squeue -u $USER --format="%.10i %.30j %.8T %.10M %R"   # id, name, state, time, reason
squeue -u $USER --start                                # estimated start for PENDING jobs
sacct -u $USER -X --format=JobID,JobName%18,State,Elapsed,ReqTRES%45,ExitCode,Start,End -S today
seff <jobid>                                           # CPU/mem efficiency after completion
tail -f slurm-<jobid>.out                              # live log; tracebacks land here
scancel <jobid>                                        # scancel -u $USER kills ALL — careful
```
- `-X` = one row per job (hides `.batch`/`.extern` steps). `ReqTRES` distinguishes a MIG slice (`gres/gpu:nvidia_h100_80gb…`) from whole GPUs (`gres/gpu:h100=N`).
- **States:** `COMPLETED` (0:0), `FAILED` (non-zero), `TIMEOUT`, `OUT_OF_MEMORY`, `CANCELLED`, `PENDING`/`RUNNING`.

**Failure-signature heuristics:**
- Dies in ~10–60 s, `FAILED 1:0` → startup error (import, config parse, missing input, refused stale output, bad `HF_HOME`). **Read the log for the traceback — don't guess.**
- `Start=None`, `Elapsed=00:00:00`, `CANCELLED` → never ran (killed while `PENDING`). Several jobs sharing the *exact* cancel timestamp = a bulk `scancel`/maintenance flush, not a per-job fault.
- Ran for hours then `TIMEOUT` → under-budgeted; raise `--time` and resume.
- `OUT_OF_MEMORY` → smaller batch/model or bigger slice.
- **Two+ jobs die identically at the same point** → an *environment difference*, not flakiness. Stop resubmitting and reproduce the cluster's constraint locally (missing package, missing `nvcc`, missing path).
- Array tasks sit `PD` with reason `(JobArrayTaskLimit)` → **your own `%N` throttle**, not the cluster. `scontrol update JobId=<id> ArrayTaskThrottle=0`.
- Completed but output looks wrong → reconcile job `End` time with the output-file mtime; a stale file is the usual culprit.

## Troubleshooting table (real incidents)

| Symptom | Root cause | Fix |
|---|---|---|
| `FAILED` in ~1 min, log "Could not find nvcc" at vLLM init | MoE FlashInfer CUTLASS kernel JIT needs `nvcc`; compute nodes have only the driver | Force TRITON MoE: `VLLM_USE_FLASHINFER_MOE_FP16/FP8=0` |
| `FAILED` in ~54 s at model load | `HF_HOME` pointed at an empty path → cache miss | Point `HF_HOME` at the real weights cache + `HF_HUB_OFFLINE=1` |
| `FAILED` fast: "input not found: …parquet" | large input absent from scratch (missing migration / manual removal) | Re-upload from the off-cluster source of truth; add a prereq `ls`/row-count before submitting |
| New run mixes in stale rows | leftover parts/checkpoint from a prior run merged in | Clear parts + checkpoint + old output before a fresh run |
| Concurrent array tasks corrupt the venv | all tasks installed into the same venv path at once | Build the venv once on login; tasks only `source` it |
| Jobs stuck `PD` for ages | over-requested `--time` and/or many full-H100s competing | right-size `--time` for backfill (partitions nest — a shorter job reaches more nodes) |
| Array tasks `PD` with reason `(JobArrayTaskLimit)` | a copied `%N` throttle rationing your own tasks | `scontrol update JobId=<arrayjobid> ArrayTaskThrottle=0` — no resubmit needed |
| Two cluster jobs die identically on unpickle; all local tests pass | pickle references a class in a package the cluster venv lacks — a superset local env can't reproduce it | Ship `.npz`/parquet/JSONL across the boundary instead; or block the module locally via `sys.meta_path` |
| Cluster runs stale code after a "pull" | commit was never pushed | `git fetch && git rev-list --count origin/main..HEAD` must be `0` *before* asking for a pull |
| Patch script prints success, file unchanged | `str.replace()`/`sed` no-op on no match (formatter reflowed the target) | Assert the replacement applied, or use a real editor |
| `sbatch` script non-executable on the cluster | `core.fileMode=false` swallowed `chmod +x` | `git update-index --chmod=+x <file>` |
