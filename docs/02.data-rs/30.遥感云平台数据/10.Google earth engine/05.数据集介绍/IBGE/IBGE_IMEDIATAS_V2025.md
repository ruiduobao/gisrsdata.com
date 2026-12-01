---
title: "IBGE：巴西近邻地理区 2025"
date: 2026-11-03 12:00:00
permalink: /pages/251a85fa/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "borders"
  - "boundaries"
  - "brazil"
  - "ibge"
  - "infrastructure-boundaries"
  - "table"
---

# IBGE：巴西近邻地理区 2025

<!-- imgpipe:hero -->
![IBGE：巴西近邻地理区 2025 示例图](/img/datasets/251a85fa.jpg)

*示例图来源：Google Earth Engine 官方数据目录（IBGE/IMEDIATAS/V2025），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：IBGE: Brazil Immediate Geographic Regions 2025

## 这是什么数据

巴西地理与统计研究所（Instituto Brasileiro de Geografia e Estatística，IBGE）提供巴西领土结构的官方制图表达。该数据集包含巴西 510 个近邻地理区（Regiões Geográficas Imediatas）2025 参考年（Malha Territorial 2025）的边界。

近邻地理区将市镇围绕近邻城市中心分组，以基于本地连通性、日常通勤和基本商业与服务的可达性来组织领土网格。

有关方法和技术规范的更多信息，见 [IBGE 市镇网格文档](https://www.ibge.gov.br/en/geosciences/territorial-organization/territorial-meshes/2786-np-municipal-mesh/18890-municipal-mesh.html)。

## 覆盖范围与时间

- 覆盖范围：巴西
- 时间范围：2025-01-01 至 2026-01-01

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| CD_RGI | STRING | 6 位近邻地理区代码 |
| NM_RGI | STRING | 近邻地理区名称 |
| CD_RGINT | STRING | 4 位中间地理区代码 |
| NM_RGINT | STRING | 中间地理区名称 |
| CD_UF | STRING | 2 位州代码 |
| NM_UF | STRING | 州名称 |
| SIGLA_UF | STRING | 2 字母州缩写 |
| CD_REGIAO | STRING | 1 位大区代码（1=Norte，2=Nordeste，3=Sudeste，4=Sul，5=Centro-Oeste） |
| NM_REGIAO | STRING | 大区名称 |
| SIGLA_RG | STRING | 大区缩写（N、NE、SE、S、CO） |
| AREA_KM2 | DOUBLE | 面积（平方公里） |

## 能拿来做什么

- 巴西行政区划与统计制图
- 区域分析与空间统计
- 领土网格参考

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('IBGE/IMEDIATAS/V2025');
```

- 数据集编号（Earth Engine ID）：`IBGE/IMEDIATAS/V2025`
- 提供方：IBGE、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/IBGE_IMEDIATAS_V2025

## 许可与引用

- 许可：proprietary
- 关键词：borders, boundaries, brazil, ibge, infrastructure-boundaries, table
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ESA WorldCereal 农业生态区（AEZ）v100](/pages/1c72ec66/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2015，国家边界](/pages/6acf3380/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2025，一级行政区划](/pages/b2ab3105/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2025，二级行政区划](/pages/313e2d03/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
