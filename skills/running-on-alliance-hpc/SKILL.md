---
name: running-on-alliance-hpc
description: Use when running experiments, jobs, or code on Digital Research Alliance of Canada HPC clusters (Nibi, Fir, Narval, Rorqual, Trillium) — writing Slurm sbatch jobs, sizing and throttling job arrays, requesting GPUs/H100s/MIG slices, setting up module+virtualenv+wheelhouse environments, running vLLM or PyTorch on cluster GPUs, staging code and data to the cluster, or diagnosing failed/pending Slurm jobs.
---

# Running on Alliance Canada HPC clusters

## Overview

The Digital Research Alliance of Canada (formerly Compute Canada) clusters — Fir, Narval, Nibi, Rorqual, Trillium, and the AI-dedicated PAICE clusters — share a **Slurm** scheduler, **Lmod** module system, `StdEnv` environments, and a prebuilt **wheelhouse**. This skill is the hard-won workflow for getting compute (especially GPU/vLLM) jobs to run reliably. The workflow is **cluster-general**; the things that vary between clusters — GPU model, MIG availability, scratch-purge policy, whether compute nodes have internet — are flagged throughout. Command examples use H100/MIG specifiers (Fir/Nibi/Rorqual); A100 clusters (Narval) and L40S/H200 clusters differ in the *specifiers*, not the *method*.

**Pick the cluster first.** If which cluster to run on isn't already settled, that's its own decision — **RELATED SKILL: `choosing-an-alliance-cluster`** (GPU fit, allocation, MIG, data locality, queue). Everything below assumes you've chosen one.

**Core operating principle — you cannot drive the cluster directly.** Alliance enforces **MFA on interactive SSH**, so an assistant/agent/CI **cannot `ssh`, `rsync`, or `sbatch` non-interactively**. Your job is to:
1. Do everything that *can* be done off-cluster yourself (write code, sbatch scripts, configs, analysis, reports).
2. Emit the **exact commands** the human runs on the cluster.
3. **Never assume a cluster command ran** — wait for the human to paste back `squeue`/`sacct`/log output before reasoning about results.

(Some clusters offer a headless automation node — e.g. `robot.nibi.alliancecan.ca` — for genuinely non-interactive jobs, but it needs separate key setup; don't assume it.)

**Authoritative facts change — look them up via the `alliance-docs` MCP.** Quotas, RGU/billing values, MIG profile names, and module versions drift. The official wiki (`docs.alliancecan.ca`) is the source of truth but **blocks automated web access**, so the **`alliance-docs` MCP** is the machine-readable way to query it: `search_docs`, then `get_page_content` (key pages: your cluster's own page — e.g. `Nibi`, `Fir`, `Narval`, `Rorqual` — plus `Using_GPUs_with_Slurm`, `Standard_software_environments`, `National_systems`). Trust it over any hardcoded number in this skill.

**If the `alliance-docs` MCP is not connected, _offer_ to install it — only offer; do not install it without the user's go-ahead.** It's a public, no-auth streamable-HTTP server ("Alliance Docs"). In **Claude Code**:

```
claude mcp add --transport http alliance-docs https://alliance-docs-mcp.fly.dev/mcp/
```

(Add `-s user` to make it available in every project, not just this one.) **Other runtimes:** register an HTTP/streamable MCP server at `https://alliance-docs-mcp.fly.dev/mcp/`. If the user declines (or you're mid-task), fall back to the values in this skill and flag that they may be stale.

## When to use

- Writing or editing an sbatch script, choosing GPU/CPU/memory/time for a job.
- Fanning work out across a **job array** — how many shards, whether to throttle, how to resume/resubmit it. **See "Parameter sweeps and job arrays" in `slurm-ops-reference.md`.**
- Setting up a Python environment (modules + virtualenv + wheelhouse) for the cluster.
- Running vLLM, PyTorch, or other GPU workloads — **read `gpu-vllm-reference.md`**, the gotchas there cost the most time.
- Staging code/data onto the cluster or pulling results back.
- A job `FAILED`/`TIMEOUT`/sits `PENDING` and you're diagnosing why — **see the troubleshooting table in `slurm-ops-reference.md`**.

## First-time setup (once per person, before your first SSH)

New to the Alliance? Three things happen in **CCDB** (`https://ccdb.alliancecan.ca`), not the shell, and **all must be done before you can log in**. If unsure of the current steps, look them up via the `alliance-docs` MCP (`Getting_started`, `Multifactor_authentication`, `SSH_Keys`):

1. **Enroll MFA** — a second factor is mandatory on every interactive SSH login.
2. **Request access to the specific cluster** (Resources → Access Systems → select cluster → "I request access"). Holding an allocation does **not** auto-grant access; propagation takes up to ~1 h. *Which cluster? →* **`choosing-an-alliance-cluster`**.
3. **Register an SSH key** (My Account → SSH Keys — the Alliance uses a central CCDB key registry, not per-host `authorized_keys`), or plan to log in with your CCDB password + MFA.

**Know your two names** — they differ and you use both: your **login username** is personal (chosen at signup, e.g. `ssh <user>@<cluster>.alliancecan.ca`); your **account** is your PI's allocation group `def-<pi>` (e.g. `--account=def-smith`). Confirm the exact account string on the cluster with `sacctmgr show assoc user=$USER format=account%30`.

## The campaign workflow

Every run, in order. Each step exists to surface a failure — or produce a measurement — *before* it costs allocated compute.

1. **Deliver code with git, data with rsync.** *First time:* on a login node, **`git clone` your repo** into `/project` or `/scratch` and authenticate git once (HTTPS + a GitHub token, or an SSH key generated on the cluster) — login nodes always have internet. *Every time after:* **tracked file changed → `git pull --ff-only`; gitignored file (data, `.env`) changed → `rsync`.** `git pull` cannot carry gitignored paths — confusing the two causes the classic stale-data crash (new code against old data, dies on a missing key/file). First-time git auth + resume-safe rsync of huge files are in `slurm-ops-reference.md`.

   **Before you tell the human to `git pull`, prove the commit is on the remote:** `git rev-list --count origin/main..HEAD` must print `0` (after `git fetch`). Never infer "it auto-pushed" from one past observation — an unpushed commit turns into a confusing cluster-side debug session against stale code. Same discipline for any patch you apply *to* files: `str.replace()`/`sed` silently no-op when the target text has moved (a formatter reflowed it), and a script that doesn't assert will print success having changed nothing — assert the substitution took, or use a real editor. And `--chmod=+x`/`chmod +x` never reaches the index when `core.fileMode=false` (common on exFAT checkouts), so the sbatch script lands non-executable on the cluster: use `git update-index --chmod=+x <file>`.

2. **Stage everything heavy on a *login node*, before any GPU allocation.** Build the venv, run model-free tests, and pre-download weights on the login node. A broken wheel or a 40-minute checkpoint download should surface for free — never 10 minutes into a 4×H100 allocation. Make this step **idempotent** (reuse the env if present; `hf download` resumes).

3. **Build the environment the Alliance way** (no conda): `module load` first, then `virtualenv`, then `pip --no-index` from the wheelhouse. Some system-ish deps (**opencv, pyarrow, mpi4py**) must come from a **module**, not pip — the wheelhouse serves a dummy wheel that always fails. Full recipe and traps in `gpu-vllm-reference.md`.

4. **Right-size the request** (four levers, highest-leverage first). **For a job array, size it from the smoke trial (step 7), not from your laptop** — the shard count is arithmetic on numbers only a real shard on the real hardware can give you; run step 7 first, then come back. Formula in `slurm-ops-reference.md`.
   - **(a) Cut the *work* before the wall-clock** — fewer permutations/samples often reproduces the result in half the time.
   - **(b) Estimate `--time` from a measured rate + a modest 20–30% buffer.** Do **not** over-pad: a 5 h job requested at 8 h backfills *later* than at 7 h (long limits don't fit short gaps). Resumable jobs (step 6) make guessing low cheap — err short. Shorter `--time` also unlocks *more nodes*: walltime partitions nest, so a ≤3 h job can run on every node that accepts 12 h / 24 h / 72 h / 7 d.
   - **(c) Match CPU/mem to the GPU.** See the per-tier table in `gpu-vllm-reference.md`. Over-asking only delays scheduling.
   - **(d) Ask the cluster what's free instead of guessing** — `partition-stats` (idle nodes + queue depth per walltime partition), `sshare -l -A <account>_cpu -u $USER` (fairshare), `diskusage_report`. Gotchas and how to read them in `slurm-ops-reference.md`.

5. **Choose the GPU: smallest slice that fits.** Where **MIG** is available (Fir, Narval, Nibi, Rorqual — *not* Trillium or the PAICE clusters), a model that fits a MIG slice should take one — slices cost fewer RGU and **backfill far sooner** than a whole GPU. Slice sizes are GPU-specific (H100: ~10/20/40 GB; A100 on Narval differs). Whole/multi-GPU only when the model needs it, and then pin **`--nodes=1`** (a bare `--gpus=N` may scatter across nodes and break tensor-parallel jobs). Per-cluster GPU specifiers, sizing table, and the `--gpus`-mixing rejection are in `gpu-vllm-reference.md`.

6. **Make the job resumable — and, for arrays, *resubmittable*.** Append results incrementally and skip done units, so a `TIMEOUT` loses nothing (just resubmit the same command). Write a header hashing the config + input set and **refuse to append on mismatch** — this catches stale output files in 10 s instead of producing garbage. Arrays need three more properties so you can resubmit *while the old array is still running* and grow the grid without discarding work: namespace outputs by `$SLURM_ARRAY_JOB_ID`, resume against **all** output files (not just this task's), and key results by semantic identity, not shard position. Detail in `slurm-ops-reference.md`.

7. **Smoke-test one real shard, then size, then launch.** A 5-item, 30-minute job catches ~90% of failures (bad path, stale data, env var, OOM, MIG/spawn issues) for almost nothing and backfills immediately. It is also your **measurement**: per-unit cost on the real hardware (which can beat a laptop extrapolation by tens of percent) and startup overhead (`task elapsed − summed unit work` — module load + venv + data load, typically tens of seconds). Feed both into the array-sizing formula in step 4. Only then submit the full run.

   **Know what your local tests *cannot* catch.** If your laptop environment is a superset of the cluster venv, a local pass proves nothing about the cluster: code that unpickles objects whose class lives in a package the cluster deliberately lacks passes locally every time and dies identically on every cluster task. Either simulate the difference (a `sys.meta_path` blocker that makes the module unimportable) or accept that the cluster is your first real test — and prefer **dependency-free interchange formats at the cluster boundary** (`.npz`, parquet, JSONL over pickle), which deletes the whole failure class.

8. **Monitor and, on failure, diagnose by signal.** `sacct` for the *state*, the `slurm-<jobid>.out` log for the *traceback*. Died in ~1 min → startup error (read the log, don't guess). Ran for hours then `TIMEOUT` → under-budgeted, just resume. Commands and failure-signature heuristics in `slurm-ops-reference.md`.

## Quick reference

```bash
# storage / quota / recover deleted home|project file (30-min snapshots)
diskusage_report ;  oops [dir]
# what's actually free right now (don't guess; don't poll partition-stats in a loop)
partition-stats                         # idle nodes + queue depth per walltime partition
sshare -l -A <account>_cpu -u $USER     # fairshare — the _cpu/_gpu suffix is REQUIRED
# modules: find one + its prereqs, then load StdEnv + toolchain BEFORE the venv
module spider <name>
module load StdEnv/2023 gcc python/3.12 opencv cuda
avail_wheels 'vllm*'                       # what the wheelhouse has
# submit / override resources on the CLI (CLI flags beat #SBATCH defaults)
sbatch --account=def-<pi> --gpus=h100_2g.20gb:1 --cpus-per-task=4 --mem=62G --time=0-06:00 job.sbatch  # H100 MIG slice; on Narval use a100/a100_*g.* specifiers
sbatch --nodes=1 --gpus=h100:4 ...         # multi-GPU: pin to one node
sbatch --array=0-511 ...                   # 512 shards, NO %N throttle unless you must ration
scontrol update JobId=<arrayjobid> ArrayTaskThrottle=0   # lift a throttle in flight, no resubmit
# monitor / forensics
squeue -u $USER --format="%.10i %.30j %.8T %.10M %R"     # %R shows (JobArrayTaskLimit) = self-throttled
sacct -u $USER -X --format=JobID,JobName%18,State,Elapsed,ReqTRES%45,ExitCode,Start,End -S today
seff <jobid> ;  tail -f slurm-<jobid>.out ;  scancel <jobid>   # scancel -u $USER kills ALL
```

Storage tiers (look up current numbers via the `alliance-docs` MCP): `$HOME` small+backed-up (code); `$SCRATCH` large, **not** backed up (data, caches, outputs — Nibi: no age-purge under 1 TB soft / 20 TB hard; **other clusters age-purge at ~60 days**); `/project/def-<pi>` group quota, backed up (durable shared data); `$SLURM_TMPDIR` node-local, per-job. Keep many-small-file venvs/caches **off** `$HOME`/`$PROJECT` inode quotas — redirect onto `$SCRATCH`.

## Common mistakes

| Mistake | Reality |
|---|---|
| Trying to `ssh`/`sbatch` for the user, or assuming a job ran | MFA blocks non-interactive SSH. Emit commands; wait for pasted-back output. |
| Assuming all compute nodes do (or don't) have internet | It's **cluster-specific**: Nibi compute nodes have internet; most others are air-gapped. Prefetch on a login node either way (portable, faster, reproducible). |
| Hardcoding one cluster's GPU specifier everywhere | Specifiers differ per cluster (H100 vs `a100` vs `l40s`…). Use `choosing-an-alliance-cluster` + the per-cluster table; confirm with `avail_wheels`/the MCP. |
| `--gres=gpu:h100:1` | Documented form is `--gpus=h100:1`. `--gres=...` still works but isn't the current syntax. |
| Whole H100 for a small model | Use the smallest **MIG slice** that fits — cheaper and schedules sooner. |
| `pip install vllm` (no `--no-index`); pip-installing opencv/pyarrow | Use the wheelhouse (`--no-index`); load opencv/pyarrow as **modules** or pip's dummy wheel breaks the build. |
| Over-padding `--time` for safety | Shorter limits backfill sooner, and reach more nodes (partitions nest). Pad ~20–30%; lean on resumability. |
| Copying a `%N` array throttle from another script | `%N` rations *your own* tasks. It's only justified for genuinely scarce resources (full-GPU jobs); for small CPU tasks, fairshare + partition limits + MaxSubmit already arbitrate. `(JobArrayTaskLimit)` in `squeue` means **you** are the constraint. |
| Sizing the array from a laptop extrapolation | Only a real shard gives per-unit cost on the real CPU and the startup overhead. Size after the smoke trial (step 7), not before. |
| "A few big shards is more efficient" | Startup overhead is a *fraction*, and it stays trivial far longer than intuition suggests. Default to many small tasks; the ceiling is `MaxSubmit`, not efficiency. |
| Trusting a green local test to clear the cluster | A superset local env can't fail the way the cluster fails (missing package on unpickle). Simulate the gap, or use dependency-free formats at the boundary. |
| Telling the human to `git pull` without checking | `git rev-list --count origin/main..HEAD` must be `0`. Same for patches: assert the string replacement applied; `git update-index --chmod=+x` when `core.fileMode=false`. |
| Hardcoding quotas / RGU / GPU memory from memory | Look it up via the `alliance-docs` MCP — these change. Nibi H100 = 80 GB, not 94. |

## Related & reference

- **`choosing-an-alliance-cluster`** (sibling skill) — pick the cluster before you start: GPU model fit, MIG availability, allocation, data locality, queue.
- **`gpu-vllm-reference.md`** — GPU/MIG sizing table, multi-GPU placement, the `--gpus` mixing gotcha, and the full vLLM-on-Alliance gotcha set (spawn, flashinfer/deep_gemm, no-`nvcc` on compute nodes, the MIG-UUID patch, cache redirection). **Read before any GPU/vLLM job.**
- **`slurm-ops-reference.md`** — sbatch templates, resume-safe rsync, job-array sizing arithmetic and throttling, resumability/resubmittability + hashed-header hygiene, reading `partition-stats`/`sshare`, monitoring commands, failure-signature heuristics, and a real-incident troubleshooting table.
