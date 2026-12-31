# Multimodal Data Quality Inspection & Grading Report (`SPEC-HMB-DQ-v1.0`)

> 🌐 **Language / 语言**: **English** | [简体中文 (QC_REPORT-zh.md)](QC_REPORT-zh.md)

- **Dataset Directory**: `BSR-KINEFORCE/C1_locomotion/P001_F_Walk-fast`
- **QC Profile**: `lrts_cross40_50pt_v1`
- **Generated At (UTC)**: `2026-12-31T10:36:16.138962+00:00` (elapsed `11.74 s`)
- **Total Scale**: `5` episode(s) / `5.54` min
- **Episode Grade Distribution**: `S=1` · `A=2` · `B=2` · `C=0` · `Reject=0`
- **Full-Episode Train-Eligible (S/A)**: `3/5` | **Mean 5 s Window S/A Ratio**: `54.22%`

## 1. Episode-Level Summary (Worst-Gate Rule)

| Ep | Run | Action | Duration | **Final Grade** | 5s Window S/A | Sync Lag (10 ms step) | Force Noise (med / max) | Dropout % / Core Underdet. | STA (Rigid/Pelvis/Limb mm) | Steady Closure (Root / CoM) | Non-Pivot Slip (m/s) | Shared Plate % | SMPL (mm) | SPARC (Swing / CoM5s) | Downgrade Drivers |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `RUN-003` | `walk_fast` | `309.1s` | **`S`** | `98.38%` | `0.0ms` | `0.0988/0.1204 N` | `0.0071%` / `0.0s` | `1.325/3.45/6.056` | `2.585%` / `2.023%` | `0.00718` | `0.165%` | `9.97` | `-1.709/-2.372` | All executed gates S |
| `1` | `EXP-019_RUN-001` | `walk_fast` | `5.76s` | **`A`** | `86.81%` | `-10.0ms` | `0.0995/0.1253 N` | `0.1632%` / `0.0s` | `1.418/2.978/4.116` | `4.892%` / `4.153%` | `0.01567` | `0.0%` | `9.179` | `-1.729/-1.613` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=4.153% all=4.827% (n=161); root_proxy steady=4.89% all=7.51%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.01567m/s |
| `2` | `EXP-019_RUN-003` | `walk_fast` | `5.78s` | **`B`** | `0.0%` | `-10.0ms` | `0.0991/0.1597 N` | `0.1869%` / `0.0s` | `1.467/3.627/4.765` | `3.822%` / `5.044%` | `0.01656` | `0.0%` | `9.152` | `-1.734/-1.841` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.1869%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.467mm, sta_pelvis=3.627mm, sta_limb=4.765mm; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=5.044% all=5.226% (n=162); root_proxy steady=3.82% all=7.57%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.01656m/s |
| `3` | `EXP-019_RUN-004` | `walk_fast` | `5.84s` | **`B`** | `0.0%` | `-10.0ms` | `0.1011/0.1463 N` | `0.1815%` / `0.0s` | `1.399/3.191/4.033` | `5.962%` / `5.285%` | `0.01338` | `0.0%` | `8.985` | `-1.725/-1.889` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=5.285% all=4.77% (n=167); root_proxy steady=5.96% all=6.80% |
| `4` | `EXP-019_RUN-005` | `walk_fast` | `5.82s` | **`A`** | `85.91%` | `-10.0ms` | `0.0987/0.1671 N` | `0.1753%` / `0.0s` | `1.447/3.453/3.842` | `5.209%` / `3.974%` | `0.01609` | `0.0%` | `9.101` | `-1.723/-1.87` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.974% all=5.108% (n=166); root_proxy steady=5.21% all=7.49%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.01609m/s |

## 2. 10-Gate Grade Matrix

| Run | Action | G1 Redlines | G2 Sync | G3 Force | G4 Optical | G5 Quat | G6 Closure | G7 Slip | G8 Penetr. | G9 SMPL | G10 Limits/SPARC | **Final** |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `RUN-003` | `walk_fast` | S | S | S | S | S | S | S | S | S | S | **`S`** |
| `EXP-019_RUN-001` | `walk_fast` | S | A | S | S | S | A | A | S | S | S | **`A`** |
| `EXP-019_RUN-003` | `walk_fast` | S | A | S | A | S | B | A | S | S | S | **`B`** |
| `EXP-019_RUN-004` | `walk_fast` | S | A | S | S | S | B | S | S | S | S | **`B`** |
| `EXP-019_RUN-005` | `walk_fast` | S | A | S | S | S | A | A | S | S | S | **`A`** |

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
| `RUN-003` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `RUN-003` | G2 Hardware Sync | `episode` | `True` | **`S`** | lag=0.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `RUN-003` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `RUN-003` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`S`** | drop=0.0071%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.325mm, sta_pelvis=3.45mm, sta_limb=6.056mm |
| `RUN-003` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=1.19e-07, flips=0 |
| `RUN-003` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`S`** | com_field_m [primary] steady=2.023% all=2.598% (n=30510); root_proxy steady=2.58% all=3.48% |
| `RUN-003` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00718m/s |
| `RUN-003` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=2.013mm |
| `RUN-003` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=9.97mm, flex_diff=1.31mm, betas_frozen=True |
| `RUN-003` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.709 (n=502), sparc_com_5s=-2.372 |
| `EXP-019_RUN-001` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-019_RUN-001` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-019_RUN-001` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-019_RUN-001` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`S`** | drop=0.1632%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.418mm, sta_pelvis=2.978mm, sta_limb=4.116mm |
| `EXP-019_RUN-001` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-019_RUN-001` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.153% all=4.827% (n=161); root_proxy steady=4.89% all=7.51% |
| `EXP-019_RUN-001` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.01567m/s |
| `EXP-019_RUN-001` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.691mm |
| `EXP-019_RUN-001` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=9.18mm, flex_diff=1.81mm, betas_frozen=True |
| `EXP-019_RUN-001` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.729 (n=1), sparc_com_5s=-1.613 |
| `EXP-019_RUN-003` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-019_RUN-003` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-019_RUN-003` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-019_RUN-003` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.1869%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.467mm, sta_pelvis=3.627mm, sta_limb=4.765mm |
| `EXP-019_RUN-003` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-019_RUN-003` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=5.044% all=5.226% (n=162); root_proxy steady=3.82% all=7.57% |
| `EXP-019_RUN-003` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.01656m/s |
| `EXP-019_RUN-003` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.852mm |
| `EXP-019_RUN-003` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=9.15mm, flex_diff=1.86mm, betas_frozen=True |
| `EXP-019_RUN-003` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.734 (n=1), sparc_com_5s=-1.841 |
| `EXP-019_RUN-004` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-019_RUN-004` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-019_RUN-004` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-019_RUN-004` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`S`** | drop=0.1815%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.399mm, sta_pelvis=3.191mm, sta_limb=4.033mm |
| `EXP-019_RUN-004` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-019_RUN-004` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=5.285% all=4.77% (n=167); root_proxy steady=5.96% all=6.80% |
| `EXP-019_RUN-004` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.01338m/s |
| `EXP-019_RUN-004` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.631mm |
| `EXP-019_RUN-004` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=8.98mm, flex_diff=2.24mm, betas_frozen=True |
| `EXP-019_RUN-004` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.725 (n=1), sparc_com_5s=-1.889 |
| `EXP-019_RUN-005` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-019_RUN-005` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-019_RUN-005` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-019_RUN-005` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`S`** | drop=0.1753%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.447mm, sta_pelvis=3.453mm, sta_limb=3.842mm |
| `EXP-019_RUN-005` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-019_RUN-005` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.974% all=5.108% (n=166); root_proxy steady=5.21% all=7.49% |
| `EXP-019_RUN-005` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.01609m/s |
| `EXP-019_RUN-005` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.747mm |
| `EXP-019_RUN-005` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=9.10mm, flex_diff=2.24mm, betas_frozen=True |
| `EXP-019_RUN-005` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.723 (n=1), sparc_com_5s=-1.87 |

## 5. Marker Despike / Label-Swap Cleanup Record (`marker-despike-v1`)

- **Pipeline Order**: Executed after LRDT coordinate alignment and before writing Parquet/SMPL/C3D outputs; QC evaluates Gate 4 on the cleaned marker stream.
- **Detection Rule**: Per-marker frame-to-frame speed threshold = `max(3.0 m/s, 2.0 × per-marker p99.5 consecutive valid speed)`. Simultaneous reciprocal jumps of two markers crossing within `≤ 0.02 m` are classified as a label swap.
- **Repair Rule**: Label-swap intervals swap the observed positions and `markers_valid` flags between the two markers (no estimation or interpolation). Unpaired single-frame or short ghost spikes are masked (`markers_valid=false`, sentinel value, no interpolation).
- **Group Result**: Detected **0** event(s); rejected **0** ghost marker sample(s) and restored **0** label-swap marker sample(s); post-clean threshold events = **0**, verified = `True`.
- **Validity Count**: Pre-clean valid samples `1545391` → post-clean `1545391`; post-clean QC Gate 4 raw spike count = `0`.
- **Traceability**: Authoritative LRDT `processed/` files and original aligned `mocap_100hz.npz` remain unmodified; cleaned markers are cached in `mocap_100hz_clean.npz` with full per-sample records in `meta/marker_despike.json`.
