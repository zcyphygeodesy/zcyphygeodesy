[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25824085.svg)](https://doi.org/10.5281/zenodo.25824085)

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

## 平台简介

**地球物理大地测量科学计算平台**（PAGravf4.5 ＋ ETideLoad4.5），中国测绘科学研究院章传银研究员历时十余年自主研发，**2021 年 9 月起平台及核心源代码公益性开放共享**（中英文双语）。PAGravf4.5 近 50 个 win64 程序、500 多个功能模块；ETideLoad4.5 50 多个 win64 程序、600 多个功能模块。面向大地测量与地球科学、地质与地球物理、测绘工程与地理信息、航天与卫星动力学、地震与地球动力学等领域。

## 开放资源导航

| 资源 | 入口 |
| --- | --- |
| 🌐 官网首页（中文·英文） | https://www.zcyphygeodesy.com |
| 📄 源代码开放专栏（64 篇模块文章） | https://www.zcyphygeodesy.com/h-col-110.html |
| 📦 全部代码库（28 个） | https://github.com/zcyphygeodesy?tab=repositories |
| 📑 完整模块目录（64 篇） | [MODULES.zh-CN.md](MODULES.zh-CN.md) |

## 目录概览（完整 64 篇目录见 [MODULES.zh-CN.md](MODULES.zh-CN.md)）

| 主题 | 条目数 | 代表仓库 |
| --- | --- | --- |
| 重力场地形影响与勘探建模 | 15 | `GravityfieldapproachSRBFtest`、`AllelementSRBFheterogeneous`、`StokesHotinenumintegral` |
| 潮汐、极移与负荷效应 | 26 | `SolidEarthtidaleffects`、`GlobalharmonicanalysisLoad`、`LoadeffectGreenintegral` |
| 基础数学、坐标时间与工具 | 23 | `EGMallelementcalc`、`EllipsoidconstantCalc` |

## 使用方式

- 编译：Visual Studio 2017 x64 ＋ Intel Fortran（Fortran90，132 列固定格式），链接 mkl_lapack95_ilp64（含 fftw3.f）；
- 各仓库附压缩包：VS 测试工程、DOS 可执行测试文件、全部输入输出数据；
- 平台样例目录含 `process.txt` 操作流程，完成一套全部样例约 7 个工作日即基本具备独立使用能力。

## 授权说明

全部代码以 **CC0 1.0（公共领域贡献）精神**发布：无版权限制、无需许可。注明来源是对持续开放共享的善意支持，绝非法律义务。完整法律文本见 [LICENSE](LICENSE) 文件。

---

*章传银（Chuanyin Zhang），中国测绘科学研究院*
*官网：https://www.zcyphygeodesy.com ｜ GitHub：https://github.com/zcyphygeodesy*
