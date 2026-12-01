---
title: "USFS 树冠覆盖 v2021-4（CONUS 与 OCONUS）[已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/cd1e5dd8/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "forest"
  - "forest-biomass"
  - "gtac"
  - "landsat-derived"
  - "redcastle-resources"
  - "usda"
  - "usfs"
  - "usgs"
---

# USFS 树冠覆盖 v2021-4（CONUS 与 OCONUS）[已弃用]

<!-- imgpipe:hero -->
![USFS 树冠覆盖 v2021-4（CONUS 与 OCONUS）[已弃用] 示例图](/img/datasets/cd1e5dd8.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2021_REL/TCC/v2021-4），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USFS Tree Canopy Cover v2021-4 (CONUS and OCONUS) [deprecated]

## 这是什么数据

本产品是树冠覆盖（TCC）数据套件的一部分。它包括每年的建模 TCC、标准误差（SE）与国家土地覆盖数据库（NLCD）的 TCC 数据。由美国农业部林务局（USFS）生产的 TCC 数据包含在多分辨率土地特征（MRLC）联盟中，该联盟是由美国地质调查局（USGS）管理的国家土地覆盖数据库（NLCD）项目的一部分。

科学 TCC 产品与 NLCD TCC 是 USFS 生产的基于遥感的地图产出。科学 TCC 与 NLCD TCC 的目标是开发一种一致的方法，使用 TCC 制图的最新技术与进展，生产美国本土（CONUS）与阿拉斯加东南部、夏威夷与波多黎各-美属维尔京群岛（OCONUS）的 TCC「最佳可用」图。

模型产出包括科学 TCC、科学 SE 与 NLCD TCC。科学 TCC 与 SE 包括 2008 至 2021 年的数据。NLCD TCC 包括 2011 至 2021 年的数据，2008、2009 与 2010 年数据被完全掩膜。

*科学 TCC 是原始的直接模型产出。

*科学 SE 是所有回归树预测值的模型标准差。*NLCD TCC 产品对年度科学 TCC 影像做进一步后处理，包括若干掩膜（水与非树木农业）、滤波与最小制图单元（MMU）例程，以及减少年际噪声、返回更长持续时间趋势的过程。

每景影像包括一个数据掩膜波段，有三个值，分别表示无数据区域（0）、已制图的树冠覆盖（1）与非处理区域（2）。非处理区域是研究区内没有无云或无云影数据的像元。无数据与非处理区域像元在 TCC 与 SE 影像中被掩膜。

由于 CONUS 面积大、生态过渡带种类多，CONUS 建模被分为 54 个 480 × 480 公里的分幅。对每个分幅，使用 2011 年拟合的 LandTrendr、2011 年 CDL 与地形数据构建一个独特的随机森林模型。所有属于可用于模型校准的 70% 参考数据、且与中心分幅周围 5 × 5 窗口内分幅相交的参考数据，都用于训练随机森林模型。然后将该模型应用于中心分幅。对 OCONUS，每个研究区应用一个模型，不使用分幅。

TCC 模型的预测图层包括 LandTrendr 的产出与地形信息。这些组成部分都使用 Google Earth Engine 访问与处理（Gorelick 等，2017）。

为生产 LandTrendr 的年度合成，使用了 USGS Collection 2 Landsat Tier 1 与 Sentinel-2A、2B 的 1C 级大气顶反射率数据。cFmask 云掩膜算法（Foga 等，2017）是 Fmask 2.0（Zhu 与 Woodcock，2012）的实现（仅 Landsat），cloudScore（Chastain 等，2019）（仅 Landsat）与 s2cloudless（Sentinel-Hub，2021）（仅 Sentinel-2）用于掩膜云，TDOM（Chastain 等，2019）用于掩膜云影（Landsat 与 Sentinel-2）。对 LandTrendr，然后计算年度中值合成（medoid），将每年的无云与无云影值汇总为单个合成。

合成时间序列使用 LandTrendr 做时间分割（Kennedy 等，2010；Kennedy 等，2018；Cohen 等，2018）。

原始合成值、LandTrendr 拟合值、成对差异、段持续时间、变化幅度与斜率，连同来自 10 米 USGS 三维高程计划（3DEP）数据（U.S. Geological Survey，2019）的高程、坡度、坡向正弦与坡向余弦，被用作随机森林（Breiman，2001）模型的自变量预测器。

参考数据收集自 USFS 森林清查与分析（FIA）的照片解译 TCC 数据，用于逐像元做全覆盖 TCC 预测。

**其他资源**

方法与精度评估的更详细信息请见 [TCC 方法简报](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/docs/TCC_v2021-4_Methods.pdf)，数据下载、元数据与支持文档见 [TCC 地理数据交换站](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/)。

有任何问题或具体数据请求，请联系 [sm.fs.tcc@usda.gov](mail to:sm.fs.tcc@usda.gov)。

* **Breiman, L., 2001.**
Random Forests. In Machine Learning. *Springer*,
45: 5-32
[doi:10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324)

* **Chastain, R., Housman, I., Goldstein, J., Finco, M., and Tenneson, K., 2019.**
Empirical cross sensor comparison of Sentinel-2A and 2B MSI, Landsat-8 OLI, and Landsat-7 ETM
top of atmosphere spectral characteristics over the conterminous United States. In Remote
Sensing of Environment. *Science Direct*,
221: 274-285
[doi:10.1016/j.rse.2018.11.012](https://doi.org/10.1016/j.rse.2018.11.012)

* **Cohen, W. B., Yang, Z., Healey, S. P., Kennedy, R. E., and Gorelick, N., 2018.**
A LandTrendr multispectral ensemble for forest disturbance detection. In Remote Sensing of
Environment. *Science Direct*,
205: 131-140
[doi:10.1016/j.rse.2017.11.015](https://doi.org/10.1016/j.rse.2017.11.015)

* **Foga, S., Scaramuzza, P.L., Guo, S., Zhu, Z., Dilley, R.D., Beckmann,
T., Schmidt, G.L., Dwyer, J.L., Hughes, M.J., Laue, B., 2017.** Cloud
detection algorithm comparison and validation for operational Landsat data
products. In Remote Sensing of Environment.  *Science Direct*, 194: 379-390
[doi:10.1016/j.rse.2017.03.026](http://doi.org/10.1016/j.rse.2017.03.026)

* **U.S. Geological Survey, 2019.** USGS 3D Elevation Program Digital Elevation 
Model, accessed August 2022 at https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_10m

* **Kennedy, R. E., Yang, Z., and Cohen, W. B., 2010.**
Detecting trends in forest disturbance and recovery using yearly Landsat time series: 1.
LandTrendr - Temporal segmentation algorithms. In Remote Sensing of Environment.
*Science Direct*,
114(12): 2897-2910
[doi:10.1016/j.rse.2010.07.008](https://doi.org/10.1016/j.rse.2010.07.008)

* **Kennedy, R., Yang, Z., Gorelick, N., Braaten, J., Cavalcante, L., Cohen, W., and Healey, S., 2018.**
Implementation of the LandTrendr Algorithm on Google Earth Engine. In Remote Sensing. *MDPI*,
10(5): 691
[doi:10.3390/rs10050691](https://doi.org/10.3390/rs10050691)

* **Sentinel-Hub, 2021.**
Sentinel 2 Cloud Detector. [Online].
Available at: [https://github.com/sentinel-hub/sentinel2-cloud-detector](https://github.com/sentinel-hub/sentinel2-cloud-detector)

* **Zhu, Z., and Woodcock, C. E., 2012.**. 
Object-based cloud and cloud shadow detection in Landsat imagery. In Remote Sensing of
Environment. *Science Direct*, 
118: 83-94
[doi:10.1016/j.rse.2011.10.028](https://doi.org/10.1016/j.rse.2011.10.028)

## 覆盖范围与时间

- 覆盖范围：空间：美国本土与本土以外地区；时间：2008 年至 2021 年（逐年）；分辨率：30 米。
- 时间范围：2008-06-01 至 2021-09-30

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Science_Percent_Tree_Canopy_Cover | 原始的直接模型产出。每个像元有每年的平均预测树冠覆盖值。 | 30 |  |
| Science_Percent_Tree_Canopy_Cover_Standard_Error | 所有回归树预测值的标准差，我们称之为标准误差。每个像元有每年的标准误差。 | 30 |  |
| NLCD_Percent_Tree_Canopy_Cover | 为生产 NLCD 树冠覆盖，对直接模型产出应用后处理工作流，识别非树木像元值并将其设为百分之零的树冠覆盖。NLCD 树冠覆盖数据在 2008、2009 与 2010 年被完全掩膜。 | 30 |  |
| data_mask | 三个值，分别表示无数据区域、已制图的树冠覆盖与非处理区域。非处理区域是研究区内像元没有可用的无云或无云影数据来生产产出之处。 | 30 |  |

## 能拿来做什么

- 做树冠覆盖制图与变化分析。
- 为森林监测提供 TCC 与不确定性。
- 评估森林冠层长期趋势。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2021_REL/TCC/v2021-4');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2021_REL/TCC/v2021-4`
- 提供方：USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2021_REL_TCC_v2021-4

## 许可与引用

- 许可：proprietary
- 关键词：forest, forest-biomass, gtac, landsat-derived, redcastle-resources, usda, usfs, usgs
- 数据引用：USDA Forest Service. 2023. USFS Tree Canopy Cover v2021.4
(Conterminous United States and Southeastern Alaska).
Salt Lake City, Utah.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：Science_Percent_Tree_Canopy_Cover = %；Science_Percent_Tree_Canopy_Cover_Standard_Error = %；NLCD_Percent_Tree_Canopy_Cover = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -135.286° 至 -56.4463°，纬度 20.3838° 至 52.4594°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2008-06-01 至 2021-09-30。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：tccViz（波段 Science_Percent_Tree_Canopy_Cover，拉伸 0 – 100，调色板 14 色）；seViz（波段 Science_Percent_Tree_Canopy_Cover_Standard_Error，拉伸 0 – 4000，调色板 000000, FFFFFF）；nlcdViz（波段 NLCD_Percent_Tree_Canopy_Cover，拉伸 0 – 100，调色板 14 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the following citation: USDA Forest Service. 2023. USFS Tree Canopy Cover v2021.4 (Conterminous United States and Southeastern Alaska). Salt Lake City, Utah.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = v2021-4；latest-version: projects_gtac-data-publish_assets_TCC_Product_Version_2025-6；successor-version: USGS_NLCD_RELEASES_2023_REL_TCC_v2023-5。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2021_REL_TCC_v2021-4.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
