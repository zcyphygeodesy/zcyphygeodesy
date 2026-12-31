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

## 开放源码模块目录（精选，按主题分类）

### 一、重力场地形影响与勘探建模

| 模块 | 官网文章 | GitHub 仓库 |
| --- | --- | --- |
| 局部重力场 SRBF 逼近及其性能指标测评 | [h-nd-152](https://www.zcyphygeodesy.com/h-nd-152.html) | `GravityfieldapproachSRBFtest` |
| 多源异质数据 SRBF 重力场全要素建模 | [h-nd-154](https://www.zcyphygeodesy.com/h-nd-154.html) | `AllelementSRBFheterogeneous` |
| 地球外部任意形状面 Molodensky 边值校正 | [h-nd-51](https://www.zcyphygeodesy.com/h-nd-51.html) | `GeneralizedMolodenskyIadj` |
| 扰动重力场元 Poisson 数值积分 | [h-nd-69](https://www.zcyphygeodesy.com/h-nd-69.html) | `Poissonnumericalintegral` |
| 等位面上逆 Stokes/Hotine/Meinesz 运算 | [h-nd-66](https://www.zcyphygeodesy.com/h-nd-66.html) | `InvStokesHotineMeinesznumintg` |
| 广义 Stokes/Hotine 积分 | [h-nd-94](https://www.zcyphygeodesy.com/h-nd-94.html) | `StokesHotinenumintegral` |
| 地形 Helmert 凝聚积分 | [h-nd-47](https://www.zcyphygeodesy.com/h-nd-47.html) | `TerrainHelmertintegral` |
| 陆海完全布格影响严密积分 | [h-nd-48](https://www.zcyphygeodesy.com/h-nd-48.html) | `landseacompleteBouguer` |
| 陆海剩余地形影响积分 | [h-nd-131](https://www.zcyphygeodesy.com/h-nd-131.html) | `RTMeffectnumintegral` |
| 局部地形影响严密积分 | [h-nd-124](https://www.zcyphygeodesy.com/h-nd-124.html) | `Localterrianeffectintgrl` |

### 二、潮汐、极移与负荷效应

| 模块 | 官网文章 | GitHub 仓库 |
| --- | --- | --- |
| 全要素固体潮效应 | [h-nd-57](https://www.zcyphygeodesy.com/h-nd-57.html) | `SolidEarthtidaleffects` |
| 全要素自转极移效应 | [h-nd-56](https://www.zcyphygeodesy.com/h-nd-56.html) | `Rotationpolarshifteffects` |
| 海潮负荷效应球谐综合 | [h-nd-44](https://www.zcyphygeodesy.com/h-nd-44.html) | `Oceantideloadharmsynth` |
| 负荷效应全要素球谐综合 | [h-nd-63](https://www.zcyphygeodesy.com/h-nd-63.html) | `harmonicsynthloadeffect` |
| 潮汐调和常数格网规格化球谐分析 | [h-nd-65](https://www.zcyphygeodesy.com/h-nd-65.html) | `HarmonicanalysisTideLoad` |
| 全球负荷球谐分析与球谐系数模型时间序列构建 | [h-nd-62](https://www.zcyphygeodesy.com/h-nd-62.html) | `GlobalharmonicanalysisLoad` |
| 区域负荷格林函数数值计算 | [h-nd-70](https://www.zcyphygeodesy.com/h-nd-70.html) | — |
| 格林积分负荷形变场大地测量全要素计算 | [h-nd-71](https://www.zcyphygeodesy.com/h-nd-71.html) | `LoadeffectGreenintegral` |
| SRBF 逼近法负荷形变效应计算 | [h-nd-135](https://www.zcyphygeodesy.com/h-nd-135.html) | `SurfaceEwhSRBFloadeffect` |
| 多种监测量格林积分法陆地水及负荷形变场时序解算 | [h-nd-144](https://www.zcyphygeodesy.com/h-nd-144.html) | `GeodeicGreenestmLoadeffect` |
| 多种监测量 SRBF 法陆地水及负荷形变场时序解算 | [h-nd-146](https://www.zcyphygeodesy.com/h-nd-146.html) | `LoadeffectSRBFheterovariation` |
| 地球质心海潮负荷效应预报 | [h-nd-127](https://www.zcyphygeodesy.com/h-nd-127.html) | `OtidaloadeffectonCoM` |
| 非潮汐质量迁移地球质心变化效应 | [h-nd-122](https://www.zcyphygeodesy.com/h-nd-122.html) | `NontidalCoMeffects` |

### 三、基础数学、坐标时间与工具

| 模块 | 官网文章 | GitHub 仓库 |
| --- | --- | --- |
| 超高阶规格化缔合勒让德函数及其导数 | [h-nd-27](https://www.zcyphygeodesy.com/h-nd-27.html) | — |
| 地球椭球常数计算 | [h-nd-118](https://www.zcyphygeodesy.com/h-nd-118.html) | `EllipsoidconstantCalc` |
| 地球重力场模型全要素计算 | [h-nd-93](https://www.zcyphygeodesy.com/h-nd-93.html) | `EGMallelementcalc` |
| 大地测量坐标变换包 | [h-nd-39](https://www.zcyphygeodesy.com/h-nd-39.html) | — |
| 大地测量时间系统转换包 | [h-nd-40](https://www.zcyphygeodesy.com/h-nd-40.html) | — |
| 大型法方程解算软件包 | [h-nd-41](https://www.zcyphygeodesy.com/h-nd-41.html) | — |
| 基于监测量的控制网拟稳平差 | [h-nd-75](https://www.zcyphygeodesy.com/h-nd-75.html) | — |
| 基于垂直形变格网的地面稳定性变化定量计算 | [h-nd-74](https://www.zcyphygeodesy.com/h-nd-74.html) | — |

> 完整 64 篇源码模块文章（另含重力数据融合、高程基准统一、卫星轨道潮汐摄动等主题）见官网[源代码开放专栏](https://www.zcyphygeodesy.com/h-col-110.html)。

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
