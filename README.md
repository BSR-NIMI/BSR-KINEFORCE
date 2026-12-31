---
license: cc-by-nc-4.0
task_categories:
  - robotics
tags:
  - humanoid
  - whole-body-control
  - motion-capture
  - force-plate
  - ground-reaction-force
  - smpl
  - amass
  - c3d
  - video
  - lerobot
  - terrain
pretty_name: BSR-KINEFORCE — Physics-Grounded Multimodal Motion Dataset
configs:
  - config_name: default
    data_files:
      - split: metadata
        path: meta/kineforce_metadata.parquet
---

<p align="center">
  <a href="https://kineforce.bsr-robotics.com">
    <img src="assets/bsr-logo.png" alt="BSR 佰赛睿" width="620">
  </a>
  <br>
  <a href="https://kineforce.bsr-robotics.com"><b>Company Homepage: https://kineforce.bsr-robotics.com</b></a>
</p>

<h1 align="center">BSR-KINEFORCE: Physics-Grounded Multimodal Motion Dataset</h1>

<p align="center" style="font-size: 1.38em; line-height: 1.6; margin: 14px 0 18px 0;">
  BSR-KINEFORCE provides temporally synchronized 100 Hz optical motion capture, 1000 Hz six-axis ground reaction forces and moments, AMASS-compatible SMPL kinematics, Type-2 C3D biomechanics data, and privacy-protected reference RGB video across flat ground and 3D tilted complex terrains, supporting embodied robot training, evaluation, and biomechanical analysis.
</p>

<p align="center">
  🌐 <b>Language / 语言</b>: <b>English</b> &nbsp;|&nbsp; <a href="https://huggingface.co/datasets/BSR-NIMI/BSR-KINEFORCE/blob/main/README-zh.md">简体中文 (README-zh.md)</a>
</p>

---

## Overview

- **Modalities & Scope:** LeRobot v3.0-style, AMASS & C3D multimodal dataset covering **15 action groups / 58 synchronized episodes** from subject **P001** across flat ground (**`C1_locomotion/`**, 6 groups / 19 episodes) and 3D tilted complex terrains (**`C4_terrain/`**, 9 groups / 39 episodes spanning **M**, **V**, and **A** terrain profiles) — **218,748 frames at 100 Hz** (**36.46 minutes**, **109,374 SMPL frames at 50 Hz**, **2,710 complete / 2,526 force-valid steps**, subject mass 75 kg / height 183 cm). All 58 published episodes pass **Grade B or above** (**S=5, A=25, B=28, C=0, Reject=0**).
- **Coordinate Frame & Sampling:** Right-handed **FLU** world coordinates (+X forward, +Y left, +Z up; LRDT v1.4 native field frame) in SI units (m, N, N·m). Optical mocap and 60-bone skeleton are recorded at **100 Hz**, terrain-aware ground-aligned SMPL at **50 Hz** (exact 2:1 alignment), net & per-foot 6D wrench and multi-plate Type-2 C3D channels at **1000 Hz** (40/39 flat plates, 18 M-terrain plates, 17 V/A-terrain active plates), and head-blurred reference RGB video at **30 fps**.
- **Missingness & Quality Guarantees:** Missing markers, unknown contact states, and rare missing 1000 Hz hardware samples are preserved explicitly via masks or nullable columns — never filled with synthetic zeros or interpolated. Multi-foot shared force plates are never artificially split across feet. Each action group includes human-readable (`QC_REPORT.md` / `QC_REPORT-zh.md`) and machine-readable (`meta/qc_report.json`) reports covering 10 quantitative gates, including **6-DOF rigid-body observability (G4)** for non-interpolated optical data and true 3D tilted-plate surface anti-penetration (G8).

## Preview — Multi-Terrain 3D Perspective Views & Verification Keyframes

<div align="center">
  <img src="assets/C1_walk_normal_verification_keyframes.png" alt="P001_F_Walk-normal verification keyframes" width="100%">
  <br><sub>Verification keyframes (P001_F_Walk-normal): 50-pt markers, fitted SMPL, force-plate array layout, foot GRF and synchronized force/error traces.</sub>
  <br><br>
  <img src="assets/multi_terrain_perspective_grf_preview.gif" alt="All-terrain synchronized 3D Perspective Views (F, M, V, A) with live GRF vectors" width="100%">
  <br><sub>Synchronized all-terrain 3D Perspective Views (Flat F, M-profile, V-profile, and A-profile): 50-pt markers, fitted SMPL, 3D tilted force-plate arrays, and live per-foot GRF vectors.</sub>
</div>

Full-resolution verification keyframes and synchronized 3D preview GIFs for all 15 action groups (including 3D tilted M / V / A terrain arrays) are located inside each group's `assets/` directory.

## 1. Repository Structure

```text
BSR-KINEFORCE/
├── README.md                                  # This dataset card (English)
├── README-zh.md                               # 中文数据集说明书
├── RELEASE_NOTES.md                           # Release notes and data scope declaration
├── LICENSE                                    # Layered license (CC BY-NC 4.0)
├── RELEASE_MANIFEST.json                      # Per-file SHA-256 manifest
├── meta/
│   ├── kineforce_metadata.parquet             # 58-episode catalog & QC index (Dataset Viewer)
│   ├── lrdt_provenance.json                   # Per-run LRDT v1.4 hashes & capture provenance
│   └── lrdt_semantic_audit.json               # 15/15 group semantic audit report
├── assets/
│   ├── bsr-logo.png
│   ├── C1_walk_normal_verification_keyframes.png
│   └── multi_terrain_perspective_grf_preview.gif
├── C1_locomotion/                             # 6 groups / 19 episodes (Flat ground, F)
│   ├── P001_F_Turn-in-place/                  # 1 ep
│   ├── P001_F_Walk-backward/                  # 1 ep
│   ├── P001_F_Walk-fast/                      # 5 eps
│   ├── P001_F_Walk-normal/                    # 5 eps
│   ├── P001_F_Walk-sideways/                  # 1 ep
│   └── P001_F_Walk-slow/                      # 6 eps
└── C4_terrain/                                # 9 groups / 39 episodes (M / V / A terrains)
    ├── P001_M_Walk-slow/                      # 5 eps (18-plate M-profile)
    ├── P001_M_Walk-normal/                    # 5 eps
    ├── P001_M_Walk-fast/                      # 4 eps
    ├── P001_V_Walk-slow/                      # 4 eps (17-plate V-profile)
    ├── P001_V_Walk-normal/                    # 6 eps
    ├── P001_V_Walk-fast/                      # 4 eps
    ├── P001_A_Walk-slow/                      # 1 ep  (17-plate A-profile, on-plate crop)
    ├── P001_A_Walk-normal/                    # 5 eps
    └── P001_A_Walk-fast/                      # 5 eps
        ├── QC_REPORT.md                       # Group quality report (English)
        ├── QC_REPORT-zh.md                    # Group quality report (中文)
        ├── meta/
        │   ├── info.json                      # Schema, 3D force-plate layout, camera sync
        │   ├── stats.json                     # Channel mean/std/min/max (50pt + GRF + SMPL)
        │   ├── episodes.parquet               # Episode index, action label, QC grades, subject info
        │   ├── foot_steps.parquet             # Millisecond step boundaries & impulses
        │   ├── lrdt_auto_labels.parquet       # Read-only LRDT automatic labels
        │   ├── tasks.parquet
        │   ├── subtasks.parquet               # Reserved empty schema (semantic segmentation disabled)
        │   └── qc_report.json                 # Machine-readable 10-gate QC report
        ├── data_raw_50pt/chunk-000/file-XXX.parquet
        ├── data_c3d/P001_<Cat>_<Terrain>_<Action>_<RunID>_0kg_<YYYYMMDD>.c3d
        ├── data_smpl/chunk-000/file-XXX.parquet
        ├── data_smpl/amass_npz/P001_<Cat>_<Terrain>_<Action>_<RunID>_0kg_<YYYYMMDD>.npz
        ├── videos/observation.images.ref_cam/chunk-000/file-XXX.mp4
        └── assets/                            # Verification keyframes PNG & 3D preview GIF
```

### Action Category Taxonomy (C1–C6)

| Category Directory | Action Category | Representative Scenarios | Status |
| :--- | :--- | :--- | :-: |
| `C1_locomotion/` | Omnidirectional Locomotion | Slow/normal/fast walking, backward & sideways walking, in-place turning, bipedal standing | **Available** (6 groups / 19 eps) |
| `C2_transition/` | Posture Transition & Balance | Locomotion transitions, squatting, single-leg balance, sit-to-stand | Upcoming |
| `C3_agility/` | Dynamic & Agile Gaits | Jogging/running, sudden stop & sharp turn, jumping, obstacle stepping | Upcoming |
| `C4_terrain/` | Complex Terrain Traversal | **M / V / A** 3D tilted terrain arrays, slopes, stairs, uneven ground | **Available** (9 groups / 39 eps) |
| `C5_perturbation/` | External Perturbation Recovery | Multi-directional push perturbations & stepping balance recovery | Upcoming |
| `C6_loco_manipulation/` | Loco-Manipulation & Load Carrying | Bimanual/single-hand carrying, pushing/pulling, upper-limb manipulation | Upcoming |

### Subject & Terrain Directory Naming (`<SubjectID>_<Terrain>_<Action>`)

| Terrain Code | Terrain Type | Example Directory |
| :--- | :--- | :--- |
| `F` | Flat ground (`flat`) | `C1_locomotion/P001_F_Walk-normal/` |
| `M` | M-profile 3D tilted terrain (`M`) | `C4_terrain/P001_M_Walk-normal/` |
| `V` | V-profile 3D tilted terrain (`V`) | `C4_terrain/P001_V_Walk-normal/` |
| `A` | A-profile 3D tilted terrain (`A`) | `C4_terrain/P001_A_Walk-normal/` |
| `SL` | Slope (`slope`) | `C4_terrain/P001_SL_Walk-up/` |
| `ST` | Stairs (`stairs`) | `C4_terrain/P001_ST_Ascend/` |
| `U` | Uneven ground (`uneven`) | `C4_terrain/P001_U_Walk-normal/` |

## 2. Dataset Summary and QC Status (15 Groups · 58 Episodes · 100% Grade B+)

| Group | Terrain | Episodes | Frames @100 Hz | Complete / Force-Valid Steps | QC Grades | Median Closure (Root / CoM) | Median SMPL MPMPE | Median Mid-Stance Slip | Min 6-DOF Rigid Obs |
|---|:-:|---:|---:|---:|:-:|---:|---:|---:|---:|
| [P001_F_Walk-slow](C1_locomotion/P001_F_Walk-slow/) | F | 6 | 35,864 | 382 / 368 (96.3%) | [3A 3B](C1_locomotion/P001_F_Walk-slow/QC_REPORT.md) | 2.73% / **2.62%** | 9.07 mm | 0.0040 m/s | 100.0% |
| [P001_F_Walk-normal](C1_locomotion/P001_F_Walk-normal/) | F | 5 | 33,002 | 439 / 421 (95.9%) | [1S 3A 1B](C1_locomotion/P001_F_Walk-normal/QC_REPORT.md) | 3.79% / **3.40%** | 9.14 mm | 0.0074 m/s | 100.0% |
| [P001_F_Walk-fast](C1_locomotion/P001_F_Walk-fast/) | F | 5 | 33,230 | 515 / 495 (96.1%) | [1S 2A 2B](C1_locomotion/P001_F_Walk-fast/QC_REPORT.md) | 4.89% / **4.15%** | 9.15 mm | 0.0157 m/s | 100.0% |
| [P001_F_Walk-backward](C1_locomotion/P001_F_Walk-backward/) | F | 1 | 30,488 | 458 / 452 (98.7%) | [1S](C1_locomotion/P001_F_Walk-backward/QC_REPORT.md) | 3.27% / **2.86%** | 9.79 mm | 0.0116 m/s | 100.0% |
| [P001_F_Walk-sideways](C1_locomotion/P001_F_Walk-sideways/) | F | 1 | 30,008 | 475 / 475 (100.0%) | [1S](C1_locomotion/P001_F_Walk-sideways/QC_REPORT.md) | 2.75% / **2.73%** | 9.38 mm | 0.0040 m/s | 100.0% |
| [P001_F_Turn-in-place](C1_locomotion/P001_F_Turn-in-place/) | F | 1 | 30,068 | 240 / 114 (47.5%) | [1S](C1_locomotion/P001_F_Turn-in-place/QC_REPORT.md) | 2.06% / **1.95%** | 9.63 mm | 0.0012 m/s | 100.0% |
| [P001_M_Walk-slow](C4_terrain/P001_M_Walk-slow/) | M | 5 | 5,308 | 30 / 30 (100.0%) | [5A](C4_terrain/P001_M_Walk-slow/QC_REPORT.md) | 2.79% / **2.76%** | 9.62 mm | 0.0050 m/s | 100.0% |
| [P001_M_Walk-normal](C4_terrain/P001_M_Walk-normal/) | M | 5 | 4,094 | 30 / 30 (100.0%) | [5A](C4_terrain/P001_M_Walk-normal/QC_REPORT.md) | 4.80% / **4.13%** | 10.12 mm | 0.0060 m/s | 100.0% |
| [P001_M_Walk-fast](C4_terrain/P001_M_Walk-fast/) | M | 4 | 2,534 | 24 / 24 (100.0%) | [4B](C4_terrain/P001_M_Walk-fast/QC_REPORT.md) | 7.44% / **5.74%** | 10.31 mm | 0.0223 m/s | 100.0% |
| [P001_V_Walk-slow](C4_terrain/P001_V_Walk-slow/) | V | 4 | 3,852 | 24 / 24 (100.0%) | [2A 2B](C4_terrain/P001_V_Walk-slow/QC_REPORT.md) | 4.71% / **4.43%** | 12.02 mm | 0.0055 m/s | 100.0% |
| [P001_V_Walk-normal](C4_terrain/P001_V_Walk-normal/) | V | 6 | 4,506 | 30 / 30 (100.0%) | [5A 1B](C4_terrain/P001_V_Walk-normal/QC_REPORT.md) | 3.99% / **3.69%** | 11.30 mm | 0.0128 m/s | 99.59% |
| [P001_V_Walk-fast](C4_terrain/P001_V_Walk-fast/) | V | 4 | 2,438 | 16 / 16 (100.0%) | [4B](C4_terrain/P001_V_Walk-fast/QC_REPORT.md) | 6.89% / **6.79%** | 12.17 mm | 0.0221 m/s | 97.53% |
| [P001_A_Walk-slow](C4_terrain/P001_A_Walk-slow/) | A | 1 | 600 | 6 / 6 (100.0%) | [1B](C4_terrain/P001_A_Walk-slow/QC_REPORT.md) | 4.32% / **4.19%** | 12.38 mm | 0.0085 m/s | 100.0% |
| [P001_A_Walk-normal](C4_terrain/P001_A_Walk-normal/) | A | 5 | 1,782 | 25 / 25 (100.0%) | [5B](C4_terrain/P001_A_Walk-normal/QC_REPORT.md) | 4.68% / **4.14%** | 12.63 mm | 0.0112 m/s | 100.0% |
| [P001_A_Walk-fast](C4_terrain/P001_A_Walk-fast/) | A | 5 | 974 | 16 / 16 (100.0%) | [5B](C4_terrain/P001_A_Walk-fast/QC_REPORT.md) | 3.49% / **4.64%** | 14.00 mm | 0.0248 m/s | 100.0% |

- **Totals:** **58 episodes**, **218,748 frames @100 Hz** (**36.46 min**), **109,374 SMPL frames @50 Hz**, **2,710 complete / 2,526 force-valid steps**, subject P001 (75 kg, 183 cm).
- **QC Distribution:** **S=5, A=25, B=28, C=0, Reject=0** (**100% Grade B or above**; **30/58 S/A full-episode train-eligible**). All 15 groups pass `verify_dataset.py`, `audit_lrdt_dataset.py`, and `same_subject_betas_frozen = true`; all 39 `C4_terrain` SMPL episodes use lab-measured `19.0 mm` shoe-sole ground alignment (`180.0 - 178.1 cm`), hugging the 3D tilted plates at `0.64–0.97 mm` median stance clearance (`G8` penetration **58/58 Grade S**).
- **A-Terrain On-Plate Cropping:** Due to optical camera occlusion outside the central raised A-profile ramp, `C4_terrain/P001_A_*` trials are cropped strictly to the on-plate force-active interval (`Fz >= 20 N`, `pad = 0.0 s`), achieving `100.0%` 6-DOF rigid-body observability (`0.00 s` core underdetermined loss) across all 11 published A-terrain episodes.
- **Filter Policy:** Use `meta/kineforce_metadata.parquet` or per-group `meta/episodes.parquet` (`l4_qc_grade_episode`, `l4_train_eligible_full`, `l4_clean_window5s_ratio_pct`) to filter strict S/A full episodes or clean sliding windows.

## 3. Dataset Contract and Field Semantics

- **Sampling & Modalities:** 50-marker optical motion capture & 60-bone skeleton at **100 Hz**; terrain-aware ground-aligned SMPL at **50 Hz** (exact 2:1 frame alignment); net GRF (`observation.ft_total_grf_1000hz`) and per-foot 6D wrench (`observation.ft_{left,right}_1000hz`, plus 100 Hz `observation.ft_{left,right}`) at **1000 Hz**; Type-2 C3D combining 100 Hz markers and **1000 Hz** force platforms (40/39 flat plates, 18 M-profile plates, 17 V/A-profile active plates); and **30 fps** head-blurred reference RGB video.
- **Coordinate System & Units:** Right-handed **FLU** world coordinates (+X forward, +Y left, +Z up; LRDT v1.4 native field frame) in SI units (m, N, N·m). Skeleton rotations are parent-relative local XYZW quaternions, with `Hips` carrying global FLU root orientation.
- **3D Tilted Terrain Geometry (`lrdt-layout-v2`):** Each group's `meta/info.json` (`force_plate_layout`) stores exact per-plate 3D poses (`local_to_world_plates`, `plate_size_m`) and approach/exit `preparation_areas_flu_m` polygons in FLU. Both SMPL anti-penetration/contact fitting and G8 ground-penetration QC evaluate signed vertical distance against the true tilted 3D plate planes and preparation decks.
- **Native 1000 Hz Per-Foot Force & Millisecond Boundaries (`lrdt-processed-v1.4`):** `observation.ft_{left,right}_1000hz` (`float32[60]`, nullable) preserves LRDT native 1000 Hz per-foot 6D wrenches with per-sample `_valid`, `_state` (`0=absent, 1=valid, 2=partial_invalid, 3=missing_invalid`), `_valid_count`, `l1.step_id_*_1000hz`, `l1.edge_sample_*_1000hz`, `l1.step_complete_*`, `l1.friction_margin_*_pct`, and `source_lrdt_frame_idx`. Whole-step summaries are stored in `meta/foot_steps.parquet`; read-only `lrdt.pelvis_heading_deg`, `lrdt.pelvis_yaw_rate_deg_s`, `lrdt.com_vel_flu`, and `meta/lrdt_auto_labels.parquet` are preserved alongside `subtasks.parquet`.
- **6-DOF Rigid-Body Observability (Gate 4, Non-Interpolated Mocap):** Because optical markers are never interpolated, Gate 4 evaluates continuous **6-DOF rigid-body observability** across 11 anatomical marker clusters (`core`: pelvis/thorax/foot_l/foot_r ≥ 3 markers, thigh/shank ≥ 2 markers; `auxiliary`: head/arm_l/arm_r ≥ 3 markers) via `l4_rigid_observable_pct`, `l4_rigid_underdet_core_s`, `l4_rigid_underdet_aux_s`, and `l4_rigid_worst_segment`.
- **Nullability & Missingness:** `l1.in_stance_{left,right}`, `l1.contact_mode`, `l1.gait_state_{left,right}`, `l1.friction_util_{left,right}`, `l1.slip_flag_{left,right}`, `l1.impact_flag_{left,right}`, and per-foot CoP vectors are stored as `null` whenever stance or plate ownership is unknown (`l1.unknown_{left,right}=true`). Missing markers (`observation.markers_valid=false`), untracked bones (`observation.bones_valid=false`), and missing 1000 Hz force samples (`observation.ft_total_grf_1000hz_valid=false`) are explicitly masked.
- **Semantic Subtask & Transition Labels (Disabled):** Fine-grained semantic segmentation and transition labels are disabled by default (`l2_num_subtasks = 0`, `l2_labeling_method = "disabled"`); `meta/subtasks.parquet` is a 0-row schema placeholder while `l2.cmd_root_vel` and episode-level action labels remain populated.
- **SMPL (50 Hz) & AMASS NPZ:** Follows standard cross-session biomechanics protocol — frozen subject body shape (`betas`) within every action group (`same_subject_betas_frozen = true`) with per-session 50-marker skin-offset and shoe-sole ground-alignment calibration (`data_raw_50pt` and `data_c3d` preserve original shod laboratory coordinates untouched).

## 4. Quick Load Examples

**Format & compatibility note:** This archive uses a **LeRobot v3.0-style chunked Parquet layout** extended for multimodal biomechanics. Use `pyarrow` / `numpy` / `ezc3d` / `imageio` directly:

```bash
pip install numpy pyarrow pandas ezc3d "imageio[ffmpeg]"
```

### A. Browse All 58 Episodes via Root Metadata Index

```python
import pyarrow.parquet as pq

meta = pq.read_table("meta/kineforce_metadata.parquet").to_pandas()
print(meta[["episode_index", "category", "terrain_code", "action_label", "qc_grade", "duration_s", "smpl_mpmpe_mm"]])
```

### B. Load 100 Hz 50-pt Mocap + 1000 Hz Total Force (Flat or 3D Terrain)

```python
import numpy as np
import pyarrow.parquet as pq

tbl = pq.read_table("C4_terrain/P001_M_Walk-normal/data_raw_50pt/chunk-000/file-000.parquet")
df = tbl.to_pandas()
grf_1000hz = tbl["observation.ft_total_grf_1000hz"].combine_chunks().values.to_numpy(zero_copy_only=False).reshape(-1, 3)
grf_1000hz_valid = np.asarray(tbl["observation.ft_total_grf_1000hz_valid"].to_pylist(), dtype=bool).reshape(-1)
```

### C. Load SMPL 50 Hz Parquet & AMASS `.npz`

```python
import numpy as np
import pyarrow.parquet as pq

smpl = pq.read_table("C4_terrain/P001_M_Walk-normal/data_smpl/chunk-000/file-000.parquet").to_pandas()
amass = np.load("C4_terrain/P001_M_Walk-normal/data_smpl/amass_npz/P001_C4_M_Walk-normal_EXP008_RUN001_0kg_20261230.npz")
trans, poses, betas = amass["trans"], amass["poses"], amass["betas"]
```

### D. Load Full 1000 Hz Type-2 C3D & Reference Video

```python
import ezc3d, imageio.v3 as iio

c3d = ezc3d.c3d("C4_terrain/P001_M_Walk-normal/data_c3d/P001_C4_M_Walk-normal_EXP008_RUN001_0kg_20261230.c3d", extract_forceplat_data=True)
frame0 = iio.imread("C4_terrain/P001_M_Walk-normal/videos/observation.images.ref_cam/chunk-000/file-000.mp4", index=0)
```

## 5. Per-Action Quality Reports

- **`C1_locomotion/`:**
  - [P001_F_Walk-slow](C1_locomotion/P001_F_Walk-slow/QC_REPORT.md) ([中文](C1_locomotion/P001_F_Walk-slow/QC_REPORT-zh.md)) · [P001_F_Walk-normal](C1_locomotion/P001_F_Walk-normal/QC_REPORT.md) ([中文](C1_locomotion/P001_F_Walk-normal/QC_REPORT-zh.md)) · [P001_F_Walk-fast](C1_locomotion/P001_F_Walk-fast/QC_REPORT.md) ([中文](C1_locomotion/P001_F_Walk-fast/QC_REPORT-zh.md))
  - [P001_F_Walk-backward](C1_locomotion/P001_F_Walk-backward/QC_REPORT.md) ([中文](C1_locomotion/P001_F_Walk-backward/QC_REPORT-zh.md)) · [P001_F_Walk-sideways](C1_locomotion/P001_F_Walk-sideways/QC_REPORT.md) ([中文](C1_locomotion/P001_F_Walk-sideways/QC_REPORT-zh.md)) · [P001_F_Turn-in-place](C1_locomotion/P001_F_Turn-in-place/QC_REPORT.md) ([中文](C1_locomotion/P001_F_Turn-in-place/QC_REPORT-zh.md))
- **`C4_terrain/`:**
  - **M-profile:** [P001_M_Walk-slow](C4_terrain/P001_M_Walk-slow/QC_REPORT.md) ([中文](C4_terrain/P001_M_Walk-slow/QC_REPORT-zh.md)) · [P001_M_Walk-normal](C4_terrain/P001_M_Walk-normal/QC_REPORT.md) ([中文](C4_terrain/P001_M_Walk-normal/QC_REPORT-zh.md)) · [P001_M_Walk-fast](C4_terrain/P001_M_Walk-fast/QC_REPORT.md) ([中文](C4_terrain/P001_M_Walk-fast/QC_REPORT-zh.md))
  - **V-profile:** [P001_V_Walk-slow](C4_terrain/P001_V_Walk-slow/QC_REPORT.md) ([中文](C4_terrain/P001_V_Walk-slow/QC_REPORT-zh.md)) · [P001_V_Walk-normal](C4_terrain/P001_V_Walk-normal/QC_REPORT.md) ([中文](C4_terrain/P001_V_Walk-normal/QC_REPORT-zh.md)) · [P001_V_Walk-fast](C4_terrain/P001_V_Walk-fast/QC_REPORT.md) ([中文](C4_terrain/P001_V_Walk-fast/QC_REPORT-zh.md))
  - **A-profile:** [P001_A_Walk-slow](C4_terrain/P001_A_Walk-slow/QC_REPORT.md) ([中文](C4_terrain/P001_A_Walk-slow/QC_REPORT-zh.md)) · [P001_A_Walk-normal](C4_terrain/P001_A_Walk-normal/QC_REPORT.md) ([中文](C4_terrain/P001_A_Walk-normal/QC_REPORT-zh.md)) · [P001_A_Walk-fast](C4_terrain/P001_A_Walk-fast/QC_REPORT.md) ([中文](C4_terrain/P001_A_Walk-fast/QC_REPORT-zh.md))

## 6. Licensing and Compliance

- **Copyright:** © 2026 **BSR Intelligence Technology Company, Ltd.** (南京佰赛睿智能科技有限公司).
- **License:** **CC BY-NC 4.0** (`LICENSE` included at dataset root); commercial licensing & privacy/takedown inquiries: [contact@bsr-robotics.com](mailto:contact@bsr-robotics.com).
- **Responsible Use:** Users must not attempt to re-identify any recorded subject.

| Asset Directory | License | Notes |
|---|---|---|
| **data_raw_50pt/**, **data_c3d/**, **videos/**, meta/, assets/, QC_REPORT.md, QC_REPORT-zh.md | **CC BY-NC 4.0** (no SA, no ND) | Academic & non-commercial research friendly; commercial use requires written authorization |
| **data_smpl/** (converted SMPL `.npz` and Parquet) | **CC BY-NC 4.0 + SMPL / Meshcapade License Boundary** | Non-commercial research only; **zero `.pkl` model weights are bundled** |
| **scripts/** (archived separately in code repo) | **Apache-2.0** | Processing, export, and verification tooling |

### Citation

```bibtex
@dataset{bsr_kineforce_2026,
  author    = {{BSR Intelligence Technology Company, Ltd.}},
  title     = {{BSR-KINEFORCE}: Physics-Grounded Multimodal Motion Dataset},
  year      = {2026},
  publisher = {BSR Intelligence Technology Company, Ltd.},
  url       = {https://kineforce.bsr-robotics.com},
  note      = {License: CC BY-NC 4.0}
}
```

## 7. Acknowledgments

We gratefully acknowledge the hardware and technical support provided by **[FZMotion](https://ymate3d.com/)** (optical motion capture system) and **[NBIT FP](http://www.nbit6d.com/)** (6-axis force plate array) in enabling the synchronized multi-modal data acquisition for this dataset.

## 8. SMPL & AMASS Compliance Statement

All SMPL-derived kinematics strictly follow the **AMASS** distribution protocol and upstream **SMPL / Meshcapade** licensing terms:

- **Zero `.pkl` Model Redistribution:** `data_smpl/` contains only fitted motion/shape parameter vectors (`trans`, `poses`, `betas`, `joints_22`) and bundles **zero** official SMPL / SMPL-H / SMPL-X `.pkl` weights or proprietary template mesh assets.
- **Downstream Model Acquisition:** Obtain official body-model files directly from **[SMPL / Max Planck](https://smpl.is.tue.mpg.de/)** or **[AMASS](https://amass.is.tue.mpg.de/)**.
- **Non-Commercial Scope:** Restricted to non-commercial academic research under both CC BY-NC 4.0 and SMPL / AMASS / Meshcapade terms.
