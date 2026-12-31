# 多模态数据质量自动检查与评级报告（`SPEC-HMB-DQ-v1.0`）

> 🌐 **语言 / Language**: [English (QC_REPORT.md)](QC_REPORT.md) | **简体中文**

- **检测目录**：`BSR-KINEFORCE/C4_terrain/P001_M_Walk-normal`
- **配置文件**：`lrts_cross40_50pt_v1`
- **生成时间 (UTC)**：`2026-12-31T11:39:19.803342+00:00`（耗时 `1.42 s`）
- **总体规模**：`5` 条试次 / `0.68` 分钟
- **整段评级分布**：`S=0` · `A=5` · `B=0` · `C=0` · `Reject=0`
- **整段默认入训率（S/A）**：`5/5` | **5s 切片级平均 S/A 占比**：`64.21%`

## 1. 整段级质量评级总表（木桶原则）

| Ep | Run | 动作 | 时长 | **整段评级** | 5s切片 S/A | 滞后(10ms步长) | 力台底噪(中/极) | 丢点% / 核心失锁 | STA(硬/骨盆/肢 mm) | 稳态闭合(根/CoM) | 非枢轴滑步(m/s) | 共板% | SMPL(mm) | SPARC(摆动/CoM5s) | 触发降级短板 |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `EXP-008_RUN-001` | `walk_normal` | `7.72s` | **`A`** | `100.0%` | `-10.0ms` | `0.1004/0.1043 N` | `0.3756%` / `0.0s` | `1.075/2.479/3.768` | `5.25%` / `4.405%` | `0.00631` | `0.0%` | `9.467` | `-1.742/-2.89` | G2 硬件同步[A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True；G4 光学/刚体可观测性与STA[A]: drop=0.3756%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.075mm, sta_pelvis=2.479mm, sta_limb=3.768mm；G6 垂直动力学闭合[A]: com_field_m [primary] steady=4.405% all=4.679% (n=349); root_proxy steady=5.25% all=5.43%；G9 SMPL 转换精度[A]: mpmpe=9.47mm, flex_diff=3.57mm, betas_frozen=True |
| `1` | `EXP-008_RUN-009` | `walk_normal` | `8.28s` | **`A`** | `60.39%` | `-10.0ms` | `0.0984/0.1053 N` | `0.3768%` / `0.0s` | `1.129/3.602/4.367` | `4.376%` / `4.135%` | `0.00489` | `0.0%` | `10.115` | `-1.693/-1.983` | G2 硬件同步[A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True；G4 光学/刚体可观测性与STA[A]: drop=0.3768%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.129mm, sta_pelvis=3.602mm, sta_limb=4.367mm；G6 垂直动力学闭合[A]: com_field_m [primary] steady=4.135% all=4.062% (n=393); root_proxy steady=4.38% all=4.49%；G8 足底防穿地[A]: mean=0.000mm, p99=3.148mm (vs 3D plate surfaces + prep floor)；G9 SMPL 转换精度[A]: mpmpe=10.12mm, flex_diff=3.28mm, betas_frozen=True |
| `2` | `EXP-008_RUN-010` | `walk_normal` | `8.44s` | **`A`** | `100.0%` | `-10.0ms` | `0.1013/0.1048 N` | `0.3673%` / `0.0s` | `1.158/2.996/4.511` | `4.856%` / `3.913%` | `0.0066` | `0.0%` | `9.992` | `-1.707/-2.592` | G2 硬件同步[A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True；G4 光学/刚体可观测性与STA[A]: drop=0.3673%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.158mm, sta_pelvis=2.996mm, sta_limb=4.511mm；G6 垂直动力学闭合[A]: com_field_m [primary] steady=3.913% all=4.164% (n=416); root_proxy steady=4.86% all=4.53%；G8 足底防穿地[A]: mean=0.000mm, p99=3.274mm (vs 3D plate surfaces + prep floor)；G9 SMPL 转换精度[A]: mpmpe=9.99mm, flex_diff=3.33mm, betas_frozen=True |
| `3` | `EXP-008_RUN-011` | `walk_normal` | `8.24s` | **`A`** | `60.68%` | `-10.0ms` | `0.0975/0.1045 N` | `0.4417%` / `0.0s` | `1.145/2.779/4.703` | `4.26%` / `3.255%` | `0.00464` | `0.0%` | `10.163` | `-1.72/-2.027` | G2 硬件同步[A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True；G4 光学/刚体可观测性与STA[A]: drop=0.4417%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.145mm, sta_pelvis=2.779mm, sta_limb=4.703mm；G6 垂直动力学闭合[A]: com_field_m [primary] steady=3.255% all=4.072% (n=394); root_proxy steady=4.26% all=4.61%；G9 SMPL 转换精度[A]: mpmpe=10.16mm, flex_diff=3.17mm, betas_frozen=True |
| `4` | `EXP-008_RUN-012` | `walk_normal` | `8.26s` | **`A`** | `0.0%` | `-10.0ms` | `0.0997/0.1055 N` | `0.7554%` / `0.0s` | `0.982/2.741/4.513` | `4.803%` / `4.529%` | `0.00598` | `0.0%` | `10.116` | `-1.716/-2.265` | G2 硬件同步[A]: lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True；G4 光学/刚体可观测性与STA[A]: drop=0.7554%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=0.982mm, sta_pelvis=2.741mm, sta_limb=4.513mm；G6 垂直动力学闭合[A]: com_field_m [primary] steady=4.529% all=4.369% (n=403); root_proxy steady=4.80% all=4.70%；G8 足底防穿地[A]: mean=0.000mm, p99=3.004mm (vs 3D plate surfaces + prep floor)；G9 SMPL 转换精度[A]: mpmpe=10.12mm, flex_diff=2.86mm, betas_frozen=True |

## 2. 10 项门禁逐项等级矩阵

| Run | 动作 | G1 红线 | G2 同步 | G3 力台 | G4 光学 | G5 四元数 | G6 闭合 | G7 滑步 | G8 穿地 | G9 SMPL | G10 限位与SPARC | **最终** |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `EXP-008_RUN-001` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-008_RUN-009` | `walk_normal` | S | A | S | A | S | A | S | A | A | S | **`A`** |
| `EXP-008_RUN-010` | `walk_normal` | S | A | S | A | S | A | S | A | A | S | **`A`** |
| `EXP-008_RUN-011` | `walk_normal` | S | A | S | A | S | A | S | S | A | S | **`A`** |
| `EXP-008_RUN-012` | `walk_normal` | S | A | S | A | S | A | S | A | A | S | **`A`** |

## 3. 评级矩阵与门限标准

整段评级遵循**木桶原则（最差门禁决定整段等级）**：取所有已执行门禁中的最差等级（`S > A > B > C > Reject`）。标记为 `N/A` 的门禁（未发布的可选模态或未独立测量的漂移项）不参与降级。整段默认入训资格为 **`S`** 与 **`A`**。

- **等级含义**：`S` = 标杆/基准级 · `A` = 默认入训可用 · `B` = 需结合滑窗筛选或留意短板说明 · `C` = 明显退化（需人工复核） · `Reject` = 触发工程红线或严重超限 · `N/A` = 未执行 / 不参与降级。

| 门禁 | 类别 | 指标与判定规则 | **S** | **A** | **B** | **C** | **Reject** |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: |
| `G1` | 工程红线 | 非有限值/NaN、跨分片 schema 冲突、SMPL 时间戳差 ≥ `1e-5 s`、夹带 `.pkl`、缺失必选模态（C3D:必选、SMPL:必选、视频:必选）、C3D/视频合规、子任务缺口或重叠 | 通过 | — | — | — | 任一项失败 |
| `G2` | 硬件同步 | 严格 10:1 采样比 + `abs(sync_lag_ms)`（10 ms 整帧互相关步长） | `≤ 5 ms` | `≤ 10 ms` | `≤ 20 ms` | `≤ 30 ms` | `> 30 ms` 或采样比异常 |
| `G3` | 力台健康 | 空载基线噪声中位数（非有限/死通道/饱和 > `15000 N` 直接 Reject） | `≤ 0.5 N` | `≤ 1 N` | `≤ 1.5 N` | `> 1.5 N` | 饱和 `>15000 N`、死通道、NaN |
| `G3` | 力台健康 | 空载基线噪声极值 | `≤ 1.5 N` | `≤ 3.5 N` | `≤ 5 N` | `> 5 N` | —（仅 Parquet 回退封顶 `A`） |
| `G3` | 力台健康 | 残余漂移极值（未独立测量时标 `N/A`） | `≤ 1 N` | `≤ 2.5 N` | `≤ 5 N` | `> 5 N` | — |
| `G4` | 光学可见与刚体可观测性 | 整体 marker 丢点率（`markers_valid=false`） | `≤ 0.2 %` | `≤ 1 %` | `≤ 3 %` | `> 3 %` | — |
| `G4` | 光学可见与刚体可观测性 | 核心刚体簇欠定失锁最长时长（骨盆/胸廓/双足 `<3` 点，大腿/小腿 `<2` 点） | `≤ 0.05 s` | `≤ 0.1 s` | `≤ 0.2 s` | `≤ 0.5 s` | `> 0.5 s` |
| `G4` | 光学可见与刚体可观测性 | 辅助刚体簇欠定失锁最长时长（头/双臂 `<3` 点） | `≤ 0.1 s` | `≤ 0.3 s` | `≤ 0.8 s` | `> 0.8 s` | — |
| `G4` | 光学可见/缺口 | 清理后留存速度尖峰（步行 `>10 m/s` / 敏捷 `>20 m/s`） | `0` | — | — | — | `> 0` |
| `G4` | 光学 STA (Leardini 2005) | 硬刚体参照最大点距 SD（头/腕/前掌，未滤波） | `≤ 1.5 mm` | `≤ 2.5 mm` | `≤ 4 mm` | `≤ 8 mm` | `> 8 mm` |
| `G4` | 光学 STA (Leardini 2005) | 骨盆核心刚体点距 SD 中位（`Waist` 5 点） | `≤ 3.5 mm` | `≤ 5 mm` | `≤ 8 mm` | `≤ 15 mm` | `> 15 mm` |
| `G4` | 光学 STA (Leardini 2005) | 四肢软组织区最大点距 SD（大腿/小腿） | `≤ 8 mm` | `≤ 12 mm` | `≤ 18 mm` | `≤ 30 mm` | `> 30 mm` |
| `G5` | 四元数规范性 | 最大模长误差 `abs(norm(q) - 1)`（含相邻帧符号翻转检测） | `≤ 1e-5` | `≤ 1e-4` | `≤ 0.001` | `> 0.001` | 存在符号翻转 |
| `G6` | 垂直动力学闭合 | 全身质心 `lrdt.com_pos` 稳态闭合误差（`Fz>350 N`、`abs(az)<0.5 m/s²`；缺失回退骨盆近似） | `≤ 3 %` | `≤ 5 %` | `≤ 10 %` | `≤ 15 %` | `> 15%` 或 `r_z<0` |
| `G6` | 垂直动力学闭合 | 全身质心 `lrdt.com_pos` 全支撑闭合误差（`Fz>350 N`、`abs(az)<15 m/s²`；缺失回退骨盆近似） | `≤ 5 %` | `≤ 8 %` | `≤ 15 %` | `≤ 20 %` | `> 20%` 或 `r_z<0` |
| `G6` | 垂直动力学闭合 | 垂直相关系数 `r_z`（仅在 `std(az) > 0.6 m/s²` 时启用） | `≥ 0.92` | `≥ 0.9` | `≥ 0.8` | `< 0.8` | `r_z < 0` |
| `G7` | 非枢轴滑步 | 接触面平均水平滑速（`z ≤ z_min+2.5 cm`、中支撑、`abs(wz)≤0.6 rad/s`） | `≤ 0.015 m/s` | `≤ 0.025 m/s` | `≤ 0.05 m/s` | `≤ 0.08 m/s` | `> 0.08 m/s` |
| `G8` | 足底防穿地 | 足部低于 `z = 0` 的平均穿透深度 | `≤ 0.5 mm` | `≤ 1 mm` | `≤ 2.5 mm` | `> 2.5 mm` | — |
| `G8` | 足底防穿地 | P99 穿透深度（取原始 marker 与 SMPL 较大值） | `≤ 3 mm` | `≤ 5 mm` | `≤ 10 mm` | `≤ 20 mm` | `> 20 mm` |
| `G9` | SMPL 精度 | 50 点 MPMPE（须同被试冻结 `betas`；SMPL 必选） | `≤ 10 mm` | `≤ 12 mm` | `≤ 18 mm` | `≤ 25 mm` | `> 25 mm`、`betas` 未冻结或缺失必选 |
| `G9` | SMPL 精度 | 屈膝与直膝误差差值 | `≤ 3 mm` | `≤ 4 mm` | `≤ 6 mm` | `> 6 mm` | — |
| `G9` | SMPL 精度 | 模型身高与受试者身高误差 | `≤ 10 mm` | `≤ 15 mm` | `≤ 25 mm` | `> 25 mm` | — |
| `G10` | 限位与 SPARC 平滑 | 膝关节屈伸超出 `[-10°, 160°]` 帧占比（`SMPL joints_22`） | `≤ 0.1 %` | `≤ 0.5 %` | `≤ 2 %` | `> 2 %` | 缺失必选 SMPL |
| `G10` | 限位与 SPARC 平滑 | 单步摆动相脚踝 SPARC 中位（Balasubramanian 2015，`20 Hz` 截断） | `≥ -2.2` | `≥ -2.6` | `≥ -3.2` | `< -3.2` | — |

- **口径说明**：
  - `G6` 评级优先以全身质心 `lrdt.com_pos`（`com.parquet.field_m`）为准（缺失时回退骨盆近似）；第 1 节同时并排报告骨盆近似与全身 CoM 闭合误差供对照。
  - `G2` 滞后受 100 Hz 整帧互相关步长（`10.0 ms`）离散化；零滞后 `0.0 ms` 在该分辨率下与 `±5 ms` 硬件同步一致。
  - `shared_plate_ratio_pct`（双脚共板率）与 `friction_util_p99`（`lrdt.rcof`）仅作**信息监测指标**，**不触发**质量降级。
  - **5 s 滑窗 S/A 占比**按非重叠 5 秒切片（尾部 `< 1 s` 跳过）评估切片级光学丢点/缺口、非枢轴滑步、动力学闭合与地面穿透（叠加 G1 红线约束）。

## 4. 逐门禁实测明细

| Run | 门禁 | 适用范围 | 是否执行 | 结果 | 实测详情 / 原因 |
| :-: | :--- | :--- | :-: | :-: | :--- |
| `EXP-008_RUN-001` | G1 工程红线 | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-001` | G2 硬件同步 | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-001` | G3 力台健康 | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-001` | G4 光学/刚体可观测性与STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3756%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.075mm, sta_pelvis=2.479mm, sta_limb=3.768mm |
| `EXP-008_RUN-001` | G5 四元数规范性 | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-001` | G6 垂直动力学闭合 | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.405% all=4.679% (n=349); root_proxy steady=5.25% all=5.43% |
| `EXP-008_RUN-001` | G7 非枢轴中支撑滑步 | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00631m/s |
| `EXP-008_RUN-001` | G8 足底防穿地 | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=2.828mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-001` | G9 SMPL 转换精度 | `required_modality:smpl` | `True` | **`A`** | mpmpe=9.47mm, flex_diff=3.57mm, betas_frozen=True |
| `EXP-008_RUN-001` | G10 关节限位与SPARC平滑度 | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.742 (n=4), sparc_com_5s=-2.89 |
| `EXP-008_RUN-009` | G1 工程红线 | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-009` | G2 硬件同步 | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-009` | G3 力台健康 | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-009` | G4 光学/刚体可观测性与STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3768%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.129mm, sta_pelvis=3.602mm, sta_limb=4.367mm |
| `EXP-008_RUN-009` | G5 四元数规范性 | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-009` | G6 垂直动力学闭合 | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.135% all=4.062% (n=393); root_proxy steady=4.38% all=4.49% |
| `EXP-008_RUN-009` | G7 非枢轴中支撑滑步 | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00489m/s |
| `EXP-008_RUN-009` | G8 足底防穿地 | `episode_feet_3d_plate_surfaces` | `True` | **`A`** | mean=0.000mm, p99=3.148mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-009` | G9 SMPL 转换精度 | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.12mm, flex_diff=3.28mm, betas_frozen=True |
| `EXP-008_RUN-009` | G10 关节限位与SPARC平滑度 | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.693 (n=4), sparc_com_5s=-1.983 |
| `EXP-008_RUN-010` | G1 工程红线 | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-010` | G2 硬件同步 | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-010` | G3 力台健康 | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-010` | G4 光学/刚体可观测性与STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.3673%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.158mm, sta_pelvis=2.996mm, sta_limb=4.511mm |
| `EXP-008_RUN-010` | G5 四元数规范性 | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-010` | G6 垂直动力学闭合 | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.913% all=4.164% (n=416); root_proxy steady=4.86% all=4.53% |
| `EXP-008_RUN-010` | G7 非枢轴中支撑滑步 | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00660m/s |
| `EXP-008_RUN-010` | G8 足底防穿地 | `episode_feet_3d_plate_surfaces` | `True` | **`A`** | mean=0.000mm, p99=3.274mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-010` | G9 SMPL 转换精度 | `required_modality:smpl` | `True` | **`A`** | mpmpe=9.99mm, flex_diff=3.33mm, betas_frozen=True |
| `EXP-008_RUN-010` | G10 关节限位与SPARC平滑度 | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.707 (n=4), sparc_com_5s=-2.592 |
| `EXP-008_RUN-011` | G1 工程红线 | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-011` | G2 硬件同步 | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-011` | G3 力台健康 | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-011` | G4 光学/刚体可观测性与STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.4417%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=1.145mm, sta_pelvis=2.779mm, sta_limb=4.703mm |
| `EXP-008_RUN-011` | G5 四元数规范性 | `episode_skeleton` | `True` | **`S`** | max_norm_err=5.96e-08, flips=0 |
| `EXP-008_RUN-011` | G6 垂直动力学闭合 | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=3.255% all=4.072% (n=394); root_proxy steady=4.26% all=4.61% |
| `EXP-008_RUN-011` | G7 非枢轴中支撑滑步 | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00464m/s |
| `EXP-008_RUN-011` | G8 足底防穿地 | `episode_feet_3d_plate_surfaces` | `True` | **`S`** | mean=0.000mm, p99=2.959mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-011` | G9 SMPL 转换精度 | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.16mm, flex_diff=3.17mm, betas_frozen=True |
| `EXP-008_RUN-011` | G10 关节限位与SPARC平滑度 | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.72 (n=4), sparc_com_5s=-2.027 |
| `EXP-008_RUN-012` | G1 工程红线 | `episode_required_modalities` | `True` | **`S`** | passed |
| `EXP-008_RUN-012` | G2 硬件同步 | `episode` | `True` | **`A`** | lag=-10.0ms (integer-frame step 10.0ms), ratio_ok=True |
| `EXP-008_RUN-012` | G3 力台健康 | `episode_force_plates` | `True` | **`S`** | source=lrdt_quality.json capture.boards, drift=not_independently_measured, sat=0, dead=0 |
| `EXP-008_RUN-012` | G4 光学/刚体可观测性与STA | `episode_rigid_observability_and_sta` | `True` | **`A`** | drop=0.7554%, rigid_obs=100.00%, rigid_core_underdet=0.00s (none), rigid_aux_underdet=0.00s (none), spikes=0, sta_rigid=0.982mm, sta_pelvis=2.741mm, sta_limb=4.513mm |
| `EXP-008_RUN-012` | G5 四元数规范性 | `episode_skeleton` | `True` | **`S`** | max_norm_err=1.19e-07, flips=0 |
| `EXP-008_RUN-012` | G6 垂直动力学闭合 | `episode_stance_fz_gt_350n` | `True` | **`A`** | com_field_m [primary] steady=4.529% all=4.369% (n=403); root_proxy steady=4.80% all=4.70% |
| `EXP-008_RUN-012` | G7 非枢轴中支撑滑步 | `episode_non_pivot_mid_stance` | `True` | **`S`** | mean_slip=0.00598m/s |
| `EXP-008_RUN-012` | G8 足底防穿地 | `episode_feet_3d_plate_surfaces` | `True` | **`A`** | mean=0.000mm, p99=3.004mm (vs 3D plate surfaces + prep floor) |
| `EXP-008_RUN-012` | G9 SMPL 转换精度 | `required_modality:smpl` | `True` | **`A`** | mpmpe=10.12mm, flex_diff=2.86mm, betas_frozen=True |
| `EXP-008_RUN-012` | G10 关节限位与SPARC平滑度 | `episode_sparc_and_smpl_joints22` | `True` | **`S`** | knee_limit_viol=0.000%, sparc_swing=-1.716 (n=4), sparc_com_5s=-2.265 |

## 5. 动捕鬼点/跳变清理记录（`marker-despike-v1`）

- **处理顺序**：在完成 LRDT 坐标系对齐之后、写出主表/SMPL/C3D 之前执行；QC 使用清理后的 marker 流重新计算光学门禁。
- **检测规则**：每个 marker 的逐帧速度阈值 = `max(3.0 m/s, 2.0 × 该 marker 的 p99.5 连续有效速度)`；同一帧两个 marker 同时超阈且互相交换位置（交叉位移 ≤ 0.02 m）判为标签互换。
- **修复规则**：标签互换区间交换两个 marker 的观测位置与 `markers_valid`（不估算、不插值）；未成对的单点/短平台鬼点置为 `markers_valid=false`，位置使用无效哨兵，不插值。
- **本组结果**：检测到 **0** 个事件；剔除鬼点 **0** 个 marker 样本，恢复标签互换 **0** 个 marker 样本；清理后阈值事件 **0** 个，复核结果 `True`。
- **有效性变化**：原有效样本 `40988` → 清理后 `40988`；清理后 QC Gate4 的 raw spike 计数为 `0`。
- **可追溯性**：原始 LRDT `processed/` 与原始 aligned `mocap_100hz.npz` 保持不变；清理后缓存在 `mocap_100hz_clean.npz`，完整逐样本记录在本组 `meta/marker_despike.json`。
