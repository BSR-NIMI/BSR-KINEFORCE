# Multimodal Data Quality Inspection & Grading Report (`SPEC-HMB-DQ-v1.0`)

> 🌐 **Language / 语言**: **English** | [简体中文 (QC_REPORT-zh.md)](QC_REPORT-zh.md)

- **Dataset Directory**: `BSR-KINEFORCE/C4_terrain/P001_V_Walk-normal`
- **QC Profile**: `lrts_cross40_50pt_v1`
- **Generated At (UTC)**: `2026-12-31T10:38:22.942964+00:00` (elapsed `1.67 s`)
- **Total Scale**: `6` episode(s) / `0.75` min
- **Episode Grade Distribution**: `S=0` · `A=5` · `B=1` · `C=0` · `Reject=0`
- **Full-Episode Train-Eligible (S/A)**: `5/6` | **Mean 5 s Window S/A Ratio**: `88.68%`

## 1. Episode-Level Summary (Worst-Gate Rule)

| Ep | Run | Action | Duration | **Final Grade** | 5s Window S/A | Sync Lag (10 ms step) | Force Noise (med / max) | Dropout % / Core Underdet. | STA (Rigid/Pelvis/Limb mm) | Steady Closure (Root / CoM) | Non-Pivot Slip (m/s) | Shared Plate % | SMPL (mm) | SPARC (Swing / CoM5s) | Downgrade Drivers |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `EXP-011_RUN-004` | `walk_normal` | `7.42s` | **`A`** | `100.0%` | `-10.0ms` | `0.0966/0.1077 N` | `0.2237%` / `0.0s` | `1.049/3.052/5.114` | `3.871%` / `3.654%` | `0.01498` | `0.0%` | `10.707` | `-1.706/-2.343` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.2237%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.049mm, sta_pelvis=3.052mm, sta_limb=5.114mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.654% all=3.739% (n=319); root_proxy steady=3.87% all=4.15%; G9 SMPL Conversion Accuracy [A]: mpmpe=10.71mm, flex_diff=1.05mm, betas_frozen=True |
| `1` | `EXP-011_RUN-005` | `walk_normal` | `7.36s` | **`B`** | `32.07%` | `-10.0ms` | `0.0985/0.1068 N` | `1.7473%` / `0.03s` | `1.493/2.903/5.536` | `3.906%` / `3.372%` | `0.01252` | `0.0%` | `10.834` | `-1.725/-2.828` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [B]: drop=1.7473%, rigid_obs=99.59%, rigid_core_underdet=0.03s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.493mm, sta_pelvis=2.903mm, sta_limb=5.536mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.372% all=4.025% (n=313); root_proxy steady=3.91% all=4.53%; G9 SMPL Conversion Accuracy [A]: mpmpe=10.83mm, flex_diff=1.41mm, betas_frozen=True |
| `2` | `EXP-011_RUN-007` | `walk_normal` | `7.48s` | **`A`** | `100.0%` | `-10.0ms` | `0.0979/0.1081 N` | `0.5963%` / `0.0s` | `1.483/2.963/5.243` | `4.317%` / `4.011%` | `0.0114` | `0.0%` | `10.509` | `-1.712/-2.633` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.5963%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.483mm, sta_pelvis=2.963mm, sta_limb=5.243mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=4.011% all=4.473% (n=322); root_proxy steady=4.32% all=5.15%; G9 SMPL Conversion Accuracy [A]: mpmpe=10.51mm, flex_diff=1.59mm, betas_frozen=True |
| `3` | `EXP-011_RUN-009` | `walk_normal` | `7.7s` | **`A`** | `100.0%` | `-10.0ms` | `0.0979/0.1124 N` | `0.2883%` / `0.0s` | `1.126/2.641/4.843` | `4.083%` / `3.725%` | `0.00903` | `0.0%` | `10.556` | `-1.701/-2.178` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.2883%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.126mm, sta_pelvis=2.641mm, sta_limb=4.843mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.725% all=3.964% (n=342); root_proxy steady=4.08% all=4.39%; G9 SMPL Conversion Accuracy [A]: mpmpe=10.56mm, flex_diff=1.03mm, betas_frozen=True |
| `4` | `EXP-011_RUN-010` | `walk_normal` | `7.58s` | **`A`** | `100.0%` | `-10.0ms` | `0.0983/0.1103 N` | `0.2243%` / `0.01s` | `1.247/2.86/5.41` | `5.016%` / `3.864%` | `0.01331` | `0.0%` | `10.566` | `-1.698/-2.977` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.2243%, rigid_obs=99.87%, rigid_core_underdet=0.01s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.247mm, sta_pelvis=2.86mm, sta_limb=5.41mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.864% all=4.671% (n=332); root_proxy steady=5.02% all=5.12%; G9 SMPL Conversion Accuracy [A]: mpmpe=10.57mm, flex_diff=1.42mm, betas_frozen=True |
| `5` | `EXP-011_RUN-011` | `walk_normal` | `7.52s` | **`A`** | `100.0%` | `-10.0ms` | `0.0975/0.1172 N` | `0.3245%` / `0.01s` | `1.131/2.994/5.698` | `3.736%` / `3.192%` | `0.01299` | `0.0%` | `10.884` | `-1.689/-3.218` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.3245%, rigid_obs=99.87%, rigid_core_underdet=0.01s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.131mm, sta_pelvis=2.994mm, sta_limb=5.698mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.192% all=3.934% (n=320); root_proxy steady=3.74% all=4.25%; G9 SMPL Conversion Accuracy [A]: mpmpe=10.88mm, flex_diff=1.34mm, betas_frozen=True |

## 2. 10-Gate Grade Matrix

| Run | Action | G1 Redlines | G2 Sync | G3 Force | G4 Optical | G5 Quat | G6 Closure | G7 Slip | G8 Penetr. | G9 SMPL | G10 Limits/SPARC | **Final** |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `EXP-011_RUN-004` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-011_RUN-005` | `walk_normal` | S | A | S | B | S | A | S | S | A | S | **`B`** |
| `EXP-011_RUN-007` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-011_RUN-009` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-011_RUN-010` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-011_RUN-011` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |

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
| `EXP-011_RUN-004` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-011_RUN-004` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-011_RUN-004` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-011_RUN-004` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.2237%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.049mm, sta_pelvis=3.052mm, sta_limb=5.114mm |
| `EXP-011_RUN-004` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=1.19e-07, flips=0 |
| `EXP-011_RUN-004` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.654% all=3.739% (n=319); root_proxy steady=3.87% all=4.15% |
| `EXP-011_RUN-004` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.01498m/s |
| `EXP-011_RUN-004` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-011_RUN-004` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.71mm, flex_diff=1.05mm, betas_frozen=True |
| `EXP-011_RUN-004` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.706 (n=3), sparc_com_5s=-2.343 |
| `EXP-011_RUN-005` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-011_RUN-005` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-011_RUN-005` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-011_RUN-005` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`B`** | drop=1.7473%, rigid_obs=99.59%, rigid_core_underdet=0.03s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.493mm, sta_pelvis=2.903mm, sta_limb=5.536mm |
| `EXP-011_RUN-005` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-011_RUN-005` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.372% all=4.025% (n=313); root_proxy steady=3.91% all=4.53% |
| `EXP-011_RUN-005` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.01252m/s |
| `EXP-011_RUN-005` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-011_RUN-005` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.83mm, flex_diff=1.41mm, betas_frozen=True |
| `EXP-011_RUN-005` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.725 (n=3), sparc_com_5s=-2.828 |
| `EXP-011_RUN-007` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-011_RUN-007` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-011_RUN-007` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-011_RUN-007` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.5963%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.483mm, sta_pelvis=2.963mm, sta_limb=5.243mm |
| `EXP-011_RUN-007` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-011_RUN-007` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.011% all=4.473% (n=322); root_proxy steady=4.32% all=5.15% |
| `EXP-011_RUN-007` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.01140m/s |
| `EXP-011_RUN-007` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-011_RUN-007` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.51mm, flex_diff=1.59mm, betas_frozen=True |
| `EXP-011_RUN-007` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.712 (n=3), sparc_com_5s=-2.633 |
| `EXP-011_RUN-009` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-011_RUN-009` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-011_RUN-009` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-011_RUN-009` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.2883%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.126mm, sta_pelvis=2.641mm, sta_limb=4.843mm |
| `EXP-011_RUN-009` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-011_RUN-009` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.725% all=3.964% (n=342); root_proxy steady=4.08% all=4.39% |
| `EXP-011_RUN-009` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00903m/s |
| `EXP-011_RUN-009` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-011_RUN-009` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.56mm, flex_diff=1.03mm, betas_frozen=True |
| `EXP-011_RUN-009` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.701 (n=3), sparc_com_5s=-2.178 |
| `EXP-011_RUN-010` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-011_RUN-010` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-011_RUN-010` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-011_RUN-010` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.2243%, rigid_obs=99.87%, rigid_core_underdet=0.01s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.247mm, sta_pelvis=2.86mm, sta_limb=5.41mm |
| `EXP-011_RUN-010` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-011_RUN-010` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.864% all=4.671% (n=332); root_proxy steady=5.02% all=5.12% |
| `EXP-011_RUN-010` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.01331m/s |
| `EXP-011_RUN-010` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-011_RUN-010` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.57mm, flex_diff=1.42mm, betas_frozen=True |
| `EXP-011_RUN-010` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.698 (n=3), sparc_com_5s=-2.977 |
| `EXP-011_RUN-011` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-011_RUN-011` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-011_RUN-011` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-011_RUN-011` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3245%, rigid_obs=99.87%, rigid_core_underdet=0.01s (thigh_l), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.131mm, sta_pelvis=2.994mm, sta_limb=5.698mm |
| `EXP-011_RUN-011` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-011_RUN-011` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.192% all=3.934% (n=320); root_proxy steady=3.74% all=4.25% |
| `EXP-011_RUN-011` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.01299m/s |
| `EXP-011_RUN-011` | G8 Ground Penetration | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=0.000mm (vs 3D plate surfaces + prep floor) |
| `EXP-011_RUN-011` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.88mm, flex_diff=1.34mm, betas_frozen=True |
| `EXP-011_RUN-011` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.689 (n=3), sparc_com_5s=-3.218 |

## 5. Marker Despike / Label-Swap Cleanup Record (`marker-despike-v1`)

- **Pipeline Order**: Executed after LRDT coordinate alignment and before writing Parquet/SMPL/C3D outputs; QC evaluates Gate 4 on the cleaned marker stream.
- **Detection Rule**: Per-marker frame-to-frame speed threshold = `max(3.0 m/s, 2.0 × per-marker p99.5 consecutive valid speed)`. Simultaneous reciprocal jumps of two markers crossing within `≤ 0.02 m` are classified as a label swap.
- **Repair Rule**: Label-swap intervals swap the observed positions and `markers_valid` flags between the two markers (no estimation or interpolation). Unpaired single-frame or short ghost spikes are masked (`markers_valid=false`, sentinel value, no interpolation).
- **Group Result**: Detected **0** event(s); rejected **0** ghost marker sample(s) and restored **0** label-swap marker sample(s); post-clean threshold events = **0**, verified = `True`.
- **Validity Count**: Pre-clean valid samples `37478` → post-clean `37478`; post-clean QC Gate 4 raw spike count = `0`.
- **Traceability**: Authoritative LRDT `processed/` files and original aligned `mocap_100hz.npz` remain unmodified; cleaned markers are cached in `mocap_100hz_clean.npz` with full per-sample records in `meta/marker_despike.json`.
