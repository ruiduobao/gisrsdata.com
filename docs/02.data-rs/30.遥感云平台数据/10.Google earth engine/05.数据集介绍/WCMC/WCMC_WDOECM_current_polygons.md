---
title: "WDOECM：其他有效区域保护措施（多边形）"
date: 2026-11-03 12:00:00
permalink: /pages/4295d2af/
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

# WDOECM：其他有效区域保护措施（多边形）

<!-- imgpipe:hero -->
![WDOECM：其他有效区域保护措施（多边形） 示例图](/img/datasets/4295d2af.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WCMC/WDOECM/current/polygons），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WDOECM: Other Effective Area-based Conservation Measures (polygons)

## 这是什么数据

保护区以外、经治理与管理以实现生物多样性就地保护的积极与持续长期成果、并伴随生态系统功能与服务以及（如适用）文化、精神、社会经济与其他本地相关价值的地理界定区域。

WDOECM 有两个带关联空间与表格数据的要素类。其他有效区域保护措施世界数据库（WDOECM）是 OECM 信息的全球仓库。它由联合国环境规划署世界保护监测中心（UNEP-WCMC）管理，并得到生物多样性公约（CBD）的支持。

**WDOECM 用户手册。** 方法、标准、数据提供方、元数据字段定义与说明等细节见 [WDOECM 用户手册](https://wdpa.s3-eu-west-1.amazonaws.com/WDPA_Manual/English/WDPA_WDOECM_Manual_1_6.pdf)。

**资产命名约定。** WCMC 每月更新 WDOECM。最新版本始终以 WCMC/WDOECM/current/polygons 与 WCMC/WDOECM/current/points 提供。自 2024 年 5 月起的历史版本以 WCMC/WDOECM/YYYYMM/polygons 与 WCMC/WDOECM/YYYYMM/points 格式提供。

字段列表的更多细节见 [WDOECM 用户手册](https://wdpa.s3-eu-west-1.amazonaws.com/WDPA_Manual/English/WDPA_WDOECM_Manual_1_6.pdf)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2024 年起（月度更新）；类型：矢量/表格。
- 时间范围：2024-05-01 至 2030-01-01

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| CONS_OBJ | STRING | 指保护目标的首要性。该字段指示 OECM 是以生物多样性保护为首要目标、次要目标管理，还是没有明确的保护目标。 |
| DESIG | STRING | OECM 以本地语言表示的称号。 |
| DESIG_ENG | STRING | 保护区或 OECM 的英文称号。若原文语言是英语，此字段与 DESIG 相同。国家级称号无固定值。 |
| DESIG_TYPE | STRING | 称号类型，为以下之一：国家、区域、国际或不适用 |
| GIS_AREA | DOUBLE | 保护区总范围，包括海洋（如适用）与陆地面积（平方公里），由 UNEP-WCMC 将保护区多边形投影到标准 Mollweide 投影并使用 GIS 软件工具计算。 |
| GIS_M_AREA | DOUBLE | 保护区海洋范围（平方公里），由 UNEP-WCMC 将保护区多边形投影到标准 Mollweide 投影并使用 GIS 软件工具计算。 |
| GOV_TYPE | STRING | PA 决策结构的说明。为以下之一：联邦或国家部委或机构、次国家部委或机构、政府委托管理、跨境治理、协作治理、联合治理、个人土地所有者、非营利组织、营利组织、原住民、当地社区或未报告。 |
| INT_CRIT | STRING | 国际标准，由 UNEP-WCMC 赋予。仅用于世界遗产与拉姆萨尔湿地。 |
| ISO3 | STRING | ISO3 代码。OECM 所在国家或领地的 [ISO 3166-3 字符代码](https://en.wikipedia.org/wiki/ISO_3166-3)。 |
| IUCN_CAT | STRING | IUCN 管理类别，为以下之一：Ia（严格自然保护区）、Ib（荒野区）、II（国家公园）、III（自然纪念物或特征）、IV（栖息地/物种管理区）、V（保护景观/海景）、VI（可持续利用自然资源的 PA）、不适用、未赋予或未报告。 |
| MANG_AUTH | STRING | 管理机构。管理 OECM 的机构、组织、个人或团体。 |
| MANG_PLAN | STRING | PA 管理计划的链接或引用。 |
| MARINE | STRING | 此字段描述 PA 是完全还是部分位于海洋环境，为以下之一：0（100% 陆地 PA）、1（海岸：海洋与陆地 PA）或 2（100% 海洋 PA）。 |
| METADATAID | INT | 元数据 ID，由 UNEP-WCMC 赋予。链接到 WDPA 源表。 |
| NAME | STRING | 数据提供方提供的 OECM 名称。 |
| NO_TAKE | STRING | 禁捕意味着在海洋 PA 的全部或部分区域严格禁止获取活的或死的自然资源，包括一切捕鱼、采掘、倾倒、疏浚与施工方法。仅适用于 marine 字段 = 1 或 2 的 PA。为以下之一：全部、部分、无、未报告或不适用（若 MARINE 字段 = 0）。 |
| NO_TK_AREA | DOUBLE | 海洋禁捕区面积（平方公里）。 |
| ORIG_NAME | STRING | PA 以原文语言表示的名称。 |
| OWN_TYPE | STRING | 所有权类型，为以下之一：国家、社区、个人土地所有者、营利组织、非营利组织、共同所有、多个所有、有争议或未报告。 |
| PARENT_ISO | STRING | 父 ISO3 代码。PA 所在国家的 [ISO 3166-3 字符代码](https://en.wikipedia.org/wiki/ISO_3166-3)。 |
| PA_DEF | STRING | PA 定义。此地是否符合 IUCN 和/或 CBD 的 PA 定义：1=是，0=否（目前存储在 WDPA 之外）。 |
| REP_AREA | DOUBLE | OECM 的总范围，包括海洋（如适用）与陆地面积（平方公里），由数据提供方按该地法律文本的规定提供。 |
| REP_M_AREA | DOUBLE | 海洋面积（平方公里），由数据提供方提供。 |
| STATUS | STRING | PA 的状态，为以下之一：提议、列入、采纳、指定或设立。 |
| STATUS_YR | INT | STATUS 字段中状态颁布的年份。 |
| SUB_LOC | STRING | 次国家位置。PA 所在的 [ISO 3166-2 次国家代码](https://en.wikipedia.org/wiki/ISO_3166-2)。若 PA 位于多个州、省、地区等，可列出多个 ISO-3166-2 代码，以逗号与空格分隔。 |
| SUPP_INFO | STRING | 支持将该地分类为 OECM 的补充信息。 |
| VERIF | STRING | 核查状态，由 UNEP-WCMC 赋予。为以下之一：国家核查、专家核查、未报告（针对在纳入「核查」字段之前已在 WDPA 中的未核查数据）。 |
| WDPAID | DOUBLE | 保护区（PA）的唯一标识符，由 UNEP-WCMC 赋予。 |
| WDPA_PID | STRING | PA 内地块或分区的唯一标识符，由 UNEP-WCMC 赋予。 |

## 能拿来做什么

- 做全球保护地覆盖与差距分析。
- 为生物多样性保护规划提供边界数据。
- 统计各国保护地面积与类别。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WCMC/WDOECM/current/polygons');
```

- 数据集编号（Earth Engine ID）：`WCMC/WDOECM/current/polygons`
- 提供方：UN Environment World Conservation Monitoring Centre (UNEP-WCMC) / Protected Planet、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WCMC_WDOECM_current_polygons

## 许可与引用

- 许可：proprietary
- 关键词：boundaries, ecosystems, iucn, mpa, oceans, protected, table, wcmc, wdpa
- 数据引用：UNEP-WCMC and IUCN (year), Protected Planet: The World Database
on OECM Database [On-line], [insert month/year of the
version used], Cambridge, UK: UNEP-WCMC and IUCN Available at:
www.protectedplanet.net.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2024-05-01 至 2030-01-01。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：Please visit the [full terms and conditions page](https://www.protectedplanet.net/c/terms-and-conditions) of Protected Planet. Select highlights below: **No Commercial Use.** Neither (a) the WDOECM Materials nor (b) any work derived from or based upon the WDOECM Materials (\"Derivative Works\") may be put to Commercial Use without the prior written permission of UNEP-WCMC. \"Commercial Use\" means a) any use by, on behalf of, or to inform or assist the activities of, a commercial entity (an entity that operates 'for profit') or b) use by any individual or non-profit entity for the purposes of revenue generation. **Disclaimer.** The designations of geographical entities in any Data Set do not imply the expression of any view or opinion whatsoever on the part of UNEP or WCMC concerning the legal status of any country, territory, or area, or of its authorities, or concerning the delimitation of its frontiers or boundaries. **Attribution.** You must ensure that the citation is always clearly reproduced in any publication or analysis involving the WDOECM Materials in any derived form or format.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = July 2024。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：UN Environment World Conservation Monitoring Centre (UNEP-WCMC) / Protected Planet（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WCMC/WCMC_WDOECM_current_polygons.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WDOECM: Other Effective Area-based Conservation Measures (points)](/pages/b2f88eed/)
- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V1）](/pages/9e90afdc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
