# Open Source Module Catalog (64 modules) / 开放源码模块目录

> This catalog mirrors the official [source-code column](https://www.zcyphygeodesy.com/h-col-110.html) on the website (engineering-theory articles are not listed; see the full site article classification).
> Each official article page includes: module name, basic functions, geophysical models, DOS test program codes, module source code, called module source code, and algorithm formulae.
> Article URL pattern: `https://www.zcyphygeodesy.com/h-nd-<ID>.html` (article pages are on the Chinese site, which carries the authoritative algorithm formulae and test data; English usage notes are in each GitHub repository README).
> The repository correspondence is inferred from each repository's English self-description and has not been verified repository-by-repository; modules marked "—" have no standalone repository yet, and their source code is fully included in the official article pages and the platform installation packages.


## Gravity-field terrain effects & exploration modelling

| Module | Official article | GitHub repository |
| --- | --- | --- |
| All-element gravity field modelling from heterogeneous observations using SRBFs | [h-nd-154](https://www.zcyphygeodesy.com/h-nd-154.html) | `AllelementSRBFheterogeneous` |
| Local gravity field approximation using SRBFs and performance evaluation | [h-nd-152](https://www.zcyphygeodesy.com/h-nd-152.html) | `GravityfieldapproachSRBFtest` |
| Molodensky boundary-value correction on arbitrary-shape surfaces outside the Earth | [h-nd-51](https://www.zcyphygeodesy.com/h-nd-51.html) | `GeneralizedMolodenskyIadj` |
| Poisson numerical integration of disturbing gravity field elements | [h-nd-69](https://www.zcyphygeodesy.com/h-nd-69.html) | `Poissonnumericalintegral` |
| Radial-gradient numerical integration of disturbing field elements on the equipotential surface | [h-nd-68](https://www.zcyphygeodesy.com/h-nd-68.html) | `Radialgradientnumintegral` |
| Back-computation of disturbing field elements from height anomalies in near-Earth space | [h-nd-67](https://www.zcyphygeodesy.com/h-nd-67.html) | `AntiHeightanomalytogravf` |
| Inverse Stokes / Hotine / Vening-Meinesz operations on the equipotential surface | [h-nd-66](https://www.zcyphygeodesy.com/h-nd-66.html) | `InvStokesHotineMeinesznumintg` |
| Generalized Vening-Meinesz numerical integration | [h-nd-137](https://www.zcyphygeodesy.com/h-nd-137.html) | `Vening_Meinesznumintegral` |
| Generalized Stokes / Hotine integration | [h-nd-94](https://www.zcyphygeodesy.com/h-nd-94.html) | `StokesHotinenumintegral` |
| Land-sea residual terrain effect (RTE) integration | [h-nd-131](https://www.zcyphygeodesy.com/h-nd-131.html) | `RTMeffectnumintegral` |
| Rigorous local terrain effect integration | [h-nd-124](https://www.zcyphygeodesy.com/h-nd-124.html) | `Localterrianeffectintgrl` |
| Terrain Helmert condensation integration | [h-nd-47](https://www.zcyphygeodesy.com/h-nd-47.html) | `TerrainHelmertintegral` |
| Rigorous land-sea complete Bouguer effect integration | [h-nd-48](https://www.zcyphygeodesy.com/h-nd-48.html) | `landseacompleteBouguer` |
| Unified computation of ground/sea-surface gravity isostatic effect integration | [h-nd-50](https://www.zcyphygeodesy.com/h-nd-50.html) | — |
| Spherical harmonic synthesis of residual terrain effects on various field elements (space, air, land and sea) | [h-nd-49](https://www.zcyphygeodesy.com/h-nd-49.html) | — |

## Tides, polar motion & load effects

| Module | Official article | GitHub repository |
| --- | --- | --- |
| Solid Earth tidal effects on all field elements | [h-nd-57](https://www.zcyphygeodesy.com/h-nd-57.html) | `SolidEarthtidaleffects` |
| Earth rotation and polar shift effects on all field elements | [h-nd-56](https://www.zcyphygeodesy.com/h-nd-56.html) | `Rotationpolarshifteffects` |
| Forecast of tidal excitation of Earth rotation parameters (IERS 2010) | [h-nd-150](https://www.zcyphygeodesy.com/h-nd-150.html) | — |
| Geocenter variation effect algorithms | [h-nd-122](https://www.zcyphygeodesy.com/h-nd-122.html) | `NontidalCoMeffects` |
| Forecast of ocean tidal load effects on the geocenter | [h-nd-127](https://www.zcyphygeodesy.com/h-nd-127.html) | `OtidaloadeffectonCoM` |
| Constituent tidal harmonic analysis and load-tide spherical harmonic coefficient modelling | [h-nd-140](https://www.zcyphygeodesy.com/h-nd-140.html) | — |
| Spherical harmonic synthesis of ocean tidal load effects | [h-nd-44](https://www.zcyphygeodesy.com/h-nd-44.html) | `Oceantideloadharmsynth` |
| Direct atmospheric tide effect on geopotential coefficients | [h-nd-45](https://www.zcyphygeodesy.com/h-nd-45.html) | — |
| Direct ocean tidal load effect on geopotential coefficients | [h-nd-43](https://www.zcyphygeodesy.com/h-nd-43.html) | — |
| Spherical harmonic synthesis of all-element surface load effects | [h-nd-63](https://www.zcyphygeodesy.com/h-nd-63.html) | `harmonicsynthloadeffect` |
| Normalized spherical harmonic analysis of tidal harmonic constant grids | [h-nd-65](https://www.zcyphygeodesy.com/h-nd-65.html) | `HarmonicanalysisTideLoad` |
| Nodal parameters of major ocean tide constituents | [h-nd-35](https://www.zcyphygeodesy.com/h-nd-35.html) | — |
| Phase deviations of ocean tide constituents | [h-nd-37](https://www.zcyphygeodesy.com/h-nd-37.html) | — |
| Global forecast of ocean tide heights by spherical harmonic synthesis | [h-nd-36](https://www.zcyphygeodesy.com/h-nd-36.html) | — |
| Global forecast of atmospheric pressure by spherical harmonic synthesis | [h-nd-38](https://www.zcyphygeodesy.com/h-nd-38.html) | — |
| Permanent tide effects on all geodetic elements on the ground | [h-nd-61](https://www.zcyphygeodesy.com/h-nd-61.html) | — |
| Solid Earth tide perturbations on satellite orbits | [h-nd-58](https://www.zcyphygeodesy.com/h-nd-58.html) | — |
| Ocean tidal load perturbations on satellite orbits | [h-nd-59](https://www.zcyphygeodesy.com/h-nd-59.html) | — |
| Atmospheric tidal load perturbations on satellite orbits | [h-nd-60](https://www.zcyphygeodesy.com/h-nd-60.html) | — |
| Non-tidal environmental load perturbations on satellite orbits | [h-nd-64](https://www.zcyphygeodesy.com/h-nd-64.html) | — |
| Spherical harmonic analysis of global load grids and coefficient model time series | [h-nd-62](https://www.zcyphygeodesy.com/h-nd-62.html) | `GlobalharmonicanalysisLoad` |
| Numerical computation of regional load Green's functions | [h-nd-70](https://www.zcyphygeodesy.com/h-nd-70.html) | — |
| Load deformation field computation by Green's function integral | [h-nd-71](https://www.zcyphygeodesy.com/h-nd-71.html) | `LoadeffectGreenintegral` |
| Load deformation effects by SRBF approximation | [h-nd-135](https://www.zcyphygeodesy.com/h-nd-135.html) | `SurfaceEwhSRBFloadeffect` |
| Land-water and load deformation field time series from heterogeneous observations by Green's integral | [h-nd-144](https://www.zcyphygeodesy.com/h-nd-144.html) | `GeodeicGreenestmLoadeffect` |
| Land-water and load deformation field time series from heterogeneous observations using SRBFs | [h-nd-146](https://www.zcyphygeodesy.com/h-nd-146.html) | `LoadeffectSRBFheterovariation` |

## Fundamental mathematics, coordinates, time & tools

| Module | Official article | GitHub repository |
| --- | --- | --- |
| Legendre functions and their derivatives | [h-nd-25](https://www.zcyphygeodesy.com/h-nd-25.html) | — |
| Ultra-high-degree normalized associated Legendre functions and derivatives | [h-nd-27](https://www.zcyphygeodesy.com/h-nd-27.html) | — |
| Fast computation of ultra-high-degree Legendre functions with first- and second-order derivatives | [h-nd-89](https://www.zcyphygeodesy.com/h-nd-89.html) | — |
| Normal gravity field parameter computation | [h-nd-24](https://www.zcyphygeodesy.com/h-nd-24.html) | — |
| Even-degree normal gravity potential coefficients | [h-nd-26](https://www.zcyphygeodesy.com/h-nd-26.html) | — |
| Earth ellipsoidal constants computation | [h-nd-118](https://www.zcyphygeodesy.com/h-nd-118.html) | `EllipsoidconstantCalc` |
| All-element gravity field computation from global geopotential coefficient models | [h-nd-93](https://www.zcyphygeodesy.com/h-nd-93.html) | `EGMallelementcalc` |
| Model-gravity equipotential surface construction through a given point | [h-nd-81](https://www.zcyphygeodesy.com/h-nd-81.html) | — |
| Potential differences and geodetic height differences of model-equipotential (normal-height) surfaces | [h-nd-80](https://www.zcyphygeodesy.com/h-nd-80.html) | — |
| Orthometric vs. normal height differences | [h-nd-79](https://www.zcyphygeodesy.com/h-nd-79.html) | — |
| Radial variation rate of the height anomaly | [h-nd-78](https://www.zcyphygeodesy.com/h-nd-78.html) | — |
| Disturbing gravity from radial gradient integration | [h-nd-72](https://www.zcyphygeodesy.com/h-nd-72.html) | — |
| Disturbing gravity gradients by inverse integration | [h-nd-73](https://www.zcyphygeodesy.com/h-nd-73.html) | — |
| Geodetic coordinate transformation toolbox | [h-nd-39](https://www.zcyphygeodesy.com/h-nd-39.html) | — |
| Geodetic time system conversion toolbox | [h-nd-40](https://www.zcyphygeodesy.com/h-nd-40.html) | — |
| Large normal-equation solver package | [h-nd-41](https://www.zcyphygeodesy.com/h-nd-41.html) | — |
| One-dimensional interpolation for irregular sampling | [h-nd-42](https://www.zcyphygeodesy.com/h-nd-42.html) | — |
| First-order horizontal gradient estimation on grids | [h-nd-31](https://www.zcyphygeodesy.com/h-nd-31.html) | — |
| Second-order horizontal gradient estimation on grids | [h-nd-32](https://www.zcyphygeodesy.com/h-nd-32.html) | — |
| Low-pass filtering of digital grid data | [h-nd-77](https://www.zcyphygeodesy.com/h-nd-77.html) | — |
| Weighted-basis-function gridding of heterogeneous, unevenly distributed data | [h-nd-76](https://www.zcyphygeodesy.com/h-nd-76.html) | — |
| Quasi-stable adjustment of control networks from monitoring data | [h-nd-75](https://www.zcyphygeodesy.com/h-nd-75.html) | — |
| Quantitative ground stability change from vertical deformation grids | [h-nd-74](https://www.zcyphygeodesy.com/h-nd-74.html) | — |
