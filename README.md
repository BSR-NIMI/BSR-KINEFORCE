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
  BSR-KINEFORCE provides temporally synchronized 100 Hz optical motion capture, 1000 Hz six-axis ground reaction forces and moments, AMASS-compatible SMPL kinematics, Type-2 C3D biomechanics data, and privacy-protected reference RGB video, supporting embodied robot training and evaluation as well as biomechanical analysis.
</p>

<p align="center">
  🌐 <b>Language / 语言</b>: <b>English</b> &nbsp;|&nbsp; <a href="https://huggingface.co/datasets/BSR-NIMI/BSR-KINEFORCE/blob/main/README-zh.md">简体中文 (README-zh.md)</a>
</p>

---

## Overview

- **Modalities & Scope:** LeRobot v3.0-style, AMASS & C3D multimodal dataset covering 6 synchronized locomotion actions from subject S01 (50-marker optical motion capture, 60-bone skeleton, fitted SMPL, 6D ground reaction force, and head-blurred reference RGB video) — **181,314 frames at 100 Hz** (**30.21 minutes**, subject mass 75 kg / height 183 cm). Currently populated with C1_locomotion; additional actions and categories follow the same directory layout, with each action package containing its own quality report.
- **Coordinate Frame & Sampling:** Right-handed **RFU** world coordinates (+X right, +Y forward, +Z up; LRDT native field frame) in SI units (m, N, N·m). Optical mocap and skeleton are recorded at **100 Hz**, SMPL at **50 Hz** (exact 2:1 frame alignment), net & per-foot 6D wrench and 40-plate Type-2 C3D channels at **1000 Hz**, and reference video at **30 fps**.
- **Missingness & Quality Guarantees:** Missing markers, unknown contact states, and rare missing 1000 Hz hardware samples are preserved explicitly via masks or nullable columns rather than filled with synthetic zeros or interpolated. Multi-foot shared force plates are never artificially split across feet. Each action directory includes human-readable and JSON quality reports covering 10 quantitative physical and geometric gates.

## Preview — S01_walk_normal (walking)

<div align="center">
  <img src="assets/C1_walk_normal_verification_keyframes.png" alt="S01_walk_normal verification keyframes" width="100%">
  <br><sub>Verification keyframes: 50-pt markers, fitted SMPL, 40-plate layout, foot GRF and synchronized force/error traces.</sub>
  <br><br>
  <img src="assets/C1_walk_normal_smpl_50pt_grf_preview.gif" alt="S01_walk_normal synchronized SMPL, markers and GRF preview" width="100%">
  <br><sub>Synchronized 3D preview: 50-pt markers, fitted SMPL and 40-plate GRF arrows.</sub>
</div>

These walking example (S01_walk_normal) previews are stored under the dataset root assets/ directory for README display; the dataset root itself contains no image files. Full-resolution verification assets for each action are located in each action's assets/ directory.

## 1. Repository Structure

```text
BSR-KINEFORCE/
├── README.md                                  # This dataset card (English)
├── README-zh.md                               # 中文数据集说明书
├── RELEASE_NOTES.md                           # Release notes and data scope declaration
├── LICENSE                                    # Layered license (CC BY-NC 4.0)
├── RELEASE_MANIFEST.json                      # Per-file SHA-256 manifest
├── meta/
│   └── kineforce_metadata.parquet             # Trial-level catalog & QC index (Dataset Viewer)
├── assets/
│   ├── bsr-logo.png                           # BSR 佰赛睿 logo shown above
│   ├── C1_walk_normal_verification_keyframes.png  # Whitespace-trimmed walking preview
│   └── C1_walk_normal_smpl_50pt_grf_preview.gif   # Whitespace-trimmed walking preview
└── C1_locomotion/
    ├── S01_turn_in_place/
    ├── S01_walk_backward/
    ├── S01_walk_fast/
    ├── S01_walk_normal/
    ├── S01_walk_sideways/
    └── S01_walk_slow/
        ├── QC_REPORT.md                       # This action's quality report (English)
        ├── QC_REPORT-zh.md                    # 该动作的质量报告（中文）
        ├── meta/
        │   ├── info.json                      # Schema, 40-plate layout, field definitions
        │   ├── stats.json                     # Channel mean/std/min/max (50pt + GRF + SMPL)
        │   ├── episodes.parquet               # Episode index, action label, QC grades, subject info
        │   ├── tasks.parquet
        │   ├── subtasks.parquet                     # Fine-grained straight/turn segments, turn angle & text description
        │   └── qc_report.json                 # This action's quality report (machine-readable)
        ├── data_raw_50pt/chunk-000/file-000.parquet
        ├── data_c3d/S01_C1_<action>_RUNxxx_0kg_20261216.c3d
        ├── data_smpl/chunk-000/file-000.parquet
        ├── data_smpl/amass_npz/S01_C1_<action>_RUNxxx_0kg_20261216.npz
        ├── videos/observation.images.ref_cam/chunk-000/file-000.mp4
        └── assets/                            # Verification keyframes and synchronized preview GIF
```

Every action directory shares the exact same data layout and contains a quality report triplet: QC_REPORT.md, QC_REPORT-zh.md, and meta/qc_report.json.

### Action Category Taxonomy (C1–C6)

Beyond flat-ground locomotion (C1_locomotion/), this dataset is designed around six top-level humanoid motion categories sharing the exact same schema, coordinate frame, and multi-modal structure. Additional categories, actions, and subjects will be added continuously as data collection progresses:

| Category Directory | Action Category | Representative Scenarios | Status |
| :--- | :--- | :--- | :-: |
| C1_locomotion/ | Omnidirectional Locomotion | Slow/normal/fast walking, backward & sideways walking, in-place turning, figure-8 & start-stop | **Available** (6 actions) |
| C2_transition/ | Posture Transition & Balance | Stand-to-squat, sit-to-stand, single-leg balance, bending/pick-up, weight shifting | Upcoming |
| C3_agility/ | Dynamic & Agile Gaits | Jogging/running, sudden stop & sharp turn, bipedal/single-leg jumping, obstacle stepping | Upcoming |
| C4_terrain/ | Complex Terrain Traversal | Up/down slopes, up/down stairs, discrete uneven terrain, rigid-to-compliant surface transitions | Upcoming |
| C5_perturbation/ | External Perturbation Recovery | Multi-directional push perturbations & stepping balance recovery during standing/walking | Upcoming |
| C6_loco_manipulation/ | Loco-Manipulation & Load Carrying | Bimanual box carrying, single-hand carrying, pushing/pulling, walking with upper-limb manipulation | Upcoming |

## 2. Dataset Summary and QC Status

| Action | Trial ID | Frames @100 Hz | Complete / Force-Valid Steps | QC grade | Steady closure (root / CoM) | SMPL MPMPE | Mid-stance slip |
|---|---:|---:|---:|---:|---:|---:|---:|
| [walk_slow](C1_locomotion/S01_walk_slow/) | RUN-001 | 29,958 | 347 / 333 (96.0%) | [A](C1_locomotion/S01_walk_slow/QC_REPORT.md) | 1.90% / **1.55%** | 8.99 mm | 0.0031 m/s |
| [walk_normal](C1_locomotion/S01_walk_normal/) | RUN-002 | 29,882 | 419 / 401 (95.7%) | [A](C1_locomotion/S01_walk_normal/QC_REPORT.md) | 2.26% / **1.75%** | 9.50 mm | 0.0046 m/s |
| [walk_fast](C1_locomotion/S01_walk_fast/) | RUN-003 | 30,910 | 503 / 483 (96.0%) | [A](C1_locomotion/S01_walk_fast/QC_REPORT.md) | 2.60% / **2.01%** | 9.97 mm | 0.0072 m/s |
| [walk_backward](C1_locomotion/S01_walk_backward/) | RUN-004 | 30,488 | 458 / 452 (98.7%) | [A](C1_locomotion/S01_walk_backward/QC_REPORT.md) | 3.27% / **2.92%** | 9.79 mm | 0.0116 m/s |
| [walk_sideways](C1_locomotion/S01_walk_sideways/) | RUN-005 | 30,008 | 475 / 475 (100.0%) | [A](C1_locomotion/S01_walk_sideways/QC_REPORT.md) | 2.76% / **2.73%** | 9.39 mm | 0.0040 m/s |
| [turn_in_place](C1_locomotion/S01_turn_in_place/) | RUN-006 | 30,068 | 240 / 114 (47.5%) | [B](C1_locomotion/S01_turn_in_place/QC_REPORT.md) | 2.06% / **1.95%** | 9.63 mm | 0.0012 m/s |

- Total: **181,314 frames @100 Hz**, **30.21 min**, subject S01, mass 75 kg, height 183 cm.
- QC distribution: **S=0, A=5, B=1, C=0, Reject=0**. Full-episode S/A train-eligible: **5/6**. Mean 5-second clean-window ratio: **96.94%**.
- Transient optical ghost spikes and marker-label swaps have been detected and cleaned without synthetic or interpolated marker positions; excluded samples are masked via observation.markers_valid=false. Per-action event details are recorded in QC_REPORT.md §5 and meta/marker_despike.json.
- turn_in_place is B because critical marker gap is 0.25 s; all other 5 episodes are Grade A (all SMPL G8/G9 gates pass at Grade S).
- B/C/Reject are quality grades, not license status. Filter full-episode or windowed training slices using each group's meta/episodes.parquet (l4_train_eligible_full, l4_clean_window5s_ratio_pct) and QC_REPORT.md.

## 3. Dataset Contract and Field Semantics

- **Sampling & Modalities:** Optical 50-marker motion capture and 60-bone skeleton kinematics at **100 Hz**; fitted SMPL kinematics at **50 Hz** (exact 2:1 frame alignment); net ground reaction force (observation.ft_total_grf_1000hz) and per-foot 6D force/moment (observation.ft_left_1000hz, observation.ft_right_1000hz, plus 100 Hz observation.ft_left, observation.ft_right) at **1000 Hz**; Type-2 C3D combining 100 Hz markers and **40-plate × 1000 Hz** force platforms; and **30 fps** head-blurred reference RGB video.
- **Coordinate System & Units:** Right-handed **RFU** world coordinates (+X right, +Y forward, +Z up; LRDT native field frame) in SI units (m, N, N·m). Skeleton rotations are parent-relative local XYZW quaternions, with Hips carrying the global RFU root orientation.
- **Native 1000 Hz Per-Foot Force & Millisecond Boundaries (`lrdt-processed-v1.2`):** `observation.ft_{left,right}_1000hz` (`float32[60]`, nullable) preserves LRDT native 1000 Hz per-foot 6D wrenches with exact per-sample `_valid`, `_state` (`0=absent, 1=valid, 2=partial_invalid, 3=missing_invalid`), `_valid_count`, `l1.step_id_*_1000hz`, `l1.edge_sample_*_1000hz`, `l1.step_complete_*`, `l1.friction_margin_*_pct`, and `source_lrdt_frame_idx`. 100 Hz `observation.ft_{left,right}` averages valid (`state==1`) samples only, excluding partial diagnostic subtotals (`state==2`). Whole-step summaries are stored in `meta/foot_steps.parquet`; read-only pelvis heading/yaw rate/CoM velocity (`lrdt.pelvis_heading_deg`, `lrdt.pelvis_yaw_rate_deg_s`, `lrdt.com_vel_rfu`) and automatic labels (`meta/lrdt_auto_labels.parquet`) are preserved alongside manual L2 `subtasks.parquet`.
- **Stance, Steps & Force Validity:** l1.in_stance_{left, right}, l1.contact_mode, l1.step_id_{left, right}, l1.plates_{left, right}, l1.attribution_{left, right}, l1.shared_{left, right}, l1.shared_plate_flag, l1.unknown_{left, right}, l1.foot_force_valid_{left, right}, and l1.step_force_valid_{left, right} define foot-ground contact, assigned force plates, and complete-step force validity. Use l1.step_force_valid_{left, right} to select complete single-foot stance kinetics and observation.ft_total_grf_1000hz for complete net ground reaction force.
- **Foot Wrench & Center of Pressure:** Per-foot wrench channels summarize exclusive-plate ground reaction forces and moments expressed about the foot midfoot reference point. l1.support_cop_global_xy (with l1.support_cop_valid) provides the overall ground support Center of Pressure (CoP), while l1.cop_{left, right}_local_xy and l1.cop_{left, right}_global_xy provide single-foot CoP relative to midfoot XY and in global RFU XY respectively.
- **Nullability & Missingness:** l1.in_stance_{left, right}, l1.contact_mode (0=flight, 1=left, 2=right, 3=double when l1.contact_mode_valid=true), l1.gait_state_{left, right}, l1.friction_util_{left, right}, l1.slip_flag_{left, right}, l1.impact_flag_{left, right}, and per-foot CoP vectors are nullable and stored as null whenever stance or plate ownership is unknown (l1.in_stance_{left, right}_valid=false, l1.unknown_{left, right}=true). Missing markers (observation.markers_valid=false), untracked bones (observation.bones_valid=false), and missing 1000 Hz net-force samples (observation.ft_total_grf_1000hz_valid=false) are explicitly indicated by validity masks (0 sentinel for vectors; null for 1000 Hz net-force samples).
- **C3D Force Platforms:** Every C3D file provides 100 Hz 50-marker trajectories synchronized with **40 Type-2 force platforms at 1000 Hz**, with plate surfaces at z = 0 m and plate-surface moments in SI units.
- **Foot Slip Metric:** Horizontal contact-patch speed computed over foot points within z <= z_min(t) + 2.5 cm (l1.slip_flag_{left, right} threshold 0.10 m/s; primary QC evaluated on non-pivot mid-stance gait_state==3).
- **Sub-Action & Turning Annotations:** Each action's meta/subtasks.parquet partitions the trial into atomic [start_frame, end_frame) intervals distinguishing steady straight gait (walk_slow, walk_normal, walk_fast, walk_backward, walk_sideways), directional turning maneuvers (walk_{slow, normal, fast, backward}_turn_{left, right}, turn_in_place_{left, right}), quiet standing pauses (stand_still), on-plate start/stop gait transitions when present (gait_initiation, gait_termination via CoP APA, single-support onset, and 85% steady-speed bounds), and off-plate transitions (walk_transition_off_plate), with per-segment turn_direction, turn_angle_deg, mean_forward_speed_mps, natural-language description, and segment QC grade.
- **SMPL (50 Hz) & AMASS NPZ:** All six actions of subject S01 share consistent frozen subject shape (betas), 50-marker skin offsets, and a uniform shoe-sole ground-alignment offset (26.41 mm, keeping mid-stance barefoot SMPL soles at 0.96–1.06 mm with penetration P99 <= 2.02 mm, recorded in smpl_shoe_sole_offset_mm; raw 100 Hz data_raw_50pt and C3D keep original shod laboratory coordinates untouched). Each SMPL row frame_index=i aligns to 100 Hz frame 2i (recorded in source_main_frame_index) and carries synchronized stance, step, shared/unknown, and force-validity flags in both 50 Hz Parquet (nullable) and AMASS NPZ (fixed arrays with in_stance_{left, right}_valid and -1 for unknown gait_state).

## 4. Quick Load Examples

Paths below use C1_locomotion/S01_walk_normal; replace the action directory for another episode.

**Format & compatibility note:** This archive uses a **LeRobot v3.0-style chunked Parquet layout** extended for multimodal biomechanics (data_raw_50pt/, data_smpl/, data_c3d/, flat meta/episodes.parquet, and nullable Arrow columns preserving unknown/missing semantics). It is **not** intended for direct loading with official lerobot's LeRobotDataset without a thin adapter; use the verified pyarrow / numpy / ezc3d / imageio examples below.

**Dependencies** (pyav can replace ffmpeg for MP4 reading; pandas is optional if reading directly with pyarrow):

```bash
pip install numpy pyarrow pandas ezc3d "imageio[ffmpeg]"
```

### A. Load 100 Hz 50-pt Mocap + 1000 Hz Total Force (LeRobot v3.0-style Parquet)

```python
import numpy as np
import pyarrow.parquet as pq

tbl = pq.read_table("C1_locomotion/S01_walk_normal/data_raw_50pt/chunk-000/file-000.parquet")
df = tbl.to_pandas()
print(df[["episode_index", "frame_index", "timestamp", "l1.contact_mode", "l1.shared_plate_flag"]].head())

# 1000 Hz net GRF, flattened: (29882, 10, 3) -> (298820, 3) N; NaN = missing sample
grf_1000hz = tbl["observation.ft_total_grf_1000hz"].combine_chunks().values.to_numpy(zero_copy_only=False).reshape(-1, 3)
grf_1000hz_valid = np.asarray(tbl["observation.ft_total_grf_1000hz_valid"].to_pylist(), dtype=bool).reshape(-1)
```

### B. Load SMPL Universal Format (50 Hz, exact 2:1 aligned)

```python
import pyarrow.parquet as pq

tbl_smpl = pq.read_table("C1_locomotion/S01_walk_normal/data_smpl/chunk-000/file-000.parquet")
print(tbl_smpl.schema)

# Example: 50 Hz rows eligible for complete-step left-foot force analysis.
# Keep unknown/shared flags visible; do not read unknown contact as definite swing.
smpl = tbl_smpl.to_pandas()
eligible_left = (~smpl["l1.unknown_left"]) & smpl["l1.step_force_valid_left"]
```

### C. Load AMASS-Compatible .npz

```python
import numpy as np

amass = np.load("C1_locomotion/S01_walk_normal/data_smpl/amass_npz/S01_C1_walk_normal_RUN002_0kg_20261216.npz")
trans = amass["trans"]       # (14941, 3) m, global RFU
poses = amass["poses"]       # (14941, 72) axis-angle
betas = amass["betas"]       # (10,) frozen subject shape
ft_left = amass["ft_left"]   # (14941, 6) exclusive-plate foot GRF/GRM (may be partial or 0 on shared frames)
```

### D. Load Full 1000 Hz C3D (100 Hz Markers + 1000 Hz × 40 Type-2 Platforms)

```python
import ezc3d

c3d = ezc3d.c3d("C1_locomotion/S01_walk_normal/data_c3d/S01_C1_walk_normal_RUN002_0kg_20261216.c3d", extract_forceplat_data=True)
points_mm = c3d["data"]["points"]      # (4, 50, 29882) mm @ 100 Hz
platforms = c3d["data"]["platform"]    # 40 Type-2 platforms @ 1000 Hz
print(platforms[0]["force"].shape, platforms[0]["center_of_pressure"].shape)
```

All 6 C3Ds contain full 40-plate × 1000 Hz calibrated waveforms decoded losslessly from `LRTSFP2` and cross-validated against `processed/force_plates.parquet`, plus confirmed refined `foot_step` events (`EVENT` groups). Rare hardware packet-loss samples inside the trial window are written explicitly as `NaN` on the affected analog channels (`LRDT:MISSING_ANALOG_CHANNELS`: RUN-004: 2 samples / 12 ch, RUN-006: 391 samples / 2,346 ch; RUN-001/002/003/005: 0).

### E. Load Synchronized Reference Video

```python
import imageio.v3 as iio

path = "C1_locomotion/S01_walk_normal/videos/observation.images.ref_cam/chunk-000/file-000.mp4"
meta = iio.immeta(path)
frame0 = iio.imread(path, index=0)
print(frame0.shape, meta)
```

## 5. Per-Action Quality Reports

Each action directory carries its own report:

- [S01_walk_slow/QC_REPORT.md](C1_locomotion/S01_walk_slow/QC_REPORT.md) ([中文](C1_locomotion/S01_walk_slow/QC_REPORT-zh.md))
- [S01_walk_normal/QC_REPORT.md](C1_locomotion/S01_walk_normal/QC_REPORT.md) ([中文](C1_locomotion/S01_walk_normal/QC_REPORT-zh.md))
- [S01_walk_fast/QC_REPORT.md](C1_locomotion/S01_walk_fast/QC_REPORT.md) ([中文](C1_locomotion/S01_walk_fast/QC_REPORT-zh.md))
- [S01_walk_backward/QC_REPORT.md](C1_locomotion/S01_walk_backward/QC_REPORT.md) ([中文](C1_locomotion/S01_walk_backward/QC_REPORT-zh.md))
- [S01_walk_sideways/QC_REPORT.md](C1_locomotion/S01_walk_sideways/QC_REPORT.md) ([中文](C1_locomotion/S01_walk_sideways/QC_REPORT-zh.md))
- [S01_turn_in_place/QC_REPORT.md](C1_locomotion/S01_turn_in_place/QC_REPORT.md) ([中文](C1_locomotion/S01_turn_in_place/QC_REPORT-zh.md))

The reports cover ten quantitative quality gates (engineering redlines, hardware sync, force health, optical gaps/spikes/STA, quaternion norm, vertical dynamics closure, non-pivot foot slip, ground penetration, SMPL accuracy, joint limits & SPARC smoothness; periodic CoP spatial calibration is conducted as a separate lab maintenance report) along with episode, subtask, and 5 s-window grades.

## 6. Licensing and Compliance

- **Copyright:** © 2026 **BSR Intelligence Technology Company, Ltd.** (南京佰赛睿智能科技有限公司).
- **License:** **CC BY-NC 4.0** (LICENSE file included at dataset root); commercial licensing & privacy/takedown inquiries: [contact@bsr-robotics.com](mailto:contact@bsr-robotics.com).
- **Responsible Use:** Users must not attempt to re-identify any recorded subject.

| Asset Directory | License | Notes |
|---|---|---|
| **data_raw_50pt/**, **data_c3d/**, **videos/**, meta/, assets/, QC_REPORT.md, QC_REPORT-zh.md | **CC BY-NC 4.0** (no SA, no ND) | Academic & non-commercial research friendly; commercial use requires separate written authorization |
| **data_smpl/** (converted SMPL .npz and Parquet) | **CC BY-NC 4.0 + SMPL / Meshcapade License Boundary** | Non-commercial research only; **zero .pkl model weights are bundled** |
| **scripts/** (archived separately in code repo) | **Apache-2.0** | Processing, export, and verification tooling |

### Citation

If you use this dataset in your research, please cite:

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

*Note on derived feature naming:* l2.cmd_root_vel is back-computed from observed trajectories (not an external controller command); h_com inside that vector refers to pelvis/root height rather than whole-body CoM; l1.friction_util_{left, right} stores the unnormalized tangential-to-normal force ratio (|F_xy| / F_z), not divided by static friction coefficient mu.

RELEASE_MANIFEST.json lists the SHA-256 checksum of every packaged file except the manifest itself; an identical sidecar manifest is kept next to the release zip.

## 7. Acknowledgments

We gratefully acknowledge the hardware and technical support provided by **[FZMotion](https://ymate3d.com/)** (optical motion capture system) and **[NBIT FP](http://www.nbit6d.com/)** (6-axis force plate array) in enabling the synchronized multi-modal data acquisition for this dataset.

## 8. SMPL & AMASS Compliance Statement

All SMPL-derived kinematics in this dataset strictly follow the **AMASS** distribution protocol and upstream **SMPL / Meshcapade** licensing terms:

- **Zero .pkl Model Redistribution:** In strict compliance with AMASS open-release practice, data_smpl/ contains only fitted motion/shape parameter vectors (trans, poses, betas, joints_22) and bundles **zero** official SMPL / SMPL-H / SMPL-X .pkl weights or proprietary template mesh assets.
- **Downstream Model Acquisition:** Users requiring forward SMPL skinning or mesh reconstruction must obtain official body-model files directly from the official **[SMPL / Max Planck portal](https://smpl.is.tue.mpg.de/)** (or **[AMASS](https://amass.is.tue.mpg.de/)**) and agree to their official terms.
- **Non-Commercial Scope:** Use of data_smpl/ is restricted to non-commercial academic research under both CC BY-NC 4.0 and the SMPL / AMASS / Meshcapade licenses; any commercial use requires separate written authorization from both BSR Intelligence Technology Company, Ltd. ([contact@bsr-robotics.com](mailto:contact@bsr-robotics.com)) and the SMPL / AMASS rights holders.
