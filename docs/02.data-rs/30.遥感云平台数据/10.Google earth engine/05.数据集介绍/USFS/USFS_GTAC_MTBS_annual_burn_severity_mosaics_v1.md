---
title: "燃烧严重度趋势监测（MTBS）燃烧严重度影像"
date: 2026-11-03 12:00:00
permalink: /pages/115be36e/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "eros"
  - "fire"
  - "forest"
  - "gtac"
  - "landcover"
  - "landsat-derived"
  - "mtbs"
  - "redcastle-resources"
  - "usda"
  - "usfs"
  - "usgs"
---

# 燃烧严重度趋势监测（MTBS）燃烧严重度影像

<!-- imgpipe:hero -->
![燃烧严重度趋势监测（MTBS）燃烧严重度影像 示例图](/img/datasets/115be36e.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USFS/GTAC/MTBS/annual_burn_severity_mosaics/v1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Monitoring Trends in Burn Severity (MTBS) Burn Severity Images

## 这是什么数据

燃烧严重度镶嵌图由所有当前已完成的 MTBS 火灾的 MTBS 燃烧严重度类别专题栅格影像组成，覆盖美国大陆、阿拉斯加、夏威夷与波多黎各。镶嵌燃烧严重度影像由 US State 与美国大陆按年汇编。燃烧严重度趋势监测（MTBS）是一个跨机构计划，目标是自 1984 年至今一致地制图美国所有土地大火的燃烧严重度与范围。这包括美国西部 1000 英亩或更大的所有火灾与美国东部 500 英亩或更大的所有火灾（原文作「Unites States」，拼写之误）。覆盖范围包括美国大陆、阿拉斯加、夏威夷与波多黎各。

该计划由美国地质调查局地球资源观测与科学中心（EROS）与 USDA 林务局地理空间技术与应用中心（GTAC）执行。MTBS 于 2005 年首次启动，主要为满足野外火灾领导委员会（WFLC）的信息需求。当时的首要目标是为 WFLC 提供数据，以监测十年国家火灾计划的有效性。该计划的范围自启动以来不断扩大，为广泛用户提供数据。这些用户包括 WFLC 等专注于实施与监测国家火灾管理战略的国家决策者；国家森林、公园及其他联邦与部落土地等受益于 GIS 就绪地图与数据可用性的外业管理单位；LANDFIRE 等在自身工作中利用燃烧严重度数据的其他联邦土地覆盖制图计划；以及对大地理与时间范围火灾严重度数据感兴趣的学术与机构研究实体。

MTBS 数据免费向公众提供，通过利用包括 USGS 与 NASA 联合开发与管理的 Landsat 卫星计划在内的其他国家计划生成。Landsat 数据通过标准化、一致的方法分析，生成追溯到 1984 年的 30 米分辨率产品。该计划最大的优势之一是数据产品的一致性，这离不开世界上最大的历史 Landsat 档案。

更多信息可访问 [MTBS 项目网站](https://www.mtbs.gov)。

也可访问 [MTBS 数据浏览器](https://apps.fs.usda.gov/lcms-viewer/mtbs.html) 了解更多并与数据交互。

## 覆盖范围与时间

- 覆盖范围：空间：美国（含阿拉斯加、夏威夷、波多黎各）；时间：1984 年至今；分辨率：30 米。
- 时间范围：1984-01-01 至 2024-12-31

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Severity | 燃烧严重度图层是专题影像，将严重度描绘为未燃到低、低、中、高与绿度增加（火后植被响应增加）。该图层还可能有第六个类别，表示云、阴影、大水体或景观上其他错误影响严重度分类的要素的掩膜。 | 30 |  |

## 能拿来做什么

- 做大火燃烧严重度制图与趋势分析。
- 为火后恢复与燃料管理提供严重度数据。
- 评估火灾对生态系统的影响。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USFS/GTAC/MTBS/annual_burn_severity_mosaics/v1');
```

- 数据集编号（Earth Engine ID）：`USFS/GTAC/MTBS/annual_burn_severity_mosaics/v1`
- 提供方：Monitoring Trends in Burn Severity (MTBS)、USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)、United States Geological Survey (USGS) Earth Resources Observation and Science (EROS) Center、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_MTBS_annual_burn_severity_mosaics_v1

## 许可与引用

- 许可：proprietary
- 关键词：eros, fire, forest, gtac, landcover, landsat-derived, mtbs, redcastle-resources, usda, usfs, usgs
- 数据引用：USDA Forest Service/US Geological Survey. Monitoring Trends in Burn
Severity Thematic Burn Severity. Salt Lake City, Utah/Sioux Falls,
South Dakota


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -135.286° 至 -56.4463°，纬度 20.3838° 至 52.4594°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1984-01-01 至 2024-12-31。〔来源：STAC extent.temporal.interval〕
- 官方推荐可视化参数：Severity（波段 Severity，拉伸 0 – 6，调色板 000000, 006400, 7fffd4, ffff00, ff0000, 7fff00, ffffff）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the following citation: USDA Forest Service/US Geological Survey. Monitoring Trends in Burn Severity Thematic Burn Severity. Salt Lake City, Utah/Sioux Falls, South Dakota（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = v1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Monitoring Trends in Burn Severity (MTBS)（许可方、生产方）；USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)（许可方、生产方）；United States Geological Survey (USGS) Earth Resources Observation and Science (EROS) Center（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USFS/USFS_GTAC_MTBS_annual_burn_severity_mosaics_v1.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [MTBS Burned Area Boundaries](/pages/05ae8a87/)
- [FIRMS：资源管理火灾信息系统](/pages/4ae50fa9/)
- [FireCCI51：MODIS Fire_cci 过火面积像元产品（5.1 版）](/pages/2a6e2416/)
- [GOES-16 FDCC 系列 ABI 二级火/热点特征 CONUS](/pages/fdfe82fc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
