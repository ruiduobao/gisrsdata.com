---
title: "USFS TreeMap v2022 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/ac6dfb45/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "aboveground"
  - "biomass"
  - "carbon"
  - "climate-change"
  - "conus"
  - "forest"
  - "forest-biomass"
  - "forest-inventory-and-analysis"
  - "forest-type"
  - "fsic-go"
  - "gtac"
  - "landcover"
---

# USFS TreeMap v2022 [已弃用]

<!-- imgpipe:hero -->
![USFS TreeMap v2022 [已弃用] 示例图](/img/datasets/ac6dfb45.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USFS/GTAC/TreeMap/v2022），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USFS TreeMap v2022 [deprecated]

## 这是什么数据

本产品是 TreeMap 数据套件的一部分。它提供森林特征的详细空间信息，包括活立木与枯死木数量、生物量与碳，覆盖 2022 年美国的整个森林范围。

TreeMap v2022 包含每个研究区的 22 波段、30 × 30 米分辨率格网图影像，描绘约 2022 年的美国森林，每个波段表示一个源自选定森林清查分析（FIA）数据的属性（一个波段表示 TreeMap ID）。属性例子包括森林类型、树冠覆盖百分比、活立木蓄积、活立/枯死木生物量与活立/枯死木中的碳。

TreeMap 产品是随机森林机器学习算法的产出，该算法将最相似的森林清查分析（FIA）样地赋予格网 LANDFIRE 输入数据的每个像元。目标是将详细但空间稀疏的 FIA 数据与不详细但空间全面的 LANDFIRE 数据的互补优势结合，在各种尺度上生产更好的森林特征估算。TreeMap 正被私营与公共部门用于燃料处理规划、枯立木危害制图与陆地碳资源估算等项目。

TreeMap 与其他插补森林植被产品的不同之处在于，它为每个像元提供 FIA 样地标识符，而其他数据集提供活立木断面积等森林特征（如 Ohmann 与 Gregory 2002；Pierce Jr 等 2009；Wilson、Lister 与 Riemann 2012）。FIA 样地标识符可链接到 FIA DataMart（FIA 的样地信息公共仓库）中为每棵树与每个样地记录的数百个变量与属性（Forest Inventory Analysis 2022a）。

此处介绍的 TreeMap 2022 CONUS 数据集将 TreeMap 2016 数据集更新到约 2022 年的景观条件，并更新了方法：1) 在插补中使用不同的气候变量组合；2) 改进物种组成赋值，防止样地被插补到其现有植被类型不存在的区域，这一问题曾影响先前 TreeMap 版本的少量像元。

TreeMap v2022 使用 [Riley 等（2022）](https://research.fs.usda.gov/treesearch/65597) 描述的方法生产，但与 TreeMap v2016 的不同之处在于：1) 气候变量取自 DayMet，包括降水、短波辐射、土壤水当量、最高温度、最低温度、水汽压与水汽压差；2) 每个 LANDFIRE 区域内可用于插补的样地被限制为：根据位于该区域内的 FIA 样地，其树种存在于该 LANDFIRE 区域内发现的样地中、或紧邻区域的样地中的那些样地。这不仅减少了现有植被类型不在该区域内的样地，也减少了树木超出其观测范围的样地。

结果显示目标 LANDFIRE 数据与插补样地数据之间对应良好：森林覆盖的总体类内一致性 94.3%、森林高度 99.0%、植被组 95.6%、扰动代码 95.5%。可供随机森林使用的 69,800 个单一样地条件的 FIA 样地中，64,745 个（92.7%）被用于插补到 2,687,805,994 个森林像元。

**其他资源**

* 方法与精度评估的更详细信息请见 [TreeMap 2016 出版物](https://www.fs.usda.gov/research/treesearch/65597)。

* [TreeMap 数据浏览器](https://apps.fs.usda.gov/lcms-viewer/treemap.html)是一个基于网络的应用，提供用户查看与下载 TreeMap 属性数据的能力。

* 完整数据集下载、元数据与支持文档：访问 [TreeMap 研究数据档案](https://www.fs.usda.gov/rds/archive/catalog/RDS-2025-0031)。

* TreeMap 属性数据下载、元数据与支持文档：访问 [TreeMap 栅格数据网关](https://data.fs.usda.gov/geodata/rastergateway/treemap/)。

* TreeMap 2022 所含属性的更详细信息见 [FIA 数据库手册 9.3 版](https://research.fs.usda.gov/understory/forest-inventory-and-analysis-database-user-guide-nfi)。

* [Treemap 2016 年份版本](https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_TreeMap_v2016)包含约 2016 年美国森林的景观条件。

* [Treemap 2020 年份版本](https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_TreeMap_v2020)包含约 2020 年美国森林的景观条件。

有任何问题或具体数据请求，请联系 [sm.fs.treemaphelp@usda.gov]。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：2022 年；分辨率：30 米。
- 时间范围：2022-01-01 至 2023-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| ALSTK | 全部活立木蓄积。样地内所有活立木蓄积百分比值之和。 | 30 |  |
| BALIVE | 活立木断面积。样地内采样到的所有胸径/根径 ≥1.0 英寸活立木的断面积（平方英尺/英亩）。 | 30 |  |
| CANOPYPCT | 活树冠覆盖。源自森林植被模拟器（FVS）。 | 30 |  |
| CARBON_D | 碳，站立枯死。通过以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) / 2 /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| CARBON_DWN | 碳，倒地枯死。地面上直径 >3 英寸的木质材料以及直径 >3 英寸的树桩及其根的碳（吨/英亩）。由基于地理区域、森林类型与活立木碳密度的模型估算（Smith 与 Heath 2008）。 | 30 |  |
| CARBON_L | 碳，活立地上。通过以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) / 2 /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| DRYBIO_D | 干站立枯死木生物量，地上。通过以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| DRYBIO_L | 干活立木生物量，地上。通过以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| FLDSZCD | 外业林分大小类别代码——外业赋予的样地内活立木主要（基于蓄积）直径类别的分类。 | 30 |  |
| FLDTYPCD | 外业森林类型代码——由外业队伍赋予的指示森林类型的代码，基于构成全部活立木蓄积多数的树种或树种组。外业队伍除样地内采样的树种外，还基于样地周围一英亩林地评估森林类型。 | 30 |  |
| FORTYPCD | 算法森林类型代码——这是用于报告的森林类型。它主要使用计算机算法导出，除非样地采样特定森林样地的比例小于 25% 或少数其他情况。 | 30 |  |
| GSSTK | 用材林蓄积。样地内所有用材林木蓄积百分比值之和。 | 30 |  |
| QMD | 林分平方平均直径。样地内平均断面积树木的直径，即平方平均直径。基于胸径/根径 ≥1.0 英寸的活立木。 | 30 |  |
| SDIsum | 林分密度指数之和。林分密度指数（SDI）。样地内活立木（胸径/根径 ≥1.0 英寸）林分密度的相对度量，以最大林分密度指数（SDI）之和表示。 | 30 |  |
| STANDHT | 优势木高度。源自森林植被模拟器（FVS）。 | 30 |  |
| STDSZCD | 算法林分大小类别代码——使用算法赋予的样地内活立木主要（基于蓄积）直径类别的分类。 | 30 |  |
| TPA_DEAD | 每英亩枯死木数。每英亩站立枯死木数量（DIA >= 5 英寸）。通过以下 FIA 查询计算：Sum TREE.TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| TPA_LIVE | 每英亩活立木数。每英亩活立木数量（DIA > 1 英寸）。通过以下 FIA 查询计算：Sum TREE.TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1) AND ((TREE.DIA)>=1)) | 30 |  |
| TM_ID | 原始 TreeMap 标识符数据集值。此数据集有助于查看单个建模样地值的空间分组。 | 30 |  |
| VOLBFNET_L | 材积，活立（材积规则：国际 ¼ 英寸）。通过以下 FIA 查询计算：Sum VOLBFNET * TPA_UNADJ WHERE (((TREE.TREECLCD)=2) AND ((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| VOLCFNET_D | 材积，站立枯死。通过以下 FIA 查询计算：Sum VOLCFNET*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| VOLCFNET_L | 材积，活立。通过以下 FIA 查询计算：Sum VOLCFNET*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |

## 能拿来做什么

- 做森林生物量与碳储量空间估算。
- 为燃料处理规划与枯立木危害制图提供森林属性。
- 将样地级森林清查数据扩展到景观尺度。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USFS/GTAC/TreeMap/v2022');
```

- 数据集编号（Earth Engine ID）：`USFS/GTAC/TreeMap/v2022`
- 提供方：USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_TreeMap_v2022

## 许可与引用

- 许可：proprietary
- 关键词：aboveground, biomass, carbon, climate-change, conus, forest, forest-biomass, forest-inventory-and-analysis, forest-type, fsic-go, gtac, landcover, landfire, redcastle-resources, tree-cover, us, usda, usfs, vegetation
- 数据引用：Houtman, R. M., L. S. T. Leatherman, S. N. Zimmer, I. W. Housman, A. Shrestha,
J. D. Shaw, K. L. Riley:  2025. TreeMap 2022 CONUS: A tree-level model of the
forests of the conterminous United States circa 2022. Fort Collins,
CO: Forest Service Research Data Archive.
[doi:10.2737/RDS-2025-0032](https://doi.org/10.2737/RDS-2025-0032)



> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：%：ALSTK, CANOPYPCT, GSSTK；ft^2/acre：BALIVE；tons/acre：CARBON_D, CARBON_DWN, CARBON_L, DRYBIO_D, DRYBIO_L；in：QMD；Dimensionless：SDIsum, TM_ID；ft：STANDHT；count/acre：TPA_DEAD, TPA_LIVE；sawlog-board-ft/acre：VOLBFNET_L；ft^3/acre：VOLCFNET_D, VOLCFNET_L。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -128.977° 至 -65.2545°，纬度 22.7686° 至 51.6497°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2022-01-01 至 2023-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：ALSTK_Viz（波段 ALSTK，拉伸 0 – 100，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；BALIVE_Viz（波段 BALIVE，拉伸 24 – 217，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；CANOPYPCT_Viz（波段 CANOPYPCT，拉伸 0 – 100，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；CARBON_D_Viz（波段 CARBON_D，拉伸 0 – 9，调色板 ffffcc, fbec9a, f4cc68, eca855, e48751, d2624d, a54742, 73382f, 422818, 1a1a01）；CARBON_DWN_Viz（波段 CARBON_DWN，拉伸 0 – 7，调色板 ffffcc, fbec9a, f4cc68, eca855, e48751, d2624d, a54742, 73382f, 422818, 1a1a01）；CARBON_L_Viz（波段 CARBON_L，拉伸 2 – 59，调色板 1a1a01, 422818, 73382f, a54742, d2624d, e48751, eca855, f4cc68, fbec9a, ffffcc）；DRYBIO_D_Viz（波段 DRYBIO_D，拉伸 0 – 10，调色板 ffffcc, fbec9a, f4cc68, eca855, e48751, d2624d, a54742, 73382f, 422818, 1a1a01）；DRYBIO_L_Viz（波段 DRYBIO_L，拉伸 4 – 118，调色板 1a1a01, 422818, 73382f, a54742, d2624d, e48751, eca855, f4cc68, fbec9a, ffffcc）；GSSTK_Viz（波段 GSSTK，拉伸 0 – 100，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；QMD_Viz（波段 QMD，拉伸 2 – 25，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；SDIsum_Viz（波段 SDIsum，拉伸 30 – 460，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；STANDHT_Viz（波段 STANDHT，拉伸 23 – 194，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；TPA_DEAD_Viz（波段 TPA_DEAD，拉伸 38 – 126，调色板 00404d, 134b42, 265737, 3a652a, 52741c, 71870b, 969206, c5ae32, e7cd68, ffe599）；TPA_LIVE_Viz（波段 TPA_LIVE，拉伸 252 – 1666，调色板 ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d）；VOLBFNET_L_Viz（波段 VOLBFNET_L，拉伸 441 – 36522，调色板 ffff66, c4ea67, 98cb6d, 7bae74, 60927b, 497b85, 396b94, 2e599f, 2446a9, 1a33b3）；VOLCFNET_D_Viz（波段 VOLCFNET_D，拉伸 5 – 1326，调色板 ffff66, c4ea67, 98cb6d, 7bae74, 60927b, 497b85, 396b94, 2e599f, 2446a9, 1a33b3）；VOLCFNET_L_Viz（波段 VOLCFNET_L，拉伸 137 – 5790，调色板 ffff66, c4ea67, 98cb6d, 7bae74, 60927b, 497b85, 396b94, 2e599f, 2446a9, 1a33b3）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the appropriate citation: Houtman, R. M., L. S. T. Leatherman, S. N. Zimmer, I. W. Housman, A. Shrestha, J. D. Shaw, K. L. Riley: 2025. TreeMap 2022 CONUS: A tree-level model of the forests of the conterminous United States circa 2022. Fort Collins, CO: Forest Service Research Data Archive. [doi:10.2737/RDS-2025-0032](https://doi.org/10.2737/RDS-2025-0032) See [TreeMap Research Data Archive](https://www.fs.usda.gov/rds/archive/catalog/RDS-2025-0032) for additional information.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = v2022；latest-version: projects_gtac-data-publish_assets_TreeMap_Product_Version_2023-1；predecessor-version: USFS_GTAC_TreeMap_v2020；successor-version: projects_gtac-data-publish_assets_TreeMap_Product_Version_2023-1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USFS/USFS_GTAC_TreeMap_v2022.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [USFS Landscape Change Monitoring System  v2024-10 (CONUS and OCONUS) [deprecated]](/pages/fde64ac6/)
- [USFS Landscape Change Monitoring System v2020.5 (Conterminous United States and Southeastern Alaska) [deprecated]](/pages/b89ba2b0/)
- [USFS Landscape Change Monitoring System v2020.6 (Puerto Rico - US Virgin Islands only) [deprecated]](/pages/92ac8d46/)
- [USFS Landscape Change Monitoring System v2021.7 (Conterminous United States and Southeastern Alaska) [deprecated]](/pages/ff17e0cf/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
