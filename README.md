# 触变性颗粒支架的二维有限元仿真
# Two-dimensional finite-element simulations of a thixotropic granular scaffold

**ThixoSim 2D · 2.1.0**　｜　补充材料 · Supplementary files　｜　2026-12-19

[双语图解](02_Reference/Verification_Guide_ZH-EN.pdf)　·　[English guide](02_Reference/Verification_Guide_EN.pdf)　·　[复算与验证 · Run and verify](01_Packages/README.md)　·　[表格与公式 · Tables and equations](02_Reference/README.md)

## 从哪里开始 | Where to begin

研究比较六种材料环境下的接触、运动阻力与支架应力。四个场景分别为探针压入（D）、规定运动中的接触（A）、承托下的推进（B）和依次插入细胞（C）。这些比较用于考察触变性颗粒支架能否在承托细胞的同时为运动留出空间。

The study compares contact, resistance to motion and scaffold stress in six environments. The protocols cover indentation (D), contact during prescribed motion (A), supported advance (B) and sequential cell insertion (C). Together they examine how a thixotropic granular scaffold can support a cell while allowing it to move.

| 目的 · Aim | 选择 · Start here |
|---|---|
| 重新求解 24 个选定区间 · Solve 24 selected intervals | [Reproduction](01_Packages/ThixoSim-Reproduction-2.1.0.zip) → `ThixoSim.ipynb` |
| 独立核对数值并重绘四张验证图 · Check the records and rebuild V1–V4 | [Verification](01_Packages/ThixoSim-Verification-2.1.0-Notebook.zip) → `Verification.ipynb` |
| 从应力张量复算支架均值与峰值 · Recalculate scaffold means and peaks from tensors | [Fields](01_Packages/ThixoSim-Fields-2.1.0.zip) ＋ 上述任一包 · either package above |
| 查阅图 3f 数据，重绘补图 8 并生成补表 1–5 · Inspect Fig. 3f data and rebuild Supplementary Fig. 8 and Tables 1–5 | [Source data](01_Packages/Source_Data_Fig_S8_Tables.zip) → `README_ZH-EN.md` |

**首次使用**　打开 `01_Packages`，选择复现包或验证包，完整解压到简短的可写路径。双击与 Notebook 同层的 `Run.cmd`。两个包均自带 Windows x64 运行环境，可离线使用。若需核对所有原场，运行前把未解压的 Fields ZIP 放在解压所得文件夹旁。详见[目录示例与操作说明](01_Packages/README.md)。

**First run**　In `01_Packages`, choose either Reproduction or Verification. Extract it to a short writable path. Open `Run.cmd` beside the notebook. Both archives include a Windows x64 runtime and work offline. To check all stored stress tensors, put the unopened Fields ZIP beside the extracted folder before starting. See the [folder example and instructions](01_Packages/README.md).

## 验证图 | Verification figures

V1–V4 单独编号。TIFF 为 600 dpi 印刷稿，PNG 为 225 dpi 预览图。图注和逐图解读收录在上方图解中。

V1–V4 have their own numbering. Each figure has a 600 dpi print TIFF and a 225 dpi PNG preview. The guides above include the legends and interpretation.

| 图 · Figure | 内容 · Scope | 文件 · Files |
|---|---|---|
| V1 | 单键与力学对照 · Link mechanics and model checks | [TIFF](V1.tif) · [PNG](V1.png) |
| V2 | 网格细化与局部应力 · Mesh refinement and local stress | [TIFF](V2.tif) · [PNG](V2.png) |
| V3 | 力平衡、能量收支与时间步 · Force balance, energy and time steps | [TIFF](V3.tif) · [PNG](V3.png) |
| V4 | 六组复算与力学比较 · Reproduction and comparison across six groups | [TIFF](V4.tif) · [PNG](V4.png) |

## 复现范围 | Scope of reproduction

四个场景各含六组，每组重新计算一个选定区间。23 个固体算例从保存状态推进，D/G1 在指定位置求稳态水相解。完整路径分析使用 980 个保存状态。G1 的 139 个状态没有固体支架，其余 841 个状态可用 Fields 逐单元复核。各场景使用各自的积分横轴和单位。

One interval is recomputed for each of six groups under four protocols. The 23 solid cases restart from saved states. D/G1 solves steady flow at specified positions. Full-path analyses use 980 saved states. The 139 G1 states have no solid scaffold. Fields supports element-level checks for the other 841 states. Each protocol uses its own integration axis and units.

D 中五个固体组直接转移到细网格后的增量、C 中 G4–G6 的首个半步均超出能量限值。时间步细分后，有 20 个瞬态算例可在相同终点比较。所有拒绝记录均保留。证据支持给定载荷下的二维力学概念验证。完整路径的收敛性和生物学预测仍需独立验证。

Five solid increments after direct mesh transfer in D and the first half steps for G4–G6 in C exceeded the energy limit. Twenty transient cases had matched endpoints after subdivision. All rejections remain in the records. The evidence supports a two-dimensional mechanical proof of concept under the specified loads. Full-path convergence and biological predictions require separate validation.

[文件校验清单 · SHA-256 manifest](02_Reference/SHA256SUMS.txt)　·　[核对方法 · How to check files](02_Reference/README.md)
