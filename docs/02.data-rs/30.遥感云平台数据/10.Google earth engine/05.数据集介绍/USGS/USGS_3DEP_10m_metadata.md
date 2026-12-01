---
title: "USGS 3DEP 国家地图空间元数据 1/3 角秒（10 米）"
date: 2026-11-03 12:00:00
permalink: /pages/6e165cb1/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "3dep"
  - "elevation-topography"
  - "table"
  - "usgs"
---

# USGS 3DEP 国家地图空间元数据 1/3 角秒（10 米）

<!-- imgpipe:hero -->
![USGS 3DEP 国家地图空间元数据 1/3 角秒（10 米） 示例图](/img/datasets/6e165cb1.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/3DEP/10m_metadata），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USGS 3DEP National Map Spatial Metadata 1/3 Arc-Second (10m)

## 这是什么数据

这是一个包含 [3DEP 10 米 DEM 资产](USGS_3DEP_10m) 元数据的表。

工作单元范围空间元数据（WESM）包含当前的激光雷达数据可用性与激光雷达项目的基本信息，包括激光雷达质量等级、数据获取日期与项目级元数据的链接。

更多细节见[本文档](https://prd-wret.s3.us-west-2.amazonaws.com/assets/palladium/production/atoms/files/3DEP_Spatial_Metadata_Glossary_0.pdf)（取自[此页面](https://www.usgs.gov/media/files/3dep-spatial-metadata-glossary)）。

数据集由 [Farmers Business Network](https://fbn.com) 上传。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：1998 年至 2020 年；类型：矢量/表格。
- 时间范围：1998-08-16 至 2020-05-06

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| abspts | INT | 样本量。恒为 0 |
| absx | INT | X 向绝对精度。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 2（Digital Elevation Models, USGS, 1993）。更多信息见《数字高程模型标准》。不可用时填 0。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| absy | INT | Y 向绝对精度。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 2（Digital Elevation Models, USGS, 1993）。更多信息见《数字高程模型标准》。不可用时填 0。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| absz | INT | Z 向绝对精度。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 2（Digital Elevation Models, USGS, 1993）。更多信息见《数字高程模型标准》。不可用时填 0。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| demname | STRING | 数据名称。被改编纳入高程图层的原始项目名称。此字段格式最常见为下划线分隔的三部分：PRIMARYSTATE、BRIEF-PROJECT-DESCRIPTION、YEAR |
| freetext | STRING | 自由文本描述。对源自标准 USGS 纸质地图系列的 DEM，此字段是源 DEM 文件的前 136 字节，包括图幅名、自由格式文本与处理字段。此字段可能包含其他信息，但自由文本字段的使用没有标准。示例：NORTH CHINOOK RESERVOIR, MT -VDYA 1-09 9/06/75 WILD A-7 60000 4 - 10915 0.0000 4845 0.00002。2014 年 4 月 1 日之后引入的 DEM 此字段不再填充。 |
| hdatum | INT | 水平基准。有效值：0 未知；27 北美基准 1927（NAD 27）；83 北美基准 1983（NAD 83）；72 世界大地系统 1972（WGS 72）；84 世界大地系统 1984（WGS 84）；99 其他 |
| horizres_m | DOUBLE | 源 DEM 的水平分辨率。用于生产高程产品的原始 DEM 的水平分辨率（x、y），以米表示。不论源 DEM 的水平单位，此字段以通用单位米表示，以便更有意义地比较与简化查询。这是 2014 年 4 月 1 日之后用于生产高程产品的 DEM 的空间元数据 shapefile 中的新字段。2014 年 3 月 31 日之前用于生产高程产品的 DEM，此字段填 -100。 |
| i_date | INT | 数据检查日期。对源自标准 USGS 纸质地图系列的 DEM，此字段是源 DEM 的 A 型记录数据元素 22：DEM 编辑系统（DES）检查日期（Digital Elevation Models, USGS, 1993）。一些标准 DEM 未提供此信息。格式为 YYYY 或 YYMM。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| lrlat | DOUBLE | 纬度南界。 |
| lrlon | DOUBLE | 经度东界。 |
| meta_p_are | INT | 未知 |
| meta_p_per | INT | 未知 |
| pdevice | STRING | 生产设备。用于汇编源 DEM 的仪器名称。此字段主要对人工轮廓法生产的 DEM 有意义（PMETHOD = 2）。2014 年 4 月 1 日之后引入的 DEM 此字段不再填充。已识别仪器清单见原文（Wild A-7、Wild AG-1、OMI AS11A、Zeiss C100、GPM、KELSH、SRTM、ADS40 等立体测图仪与系统）。 |
| pmethod | INT | 生产方法。用于汇编或捕获源 DEM 的方法。PMETHOD 的更多信息见 Digital Elevation Models (USGS, 1993)。有效代码：0 未知；1 电子影像相关（特指 GPM II）；2 人工轮廓法；3 DLG2DEM；4 DCASS；5 LT4X；6 复杂多项式插值（如 ANUDEM）；7 激光雷达；8 摄影测量质量点与断线；9 数字相机相关；10 IfSAR；11 其他遥感技术；12 地形水深模型；13 地形水深激光雷达；14 水深激光雷达；15 盖革模式激光雷达；16 单光子激光雷达；17 闪光激光雷达；18 声学；19 运动恢复结构 |
| psite | STRING | 生产地点。2014 年 3 月 31 日之前用于生产高程产品的 DEM 的源 DEM 创建地点或方。2014 年 4 月 1 日之后引入的 DEM 此字段填 UNKNOWN。有效代码见原文（UNKNOWN、CONT、MCMC、RMMC、EMC、WMC、MAC、FS、USFS、BLM、NGTO 及加拿大各机构代码等）。 |
| pts_id | INT | 未知 |
| quaddate | INT | 数据用于生产高程产品的日期。源 DEM 首次被处理为高程产品的日期。此字段对识别最近更新的区域特别有用。格式：YYYYMMDD |
| quadname | STRING | 图幅名称。附加源信息。2014 年 4 月 1 日之后引入的 DEM 此字段不填充。 |
| resolution | INT | 源分辨率。此代码指示源 DEM 内高程采样点的平面（x、y）间距。注意所有源数据在生产时都重采样到统一分辨率。2014 年 3 月 31 日之前用于生产高程产品的 DEM 的有效值：0 未知；1 1 角秒（阿拉斯加、加拿大、墨西哥）；2 2 角秒（1:100k 系列）；3 3 角秒（1:250k 系列）；5 5 米（非标准数据）；10 10 米（7.5 分系列）；30 30 米（7.5 分系列）；13 1/3 角秒（非标准数据）；19 1/9 角秒（非标准数据）。2014 年 4 月 1 日之后引入的 DEM，原始高分辨率源 DEM 的实际分辨率填入 HORIZRES_M 字段，RESOLUTION 字段填 100（高分辨率源）。 |
| rmse | INT | 相对精度统计的可用性。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 4（相对精度统计）（Digital Elevation Models, USGS, 1993）。有效代码：1 可用；0 不可用。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| rmsepts | INT | 样本量。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 6（样本量）（Digital Elevation Models, USGS, 1993）。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| rmsex | INT | 相对精度 X。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 5（X、Y、Z 相对精度）（Digital Elevation Models, USGS, 1993）。不可用时为零。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| rmsey | INT | 相对精度 Y。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 5（X、Y、Z 相对精度）（Digital Elevation Models, USGS, 1993）。不可用时为零。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| rmsez | INT | 相对精度 Z。此字段仅适用于标准生产的 USGS DEM，回显源 DEM 的 C 型记录数据元素 5（X、Y、Z 相对精度）（Digital Elevation Models, USGS, 1993）。不可用时为零。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| s_date | INT | 数据源日期。对源自标准 USGS 纸质地图系列的 DEM，此字段是源 DEM A 型记录的数据元素 21，即汇编 DEM 所用原始摄影的日期（Digital Elevation Models (USGS, 1993)）。一些原生分辨率 30 米的标准 DEM 未提供此信息。对高分辨率源数据，此字段反映基础高程数据的采集年份，如激光雷达派生 DEM 的情况。采集跨多个日历年的项目，取最早获取年份。格式：YYYY |
| ullat | DOUBLE | 纬度北界。 |
| ullon | DOUBLE | 经度西界。 |
| utmzone | INT | 源 UTM 或州平面带。源 DEM 的投影带。两位数为 UTM 带，四位数为州平面带。值为零表示源 DEM 采用地理（经纬度）坐标。2014 年 4 月 1 日之后引入的 DEM 此字段填 -100。 |
| vdatum | INT | 垂直基准。此代码表示源 DEM 的垂直基准。有效值：0 未知；1 当地平均海平面；2 美属萨摩亚垂直基准 2002（ASVD02）；3 北马里亚纳垂直基准 2003（NMVD03）；4 关岛垂直基准 2004（GUVD04）；5 波多黎各垂直基准 2002（PRVD02）；6 维尔京群岛垂直基准 2009（VIVD09）；29 国家大地垂直基准 1929（NGVD 29）；88 北美垂直基准 1988（NAVD 88）；99 其他 |
| xshift | DOUBLE | 经度水平偏移。应用于源 DEM 每个采样点、将 NAD27 坐标转换为 NAD83 坐标的经度位置偏移。若源 DEM 的 HDATUM 字段值为 83、84 或 72，这些值为零（WGS84 与 NAD83 几乎相同，WGS72 足够相似而认为无需偏移）。偏移值取自 NGS 的 NADCON 软件，在每个图幅的名义中心计算。2014 年 4 月 1 日之后引入的新高分辨率 DEM 一般水平基准为 NAD83，此字段填 -100。 |
| yshift | DOUBLE | 纬度水平偏移。应用于源 DEM 每个采样点、将 NAD27 坐标转换为 NAD83 坐标的纬度位置偏移。若源 DEM 的 HDATUM 字段值为 83、84 或 72，这些值为零。偏移值取自 NGS 的 NADCON 软件，在每个图幅的名义中心计算。2014 年 4 月 1 日之后引入的新高分辨率 DEM 一般水平基准为 NAD83，此字段填 -100。 |
| zmax | DOUBLE | 源 DEM 的最大高程。源 DEM 在任何过滤或重投影之前、但转换为米并转换到 NAVD88 之后的最大高程值。对源自标准 USGS 地图的 DEM，减去 ZSHIFT 并转换回 DEM 的原始单位，得到 DEM 的 A 型记录数据元素 12 中报告的最小与最大值（Digital Elevation Models, USGS, 1993）。 |
| zmean | DOUBLE | 源 DEM 高程的平均值。源 DEM 在任何过滤或重投影之前、但转换为米并转换到 NAVD88 之后的高程平均值。 |
| zmin | DOUBLE | 源 DEM 的最小高程。源 DEM 在任何过滤或重投影之前、但转换为米并转换到 NAVD88 之后的最小高程值。对源自标准 USGS 地图的 DEM，减去 ZSHIFT 并转换回 DEM 的原始单位，得到 DEM 的 A 型记录数据元素 12 中报告的最小与最大值（Digital Elevation Models, USGS, 1993）。 |
| zshift | DOUBLE | 高程偏移。以米计的高程偏移，应用于源 DEM 内每个采样点以转换为 NAVD88 值。偏移值取自 NGS 的 VERTCON 软件，在每个图幅的名义中心计算。2014 年 4 月 1 日之后引入的新高分辨率 DEM 垂直基准均为 NAVD88，因此此字段填 -100。 |
| zsigma | DOUBLE | 源 DEM 高程的标准差。源 DEM 在任何过滤或重投影之前、但转换为米之后的高程标准差。 |
| zstep | DOUBLE | 高程分辨率。对源自标准 USGS 纸质地图系列的 DEM，此字段与 ZUNIT 一起定义源 DEM 的垂直分辨率。典型值为 1 与 0.1，其他值也可能。示例：ZSTEP = 0.1 表示源 DEM 将高程记录到最接近的 0.1 米。当此字段不适用时使用 0，如浮点精度的源数据。2014 年 4 月 1 日之后引入的新高分辨率 DEM 均为浮点精度，此字段填 -100。 |
| zunit | INT | 高程单位。此代码表示源 DEM 中高程值的单位。有效值：0 国际英尺；1 米；2 美国测量英尺；3 十进制度；4 厘米；5 英寸；99 其他 |

## 能拿来做什么

- 做美国地形分析与水文建模。
- 为制图与工程应用提供标准 DEM。
- 查询激光雷达数据可用性与项目元数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('USGS/3DEP/10m_metadata');
```

- 数据集编号（Earth Engine ID）：`USGS/3DEP/10m_metadata`
- 提供方：United States Geological Survey、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_10m_metadata

## 许可与引用

- 许可：proprietary
- 关键词：3dep, elevation-topography, table, usgs
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -171° 至 164°，纬度 -16.6° 至 76.9°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1998-08-16 至 2020-05-06。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_3DEP_10m_metadata.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second)](/pages/c6a15fd9/)
- [USGS 3DEP 1m National Map](/pages/794cb1ab/)
- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated]](/pages/c31e8291/)
- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
