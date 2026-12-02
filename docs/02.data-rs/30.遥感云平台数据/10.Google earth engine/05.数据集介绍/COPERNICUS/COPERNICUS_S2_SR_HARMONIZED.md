---
title: "协调版哨兵-2 MSI 二级 A 地表反射率"
date: 2026-11-03 12:00:00
permalink: /pages/0620c27d/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "copernicus"
  - "esa"
  - "eu"
  - "msi"
  - "reflectance"
  - "satellite-imagery"
  - "sentinel"
  - "sr"
---

# 协调版哨兵-2 MSI 二级 A 地表反射率

<!-- imgpipe:hero -->
![协调版哨兵-2 MSI 二级 A 地表反射率 示例图](/img/datasets/0620c27d.jpg)

*示例图来源：Google Earth Engine 官方数据目录（COPERNICUS/S2_SR_HARMONIZED），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR)

## 这是什么数据

2022-01-25 之后，处理基线（PROCESSING_BASELINE）为 04.00 及以上的哨兵-2 场景，其 DN（数值）范围被平移了 1000。HARMONIZED（协调版）集合把较新场景的数据平移回与早期场景相同的范围。

哨兵-2 是宽幅、高分辨率、多光谱成像任务，支撑哥白尼陆地监测研究，包括植被、土壤和水体覆盖监测，以及内陆水道和近岸区域观测。

哨兵-2 二级数据从 CDSE 下载，由 sen2cor 计算得到。注意：EE 集合中 2017–2018 年的二级覆盖尚未全球完整。资产包含 12 个 UINT16 光谱波段，表示放大 10000 倍的地表反射率（SR；与一级数据不同，没有 B10）。另有若干二级专用波段（见波段表）。细节见 [Sentinel-2 用户手册](https://sentinel.esa.int/documents/247904/685211/Sentinel-2_User_Handbook)。

QA60 是位掩膜波段，2022-01-25 之前它包含栅格化的云掩膜多边形，此后停止生产；自 2024-02-28 起，与旧版一致的 QA60 波段改由 MSK_CLASSI 云分类波段构建。更多细节[见云掩膜计算方法的完整说明](https://sentinel.esa.int/web/sentinel/technical-guides/sentinel-2-msi/level-1c/cloud-masks)。

哨兵-2 二级资产的 ID 格式如 COPERNICUS/S2_SR/20151128T002653_20151128T102149_T56MNN：第一段数字是传感日期时间，第二段是产品生成日期时间，最后 6 字符是唯一的 granule 标识、指示其 UTM 网格参考（见 [MGRS](https://en.wikipedia.org/wiki/Military_Grid_Reference_System)）。

辅助云与云影检测的数据集见 [COPERNICUS/S2_CLOUD_PROBABILITY](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_CLOUD_PROBABILITY) 和 [GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_CLOUD_SCORE_PLUS_V1_S2_HARMONIZED)。

哨兵-2 辐射分辨率的更多细节[见此页](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-2-msi/resolutions/radiometric)。

## 覆盖范围与时间

- 覆盖范围：全球陆地与近岸区域
- 时间范围：2017-03-28 至 2026-11-03

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 | 比例（scale） | 单位 |
| --- | --- | --- | --- | --- | --- |
| B1 | 气溶胶 | 60 | 443.9nm (S2A) / 442.3nm (S2B) | 0.0001 | 无量纲 |
| B2 | 蓝 | 10 | 496.6nm (S2A) / 492.1nm (S2B) | 0.0001 | 无量纲 |
| B3 | 绿 | 10 | 560nm (S2A) / 559nm (S2B) | 0.0001 | 无量纲 |
| B4 | 红 | 10 | 664.5nm (S2A) / 665nm (S2B) | 0.0001 | 无量纲 |
| B5 | 红边 1 | 20 | 703.9nm (S2A) / 703.8nm (S2B) | 0.0001 | 无量纲 |
| B6 | 红边 2 | 20 | 740.2nm (S2A) / 739.1nm (S2B) | 0.0001 | 无量纲 |
| B7 | 红边 3 | 20 | 782.5nm (S2A) / 779.7nm (S2B) | 0.0001 | 无量纲 |
| B8 | 近红外 | 10 | 835.1nm (S2A) / 833nm (S2B) | 0.0001 | 无量纲 |
| B8A | 红边 4 | 20 | 864.8nm (S2A) / 864nm (S2B) | 0.0001 | 无量纲 |
| B9 | 水汽 | 60 | 945nm (S2A) / 943.2nm (S2B) | 0.0001 | 无量纲 |
| B11 | 短波红外 1 | 20 | 1613.7nm (S2A) / 1610.4nm (S2B) | 0.0001 | 无量纲 |
| B12 | 短波红外 2 | 20 | 2202.4nm (S2A) / 2185.7nm (S2B) | 0.0001 | 无量纲 |
| AOT | 气溶胶光学厚度 | 10 |  | 0.001 | — |
| WVP | 水汽压：水汽若凝结成液体并均匀铺展在整个气柱上所占的水层高度 | 10 |  | 0.001 | cm |
| SCL | 场景分类图（「无数据」值 0 被掩膜） | 20 |  | — | — |
| TCI_R | 真彩色影像，红通道 | 10 |  | — | — |
| TCI_G | 真彩色影像，绿通道 | 10 |  | — | — |
| TCI_B | 真彩色影像，蓝通道 | 10 |  | — | — |
| MSK_CLDPRB | 云概率图（部分产品中缺失） | 20 |  | — | — |
| MSK_SNWPRB | 雪概率图（部分产品中缺失） | 10 |  | — | — |
| QA10 | 始终为空 | 10 |  | — | — |
| QA20 | 始终为空 | 20 |  | — | — |
| QA60 | 云掩膜。2022-01-25 至 2024-02-28（含）期间被掩膜 | 60 |  | — | — |
| MSK_CLASSI_OPAQUE | 不透明云分类波段（0=无云，1=云）。2024 年 2 月前被掩膜 | 60 |  | — | — |
| MSK_CLASSI_CIRRUS | 卷云分类波段（0=无云，1=云）。2024 年 2 月前被掩膜 | 60 |  | — | — |
| MSK_CLASSI_SNOW_ICE | 冰雪分类波段（0=无冰雪，1=冰雪）。2024 年 2 月前被掩膜 | 60 |  | — | — |

## 数值换算（先换算，再算指数）

- **反射率波段（B1–B12）**：反射率 = DN × 0.0001（即正文所说“放大 10000 倍”），偏移为 0。例如红波段（B4）DN 2500 → 0.25，近红外（B8）DN 7500 → 0.75。
- **AOT、WVP**：比例是 0.001（WVP 单位为 cm），与反射率波段不同，不要混用。
- **QA 与分类波段不缩放**：QA60、SCL、TCI 与 MSK_* 等波段没有比例，不要乘 0.0001——QA60 按位读取作云掩膜，SCL 按类别值读取（0 为无数据且被掩膜），被掩膜像元不参与计算。

最小可复制示例（Earth Engine JavaScript，加载 → 换算 → 算 NDVI）：

```js
var img = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
  .filterBounds(ee.Geometry.Point([116.4, 39.9]))
  .filterDate('2024-06-01', '2024-09-01')
  .sort('CLOUDY_PIXEL_PERCENTAGE')
  .first();

// 只换算反射率波段 B1–B12；QA60、SCL 等波段保持原值不缩放
var sr = img.select('B.*').multiply(0.0001);
var ndvi = sr.normalizedDifference(['B8', 'B4']).rename('NDVI');
print('NDVI', ndvi);
```

## 能拿来做什么

- 数值口径一致的地表反射率时序
- 免自做大气校正的植被与土地覆盖分析
- 用 SCL 与 MSK 波段筛云

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED');
```

- 数据集编号（Earth Engine ID）：`COPERNICUS/S2_SR_HARMONIZED`
- 提供方：European Union/ESA/Copernicus、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED

## 许可与引用

- 许可：Copernicus Sentinel 专用开放条款——Sentinel 数据免费、完整、开放获取；这是 Copernicus 专用条款，不写成 CC 或公共领域。官方 FAQ：[CDSE FAQ](https://documentation.dataspace.copernicus.eu/FAQ.html)
- 署名（强制，按情形用对应原句）：向公众传播/分发原始数据用「Contains Copernicus Sentinel data [年份]」；分发改编数据用「Contains modified Copernicus Sentinel data [年份]」（措辞按 CDSE FAQ 两种原句，不统一加 modified）。
- 范围说明：上述 EO 数据条款不适用于门户网站素材等非数据内容。
- 平台访问成本：经 CDSE 注册后免费下载；第三方平台各自条款另计，不属数据许可。
- 关键词：copernicus, esa, eu, msi, reflectance, satellite-imagery, sentinel, sr
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ASTER L1T 辐射亮度影像](/pages/b48e6fb4/)
- [Landsat 8 二级地表反射率与地表温度数据](/pages/778e3960/)
- [协调版哨兵-2 MSI 一级 C 大气顶反射率](/pages/07bc7cbd/)
- [哨兵-1 SAR GRD：C 波段地距探测（对数尺度）](/pages/5986ee6b/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
