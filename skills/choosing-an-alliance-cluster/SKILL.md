---
name: choosing-an-alliance-cluster
description: Decide which Digital Research Alliance of Canada HPC cluster to target for a job or RAC request (Fir, Narval, Nibi, Rorqual, Trillium, TamIA, Killarney, Vulcan) based on access/allocations, GPU model/memory/FP8/MIG, interconnect, duration limits, compute-node internet, and data locality.
---

# Choosing an Alliance Canada Cluster

Use when choosing among multiple clusters, preparing a RAC request, or re-homing a job that does not fit or schedule. Skip if you only have access to one cluster where the job fits (go directly to `running-on-alliance-hpc`).

## Verify Volatile Specs First

Fleet hardware, quotas, and policies change. Query the `alliance-docs` MCP (`search_docs` -> `get_page_content`) on `National_systems`, `Using_GPUs_with_Slurm`, `Allocations_and_compute_scheduling`, `PAICE_Allocations_and_compute_scheduling`, and the target cluster page before relying on static numbers.
- MCP endpoint (public, no-auth streamable HTTP): `https://alliance-docs-mcp.fly.dev/mcp/` (`https://github.com/carte-uoft/alliance-docs-mcp`). If disconnected, offer to help configure it; do not auto-install without user approval.
- **Retired compute clusters (do not target):** Béluga (-> Rorqual), Cedar (-> Fir), Graham, Niagara (-> Trillium). OpenStack clouds (Arbutus, etc.) are not Slurm-scheduled.

## Decision Sequence

### 0. Eligibility (Access + Account)
Both are required:
1. **Cluster access:** Request per cluster in CCDB (`Resources -> Access Systems`, ~1 h propagation; TamIA is under `Resources -> Artificial Intelligence -> tamIA` + PAICE declaration). An allocation does not auto-grant login access.
2. **Valid Slurm `--account`:**
   - `def-<pi>`: default RAP, lowest/opportunistic priority; works on general-purpose clusters and Trillium.
   - `rrg-<pi>` / `rpp-<pi>`: RAC awards (annual cycle starts ~April 1); higher priority, bound to awarded cluster/resource.
   - `aip-<pi>`: required for PAICE clusters (Killarney, TamIA, Vulcan); 4 priority tiers, outside RAC. Geo-restrictions: TamIA is Canada-only; Killarney blocks Canada Cyber Threat Assessment countries.

If only one cluster passes both gates, stop and run there.

### 1. GPU Capability

| Requirement | GPU | Clusters |
|---|---|---|
| FP8 + 80 GB VRAM | H100-80GB | Fir, Nibi, Rorqual, Trillium; PAICE: Killarney (perf), TamIA |
| >80 GB single-GPU VRAM | H200-141GB / B200-180GB | TamIA (H200), Trillium (1 H200 node; B200s verify via MCP) |
| Unified CPU+GPU memory (ROCm only) | MI300A-128GB | Nibi (whole-node, no CUDA, nascent software stack) |
| ≤40 GB, FP16/BF16 only (no FP8) | A100-40GB | Narval |
| Cost-efficient single-GPU inference | L40S-48GB (no NVLink) | PAICE: Killarney (std), Vulcan |

### 2. Job Shape, Interconnect, and Limits
- **Fits a MIG slice (≤40 GB):** Prefer **Fir, Narval, Nibi, Rorqual** (lower RGU, faster backfill; max 1 MIG/job). Trillium and PAICE have no MIG.
- **GPU granularity constraints:** Trillium allows only **1 GPU** (quarter-node) or **multiples of 4 GPUs** (whole nodes); `--mem` is ignored. TamIA requires **whole GPU nodes** (4× H100 or 8× H200).
- **Tightly-coupled multi-node:** Prefer **Trillium** (fully non-blocking NDR IB: 800 Gb/s GPU, 400 Gb/s CPU) or **TamIA** (non-blocking NDR fat-tree). Fir/Narval/Rorqual have blocking factors; Nibi uses 200/400G Ethernet (non-blocking GPU-GPU; use `#SBATCH --switches=1` for tight CPU/multi-node jobs).
- **Duration >24 h:** Avoid **Trillium** and **TamIA** (both cap compute jobs at **24 h**). General-purpose clusters and Vulcan allow up to **7 d** (confirm Nibi/Killarney via MCP).
- **Large job counts:** Narval, Rorqual, and TamIA cap at **1000** queued+running jobs; Trillium caps at **500** queued / **150** running.

### 3. Compute-Node Internet and Storage Constraints
- **Internet on compute nodes:** Full on **Fir, Nibi**; Squid domain whitelist on **Vulcan**; air-gapped (no internet) on **Narval, Rorqual, Trillium, TamIA**. Prefetch models/wheels on login nodes regardless for portability.
- **Storage caveats:**
  - **Trillium:** `$HOME` and `$PROJECT` are **read-only** on compute nodes (submit from and write to `$SCRATCH`); no local disk (`$SLURM_TMPDIR` is RAM disk).
  - **Nibi:** `/scratch` uses 1 TB soft / 20 TB hard with a 60-day grace period (blocks writes, no auto-purge). Other clusters purge scratch after 60 days (Trillium purge policy TBD).
  - **TamIA:** `$HOME` and `$PROJECT` currently have **no backups**.

### 4. Data Locality and Queue Depth
- Run where large datasets already reside unless hardware requirements (e.g., FP8/VRAM) force a Globus transfer.
- Break remaining ties by queue depth (PAICE queues are often shorter when eligible).

## Cluster Summary

Verify current specs via MCP. Full endpoints and node details: `cluster-spec-sheet.md`. All listed GPU clusters support FP8 except Narval (A100).

| Cluster | Class | GPUs / node | MIG | Compute internet | Max job | Key constraint |
|---|---|---|---|---|---|---|
| **Fir** | GP | 4× H100-80GB | Yes (full names) | Yes | 7 d | VSCode blocked on login |
| **Narval** | GP | 4× A100-40GB | Yes | No | 7 d | No FP8; AVX2 only; ≤1000 jobs |
| **Nibi** | GP | 8× H100-80GB (+4× MI300A) | Yes (short names) | Yes | Check MCP | Ethernet; VAST apparent-size quota |
| **Rorqual** | GP | 4× H100-80GB | Yes (short names) | No | 7 d | ≤1000 jobs |
| **Trillium** | Parallel | 4× H100 (+H200/B200*) | No | No | 24 h | 1 or 4N GPUs; RO HOME/PROJECT; ≤500 queued |
| **TamIA** | PAICE | 4× H100 / 8× H200 | No | No | 24 h | Whole-node GPU only; Canada-only; no backups yet |
| **Killarney** | PAICE | 4× L40S / 8× H100 | No | Check MCP | Check MCP | NFSv3 (no `setfacl`); geo-blocked |
| **Vulcan** | PAICE | 4× L40S-48GB | No | Proxy whitelist | 7 d | RoCE Ethernet |

*Check B200 production availability via MCP (`Trillium`).

## Next Step
- Load `cluster-spec-sheet.md` when you need exact endpoints, node counts, storage paths, or interconnect topology.
- Hand off to `running-on-alliance-hpc` once the cluster is chosen.
