# 📢 全球公告（中文版）/ Global Announcement

**[中文版](README.zh-CN.md) | [English](README.md)**

> **本账号下的全部源代码完全开放**：自由获取、自由使用，**无版权限制**。
> 建议（但不强制）注明来源署名。**欢迎转发、调用和二次开发。**

---

## 建议署名格式

**中文语境：**

```
章传银. 地球物理大地测量科学计算平台（PAGravf4.5 / ETideLoad4.5）[CP/OL].
中国测绘科学研究院. https://www.zcyphygeodesy.com
```

**国际引用（English）：**

```
Zhang, C.Y., Scientific Computing Platform for Geophysical Geodesy
(PAGravf4.5 / ETideLoad4.5), Chinese Academy of Surveying and Mapping.
Available online: https://www.zcyphygeodesy.com/en
```

---

## 平台简介

**地球物理大地测量科学计算平台**（Scientific Computing Platform for Geophysical Geodesy），由 **PAGravf4.5**（高精度重力场逼近与大地水准面计算系统）与 **ETideLoad4.5**（地球潮汐负荷效应与形变监测计算系统）两大系统构成，中国测绘科学研究院章传银研究员团队历时十余年自主研发，集成二十余年研究成果。**2021 年 9 月平台及核心源代码公益性开放共享**，提供中英文双语版。

- **PAGravf4.5**：近 50 个 win64 程序、500 多个功能模块
- **ETideLoad4.5**：50 多个 win64 程序、600 多个功能模块
- **技术栈**：Visual Studio 2017 x64 集成环境；Qt C++（界面）＋ Intel Fortran（核心模块，Fortran90）＋ mathGL（可视化）
- **面向领域**：大地测量与地球科学、地质与地球物理、测绘工程与地理信息、航天与卫星动力学、地震与地球动力学

## 开放资源导航

| 资源 | 入口 |
| --- | --- |
| 🌐 官网首页（中文·英文） | https://www.zcyphygeodesy.com |
| 📄 源代码开放专栏（64 篇模块文章，含算法公式与测试数据） | https://www.zcyphygeodesy.com/h-col-110.html |
| 📦 GitHub 全部代码库（27 个，与官网模块对应） | https://github.com/zcyphygeodesy?tab=repositories |
| 🧭 官网模块文章直链规律 | `https://www.zcyphygeodesy.com/h-nd-<文章ID>.html` |

每篇官网模块文章均含：模块名称、基本功能、地球物理模型、DOS 测试程序代码、模块源码、调用模块源码、算法公式。

---

## 开放源码模块目录（完整版，按官网专栏三大主题整理）

### 一、重力场地形影响与勘探建模

| 模块 | 官网文章 | GitHub 仓库 |
| --- | --- | --- |
| 多源异质数据 SRBF 重力场全要素建模 | [h-nd-154](https://www.zcyphygeodesy.com/h-nd-154.html) | `AllelementSRBFheterogeneous` |
| 局部重力场 SRBF 逼近及其性能指标测评 | [h-nd-152](https://www.zcyphygeodesy.com/h-nd-152.html) | `GravityfieldapproachSRBFtest` |
| 地球外部任意形状面 Molodensky 边值校正 | [h-nd-51](https://www.zcyphygeodesy.com/h-nd-51.html) | `GeneralizedMolodenskyIadj` |
| 扰动重力场元 Poisson 数值积分 | [h-nd-69](https://www.zcyphygeodesy.com/h-nd-69.html) | `Poissonnumericalintegral` |
| 等位面上扰动重力场元径向梯度数值积分 | [h-nd-68](https://www.zcyphygeodesy.com/h-nd-68.html) | `Radialgradientnumintegral` |
| 近地空间高程异常反算其他扰动重力场元 | [h-nd-67](https://www.zcyphygeodesy.com/h-nd-67.html) | `AntiHeightanomalytogravf` |
| 等位面上逆 Stokes/Hotine/Meinesz 运算 | [h-nd-66](https://www.zcyphygeodesy.com/h-nd-66.html) | `InvStokesHotineMeinesznumintg` |
| 广义 Vening-Meinesz 数值积分 | [h-nd-137](https://www.zcyphygeodesy.com/h-nd-137.html) | `Vening_Meinesznumintegral` |
| 广义 Stokes/Hotine 积分 | [h-nd-94](https://www.zcyphygeodesy.com/h-nd-94.html) | `StokesHotinenumintegral` |
| 陆海剩余地形影响积分 | [h-nd-131](https://www.zcyphygeodesy.com/h-nd-131.html) | `RTMeffectnumintegral` |
| 局部地形影响严密积分 | [h-nd-124](https://www.zcyphygeodesy.com/h-nd-124.html) | `Localterrianeffectintgrl` |
| 地形 Helmert 凝聚积分 | [h-nd-47](https://www.zcyphygeodesy.com/h-nd-47.html) | `TerrainHelmertintegral` |
| 陆海完全布格影响严密积分 | [h-nd-48](https://www.zcyphygeodesy.com/h-nd-48.html) | `landseacompleteBouguer` |
| 地面/海面重力均衡影响积分统一计算 | [h-nd-50](https://www.zcyphygeodesy.com/h-nd-50.html) | — |
| 空天地海各种场元剩余地形影响球谐综合 | [h-nd-49](https://www.zcyphygeodesy.com/h-nd-49.html) | — |
| 点质量法重力数据融合 | [h-nd-15](https://www.zcyphygeodesy.com/h-nd-15.html) | — |
| 近岸船测重力优化 | [h-nd-14](https://www.zcyphygeodesy.com/h-nd-14.html) | — |

### 二、潮汐、极移与负荷效应

| 模块 | 官网文章 | GitHub 仓库 |
| --- | --- | --- |
| 全要素固体潮效应 | [h-nd-57](https://www.zcyphygeodesy.com/h-nd-57.html) | `SolidEarthtidaleffects` |
| 全要素自转极移效应 | [h-nd-56](https://www.zcyphygeodesy.com/h-nd-56.html) | `Rotationpolarshifteffects` |
| ERP 潮汐激发效应预报算法（IERS2010 模型） | [h-nd-150](https://www.zcyphygeodesy.com/h-nd-150.html) | — |
| 地球质心变化效应算法 | [h-nd-122](https://www.zcyphygeodesy.com/h-nd-122.html) | `NontidalCoMeffects` |
| 地球质心海潮负荷效应预报 | [h-nd-127](https://www.zcyphygeodesy.com/h-nd-127.html) | `OtidaloadeffectonCoM` |
| 分潮球谐分析与负荷潮球谐系数模型构建 | [h-nd-140](https://www.zcyphygeodesy.com/h-nd-140.html) | — |
| 海潮负荷效应球谐综合 | [h-nd-44](https://www.zcyphygeodesy.com/h-nd-44.html) | `Oceantideloadharmsynth` |
| 大气压潮地球位系数直接影响 | [h-nd-45](https://www.zcyphygeodesy.com/h-nd-45.html) | — |
| 海潮负荷地球位系数直接影响 | [h-nd-43](https://www.zcyphygeodesy.com/h-nd-43.html) | — |
| 负荷效应全要素球谐综合 | [h-nd-63](https://www.zcyphygeodesy.com/h-nd-63.html) | `harmonicsynthloadeffect` |
| 潮汐调和常数格网规格化球谐分析 | [h-nd-65](https://www.zcyphygeodesy.com/h-nd-65.html) | `HarmonicanalysisTideLoad` |
| 海潮主要分潮交点参数 | [h-nd-35](https://www.zcyphygeodesy.com/h-nd-35.html) | — |
| 海潮分潮相位偏差 | [h-nd-37](https://www.zcyphygeodesy.com/h-nd-37.html) | — |
| 海洋潮高球谐综合全球预报 | [h-nd-36](https://www.zcyphygeodesy.com/h-nd-36.html) | — |
| 大气压球谐综合全球预报 | [h-nd-38](https://www.zcyphygeodesy.com/h-nd-38.html) | — |
| 永久潮汐地面大地测量全要素计算 | [h-nd-61](https://www.zcyphygeodesy.com/h-nd-61.html) | — |
| 地球卫星轨道固体潮摄动计算 | [h-nd-58](https://www.zcyphygeodesy.com/h-nd-58.html) | — |
| 卫星轨道海潮负荷摄动计算 | [h-nd-59](https://www.zcyphygeodesy.com/h-nd-59.html) | — |
| 卫星轨道大气潮负荷摄动计算 | [h-nd-60](https://www.zcyphygeodesy.com/h-nd-60.html) | — |
| 卫星轨道非潮汐地表环境负荷摄动计算 | [h-nd-64](https://www.zcyphygeodesy.com/h-nd-64.html) | — |
| 全球负荷球谐分析与球谐系数模型时间序列构建 | [h-nd-62](https://www.zcyphygeodesy.com/h-nd-62.html) | `GlobalharmonicanalysisLoad` |
| 区域负荷格林函数数值计算 | [h-nd-70](https://www.zcyphygeodesy.com/h-nd-70.html) | — |
| 格林积分负荷形变场大地测量全要素计算 | [h-nd-71](https://www.zcyphygeodesy.com/h-nd-71.html) | `LoadeffectGreenintegral` |
| SRBF 逼近法负荷形变效应计算 | [h-nd-135](https://www.zcyphygeodesy.com/h-nd-135.html) | `SurfaceEwhSRBFloadeffect` |
| 多种监测量格林积分法陆地水及负荷形变场时序解算 | [h-nd-144](https://www.zcyphygeodesy.com/h-nd-144.html) | `GeodeicGreenestmLoadeffect` |
| 多种监测量 SRBF 法陆地水及负荷形变场时序解算 | [h-nd-146](https://www.zcyphygeodesy.com/h-nd-146.html) | `LoadeffectSRBFheterovariation` |

### 三、基础数学、坐标时间与工具

| 模块 | 官网文章 | GitHub 仓库 |
| --- | --- | --- |
| 勒让德函数及其导数 | [h-nd-25](https://www.zcyphygeodesy.com/h-nd-25.html) | — |
| 超高阶规格化缔合勒让德函数及其导数 | [h-nd-27](https://www.zcyphygeodesy.com/h-nd-27.html) | — |
| 快速计算超高阶勒让德函数及一、二阶导数 | [h-nd-89](https://www.zcyphygeodesy.com/h-nd-89.html) | — |
| 正常地球重力场参数计算 | [h-nd-24](https://www.zcyphygeodesy.com/h-nd-24.html) | — |
| 偶数阶正常重力位系数计算 | [h-nd-26](https://www.zcyphygeodesy.com/h-nd-26.html) | — |
| 地球椭球常数计算 | [h-nd-118](https://www.zcyphygeodesy.com/h-nd-118.html) | `EllipsoidconstantCalc` |
| 地球重力场模型全要素计算 | [h-nd-93](https://www.zcyphygeodesy.com/h-nd-93.html) | `EGMallelementcalc` |
| 过指定点模型重力等位面构造 | [h-nd-81](https://www.zcyphygeodesy.com/h-nd-81.html) | — |
| 模型计算等正(常)高面重力位差与大地高差 | [h-nd-80](https://www.zcyphygeodesy.com/h-nd-80.html) | — |
| 正高与正常高差异 | [h-nd-79](https://www.zcyphygeodesy.com/h-nd-79.html) | — |
| 高程异常径向变化率 | [h-nd-78](https://www.zcyphygeodesy.com/h-nd-78.html) | — |
| 扰动重力梯度积分计算外部扰动重力 | [h-nd-72](https://www.zcyphygeodesy.com/h-nd-72.html) | — |
| 扰动重力逆运算积分计算扰动重力梯度 | [h-nd-73](https://www.zcyphygeodesy.com/h-nd-73.html) | — |
| 大地测量坐标变换包 | [h-nd-39](https://www.zcyphygeodesy.com/h-nd-39.html) | — |
| 大地测量时间系统转换包 | [h-nd-40](https://www.zcyphygeodesy.com/h-nd-40.html) | — |
| 大型法方程解算软件包 | [h-nd-41](https://www.zcyphygeodesy.com/h-nd-41.html) | — |
| 不规则采样一维插值包 | [h-nd-42](https://www.zcyphygeodesy.com/h-nd-42.html) | — |
| 格网格值一阶水平梯度估计 | [h-nd-31](https://www.zcyphygeodesy.com/h-nd-31.html) | — |
| 格网格值二阶水平梯度估计 | [h-nd-32](https://www.zcyphygeodesy.com/h-nd-32.html) | — |
| 数字格网数据低通滤波运算 | [h-nd-77](https://www.zcyphygeodesy.com/h-nd-77.html) | — |
| 多源异质不均匀分布加权基函数格网化 | [h-nd-76](https://www.zcyphygeodesy.com/h-nd-76.html) | — |
| 基于监测量的控制网拟稳平差 | [h-nd-75](https://www.zcyphygeodesy.com/h-nd-75.html) | — |
| 基于垂直形变格网的地面稳定性变化定量计算 | [h-nd-74](https://www.zcyphygeodesy.com/h-nd-74.html) | — |
| 大地测量软件与高校教育 | [h-nd-83](https://www.zcyphygeodesy.com/h-nd-83.html) | — |

> **说明**：①目录按官网[源代码开放专栏](https://www.zcyphygeodesy.com/h-col-110.html)整理，另有重力数据融合、高程基准统一等工程理论类文章见官网全站文章分类；②GitHub 仓库对应关系系据各仓库英文自述推断，未逐仓库核对源码，个别模块（标"—"）尚未单独建立仓库，其源码完整收录于官网对应文章与平台安装包。

---

## 使用方式

- 编译环境：Visual Studio 2017 x64 集成环境 ＋ Intel Fortran（Fortran90，132 列固定格式），链接 mkl_lapack95_ilp64 库（含 fftw3.f）；
- 各 GitHub 仓库均附压缩包，内含 Visual Studio 测试工程、DOS 可执行测试文件与全部输入输出数据；
- 平台各程序样例目录含 `process.txt` 操作流程、输入输出数据与界面截图，完成一套全部样例约 7 个工作日后即基本具备独立使用能力。

## 授权说明

全部代码以 **CC0 1.0（公共领域贡献）精神**发布：无版权限制、无需许可。注明来源是对持续开放共享的善意支持，绝非法律义务。

---

*章传银（Chuanyin Zhang），中国测绘科学研究院*
*官网：https://www.zcyphygeodesy.com ｜ GitHub：https://github.com/zcyphygeodesy*
