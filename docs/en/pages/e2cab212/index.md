---
title: "VNP13A1.001: VIIRS Vegetation Indices 16-Day 500m [deprecated]"
date: 2026-11-03 12:00:00
---

# VNP13A1.001: VIIRS Vegetation Indices 16-Day 500m [deprecated]

<!-- imgpipe:hero -->
![VNP13A1.001: VIIRS Vegetation Indices 16-Day 500m [deprecated] sample image](/img/datasets/e2cab212.jpg)

*Sample image from the Google Earth Engine data catalog (NOAA/VIIRS/001/VNP13A1); © the data provider.*
<!-- /imgpipe:hero -->

Original name: VNP13A1.001: VIIRS Vegetation Indices 16-Day 500m [deprecated]

## What this dataset is

The Suomi National Polar-Orbiting Partnership (S-NPP) NASA Visible
Infrared Imaging Radiometer Suite (VIIRS) Vegetation Indices (VNP13A1)
data product provides vegetation indices by a process of
selecting the best available pixel over a 16-day acquisition period
at 500 meter resolution. The VNP13 data products are designed
after the Moderate Resolution Imaging Spectroradiometer (MODIS)
Terra and Aqua Vegetation Indices product suite to promote the
continuity of the Earth Observation System (EOS) mission.

The VNP13 algorithm process produces three vegetation indices: (1)
Normalized Difference Vegetation Index (NDVI), (2) the Enhanced
Vegetation Index (EVI), and (3) Enhanced Vegetation Index-2 (EVI2).
(1) NDVI is one of the longest continual remotely sensed time series
observations, using both the red and near-infrared (NIR) bands.
(2) EVI is a slightly different vegetation index that is more sensitive
to canopy cover, while NDVI is more sensitive to chlorophyll. (3) EVI2
is a reformation of the standard 3-band EVI, using the red band and
NIR band. This reformation addresses arising issues when comparing
VIIRS EVI to other EVI models that do not include a blue band. EVI2
will eventually become the standard EVI.

Along with the three Vegetation Indices layers, this product also
includes layers for near-infrared (NIR) reflectance; three shortwave
infrared (SWIR) reflectance-red, blue, and green reflectance; composite
day of year; pixel reliability; view and sun angles, and a quality layer.

For additional information, visit the VIIRS [Land Product Quality
Assessment website](https://landweb.modaps.eosdis.nasa.gov/browse?sensor=VIIRS&sat=SNPP) and see
the [User Guide](https://lpdaac.usgs.gov/documents/1372/VNP13_User_Guide_ATBD_V2.1.2.pdf).

## Coverage and time range

- Coverage: Spatial: global land; temporal: 2012 to 2024 (16-day composites); resolution: 500 m.
- Time range: 2012-01-17 to 2024-05-24

## Resolution and specifications

- Spatial resolution: about 500 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| EVI | 3 band Enhanced Vegetation Index | 500 |  |
| EVI2 | 2 band Enhanced Vegetation Index | 500 |  |
| NDVI | Normalized Difference Vegetation Index | 500 |  |
| NIR_reflectance | Near-infrared Radiation reflectance | 500 | 846-885nm |
| SWIR1_reflectance | Shortwave Infrared Radiation reflectance | 500 | 1230-1250nm |
| SWIR2_reflectance | Shortwave Infrared Radiation reflectance | 500 | 1580-1640nm |
| SWIR3_reflectance | Shortwave Infrared Radiation reflectance | 500 | 2225-2275nm |
| VI_Quality | Quality Assessment (QA) bit-field. | 500 |  |
| red_reflectance | Red band reflectance | 500 | 600-680nm |
| green_reflectance | Green band reflectance | 500 | 545-656nm |
| blue_reflectance | Blue band reflectance | 500 | 478-498nm |
| composite_day_of_the_year | Julian day of year | 500 |  |
| pixel_reliability | Pixel usefulness using a simple rank class | 500 |  |
| relative_azimuth_angle | Relative azimuth angle for each pixel | 500 |  |
| sun_zenith_angle | Sun zenith angle for each pixel | 500 |  |
| view_zenith_angle | View zenith angle for each pixel | 500 |  |

## What you can use it for

- Call the dataset in Google Earth Engine and overlay boundaries, land cover and other layers for spatial analysis.
- Run long time-series analyses, extract regional statistics and export charts and GeoTIFFs.
- Use it as teaching and research sample data demonstrating ImageCollection filtering, compositing and visualization in Earth Engine.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('NOAA/VIIRS/001/VNP13A1');
```

- Earth Engine ID: `NOAA/VIIRS/001/VNP13A1`
- Providers: NASA LP DAAC at the USGS EROS Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/NOAA_VIIRS_001_VNP13A1
* [General Documentation](https://ladsweb.modaps.eosdis.nasa.gov/filespec/VIIRS/1/VNP13A1)

## License and citation

- License: proprietary
- Keywords: 16-day, evi, nasa, ndvi, noaa, npp, vegetation, vegetation-indices, viirs, vnp13a1
- Citation: Please visit [LP DAAC 'Citing Our Data' page](https://lpdaac.usgs.gov/citing_our_data)
for information on citing LP DAAC datasets.

- DOI: 10.5067/VIIRS/VNP13A1.001

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [VNP15A2H: LAI/FPAR 8-Day L4 Global 500m SIN Grid [deprecated]](/en/pages/abb03285/)
- [VNP22Q2: Land Surface Phenology Yearly L3 Global 500m SIN Grid [deprecated]](/en/pages/985a7db1/)
- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
