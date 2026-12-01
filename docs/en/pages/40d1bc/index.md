---
title: "Global Solar Atlas (with Downloadable China Data in GeoTIFF and AAIGRID)"
date: 2022-01-28 11:03:02
---

# Global Solar Atlas (with Downloadable China Data in GeoTIFF and AAIGRID)

## What this dataset is

This page presents the **Global Solar Atlas**: a World Bank study provides an aggregated, unified view of countries' photovoltaic (PV) power generation potential, and the global data representing solar resources and PV potential was calculated by Solargis and released as consistent, high-resolution data layers. The atlas website offers solar resource and PV potential maps and GIS data for download, covering 147 countries and selected regions, provided under the CC BY 4.0 licence with mandatory and binding additions (see the terms of use).

The core physical quantity is global horizontal irradiation (**GHI**) — the sum of the direct and diffuse irradiation components received by a horizontal surface, in kWh/m2 — which describes the theoretical potential of solar energy at any location. This page uses China as the example and gives the download link (in GeoTIFF and AAIGRID formats).

## Coverage and time range

- Coverage: global; maps and data are available for 147 countries and selected regions
- The data are long-term annual/monthly averages; Global Solar Atlas version 2.0 was released on 23 October 2019

## Resolution and specifications

- Solar data (GHI, DIF, GTI, DNI) resolution: 9 arcsec (nominal 250 m)
- PVOUT and TEMP: 30 arcsec (nominal 1 km); OPTA: 2 arcmin (nominal 4 km)
- Formats: GeoTIFF and AAIGRID (Esri ASCII grid); georeferenced in EPSG:4326

## What you can use it for

- Comparing and ranking countries and regions by PV power generation potential
- Reference for PV plant siting and potential assessment
- Visualisation, further processing and geographic analysis in GIS software such as QGIS and ArcGIS

A published World Bank research report on countries' global PV power generation potential provides an aggregated and unified view of solar resources, and presents the development potential of utility-scale PV plants from a national and regional perspective. Using consistent, high-resolution, trustworthy data and reproducible methods, the study presents:

- A comparison and ranking of countries and regions by PV power generation potential
- The simplified levelized cost of electricity (LCOE) associated with current PV projects
- Correlations with socio-economic indicators related to PV development
- Country fact sheets containing the analysis data, showing each country's position in global PV potential

The study is designed to meet the needs of policymakers, project developers, the finance and academic communities, and professionals and individuals interested in solar energy.

Solargis has calculated global data representing solar resources and PV power potential and released them as consistent, high-resolution data layers.

To set the scene, we describe the long-term energy availability of solar energy at any location, i.e. the **theoretical potential**. The physical variable of global horizontal irradiation (**GHI**) illustrates this potential; it is the sum of the direct and diffuse irradiation components received by a horizontal surface. GHI is measured in kilowatt-hours per square metre (kWh/m2). This quantity allows comparing the natural conditions for implementing any PV technology, without considering specific technology design and operating modes. However, at a given location, GHI is influenced by local air temperature, wind and snow, air pollution, dust and several other geographic factors. GHI is considered a simplified approximation that does not fully describe the actual potential of PV power generation.

![](http://pics.landcover100.com/pics//image/202201281104457.png)

Global horizontal irradiation (GHI): long-term annual averages of daily and yearly totals

**This issue shares the Global Solar Atlas**

Website: https://globalsolaratlas.info/map

Solar resource and PV power potential maps and GIS data can be downloaded from this section. Maps and data are available for 147 countries (eligible for support from the OECD Development Assistance Committee) and selected regions. Please use the tabs below to select a region or country. These maps and data were prepared by Solargis for the World Bank. They are provided under the CC BY 4.0 licence, with the following mandatory and binding additions (for more information, see the terms of use).

With the release of Global Solar Atlas version 2.0 (23 October 2019), the maps and GIS files were updated with the latest data.

Taking China as an example:

## **Medium maps**

This set of maps is optimised for screen presentations (e.g. PowerPoint, Web, etc.) and letter-size printing (A4 format or similar). The maps are provided in lossless PNG format, at roughly 1 to 4 MPix in size.

![](http://pics.landcover100.com/pics//image/202201281104229.png)

#### Direct normal irradiation

![](http://pics.landcover100.com/pics//image/202201281104524.png)

#### Global horizontal irradiation

![](http://pics.landcover100.com/pics//image/202201281105095.png)

## PV power potential

**Poster maps**

![](http://pics.landcover100.com/pics//image/202201281106394.png)

#### Direct normal irradiation

![](http://pics.landcover100.com/pics//image/202201281106197.png)

#### Global horizontal irradiation

![](http://pics.landcover100.com/pics//image/202201281107732.png)

#### PV power potential

## **GIS data**

Solar energy, PV power potential and other parameters are provided as raster (grid) data in two formats: GeoTIFF and AAIGRID (Esri ASCII grid). The provided ZIP files contain the following layers: PVOUT (PV power potential), GHI (global horizontal irradiation), DIF (diffuse horizontal irradiation), GTI (global irradiation on an optimally tilted surface), OPTA (optimal tilt of PV modules to maximise annual yield), DNI (direct normal irradiation), TEMP (air temperature at 2 m above ground, in °C).

The available solar and PVOUT data come in two temporal representations:
• Long-term annual/monthly averages of daily totals (LTAym_AvgDailyTotals)
• Long-term annual averages of yearly/monthly totals (LTAym_YearlyMonthlyTotals)

The two types of data are equivalent, and you can choose your preferred aggregation. The relationships between the datasets are described by simple equations:
• LTAy_YearlyTotals = LTAy_DailyTotals * 365.25
• LTAy_MonthlyTotals = LTAy_DailyTotals * Number_of_Days_In_The_Month

The data layers are provided with a geospatial reference (EPSG:4326). The resolution (pixel size) of the solar data (GHI, DIF, GTI, DNI) is 9 arcsec (nominal 250 m), PVOUT and TEMP 30 arcsec (nominal 1 km) and OPTA 2 arcmin (nominal 4 km).

For more information and the terms of use, please read the metadata provided in PDF and XML format for each data layer in the download files. For other data formats, resolutions or temporal aggregations, please visit the Solargis website.

The data can be used for visualisation, further processing and geographic analysis in all mainstream GIS software with raster data processing capabilities (e.g. the open-source QGIS, commercial ESRI ArcGIS products, etc.).

**Data download link: https://globalsolaratlas.info/download/china**

## License and citation

The maps and data were prepared by Solargis for the World Bank and are provided under the CC BY 4.0 licence, with mandatory and binding additions (see the terms of use for more information).

## Related datasets

- [China Energy Infrastructure Open-Source Map 2022](/en/pages/222bc5/)
- [Common NPP and GPP Datasets — Introduction and Download Tutorials](/en/pages/4fdc2f/)
- [China Historical High-Resolution Eco-Environmental Quality Dataset (2001–2019)](/en/pages/302f69/)
- [Annual Global Terrestrial Human Footprint Dataset, 2000–2018](/en/pages/77e29c/)

## Author

![](http://pics.landcover100.com/pics//image/202201281034183.png)
