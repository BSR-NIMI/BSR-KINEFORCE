<p align="center">
  <a href="https://kineforce.bsr-robotics.com">
    <img src="assets/bsr-logo.png" alt="BSR 佰赛睿" width="620">
  </a>
  <br>
  <a href="https://kineforce.bsr-robotics.com"><b>公司主页：https://kineforce.bsr-robotics.com</b></a>
</p>

<h1 align="center">BSR-KINEFORCE：基于物理真值的多模态运动数据集</h1>

<p align="center" style="font-size: 1.38em; line-height: 1.65; margin: 14px 0 18px 0;">
  BSR-KINEFORCE 提供严格时间同步的 100 Hz 光学动捕、1000 Hz 六维地面反作用力与力矩、兼容 AMASS 的 SMPL 运动学参数、Type-2 C3D 生物力学数据以及经过隐私保护处理的参考 RGB 视频，支持具身机器人训练与评测以及生物力学分析。
</p>

<p align="center">
  🌐 <b>语言 / Language</b>: <a href="https://huggingface.co/datasets/BSR-NIMI/BSR-KINEFORCE">English (README.md)</a> &nbsp;|&nbsp; <b>简体中文</b>
</p>

---

## 概览

- **模态与范围**：LeRobot v3.0 风格、AMASS 与 C3D 多模态联合数据集，包含受试者 S01 的 6 个同步行走动作（50 点光学动捕、60 根骨架、拟合 SMPL、六维地反力与头部脱敏参考 RGB 视频）——合计 **181,314 个 100 Hz 数据帧**（**30.21 分钟**，受试者 75 kg / 183 cm）。当前涵盖 C1_locomotion 动作分类，后续动作与分类沿用同一目录结构，每个动作数据包内附独立的质量报告（另有英文版 README.md）。
- **坐标系与采样率**：采用右手 **FLU** 世界坐标系（+X 向前/北、+Y 向左/西、+Z 向上），国际单位制（m、N、N·m）。光学动捕与骨架采样率为 **100 Hz**，SMPL 为 **50 Hz**（严格 2:1 帧对齐），净合力、逐脚六维力/力矩与 40 板 Type-2 C3D 模拟通道为 **1000 Hz**，参考视频为 **30 fps**。
- **缺失与质量保障**：动捕遮挡、未知接触状态与极少量 1000 Hz 硬件缺测样本均通过掩码或可空字段如实保留（不补 0、不插值）；多脚共板受力不做人工分摊。每个动作包内均随附可读版与机读版质量报告，覆盖 10 项定量物理与几何门禁。

## 步行示例预览（S01_walk_normal）

<div align="center">
  <img src="assets/C1_walk_normal_verification_keyframes.png" alt="S01_walk_normal 验真关键帧" width="100%">
  <br><sub>验真关键帧：50 点 marker、拟合 SMPL、40 块力板布局、足底地反力与同步力/误差曲线。</sub>
  <br><br>
  <img src="assets/C1_walk_normal_smpl_50pt_grf_preview.gif" alt="S01_walk_normal 同步 SMPL、marker 与地反力预览" width="100%">
  <br><sub>同步三维预览：50 点 marker、拟合 SMPL 与 40 块力板 GRF 箭头。</sub>
</div>

这里选用走路动作 S01_walk_normal 的示例图，存放在数据集根目录的 assets/ 子目录中供 README 展示；数据集根目录本身不放图片文件。各动作的高分辨率验真素材保留在对应动作目录的 assets/ 子目录下。

## 1. 仓库目录结构

```text
BSR-KINEFORCE/
├── README.md                                  # 英文数据集说明
├── README-zh.md                               # 本中文数据集说明
├── RELEASE_NOTES.md                           # 发布说明与数据范围声明
├── LICENSE                                    # 分层许可说明（CC BY-NC 4.0）
├── RELEASE_MANIFEST.json                      # 逐文件 SHA-256 清单
├── meta/
│   └── kineforce_metadata.parquet             # 试次级全局索引与质检汇总表（Dataset Viewer）
├── assets/
│   ├── bsr-logo.png                           # 上方展示的 BSR 佰赛睿 logo
│   ├── C1_walk_normal_verification_keyframes.png  # 去除多余空白的步行预览（验真关键帧）
│   └── C1_walk_normal_smpl_50pt_grf_preview.gif   # 去除多余空白的步行预览（同步三维动图）
└── C1_locomotion/
    ├── S01_turn_in_place/
    ├── S01_walk_backward/
    ├── S01_walk_fast/
    ├── S01_walk_normal/
    ├── S01_walk_sideways/
    └── S01_walk_slow/
        ├── QC_REPORT.md                       # 该动作的质量报告（英文版）
        ├── QC_REPORT-zh.md                    # 该动作的质量报告（中文版）
        ├── meta/
        │   ├── info.json                      # 全局规格、40 板布局、字段定义
        │   ├── stats.json                     # 通道均值/标准差/最值（50点 + GRF + SMPL）
        │   ├── episodes.parquet               # 试次索引、动作、质量等级、受试者信息
        │   ├── tasks.parquet
        │   ├── subtasks.parquet                     # 细粒度直行/转弯分段、方向、转角与语义描述
        │   └── qc_report.json                 # 该动作的质量报告（机读版）
        ├── data_raw_50pt/chunk-000/file-000.parquet
        ├── data_c3d/S01_C1_<action>_RUNxxx_0kg_20261216.c3d
        ├── data_smpl/chunk-000/file-000.parquet
        ├── data_smpl/amass_npz/S01_C1_<action>_RUNxxx_0kg_20261216.npz
        ├── videos/observation.images.ref_cam/chunk-000/file-000.mp4
        └── assets/                            # 验真关键帧与同步预览 GIF
```

六个动作目录结构一致；每个动作目录包含完整的一套动作级质量报告：QC_REPORT.md、QC_REPORT-zh.md 与 meta/qc_report.json。本数据集卡面向通用使用场景，描述完整数据集合。

### 动作大类规划（C1–C6）

除当前已包含的平地全向移动（C1_locomotion/）外，本数据集面向人形全谱系运控规划了六大顶层动作分类；后续新采集的动作分类、动作子类与多受试者数据将沿用完全一致的目录结构、坐标系与多模态数据格式持续补充：

| 类别目录 | 动作大类 | 代表性采集场景 | 当前状态 |
| :--- | :--- | :--- | :-: |
| C1_locomotion/ | 基础全向移动 | 慢/常/快走、倒走、侧移、原地转向、绕行与启停变速 | **已包含（6 动作）** |
| C2_transition/ | 姿态过渡与平衡 | 站立与深蹲切换、坐站起步、单脚平衡、弯腰拾物、重心转移 | 后续补充 |
| C3_agility/ | 动态与敏捷步态 | 慢跑/快跑、急停急转、双脚/单脚跳、跨步越障 | 后续补充 |
| C4_terrain/ | 复杂地形通行 | 上/下斜坡、上/下楼梯、离散不平地面、硬地与软垫切换 | 后续补充 |
| C5_perturbation/ | 外力抗扰恢复 | 站立与行走状态下的多方向推搡扰动与跨步平衡恢复 | 后续补充 |
| C6_loco_manipulation/ | 移动操作与负重 | 双手抱箱行走、单手负重、推拉外物、行走伴随上肢操作 | 后续补充 |

## 2. 数据集总览与 QC 状态

| 动作 | 试次编号 | 100 Hz 帧数 | 完整步 / 受力有效步 | QC 等级 | 稳态闭合（根近似 / 全身 CoM） | SMPL MPMPE | 中支撑滑步 |
|---|---:|---:|---:|---:|---:|---:|---:|
| [walk_slow](C1_locomotion/S01_walk_slow/) | RUN-001 | 29,958 | 347 / 333 (96.0%) | [A](C1_locomotion/S01_walk_slow/QC_REPORT-zh.md) | 1.90% / **1.55%** | 8.99 mm | 0.0031 m/s |
| [walk_normal](C1_locomotion/S01_walk_normal/) | RUN-002 | 29,882 | 419 / 401 (95.7%) | [A](C1_locomotion/S01_walk_normal/QC_REPORT-zh.md) | 2.26% / **1.75%** | 9.50 mm | 0.0046 m/s |
| [walk_fast](C1_locomotion/S01_walk_fast/) | RUN-003 | 30,910 | 503 / 483 (96.0%) | [A](C1_locomotion/S01_walk_fast/QC_REPORT-zh.md) | 2.60% / **2.01%** | 9.97 mm | 0.0072 m/s |
| [walk_backward](C1_locomotion/S01_walk_backward/) | RUN-004 | 30,488 | 458 / 452 (98.7%) | [A](C1_locomotion/S01_walk_backward/QC_REPORT-zh.md) | 3.27% / **2.92%** | 9.79 mm | 0.0116 m/s |
| [walk_sideways](C1_locomotion/S01_walk_sideways/) | RUN-005 | 30,008 | 475 / 475 (100.0%) | [A](C1_locomotion/S01_walk_sideways/QC_REPORT-zh.md) | 2.76% / **2.73%** | 9.39 mm | 0.0040 m/s |
| [turn_in_place](C1_locomotion/S01_turn_in_place/) | RUN-006 | 30,068 | 240 / 114 (47.5%) | [B](C1_locomotion/S01_turn_in_place/QC_REPORT-zh.md) | 2.06% / **1.95%** | 9.63 mm | 0.0012 m/s |

- 合计 **181,314** 帧 @100 Hz，**30.21** 分钟，受试者 S01，质量 75 kg、身高 183 cm。
- QC 分布 **S=0，A=5，B=1，C=0，Reject=0**；完整 S/A 入训资格 **5/6**；5 秒清洁窗口平均比例 **96.94%**。
- 动捕瞬时鬼点跳变与双点标签互换已完成清理，未引入合成或插值 marker 位置，剔除样本通过 observation.markers_valid=false 明确标出；逐动作明细见 QC_REPORT-zh.md 第五节与 meta/marker_despike.json。
- turn_in_place 为 B：critical marker gap 0.25 s；其余 5 组均为 A 级（6 组 SMPL G8/G9 门禁全部 S 级）。
- B/C/Reject 是质量等级，不是许可状态。请使用各组 meta/episodes.parquet（l4_train_eligible_full、l4_clean_window5s_ratio_pct）与该组 QC_REPORT-zh.md 筛选完整试次或清洁滑窗。

## 3. 数据合同与字段语义

- **采样与模态**：50 点光学动捕与 60 根骨架运动学为 **100 Hz**；拟合 SMPL 参数为 **50 Hz**（严格 2:1 帧对齐）；地面净反力（observation.ft_total_grf_1000hz）与逐脚六维力/力矩（observation.ft_left_1000hz、observation.ft_right_1000hz 及 100 Hz observation.ft_left / ft_right）为 **1000 Hz**；Type-2 C3D 包含 100 Hz marker 与 **40 块测力台 × 1000 Hz** 通道；头部脱敏参考 RGB 视频为 **30 fps**。
- **坐标与单位**：采用右手 **FLU** 世界坐标系（+X 向前/北、+Y 向左/西、+Z 向上），国际单位制（m、N、N·m）。skeleton 四元数为 XYZW 父级相对 local 四元数，Hips 携带全局 RFU 根朝向。
- **原生 1000 Hz 逐脚六维力与毫秒级整步边界（`lrdt-processed-v1.2`）**：主表 `observation.ft_{left,right}_1000hz`（可空 `float32[60]`）原样保留 LRDT 1000 Hz 逐脚六维力，配套逐样本 `_valid`、四态 `_state`（`0=无记录, 1=有效, 2=部分独占板诊断小计/无效, 3=缺失/无效`）、`_valid_count`、`l1.step_id_*_1000hz`、`l1.edge_sample_*_1000hz`、`l1.step_complete_*`、`l1.friction_margin_*_pct` 与 `source_lrdt_frame_idx`。100 Hz `observation.ft_{left,right}` 仅对 `state==1` 有效样本求均值，严格隔离 `state==2` 残缺小计。整步汇总存于 `meta/foot_steps.parquet`，只读骨盆朝向/角速度/质心速度（`lrdt.pelvis_heading_deg`、`lrdt.pelvis_yaw_rate_deg_s`、`lrdt.com_vel_rfu`）与自动标签表 `meta/lrdt_auto_labels.parquet` 独立保留且不覆盖人工 L2 `subtasks.parquet`。
- **支撑状态、步段与受力有效性**：l1.in_stance_{left, right}、l1.contact_mode、l1.step_id_{left, right}、l1.plates_{left, right}、l1.attribution_{left, right}、l1.shared_{left, right}、l1.shared_plate_flag、l1.unknown_{left, right}、l1.foot_force_valid_{left, right} 与 l1.step_force_valid_{left, right} 定义了足底接触状态、力板归属与完整步受力有效资格。完整步单脚动力学分析使用 l1.step_force_valid_{left, right} 筛选，完整地面净反力使用 observation.ft_total_grf_1000hz。
- **逐脚力矩与压力中心（CoP）**：逐脚六维力通道汇总结算独占板地反力与力矩，力矩参考点为足部 midfoot 点。l1.support_cop_global_xy（配 l1.support_cop_valid）提供全局地面支撑压力中心，l1.cop_{left, right}_local_xy 与 l1.cop_{left, right}_global_xy 分别提供相对 midfoot 的局部偏移与全局 RFU XY 下的单脚 CoP。
- **可空字段与缺测语义**：l1.in_stance_{left, right}、l1.contact_mode（l1.contact_mode_valid=true 时为 0=腾空、1=左脚、2=右脚、3=双脚）、l1.gait_state_{left, right}、l1.friction_util_{left, right}、l1.slip_flag_{left, right}、l1.impact_flag_{left, right} 与单脚 CoP 均支持可空；接触或力板归属未知时存储为 null（同时 l1.in_stance_{left, right}_valid=false、l1.unknown_{left, right}=true）。光学缺测 marker（observation.markers_valid=false）、无效骨架（observation.bones_valid=false）与 1000 Hz 净合力缺测样本（observation.ft_total_grf_1000hz_valid=false）均由有效掩码显式标出（向量使用 0 哨兵，1000 Hz 净合力样本保留 null）。
- **C3D 测力台规格**：每份 C3D 文件提供 100 Hz 50 点轨迹与同步的 **40 块 Type-2 力台 × 1000 Hz** 校准波形，板面位于 z = 0 m，力矩以国际单位制表示并参考板面原点。
- **滑步指标定义**：取 z <= z_min(t) + 2.5 cm 范围内的足底接触点计算平均水平速度（l1.slip_flag_{left, right} 阈值 0.10 m/s；主质检统计非枢轴中支撑阶段 gait_state==3）。
- **子动作与转弯区间标注**：每个动作的 meta/subtasks.parquet 按 [start_frame, end_frame) 区间细粒度切分出稳定直行（walk_slow、walk_normal、walk_fast、walk_backward、walk_sideways）、定向转弯（walk_{slow, normal, fast, backward}_turn_{left, right}、turn_in_place_{left, right}）、静止停顿（stand_still）、测力台内步态启停过渡（若存在板内起止则基于 CoP APA、单足支撑切换与 85% 稳态步速自动界定 gait_initiation 与 gait_termination）以及板外过渡段（walk_transition_off_plate），并同步提供 turn_direction、turn_angle_deg、mean_forward_speed_mps、英文语义描述 description 及逐段 QC 等级。
- **SMPL（50 Hz）与 AMASS NPZ**：受试者 S01 的六个动作共享冻结一致的体型参数（betas）、50 点皮肤偏置及统一的鞋底厚地面贴齐扣除量（26.41 mm，使支撑中期光脚 SMPL 脚底稳定贴地 0.96–1.06 mm、穿地 P99 <= 2.02 mm，记录于 smpl_shoe_sole_offset_mm；100 Hz 原始主表 data_raw_50pt 与 C3D 保留穿鞋真实实验室坐标不变）。SMPL 第 i 帧严格对齐 100 Hz 主表第 2i 帧（记录于 source_main_frame_index），并在 50 Hz Parquet（可空字段）与 AMASS NPZ（定长数组配 in_stance_{left, right}_valid，未知 gait_state 使用 -1）中同步提供支撑、步段、共享/未知与受力有效性标记。

## 4. Python 快速加载示例

以下示例使用 C1_locomotion/S01_walk_normal 路径；其他动作替换目录名即可。

**格式与兼容性说明**：本数据集采用面向多模态生物力学扩展的 **LeRobot v3.0 风格分块 Parquet 布局**（包含 data_raw_50pt/、data_smpl/、data_c3d/、扁平 meta/episodes.parquet，以及保留未知/缺测语义的可空 Arrow 列）。未经适配转换前，**不承诺直接由官方 lerobot 的 LeRobotDataset 加载**；请直接使用下方实测可用的 pyarrow / numpy / ezc3d / imageio 示例。

**依赖安装**（读取 MP4 视频也可用 pyav 替代 ffmpeg；若仅用 pyarrow 读取可不装 pandas）：

```bash
pip install numpy pyarrow pandas ezc3d "imageio[ffmpeg]"
```

### A. 加载 100 Hz 50 点动捕 + 1000 Hz 总力（LeRobot v3.0 风格 Parquet）

```python
import numpy as np
import pyarrow.parquet as pq

tbl = pq.read_table("C1_locomotion/S01_walk_normal/data_raw_50pt/chunk-000/file-000.parquet")
df = tbl.to_pandas()
print(df[["episode_index", "frame_index", "timestamp", "l1.contact_mode", "l1.shared_plate_flag"]].head())

# 1000 Hz 净合力，展平：(29882, 10, 3) -> (298820, 3) N；NaN 表示缺失样本
grf_1000hz = tbl["observation.ft_total_grf_1000hz"].combine_chunks().values.to_numpy(zero_copy_only=False).reshape(-1, 3)
grf_1000hz_valid = np.asarray(tbl["observation.ft_total_grf_1000hz_valid"].to_pylist(), dtype=bool).reshape(-1)
```

### B. 加载 SMPL 通用格式（50 Hz，严格 2:1 对齐）

```python
import pyarrow.parquet as pq

tbl_smpl = pq.read_table("C1_locomotion/S01_walk_normal/data_smpl/chunk-000/file-000.parquet")
print(tbl_smpl.schema)

# 示例：筛选可用于完整步左脚受力分析的 50 Hz 行。
# unknown/shared 状态应保留检查，不能把 unknown 接触直接读成确定腾空。
smpl = tbl_smpl.to_pandas()
eligible_left = (~smpl["l1.unknown_left"]) & smpl["l1.step_force_valid_left"]
```

### C. 加载 AMASS 兼容 .npz

```python
import numpy as np

amass = np.load("C1_locomotion/S01_walk_normal/data_smpl/amass_npz/S01_C1_walk_normal_RUN002_0kg_20261216.npz")
trans = amass["trans"]       # (14941, 3) m，全局 RFU
poses = amass["poses"]       # (14941, 72) axis-angle
betas = amass["betas"]       # (10,) 冻结体型
ft_left = amass["ft_left"]   # (14941, 6) 独占板足力（共享帧可为部分值或 0）
```

### D. 加载完整 1000 Hz C3D（100 Hz 点 + 1000 Hz × 40 块 Type-2 力台）

```python
import ezc3d

c3d = ezc3d.c3d("C1_locomotion/S01_walk_normal/data_c3d/S01_C1_walk_normal_RUN002_0kg_20261216.c3d", extract_forceplat_data=True)
points_mm = c3d["data"]["points"]      # (4, 50, 29882) mm @ 100 Hz
platforms = c3d["data"]["platform"]    # 40 块 Type-2 力台 @ 1000 Hz
print(platforms[0]["force"].shape, platforms[0]["center_of_pressure"].shape)
```

全部 6 份 C3D 均由无损 `LRTSFP2` 原档解码并与 `processed/force_plates.parquet` 逐行核对导出，包含完整 40 板 × 1000 Hz 校准波形及确认精化后的 `foot_step` 整步事件（`EVENT` 组）。裁剪窗内极少量硬件缺测样本在对应模拟通道显式写 **`NaN`**（计数见 `LRDT:MISSING_ANALOG_CHANNELS`：RUN-004 共 2 样本 / 12 通道，RUN-006 共 391 样本 / 2,346 通道；RUN-001/002/003/005 为 0），不再以 0 掩盖缺测。

### E. 加载同步参考视频

```python
import imageio.v3 as iio

path = "C1_locomotion/S01_walk_normal/videos/observation.images.ref_cam/chunk-000/file-000.mp4"
meta = iio.immeta(path)
frame0 = iio.imread(path, index=0)
print(frame0.shape, meta)
```

## 5. 各动作质量报告

每个动作目录各自带一份质量报告：

- [S01_walk_slow/QC_REPORT-zh.md](C1_locomotion/S01_walk_slow/QC_REPORT-zh.md)（[English](C1_locomotion/S01_walk_slow/QC_REPORT.md)）
- [S01_walk_normal/QC_REPORT-zh.md](C1_locomotion/S01_walk_normal/QC_REPORT-zh.md)（[English](C1_locomotion/S01_walk_normal/QC_REPORT.md)）
- [S01_walk_fast/QC_REPORT-zh.md](C1_locomotion/S01_walk_fast/QC_REPORT-zh.md)（[English](C1_locomotion/S01_walk_fast/QC_REPORT.md)）
- [S01_walk_backward/QC_REPORT-zh.md](C1_locomotion/S01_walk_backward/QC_REPORT-zh.md)（[English](C1_locomotion/S01_walk_backward/QC_REPORT.md)）
- [S01_walk_sideways/QC_REPORT-zh.md](C1_locomotion/S01_walk_sideways/QC_REPORT-zh.md)（[English](C1_locomotion/S01_walk_sideways/QC_REPORT.md)）
- [S01_turn_in_place/QC_REPORT-zh.md](C1_locomotion/S01_turn_in_place/QC_REPORT-zh.md)（[English](C1_locomotion/S01_turn_in_place/QC_REPORT.md)）

报告包含 10 个定量质量门禁（工程红线、硬件同步、力板健康、光学可见/缺口与 STA 软组织抖动、四元数、垂直动力学闭合、非枢轴足底滑移、地面穿透、SMPL 精度、关节限位与 SPARC 平滑度；周期性 CoP 空间配准误差已前置至实验室二阶段专项标定）以及试次、子动作与 5 秒滑窗评级。

## 6. 分层开源协议与合规说明

- **版权归属**：© 2026 **南京佰赛睿智能科技有限公司**（BSR Intelligence Technology Company, Ltd.）。
- **协议**：**CC BY-NC 4.0**（根目录提供 LICENSE 文件）；商用授权与隐私/撤回联系：[contact@bsr-robotics.com](mailto:contact@bsr-robotics.com)。
- **合规使用**：严禁尝试对受试者进行任何形式的身份重识别。

| 资产目录 | 开源协议 | 说明 |
|---|---|---|
| **data_raw_50pt/**、**data_c3d/**、**videos/**、meta/、assets/、QC_REPORT.md、QC_REPORT-zh.md | **CC BY-NC 4.0**（不加 SA、不加 ND） | 学术与非商业研究友好；商业用途须另行取得书面授权 |
| **data_smpl/**（拟合 SMPL .npz 与 Parquet） | **CC BY-NC 4.0 + SMPL / Meshcapade 协议边界** | 仅限非商业研究；**仓库内严格零 .pkl 模型权重** |
| **scripts/**（代码仓库独立归档） | **Apache-2.0** | 数据处理、导出与校验工具链 |

### 引用格式（BibTeX）

若本数据集对您的研究有帮助，请按如下格式引用：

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

*派生特征命名说明*：l2.cmd_root_vel 为实测轨迹反推速度特征（非外部控制指令），其 h_com 分量为骨盆/根高度而非全身质心高度；l1.friction_util_{left, right} 保存未归一化的切向力与法向力比值（|F_xy| / F_z），未除以静摩擦系数 mu。

RELEASE_MANIFEST.json 列出除自身以外每个发布文件的 SHA-256 校验值；发布 zip 旁另附一个内容相同的 sidecar manifest。

## 7. 鸣谢

衷心感谢 **[FZMotion](https://ymate3d.com/)**（光学动捕系统）与 **[NBIT FP](http://www.nbit6d.com/)**（六维测力台阵列）在多模态同步数据采集过程中提供的硬件与技术支持。

## 8. SMPL 与 AMASS 合规声明

本数据集中的 SMPL 运动学数据严格遵循 **AMASS** 开源分发规范及上游 **SMPL / Meshcapade** 官方许可协议：

- **严格零 .pkl 权重分发**：比照 AMASS 标准开源边界，data_smpl/ 目录仅分发拟合后的参数向量（trans、poses、betas、joints_22），绝不包含任何官方 SMPL / SMPL-H / SMPL-X 的 .pkl 模型权重或受版权保护的人体模板网格资产。
- **官方模型独立获取**：使用者如需运行前向蒙皮、骨骼驱动或三维人体网格重建，须自行前往 **[SMPL 官方注册网站](https://smpl.is.tue.mpg.de/)**（及 **[AMASS 官方站点](https://amass.is.tue.mpg.de/)**）注册申请模型文件并遵守其官方许可条款。
- **非商业研究限定**：data_smpl/ 的使用须同时遵守 CC BY-NC 4.0 与 SMPL / AMASS / Meshcapade 协议边界，仅限非商业学术与科研用途；任何商业应用均须分别取得南京佰赛睿智能科技有限公司（[contact@bsr-robotics.com](mailto:contact@bsr-robotics.com)）以及 SMPL / AMASS 权利方的单独书面授权。
