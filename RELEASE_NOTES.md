## 2026-12-31 (v1.5.1) — Terrain-Aware `19.0 mm` Shoe-Sole Ground Alignment for `C4_terrain` SMPL & Multi-Terrain 2×2 Preview

- **`C4_terrain` SMPL Barefoot Sole-to-Plate Alignment (`--shoe-sole-mm 19.0`):** Refitted all 39 `C4_terrain` (`M / V / A`) SMPL episodes using the lab-measured subject shoe-sole thickness (`180.0 cm shod - 178.1 cm barefoot = 19.0 mm`) with terrain-aware `signed_height_above_terrain` anti-penetration and sole-pinning losses. Mid-stance barefoot SMPL soles now hug the 3D tilted plates at **`0.64–0.97 mm`** median clearance across all 39 trials (`M`: `0.80 mm`, `V`: `0.85 mm`, `A`: `0.83 mm`; G8 penetration `P99 = 1.60–3.27 mm`, **58/58 Grade S**).
- **Updated Previews & Verification:** Refreshed all 9 `C4_terrain/*/assets/` previews, root 2×2 all-terrain Perspective View GIF (`assets/multi_terrain_perspective_grf_preview.gif`), QC reports, root metadata (`S=5, A=25, B=28, C=0, Reject=0`), and `RELEASE_MANIFEST.json` (`15/15` groups pass `verify_dataset.py` + `audit_lrdt_dataset.py`).

## 2026-12-31 (v1.5) — 3D Complex Terrains (`C4_terrain`: M / V / A), Flat Locomotion Expansion (`+52` Grade-B+ Episodes) & 6-DOF Rigid-Body Observability QC

- **Expanded to 15 Action Groups / 58 Episodes (`218,748` frames @100 Hz, `36.46 min`, `100%` Grade B or above):**
  - Added **9 new `C4_terrain/` groups (39 Grade-B+ episodes)** covering 3D tilted force-plate arrays: **M-profile** (14 eps: `M_Walk-slow` 5A, `M_Walk-normal` 5A, `M_Walk-fast` 4B; 18 active plates), **V-profile** (14 eps: `V_Walk-slow` 4A, `V_Walk-normal` 5A/1B, `V_Walk-fast` 4B; 17 active plates), and **A-profile** (11 eps: `A_Walk-slow` 1B, `A_Walk-normal` 5B, `A_Walk-fast` 5B; 17 active plates, strictly cropped to on-plate `Fz >= 20 N, pad=0.0 s`).
  - Appended **13 new `2026-12-30` flat-ground (`F`) Grade-B+ episodes** into `C1_locomotion/P001_F_Walk-{slow,normal,fast}` (now 6 / 5 / 5 episodes respectively) alongside all 6 preserved `2026-12-16` 5-minute runs (19 total `C1_locomotion` episodes), using per-session skin-marker offset calibration with locked `P001` `betas` (`same_subject_betas_frozen = true` across all 15 groups).
  - Strictly excluded all Grade `C` and `Reject` runs (11 excluded trials + `EXP-016/RUN-002`).
- **3D Tilted-Plate Geometry & Terrain-Aware SMPL / QC (`lrdt-layout-v2`):**
  - Preserved per-plate 3D poses (`local_to_world_plates`, `plate_size_m`) and `preparation_areas_flu_m` in `meta/info.json`; upgraded SMPL anti-penetration/contact fitting, G8 ground-penetration checks, and 3D visual verification previews to true tilted plate surfaces.
  - Upgraded G2/G6 vertical dynamics closure and sync evaluation to operate on full-body on-plate support spans (`Fz >= 0.80 mg`).
- **Gate 4 Upgraded to 6-DOF Rigid-Body Observability (Non-Interpolated Mocap Standard):**
  - Replaced single-marker spline-gap heuristics (`l4_max_gap_*`) with 11-cluster anatomical 6-DOF rigid-body observability (`l4_rigid_observable_pct`, `l4_rigid_underdet_core_s`, `l4_rigid_underdet_aux_s`, `l4_rigid_worst_segment`) across all 15 groups.
- **Full Verification:** All **15/15 groups** pass `verify_dataset.py`, `audit_lrdt_dataset.py`, and `same_subject_betas_frozen = true` (QC distribution: **S=5, A=27, B=26, C=0, Reject=0**; zero `.pkl` weights; root `meta/kineforce_metadata.parquet`, `meta/lrdt_provenance.json`, `meta/lrdt_semantic_audit.json`, and `RELEASE_MANIFEST.json` regenerated).

## 2026-12-31 — Semantic Subtask & Transition-State Labels Disabled

- **Semantic Segmentation & Transition Labels Shielded:** Disabled Stage 2b fine-grained motion semantic segmentation and transition-state labeling (`gait_initiation`, `gait_termination`, `walk_transition_off_plate`, directional turn splits) by default (`l2_num_subtasks = 0`, `l2_labeling_method = "disabled"`, empty 0-row `meta/subtasks.parquet` placeholder). Physical body-frame `l2.cmd_root_vel` and episode-level action labels are preserved.
- **Verification:** All 6 groups in `BSR-KINEFORCE/C1_locomotion/` refreshed and verified (`verify_dataset.py` + `audit_lrdt_dataset.py` 6/6 PASS).

## 2026-12-30 — Pure LRDT v1.4 FLU Frame & `<SubjectID>_<Terrain>_<Action>` Directory Upgrade

- **Global Coordinate Frame Upgraded to Pure LRDT v1.4 FLU (`+X` forward, `+Y` left, `+Z` up):** Rebuilt all 6 episodes from `lrdt-processed-v1.4` native FLU outputs (markers, 60-bone skeleton, 1000 Hz 40-plate/per-foot 6D wrenches, ground-aligned SMPL, Type-2 C3D, and 3D preview assets).
- **Subject & Terrain Directory Schema (`P001_<Terrain>_<Action>`):** Migrated subject numbering from `S01` to `P001+` and added terrain code prefix (`F=flat`, `A`, `V`, `M`, `SL=slope`, `ST=stairs`, `U=uneven`) across all sub-action directories, C3D/AMASS filenames, `meta/kineforce_metadata.parquet`, `meta/lrdt_provenance.json`, `README.md`, `README-zh.md`, and `RELEASE_MANIFEST.json`.
- **Verification:** 6/6 groups pass `verify_dataset.py` and `audit_lrdt_dataset.py` (5 A / 1 B / 0 Reject; zero `.pkl` weights).

## 2026-12-25 — Unified Native LRDT RFU Coordinate Frame

- **Global Coordinate Frame Unified to RFU (`+X` right, `+Y` forward, `+Z` up):** Removed secondary `RFU -> FLU` rotation in downstream packaging. All LRDT field quantities (total & per-foot 1000 Hz 6D wrenches, CoP, midfoot, whole-body CoM, CoM velocity `lrdt.com_vel_rfu`, and `meta/foot_steps.parquet`) are now preserved verbatim in LRDT's native RFU frame; optical markers, 60-bone skeleton, ground-aligned SMPL, 40-plate Type-2 C3D, and 3D preview assets are co-registered in RFU.
- **Verified Full 6-Run Rebuild (`with_fp2` + `--ground-align`):** 5 A / 1 B / 0 Reject, 96.94% mean 5 s clean window, 26/26 semantic audit pass across all 6 action groups, zero `.pkl` weights, zero scripts.

# BSR-KINEFORCE (Physics-Grounded Multimodal Motion Dataset) — Release Notes

## 2026-12-24 Update (`lrdt-processed-v1.2` + Lossless `with_fp2` + Option-A `NaN` C3D + Ground-Aligned SMPL)

- **Authoritative Source Upgraded to `lrdt-processed-v1.2` (2026-12-24 EXP-20261216-LLY-01):** Program fingerprint `6447a0f5becebe4bfac519a8f8b66231dd1fab25b7f8c01c313fa9e865f6a723`; all 6 runs cross-checked end-to-end (2,451 total / 2,442 complete / 2,258 force-valid steps).
- **Native 1000 Hz Per-Foot Forces & Millisecond Step Boundaries:** Preserves LRDT native 1000 Hz `force_feet.parquet` in nullable `observation.ft_{left,right}_1000hz` (`float32[60]`) with per-sample `_valid`, `_state` (`0/1/2/3`), `_valid_count`, `l1.step_id_*_1000hz`, `l1.edge_sample_*_1000hz`, `l1.step_complete_*`, `l1.friction_margin_*_pct`, and `source_lrdt_frame_idx`. 100 Hz `observation.ft_{left,right}` excludes `state==2` partial diagnostic subtotals.
- **New Auxiliary Metadata Tables:** Added `meta/foot_steps.parquet` (whole-step boundaries, completeness, validity, FLU impulse/peaks) and read-only `meta/lrdt_auto_labels.parquet` (A1/A2/A3 automatic directional labels, preserving manual L2 `subtasks.parquet`), plus read-only `lrdt.pelvis_heading_deg`, `lrdt.pelvis_yaw_rate_deg_s`, and `lrdt.com_vel_flu`.
- **Lossless `LRTSFP2` Full 40-Plate 1000 Hz + Option-A C3D:** All 6 C3Ds decoded losslessly from `raw/force-raw.bin` (`LRTSFP2`) and row-by-row cross-validated against all 3,680,956 retained rows in `processed/force_plates.parquet` (0 mismatches, max error `3.05e-5 N`). Rare missing/invalid plate samples inside the trial window are written explicitly as `NaN` (`LRDT:MISSING_ANALOG_CHANNELS`: RUN-004 = 12 ch, RUN-006 = 2,346 ch; others = 0) and confirmed refined `foot_step` boundaries are embedded in `EVENT` groups.
- **Ground-Aligned SMPL (`--ground-align`) & Full 4-Modality QC:** Frozen S01 shoe-sole compensation `26.41 mm` keeps mid-stance SMPL soles at `0.96–1.06 mm` (penetration `P99 <= 2.02 mm`, `MPMPE = 8.99–9.97 mm`). Full 4-modality 10-gate QC: **S=0, A=5, B=1, C=0, Reject=0** (5/6 full-episode S/A; mean 5 s clean window `96.94%`); 26/26 semantic audit passed across all 6 groups.

---

## Source and scope

- Dataset: `BSR-KINEFORCE`; currently populated action category: `C1_locomotion` (S01, six locomotion episodes, 30.21 min).
- Edition: **First Edition (v1.0)** — the first public release of this dataset. The data-package directory and archive names carry no version suffix; the edition is recorded here and in metadata.
- Scope note: only `C1_locomotion` is populated in the first edition; this is a temporary snapshot. More actions and categories will be added in future editions.
- Authoritative source: LRDT `lrdt-processed-v1.1`, program **`58081891`** (foot algorithm `lrdt-observation-replay-foot-v21`, foot attribution **`projection_cop_temporal_v13`**, foot steps `bilateral_support_v6`), rebuilt 2026-12-21 (per-run recipe/layout/quality hashes in `meta/lrdt_provenance.json`).
- License: **CC BY-NC 4.0** (no SA, no ND) for dataset assets (see `LICENSE`); SMPL parameters remain subject to upstream SMPL / Meshcapade boundaries (zero `.pkl` weights); scripts archived under Apache-2.0. Copyright holder: BSR Intelligence Technology Company, Ltd. (南京佰赛睿智能科技有限公司); commercial-licensing contact: `contact@bsr-robotics.com`.
- Processed runs `RUN-001..006`; legacy station mapping `RUN-165..170` is preserved in `source_legacy_run_id`.
- Frozen LRDT session subject: mass 75 kg, height 183 cm. Gravity: 9.80665 m/s².

## What this first edition contains

- Consumes LRDT `force_feet`, `force_total`, `force_plates`, `events`, `force_status` and `quality.json`: no hard 20 N foot contact, no legacy v4 foot attribution, no 25/15 N per-foot hysteresis.
- Dataset frame remains **FLU**. LRDT RFU field force/moment/CoP/midfoot/CoM are rotated to FLU; native markers/skeleton use the frozen layout registration.
- Markers: missingness preserved (0 sentinel + `markers_valid` mask), no interpolation.
- Added **marker-despike-v1** before final packaging/SMPL/C3D/QC: adaptive per-marker speed threshold `max(3.0 m/s, 2.0 × p99.5)`; simultaneous reciprocal jumps of two markers are exactly relabelled as a label swap; other ghost peaks/short excursions are rejected with `markers_valid=false` (no interpolation). `RUN-005` (sideways) restored a 21-frame `RThighSide ↔ RWristIn` swap (dataset frames 14709–14729) and rejected 2 `WaistLFront` ghost samples (6184–6185); `RUN-002` (normal) rejected 1 `LThighSide` ghost sample (1109). Other runs: no events. SMPL was refit with frozen calibration for the two affected runs; C3D markers were re-exported. Full audit in each action's `meta/marker_despike.json` and `QC_REPORT.md` §3.
- Skeleton quats: LRDT absolute native quats converted to parent-relative local quats; Hips carries the FLU global root orientation.
- CoP: old `l1.zmp_global_xy` removed; `l1.support_cop_global_xy` is LRDT `force_total.cop_m` (support CoP, **not a classic ZMP**) with validity/reason.
- Step/share state: `l1.in_stance_*`, `l1.step_id_*`, `l1.step_force_valid_*`, `l1.step_has_shared_*`, `l1.step_has_unknown_*`, `l1.shared_*`, `l1.unknown_*`, `l1.foot_force_valid_*`, `l1.plates_*`, `l1.attribution_*`.
- `contact_*` is a compatibility alias of `in_stance_*`. Shared/unknown frames may have partial or zero exclusive-plate foot force; use `step_force_valid_*` for complete-step force eligibility and `observation.ft_total_grf_1000hz` (with its validity mask) for complete net force.
- The dataset exports no 100 Hz total-force aggregate. `observation.ft_total_grf_1000hz` keeps LRDT missing samples as null, with `observation.ft_total_grf_1000hz_valid`, `observation.ft_total_grf_1000hz_valid_count` and `observation.ft_total_grf_1000hz_complete`; missing samples are never filled with zero.
- SMPL 50 Hz Parquet and AMASS NPZ now carry the matching state/filter fields from the sampled 100 Hz main-table frame (`source_main_frame_index = 2 * SMPL frame_index`): in_stance, per-side shared/unknown, step_id, step_has_shared/unknown, step_force_valid, step_invalid_reason, foot_force_valid, ft_1000hz_consistent flags and gait_state. These are sampled state flags, not 1000 Hz signals.
- LRDT unknown contact and downstream derived fields are preserved as unknown: main-table Parquet sets `in_stance_*`, `contact_*`, `contact_mode` (when either side unknown), `gait_state_*`, `friction_util_*`, `slip_flag_*`, `impact_flag_*` to `null` and `cop_*_local_xy`/`global_xy` to `[null, null]` (`in_stance_*_valid=false`). SMPL 50 Hz Parquet follows the same nullable rule (including `gait_state_*`); NPZ uses `in_stance_*_valid` (`false` placeholder) and `-1` sentinel for unknown `gait_state_*`.
- **Adaptive fine-grained turn & on-plate gait-transition segmentation (`protocol_label_plus_adaptive_turn_v4`, 2026-12-22):** `populate_l2_labels.py` segments walking U-turns / turns (`walk_{slow, normal, fast, backward}_turn_{left, right}` and `turn_in_place_{left, right}`) using global `observation.root_quat` yaw rate, a per-trial self-calibrated straight-sway baseline (`edge_thr = clip(1.15 * sway_med, 0.18, 0.40)` rad/s), 1 s signed core detection (`>= 0.35 rad/s`), and net yaw validation (`|Δψ| >= 45°`), plus Option-A on-plate gait transition detection (`gait_initiation` and `gait_termination` anchored on `stand_still` via CoP APA, single-support stepping, and 85% steady-speed bounds; off-plate intervals remain `walk_transition_off_plate`). `meta/subtasks.parquet` adds `turn_direction`, `turn_angle_deg`, `mean_forward_speed_mps`, and `description`, with per-segment QC recomputed across all 6 trials (`S01_walk_slow`: 91, `walk_normal`: 131, `walk_fast`: 171, `walk_backward`: 133, `walk_sideways`: 2, `turn_in_place`: 127 subtasks).
- **Full native 1000 Hz per-foot & 40-plate C3D upgrade (verified 2026-12-21 build):** `step1_ingest_lrdt_processed.py --raw-force-bin` decodes full native 1000 Hz calibrated 40-plate wrench directly from `raw/force-raw.bin` using LRDT's exact `baseline.mean_counts`, gains, and `-28 mm` moment-origin shift. Per-foot 1000 Hz inconsistencies dropped from **43 → 0** across all 250,835 valid rows (`max diff ≤ 4.88e-5`); all 6 `data_c3d/*.c3d` files contain full 40-plate × 1000 Hz waveforms (`ezc3d` round-trip max GRF diff `0.0 N`, Gate 7 CoP in-plate % unchanged).
- QC pipeline upgrades (2026-12-20): Gate 3 drift is now `null` (`not_independently_measured`); Gate 1/7/10/11 enforce `required_modalities` (missing required → `Reject`, optional absent → `N/A`, no default `100%` CoP pass); every gate emits 4-field `gate_details` (`scope/executed/result/reason`); Gate 6 now reports both root-pelvis proxy and whole-body `lrdt.com_pos` dynamics closure; sync lag discloses `10.0 ms` integer-frame step; local absolute host paths removed from `lrdt_provenance.json`, `lrdt_semantic_audit.json`, and all 6 `meta/qc_report.json`.
- Release layout: quality reports are **per action**. Each `C1_locomotion/S01_*/` contains `QC_REPORT.md` and `meta/qc_report.json`; there is no unified root-level QC report. Per-action `README.md`/`README-zh.md` files were removed; the root `README.md`/`README-zh.md` are the only dataset cards.
- Root README preview: `bsr-logo.png` and the `S01_walk_normal` walking example figures (`C1_walk_normal_verification_keyframes.png`, `C1_walk_normal_smpl_50pt_grf_preview.gif`) are stored under the dataset-root `assets/` subdirectory for display; no image files are placed directly at the dataset root. The two figures are whitespace-trimmed, full-width display copies concatenated in one HTML block to remove excess vertical gaps; originals remain under `C1_locomotion/S01_walk_normal/assets/`.

## Full 1000 Hz Force-Plate & C3D Scope (Updated 2026-12-20)

All 6 `data_c3d/` files and `observation.ft_left_1000hz` / `ft_right_1000hz` are now decoded at **full native 1000 Hz from `raw/force-raw.bin`** using LRDT's exact baseline offsets, calibration gains, and `-28 mm` moment-origin parallel-axis shift (no `±100 ms` sparse truncation). Only rare raw hardware packet losses are zero-filled in C3D: `RUN-001/003/005`: 0 missing plate-samples; `RUN-002`: 34; `RUN-004`: 2; `RUN-006`: 391 (out of ~12.2M plate-samples per run). Shared/unknown frames still follow LRDT exclusive-plate attribution without synthetic load splitting.

全部 6 份 `data_c3d/` 与主表逐脚 1000 Hz 力现均由 **`raw/force-raw.bin` 按完整原生 1000 Hz 解码**（无 `±100 ms` 稀疏窗口截断）。仅极少量原始硬件丢包在 C3D 中以 0 占位（`RUN-001/003/005`：0；`RUN-002`：34；`RUN-004`：2；`RUN-006`：391）。共享/未知帧仍严格遵循 LRDT 独占板归属，不做人工分摊。

## Quality reports (per action)

Each action package has its own quality report: `C1_locomotion/<group>/QC_REPORT.md` and `C1_locomotion/<group>/meta/qc_report.json`. There is no unified root-level QC report. See those reports for full gate results, marker-despike records and reasons. Current QC (`v21`, 2026-12-23 update): **5 A / 1 B / 0 Reject** (`walk_slow` upgraded from B → A); full-episode S/A train-eligible: **5/6**; mean 5-second clean-window ratio: **96.94%**. The pre-clean `S01_walk_sideways` Reject context is retained in its QC report's cleanup section for audit.

- **10-Gate `SPEC-HMB-DQ-v1.0` & Ground-Aligned SMPL Upgrade (2026-12-23):**
  - Integrated STA marker-distance stability (`G4`) and swing-ankle / 5s-CoM SPARC smoothness (`G10`), and decoupled periodic CoP spatial calibration into lab Phase 2 maintenance reports (10 automated gates total).
  - Applied `step3_fit_smpl.py --ground-align` across all 6 trials using a frozen S01 shoe-sole offset (`27.35 mm`, stored in `smpl_shoe_sole_offset_mm`), bringing mid-stance SMPL sole heights from `26.2–28.8 mm` down to `0.93–1.03 mm` while keeping penetration `P99 = 1.08–2.03 mm` and `MPMPE = 9.04–9.99 mm` (all 6 trials G8/G9 Grade S). Raw 100 Hz `data_raw_50pt` and `data_c3d` remain untouched in shod laboratory coordinates.

## Verification

- `verify_dataset.py` passed for all six groups during rebuild.
- `audit_lrdt_dataset.py`: **all semantic checks pass** for all six groups (contact==in_stance, step flags, missingness masks, unit quats, support CoP naming, no ZMP feature).
- `meta/lrdt_provenance.json` records per-run source/version/recipe/layout/quality SHA-256 and LRDT world-force validation.
- Per-action quality reports: `C1_locomotion/<group>/QC_REPORT.md` and `C1_locomotion/<group>/meta/qc_report.json`.
- Cross-run evidence: `meta/lrdt_provenance.json` and `meta/lrdt_semantic_audit.json`.
- SHA-256 of every packaged file is in `RELEASE_MANIFEST.json` (the manifest itself is excluded from its own list; a sidecar copy is kept next to the zip).

## Upload note

This is the full six-episode release with QC flags, not a pre-filtered only-train-eligible subset. For a strict S/A upload, filter each action's `meta/episodes.parquet` on `l4_train_eligible_full`; that is a publication-policy decision that was not taken automatically.
