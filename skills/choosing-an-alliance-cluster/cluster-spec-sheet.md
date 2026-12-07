# Alliance Cluster Spec Sheet

Reference backing `choosing-an-alliance-cluster/SKILL.md`. Confirm volatile details via `alliance-docs` MCP (`National_systems`, `Using_GPUs_with_Slurm`, and per-cluster pages). All clusters use Slurm, Lmod (`StdEnv/2026` or `StdEnv/2023`; Narval/TamIA default to `StdEnv/2023`), CVMFS wheelhouse, and MFA on interactive SSH.

## General-Purpose Clusters

### Fir (SFU, Burnaby BC — avail. 2025-08-11; replaces Cedar)
- **Endpoints:** login/transfer `fir.alliancecan.ca`; robot `robot.fir.alliancecan.ca`; Globus `alliancecan#fir-globus` (legacy `computecanada#cedar-globus`); JupyterHub `jupyterhub.fir.alliancecan.ca`.
- **GPU nodes:** 160 × (1× EPYC 9454 Zen4, 48c, 1125 GB, 7.84 TB NVMe, 4× H100 SXM5 80 GB NVLink). ~Half MIG-enabled; use full specifiers (`nvidia_h100_80gb_hbm3_{1g.10gb,2g.20gb,3g.40gb}`). Rec ≤12c/GPU (`--ntasks-per-node=4 --cpus-per-task=12` matches NPS=4).
- **CPU nodes:** 864 × (2× EPYC 9655 Zen5, 192c, 750 GB, 7.84 TB NVMe); 8 bigmem (6000 GB). Tune: `--cpus-per-task=8 --ntasks-per-node=24` (CCD-aligned).
- **Network / Storage:** IB NDR (CPU 27:5 over 216-node islands; GPU 2:1; storage non-blocking). 51 PB DDN Lustre (HOME 50 GB/500k backed up; SCRATCH 20 TB/1M 60-day purge; PROJECT 1 TB default backed up).
- **Policies:** Full compute-node internet; no crontab; VSCode blocked on login nodes; jobs 1 h–7 d (5 min test).

### Narval (ÉTS, Montreal QC — avail. 2021-10)
- **Endpoints:** login/DTN `narval.alliancecan.ca`; robot `robot.narval.alliancecan.ca`; Globus `Compute Canada - Narval`; portal `portail.narval.calculquebec.ca`.
- **GPU nodes:** 159 × (2× EPYC 7413 Zen3, 48c, 498 GB, 3.84 TB SSD, 4× A100 SXM4 40 GB NVLink). MIG: `a100_{1g.5gb,2g.10gb,3g.20gb}` (limited `4g.20gb`). Rec ≤12c/GPU. **No FP8.**
- **CPU nodes:** 1145 × (2× EPYC 7532 Zen2, 64c, 250 GB); 33 × 2009 GB; 3 × 4000 GB. **AVX2 only (no AVX512)** — compile with `-march=core-avx2`; avoid Intel `-xHOST`/`-march=native` (degrade to Pentium on AMD); prefer FlexiBLAS over MKL.
- **Network / Storage:** IB HDR (48/56-node islands non-blocking, else 4.7:1). Lustre (HOME 50 GB backed up; SCRATCH 20 TB 60-day purge; PROJECT 1 TB default backed up).
- **Policies:** Air-gapped compute nodes; no crontab; `StdEnv/2023`; jobs 1 h–7 d; ≤1000 queued+running.

### Nibi (SHARCNET, U Waterloo ON — avail. 2025-07-31)
- **Endpoints:** login/transfer `nibi.alliancecan.ca`; robot `robot.nibi.alliancecan.ca`; OOD `ondemand.sharcnet.ca`; Globus `alliancecan#nibi`; portal `portal.nibi.sharcnet.ca`; Brine OpenAI-compatible API `brine.sharcnet.ca/ui/`.
- **GPU nodes:** 36 × (2× Intel 8570, 112c, 2000 GB, 11 TB local, 8× H100 SXM 80 GB NVLink; rec ≤14c/250 GB per GPU; ~half MIG with short names `h100_{1g.10gb,2g.20gb,3g.40gb}`). Plus 6 × MI300A nodes (4× AMD MI300A APU, 96c, 495 GB unified CPU+GPU memory; ROCm `/opt/rocm` only, whole-node, no ROCm modules yet).
- **CPU nodes:** 700 × (2× Intel 6972P, 192c, 748 GB, 3 TB local); 10 bigmem (6000 GB).
- **Network / Storage:** Nokia 200/400G Ethernet (200G non-blocking between Nvidia GPU nodes; 2:1 at 400G uplinks; use `#SBATCH --switches=1` for tight multi-node). 25 PB all-SSD VAST (billed by **apparent size**). `/scratch`: **1 TB soft / 20 TB hard, 60-day grace** (blocks writes after grace; no auto-purge). `/project` and `/nearline` subdirs are self-created (`mkdir`). `oops [dir]` recovers `/home`/`/project` from 30-min snapshots (2-week retention).
- **Policies:** Full compute-node internet (NAT, no proxy).

### Rorqual (ÉTS, Montreal QC — avail. 2025-06-19; replaces Béluga)
- **Endpoints:** login/DTN `rorqual.alliancecan.ca`; robot `robot.rorqual.alliancecan.ca`; Globus `alliancecan#rorqual`; JupyterHub `jupyterhub.rorqual.alliancecan.ca`; portal `metrix.rorqual.alliancecan.ca`.
- **GPU nodes:** 81 × (2× Xeon Gold 6448Y, 64c, 498 GB, 3.84 TB NVMe, 4× H100 SXM5 80 GB). ~Half MIG with short names `h100_{1g.10gb,2g.20gb,3g.40gb}`. Rec ≤16c/GPU.
- **CPU nodes:** 670 × (2× EPYC 9654 Zen4, 192c, 750 GB, 480 GB SSD); 8 × 3.84 TB NVMe; 8 × 3013 GB. `$SLURM_TMPDIR` tunable via `--tmp=xG` (370–3360).
- **Network / Storage:** IB HDR 200 Gb/s (≤31-node CPU islands non-blocking, max 5.667:1). Lustre; symlinks `$HOME/links/scratch` (60-day purge) and `$HOME/links/projects/<name>` (backed up).
- **Policies:** Air-gapped compute nodes; no crontab; jobs 1 h–7 d; ≤1000 queued+running.

## Large-Parallel Cluster

### Trillium (SciNet, U Toronto ON — avail. 2025-08-07; replaces Niagara)
- **Endpoints:** CPU login `trillium.alliancecan.ca`; GPU login `trillium-gpu.alliancecan.ca`; DTN `tri-dm{1,2,3,4}.scinet.utoronto.ca`; robot `robot{1..4}.scinet.utoronto.ca` (CPU), `trig-robot1.scinet.utoronto.ca` (GPU); OOD `ondemand.scinet.utoronto.ca`; Globus `alliancecan#trillium` + `alliancecan#hpss`; portal `my.scinet.utoronto.ca`.
- **Nodes:** 1224 × CPU (2× EPYC 9655 Zen5, 192c, 749 GB; whole-node only); 63 × (1× EPYC 9654, 96c, 749 GB, 4× H100 SXM 80 GB); 1 × (4× H200 SXM 141 GB); 52 × (8× B200 SXM 180 GB — check availability via MCP).
- **Scheduling:** **No MIG.** GPU jobs must request **1 GPU** (24c, ~188 GB) or **multiples of 4 GPUs** (whole nodes); `--mem` is ignored. Max **24 h**, 150 running / 500 queued. `debugjob` available for short interactive tests.
- **Network / Storage:** Fully non-blocking NDR IB (400 Gb/s CPU, 800 Gb/s GPU). 29 PB VAST NVMe + 114 PB HPSS tape (access via HPSS partition or Globus). **`$HOME` (100 GB/1M) and `$PROJECT` (1 TB/2M default) are read-only on compute nodes** — submit from and write to `$SCRATCH` (25 TB/10M; purge policy TBD). **No local disk** (`$SLURM_TMPDIR` is RAM disk).
- **Policies:** SSH key + MFA mandatory (passwords disabled); air-gapped compute nodes (OOD interactive apps have internet); no job submission from compute jobs.

## PAICE AI-Dedicated Clusters (`aip-` Account Required; No RAC)

Priority shares by PAICE tier: CIFAR AI Chairs 45%, AI Institute Affiliates 40%, Canadian university AI faculty 10%, faculty applying AI to other domains 5%.

### TamIA (U Laval QC, Mila + Calcul Québec — avail. 2025-03-31)
- **Endpoints:** login/DTN `tamia.alliancecan.ca`; robot `robot.tamia.ecpia.ca`; Globus `TamIA's Globus v5 Server`; portal `portail.tamia.ecpia.ca`.
- **Nodes:** 53 × (2× Xeon Gold 6442Y, 48c, 512 GB, 7.68 TB SSD, 4× H100 SXM 80 GB); 12 × (2× Xeon Gold 6448Y, 64c, 1024 GB, 7.68 TB SSD, 8× H200 SXM 141 GB); 8 × CPU (64c, 512 GB).
- **Scheduling / Policies:** **Whole-node GPU only** (`4` H100 or `8` H200); **max 24 h**; ≤1000 jobs; air-gapped compute; VSCode banned on login nodes; **Canada-only geo-block**; `StdEnv/2023`.
- **Network / Storage:** Non-blocking NDR IB fat-tree (NDR200 per GPU). Lustre; SCRATCH purged (2 months); **no HOME/PROJECT backups yet** (verify status via MCP).

### Killarney (U Toronto ON, Vector + SciNet — avail. 2025-06-09)
- **Endpoints:** login `killarney.alliancecan.ca`; OOD `ondemand.killarney.vectorinstitute.ai`; status `status.alliancecan.ca/system/Killarney`.
- **Nodes:** Standard: 168 × (2× Xeon Gold 6338, 64c, 512 GB, 350 GB SSD, 4× L40S 48 GB); Performance: 10 × (2× Xeon Gold 6442Y, 48c, 2048 GB, 800 GB NVMe, 8× H100 SXM 80 GB).
- **Network / Storage / Policies:** Standard IB HDR100 (100G); Perf 2× HDR200 (400G). 1.7 PB all-NVMe VAST mounted via **NFSv3 (no `setfacl`/ACLs)**; HOME/PROJECT backed up, SCRATCH purged (2 months). SSH key in CCDB required; geo-blocked to Canada Cyber Threat Assessment countries.

### Vulcan (U Alberta, Amii — avail. 2025-04-15)
- **Endpoints:** login `vulcan.alliancecan.ca`; Globus `Vulcan Globus v5`; portal `metrix.vulcan.alliancecan.ca`; status `status.alliancecan.ca/system/Vulcan`.
- **Nodes:** 252 × (2× Xeon Gold 6448Y, 64c, 512 GB, 4× L40S 48 GB).
- **Network / Storage / Policies:** 100 Gb/s Ethernet with RoCE. ~5 PB Dell PowerScale (HOME/PROJECT backed up; SCRATCH purged at 2 months). Compute-node internet via **Squid domain whitelist** (request additions via support). Max job **7 d**.
