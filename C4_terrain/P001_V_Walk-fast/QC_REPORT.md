# Multimodal Data Quality Inspection & Grading Report (`SPEC-HMB-DQ-v1.0`)

> 🌐 **Language / 语言**: **English** | [简体中文 (QC_REPORT-zh.md)](QC_REPORT-zh.md)

- **Dataset Directory**: `BSR-KINEFORCE/C4_terrain/P001_V_Walk-fast`
- **QC Profile**: `lrts_cross40_50pt_v1`
- **Generated At (UTC)**: `2026-12-31T10:38:17.366069+00:00` (elapsed `1.02 s`)
- **Total Scale**: `4` episode(s) / `0.41` min
- **Episode Grade Distribution**: `S=0` · `A=0` · `B=4` · `C=0` · `Reject=0`
- **Full-Episode Train-Eligible (S/A)**: `0/4` | **Mean 5 s Window S/A Ratio**: `13.52%`

## 1. Episode-Level Summary (Worst-Gate Rule)

| Ep | Run | Action | Duration | **Final Grade** | 5s Window S/A | Sync Lag (10 ms step) | Force Noise (med / max) | Dropout % / Core Underdet. | STA (Rigid/Pelvis/Limb mm) | Steady Closure (Root / CoM) | Non-Pivot Slip (m/s) | Shared Plate % | SMPL (mm) | SPARC (Swing / CoM5s) | Downgrade Drivers |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `EXP-013_RUN-002` | `walk_fast` | `6.14s` | **`B`** | `18.57%` | `-10.0ms` | `0.0969/0.1048 N` | `1.3127%` / `0.0s` | `3.549/3.044/5.164` | `6.165%` / `7.78%` | `0.02221` | `0.0%` | `10.905` | `-1.808/-1.628` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.3127%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=3.549mm, sta_pelvis=3.044mm, sta_limb=5.164mm; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=7.78% all=6.264% (n=193); root_proxy steady=6.17% all=8.63%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.02221m/s; G9 SMPL Conversion Accuracy [A]: mpmpe=10.90mm, flex_diff=1.87mm, betas_frozen=True |
| `1` | `EXP-013_RUN-005` | `walk_fast` | `6.08s` | **`B`** | `0.0%` | `-10.0ms` | `0.0977/0.1048 N` | `0.977%` / `0.15s` | `1.753/3.497/5.275` | `6.785%` / `6.132%` | `0.022` | `0.0%` | `11.774` | `-1.79/-1.704` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=0.9770%, rigid_obs=97.53%, rigid_core_underdet=0.15s (shank_r), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.753mm, sta_pelvis=3.497mm, sta_limb=5.275mm; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=6.132% all=5.72% (n=187); root_proxy steady=6.78% all=8.61%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.02200m/s; G9 SMPL Conversion Accuracy [A]: mpmpe=11.77mm, flex_diff=1.75mm, betas_frozen=True |
| `2` | `EXP-013_RUN-006` | `walk_fast` | `6.1s` | **`B`** | `18.03%` | `-10.0ms` | `0.0991/0.1035 N` | `1.3377%` / `0.06s` | `1.602/3.302/5.0` | `7.811%` / `7.089%` | `0.02099` | `0.0%` | `11.786` | `-1.883/-1.639` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.3377%, rigid_obs=99.02%, rigid_core_underdet=0.06s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.602mm, sta_pelvis=3.302mm, sta_limb=5.0mm; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=7.089% all=6.346% (n=177); root_proxy steady=7.81% all=8.75%; G7 Non-Pivot Foot Slip [A]: mean_slip=0.02099m/s; G9 SMPL Conversion Accuracy [A]: mpmpe=11.79mm, flex_diff=1.94mm, betas_frozen=True |
| `3` | `EXP-013_RUN-007` | `walk_fast` | `6.06s` | **`B`** | `17.49%` | `-10.0ms` | `0.099/0.1102 N` | `0.5908%` / `0.0s` | `1.331/2.959/4.886` | `6.998%` / `6.485%` | `0.02609` | `0.0%` | `11.749` | `-1.924/-1.619` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.5908%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.331mm, sta_pelvis=2.959mm, sta_limb=4.886mm; G6 Vertical Dynamics Closure [B]: com_field_m [primary] steady=6.485% all=6.399% (n=168); root_proxy steady=7.00% all=9.41%; G7 Non-Pivot Foot Slip [B]: mean_slip=0.02609m/s; G9 SMPL Conversion Accuracy [A]: mpmpe=11.75mm, flex_diff=2.55mm, betas_frozen=True |

## 2. 10-Gate Grade Matrix

| Run | Action | G1 Redlines | G2 Sync | G3 Force | G4 Optical | G5 Quat | G6 Closure | G7 Slip | G8 Penetr. | G9 SMPL | G10 Limits/SPARC | **Final** |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `EXP-013_RUN-002` | `walk_fast` | S | A | S | B | S | B | A | S | A | S | **`B`** |
| `EXP-013_RUN-005` | `walk_fast` | S | A | S | B | S | B | A | S | A | S | **`B`** |
| `EXP-013_RUN-006` | `walk_fast` | S | A | S | B | S | B | A | S | A | S | **`B`** |
| `EXP-013_RUN-007` | `walk_fast` | S | A | S | A | S | B | B | S | A | S | **`B`** |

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
| `EXP-013_RUN-002` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-013_RUN-002` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-013_RUN-002` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-013_RUN-002` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.3127%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=3.549mm, sta_pelvis=3.044mm, sta_limb=5.164mm |
| `EXP-013_RUN-002` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-013_RUN-002` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=7.78% all=6.264% (n=193); root_proxy steady=6.17% all=8.63% |
| `EXP-013_RUN-002` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.02221m/s |
| `EXP-013_RUN-002` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-013_RUN-002` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.90mm, flex_diff=1.87mm, betas_frozen=True |
| `EXP-013_RUN-002` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.808 (n=2), sparc_com_5s=-1.628 |
| `EXP-013_RUN-005` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-013_RUN-005` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-013_RUN-005` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-013_RUN-005` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=0.9770%, rigid_obs=97.53%, rigid_core_underdet=0.15s (shank_r), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.753mm, sta_pelvis=3.497mm, sta_limb=5.275mm |
| `EXP-013_RUN-005` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-013_RUN-005` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=6.132% all=5.72% (n=187); root_proxy steady=6.78% all=8.61% |
| `EXP-013_RUN-005` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.02200m/s |
| `EXP-013_RUN-005` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-013_RUN-005` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=11.77mm, flex_diff=1.75mm, betas_frozen=True |
| `EXP-013_RUN-005` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.79 (n=2), sparc_com_5s=-1.704 |
| `EXP-013_RUN-006` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-013_RUN-006` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-013_RUN-006` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-013_RUN-006` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.3377%, rigid_obs=99.02%, rigid_core_underdet=0.06s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.602mm, sta_pelvis=3.302mm, sta_limb=5.0mm |
| `EXP-013_RUN-006` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-013_RUN-006` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=7.089% all=6.346% (n=177); root_proxy steady=7.81% all=8.75% |
| `EXP-013_RUN-006` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`A`** | mean_slip=0.02099m/s |
| `EXP-013_RUN-006` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-013_RUN-006` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=11.79mm, flex_diff=1.94mm, betas_frozen=True |
| `EXP-013_RUN-006` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.883 (n=2), sparc_com_5s=-1.639 |
| `EXP-013_RUN-007` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-013_RUN-007` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-013_RUN-007` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-013_RUN-007` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.5908%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.331mm, sta_pelvis=2.959mm, sta_limb=4.886mm |
| `EXP-013_RUN-007` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-013_RUN-007` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`B`** | com_field_m [primary] steady=6.485% all=6.399% (n=168); root_proxy steady=7.00% all=9.41% |
| `EXP-013_RUN-007` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`B`** | mean_slip=0.02609m/s |
| `EXP-013_RUN-007` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-013_RUN-007` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=11.75mm, flex_diff=2.55mm, betas_frozen=True |
| `EXP-013_RUN-007` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.924 (n=2), sparc_com_5s=-1.619 |

## 5. Marker Despike / Label-Swap Cleanup Record (`marker-despike-v1`)

- **Pipeline Order**: Executed after LRDT coordinate alignment and before writing Parquet/SMPL/C3D outputs; QC evaluates Gate 4 on the cleaned marker stream.
- **Detection Rule**: Per-marker frame-to-frame speed threshold = `max(3.0 m/s, 2.0 × per-marker p99.5 consecutive valid speed)`. Simultaneous reciprocal jumps of two markers crossing within `≤ 0.02 m` are classified as a label swap.
- **Repair Rule**: Label-swap intervals swap the observed positions and `markers_valid` flags between the two markers (no estimation or interpolation). Unpaired single-frame or short ghost spikes are masked (`markers_valid=false`, sentinel value, no interpolation).
- **Group Result**: Detected **0** event(s); rejected **0** ghost marker sample(s) and restored **0** label-swap marker sample(s); post-clean threshold events = **0**, verified = `True`.
- **Validity Count**: Pre-clean valid samples `30817` → post-clean `30817`; post-clean QC Gate 4 raw spike count = `0`.
- **Traceability**: Authoritative LRDT `processed/` files and original aligned `mocap_100hz.npz` remain unmodified; cleaned markers are cached in `mocap_100hz_clean.npz` with full per-sample records in `meta/marker_despike.json`.
