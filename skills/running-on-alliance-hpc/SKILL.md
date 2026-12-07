---
name: running-on-alliance-hpc
description: Run compute, GPU/vLLM, and Slurm job-array workloads on Digital Research Alliance of Canada HPC clusters (Fir, Narval, Nibi, Rorqual, Trillium, PAICE), covering sbatch scripts, GPU/MIG requests, module+virtualenv+wheelhouse setup, code/data sync, and job diagnostics.
---

# Running on Alliance Canada HPC Clusters

Assumes target cluster is already chosen (if not, use `choosing-an-alliance-cluster`).

## Operating Rules

1. **You cannot drive the cluster directly.** Interactive SSH requires MFA (automation `robot.*` nodes require separate constrained CCDB keys — never assume they exist). Do all code, config, and script edits locally; output exact commands for the user to run; wait for pasted `sq`/`sacct`/log output before diagnosing.
2. **Verify volatile facts via `alliance-docs` MCP.** `docs.alliancecan.ca` blocks automated web fetches. Use `search_docs` then `get_page_content(slug=...)` (key slugs: `<Cluster>`, `Using_GPUs_with_Slurm`, `Multi-Instance_GPU`, `Allocations_and_compute_scheduling`, `Standard_software_environments`, `VLLM`, `Huggingface`, `Trillium_Quickstart`). Trust live MCP docs over hardcoded numbers here.
   - Public no-auth streamable-HTTP endpoint: `https://alliance-docs-mcp.fly.dev/mcp/` (`https://github.com/carte-uoft/alliance-docs-mcp`). If not connected, offer to help configure it (do not auto-install without approval); otherwise proceed and flag numbers as potentially stale.

## First-Time User Setup (CCDB)

Before first SSH (`https://ccdb.alliancecan.ca`; MCP slugs `Getting_started`, `Multifactor_authentication`, `SSH_Keys`):
1. Enroll MFA (required for all interactive SSH).
2. Request cluster access (`Resources -> Access Systems`, ~1 h propagation; PAICE clusters require `aip-` RAP + PAICE declaration).
3. Upload an SSH public key (`My Account -> SSH Keys`, propagates in ~30 min; mandatory on Trillium, Killarney, and automation nodes).
4. Separate **username** (`ssh <user>@<cluster>.alliancecan.ca`) from Slurm **`--account`** (`def-<pi>`, `rrg-<pi>`, `rpp-<pi>`, `aip-<pi>`; check via `sacctmgr show assoc user=$USER format=account%30`).

## Execution Workflow

Follow in order so errors surface before consuming GPU/CPU allocations:

1. **Sync code with git, gitignored data/secrets with rsync.**
   - First time: clone repo on login node into `/project` or `/scratch` (login nodes always have internet).
   - Before telling the user to `git pull --ff-only`, verify the commit is pushed: `git fetch origin && git rev-list --count origin/main..HEAD` must output `0`.
   - `git pull` never updates gitignored files (`data/`, `.env`); `rsync` those explicitly from the local machine. If `core.fileMode=false` locally, set executable bits with `git update-index --chmod=+x <script>`.

2. **Build environment and prefetch weights on a login node (once, idempotent).**
   - No conda. Load `StdEnv` (`StdEnv/2026` or `StdEnv/2023`; check cluster/wheel compatibility) + toolchain + system modules (`opencv`, `arrow`, `mpi4py`, `cuda`) -> `virtualenv --no-download` -> `pip install --no-index` from wheelhouse.
   - Prefetch Hugging Face models to `$SCRATCH/hf` on the login node with `HF_HUB_DISABLE_XET=1 hf download --max-workers=1 <model>` (`hf_xet` fails on Alliance systems), then run offline (`HF_HUB_OFFLINE=1`). Details in `gpu-vllm-reference.md`.

3. **Request the smallest GPU/MIG that fits.**
   - Standardize on `--gpus-per-node=<model>:<count>` (official syntax; prevents `--gpus=N` cross-node scatter and replaces `--gres=gpu:...`). Never mix `--gpus=` and `--gpus-per-node=` across `#SBATCH` and CLI.
   - Use MIG slices where available (Fir, Narval, Nibi, Rorqual; max 1 MIG/job) for lower RGU and faster backfill. Match CPU/RAM to cluster bundle ratios (`gpu-vllm-reference.md`). Note Fir uses full MIG names (`nvidia_h100_80gb_hbm3_*`); Nibi/Rorqual accept `h100_*` short names.

4. **Right-size `--time` and check cluster state.**
   - Inspect before submitting: `partition-stats` (never poll in a loop), `sshare -l -A <account>_cpu -u $USER` (or `_gpu`; `_cpu`/`_gpu` suffix required), `diskusage_report`.
   - Set `--time` from a real measurement + 20–30% buffer (do not over-pad: walltime partitions nest, so shorter jobs qualify for more nodes and backfill sooner).

5. **Design for resumability (and resubmittable arrays).**
   - Append incrementally (JSONL/parts), skip completed keys, and write a config+input hash header that refuses to append on mismatch.
   - For job arrays: pack units so tasks run ≥~30–60 min (Alliance discourages very short array tasks due to per-task dispatch load), stay well under `MaxSubmit`, and omit `%N` throttles unless rationing scarce resources. Namespace outputs by `$SLURM_ARRAY_JOB_ID`, resume across all output files, and key by semantic identity (`slurm-ops-reference.md`).

6. **Smoke-test one small shard before scaling.**
   - Run a short (15–30 min) real job to verify paths, modules, MIG/vLLM flags, and measure real hardware throughput + startup overhead.
   - Local tests in a superset venv miss cluster-only import/unpickle failures. Prefer dependency-free boundary formats (`.npz`, Parquet, JSONL) over pickle.

7. **Monitor and diagnose by signal.**
   - Use `sq` / `squeue`, `sacct -X`, `reportseff` / `seff`, and `slurm-<jobid>.out`.
   - Fast failure (~10–60 s) = startup/env/path error (read traceback). Repeated identical failures = env mismatch (reproduce locally, stop resubmitting). `TIMEOUT` after hours = raise `--time` and resume.

## Quick Reference

```bash
# Storage & cluster state (do not poll partition-stats or squeue in a loop)
diskusage_report
partition-stats
sshare -l -A <account>_cpu -u $USER        # _cpu or _gpu suffix required
oops [dir]                                 # Nibi only: 30-min snapshots (/home, /project)

# Modules & wheelhouse
module spider <name>
module load StdEnv/2023 gcc python/3.12 opencv cuda   # or StdEnv/2026 where wheels match
avail_wheels 'vllm*'

# Submit (CLI flags override #SBATCH)
sbatch --account=def-<pi> --gpus-per-node=h100_2g.20gb:1 --cpus-per-task=4 --mem=62G --time=0-06:00 job.sbatch
sbatch --nodes=1 --gpus-per-node=h100:4 ...
scontrol update JobId=<arrayid> ArrayTaskThrottle=0   # lift self-throttle in flight

# Monitor & forensics
sq                                         # shorthand for squeue -u $USER
squeue -u $USER --format="%.10i %.30j %.8T %.10M %R"
sacct -u $USER -X --format=JobID,JobName%18,State,Elapsed,ReqTRES%45,ExitCode,Start,End -S today
reportseff -u $USER --since d=3 --format +ReqMem,MaxRSS
seff <jobid> ; scancel <jobid>
```

**Storage tiers:** `$HOME` small, backed up (code/configs); `$SCRATCH` large, unbacked (outputs/caches; 60-day purge on most clusters, Nibi 1 TB soft/60-day grace); `/project/def-<pi>` shared, backed up (static datasets); `$SLURM_TMPDIR` fast node-local per-job temp (**RAM disk on Trillium**, where `$HOME`/`$PROJECT` are also **read-only** on compute nodes). Keep many-small-file caches off `$HOME`/`$PROJECT` inode quotas.

## Reference Files

- Load **`gpu-vllm-reference.md`** before any GPU/MIG/vLLM/PyTorch job (specifiers, RGU/CPU/RAM bundles, wheelhouse/dummy-wheel recipe, HF prefetch, vLLM env vars, MIG UUID patch).
- Load **`slurm-ops-reference.md`** for sbatch templates, git/rsync transfer recipes, job-array sizing/resubmittability, `partition-stats`/`sshare` caveats, monitoring, and the troubleshooting table.
