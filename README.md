[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25824085.svg)](https://doi.org/10.5281/zenodo.25824085)

# 📢 Global Announcement / 全球公告

**[English](README.md) | [中文版](README.zh-CN.md)**

> **All source code in this account is fully open**: free to access, download and use, **no copyright restrictions**.
> Source attribution is *suggested* (not required). Redistribution, calling/integration, and secondary development are all **encouraged**.

## Suggested attribution

```
Zhang, C.Y., Scientific Computing Platform for Geophysical Geodesy
(PAGravf4.5 / ETideLoad4.5), Chinese Academy of Surveying and Mapping.
Available online: https://www.zcyphygeodesy.com/en
```

## About

**Scientific Computing Platform for Geophysical Geodesy** (**PAGravf4.5** + **ETideLoad4.5**), developed by Prof. Chuanyin Zhang at the Chinese Academy of Surveying and Mapping over more than a decade. **The platform and its core source code have been openly shared for public benefit since September 2021** (bilingual, English and Chinese). PAGravf4.5: ~50 win64 programs, 500+ functional modules. ETideLoad4.5: 50+ win64 programs, 600+ functional modules. Intended for geodesy & Earth sciences, geology & geophysics, surveying engineering & GIS, space & satellite dynamics, and seismology & geodynamics.

## Open resources

| Resource | Entry |
| --- | --- |
| 🌐 Website (English · 中文) | https://www.zcyphygeodesy.com |
| 📄 Source-code column (64 module articles, formulae & test data) | https://www.zcyphygeodesy.com/h-col-110.html |
| 📦 All repositories (28) | https://github.com/zcyphygeodesy?tab=repositories |
| 📑 Full module catalog (64 modules) | [MODULES.md](MODULES.md) |

## Catalog overview (full 64-module catalog in [MODULES.md](MODULES.md))

| Theme | Modules | Representative repositories |
| --- | --- | --- |
| Gravity-field terrain effects & exploration modelling | 15 | `GravityfieldapproachSRBFtest`, `AllelementSRBFheterogeneous`, `StokesHotinenumintegral` |
| Tides, polar motion & load effects | 26 | `SolidEarthtidaleffects`, `GlobalharmonicanalysisLoad`, `LoadeffectGreenintegral` |
| Fundamental mathematics, coordinates, time & tools | 23 | `EGMallelementcalc`, `EllipsoidconstantCalc` |

## Usage

- Build: Visual Studio 2017 x64 + Intel Fortran (Fortran90, 132-column fixed format), link mkl_lapack95_ilp64 (with fftw3.f);
- Each repository ships an archive with a Visual Studio test project, DOS executables, and all input/output data;
- Platform example folders include a `process.txt` walkthrough; completing all examples (~7 working days) is enough to use the platform independently.

## License

All code is released in the spirit of **CC0 1.0 (public domain dedication)**: no copyright restrictions, no permission needed.  Citing the source is a courtesy supporting continued open development, never a legal requirement. See the [LICENSE](LICENSE) file for the full legal text.

---

*Chuanyin Zhang (章传银), Chinese Academy of Surveying and Mapping*
*Website: https://www.zcyphygeodesy.com ｜ GitHub: https://github.com/zcyphygeodesy*
