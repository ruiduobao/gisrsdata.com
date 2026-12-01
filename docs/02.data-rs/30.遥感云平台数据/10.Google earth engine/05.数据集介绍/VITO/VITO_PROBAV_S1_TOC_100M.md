---
title: "PROBA-V C0 冠层顶逐日合成 100 米 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/753dd906/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "esa"
  - "multispectral"
  - "nir"
  - "proba"
  - "probav"
  - "satellite-imagery"
  - "swir"
  - "vito"
---

# PROBA-V C0 冠层顶逐日合成 100 米 [已弃用]

<!-- imgpipe:hero -->
![PROBA-V C0 冠层顶逐日合成 100 米 [已弃用] 示例图](/img/datasets/753dd906.jpg)

*示例图来源：Google Earth Engine 官方数据目录（VITO/PROBAV/S1_TOC_100M），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：PROBA-V C0 Top Of Canopy Daily Synthesis 100m [deprecated]

## 这是什么数据

Proba-V 是一颗负责测绘土地覆盖与植被生长的卫星任务。它旨在为 SPOT-4 与 SPOT-5 任务的 VGT 光学仪器提供连续性。

传感器在三个 VNIR（可见光与近红外）波段与一个 SWIR（短波红外）光谱波段收集数据，视场 2250 公里。全球影像每 2 天以 300 米分辨率生产，每 5 天从星下点观测生产一景 100 米影像。这些影像随后合成，生产此逐日合成数据集。合成与大气校正程序的说明见 [用户手册](https://publications.vito.be/2017-1333-probav-products-user-manual.pdf)。

此数据集中提供的反射率以数字计数（DN）表示，必须按 [用户手册](https://publications.vito.be/2017-1333-probav-products-user-manual.pdf) 第 4.6.1 节的指南转换。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2013 年至 2016 年；分辨率：100 米。
- 时间范围：2013-10-17 至 2016-12-14

## 分辨率与规格

- 空间分辨率：约 100 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| RED | 冠层顶反射率红通道 | 100 | 658nm, FWHM: 82nm |
| NIR | 冠层顶反射率近红外通道 | 100 | 834nm, FWHM: 121nm |
| BLUE | 冠层顶反射率蓝通道 | 100 | 460nm, FWHM: 42nm |
| SWIR | 冠层顶反射率短波红外通道 | 100 | 1610nm, FWHM: 89nm |
| NDVI | 归一化植被指数 | 100 |  |
| SZA | 太阳天顶角 | 100 |  |
| SAA | 太阳方位角 | 100 |  |
| SWIRVAA | SWIR 探测器观测方位角 | 100 |  |
| SWIRVZA | SWIR 探测器观测天顶角 | 100 |  |
| VNIRVAA | VNIR 探测器观测方位角 | 100 |  |
| VNIRVZA | VNIR 探测器观测天顶角 | 100 |  |
| SM | 质量/信息波段。 | 100 |  |
| TIME | 自此镶嵌图影像收集开始以来经过的时间 | 100 |  |

## 能拿来做什么

- 做植被生长与土地覆盖监测。
- 计算 NDVI 等植被指数。
- 做多时相地表反射率分析。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('VITO/PROBAV/S1_TOC_100M');
```

- 数据集编号（Earth Engine ID）：`VITO/PROBAV/S1_TOC_100M`
- 提供方：Vito / ESA、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/VITO_PROBAV_S1_TOC_100M

## 许可与引用

- 许可：proprietary
- 关键词：esa, multispectral, nir, proba, probav, satellite-imagery, swir, vito
- 数据引用：Copyright ESA-BELSPO, produced by Vito

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：SZA = deg；SAA = deg；SWIRVAA = deg；SWIRVZA = deg；VNIRVAA = deg；VNIRVZA = deg；TIME = min。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2013-10-17 至 2016-12-14。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：110.4 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 波段中心波长：RED 0.658 µm；NIR 0.834 µm；BLUE 0.46 µm；SWIR 1.61 µm。〔来源：STAC summaries.eo:bands 的 center_wavelength〕
- 官方推荐可视化参数：False Color（波段 RED/NIR/BLUE，拉伸 20 – 2000）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：PROBA-V 300m and 100m data are freely available for data older than 1 month.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = C0；latest-version: VITO_PROBAV_C1_S1_TOC_100M；successor-version: VITO_PROBAV_C1_S1_TOC_100M。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Vito / ESA（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/VITO/VITO_PROBAV_S1_TOC_100M.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [PROBA-V C1 Top Of Canopy Daily Synthesis 100m](/pages/b9142c69/)
- [PROBA-V C1 Top Of Canopy Daily Synthesis 333m](/pages/bfc1fc5c/)
- [PROBA-V C0 Top Of Canopy Daily Synthesis 333m [deprecated]](/pages/d6873dcd/)
- [2000 年格陵兰镶嵌影像——格陵兰冰制图项目（GIMP）](/pages/c8cdeaa2/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
