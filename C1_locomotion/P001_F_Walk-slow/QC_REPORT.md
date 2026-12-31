# Multimodal Data Quality Inspection & Grading Report (`SPEC-HMB-DQ-v1.0`)

> 🌐 **Language / 语言**: **English** | [简体中文 (QC_REPORT-zh.md)](QC_REPORT-zh.md)

- **Dataset Directory**: `BSR-KINEFORCE/C1_locomotion/P001_F_Walk-slow`
- **QC Profile**: `lrts_cross40_50pt_v1`
- **Generated At (UTC)**: `2026-12-31T10:37:32.663787+00:00` (elapsed `12.47 s`)
- **Total Scale**: `6` episode(s) / `5.98` min
- **Episode Grade Distribution**: `S=0` · `A=3` · `B=3` · `C=0` · `Reject=0`
- **Full-Episode Train-Eligible (S/A)**: `3/6` | **Mean 5 s Window S/A Ratio**: `91.65%`

## 1. Episode-Level Summary (Worst-Gate Rule)

| Ep | Run | Action | Duration | **Final Grade** | 5s Window S/A | Sync Lag (10 ms step) | Force Noise (med / max) | Dropout % / Core Underdet. | STA (Rigid/Pelvis/Limb mm) | Steady Closure (Root / CoM) | Non-Pivot Slip (m/s) | Shared Plate % | SMPL (mm) | SPARC (Swing / CoM5s) | Downgrade Drivers |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `RUN-001` | `walk_slow` | `299.58s` | **`A`** | `98.33%` | `-10.0ms` | `0.0991/0.1231 N` | `0.0039%` / `0.0s` | `0.872/2.844/4.661` | `1.892%` / `1.507%` | `0.00305` | `0.384%` | `8.987` | `-1.646/-2.29` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `1` | `EXP-017_RUN-010` | `walk_slow` | `11.54s` | **`A`** | `86.66%` | `-10.0ms` | `0.0992/0.1461 N` | `0.4853%` / `0.0s` | `1.31/2.648/4.216` | `2.577%` / `2.466%` | `0.00229` | `0.0%` | `10.329` | `-1.549/-1.893` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.4853%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.31mm, sta_pelvis=2.648mm, sta_limb=4.216mm; G9 SMPL Conversion Accuracy [A]: mpmpe=10.33mm, flex_diff=1.79mm, betas_frozen=True |
| `2` | `EXP-017_RUN-011` | `walk_slow` | `11.52s` | **`B`** | `100.0%` | `-20.0ms` | `0.0993/0.1342 N` | `0.3142%` / `0.0s` | `1.436/2.104/3.807` | `2.952%` / `2.838%` | `0.00508` | `0.0%` | `9.123` | `-1.536/-2.351` | G2 Hardware Sync [B]: lag=-20.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.3142%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.436mm, sta_pelvis=2.104mm, sta_limb=3.807mm |
| `3` | `EXP-017_RUN-012` | `walk_slow` | `11.74s` | **`B`** | `100.0%` | `-20.0ms` | `0.0989/0.1492 N` | `0.2487%` / `0.0s` | `1.503/2.605/3.906` | `2.717%` / `2.602%` | `0.00425` | `0.0%` | `9.252` | `-1.518/-2.003` | G2 Hardware Sync [B]: lag=-20.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.2487%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.503mm, sta_pelvis=2.605mm, sta_limb=3.906mm |
| `4` | `EXP-017_RUN-013` | `walk_slow` | `12.2s` | **`B`** | `81.97%` | `-20.0ms` | `0.0994/0.126 N` | `0.2148%` / `0.0s` | `1.501/2.58/3.857` | `3.103%` / `3.003%` | `0.00434` | `0.0%` | `9.022` | `-1.527/-2.448` | G2 Hardware Sync [B]: lag=-20.0ms (integer-frame step 10.0ms), ratio_ok=True; G4 Optical, Rigid Obs. & STA [A]: drop=0.2148%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.501mm, sta_pelvis=2.58mm, sta_limb=3.857mm; G6 Vertical Dynamics Closure [A]: com_field_m [primary] steady=3.003% all=3.204% (n=758); root_proxy steady=3.10% all=3.33% |
| `5` | `EXP-017_RUN-014` | `walk_slow` | `12.06s` | **`A`** | `82.92%` | `-10.0ms` | `0.0988/0.1307 N` | `0.1725%` / `0.0s` | `1.456/2.484/3.682` | `2.748%` / `2.636%` | `0.00366` | `0.0%` | `8.984` | `-1.547/-2.312` | G2 Hardware Sync [A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |

## 2. 10-Gate Grade Matrix

| Run | Action | G1 Redlines | G2 Sync | G3 Force | G4 Optical | G5 Quat | G6 Closure | G7 Slip | G8 Penetr. | G9 SMPL | G10 Limits/SPARC | **Final** |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `RUN-001` | `walk_slow` | S | A | S | S | S | S | S | S | S | S | **`A`** |
| `EXP-017_RUN-010` | `walk_slow` | S | A | S | A | S | S | S | S | A | S | **`A`** |
| `EXP-017_RUN-011` | `walk_slow` | S | B | S | A | S | S | S | S | S | S | **`B`** |
| `EXP-017_RUN-012` | `walk_slow` | S | B | S | A | S | S | S | S | S | S | **`B`** |
| `EXP-017_RUN-013` | `walk_slow` | S | B | S | A | S | A | S | S | S | S | **`B`** |
| `EXP-017_RUN-014` | `walk_slow` | S | A | S | S | S | S | S | S | S | S | **`A`** |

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
| `RUN-001` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `RUN-001` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `RUN-001` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `RUN-001` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`S`** | drop=0.0039%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=0.872mm, sta_pelvis=2.844mm, sta_limb=4.661mm |
| `RUN-001` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=1.19e-07, flips=0 |
| `RUN-001` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`S`** | com_field_m [primary] steady=1.507% all=1.79% (n=29551); root_proxy steady=1.89% all=2.12% |
| `RUN-001` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00305m/s |
| `RUN-001` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.342mm |
| `RUN-001` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=8.99mm, flex_diff=1.03mm, betas_frozen=True |
| `RUN-001` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.646 (n=347), sparc_com_5s=-2.29 |
| `EXP-017_RUN-010` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-017_RUN-010` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-017_RUN-010` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-017_RUN-010` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.4853%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.31mm, sta_pelvis=2.648mm, sta_limb=4.216mm |
| `EXP-017_RUN-010` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-017_RUN-010` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`S`** | com_field_m [primary] steady=2.466% all=2.749% (n=703); root_proxy steady=2.58% all=2.83% |
| `EXP-017_RUN-010` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00229m/s |
| `EXP-017_RUN-010` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.487mm |
| `EXP-017_RUN-010` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.33mm, flex_diff=1.79mm, betas_frozen=True |
| `EXP-017_RUN-010` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.549 (n=5), sparc_com_5s=-1.893 |
| `EXP-017_RUN-011` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-017_RUN-011` | G2 Hardware Sync | `episode` | `True` | **`B`** | lag=-20.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-017_RUN-011` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-017_RUN-011` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3142%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.436mm, sta_pelvis=2.104mm, sta_limb=3.807mm |
| `EXP-017_RUN-011` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-017_RUN-011` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`S`** | com_field_m [primary] steady=2.838% all=3.045% (n=702); root_proxy steady=2.95% all=3.11% |
| `EXP-017_RUN-011` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00508m/s |
| `EXP-017_RUN-011` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.580mm |
| `EXP-017_RUN-011` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=9.12mm, flex_diff=1.06mm, betas_frozen=True |
| `EXP-017_RUN-011` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.536 (n=5), sparc_com_5s=-2.351 |
| `EXP-017_RUN-012` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-017_RUN-012` | G2 Hardware Sync | `episode` | `True` | **`B`** | lag=-20.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-017_RUN-012` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-017_RUN-012` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.2487%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.503mm, sta_pelvis=2.605mm, sta_limb=3.906mm |
| `EXP-017_RUN-012` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-017_RUN-012` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`S`** | com_field_m [primary] steady=2.602% all=2.817% (n=722); root_proxy steady=2.72% all=2.90% |
| `EXP-017_RUN-012` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00425m/s |
| `EXP-017_RUN-012` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.622mm |
| `EXP-017_RUN-012` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=9.25mm, flex_diff=1.29mm, betas_frozen=True |
| `EXP-017_RUN-012` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.518 (n=5), sparc_com_5s=-2.003 |
| `EXP-017_RUN-013` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-017_RUN-013` | G2 Hardware Sync | `episode` | `True` | **`B`** | lag=-20.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-017_RUN-013` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-017_RUN-013` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.2148%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.501mm, sta_pelvis=2.58mm, sta_limb=3.857mm |
| `EXP-017_RUN-013` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-017_RUN-013` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.003% all=3.204% (n=758); root_proxy steady=3.10% all=3.33% |
| `EXP-017_RUN-013` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00434m/s |
| `EXP-017_RUN-013` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.644mm |
| `EXP-017_RUN-013` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=9.02mm, flex_diff=1.25mm, betas_frozen=True |
| `EXP-017_RUN-013` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.527 (n=5), sparc_com_5s=-2.448 |
| `EXP-017_RUN-014` | G1 Engineering Redlines | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-017_RUN-014` | G2 Hardware Sync | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-017_RUN-014` | G3 Force Plate Health | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-017_RUN-014` | G4 Optical, Rigid Obs. & STA | `episode_rigid_observability_and_sta` | `True` | **`S`** | drop=0.1725%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.456mm, sta_pelvis=2.484mm, sta_limb=3.682mm |
| `EXP-017_RUN-014` | G5 Quaternion Norm & Sign | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-017_RUN-014` | G6 Vertical Dynamics Closure | `episode_stance_fz_gt_350n` | `True` | **`S`** | com_field_m [primary] steady=2.636% all=2.845% (n=749); root_proxy steady=2.75% all=2.92% |
| `EXP-017_RUN-014` | G7 Non-Pivot Foot Slip | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00366m/s |
| `EXP-017_RUN-014` | G8 Ground Penetration | `episode_feet_flat_z0` | `True` | **`S`** | mean=0.000mm, p99=1.665mm |
| `EXP-017_RUN-014` | G9 SMPL Conversion Accuracy | `required_modality:smpl` | `True` | **`S`** | mpmpe=8.98mm, flex_diff=1.24mm, betas_frozen=True |
| `EXP-017_RUN-014` | G10 Joint Limits & SPARC Smoothness | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.547 (n=5), sparc_com_5s=-2.312 |

## 5. Marker Despike / Label-Swap Cleanup Record (`marker-despike-v1`)

- **Pipeline Order**: Executed after LRDT coordinate alignment and before writing Parquet/SMPL/C3D outputs; QC evaluates Gate 4 on the cleaned marker stream.
- **Detection Rule**: Per-marker frame-to-frame speed threshold = `max(3.0 m/s, 2.0 × per-marker p99.5 consecutive valid speed)`. Simultaneous reciprocal jumps of two markers crossing within `≤ 0.02 m` are classified as a label swap.
- **Repair Rule**: Label-swap intervals swap the observed positions and `markers_valid` flags between the two markers (no estimation or interpolation). Unpaired single-frame or short ghost spikes are masked (`markers_valid=false`, sentinel value, no interpolation).
- **Group Result**: Detected **0** event(s); rejected **0** ghost marker sample(s) and restored **0** label-swap marker sample(s); post-clean threshold events = **0**, verified = `True`.
- **Validity Count**: Pre-clean valid samples `1497842` → post-clean `1497842`; post-clean QC Gate 4 raw spike count = `0`.
- **Traceability**: Authoritative LRDT `processed/` files and original aligned `mocap_100hz.npz` remain unmodified; cleaned markers are cached in `mocap_100hz_clean.npz` with full per-sample records in `meta/marker_despike.json`.
