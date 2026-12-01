---
title: "联合国地理空间数据：BNDA_simplified"
date: 2026-11-03 12:00:00
permalink: /pages/b71c8d49/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "borders"
  - "countries"
  - "infrastructure-boundaries"
  - "table"
---

# 联合国地理空间数据：BNDA_simplified

<!-- imgpipe:hero -->
![联合国地理空间数据：BNDA_simplified 示例图](/img/datasets/b71c8d49.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UN/Geodata/BNDA_simplified/current），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：United Nations Geospatial Data: BNDA_simplified

## 这是什么数据

联合国地理空间数据（Geodata）是联合国的一个全球地理空间数据集。

联合国 Geodata 旨在便于联合国制图材料的编制，包含几何、属性与标注，以便按照联合国的政策与惯例充分描绘与命名地理要素、编制地图。

该地理空间数据集包含国家的多边形/区域（BNDA_simplified）。更多信息请参阅此[页面](https://geoportal.un.org/arcgis/home/item.html?id=e4ee80edac9d4e08b8303522dd4a5fc1)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2023 年；类型：矢量/表格。
- 时间范围：2023-02-11 至 2023-02-12

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| admiso | STRING | 该区域管理者的 ISO-3166 alpha-3 代码。 |
| geo_cd | INT | UN M49 地理区域代码 |
| georeg | STRING | UN M49 地理区域 |
| globalid | STRING | GlobalID |
| globalid_1 | STRING | GlobalID_1 |
| int_cd | STRING | UN M49 中间区域代码；未设置时为 0 |
| intreg | STRING | UN M49 中间区域；当「int_cd」为 0 时为空 |
| iso2cd | STRING | ISO-3166 alpha-2 代码 |
| iso3cd | STRING | ISO-3166 alpha-3 代码 |
| lbl_en | STRING | 制图标注（英文） |
| lbl_fr | STRING | 制图标注（法文） |
| m49_cd | STRING | UN M49 国家或地区代码 |
| nam_en | STRING | 名称（英文） |
| name_fr | STRING | 名称（法文） |
| objectid | STRING | 内部对象 ID 号 |
| st_area_sh | DOUBLE | 几何的总面积 |
| stscod | INT | 主权状态代码：0 南极洲；1 国家；2 被占领的巴勒斯坦领土；3 非自治领土；4 领土；5 特别地区或省；99 未定 |
| sub_cd | INT | UN M49 次区域代码 |
| subreg | STRING | UN M49 次区域 |

## 能拿来做什么

- 做联合国口径的世界地图制图。
- 按 UN M49 区域代码做统计汇总。
- 获取各国官方名称与 ISO 代码对照。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('UN/Geodata/BNDA_simplified/current');
```

- 数据集编号（Earth Engine ID）：`UN/Geodata/BNDA_simplified/current`
- 提供方：United Nations Geospatial、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UN_Geodata_BNDA_simplified_current

## 许可与引用

- 许可：proprietary_non_commercial
- 关键词：borders, countries, infrastructure-boundaries, table
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2023-02-11 至 2023-02-12。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：The UN Geodata is a global geospatial database available for use by the UN Secretariat and external users. It can be used for various purposes, but commercial use is prohibited. The UN retains ownership of the data, and users must credit the UN as the source in their creations. The data is provided "as is" without warranties, and the UN is not liable for any damages or losses arising from its use. Please refer this [page](https://developers.google.com/earth-engine/datasets/papers/BNDA_terms_of_use.pdf) for more information. Note: Users of the Data that are not subject to the administrative instruction ("Outside Users") may only use the Data for the purpose for which the Data is suitable, as identified by the Geospatial Information Section upon transmission of or granting access to the Data. Intellectual property over the Data shall at all times vest with the United Nations. Intellectual property over the products created using the Data shall vest with the Outside User. The United Nations shall be recognized as the source of the Data in any products created by Outside Users using the Data, unless the Outside Users alter the Data or combine the Data with other data sets. In case of doubt regarding crediting the United Nations as the Data source, please contact: geospatial@un.org. Outside Users acknowledge that any right to access and use the Data is revocable and non-transferable. Under no circumstances may the Data be used for commercial purposes.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 20230210。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United Nations Geospatial（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UN/UN_Geodata_BNDA_simplified_current.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [ESA WorldCereal 农业生态区（AEZ）v100](/pages/1c72ec66/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2015，国家边界](/pages/6acf3380/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2025，一级行政区划](/pages/b2ab3105/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2025，二级行政区划](/pages/313e2d03/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
