# GPU Selection, MIG, Python Environments, and vLLM on Alliance HPC

Load before any GPU, MIG, PyTorch, or vLLM job. Verify cluster-specific RGU, bundle ratios, and specifiers via `alliance-docs` MCP (`Using_GPUs_with_Slurm`, `Multi-Instance_GPU`, `Allocations_and_compute_scheduling`, `VLLM`, `Huggingface`, `<Cluster>`).

## GPU Specifiers & Recommended Bundles

Always pass an explicit GPU model specifier. Standardize on **`--gpus-per-node=<spec>:<count>`** everywhere (header and CLI overrides): it is the documented form, co-locates multi-GPU jobs on one node (avoiding `--gpus=N` cross-node scatter), and prevents Slurm rejecting mixed `--gpus=` / `--gpus-per-node=` flags.

Discover live GRES on a cluster:
```bash
sinfo -o "%G" -h | tr ',' '\n' | grep gpu | sed 's/gpu://g' | cut -d: -f1 | sort -u
```

| Cluster | Whole GPU | MIG specifiers (max 1/job) | Rec. bundle (whole GPU) | Rec. bundle (MIG: 1g / 2g / 3g) |
|---|---|---|---|---|
| **Fir** | `h100` (12.2 RGU) | `nvidia_h100_80gb_hbm3_{1g.10gb,2g.20gb,3g.40gb}` | 12c, 280G | 1c/35G · 3c/70G · 6c/140G |
| **Narval** | `a100` (4.0 RGU) | `a100_{1g.5gb,2g.10gb,3g.20gb}` (ltd `4g.20gb`) | 12c, 124G | 1c/15G · 3c/31G · 6c/62G |
| **Nibi** | `h100` (12.2 RGU), `mi300a`* | `h100_{1g.10gb,2g.20gb,3g.40gb}` (or full names) | 14c, 250G | 2c/31G · 4c/62G · 6c/124G |
| **Rorqual** | `h100` (12.2 RGU) | `h100_{1g.10gb,2g.20gb,3g.40gb}` (or full names) | 16c, 124G | 2c/15G · 4c/31G · 8c/62G |
| **Trillium** | `h100` (12.2 RGU; H200/B200 check MCP) | None (1 GPU or 4N whole nodes only; `--mem` ignored) | 24c, 188G | — |
| **TamIA** | `h100`, `h200` | None (whole-node only: `h100:4` or `h200:8`) | Node | — |
| **Killarney** | `h100`, `l40s` | None | Check MCP | — |
| **Vulcan** | `l40s` | None | Check MCP | — |

*Nibi `mi300a`: ROCm only (`/opt/rocm`), whole-node scheduling.

**MIG RGU & sizing:**
- H100 MIG RGUs: `1g.10gb` = 1.74, `2g.20gb` = 3.48, `3g.40gb` = 6.1, whole `h100` = 12.2. (A100 MIG RGUs: 0.57 / 1.14 / 2.0 / whole 4.0.)
- Requesting **>1 MIG instance per job is rejected** (MIG lacks CUDA IPC). Use a larger slice, whole GPU, or job array.
- Over-requesting CPU or RAM beyond the cluster's RGU bundle ratio bills you for extra RGU equivalents and delays scheduling.

## Python Environment & Wheelhouse Setup

No conda. Build **once on a login node** (concurrent tasks installing into a shared venv corrupt it). For many short jobs, build per-job inside `$SLURM_TMPDIR` from a frozen `requirements.txt` (on Trillium, keep venv in `$HOME` since `$SLURM_TMPDIR` is RAM disk).

```bash
# Confirm module versions first: module spider opencv
module load StdEnv/2023 gcc python/3.12 opencv cuda   # or StdEnv/2026 if wheels exist
virtualenv --no-download env
source env/bin/activate
pip install --no-index --upgrade pip

# Check wheelhouse contents (covers 3 most recent Python versions for loaded StdEnv)
avail_wheels 'vllm*'

# Prefer wheelhouse (--no-index); fall back to PyPI only for pure-Python/missing packages
pip install --no-index vllm torchvision accelerate pillow pyyaml pytest \
  || pip install vllm torchvision accelerate pillow pyyaml pytest

# Editable local package without refetching torch:
pip install --no-index hatchling editables || pip install hatchling editables
pip install -e . --no-deps --no-build-isolation
```

**Dummy-wheel trap (`opencv`, `pyarrow`, `mpi4py`):** The wheelhouse ships dummy wheels that intentionally error so pip uses system modules instead. If a dummy-wheel error fires: `deactivate`, `module load opencv` / `arrow` / `mpi4py` (matching your Python version), reactivate, and re-run `pip install`. Always load those same modules in your `sbatch` script.

## Prefetching Hugging Face Models (Login Node)

Always download weights on a login node (mandatory on air-gapped clusters; avoids wasting GPU time everywhere):
```bash
export HF_HOME="${SCRATCH:?run on cluster}/hf"         # keep off $HOME quota
hf auth login                                         # gated/private models only
HF_HUB_DISABLE_XET=1 hf download --max-workers=1 "$MODEL_ID"
```
- `HF_HUB_DISABLE_XET=1` is required: `hf_xet` currently fails on Alliance systems.
- In job scripts, point `HF_HOME` to the **exact same path** and set `HF_HUB_OFFLINE=1` and `TRANSFORMERS_OFFLINE=1` (`HF_DATASETS_OFFLINE=1` for datasets).

## vLLM on Alliance — Required Environment & Gotchas

Set in the job script before launching vLLM:
```bash
export VLLM_WORKER_MULTIPROC_METHOD=spawn             # MIG UUID triggers CUDA init in parent; fork crashes
export VLLM_USE_FLASHINFER_SAMPLER=0                  # avoids runtime nvcc JIT for sampler
export VLLM_USE_DEEP_GEMM=0                           # Alliance wheel lacks usable deep_gemm; don't pip-install it (torch pin conflict)
export VLLM_USE_FLASHINFER_MOE_FP16=0                 # forces Triton MoE backend (no nvcc required)
export VLLM_USE_FLASHINFER_MOE_FP8=0

# Keep high-inode caches off $HOME/$PROJECT
export HF_HOME="${HF_HOME:-$SCRATCH/hf}"
export TRITON_CACHE_DIR="$SCRATCH/triton_cache"
export VLLM_CACHE_ROOT="$SCRATCH/vllm_cache"
export TORCH_HOME="$SCRATCH/torch"
mkdir -p "$TRITON_CACHE_DIR" "$VLLM_CACHE_ROOT" "$TORCH_HOME"
```

- **No `nvcc` on compute nodes** unless `module load cuda` is loaded (driver only by default). Prefer Triton backends or load `cuda`.
- **MIG UUID parsing bug (`vllm#7211`, `vllm#13815`):** On MIG slices, `CUDA_VISIBLE_DEVICES` is `MIG-<uuid>`. Older vLLM versions fail `int(physical_device_id)` in `vllm/platforms/interface.py`. If triggered, patch the venv copy once at setup time to catch `ValueError` and return `0` (safe because MIG jobs see exactly one slice); make the patch idempotent and fail loudly if the target line changes on upgrade.
- **Tuning:** `gpu_memory_utilization` ~0.90 + `VLLM_MEMORY_PROFILER_ESTIMATE_CUDAGRAPHS=1`; FP8 frees VRAM for KV cache. Under grammar-guided JSON with `temperature=0`, lowering `max_tokens` does not speed up decode (generation stops at JSON close); only shortening the schema reduces decode tokens.
