---
title: "NEON 地表方向反射率"
date: 2026-11-03 12:00:00
permalink: /pages/9b88087a/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "airborne"
  - "forest"
  - "hyperspectral"
  - "neon"
  - "satellite-imagery"
  - "surface-reflectance"
  - "vegetation"
---

# NEON 地表方向反射率

<!-- imgpipe:hero -->
![NEON 地表方向反射率 示例图](/img/datasets/9b88087a.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/neon-prod-earthengine/assets/HSI_REFL/001），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NEON Surface Directional Reflectance

## 这是什么数据

NEON AOP 地表方向反射率是一个高光谱 VSWIR（可见光到短波红外）数据产品，包含 426 个波段，波长跨度约 380 纳米至 2510 纳米。反射率以 10000 为因子缩放。1340-1445 纳米与 1790-1955 纳米之间的波长设为 -100；这些是没有有效值的水汽吸收波段。数据集还包含 QA 栅格波段。主要处理步骤包括正射校正与大气校正。数据由三个 [NEON 成像光谱仪（NIS）](https://www.neonscience.org/data-collection/imaging-spectrometer) 传感器之一收集，这些是由 NASA 喷气推进实验室（JPL）建造的 AVIRIS-NG 光谱仪。反射率使用云覆盖最少的航线中天底最像元转换为镶嵌。空间分辨率 1 米，光谱分辨率约 5 纳米。每个波段的中心波长与半高全宽（FWHM）在影像属性中提供。GEE 中的可用性可能不代表 NEON 数据门户（下文链接）中的完整可用性。附加站点与年份可应请求添加到 GEE，发送电子邮件至 listaopgee@battelleecology.org。此数据集最终将被弃用，并由 [NEON 地表双向反射率](https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_HSI_REFL_002) 数据集替代。

更多细节见 [NEON 数据产品 DP3.30006.001](https://data.neonscience.org/data-products/DP3.30006.001)。

文档：[NEON DP3.30006.001 光谱仪正射校正地表方向反射率——镶嵌快速入门指南](https://data.neonscience.org/api/v0/documents/quick-start-guides/NEON.QSG.DP3.30006.001v1?inline=true&fallback=html)

从探索 [GEE 中 AOP 数据入门教程系列](https://www.neonscience.org/resources/learning-hub/tutorials/intro-aop-data-google-earth-engine-tutorial-series) 开始。

在 [NEON AOP GEE 数据查看器应用](https://neon-prod-earthengine.projects.earthengine.app/view/neon-aop-gee-data-viewer---desktop) 中浏览 AOP 数据并与之交互。

## 覆盖范围与时间

- 覆盖范围：空间：美国 NEON 站点；时间：2013 年至 2021 年；分辨率：1 米。
- 时间范围：2013-01-01 至 2021-09-24

## 分辨率与规格

- 空间分辨率：约 1 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| B001 | VNIR 波段 B001 | 1 | 382.2587nm, FWHM: 5.6785nm |
| B002 | VNIR 波段 B002 | 1 | 387.2674nm, FWHM: 5.6774nm |
| B003 | VNIR 波段 B003 | 1 | 392.2761nm, FWHM: 5.6762nm |
| B004 | VNIR 波段 B004 | 1 | 397.2848nm, FWHM: 5.6751nm |
| B005 | VNIR 波段 B005 | 1 | 402.2935nm, FWHM: 5.674nm |
| B006 | VNIR 波段 B006 | 1 | 407.3022nm, FWHM: 5.6729nm |
| B007 | VNIR 波段 B007 | 1 | 412.3109nm, FWHM: 5.6719nm |
| B008 | VNIR 波段 B008 | 1 | 417.3195nm, FWHM: 5.6708nm |
| B009 | VNIR 波段 B009 | 1 | 422.3282nm, FWHM: 5.6697nm |
| B010 | VNIR 波段 B010 | 1 | 427.3369nm, FWHM: 5.6687nm |
| B011 | VNIR 波段 B011 | 1 | 432.3455nm, FWHM: 5.6677nm |
| B012 | VNIR 波段 B012 | 1 | 437.3542nm, FWHM: 5.6667nm |
| B013 | VNIR 波段 B013 | 1 | 442.363nm, FWHM: 5.6657nm |
| B014 | VNIR 波段 B014 | 1 | 447.3716nm, FWHM: 5.6647nm |
| B015 | VNIR 波段 B015 | 1 | 452.3804nm, FWHM: 5.6638nm |
| B016 | VNIR 波段 B016 | 1 | 457.389nm, FWHM: 5.6628nm |
| B017 | VNIR 波段 B017 | 1 | 462.3978nm, FWHM: 5.6619nm |
| B018 | VNIR 波段 B018 | 1 | 467.4064nm, FWHM: 5.661nm |
| B019 | VNIR 波段 B019 | 1 | 472.415nm, FWHM: 5.6601nm |
| B020 | VNIR 波段 B020 | 1 | 477.4238nm, FWHM: 5.6592nm |
| B021 | VNIR 波段 B021 | 1 | 482.4324nm, FWHM: 5.6583nm |
| B022 | VNIR 波段 B022 | 1 | 487.4412nm, FWHM: 5.6575nm |
| B023 | VNIR 波段 B023 | 1 | 492.4498nm, FWHM: 5.6566nm |
| B024 | VNIR 波段 B024 | 1 | 497.4585nm, FWHM: 5.6558nm |
| B025 | VNIR 波段 B025 | 1 | 502.4672nm, FWHM: 5.655nm |
| B026 | VNIR 波段 B026 | 1 | 507.4759nm, FWHM: 5.6542nm |
| B027 | VNIR 波段 B027 | 1 | 512.4846nm, FWHM: 5.6534nm |
| B028 | VNIR 波段 B028 | 1 | 517.4932nm, FWHM: 5.6526nm |
| B029 | VNIR 波段 B029 | 1 | 522.502nm, FWHM: 5.6519nm |
| B030 | VNIR 波段 B030 | 1 | 527.5106nm, FWHM: 5.6511nm |
| B031 | VNIR 波段 B031 | 1 | 532.5194nm, FWHM: 5.6504nm |
| B032 | VNIR 波段 B032 | 1 | 537.528nm, FWHM: 5.6497nm |
| B033 | VNIR 波段 B033 | 1 | 542.5367nm, FWHM: 5.649nm |
| B034 | VNIR 波段 B034 | 1 | 547.5454nm, FWHM: 5.6483nm |
| B035 | VNIR 波段 B035 | 1 | 552.5542nm, FWHM: 5.6476nm |
| B036 | VNIR 波段 B036 | 1 | 557.5628nm, FWHM: 5.647nm |
| B037 | VNIR 波段 B037 | 1 | 562.5714nm, FWHM: 5.6463nm |
| B038 | VNIR 波段 B038 | 1 | 567.5802nm, FWHM: 5.6457nm |
| B039 | VNIR 波段 B039 | 1 | 572.5888nm, FWHM: 5.6451nm |
| B040 | VNIR 波段 B040 | 1 | 577.5974nm, FWHM: 5.6445nm |
| B041 | VNIR 波段 B041 | 1 | 582.6062nm, FWHM: 5.6439nm |
| B042 | VNIR 波段 B042 | 1 | 587.6148nm, FWHM: 5.6433nm |
| B043 | VNIR 波段 B043 | 1 | 592.6236nm, FWHM: 5.6428nm |
| B044 | VNIR 波段 B044 | 1 | 597.6322nm, FWHM: 5.6422nm |
| B045 | VNIR 波段 B045 | 1 | 602.641nm, FWHM: 5.6417nm |
| B046 | VNIR 波段 B046 | 1 | 607.6496nm, FWHM: 5.6412nm |
| B047 | VNIR 波段 B047 | 1 | 612.6584nm, FWHM: 5.6407nm |
| B048 | VNIR 波段 B048 | 1 | 617.667nm, FWHM: 5.6402nm |
| B049 | VNIR 波段 B049 | 1 | 622.6757nm, FWHM: 5.6397nm |
| B050 | VNIR 波段 B050 | 1 | 627.6844nm, FWHM: 5.6393nm |
| B051 | VNIR 波段 B051 | 1 | 632.693nm, FWHM: 5.6388nm |
| B052 | VNIR 波段 B052 | 1 | 637.7017nm, FWHM: 5.6384nm |
| B053 | VNIR 波段 B053 | 1 | 642.7104nm, FWHM: 5.638nm |
| B054 | VNIR 波段 B054 | 1 | 647.7191nm, FWHM: 5.6376nm |
| B055 | VNIR 波段 B055 | 1 | 652.7278nm, FWHM: 5.6372nm |
| B056 | VNIR 波段 B056 | 1 | 657.7365nm, FWHM: 5.6368nm |
| B057 | VNIR 波段 B057 | 1 | 662.7452nm, FWHM: 5.6365nm |
| B058 | VNIR 波段 B058 | 1 | 667.7538nm, FWHM: 5.6361nm |
| B059 | VNIR 波段 B059 | 1 | 672.7626nm, FWHM: 5.6358nm |
| B060 | VNIR 波段 B060 | 1 | 677.7712nm, FWHM: 5.6355nm |
| B061 | VNIR 波段 B061 | 1 | 682.78nm, FWHM: 5.6352nm |
| B062 | VNIR 波段 B062 | 1 | 687.7886nm, FWHM: 5.6349nm |
| B063 | VNIR 波段 B063 | 1 | 692.7974nm, FWHM: 5.6347nm |
| B064 | VNIR 波段 B064 | 1 | 697.806nm, FWHM: 5.6344nm |
| B065 | VNIR 波段 B065 | 1 | 702.8148nm, FWHM: 5.6342nm |
| B066 | VNIR 波段 B066 | 1 | 707.8233nm, FWHM: 5.6339nm |
| B067 | VNIR 波段 B067 | 1 | 712.832nm, FWHM: 5.6337nm |
| B068 | VNIR 波段 B068 | 1 | 717.8408nm, FWHM: 5.6335nm |
| B069 | VNIR 波段 B069 | 1 | 722.8495nm, FWHM: 5.6334nm |
| B070 | VNIR 波段 B070 | 1 | 727.858nm, FWHM: 5.6332nm |
| B071 | VNIR 波段 B071 | 1 | 732.8668nm, FWHM: 5.633nm |
| B072 | VNIR 波段 B072 | 1 | 737.8754nm, FWHM: 5.6329nm |
| B073 | VNIR 波段 B073 | 1 | 742.8842nm, FWHM: 5.6328nm |
| B074 | VNIR 波段 B074 | 1 | 747.8928nm, FWHM: 5.6327nm |
| B075 | VNIR 波段 B075 | 1 | 752.9016nm, FWHM: 5.6326nm |
| B076 | VNIR 波段 B076 | 1 | 757.9102nm, FWHM: 5.6325nm |
| B077 | VNIR 波段 B077 | 1 | 762.9189nm, FWHM: 5.6324nm |
| B078 | VNIR 波段 B078 | 1 | 767.9276nm, FWHM: 5.6324nm |
| B079 | VNIR 波段 B079 | 1 | 772.9364nm, FWHM: 5.6323nm |
| B080 | VNIR 波段 B080 | 1 | 777.945nm, FWHM: 5.6323nm |

## 能拿来做什么

- 做 NEON 站点生态遥感分析。
- 为植被与地形研究提供机载观测数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/neon-prod-earthengine/assets/HSI_REFL/001');
```

- 数据集编号（Earth Engine ID）：`projects/neon-prod-earthengine/assets/HSI_REFL/001`
- 提供方：NEON、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_HSI_REFL_001

## 许可与引用

- 许可：CC0-1.0
- 关键词：airborne, forest, hyperspectral, neon, satellite-imagery, surface-reflectance, vegetation
- 数据引用：See [NEON citation guidelines](https://www.neonscience.org/data-samples/guidelines-policies/citing)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [NEON Canopy Height Model (CHM)](/pages/99d51ae1/)
- [NEON Canopy Nitrogen Content (CNC)](/pages/367cdba3/)
- [NEON RGB Camera Imagery](/pages/703789c5/)
- [NEON Surface Bidirectional Reflectance](/pages/5eca6c2f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
