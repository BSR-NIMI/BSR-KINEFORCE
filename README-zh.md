<p align="center">
  <a href="https://kineforce.bsr-robotics.com">
    <img src="assets/bsr-logo.png" alt="BSR 佰赛睿" width="620">
  </a>
  <br>
  <a href="https://kineforce.bsr-robotics.com"><b>公司主页：https://kineforce.bsr-robotics.com</b></a>
</p>

<h1 align="center">BSR-KINEFORCE：基于物理真值的多模态运动数据集</h1>

<p align="center" style="font-size: 1.38em; line-height: 1.65; margin: 14px 0 18px 0;">
  BSR-KINEFORCE 提供严格时间同步的 100 Hz 光学动捕、1000 Hz 六维地面反作用力与力矩、兼容 AMASS 的 SMPL 运动学参数、Type-2 C3D 生物力学数据以及经过隐私保护处理的参考 RGB 视频，覆盖平地与三维倾斜复杂地形，支持具身机器人训练与评测以及生物力学分析。
</p>

<p align="center">
  🌐 <b>语言 / Language</b>: <a href="https://huggingface.co/datasets/BSR-NIMI/BSR-KINEFORCE">English (README.md)</a> &nbsp;|&nbsp; <b>简体中文</b>
</p>

---

## 概览

- **模态与范围**：LeRobot v3.0 风格、AMASS 与 C3D 多模态联合数据集，当前包含受试者 **P001** 的 **15 个动作组 / 58 条同步试次**，覆盖平地全向移动（**`C1_locomotion/`**，6 组 / 19 条）与三维倾斜复杂地形通行（**`C4_terrain/`**，9 组 / 39 条，包含 **M 型**、**V 型** 与 **A 型** 地形阵列）——合计 **218,748 个 100 Hz 数据帧**（**36.46 分钟**，**109,374 帧 50 Hz SMPL**，**2,710 个完整步 / 2,526 个受力有效步**，受试者 75 kg / 183 cm）。全部 58 条上线试次均达到 **B 级及以上**（**S=5、A=25、B=28、C=0、Reject=0**）。
- **坐标系与采样率**：采用右手 **FLU** 世界坐标系（+X 向前、+Y 向左、+Z 向上，LRDT v1.4 原生场地坐标系），国际单位制（m、N、N·m）。光学动捕与 60 根骨架为 **100 Hz**，地形自适应贴地 SMPL 为 **50 Hz**（严格 2:1 帧对齐），净合力、逐脚六维力/力矩与多板 Type-2 C3D 为 **1000 Hz**（平地 40/39 板、M 地形 18 板、V/A 地形 17 块在位活跃力板），头部脱敏参考 RGB 视频为 **30 fps**。
- **缺失与质量保障**：动捕遮挡、未知接触状态与极少量 1000 Hz 硬件缺测样本均通过掩码或可空字段如实保留（不补 0、不插值）；多脚共板受力不做人工分摊。每个动作包内随附中英文质量报告（`QC_REPORT.md` / `QC_REPORT-zh.md`）及机读报告（`meta/qc_report.json`），覆盖 10 项定量门禁，含面向非插值数据的 **6-DOF 刚体可观测性（G4）** 与三维倾斜板面真实防穿地检测（G8）。

## 多地形三维透视与验真预览（F / M / V / A）

<div align="center">
  <img src="assets/C1_walk_normal_verification_keyframes.png" alt="P001_F_Walk-normal 验真关键帧" width="100%">
  <br><sub>验真关键帧（P001_F_Walk-normal）：50 点 marker、拟合 SMPL、力板阵列布局、足底地反力与同步力/误差曲线。</sub>
  <br><br>
  <img src="assets/multi_terrain_perspective_grf_preview.gif" alt="全地形（F/M/V/A）同步三维 Perspective View 与实时地反力预览" width="100%">
  <br><sub>全地形同步三维 Perspective View（平地 F、M 地形、V 地形、A 地形）：50 点 marker、拟合 SMPL、三维倾斜力板阵列与逐脚实时 GRF 力矢量。</sub>
</div>

全部 15 个动作组（含 M / V / A 三维倾斜地形阵列）的高分辨率验真关键帧与同步三维动图均保存在各动作组目录的 `assets/` 子目录下。

## 1. 仓库目录结构

```text
BSR-KINEFORCE/
├── README.md                                  # 英文数据集说明
├── README-zh.md                               # 本中文数据集说明
├── RELEASE_NOTES.md                           # 发布说明与版本变更记录
├── LICENSE                                    # 分层许可说明（CC BY-NC 4.0）
├── RELEASE_MANIFEST.json                      # 逐文件 SHA-256 清单
├── meta/
│   ├── kineforce_metadata.parquet             # 58 条试次全局索引与质检汇总表（Dataset Viewer）
│   ├── lrdt_provenance.json                   # 逐试次 LRDT v1.4 溯源哈希与采集规格
│   └── lrdt_semantic_audit.json               # 15/15 动作组全量语义审计报告
├── assets/
│   ├── bsr-logo.png
│   ├── C1_walk_normal_verification_keyframes.png
│   └── multi_terrain_perspective_grf_preview.gif
├── C1_locomotion/                             # 6 组 / 19 条试次（平地 F）
│   ├── P001_F_Turn-in-place/                  # 1 条
│   ├── P001_F_Walk-backward/                  # 1 条
│   ├── P001_F_Walk-fast/                      # 5 条
│   ├── P001_F_Walk-normal/                    # 5 条
│   ├── P001_F_Walk-sideways/                  # 1 条
│   └── P001_F_Walk-slow/                      # 6 条
└── C4_terrain/                                # 9 组 / 39 条试次（M / V / A 复杂地形）
    ├── P001_M_Walk-slow/                      # 5 条（18 板 M 地形）
    ├── P001_M_Walk-normal/                    # 5 条
    ├── P001_M_Walk-fast/                      # 4 条
    ├── P001_V_Walk-slow/                      # 4 条（17 板 V 地形）
    ├── P001_V_Walk-normal/                    # 6 条
    ├── P001_V_Walk-fast/                      # 4 条
    ├── P001_A_Walk-slow/                      # 1 条（17 板 A 地形，纯板上段裁剪）
    ├── P001_A_Walk-normal/                    # 5 条
    └── P001_A_Walk-fast/                      # 5 条
        ├── QC_REPORT.md                       # 该动作组质量报告（英文）
        ├── QC_REPORT-zh.md                    # 该动作组质量报告（中文）
        ├── meta/
        │   ├── info.json                      # 规格、三维力板布局、相机同步
        │   ├── stats.json                     # 通道均值/标准差/最值（50点 + GRF + SMPL）
        │   ├── episodes.parquet               # 试次索引、动作、质量等级、受试者信息
        │   ├── foot_steps.parquet             # 毫秒级整步边界与冲量
        │   ├── lrdt_auto_labels.parquet       # 只读 LRDT 自动标签
        │   ├── tasks.parquet
        │   ├── subtasks.parquet               # 预留空表（语义分段已屏蔽）
        │   └── qc_report.json                 # 10 项门禁机读报告
        ├── data_raw_50pt/chunk-000/file-XXX.parquet
        ├── data_c3d/P001_<Cat>_<Terrain>_<Action>_<RunID>_0kg_<YYYYMMDD>.c3d
        ├── data_smpl/chunk-000/file-XXX.parquet
        ├── data_smpl/amass_npz/P001_<Cat>_<Terrain>_<Action>_<RunID>_0kg_<YYYYMMDD>.npz
        ├── videos/observation.images.ref_cam/chunk-000/file-XXX.mp4
        └── assets/                            # 验真关键帧 PNG 与三维预览 GIF
```

### 动作大类规划（C1–C6）

| 类别目录 | 动作大类 | 代表性采集场景 | 当前状态 |
| :--- | :--- | :--- | :-: |
| `C1_locomotion/` | 基础全向移动 | 慢/常/快走、倒走、侧移、原地转向、双脚站立 | **已包含（6 组 / 19 条）** |
| `C2_transition/` | 姿态过渡与平衡 | 移动过渡、深蹲、单脚平衡、坐站起步 | 后续补充 |
| `C3_agility/` | 动态与敏捷步态 | 慢跑/快跑、急停急转、双脚/单脚跳、跨步越障 | 后续补充 |
| `C4_terrain/` | 复杂地形通行 | **M / V / A** 三维倾斜地形阵列、斜坡、楼梯、不平地面 | **已包含（9 组 / 39 条）** |
| `C5_perturbation/` | 外力抗扰恢复 | 站立与行走状态下的多方向推搡扰动与跨步平衡恢复 | 后续补充 |
| `C6_loco_manipulation/` | 移动操作与负重 | 双手抱箱行走、单手负重、推拉外物、行走伴随上肢操作 | 后续补充 |

### 受试者与地形目录命名规范（`<受试者编号>_<地形简称>_<动作>`）

| 地形简称 | 地形含义 | 目录示例 |
| :--- | :--- | :--- |
| `F` | 平地（`flat`） | `C1_locomotion/P001_F_Walk-normal/` |
| `M` | M 型三维倾斜地形（`M`） | `C4_terrain/P001_M_Walk-normal/` |
| `V` | V 型三维倾斜地形（`V`） | `C4_terrain/P001_V_Walk-normal/` |
| `A` | A 型三维倾斜地形（`A`） | `C4_terrain/P001_A_Walk-normal/` |
| `SL` | 斜坡（`slope`） | `C4_terrain/P001_SL_Walk-up/` |
| `ST` | 楼梯（`stairs`） | `C4_terrain/P001_ST_Ascend/` |
| `U` | 不平整地面（`uneven`） | `C4_terrain/P001_U_Walk-normal/` |

## 2. 数据集总览与 QC 状态（15 组 · 58 条试次 · 100% B 级及以上）

| 动作组 | 地形 | 试次数 | 100 Hz 帧数 | 完整步 / 受力有效步 | QC 等级分布 | 中位稳态闭合（根 / 全身 CoM） | 中位 SMPL MPMPE | 中位中支撑滑步 | 最低刚体可观测率 |
|---|:-:|---:|---:|---:|:-:|---:|---:|---:|---:|
| [P001_F_Walk-slow](C1_locomotion/P001_F_Walk-slow/) | F | 6 | 35,864 | 382 / 368 (96.3%) | [3A 3B](C1_locomotion/P001_F_Walk-slow/QC_REPORT-zh.md) | 2.73% / **2.62%** | 9.07 mm | 0.0040 m/s | 100.0% |
| [P001_F_Walk-normal](C1_locomotion/P001_F_Walk-normal/) | F | 5 | 33,002 | 439 / 421 (95.9%) | [1S 3A 1B](C1_locomotion/P001_F_Walk-normal/QC_REPORT-zh.md) | 3.79% / **3.40%** | 9.14 mm | 0.0074 m/s | 100.0% |
| [P001_F_Walk-fast](C1_locomotion/P001_F_Walk-fast/) | F | 5 | 33,230 | 515 / 495 (96.1%) | [1S 2A 2B](C1_locomotion/P001_F_Walk-fast/QC_REPORT-zh.md) | 4.89% / **4.15%** | 9.15 mm | 0.0157 m/s | 100.0% |
| [P001_F_Walk-backward](C1_locomotion/P001_F_Walk-backward/) | F | 1 | 30,488 | 458 / 452 (98.7%) | [1S](C1_locomotion/P001_F_Walk-backward/QC_REPORT-zh.md) | 3.27% / **2.86%** | 9.79 mm | 0.0116 m/s | 100.0% |
| [P001_F_Walk-sideways](C1_locomotion/P001_F_Walk-sideways/) | F | 1 | 30,008 | 475 / 475 (100.0%) | [1S](C1_locomotion/P001_F_Walk-sideways/QC_REPORT-zh.md) | 2.75% / **2.73%** | 9.38 mm | 0.0040 m/s | 100.0% |
| [P001_F_Turn-in-place](C1_locomotion/P001_F_Turn-in-place/) | F | 1 | 30,068 | 240 / 114 (47.5%) | [1S](C1_locomotion/P001_F_Turn-in-place/QC_REPORT-zh.md) | 2.06% / **1.95%** | 9.63 mm | 0.0012 m/s | 100.0% |
| [P001_M_Walk-slow](C4_terrain/P001_M_Walk-slow/) | M | 5 | 5,308 | 30 / 30 (100.0%) | [5A](C4_terrain/P001_M_Walk-slow/QC_REPORT-zh.md) | 2.79% / **2.76%** | 9.62 mm | 0.0050 m/s | 100.0% |
| [P001_M_Walk-normal](C4_terrain/P001_M_Walk-normal/) | M | 5 | 4,094 | 30 / 30 (100.0%) | [5A](C4_terrain/P001_M_Walk-normal/QC_REPORT-zh.md) | 4.80% / **4.13%** | 10.12 mm | 0.0060 m/s | 100.0% |
| [P001_M_Walk-fast](C4_terrain/P001_M_Walk-fast/) | M | 4 | 2,534 | 24 / 24 (100.0%) | [4B](C4_terrain/P001_M_Walk-fast/QC_REPORT-zh.md) | 7.44% / **5.74%** | 10.31 mm | 0.0223 m/s | 100.0% |
| [P001_V_Walk-slow](C4_terrain/P001_V_Walk-slow/) | V | 4 | 3,852 | 24 / 24 (100.0%) | [2A 2B](C4_terrain/P001_V_Walk-slow/QC_REPORT-zh.md) | 4.71% / **4.43%** | 12.02 mm | 0.0055 m/s | 100.0% |
| [P001_V_Walk-normal](C4_terrain/P001_V_Walk-normal/) | V | 6 | 4,506 | 30 / 30 (100.0%) | [5A 1B](C4_terrain/P001_V_Walk-normal/QC_REPORT-zh.md) | 3.99% / **3.69%** | 11.30 mm | 0.0128 m/s | 99.59% |
| [P001_V_Walk-fast](C4_terrain/P001_V_Walk-fast/) | V | 4 | 2,438 | 16 / 16 (100.0%) | [4B](C4_terrain/P001_V_Walk-fast/QC_REPORT-zh.md) | 6.89% / **6.79%** | 12.17 mm | 0.0221 m/s | 97.53% |
| [P001_A_Walk-slow](C4_terrain/P001_A_Walk-slow/) | A | 1 | 600 | 6 / 6 (100.0%) | [1B](C4_terrain/P001_A_Walk-slow/QC_REPORT-zh.md) | 4.32% / **4.19%** | 12.38 mm | 0.0085 m/s | 100.0% |
| [P001_A_Walk-normal](C4_terrain/P001_A_Walk-normal/) | A | 5 | 1,782 | 25 / 25 (100.0%) | [5B](C4_terrain/P001_A_Walk-normal/QC_REPORT-zh.md) | 4.68% / **4.14%** | 12.63 mm | 0.0112 m/s | 100.0% |
| [P001_A_Walk-fast](C4_terrain/P001_A_Walk-fast/) | A | 5 | 974 | 16 / 16 (100.0%) | [5B](C4_terrain/P001_A_Walk-fast/QC_REPORT-zh.md) | 3.49% / **4.64%** | 14.00 mm | 0.0248 m/s | 100.0% |

- **全库合计**：**58 条试次**，**218,748 帧 @100 Hz**（**36.46 分钟**），**109,374 帧 50 Hz SMPL**，**2,710 个完整步 / 2,526 个受力有效步**，受试者 P001（75 kg，183 cm）。
- **质检分布**：**S=5、A=25、B=28、C=0、Reject=0**（**100% B 级及以上**；**30/58 条 S/A 完整入训资格**）。全部 15 个动作组通过 `verify_dataset.py`、`audit_lrdt_dataset.py` 与 `same_subject_betas_frozen = true` 校验；全部 39 条 `C4_terrain` SMPL 已按实测 `19.0 mm` 鞋底厚（`180.0 - 178.1 cm`）执行三维斜板贴地对齐，支撑期光脚脚底距斜板表面中位 **`0.64–0.97 mm`**（G8 防穿地 **58/58 全部 S 级**）。
- **A 型地形纯板上裁剪**：由于 A 型拱台外侧预备区存在光学相机遮挡，`C4_terrain/P001_A_*` 严格按有效受力板上段（`Fz >= 20 N`，`pad = 0.0 s`）裁剪，全部 11 条上线试次 6-DOF 刚体可观测率均达 `100.0%`（核心节段失锁 `0.00 s`）。
- **训练筛选建议**：可通过根目录 `meta/kineforce_metadata.parquet` 或各组 `meta/episodes.parquet` 中的 `l4_qc_grade_episode`、`l4_train_eligible_full`、`l4_clean_window5s_ratio_pct` 筛选严格 S/A 整段或清洁滑窗。

## 3. 数据合同与字段语义

- **采样与模态**：50 点光学动捕与 60 根骨架为 **100 Hz**；地形自适应贴地 SMPL 为 **50 Hz**（严格 2:1 帧对齐）；地面净反力（`observation.ft_total_grf_1000hz`）与逐脚六维力/力矩（`observation.ft_{left,right}_1000hz` 及 100 Hz `observation.ft_{left,right}`）为 **1000 Hz**；Type-2 C3D 含 100 Hz marker 与 **1000 Hz** 测力台通道（平地 40/39 板、M 地形 18 板、V/A 地形 17 块活跃力板）；头部脱敏参考 RGB 视频为 **30 fps**。
- **坐标与单位**：右手 **FLU** 世界坐标系（+X 向前、+Y 向左、+Z 向上，LRDT v1.4 原生场地坐标系），国际单位制（m、N、N·m）。骨架四元数为 XYZW 父级相对 local 四元数，`Hips` 携带全局 FLU 根朝向。
- **三维倾斜地形几何（`lrdt-layout-v2`）**：各动作组 `meta/info.json`（`force_plate_layout`）完整保存逐块力板的三维位姿（`local_to_world_plates`、`plate_size_m`）及引桥/预备区平面多边形（`preparation_areas_flu_m`）。SMPL 贴地防穿地优化与 G8 地面穿透质检均基于真实倾斜板面与预备区平面计算有符号法向/垂向高度。
- **原生 1000 Hz 逐脚六维力与毫秒级整步边界（`lrdt-processed-v1.4`）**：主表 `observation.ft_{left,right}_1000hz`（可空 `float32[60]`）保留原生 1000 Hz 逐脚六维力及逐样本 `_valid`、`_state`（`0=无记录, 1=有效, 2=部分独占板诊断小计/无效, 3=缺失/无效`）、`_valid_count`、`l1.step_id_*_1000hz`、`l1.edge_sample_*_1000hz`、`l1.step_complete_*`、`l1.friction_margin_*_pct` 与 `source_lrdt_frame_idx`；整步汇总存于 `meta/foot_steps.parquet`。
- **6-DOF 刚体可观测性（门禁 G4，非插值光学规范）**：因光学动捕严格不做插值，G4 按 11 个人体刚体簇（核心节段：骨盆/胸廓/左右足 ≥ 3 点、左右大腿/小腿 ≥ 2 点；辅助节段：头部/左右臂 ≥ 3 点）评估连续 6-DOF 姿态可解性，输出 `l4_rigid_observable_pct`、`l4_rigid_underdet_core_s`、`l4_rigid_underdet_aux_s` 与 `l4_rigid_worst_segment`。
- **可空字段与缺测语义**：`l1.in_stance_{left,right}`、`l1.contact_mode`、`l1.gait_state_{left,right}`、`l1.friction_util_{left,right}`、`l1.slip_flag_{left,right}`、`l1.impact_flag_{left,right}` 与单脚 CoP 在未知接触时存为 `null`；缺测 marker（`observation.markers_valid=false`）、无效骨架与缺测 1000 Hz 力学样本均显式标掩码。
- **语义分段与过渡态标签（已屏蔽）**：默认关闭细粒度运动语义分段（`l2_num_subtasks = 0`，`l2_labeling_method = "disabled"`），`meta/subtasks.parquet` 为 0 行空表结构占位；物理速度 `l2.cmd_root_vel` 与试次级动作标签完整保留。
- **SMPL（50 Hz）与 AMASS NPZ**：遵循跨场次生物力学标定规范——同一受试者在同一动作组内锁定体型参数 `betas`（`same_subject_betas_frozen = true`），并按采集场次标定 50 点皮肤贴点偏移与鞋底厚地面贴齐量（100 Hz 原始主表与 C3D 保留穿鞋真实实验室坐标不变）。

## 4. Python 快速加载示例

```bash
pip install numpy pyarrow pandas ezc3d "imageio[ffmpeg]"
```

### A. 通过根目录索引浏览全部 58 条试次

```python
import pyarrow.parquet as pq

meta = pq.read_table("meta/kineforce_metadata.parquet").to_pandas()
print(meta[["episode_index", "category", "terrain_code", "action_label", "qc_grade", "duration_s", "smpl_mpmpe_mm"]])
```

### B. 加载 100 Hz 50 点动捕 + 1000 Hz 净合力（平地或三维地形）

```python
import numpy as np
import pyarrow.parquet as pq

tbl = pq.read_table("C4_terrain/P001_M_Walk-normal/data_raw_50pt/chunk-000/file-000.parquet")
df = tbl.to_pandas()
grf_1000hz = tbl["observation.ft_total_grf_1000hz"].combine_chunks().values.to_numpy(zero_copy_only=False).reshape(-1, 3)
grf_1000hz_valid = np.asarray(tbl["observation.ft_total_grf_1000hz_valid"].to_pylist(), dtype=bool).reshape(-1)
```

### C. 加载 SMPL 50 Hz Parquet 与 AMASS `.npz`

```python
import numpy as np
import pyarrow.parquet as pq

smpl = pq.read_table("C4_terrain/P001_M_Walk-normal/data_smpl/chunk-000/file-000.parquet").to_pandas()
amass = np.load("C4_terrain/P001_M_Walk-normal/data_smpl/amass_npz/P001_C4_M_Walk-normal_EXP008_RUN001_0kg_20261230.npz")
trans, poses, betas = amass["trans"], amass["poses"], amass["betas"]
```

### D. 加载完整 1000 Hz Type-2 C3D 与同步参考视频

```python
import ezc3d, imageio.v3 as iio

c3d = ezc3d.c3d("C4_terrain/P001_M_Walk-normal/data_c3d/P001_C4_M_Walk-normal_EXP008_RUN001_0kg_20261230.c3d", extract_forceplat_data=True)
frame0 = iio.imread("C4_terrain/P001_M_Walk-normal/videos/observation.images.ref_cam/chunk-000/file-000.mp4", index=0)
```

## 5. 各动作组质量报告

- **`C1_locomotion/`（平地全向移动）：**
  - [P001_F_Walk-slow](C1_locomotion/P001_F_Walk-slow/QC_REPORT-zh.md)（[EN](C1_locomotion/P001_F_Walk-slow/QC_REPORT.md)） · [P001_F_Walk-normal](C1_locomotion/P001_F_Walk-normal/QC_REPORT-zh.md)（[EN](C1_locomotion/P001_F_Walk-normal/QC_REPORT.md)） · [P001_F_Walk-fast](C1_locomotion/P001_F_Walk-fast/QC_REPORT-zh.md)（[EN](C1_locomotion/P001_F_Walk-fast/QC_REPORT.md)）
  - [P001_F_Walk-backward](C1_locomotion/P001_F_Walk-backward/QC_REPORT-zh.md)（[EN](C1_locomotion/P001_F_Walk-backward/QC_REPORT.md)） · [P001_F_Walk-sideways](C1_locomotion/P001_F_Walk-sideways/QC_REPORT-zh.md)（[EN](C1_locomotion/P001_F_Walk-sideways/QC_REPORT.md)） · [P001_F_Turn-in-place](C1_locomotion/P001_F_Turn-in-place/QC_REPORT-zh.md)（[EN](C1_locomotion/P001_F_Turn-in-place/QC_REPORT.md)）
- **`C4_terrain/`（复杂三维倾斜地形）：**
  - **M 地形：** [P001_M_Walk-slow](C4_terrain/P001_M_Walk-slow/QC_REPORT-zh.md)（[EN](C4_terrain/P001_M_Walk-slow/QC_REPORT.md)） · [P001_M_Walk-normal](C4_terrain/P001_M_Walk-normal/QC_REPORT-zh.md)（[EN](C4_terrain/P001_M_Walk-normal/QC_REPORT.md)） · [P001_M_Walk-fast](C4_terrain/P001_M_Walk-fast/QC_REPORT-zh.md)（[EN](C4_terrain/P001_M_Walk-fast/QC_REPORT.md)）
  - **V 地形：** [P001_V_Walk-slow](C4_terrain/P001_V_Walk-slow/QC_REPORT-zh.md)（[EN](C4_terrain/P001_V_Walk-slow/QC_REPORT.md)） · [P001_V_Walk-normal](C4_terrain/P001_V_Walk-normal/QC_REPORT-zh.md)（[EN](C4_terrain/P001_V_Walk-normal/QC_REPORT.md)） · [P001_V_Walk-fast](C4_terrain/P001_V_Walk-fast/QC_REPORT-zh.md)（[EN](C4_terrain/P001_V_Walk-fast/QC_REPORT.md)）
  - **A 地形：** [P001_A_Walk-slow](C4_terrain/P001_A_Walk-slow/QC_REPORT-zh.md)（[EN](C4_terrain/P001_A_Walk-slow/QC_REPORT.md)） · [P001_A_Walk-normal](C4_terrain/P001_A_Walk-normal/QC_REPORT-zh.md)（[EN](C4_terrain/P001_A_Walk-normal/QC_REPORT.md)） · [P001_A_Walk-fast](C4_terrain/P001_A_Walk-fast/QC_REPORT-zh.md)（[EN](C4_terrain/P001_A_Walk-fast/QC_REPORT.md)）

## 6. 分层开源协议与合规说明

- **版权归属**：© 2026 **南京佰赛睿智能科技有限公司**（BSR Intelligence Technology Company, Ltd.）。
- **协议**：**CC BY-NC 4.0**（根目录提供 `LICENSE` 文件）；商用授权与隐私/撤回联系：[contact@bsr-robotics.com](mailto:contact@bsr-robotics.com)。
- **合规使用**：严禁尝试对受试者进行任何形式的身份重识别。

| 资产目录 | 开源协议 | 说明 |
|---|---|---|
| **data_raw_50pt/**、**data_c3d/**、**videos/**、meta/、assets/、QC_REPORT.md、QC_REPORT-zh.md | **CC BY-NC 4.0**（不加 SA、不加 ND） | 学术与非商业研究友好；商业用途须另行取得书面授权 |
| **data_smpl/**（拟合 SMPL `.npz` 与 Parquet） | **CC BY-NC 4.0 + SMPL / Meshcapade 协议边界** | 仅限非商业研究；**仓库内严格零 `.pkl` 模型权重** |
| **scripts/**（代码仓库独立归档） | **Apache-2.0** | 数据处理、导出与校验工具链 |

### 引用格式（BibTeX）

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

## 7. 鸣谢

衷心感谢 **[FZMotion](https://ymate3d.com/)**（光学动捕系统）与 **[NBIT FP](http://www.nbit6d.com/)**（六维测力台阵列）在多模态同步数据采集过程中提供的硬件与技术支持。

## 8. SMPL 与 AMASS 合规声明

本数据集中的 SMPL 运动学数据严格遵循 **AMASS** 开源分发规范及上游 **SMPL / Meshcapade** 官方许可协议：

- **严格零 `.pkl` 权重分发**：`data_smpl/` 仅分发拟合后的参数向量（`trans`、`poses`、`betas`、`joints_22`），绝不包含任何官方 SMPL / SMPL-H / SMPL-X 的 `.pkl` 模型权重或模板网格资产。
- **官方模型独立获取**：使用者如需运行前向蒙皮或三维网格重建，须自行前往 **[SMPL 官方网站](https://smpl.is.tue.mpg.de/)** 或 **[AMASS 官方站点](https://amass.is.tue.mpg.de/)** 注册申请并遵守其许可条款。
- **非商业研究限定**：`data_smpl/` 仅限非商业学术与科研用途，须同时遵守 CC BY-NC 4.0 与 SMPL / AMASS / Meshcapade 协议边界。
