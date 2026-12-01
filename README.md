<div align="center">

<br>

<img src="assets/AutoFluent_icon_512.png" width="104" alt="AutoFluent">

<h1>AutoFluent</h1>

<p><strong>让每一次仿真，都成为下一次设计的依据。</strong></p>
<p>面向批量式 ALD 反应腔的 CFD 后处理与结构诊断工作台。直接读取 Fluent 保存解，追踪流量分配、均匀性与压力损失，将复杂流场转化为可核验的工程数据。</p>

<a href="https://github.com/1463503175-pixel/AutoFluent/releases/download/2.3/AutoFluent.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download%20for%20Windows-078B80?style=for-the-badge&amp;logo=windows&amp;logoColor=white"></a>
<a href="docs/GETTING_STARTED.md"><img alt="Quick start" src="https://img.shields.io/badge/Quick%20start-24292F?style=for-the-badge"></a>

<br>

<a href="https://github.com/1463503175-pixel/AutoFluent/releases/tag/2.3">2.3 · Release</a> &nbsp;·&nbsp; <a href="#what-you-can-do">功能</a> &nbsp;·&nbsp; <a href="#explore-the-project">源码</a> &nbsp;·&nbsp; <a href="https://github.com/1463503175-pixel/AutoFluent/issues">问题反馈</a>

<sub>Windows x64 · Fluent HDF5 · Local-first analysis</sub>

<br><br>

</div>

<img src="docs/media/brand.svg" width="100%" alt="Go beyond the residuals.">

## One engineering suite

三个独立产品，同一工程理念。按当前任务选择对应工具；需要网格与流场集中分析时，使用 MF。

<table>
<tr>
<td width="33%" valign="top" align="center">
<a href="https://github.com/1463503175-pixel/AutoMesh"><img src="https://github.com/1463503175-pixel/AutoMesh/raw/main/docs/media/icon.png" width="64" alt="AutoMesh"></a><br>
<strong><a href="https://github.com/1463503175-pixel/AutoMesh">AutoMesh</a></strong><br>
<sub>MESH · R8.1.2</sub><br>
网格诊断与细化
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/1463503175-pixel/AutoFluent"><img src="assets/AutoFluent_icon_512.png" width="64" alt="AutoFluent"></a><br>
<strong><a href="https://github.com/1463503175-pixel/AutoFluent">AutoFluent</a></strong><br>
<sub>FLOW · 2.3 · 当前产品</sub><br>
流场分析与诊断
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/1463503175-pixel/MF"><img src="https://github.com/1463503175-pixel/MF/raw/main/source/assets/MF.png" width="64" alt="MF"></a><br>
<strong><a href="https://github.com/1463503175-pixel/MF">MF</a></strong><br>
<sub>MESH + FLOW · v1.0.0</sub><br>
网格 + 流场一体化
</td>
</tr>
</table>

## What you can do

<table>
<tr>
<td width="50%" valign="top">
<h3>01 &nbsp; Flow intelligence</h3>
<b>追踪流量去向</b>
<p>读取原生质量通量，计算片间、中央与外围旁路，检查分区及质量守恒。</p>
</td>
<td width="50%" valign="top">
<h3>02 &nbsp; Spatial diagnostics</h3>
<b>定位结构异常</b>
<p>按层、排、通道和实际坐标分析 CV、最弱通道、挡板孔位及压力。</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>03 &nbsp; Reaction insights</h3>
<b>从流动延伸到反应</b>
<p>在字段可用时分析物种质量分数、暴露相关量、表面反应位点及入口历史。</p>
</td>
<td width="50%" valign="top">
<h3>04 &nbsp; Design iteration</h3>
<b>对照不同设计方案</b>
<p>核对工况、截面、分区和求解来源，生成 V11 独立报告与方案对照。</p>
</td>
</tr>
</table>

## Engineering workflow

| Stage | 工作内容 |
|:--|:--|
| **01 — Import** | 选择 Fluent Case/Data 保存解，检查配对。 |
| **02 — Identify** | 识别实际几何、通道与统计截面。 |
| **03 — Analyze** | 计算可取得的通量、压力和物种指标。 |
| **04 — Verify** | 核对分区闭合、质量守恒及比较条件。 |
| **05 — Report** | 生成报告，定位异常并支持方案迭代。 |

## What's new · 2.3

- 孔位分析：按网格实际 X/Z 开口尺寸绘制孔形；尺寸缺失时使用明确标注的示意点位。
- ALD 投料：支持可选入口历史 CSV，区分真实历史积分与恒定供料估算。
- 组分统计：增加体积加权平均、最大质量分数及峰值 XYZ 坐标（需原生字段）。
- V11 报告：精简章节导航与重复明细，保留核验依据。

[查看原始发布版本](https://github.com/1463503175-pixel/AutoFluent/releases/tag/2.3) · [核验记录](docs/release_inventory.json)

## Get started

下载一体化 EXE，双击运行，在保存解分析中选择 .cas.h5 或 .dat.h5。离线分析不需要 Workbench；在线工况或求解操作需确认并验证现有会话。

**[下载 AutoFluent.exe](https://github.com/1463503175-pixel/AutoFluent/releases/download/2.3/AutoFluent.exe)** &nbsp;·&nbsp; [完整使用指南](docs/GETTING_STARTED.md)

## Explore the project

| Module | 入口 |
|:--|:--|
| 桌面程序 | [查看](app/) |
| Python 分析引擎 | [查看](worker/) |
| V11 报告模板 | [查看](templates/report_v11/) |
| 交错排配置示例 | [查看](templates/geometry_config_example_staggered.json) |
| 文档与校验 | [快速开始](docs/GETTING_STARTED.md) · [SHA-256](SHA256SUMS.txt) · [发布核验清单](docs/release_inventory.json) |

<details>
<summary><strong>Release integrity &amp; engineering scope</strong></summary>

当前仓库以 2026-11-28 的 Release 2.3 为基准，静态恢复 60 个项目文件（50 个 Python 模块）。集成 EXE 未包含可恢复的完整 Go 前端源码与构建定义。上述功能变化来自源码检查，不代表已完成 Windows / Fluent 真机验收。流场均匀性、反应快照与实际成膜结果需独立验证。

本项目为 ANSYS 辅助工程工具，并非 ANSYS 官方产品。保留原始数据来源和安全确认，不以静态检查代替物理验证。

</details>

---

<div align="center">

<strong>MF Engineering Suite</strong>

<sub><a href="https://github.com/1463503175-pixel/AutoMesh">AutoMesh</a> &nbsp; / &nbsp; <a href="https://github.com/1463503175-pixel/AutoFluent">AutoFluent</a> &nbsp; / &nbsp; <a href="https://github.com/1463503175-pixel/MF">MF</a></sub>

<sub>Mesh precision. Flow intelligence. Engineering evidence.</sub>

</div>
