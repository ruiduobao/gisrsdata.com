---
title: "WDPA：世界保护区数据库（多边形）"
date: 2026-11-03 12:00:00
permalink: /pages/6f1d2617/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "boundaries"
  - "ecosystems"
  - "iucn"
  - "mpa"
  - "oceans"
  - "protected"
  - "table"
  - "wcmc"
  - "wdpa"
---

# WDPA：世界保护区数据库（多边形）

<!-- imgpipe:hero -->
![WDPA：世界保护区数据库（多边形） 示例图](/img/datasets/6f1d2617.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WCMC/WDPA/current/polygons），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WDPA: World Database on Protected Areas (polygons)

## 这是什么数据

世界保护区数据库（WDPA）是关于保护区的最新、最完整的信息来源，每月更新，提交来自政府、非政府组织、土地所有者与社区。它由联合国环境规划署世界保护监测中心（UNEP-WCMC）管理，并得到 IUCN 及其世界保护区委员会（WCPA）的支持。

**WDPA 用户手册。** 方法、标准、数据提供方、元数据字段定义与说明等细节见 [WDPA 用户手册](https://pp-import-production.s3.amazonaws.com/WDPA_Manual_1_5.pdf)。

WDPA 有两个带关联空间与表格数据的要素类，涵盖 20 多万个保护区。约 91% 包含多边形边界，其余仅以点表示，尽可能表示保护区的中心。

**资产命名约定。** WCMC 每月更新 WDPA。最新版本始终以 WCMC/WDPA/current/polygons 与 WCMC/WDPA/current/points 提供。自 2017 年 7 月起的历史版本以 WCMC/WDPA/YYYYMM/polygons 与 WCMC/WDPA/YYYYMM/points 格式提供。

字段列表的更多细节见 [WDPA 用户手册](https://pp-import-production.s3.amazonaws.com/WDPA_Manual_1_5.pdf)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2017 年起（月度更新）；类型：矢量/表格。
- 时间范围：2017-07-01 至 2030-01-01

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| WDPAID | DOUBLE | 保护区（PA）的唯一标识符，由 UNEP-WCMC 赋予。 |
| WDPA_PID | STRING | PA 内地块或分区的唯一标识符，由 UNEP-WCMC 赋予。 |
| PA_DEF | STRING | PA 定义。此地是否符合 IUCN 和/或 CBD 的 PA 定义：1=是，0=否（目前存储在 WDPA 之外）。 |
| NAME | STRING | 数据提供方提供的 PA 名称。 |
| ORIG_NAME | STRING | PA 以原文语言表示的名称。 |
| DESIG | STRING | PA 以本地语言表示的称号。 |
| DESIG_ENG | STRING | PA 的英文称号。国际级称号的允许值：拉姆萨尔湿地、国际重要湿地；UNESCO-MAB 生物圈保护区；或世界遗产地。区域级称号的允许值：波罗的海保护区（HELCOM）、特别保护区（卡塔赫纳公约）、海洋保护区（CCAMLR）、海洋保护区（OSPAR）、共同体重要地（栖息地指令）、特别保护区（鸟类指令）或地中海重要特别保护区（巴塞罗那公约）。国家级指定的 PA 无固定值。 |
| DESIG_TYPE | STRING | 称号类型，为以下之一：国家、区域、国际或不适用 |
| IUCN_CAT | STRING | IUCN 管理类别，为以下之一：Ia（严格自然保护区）、Ib（荒野区）、II（国家公园）、III（自然纪念物或特征）、IV（栖息地/物种管理区）、V（保护景观/海景）、VI（可持续利用自然资源的 PA）、不适用、未赋予或未报告。 |
| INT_CRIT | STRING | 国际标准，由 UNEP-WCMC 赋予。仅用于世界遗产与拉姆萨尔湿地。 |
| MARINE | STRING | 此字段描述 PA 是完全还是部分位于海洋环境，为以下之一：0（100% 陆地 PA）、1（海岸：海洋与陆地 PA）或 2（100% 海洋 PA）。 |
| REP_M_AREA | DOUBLE | 海洋面积（平方公里），由数据提供方提供。 |
| REP_AREA | DOUBLE | PA 的总范围，包括海洋（如适用）与陆地面积（平方公里），由数据提供方按该地法律文本的规定提供。 |
| NO_TAKE | STRING | 禁捕意味着在海洋 PA 的全部或部分区域严格禁止获取活的或死的自然资源，包括一切捕鱼、采掘、倾倒、疏浚与施工方法。仅适用于 marine 字段 = 1 或 2 的 PA。为以下之一：全部、部分、无、未报告或不适用（若 MARINE 字段 = 0）。 |
| NO_TK_AREA | DOUBLE | 海洋禁捕区面积（平方公里）。 |
| STATUS | STRING | PA 的状态，为以下之一：提议、列入、采纳、指定或设立。 |
| STATUS_YR | INT | STATUS 字段中状态颁布的年份。 |
| GOV_TYPE | STRING | PA 决策结构的说明。为以下之一：联邦或国家部委或机构、次国家部委或机构、政府委托管理、跨境治理、协作治理、联合治理、个人土地所有者、非营利组织、营利组织、原住民、当地社区或未报告。 |
| OWN_TYPE | STRING | 所有权类型，为以下之一：国家、社区、个人土地所有者、营利组织、非营利组织、共同所有、多个所有、有争议或未报告。 |
| MANG_AUTH | STRING | 管理机构。管理 PA 的机构、组织、个人或团体。 |
| MANG_PLAN | STRING | PA 管理计划的链接或引用。 |
| VERIF | STRING | 核查状态，由 UNEP-WCMC 赋予。为以下之一：国家核查、专家核查、未报告（针对在纳入「核查」字段之前已在 WDPA 中的未核查数据）。 |
| METADATAID | INT | 元数据 ID，由 UNEP-WCMC 赋予。链接到 WDPA 源表。 |
| SUB_LOC | STRING | 次国家位置。PA 所在的 [ISO 3166-2 次国家代码](https://en.wikipedia.org/wiki/ISO_3166-2)。若 PA 位于多个州、省、地区等，可列出多个 ISO-3166-2 代码，以逗号与空格分隔。 |
| PARENT_ISO | STRING | 父 ISO3 代码。PA 所在国家的 [ISO 3166-3 字符代码](https://en.wikipedia.org/wiki/ISO_3166-3)。 |
| ISO3 | STRING | ISO3 代码。PA 所在国家或领地的 [ISO 3166-3 字符代码](https://en.wikipedia.org/wiki/ISO_3166-3)。 |
| GIS_AREA | DOUBLE | 保护区总范围，包括海洋（如适用）与陆地面积（平方公里），由 UNEP-WCMC 将保护区多边形投影到标准 Mollweide 投影并使用 GIS 软件工具计算。 |
| GIS_M_AREA | DOUBLE | 保护区海洋范围（平方公里），由 UNEP-WCMC 将保护区多边形投影到标准 Mollweide 投影并使用 GIS 软件工具计算。 |

## 能拿来做什么

- 做全球保护地覆盖与差距分析。
- 为生物多样性保护规划提供边界数据。
- 统计各国保护地面积与类别。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WCMC/WDPA/current/polygons');
```

- 数据集编号（Earth Engine ID）：`WCMC/WDPA/current/polygons`
- 提供方：UN Environment World Conservation Monitoring Centre (UNEP-WCMC) / Protected Planet、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WCMC_WDPA_current_polygons

## 许可与引用

- 许可：proprietary
- 关键词：boundaries, ecosystems, iucn, mpa, oceans, protected, table, wcmc, wdpa
- 数据引用：UNEP-WCMC and IUCN (year), Protected Planet: The World Database
on Protected Areas (WDPA) [On-line], [insert month/year of the
version used], Cambridge, UK: UNEP-WCMC and IUCN Available at:
www.protectedplanet.net.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2017-07-01 至 2030-01-01。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：Please visit the [full terms and conditions page](https://www.protectedplanet.net/c/terms-and-conditions) of Protected Planet. Select highlights below: **No Commercial Use.** Neither (a) the WDPA Materials nor (b) any work derived from or based upon the WDPA Materials (\"Derivative Works\") may be put to Commercial Use without the prior written permission of UNEP-WCMC. \"Commercial Use\" means a) any use by, on behalf of, or to inform or assist the activities of, a commercial entity (an entity that operates 'for profit') or b) use by any individual or non-profit entity for the purposes of revenue generation. **Disclaimer.** The designations of geographical entities in any Data Set do not imply the expression of any view or opinion whatsoever on the part of UNEP or WCMC concerning the legal status of any country, territory, or area, or of its authorities, or concerning the delimitation of its frontiers or boundaries. **Attribution.** You must ensure that the citation is always clearly reproduced in any publication or analysis involving the WDPA Materials in any derived form or format.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = June 2020。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：UN Environment World Conservation Monitoring Centre (UNEP-WCMC) / Protected Planet（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WCMC/WCMC_WDPA_current_polygons.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WDPA: World Database on Protected Areas (points)](/pages/f3b835eb/)
- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V1）](/pages/9e90afdc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
