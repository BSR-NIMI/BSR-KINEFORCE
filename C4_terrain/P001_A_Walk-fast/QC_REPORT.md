# Multimodal Data Quality Inspection & Grading Report (`SPEC-HMB-DQ-v1.0`)

> 🌐 **Language / 语言**: **English** | [简体中文 (QC_REPORT-zh.md)](QC_REPORT-zh.md)

- **Dataset Directory**: `BSR-KINEFORCE/C4_terrain/P001_A_Walk-fast`
- **QC Profile**: `lrts_cross40_50pt_v1`
- **Generated At (UTC)**: `2026-12-31T11:35:05.095246+00:00` (elapsed `1.06 s`)
- **Total Scale**: `5` episode(s) / `0.16` min
- **Episode Grade Distribution**: `S=0` · `A=0` · `B=5` · `C=0` · `Reject=0`
- **Full-Episode Train-Eligible (S/A)**: `0/5` | **Mean 5 s Window S/A Ratio**: `0.0%`

## 1. Episode-Level Summary (Worst-Gate Rule)

| Ep | Run | Action | Duration | **Final Grade** | 5s Window S/A | Sync Lag (10 ms step) | Force Noise (med / max) | Dropout % / Core Underdet. | STA (Rigid/Pelvis/Limb mm) | Steady Closure (Root / CoM) | Non-Pivot Slip (m/s) | Shared Plate % | SMPL (mm) | SPARC (Swing / CoM5s) | Downgrade Drivers |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `EXP-016_RUN-001` | `walk_fast` | `2.2s` | **`B`** | `0.0%` | `-10.0ms` | `0.0977/0.1078 N` | `1.2182%` / `0.0s` | `2.591/4.816/5.166` | `4.393%` / `3.976%` | `0.02481` | `0.0%` | `13.882` | `-1.729/-2.343` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.2182%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=2.591mm, sta_pelvis=4.816mm, sta_limb=5.166mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.976% all=4.883% (n=177); root_proxy steady=4.39% all=7.04%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.02481m/s; G9 SMPL Conversion Accuracy [B]: mpmpe=13.88mm, flex_diff=1.26mm, betas_frozen=True |
| `1` | `EXP-016_RUN-003` | `walk_fast` | `1.76s` | **`B`** | `0.0%` | `-10.0ms` | `0.0984/0.11 N` | `1.7841%` / `0.0s` | `3.758/5.547/5.836` | `2.737%` / `7.457%` | `0.02516` | `0.0%` | `13.997` | `-1.724/-2.536` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.7841%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=3.758mm, sta_pelvis=5.547mm, sta_limb=5.836mm; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=7.457% all=6.342% (n=119); root_proxy steady=2.74% all=7.89%; G7 Non-Pivot Foot Slip [B]: mean_slip=0.02516m/s; G9 SMPL Conversion Accuracy [B]: mpmpe=14.00mm, flex_diff=0.83mm, betas_frozen=True |
| `2` | `EXP-016_RUN-004` | `walk_fast` | `1.9s` | **`B`** | `0.0%` | `-10.0ms` | `0.0979/0.1081 N` | `1.0105%` / `0.0s` | `1.95/5.344/6.985` | `3.821%` / `4.64%` | `0.01827` | `0.0%` | `14.025` | `-1.733/-2.488` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.0105%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.95mm, sta_pelvis=5.344mm, sta_limb=6.985mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=4.64% all=4.92% (n=140); root_proxy steady=3.82% all=6.43%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.01827m/s; G9 SMPL Conversion Accuracy [B]: mpmpe=14.03mm, flex_diff=1.18mm, betas_frozen=True |
| `3` | `EXP-016_RUN-005` | `walk_fast` | `1.9s` | **`B`** | `0.0%` | `-10.0ms` | `0.1004/0.1057 N` | `1.4632%` / `0.0s` | `2.046/5.954/5.598` | `2.322%` / `4.228%` | `0.01821` | `0.0%` | `13.699` | `-1.728/-2.398` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.4632%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=2.046mm, sta_pelvis=5.954mm, sta_limb=5.598mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=4.228% all=5.489% (n=135); root_proxy steady=2.32% all=6.92%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.01821m/s; G9 SMPL Conversion Accuracy [B]: mpmpe=13.70mm, flex_diff=1.41mm, betas_frozen=True |
| `4` | `EXP-016_RUN-006` | `walk_fast` | `1.98s` | **`B`** | `0.0%` | `-10.0ms` | `0.0982/0.107 N` | `1.0202%` / `0.0s` | `2.155/5.533/5.916` | `3.491%` / `5.796%` | `0.02926` | `0.0%` | `14.221` | `-1.718/-2.408` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.0202%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=2.155mm, sta_pelvis=5.533mm, sta_limb=5.916mm; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=5.796% all=5.128% (n=143); root_proxy steady=3.49% all=6.02%; G7 Non-Pivot Foot Slip [B]: mean_slip=0.02926m/s; G9 SMPL Conversion Accuracy [B]: mpmpe=14.22mm, flex_diff=1.21mm, betas_frozen=True |

## 2. 10-Gate Grade Matrix

| Run | Action | G1 Redlines | G2 Sync | G3 Force | G4 Optical | G5 Quat | G6 Closure | G7 Slip | G8 Penetr. | G9 SMPL | G10 Limits/SPARC | **Final** |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `EXP-016_RUN-001` | `walk_fast` | S | A | S | B | S | A | A | S | B | S | **`B`** |
| `EXP-016_RUN-003` | `walk_fast` | S | A | S | B | S | B | B | S | B | S | **`B`** |
| `EXP-016_RUN-004` | `walk_fast` | S | A | S | B | S | A | A | S | B | S | **`B`** |
| `EXP-016_RUN-005` | `walk_fast` | S | A | S | B | S | A | A | S | B | S | **`B`** |
| `EXP-016_RUN-006` | `walk_fast` | S | A | S | B | S | B | B | S | B | S | **`B`** |

## 3. Grading Matrix & Thresholds

Each episode receives the **worst grade** among all executed gates (wooden-bucket rule: `S > A > B > C > Reject`). Gates marked `N/A` (optional modality not published or metric not independently measured) are excluded from downgrade. Full-episode default train-eligible grades are **`S`** and **`A`**.

- **Grade definitions**: `S` = reference/benchmark quality · `A` = default train-eligible · `B` = usable with slice filtering or caveats · `C` = heavily degraded (manual review required) · `Reject` = fails redline or severe threshold · `N/A` = not executed / excluded from downgrade.

| Gate | Category | Metric / Rule | **S** | **A** | **B** | **C** | **Reject** |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: |
| `G1` | Engineering Redlines | Non-finite values, schema mismatch, SMPL ts diff ≥ `1e-5 s`, bundled `.pkl`, missing required modality (`c3d`: required, `smpl`: required, `video`: required), C3D/video check, subtask gap/overlap | Pass | — | — | — | Any failure |
| `G2` | Hardware Sync | Strict 10:1 rate ratio + `abs(sync_lag_ms)` (10 ms integer-frame cross-corr step) | `≤ 5 ms` | `≤ 10 ms` | `≤ 20 ms` | `≤ 30 ms` | `> 30 ms` or ratio fail |
| `G3` | Force Plate Health | Baseline quiet-band noise median (non-finite / dead ch / sat > `15000 N` → Reject) | `≤ 0.5 N` | `≤ 1 N` | `≤ 1.5 N` | `> 1.5 N` | Sat `>15000 N`, dead ch, NaN |
| `G3` | Force Plate Health | Baseline quiet-band noise max | `≤ 1.5 N` | `≤ 3.5 N` | `≤ 5 N` | `> 5 N` | — (parquet-only capped at `A`) |
| `G3` | Force Plate Health | Residual drift max (`N/A` if not independently measured) | `≤ 1 N` | `≤ 2.5 N` | `≤ 5 N` | `> 5 N` | — |
| `G4` | Optical Visibility | Overall marker dropout ratio (`markers_valid=false`) | `≤ 0.2 %` | `≤ 1 %` | `≤ 3 %` | `> 3 %` | — |
| `G4` | Rigid-Body 6-DOF Obs. | Core segment under-determined duration (Pelvis/Thorax/Feet `<3` pts; Thigh/Shank `<2` pts) | `≤ 0.05 s` | `≤ 0.1 s` | `≤ 0.2 s` | `≤ 0.5 s` | `> 0.5 s` |
| `G4` | Rigid-Body 6-DOF Obs. | Auxiliary segment under-determined duration (Head/Arms `<3` pts) | `≤ 0.1 s` | `≤ 0.3 s` | `≤ 0.8 s` | `> 0.8 s` | — |
| `G4` | Optical Visibility | Raw marker spikes (`>10 m/s` walk / `>20 m/s` agile) | `0` | — | — | — | `> 0` |
| `G4` | Optical STA (Leardini 2005) | Hard rigid-body max pair SD (Head / Wrist / Forefoot, unsmoothed) | `≤ 1.5 mm` | `≤ 2.5 mm` | `≤ 4 mm` | `≤ 8 mm` | `> 8 mm` |
| `G4` | Optical STA (Leardini 2005) | Pelvis cluster median pair SD (`Waist` 5-pt) | `≤ 3.5 mm` | `≤ 5 mm` | `≤ 8 mm` | `≤ 15 mm` | `> 15 mm` |
| `G4` | Optical STA (Leardini 2005) | Limb soft-tissue max pair SD (Thigh / Shank) | `≤ 8 mm` | `≤ 12 mm` | `≤ 18 mm` | `≤ 30 mm` | `> 30 mm` |
| `G5` | Quaternion Norm | Max `abs(norm(q) - 1)` (plus sign-flip check) | `≤ 1e-5` | `≤ 1e-4` | `≤ 0.001` | `> 0.001` | Any sign flip |
| `G6` | Dynamics Closure | Whole-body CoM steady vertical closure (`Fz>350 N`, `abs(az)<0.5 m/s²`; root-pelvis fallback) | `≤ 3 %` | `≤ 5 %` | `≤ 10 %` | `≤ 15 %` | `> 15%` or `r_z<0` |
| `G6` | Dynamics Closure | Whole-body CoM all-stance closure (`Fz>350 N`, `abs(az)<15 m/s²`; root-pelvis fallback) | `≤ 5 %` | `≤ 8 %` | `≤ 15 %` | `≤ 20 %` | `> 20%` or `r_z<0` |
| `G6` | Dynamics Closure | Vertical correlation `r_z` (applied only when `std(az) > 0.6 m/s²`) | `≥ 0.92` | `≥ 0.9` | `≥ 0.8` | `< 0.8` | `r_z < 0` |
| `G7` | Non-Pivot Foot Slip | Mean patch speed (`z ≤ z_min+2.5 cm`, mid-stance, `abs(wz)≤0.6 rad/s`) | `≤ 0.015 m/s` | `≤ 0.025 m/s` | `≤ 0.05 m/s` | `≤ 0.08 m/s` | `> 0.08 m/s` |
| `G8` | Ground Penetration | Mean foot penetration below `z = 0` | `≤ 0.5 mm` | `≤ 1 mm` | `≤ 2.5 mm` | `> 2.5 mm` | — |
| `G8` | Ground Penetration | P99 penetration (`max(raw markers, SMPL)`) | `≤ 3 mm` | `≤ 5 mm` | `≤ 10 mm` | `≤ 20 mm` | `> 20 mm` |
| `G9` | SMPL Accuracy | Marker MPMPE (frozen `betas` required; SMPL required) | `≤ 10 mm` | `≤ 12 mm` | `≤ 18 mm` | `≤ 25 mm` | `> 25 mm`, unfrozen `betas`, or missing req. |
| `G9` | SMPL Accuracy | Flexed vs. straight knee marker error delta | `≤ 3 mm` | `≤ 4 mm` | `≤ 6 mm` | `> 6 mm` | — |
| `G9` | SMPL Accuracy | Model height error vs. subject height | `≤ 10 mm` | `≤ 15 mm` | `≤ 25 mm` | `> 25 mm` | — |
| `G10` | Joint Limits & SPARC | Knee flexion outside `[-10°, 160°]` (`SMPL joints_22`) | `≤ 0.1 %` | `≤ 0.5 %` | `≤ 2 %` | `> 2 %` | Missing req. SMPL |
| `G10` | Joint Limits & SPARC | Single-swing ankle SPARC median (Balasubramanian 2015, `20 Hz` cutoff) | `≥ -2.2` | `≥ -2.6` | `≥ -3.2` | `< -3.2` | — |

- **Notes**:
  - Grading for `G6` uses whole-body `lrdt.com_pos` (`com.parquet.field_m`) when available (falling back to root-pelvis proxy when absent); both values are reported side-by-side in Section 1 for reference.
  - `G2` lag is quantized to the 100 Hz integer-frame cross-correlation step (`10.0 ms`); zero-lag `0.0 ms` is consistent with `±5 ms` hardware alignment at this resolution.
  - `shared_plate_ratio_pct` and `friction_util_p99` (`lrdt.rcof`) are reported as **informational metrics only** and do **not** trigger grade downgrades.
  - **5 s sliding-window S/A ratio** evaluates non-overlapping 5 s slices (tail slices `< 1 s` skipped) on slice-level optical dropout/gaps, non-pivot slip, dynamics closure, and ground penetration (plus G1 redline check).

## 4. Per-Gate Measured Details

| Run | Gate | Scope | Executed | Result | Detail / Reason |
| :-: | :--- | :--- | :-: | :-: | :--- |
| `EXP-016_RUN-001` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-016_RUN-001` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-016_RUN-001` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-016_RUN-001` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.2182%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=2.591mm, sta_pelvis=4.816mm, sta_limb=5.166mm |
| `EXP-016_RUN-001` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-016_RUN-001` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.976% all=4.883% (n=177); root_proxy steady=4.39% all=7.04% |
| `EXP-016_RUN-001` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.02481m/s |
| `EXP-016_RUN-001` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=2.381mm (vs 3D plate surfaces + prep floor) |
| `EXP-016_RUN-001` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`B`** | mpmpe=13.88mm, flex_diff=1.26mm, betas_frozen=True |
| `EXP-016_RUN-001` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.729 (n=4), sparc_com_5s=-2.343 |
| `EXP-016_RUN-003` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-016_RUN-003` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-016_RUN-003` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-016_RUN-003` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.7841%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=3.758mm, sta_pelvis=5.547mm, sta_limb=5.836mm |
| `EXP-016_RUN-003` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-016_RUN-003` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=7.457% all=6.342% (n=119); root_proxy steady=2.74% all=7.89% |
| `EXP-016_RUN-003` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`B`** | mean_slip=0.02516m/s |
| `EXP-016_RUN-003` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=2.098mm (vs 3D plate surfaces + prep floor) |
| `EXP-016_RUN-003` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`B`** | mpmpe=14.00mm, flex_diff=0.83mm, betas_frozen=True |
| `EXP-016_RUN-003` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.724 (n=3), sparc_com_5s=-2.536 |
| `EXP-016_RUN-004` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-016_RUN-004` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-016_RUN-004` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-016_RUN-004` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.0105%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.95mm, sta_pelvis=5.344mm, sta_limb=6.985mm |
| `EXP-016_RUN-004` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-016_RUN-004` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.64% all=4.92% (n=140); root_proxy steady=3.82% all=6.43% |
| `EXP-016_RUN-004` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.01827m/s |
| `EXP-016_RUN-004` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=1.597mm (vs 3D plate surfaces + prep floor) |
| `EXP-016_RUN-004` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`B`** | mpmpe=14.03mm, flex_diff=1.18mm, betas_frozen=True |
| `EXP-016_RUN-004` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.733 (n=3), sparc_com_5s=-2.488 |
| `EXP-016_RUN-005` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-016_RUN-005` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-016_RUN-005` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-016_RUN-005` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.4632%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=2.046mm, sta_pelvis=5.954mm, sta_limb=5.598mm |
| `EXP-016_RUN-005` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-016_RUN-005` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.228% all=5.489% (n=135); root_proxy steady=2.32% all=6.92% |
| `EXP-016_RUN-005` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.01821m/s |
| `EXP-016_RUN-005` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=1.866mm (vs 3D plate surfaces + prep floor) |
| `EXP-016_RUN-005` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`B`** | mpmpe=13.70mm, flex_diff=1.41mm, betas_frozen=True |
| `EXP-016_RUN-005` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.728 (n=3), sparc_com_5s=-2.398 |
| `EXP-016_RUN-006` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-016_RUN-006` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-016_RUN-006` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-016_RUN-006` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.0202%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=2.155mm, sta_pelvis=5.533mm, sta_limb=5.916mm |
| `EXP-016_RUN-006` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-016_RUN-006` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=5.796% all=5.128% (n=143); root_proxy steady=3.49% all=6.02% |
| `EXP-016_RUN-006` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`B`** | mean_slip=0.02926m/s |
| `EXP-016_RUN-006` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=2.121mm (vs 3D plate surfaces + prep floor) |
| `EXP-016_RUN-006` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`B`** | mpmpe=14.22mm, flex_diff=1.21mm, betas_frozen=True |
| `EXP-016_RUN-006` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.718 (n=3), sparc_com_5s=-2.408 |

## 5. Marker Despike / Label-Swap Cleanup Record (`marker-despike-v1`)

- **Pipeline Order**: Executed after LRDT coordinate alignment and before writing Parquet/SMPL/C3D outputs; QC evaluates Gate 4 on the cleaned marker stream.
- **Detection Rule**: Per-marker frame-to-frame speed threshold = `max(3.0 m/s, 2.0 × per-marker p99.5 consecutive valid speed)`. Simultaneous reciprocal jumps of two markers crossing within `≤ 0.02 m` are classified as a label swap.
- **Repair Rule**: Label-swap intervals swap the observed positions and `markers_valid` flags between the two markers (no estimation or interpolation). Unpaired single-frame or short ghost spikes are masked (`markers_valid=false`, sentinel value, no interpolation).
- **Group Result**: Detected **0** event(s); rejected **0** ghost marker sample(s) and restored **0** label-swap marker sample(s); post-clean threshold events = **0**, verified = `True`.
- **Validity Count**: Pre-clean valid samples `9799` → post-clean `9799`; post-clean QC Gate 4 raw spike count = `0`.
- **Traceability**: Authoritative LRDT `processed/` files and original aligned `mocap_100hz.npz` remain unmodified; cleaned markers are cached in `mocap_100hz_clean.npz` with full per-sample records in `meta/marker_despike.json`.
