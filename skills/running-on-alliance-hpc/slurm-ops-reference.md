# Slurm Operations, Transfers, Job Arrays, and Forensics

Companion to `running-on-alliance-hpc/SKILL.md`. GPU/vLLM specifics live in `gpu-vllm-reference.md`.

## Access & Login Node Rules
- Hostnames: `<cluster>.alliancecan.ca` (verify exact DTN/OOD/Globus endpoints via `alliance-docs` MCP or `choosing-an-alliance-cluster/cluster-spec-sheet.md`).
- Login nodes: editing, git, short prep, venv builds, model prefetch, job submission. **No GPUs, no heavy compute** (killed). Use Globus for multi-hundred-GB or inter-cluster transfers.

## Syncing Code and Data

**Tracked code -> git; gitignored data/secrets/results -> rsync (run from local machine).**

First-time cluster checkout (login node):
```bash
mkdir -p ~/projects/def-<pi>/$USER && cd ~/projects/def-<pi>/$USER   # /project subdirs are self-created on Nibi
# Auth once for private repos: HTTPS + PAT cache OR cluster-generated SSH key
git config --global credential.helper 'cache --timeout=86400'
git clone https://github.com/<owner>/<repo>.git
```

Before asking the user to pull on the cluster, verify the push locally:
```bash
git fetch origin && git rev-list --count origin/main..HEAD           # must print 0
```
If `core.fileMode=false` locally (e.g. exFAT), `chmod +x` won't stage; use `git update-index --chmod=+x scripts/job.sbatch` (or invoke via `sbatch script.sbatch`).

Routine sync:
```bash
# Cluster (tracked code)
cd <proj> && git pull --ff-only

# Local machine (gitignored data up / results down)
rsync -av --exclude '.venv' --exclude env --exclude __pycache__ \
  --exclude .pytest_cache --exclude results \
  ./ <user>@<cluster>.alliancecan.ca:<proj>/
rsync -av <user>@<cluster>.alliancecan.ca:<proj>/results/ results/
```

Resume-safe large file transfer (run locally inside `tmux`/`screen`):
```bash
rsync -ah --partial --append-verify --mkpath --no-inc-recursive --info=progress2 \
  /local/big.parquet <user>@<cluster>.alliancecan.ca:/scratch/$USER/<proj>/data/big.parquet
```
Verify file size and integrity (e.g. Parquet row count) after transfer.

**File recovery & symlinks:**
- On **Nibi**, `oops [dir]` locates deleted `/home`/`/project` files from 30-min snapshots (kept 2 weeks; copy out with `cp`). On other clusters, contact support for nightly backup recovery.
- Copying directories containing symlinks from `/scratch` to `/project` keeps links pointing at scratch; use `tar -cf - ./* | tar -C /project/.../dest -xf -`.

## sbatch Template & Overrides

Size defaults for the smallest tier; override via CLI flags (CLI beats `#SBATCH`):
```bash
#!/bin/bash
#SBATCH --account=def-<pi>
#SBATCH --gpus-per-node=h100_2g.20gb:1   # Fir: nvidia_h100_80gb_hbm3_2g.20gb:1; Narval: a100_3g.20gb:1
#SBATCH --cpus-per-task=4
#SBATCH --mem=62G
#SBATCH --time=0-06:00
#SBATCH --output=slurm-%j.out
set -euo pipefail

module load StdEnv/2023 gcc python/3.12 opencv cuda
source env/bin/activate
export HF_HOME="${HF_HOME:-$SCRATCH/hf}"
export HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1
# ... add vLLM/cache env vars from gpu-vllm-reference.md ...
srun python scripts/run_eval.py --config "$1"
```

```bash
# Smoke test (short walltime backfills fast)
sbatch --time=0-00:30 scripts/eval.sbatch configs/small.yaml 5
# Override tier + env vars without editing script
sbatch --gpus-per-node=h100_3g.40gb:1 --cpus-per-task=6 --mem=124G --time=0-12:00 \
  --export=ALL,VARIANT=fp8 scripts/eval.sbatch configs/medium.yaml
```
*Trillium note:* Submit from `$SCRATCH` (`$HOME`/`$PROJECT` are read-only on compute nodes), omit `--mem`, and request `--gpus-per-node=1` or `4`.

## Cluster State & Walltime Right-Sizing

```bash
partition-stats                        # idle/total nodes & queue depth per walltime partition (do NOT loop)
sshare -l -A <account>_cpu -u $USER    # fairshare (_cpu or _gpu suffix is mandatory)
diskusage_report                       # quota headroom
```
- **Idle-account `sshare` caveat:** With nothing queued/running, `LevelFS` reads ~`0.0001`. Check ~15 min after submitting.
- **Nested walltime partitions:** Shorter `--time` limits qualify for all longer-duration partitions (e.g. ≤3 h runs on 3 h, 12 h, 24 h, 72 h, and 7 d nodes). Crossing down a partition boundary often cuts queue time more than fairshare.
- **Walltime formula:** `(n_items * work_per_item) / throughput + startup_overhead`, padded 20–30%. Err slightly short when resumable. If GPU utilization stays low during calibration, work is CPU/IO-bound — increase `--cpus-per-task`, not GPUs.

## Resumability & Output Hygiene

Append per-unit records (JSONL) and skip completed keys on restart. Validate a config+input hash header before loading models:
```python
def ensure_header(path, cfg, input_hash):
    if path.exists():
        h = read_header(path)
        if h["config_hash"] != config_hash(cfg) or h["input_hash"] != input_hash:
            raise ValueError(f"{path}: config/input mismatch; remove or rename first")
```
- Include experiment name in output filenames so variants never collide; hash only non-default config fields so adding optional defaults preserves compatibility.
- Clear stale partial outputs/checkpoints before fresh runs. Remember `rsync` excluding `results/` leaves old remote outputs intact.

## Job Arrays

Use `--array=0-N` (`$SLURM_ARRAY_TASK_ID`) for homogeneous sweeps.

**Sizing:**
1. Measure `unit_time` and `startup = task_elapsed - sum(unit_work)` on one real smoke shard (not a workstation).
2. `wall_clock ≈ total_work / shards + startup`; `overhead_fraction = shards * startup / total_work`.
3. **Avoid tiny array tasks:** Alliance policy discourages tasks much shorter than ~1 h because each array task carries the same Slurm dispatch cost as a standalone job. Pack short units per task (loop or GNU Parallel) so each task runs ≥~30–60 min while staying under a convenient walltime partition (e.g. ≤3 h) and well below `MaxSubmit` (check `sacctmgr show assoc user=$USER format=account%30,MaxSubmitJobs`; e.g. 1000 on Narval/Rorqual/TamIA, 500 on Trillium).

**Throttling (`%N`):**
- Do not copy `--array=0-N%K` throttles onto ordinary CPU/MIG sweeps — fairshare and `MaxSubmit` already arbitrate contention. Throttle only to ration genuinely scarce resources (e.g. full H100s).
- `(JobArrayTaskLimit)` in `squeue %R` means your own throttle is holding tasks. Lift in flight without resubmitting:
  ```bash
  scontrol update JobId=<arrayjobid> ArrayTaskThrottle=0
  ```

**Make arrays resubmittable** (safe to launch an expanded array while an earlier one is still running):
1. Namespace output files by `$SLURM_ARRAY_JOB_ID`: `run_${SLURM_ARRAY_JOB_ID}_task_${SLURM_ARRAY_TASK_ID}.jsonl`.
2. On resume, union completed keys across **all** `run_*_task_*.jsonl` files (shard assignments shift when grid size changes).
3. Key results by semantic identity (e.g. `(arm, k, seed)`), never shard index.

## Local/Cluster Environment Parity

Tests passing in a superset local venv do not catch missing cluster packages (e.g. unpickling a class whose package is absent on the cluster).
1. **Best:** Use dependency-free interchange formats (`.npz`, Parquet, JSONL) across the local/cluster boundary.
2. **Fallback:** Block absent packages locally via `sys.meta_path` using `find_spec` (Python 3.12+ removed `find_module`):
```python
import sys
class Blocker:
    def __init__(self, pkg): self.pkg = pkg
    def find_spec(self, name, path=None, target=None):
        if name == self.pkg or name.startswith(self.pkg + "."):
            raise ImportError(f"blocked: {name}")
        return None
sys.meta_path.insert(0, Blocker("local_only_pkg"))
```

## Monitoring & Forensics

```bash
sq                                                     # own jobs (squeue -u $USER)
squeue -u $USER --format="%.10i %.30j %.8T %.10M %R"   # check %R reason
squeue -u $USER --start                                # estimated start for PD jobs
sacct -u $USER -X --format=JobID,JobName%18,State,Elapsed,ReqTRES%45,ExitCode,Start,End -S today
reportseff -u $USER --since d=3 --format +ReqMem,MaxRSS   # batch efficiency across arrays/jobs
seff <jobid>                                           # single job summary
srun --jobid <jobid> --overlap --pty watch -n 30 nvidia-smi  # attach to running sbatch job
scancel <jobid>                                        # scancel -u $USER cancels ALL
```
*(Output from batch jobs is buffered by Slurm; do not poll `sq`/`squeue` in tight loops.)*

**Failure heuristics:**
- Fails in ~10–60 s (`FAILED 1:0`): startup/import/path/config/`HF_HOME` error — read `slurm-<id>.out`.
- `Start=None`, `Elapsed=00:00:00`, `CANCELLED`: cancelled while pending (identical timestamps across jobs = bulk `scancel`/maintenance).
- `TIMEOUT` after hours: under-budgeted — raise `--time` and resume.
- `OUT_OF_MEMORY`: reduce batch/model size or increase `--mem`/GPU slice.
- 2+ jobs fail identically at the same point: environment mismatch — stop resubmitting and reproduce locally.
- Completed with unexpected output: compare job `End` with output file `mtime` (stale file).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `FAILED` fast: "Could not find nvcc" in vLLM | FlashInfer MoE CUTLASS JIT needs `nvcc` | Set `VLLM_USE_FLASHINFER_MOE_FP16=0` & `_FP8=0` (or `module load cuda`) |
| `FAILED` ~1 min at model load | `HF_HOME` wrong/empty or offline miss | Prefetch on login with `HF_HUB_DISABLE_XET=1`; match `HF_HOME` + `HF_HUB_OFFLINE=1` |
| `ValueError: World size > available GPUs` | Bare `--gpus=N` scattered across nodes | Use `--nodes=1 --gpus-per-node=<spec>:N` |
| Submission rejected on GPU flags | Mixed `--gpus=` and `--gpus-per-node=` | Standardize on `--gpus-per-node=` in header and CLI |
| Dummy wheel error during `pip install` | `opencv`/`pyarrow`/`mpi4py` module not loaded | `deactivate`, `module load <mod>`, reactivate, reinstall |
| Concurrent array tasks corrupt venv | Tasks installing into shared venv path | Build venv once on login node (or per-job in `$SLURM_TMPDIR`) |
| `PD` with `(JobArrayTaskLimit)` | Self-imposed `%N` array throttle | `scontrol update JobId=<id> ArrayTaskThrottle=0` |
| `Read-only file system` on Trillium | Job writing/submitting in `$HOME`/`$PROJECT` | Submit from and write outputs to `$SCRATCH` |
| Cluster runs stale code after pull | Local commit was never pushed | Verify `git rev-list --count origin/main..HEAD` == `0` first |
| New run mixes stale rows | Leftover parts/outputs from prior run | Clear old outputs or enforce config/input hash header |
