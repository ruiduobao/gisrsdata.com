---
title: "SOLUS：美国本土 100 米分辨率土壤性质"
date: 2026-11-03 12:00:00
permalink: /pages/db424aa2/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "soil"
  - "usda"
---

# SOLUS：美国本土 100 米分辨率土壤性质

<!-- imgpipe:hero -->
![SOLUS：美国本土 100 米分辨率土壤性质 示例图](/img/datasets/db424aa2.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USDA/SOLUS100/V0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：SOLUS: Soil properties of the conterminous United States at 100-m resolution

## 这是什么数据

SOLUS（美国土壤景观）是国家合作土壤调查开发的全国图产品，专注于提供一套一致的空间连续土壤性质图，以支持大范围土壤调查与土地利用决策。SOLUS 图使用数字土壤制图框架，将多源土壤调查数据与环境协变量数据和机器学习结合。SOLUS100 为 100 米空间分辨率。每个 100 米栅格像元代表地面上 100 米 × 100 米的正方形，土壤性质值在七个深度估算：0、5、15、30、60、100 与 150 厘米。

它提供土壤有机碳、容重、pH、质地组分（黏粒、粉粒、砂粒）、碳酸钙当量与至任意岩性接触面（如基岩）深度的估算。

每个土壤性质在本集合中由单独的影像表示。除至任意岩性接触面深度外，每个土壤性质在 7 个深度提供波段：0、5、15、30、60、100 与 150 厘米。每个深度提供 4 个图层：预测值、95% 置信下限、95% 置信上限与相对性质指数。对至任意岩性接触面深度，单景影像提供以厘米表示深度的 4 个图层。

影像 ID 对应土壤性质：

* `soc`：土壤有机碳（%）；* `bd`：容重（g/cm^3）；* `phh2o`：水中 pH；* `claytotal`：黏粒（%）；* `silttotal`：粉粒（%）；* `sandtotal`：砂粒（%）；* `caco3`：碳酸钙（%）；* `anylithicdpt`：至任意岩性接触面深度（厘米）

## 覆盖范围与时间

- 覆盖范围：空间：美国本土；时间：2023 年；分辨率：100 米。
- 时间范围：2023-12-15 至 2024-01-01

## 分辨率与规格

- 空间分辨率：约 100 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| r_0_cm_p | 0 厘米深度土壤性质的预测值 | 100 |  |
| r_0_cm_l | 0 厘米深度土壤性质的 95% 置信下限 | 100 |  |
| r_0_cm_h | 0 厘米深度土壤性质的 95% 置信上限 | 100 |  |
| r_0_cm_rpi | 0 厘米深度土壤性质的相对性质指数 | 100 |  |
| r_5_cm_p | 5 厘米深度土壤性质的预测值 | 100 |  |
| r_5_cm_l | 5 厘米深度土壤性质的 95% 置信下限 | 100 |  |
| r_5_cm_h | 5 厘米深度土壤性质的 95% 置信上限 | 100 |  |
| r_5_cm_rpi | 5 厘米深度土壤性质的相对性质指数 | 100 |  |
| r_15_cm_p | 15 厘米深度土壤性质的预测值 | 100 |  |
| r_15_cm_l | 15 厘米深度土壤性质的 95% 置信下限 | 100 |  |
| r_15_cm_h | 15 厘米深度土壤性质的 95% 置信上限 | 100 |  |
| r_15_cm_rpi | 15 厘米深度土壤性质的相对性质指数 | 100 |  |
| r_30_cm_p | 30 厘米深度土壤性质的预测值 | 100 |  |
| r_30_cm_l | 30 厘米深度土壤性质的 95% 置信下限 | 100 |  |
| r_30_cm_h | 30 厘米深度土壤性质的 95% 置信上限 | 100 |  |
| r_30_cm_rpi | 30 厘米深度土壤性质的相对性质指数 | 100 |  |
| r_60_cm_p | 60 厘米深度土壤性质的预测值 | 100 |  |
| r_60_cm_l | 60 厘米深度土壤性质的 95% 置信下限 | 100 |  |
| r_60_cm_h | 60 厘米深度土壤性质的 95% 置信上限 | 100 |  |
| r_60_cm_rpi | 60 厘米深度土壤性质的相对性质指数 | 100 |  |
| r_100_cm_p | 100 厘米深度土壤性质的预测值 | 100 |  |
| r_100_cm_l | 100 厘米深度土壤性质的 95% 置信下限 | 100 |  |
| r_100_cm_h | 100 厘米深度土壤性质的 95% 置信上限 | 100 |  |
| r_100_cm_rpi | 100 厘米深度土壤性质的相对性质指数 | 100 |  |
| r_150_cm_p | 150 厘米深度土壤性质的预测值 | 100 |  |
| r_150_cm_l | 150 厘米深度土壤性质的 95% 置信下限 | 100 |  |
| r_150_cm_h | 150 厘米深度土壤性质的 95% 置信上限 | 100 |  |
| r_150_cm_rpi | 150 厘米深度土壤性质的相对性质指数 | 100 |  |
| r_cm_p | 至任意岩性接触面深度的预测值（厘米） | 100 |  |
| r_cm_l | 至任意岩性接触面深度的 95% 置信下限（厘米） | 100 |  |
| r_cm_h | 至任意岩性接触面深度的 95% 置信上限（厘米） | 100 |  |
| r_cm_rpi | 至任意岩性接触面深度的相对性质指数 | 100 |  |

## 能拿来做什么

- 做土壤有机碳储量与碳核算。
- 为精准农业提供土壤性质底图。
- 支撑土地利用决策与土壤调查。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USDA/SOLUS100/V0');
```

- 数据集编号（Earth Engine ID）：`USDA/SOLUS100/V0`
- 提供方：USDA-ARS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USDA_SOLUS100_V0

## 许可与引用

- 许可：proprietary
- 关键词：soil, usda
- 数据引用：Nauman, T. W., Kienast-Brown, S., Roecker, S. M., Brungard, C., White,
D., Philippe, J., & Thompson, J. A. (2024). Soil landscapes of the
United States (SOLUS): developing predictive soil property maps of the
conterminous United States using hybrid training sets. Soil Science
Society of America Journal, 1-20.
[doi:10.1002/saj2.20769](https://doi.org/10.1002/saj2.20769)

- DOI：10.1002/saj2.20769

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：r_cm_p = cm；r_cm_l = cm；r_cm_h = cm。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -125° 至 -66°，纬度 24° 至 50°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2023-12-15 至 2024-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：100 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Soil Organic Carbon（波段 r_0_cm_p，拉伸 0 – 2000）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The SOLUS dataset is in the public domain and is available without restriction on use or distribution.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA-ARS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USDA/USDA_SOLUS100_V0.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [NLDAS-2：北美陆地数据同化系统强迫场](/pages/4a88073a/)
- [OpenLandMap 33kPa 土壤含水量（田间持水量）](/pages/cf9a4017/)
- [OpenLandMap USDA 土壤分类大土类](/pages/cea3aca8/)
- [OpenLandMap 土壤 pH（H2O）](/pages/781eee94/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
