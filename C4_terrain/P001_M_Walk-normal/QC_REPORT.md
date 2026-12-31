# Multimodal Data Quality Inspection & Grading Report (`SPEC-HMB-DQ-v1.0`)

> 🌐 **Language / 语言**: **English** | [简体中文 (QC_REPORT-zh.md)](QC_REPORT-zh.md)

- **Dataset Directory**: `BSR-KINEFORCE/C4_terrain/P001_M_Walk-normal`
- **QC Profile**: `lrts_cross40_50pt_v1`
- **Generated At (UTC)**: `2026-12-31T11:39:19.803342+00:00` (elapsed `1.42 s`)
- **Total Scale**: `5` episode(s) / `0.68` min
- **Episode Grade Distribution**: `S=0` · `A=5` · `B=0` · `C=0` · `Reject=0`
- **Full-Episode Train-Eligible (S/A)**: `5/5` | **Mean 5 s Window S/A Ratio**: `64.21%`

## 1. Episode-Level Summary (Worst-Gate Rule)

| Ep | Run | Action | Duration | **Final Grade** | 5s Window S/A | Sync Lag (10 ms step) | Force Noise (med / max) | Dropout % / Core Underdet. | STA (Rigid/Pelvis/Limb mm) | Steady Closure (Root / CoM) | Non-Pivot Slip (m/s) | Shared Plate % | SMPL (mm) | SPARC (Swing / CoM5s) | Downgrade Drivers |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `EXP-008_RUN-001` | `walk_normal` | `7.72s` | **`A`** | `100.0%` | `-10.0ms` | `0.1004/0.1043 N` | `0.3756%` / `0.0s` | `1.075/2.479/3.768` | `5.25%` / `4.405%` | `0.00631` | `0.0%` | `9.467` | `-1.742/-2.89` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.3756%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.075mm, sta_pelvis=2.479mm, sta_limb=3.768mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=4.405% all=4.679% (n=349); root_proxy steady=5.25% all=5.43%; G9 SMPL Conversion Accuracy [A]: mpmpe=9.47mm, flex_diff=3.57mm, betas_frozen=True |
| `1` | `EXP-008_RUN-009` | `walk_normal` | `8.28s` | **`A`** | `60.39%` | `-10.0ms` | `0.0984/0.1053 N` | `0.3768%` / `0.0s` | `1.129/3.602/4.367` | `4.376%` / `4.135%` | `0.00489` | `0.0%` | `10.115` | `-1.693/-1.983` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.3768%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.129mm, sta_pelvis=3.602mm, sta_limb=4.367mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=4.135% all=4.062% (n=393); root_proxy steady=4.38% all=4.49%; G8 Ground Penetration [A]: mean=0.000mm, p99=3.148mm (vs 3D plate surfaces + prep floor); G9 SMPL Conversion Accuracy [A]: mpmpe=10.12mm, flex_diff=3.28mm, betas_frozen=True |
| `2` | `EXP-008_RUN-010` | `walk_normal` | `8.44s` | **`A`** | `100.0%` | `-10.0ms` | `0.1013/0.1048 N` | `0.3673%` / `0.0s` | `1.158/2.996/4.511` | `4.856%` / `3.913%` | `0.0066` | `0.0%` | `9.992` | `-1.707/-2.592` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.3673%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.158mm, sta_pelvis=2.996mm, sta_limb=4.511mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.913% all=4.164% (n=416); root_proxy steady=4.86% all=4.53%; G8 Ground Penetration [A]: mean=0.000mm, p99=3.274mm (vs 3D plate surfaces + prep floor); G9 SMPL Conversion Accuracy [A]: mpmpe=9.99mm, flex_diff=3.33mm, betas_frozen=True |
| `3` | `EXP-008_RUN-011` | `walk_normal` | `8.24s` | **`A`** | `60.68%` | `-10.0ms` | `0.0975/0.1045 N` | `0.4417%` / `0.0s` | `1.145/2.779/4.703` | `4.26%` / `3.255%` | `0.00464` | `0.0%` | `10.163` | `-1.72/-2.027` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.4417%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.145mm, sta_pelvis=2.779mm, sta_limb=4.703mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.255% all=4.072% (n=394); root_proxy steady=4.26% all=4.61%; G9 SMPL Conversion Accuracy [A]: mpmpe=10.16mm, flex_diff=3.17mm, betas_frozen=True |
| `4` | `EXP-008_RUN-012` | `walk_normal` | `8.26s` | **`A`** | `0.0%` | `-10.0ms` | `0.0997/0.1055 N` | `0.7554%` / `0.0s` | `0.982/2.741/4.513` | `4.803%` / `4.529%` | `0.00598` | `0.0%` | `10.116` | `-1.716/-2.265` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.7554%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=0.982mm, sta_pelvis=2.741mm, sta_limb=4.513mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=4.529% all=4.369% (n=403); root_proxy steady=4.80% all=4.70%; G8 Ground Penetration [A]: mean=0.000mm, p99=3.004mm (vs 3D plate surfaces + prep floor); G9 SMPL Conversion Accuracy [A]: mpmpe=10.12mm, flex_diff=2.86mm, betas_frozen=True |

## 2. 10-Gate Grade Matrix

| Run | Action | G1 Redlines | G2 Sync | G3 Force | G4 Optical | G5 Quat | G6 Closure | G7 Slip | G8 Penetr. | G9 SMPL | G10 Limits/SPARC | **Final** |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `EXP-008_RUN-001` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-008_RUN-009` | `walk_normal` | S | A | S | A | S | A | S | A | A | S | **`A`** |
| `EXP-008_RUN-010` | `walk_normal` | S | A | S | A | S | A | S | A | A | S | **`A`** |
| `EXP-008_RUN-011` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-008_RUN-012` | `walk_normal` | S | A | S | A | S | A | S | A | A | S | **`A`** |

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
| `EXP-008_RUN-001` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-001` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-001` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-001` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3756%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.075mm, sta_pelvis=2.479mm, sta_limb=3.768mm |
| `EXP-008_RUN-001` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-001` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.405% all=4.679% (n=349); root_proxy steady=5.25% all=5.43% |
| `EXP-008_RUN-001` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00631m/s |
| `EXP-008_RUN-001` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=2.828mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-001` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=9.47mm, flex_diff=3.57mm, betas_frozen=True |
| `EXP-008_RUN-001` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.742 (n=4), sparc_com_5s=-2.89 |
| `EXP-008_RUN-009` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-009` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-009` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-009` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3768%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.129mm, sta_pelvis=3.602mm, sta_limb=4.367mm |
| `EXP-008_RUN-009` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-009` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.135% all=4.062% (n=393); root_proxy steady=4.38% all=4.49% |
| `EXP-008_RUN-009` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00489m/s |
| `EXP-008_RUN-009` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`A`** | mean=0.000mm, p99=3.148mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-009` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.12mm, flex_diff=3.28mm, betas_frozen=True |
| `EXP-008_RUN-009` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.693 (n=4), sparc_com_5s=-1.983 |
| `EXP-008_RUN-010` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-010` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-010` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-010` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3673%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.158mm, sta_pelvis=2.996mm, sta_limb=4.511mm |
| `EXP-008_RUN-010` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-010` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.913% all=4.164% (n=416); root_proxy steady=4.86% all=4.53% |
| `EXP-008_RUN-010` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00660m/s |
| `EXP-008_RUN-010` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`A`** | mean=0.000mm, p99=3.274mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-010` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=9.99mm, flex_diff=3.33mm, betas_frozen=True |
| `EXP-008_RUN-010` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.707 (n=4), sparc_com_5s=-2.592 |
| `EXP-008_RUN-011` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-011` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-011` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-011` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.4417%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.145mm, sta_pelvis=2.779mm, sta_limb=4.703mm |
| `EXP-008_RUN-011` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-011` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.255% all=4.072% (n=394); root_proxy steady=4.26% all=4.61% |
| `EXP-008_RUN-011` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00464m/s |
| `EXP-008_RUN-011` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=2.959mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-011` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.16mm, flex_diff=3.17mm, betas_frozen=True |
| `EXP-008_RUN-011` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.72 (n=4), sparc_com_5s=-2.027 |
| `EXP-008_RUN-012` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-012` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-012` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-012` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.7554%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=0.982mm, sta_pelvis=2.741mm, sta_limb=4.513mm |
| `EXP-008_RUN-012` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=1.19e-07, flips=0 |
| `EXP-008_RUN-012` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.529% all=4.369% (n=403); root_proxy steady=4.80% all=4.70% |
| `EXP-008_RUN-012` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00598m/s |
| `EXP-008_RUN-012` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`A`** | mean=0.000mm, p99=3.004mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-012` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.12mm, flex_diff=2.86mm, betas_frozen=True |
| `EXP-008_RUN-012` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.716 (n=4), sparc_com_5s=-2.265 |

## 5. Marker Despike / Label-Swap Cleanup Record (`marker-despike-v1`)

- **Pipeline Order**: Executed after LRDT coordinate alignment and before writing Parquet/SMPL/C3D outputs; QC evaluates Gate 4 on the cleaned marker stream.
- **Detection Rule**: Per-marker frame-to-frame speed threshold = `max(3.0 m/s, 2.0 × per-marker p99.5 consecutive valid speed)`. Simultaneous reciprocal jumps of two markers crossing within `≤ 0.02 m` are classified as a label swap.
- **Repair Rule**: Label-swap intervals swap the observed positions and `markers_valid` flags between the two markers (no estimation or interpolation). Unpaired single-frame or short ghost spikes are masked (`markers_valid=false`, sentinel value, no interpolation).
- **Group Result**: Detected **0** event(s); rejected **0** ghost marker sample(s) and restored **0** label-swap marker sample(s); post-clean threshold events = **0**, verified = `True`.
- **Validity Count**: Pre-clean valid samples `40988` → post-clean `40988`; post-clean QC Gate 4 raw spike count = `0`.
- **Traceability**: Authoritative LRDT `processed/` files and original aligned `mocap_100hz.npz` remain unmodified; cleaned markers are cached in `mocap_100hz_clean.npz` with full per-sample records in `meta/marker_despike.json`.
