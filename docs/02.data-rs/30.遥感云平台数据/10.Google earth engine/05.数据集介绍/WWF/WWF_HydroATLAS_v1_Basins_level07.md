---
title: "WWF HydroATLAS 流域第 07 级"
date: 2026-11-03 12:00:00
permalink: /pages/15c97d15/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "geophysical"
  - "hydroatlas"
  - "hydrography"
  - "hydrology"
  - "hydrosheds"
  - "srtm"
  - "surface-ground-water"
  - "table"
  - "water"
  - "watershed"
  - "wwf"
---

# WWF HydroATLAS 流域第 07 级

<!-- imgpipe:hero -->
![WWF HydroATLAS 流域第 07 级 示例图](/img/datasets/15c97d15.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WWF/HydroATLAS/v1/Basins/level07），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WWF HydroATLAS Basins Level 07

## 这是什么数据

BasinATLAS 是 [HydroATLAS 数据库](https://www.hydrosheds.org/page/hydroatlas) 的组成部分，HydroATLAS 是 [HydroSHEDS](https://www.hydrosheds.org) 的组成部分。

BasinATLAS 以高空间分辨率提供世界所有分水岭的水文环境属性信息的标准化汇编。此数据集包括 56 个变量的数据，分为 281 个属性，组织为六个类别：水文；自然地理；气候；土地覆盖与利用；土壤与地质；以及人为影响（见下方链接的 HydroATLAS 文档表 1）。

分水岭从 1 级（粗）到 12 级（详细），使用 Pfafstetter 代码。基础分水岭划定在北纬 60 度以南使用 NASA SRTM 数字高程图（DEM，原文作「Digital Elevatin Map」）、以北使用 USGS HYDRO1k DEM。

技术文档：

[https://www.hydrosheds.org/images/inpages/HydroATLAS_TechDoc_v10.pdf](https://www.hydrosheds.org/images/inpages/HydroATLAS_TechDoc_v10.pdf)

注意，北纬 60 度以北地区的 HydroATLAS 数据质量显著较低，因为没有可用的基础 SRTM 高程数据，因此使用了较粗分辨率的 DEM（USGS 提供的 HYDRO1k）。

HydroSHEDS 由世界自然基金会（WWF）保护科学计划与美国地质调查局、国际热带农业中心、大自然保护协会与德国卡塞尔大学环境系统研究中心合作开发。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年；类型：矢量/表格。
- 时间范围：2000-02-22 至 2000-02-22

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| HYBAS_ID | INT | 第 1 位表示区域：* 1 = 非洲 * 2 = 欧洲 * 3 = 西伯利亚 * 4 = 亚洲 * 5 = 澳大利亚 * 6 = 南美洲 * 7 = 北美洲 * 8 = 北极（北美） * 9 = 格陵兰。接下来 2 位定义 Pfafstetter 层级（01–12）。值「00」用于包含所有原始子流域与所有 Pfafstetter 代码（所有层级）的「0 级」图层；「0 级」仅存在于 HydroBASINS 的标准格式（不含湖泊）。接下来 6 位表示 HydroSHEDS 网络内的唯一标识符；大于 900,000 的值表示湖泊，仅出现在定制格式（含湖泊）。最后 1 位指示子流域相对于河流网络的侧别（0 = 无侧；1 = 左；2 = 右）。侧别仅为定制格式（含湖泊）定义。 |
| COAST | INT | 汇总海岸流域的指示：0 = 否；1 = 是。海岸流域表示在较大河流流域之间汇入海洋的小型海岸分水岭的集合。 |
| DIST_MAIN | DOUBLE | 从多边形出口到最下游汇的距离（公里）。 |
| DIST_SINK | DOUBLE | 从多边形出口到下一个下游汇的距离（公里）。 |
| ENDO | INT | 内流（内陆）流域（与海洋无地表流连接）的指示：0 = 不属于内流流域；1 = 属于内流流域；2 = 内流流域的汇（即最下游多边形）。 |
| MAIN_BAS | INT | 最下游汇的 Hybas_id，即主河流流域的出口。 |
| NEXT_DOWN | INT | 下一个下游多边形的 Hybas_id。 |
| NEXT_SINK | INT | 下一个下游汇的 Hybas_id。 |
| PFAF_ID | INT | Pfafstetter 代码。 |
| SORT | INT | 指示原始多边形在 shapefile 中存储的记录号（序号）（即在原始 shapefile 中从 1 向上计数）。原始多边形按从下游到上游排序。此字段可用于将多边形排回其原始顺序或执行拓扑搜索。 |
| SUB_AREA | DOUBLE | 流域面积（平方公里）。 |
| UP_AREA | DOUBLE | 上游总面积（平方公里）。 |
| aet_mm_s01 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={01} 1 月 |
| aet_mm_s02 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={02} 2 月 |
| aet_mm_s03 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={03} 3 月 |
| aet_mm_s04 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={04} 4 月 |
| aet_mm_s05 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={05} 5 月 |
| aet_mm_s06 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={06} 6 月 |
| aet_mm_s07 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={07} 7 月 |
| aet_mm_s08 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={08} 8 月 |
| aet_mm_s09 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={09} 9 月 |
| aet_mm_s10 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={10} 10 月 |
| aet_mm_s11 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={11} 11 月 |
| aet_mm_s12 | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={12} 12 月 |
| aet_mm_syr | INT | 实际蒸散发：类别=气候；空间范围={s}，子流域出口点处；维度={yr} 年平均 |
| aet_mm_uyr | INT | 实际蒸散发：类别=气候；空间范围={u}，子流域出口点上游的整个流域；维度={yr} 年平均 |
| ari_ix_sav | INT | 全球干旱指数：类别=气候；空间范围={s}，子流域出口点处；维度={av} 平均 |
| ari_ix_uav | INT | 全球干旱指数：类别=气候；空间范围={u}，子流域出口点上游的整个流域；维度={av} 平均 |
| cls_cl_smj | INT | 气候层：类别=气候；空间范围={s}，子流域出口点处；维度={mj} 空间多数 |
| cly_pc_sav | INT | 土壤黏粒含量：类别=土壤与地质；空间范围={s}，子流域出口点处；维度={av} 平均 |
| cly_pc_uav | INT | 土壤黏粒含量：类别=土壤与地质；空间范围={u}，子流域出口点上游的整个流域；维度={av} 平均 |
| clz_cl_smj | INT | 气候带：类别=气候；空间范围={s}，子流域出口点处；维度={mj} 空间多数 |
| cmi_ix_s01 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={01} 1 月 |
| cmi_ix_s02 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={02} 2 月 |
| cmi_ix_s03 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={03} 3 月 |
| cmi_ix_s04 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={04} 4 月 |
| cmi_ix_s05 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={05} 5 月 |
| cmi_ix_s06 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={06} 6 月 |
| cmi_ix_s07 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={07} 7 月 |
| cmi_ix_s08 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={08} 8 月 |
| cmi_ix_s09 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={09} 9 月 |
| cmi_ix_s10 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={10} 10 月 |
| cmi_ix_s11 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={11} 11 月 |
| cmi_ix_s12 | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={12} 12 月 |
| cmi_ix_syr | INT | 气候湿润指数：类别=气候；空间范围={s}，子流域出口点处；维度={yr} 年平均 |
| cmi_ix_uyr | INT | 气候湿润指数：类别=气候；空间范围={u}，子流域出口点上游的整个流域；维度={yr} 年平均 |
| crp_pc_sse | INT | 农田范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={se} 空间范围（%） |
| crp_pc_use | INT | 农田范围：类别=土地覆盖；空间范围={u}，子流域出口点上游的整个流域；维度={se} 空间范围（%） |
| dis_m3_pmn | DOUBLE | 天然径流：类别=水文；空间范围={p}，子流域出口点处；维度={mn} 年最小 |
| dis_m3_pmx | DOUBLE | 天然径流：类别=水文；空间范围={p}，子流域出口点处；维度={mx} 年最大 |
| dis_m3_pyr | DOUBLE | 天然径流：类别=水文；空间范围={p}，子流域出口点处；维度={yr} 年平均 |
| dor_pc_pva | INT | 调节程度：类别=水文；空间范围={p}，子流域出口点处；维度={va} 值 |
| ele_mt_sav | INT | 高程：类别=自然地理；空间范围={s}，子流域出口点处；维度={av} 平均 |
| ele_mt_smn | INT | 高程：类别=自然地理；空间范围={s}，子流域出口点处；维度={mn} 最小 |
| ele_mt_smx | INT | 高程：类别=自然地理；空间范围={s}，子流域出口点处；维度={mx} 最大 |
| ele_mt_uav | INT | 高程：类别=自然地理；空间范围={u}，子流域出口点上游的整个流域；维度={av} 平均 |
| ero_kh_sav | INT | 土壤侵蚀：类别=土壤与地质；空间范围={s}，子流域出口点处；维度={av} 平均 |
| ero_kh_uav | INT | 土壤侵蚀：类别=土壤与地质；空间范围={u}，子流域出口点上游的整个流域；维度={av} 平均 |
| fec_cl_smj | INT | 淡水生态区：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={mj} 空间多数 |
| fmh_cl_smj | INT | 淡水主要栖息地类型：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={mj} 空间多数 |
| for_pc_sse | INT | 森林覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={se} 空间范围（%） |
| for_pc_use | INT | 森林覆盖范围：类别=土地覆盖；空间范围={u}，子流域出口点上游的整个流域；维度={se} 空间范围（%） |
| gad_id_smj | INT | 全球行政区：类别=人为影响；空间范围={s}，子流域出口点处；维度={mj} 空间多数 |
| gdp_ud_sav | INT | 国内生产总值：类别=人为影响；空间范围={s}，子流域出口点处；维度={av} 平均 |
| gdp_ud_ssu | INT | 国内生产总值：类别=人为影响；空间范围={s}，子流域出口点处；维度={su} 总和 |
| gdp_ud_usu | INT | 国内生产总值：类别=人为影响；空间范围={u}，子流域出口点上游的整个流域；维度={su} 总和 |
| gla_pc_sse | INT | 冰川范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={se} 空间范围（%） |
| gla_pc_use | INT | 冰川范围：类别=土地覆盖；空间范围={u}，子流域出口点上游的整个流域；维度={se} 空间范围（%） |
| glc_cl_smj | INT | 土地覆盖类别：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={mj} 空间多数 |
| glc_pc_s01 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={01} 覆盖百分比：乔木覆盖，阔叶，常绿 |
| glc_pc_s02 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={02} 覆盖百分比：乔木覆盖，阔叶，落叶，郁闭 |
| glc_pc_s03 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={03} 覆盖百分比：乔木覆盖，阔叶，落叶，开放 |
| glc_pc_s04 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={04} 覆盖百分比：乔木覆盖，针叶，常绿 |
| glc_pc_s05 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={05} 覆盖百分比：乔木覆盖，针叶，落叶 |
| glc_pc_s06 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={06} 覆盖百分比：乔木覆盖，混合叶型 |
| glc_pc_s07 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={07} 覆盖百分比：乔木覆盖，定期淹没，淡水（及半咸水） |
| glc_pc_s08 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={08} 覆盖百分比：乔木覆盖，定期淹没，咸水 |
| glc_pc_s09 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={09} 覆盖百分比：镶嵌：乔木覆盖/其他自然植被 |
| glc_pc_s10 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={10} 覆盖百分比：乔木覆盖，火烧 |
| glc_pc_s11 | INT | 土地覆盖范围：类别=土地覆盖；空间范围={s}，子流域出口点处；维度={11} 覆盖百分比：灌木覆盖，郁闭-开放，常绿 |

## 能拿来做什么

- 做全球流域水文环境属性分析。
- 为水文模型提供流域特征。
- 做淡水生态与保护规划。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WWF/HydroATLAS/v1/Basins/level07');
```

- 数据集编号（Earth Engine ID）：`WWF/HydroATLAS/v1/Basins/level07`
- 提供方：WWF、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroATLAS_v1_Basins_level07

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：geophysical, hydroatlas, hydrography, hydrology, hydrosheds, srtm, surface-ground-water, table, water, watershed, wwf
- 数据引用：'Linke, S., Lehner, B., Ouellet Dallaire, C., Ariwi, J., Grill, G.,
Anand, M., Beames, P., Burchard-Levine, V., Maxwell, S., Moidu, H., Tan, F.,
Thieme, M. (2019). Global hydro-environmental sub-basin and river reach
characteristics at high spatial resolution. Scientific Data 6: 283.
[DOI:10.1038/s41597-019-0300-6](https://doi.org/10.1038/s41597-019-0300-6).'


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2000-02-22 至 2000-02-22。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：'The HydroATLAS database is licensed under a Creative Commons Attribution (CC-BY) 4.0 International License. Please also refer to the HydroATLAS [Technical Documentation](https://data.hydrosheds.org/file/technical-documentation/HydroATLAS_TechDoc_v10.pdf) for more details on the license and requested citations. By downloading and using the data the user agrees to the terms and conditions of this license.'〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = v1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WWF（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WWF/WWF_HydroATLAS_v1_Basins_level07.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WWF HydroATLAS Basins Level 03](/pages/0e16367a/)
- [WWF HydroATLAS Basins Level 04](/pages/35f5132c/)
- [WWF HydroATLAS Basins Level 05](/pages/eed4d797/)
- [WWF HydroATLAS Basins Level 06](/pages/b7fa3248/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
