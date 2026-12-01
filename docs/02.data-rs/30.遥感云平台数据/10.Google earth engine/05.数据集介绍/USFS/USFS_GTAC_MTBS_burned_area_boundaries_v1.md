---
title: "MTBS 过火区边界"
date: 2026-11-03 12:00:00
permalink: /pages/05ae8a87/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "burnseverity"
  - "eros"
  - "fire"
  - "gtac"
  - "mtbs"
  - "prescribedfire"
  - "table"
  - "usda"
  - "usfs"
  - "usgs"
  - "wildfire"
---

# MTBS 过火区边界

<!-- imgpipe:hero -->
![MTBS 过火区边界 示例图](/img/datasets/05ae8a87.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USFS/GTAC/MTBS/burned_area_boundaries/v1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MTBS Burned Area Boundaries

## 这是什么数据

[燃烧严重度趋势监测（MTBS）](https://www.mtbs.gov/project-overview)过火区边界数据集包含所有当前已完成的 MTBS 火灾的过火区范围多边形，覆盖美国大陆、阿拉斯加、夏威夷与波多黎各。

下文中 NBR 指「归一化燃烧比」，dNBR 指「差值 NBR」，即「火前 NBR − 火后 NBR」。

关于阈值的说明：

* 可用时使用 dNBR，但有时必须使用 NBR。* 在此情况下，NBR 与 dNBR 呈反比关系 * 因此，阈值根据输入数据类型与数据范围两者确定 * 9999 与 -9999 是填充值，表示分析人员未使用阈值的情况（例如，低严重度事件不值得使用高严重度阈值）。* 在某些情况下输入的是 999 与 -999（而非 9999 与 -9999）。燃烧严重度趋势监测（MTBS）是一个跨机构计划，目标是自 1984 年至今一致地制图美国所有土地大火的燃烧严重度与范围。这包括美国西部 1000 英亩或更大的所有火灾与美国东部 500 英亩或更大的所有火灾。覆盖范围包括美国大陆、阿拉斯加、夏威夷与波多黎各。

该计划由美国地质调查局地球资源观测与科学中心（EROS）与 USDA 林务局地理空间技术与应用中心（GTAC）执行。MTBS 于 2005 年首次启动，主要为满足野外火灾领导委员会（WFLC）的信息需求。当时的首要目标是为 WFLC 提供数据，以监测十年国家火灾计划的有效性。该计划的范围自启动以来不断扩大，为广泛用户提供数据。这些用户包括 WFLC 等专注于实施与监测国家火灾管理战略的国家决策者；国家森林、公园及其他联邦与部落土地等受益于 GIS 就绪地图与数据可用性的外业管理单位；LANDFIRE 等在自身工作中利用燃烧严重度数据的其他联邦土地覆盖制图计划；以及对大地理与时间范围火灾严重度数据感兴趣的学术与机构研究实体。

MTBS 数据免费向公众提供，通过利用包括 USGS 与 NASA 联合开发与管理的 Landsat 卫星计划在内的其他国家计划生成。Landsat 数据通过标准化、一致的方法分析，生成追溯到 1984 年的 30 米分辨率产品。该计划最大的优势之一是数据产品的一致性，这离不开世界上最大的历史 Landsat 档案。

更多信息可访问 [MTBS 项目网站](https://www.mtbs.gov)。

也可访问 [MTBS 数据浏览器](https://apps.fs.usda.gov/lcms-viewer/mtbs.html) 了解更多并与数据交互。

## 覆盖范围与时间

- 覆盖范围：空间：美国（含阿拉斯加、夏威夷、波多黎各）；时间：1984 年至今；类型：矢量/表格。
- 时间范围：1984-01-01 至 2024-12-31

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| Asmnt_Type | STRING | 评估类型：使用哪种制图策略？「SS」指「单景」，即只使用火后影像的制图。* Initial * Extended * Initial (SS) * Extended (SS) |
| BurnBndAc | INT | 燃烧边界英亩数。 |
| BurnBndLat | STRING | 过火区边界质心的纬度。 |
| BurnBndLon | STRING | 过火区边界质心的经度。 |
| Comment | STRING | 勾绘周界的注释。 |
| dNBR_offst | INT | 分析人员计算的 dNBR 偏移。 |
| dNBR_stdDv | INT | 分析人员计算的标准差偏移（原文作「the the」，衍字）。 |
| Event_ID | STRING | 每个事件的唯一标识符（21 个字符）。每次创建或更新事件时，根据源数据（ICS209、FedFire 等）使用州、点火点经纬度坐标（ig_lat、ig_long）计算。注意：经度小于 100° 时加前导零以保持 21 个字符。 |
| High_T | INT | 高阈值：dNBR 值高于此值、或 NBR 值低于此值时，分析人员认为火灾为高严重度。 |
| Ig_Date | INT | 点火日期，以 Unix 纪元时间计（自 1970-01-01T00:00:00Z 起的毫秒数）。 |
| IncGreen_T | INT | 绿度增加阈值：dNBR 值高于此值、或 NBR 值低于此值时，分析人员认为区域绿度增加。 |
| Incid_Name | STRING | 事件名称：事件的通用名或「UNNAMED」。 |
| Incid_Type | STRING | 事件类型：* Wildfire * Prescribed Fire * Wildland Fire Use * Unknown |
| irwinID | STRING | 在 [IRWIN](https://www.forestsandrangelands.gov/WFIT/applications/IRWIN/background.shtml) 中赋予每个事件记录的唯一字母数字标识符，或空字符串。 |
| Low_T | INT | 低阈值：dNBR 值高于此值、或 NBR 值低于此值时，分析人员认为火灾为低严重度。 |
| Map_ID | INT | 制图 ID（特定制图活动的 ID）。 |
| Map_Prog | STRING | 制图计划：此制图活动由哪个计划完成？例如 `MTBS` |
| Mod_T | INT | 中阈值：dNBR 值高于此值、或 NBR 值低于此值时，分析人员认为火灾为中严重度。 |
| NoData_T | INT | 无数据阈值：dNBR 值高于此值、或 NBR 值低于此值时，分析人员认为火灾表示无数据。 |
| Perim_ID | STRING | 周界景的景 ID。周界景是为帮助分析人员更好地识别火灾周界而选择的景。仅当火前与火后景不足以定义周界时才选择周界景。 |
| Post_ID | STRING | 火前（原文如此，疑为火后）景的景 ID。若制图时没有可用的火前（原文如此）景，制图分析人员使用火后景的 NBR 计算严重度。 |
| Pre_ID | STRING | 火前（原文如此）景的景 ID 或空字符串。 |

## 能拿来做什么

- 做大火燃烧严重度制图与趋势分析。
- 为火后恢复与燃料管理提供严重度数据。
- 评估火灾对生态系统的影响。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('USFS/GTAC/MTBS/burned_area_boundaries/v1');
```

- 数据集编号（Earth Engine ID）：`USFS/GTAC/MTBS/burned_area_boundaries/v1`
- 提供方：Monitoring Trends in Burn Severity (MTBS)、USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)、United States Geological Survey (USGS) Earth Resources Observation and Science (EROS) Center、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_MTBS_burned_area_boundaries_v1

## 许可与引用

- 许可：proprietary
- 关键词：burnseverity, eros, fire, gtac, mtbs, prescribedfire, table, usda, usfs, usgs, wildfire
- 数据引用：USDA Forest Service;US Geological Survey. Monitoring Trends in Burn
Severity Thematic Burn Severity. Salt Lake City, Utah;Sioux Falls,
South Dakota


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 -64.435°，纬度 19° 至 71.567°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1984-01-01 至 2024-12-31。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the following citation: USDA Forest Service/US Geological Survey. Monitoring Trends in Burn Severity Thematic Burn Severity. Salt Lake City, Utah/Sioux Falls, South Dakota（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = v1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Monitoring Trends in Burn Severity (MTBS)（许可方、生产方）；USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)（许可方、生产方）；United States Geological Survey (USGS) Earth Resources Observation and Science (EROS) Center（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USFS/USFS_GTAC_MTBS_burned_area_boundaries_v1.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Monitoring Trends in Burn Severity (MTBS) Burn Severity Images](/pages/115be36e/)
- [FIRMS：资源管理火灾信息系统](/pages/4ae50fa9/)
- [FireCCI51：MODIS Fire_cci 过火面积像元产品（5.1 版）](/pages/2a6e2416/)
- [GOES-16 FDCC 系列 ABI 二级火/热点特征 CONUS](/pages/fdfe82fc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
