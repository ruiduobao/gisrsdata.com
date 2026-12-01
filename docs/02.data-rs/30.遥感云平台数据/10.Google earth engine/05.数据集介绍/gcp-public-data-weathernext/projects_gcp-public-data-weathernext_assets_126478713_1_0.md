---
title: "WeatherNext Gen 预报 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/d3ee4ae4/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "forecast"
  - "precipitation"
  - "temperature"
  - "weather"
  - "weather-and-climate"
  - "weathernext"
  - "wind"
---

# WeatherNext Gen 预报 [已弃用]

<!-- imgpipe:hero -->
![WeatherNext Gen 预报 [已弃用] 示例图](/img/datasets/d3ee4ae4.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/gcp-public-data-weathernext/assets/126478713_1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WeatherNext Gen Forecasts [deprecated]

## 这是什么数据

> **弃用通知**：此数据集计划于 > **2026 年 7 月 15 日**弃用。为确保服务连续性，用户必须将所有 > 活跃工作流迁移到 **WeatherNext 2**。更多细节见我们的 > [弃用页面](https://developers.google.com/weathernext/guides/deprecation)。

WeatherNext Gen 是一个全球中期集合天气预报的实验数据集，由 Google DeepMind 基于扩散的集合天气模型的业务版本生产（[基于扩散的集合天气模型](https://www.nature.com/articles/s41586-024-08252-9)）。

实验数据集包括实时与历史数据。实时数据是与过去不超过 48 小时的时间相关的任何数据（「实时实验数据」），历史数据是与 48 小时以上之前的时间相关的任何数据（「历史实验数据」）。此数据集包括主要地表场，包括温度、风、降水、湿度、位势、海表温度、垂直速度与气压。空间分辨率 0.25 度。预报初始时间有 6 小时分辨率（00z、06z、12z、18z）。预报提前时间有 12 小时分辨率，最大提前时间 15 天。

若你有兴趣访问实验数据集，请填写此 [WeatherNext 数据请求表](https://docs.google.com/forms/d/e/1FAIpQLSeCf1JY8G78UDWzbm0ly9kJxfSjUIJT5WyMR_HiNqCm-IHIBg/viewform)。

模型的更多信息见「[GenCast：基于扩散的中期天气集合预报](https://www.nature.com/articles/s41586-024-08252-9)」。用于生产此实验数据集的模型是源自该研究模型的业务版本。请注意，此业务模型的精度可能与研究模型报告的精度不完全对应，预报数据集中可能包括附加变量。研究模型生成的、用于生成上述论文结果的预报数据集见 `gs://weathernext/weathernext_gen_research_2019`。

若你对使用此实验数据集有任何问题，或想将其用于下述使用条款目前不允许的目的，请联系 weathernext@google.com。

**发布时间表**

集合预报的全部 50 个成员都发布到 BigQuery 与 Earth Engine。所有成员同时发布。所有时间均为 UTC 时区，是粗略估计（典型 ± 15 分钟方差）。偶尔，时间可能变化达 ± 60 分钟或更多。若数据交付超过 +60 分钟，请通过 weathernext@google.com 通知我们。

预报运行（初始时间） | 预报发布时间表 :------------------------ | :------------------------------ 00:00 | 08:05 06:00 | 14:05 12:00 | 20:05 18:00 | 02:05

**访问原始数据（.zarr）**

包含 2020 年至今历史数据集（「历史实验数据」）原始 .zarr 文件的桶位于 `gs://weathernext/126478713_1_0/zarr`。此外，2019 年历史预报（在 [《用机器学习做概率天气预报》](https://www.nature.com/articles/s41586-024-08252-9) 中评估的额外一年预报）位于 `gs://weathernext/weathernext_gen_research_2019`。2019 预报数据集是额外一年的预报数据，补充通过此数据集列表提供的 2020–2024 数据。2019 预报与论文中一样，是为在 ERA5 上训练的模型做的 ERA5 初始化预报。要访问这些资源，请通过同一 [WeatherNext 数据请求表](https://docs.google.com/forms/d/e/1FAIpQLSeCf1JY8G78UDWzbm0ly9kJxfSjUIJT5WyMR_HiNqCm-IHIBg/viewform?usp=preview) 请求访问。

**致谢**

实验数据由与以下独立库和包通信和/或引用它们的模型生成：

* 欧洲中期天气预报中心（ECMWF）的数据与产品，经 Google 修改。* 修改的哥白尼气候变化服务信息 2023。欧洲委员会与 ECMWF 均不对哥白尼信息或其包含数据的任何使用负责。* ECMWF HRES 数据集 * 版权声明：版权「© 2023 欧洲中期天气预报中心（ECMWF）」。* 来源：[www.ecmwf.int](http://www.ecmwf.int) * 许可声明：ECMWF 开放数据以知识共享署名 4.0 国际（CC BY 4.0）发布。[https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/) * 免责声明：ECMWF 不对数据中的任何错误或遗漏、其可用性，或因其使用引起的任何损失或损害承担任何责任。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2020 年至 2026 年（预报）；分辨率：0.25 度（约 27,830 米）。
- 时间范围：2020-01-01 至 2026-07-29

## 分辨率与规格

- 空间分辨率：约 27,830 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| total_precipitation_12hr | 12 小时内的总降水 | 27830 |  |
| 100m_u_component_of_wind | 100 米 U 风分量 | 27830 |  |
| 100m_v_component_of_wind | 100 米 V 风分量 | 27830 |  |
| 10m_u_component_of_wind | 10 米 U 风分量 | 27830 |  |
| 10m_v_component_of_wind | 10 米 V 风分量 | 27830 |  |
| 2m_temperature | 2 米温度 | 27830 |  |
| mean_sea_level_pressure | 平均海平面气压 | 27830 |  |
| sea_surface_temperature | 海表温度 | 27830 |  |
| 50_geopotential | 50 hPa 的位势 | 27830 |  |
| 100_geopotential | 100 hPa 的位势 | 27830 |  |
| 150_geopotential | 150 hPa 的位势 | 27830 |  |
| 200_geopotential | 200 hPa 的位势 | 27830 |  |
| 250_geopotential | 250 hPa 的位势 | 27830 |  |
| 300_geopotential | 300 hPa 的位势 | 27830 |  |
| 400_geopotential | 400 hPa 的位势 | 27830 |  |
| 500_geopotential | 500 hPa 的位势 | 27830 |  |
| 600_geopotential | 600 hPa 的位势 | 27830 |  |
| 700_geopotential | 700 hPa 的位势 | 27830 |  |
| 850_geopotential | 850 hPa 的位势 | 27830 |  |
| 925_geopotential | 925 hPa 的位势 | 27830 |  |
| 1000_geopotential | 1000 hPa 的位势 | 27830 |  |
| 50_specific_humidity | 50 hPa 的比湿 | 27830 |  |
| 100_specific_humidity | 100 hPa 的比湿 | 27830 |  |
| 150_specific_humidity | 150 hPa 的比湿 | 27830 |  |
| 200_specific_humidity | 200 hPa 的比湿 | 27830 |  |
| 250_specific_humidity | 250 hPa 的比湿 | 27830 |  |
| 300_specific_humidity | 300 hPa 的比湿 | 27830 |  |
| 400_specific_humidity | 400 hPa 的比湿 | 27830 |  |
| 500_specific_humidity | 500 hPa 的比湿 | 27830 |  |
| 600_specific_humidity | 600 hPa 的比湿 | 27830 |  |
| 700_specific_humidity | 700 hPa 的比湿 | 27830 |  |
| 850_specific_humidity | 850 hPa 的比湿 | 27830 |  |
| 925_specific_humidity | 925 hPa 的比湿 | 27830 |  |
| 1000_specific_humidity | 1000 hPa 的比湿 | 27830 |  |
| 50_temperature | 50 hPa 的温度 | 27830 |  |
| 100_temperature | 100 hPa 的温度 | 27830 |  |
| 150_temperature | 150 hPa 的温度 | 27830 |  |
| 200_temperature | 200 hPa 的温度 | 27830 |  |
| 250_temperature | 250 hPa 的温度 | 27830 |  |
| 300_temperature | 300 hPa 的温度 | 27830 |  |
| 400_temperature | 400 hPa 的温度 | 27830 |  |
| 500_temperature | 500 hPa 的温度 | 27830 |  |
| 600_temperature | 600 hPa 的温度 | 27830 |  |
| 700_temperature | 700 hPa 的温度 | 27830 |  |
| 850_temperature | 850 hPa 的温度 | 27830 |  |
| 925_temperature | 925 hPa 的温度 | 27830 |  |
| 1000_temperature | 1000 hPa 的温度 | 27830 |  |
| 50_u_component_of_wind | 50 hPa 的U 风分量 | 27830 |  |
| 100_u_component_of_wind | 100 hPa 的U 风分量 | 27830 |  |
| 150_u_component_of_wind | 150 hPa 的U 风分量 | 27830 |  |
| 200_u_component_of_wind | 200 hPa 的U 风分量 | 27830 |  |
| 250_u_component_of_wind | 250 hPa 的U 风分量 | 27830 |  |
| 300_u_component_of_wind | 300 hPa 的U 风分量 | 27830 |  |
| 400_u_component_of_wind | 400 hPa 的U 风分量 | 27830 |  |
| 500_u_component_of_wind | 500 hPa 的U 风分量 | 27830 |  |
| 600_u_component_of_wind | 600 hPa 的U 风分量 | 27830 |  |
| 700_u_component_of_wind | 700 hPa 的U 风分量 | 27830 |  |
| 850_u_component_of_wind | 850 hPa 的U 风分量 | 27830 |  |
| 925_u_component_of_wind | 925 hPa 的U 风分量 | 27830 |  |
| 1000_u_component_of_wind | 1000 hPa 的U 风分量 | 27830 |  |
| 50_v_component_of_wind | 50 hPa 的V 风分量 | 27830 |  |
| 100_v_component_of_wind | 100 hPa 的V 风分量 | 27830 |  |
| 150_v_component_of_wind | 150 hPa 的V 风分量 | 27830 |  |
| 200_v_component_of_wind | 200 hPa 的V 风分量 | 27830 |  |
| 250_v_component_of_wind | 250 hPa 的V 风分量 | 27830 |  |
| 300_v_component_of_wind | 300 hPa 的V 风分量 | 27830 |  |
| 400_v_component_of_wind | 400 hPa 的V 风分量 | 27830 |  |
| 500_v_component_of_wind | 500 hPa 的V 风分量 | 27830 |  |
| 600_v_component_of_wind | 600 hPa 的V 风分量 | 27830 |  |
| 700_v_component_of_wind | 700 hPa 的V 风分量 | 27830 |  |
| 850_v_component_of_wind | 850 hPa 的V 风分量 | 27830 |  |
| 925_v_component_of_wind | 925 hPa 的V 风分量 | 27830 |  |
| 1000_v_component_of_wind | 1000 hPa 的V 风分量 | 27830 |  |
| 50_vertical_velocity | 50 hPa 的垂直速度 | 27830 |  |
| 100_vertical_velocity | 100 hPa 的垂直速度 | 27830 |  |
| 150_vertical_velocity | 150 hPa 的垂直速度 | 27830 |  |
| 200_vertical_velocity | 200 hPa 的垂直速度 | 27830 |  |
| 250_vertical_velocity | 250 hPa 的垂直速度 | 27830 |  |
| 300_vertical_velocity | 300 hPa 的垂直速度 | 27830 |  |
| 400_vertical_velocity | 400 hPa 的垂直速度 | 27830 |  |

## 能拿来做什么

- 做中期天气预报与集合预报分析。
- 为气象研究提供 AI 天气模型预报。
- 评估降水、温度与风预报。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/gcp-public-data-weathernext/assets/126478713_1_0');
```

- 数据集编号（Earth Engine ID）：`projects/gcp-public-data-weathernext/assets/126478713_1_0`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_gcp-public-data-weathernext_assets_126478713_1_0

## 许可与引用

- 许可：proprietary
- 关键词：forecast, precipitation, temperature, weather, weather-and-climate, weathernext, wind
- 数据引用：For Real-Time Experimental Data, please see the applicable Terms of Use
for citation requirements.

If you disclose findings arising from the Historical Data, you must cite
"© 2024 DeepMind Technologies Limited's machine learning models used to
create the experimental data made available at
[https://developers.google.com/earth-engine/datasets/catalog/projects_gcp-public-data-weathernext_assets_126478713_1_0](https://developers.google.com/earth-engine/datasets/catalog/projects_gcp-public-data-weathernext_assets_126478713_1_0)
under CC BY 4.0 licence terms. This data is intended for experimental
modelling only and is not intended, validated, or approved for real
world use."


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [WeatherNext 2](/pages/9e60b646/)
- [WeatherNext 2 Mean](/pages/2ccb6205/)
- [WeatherNext Graph Forecasts [deprecated]](/pages/16af4354/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（2.0 版定版）](/pages/82b64c2f/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
