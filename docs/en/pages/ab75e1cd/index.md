---
title: "Global Ocean Colour — Transparency, Multi-Sensor 4 km"
date: 2026-11-03 12:00:00
---

# Global Ocean Colour — Transparency, Multi-Sensor 4 km

<!-- imgpipe:hero -->
![Global Ocean Colour — Transparency, Multi-Sensor 4 km sample image](/img/datasets/ab75e1cd.jpg)

*Sample image from the Google Earth Engine data catalog (COPERNICUS/MARINE/OC_GLO_BGC/TRANSPARENCY_MULTI_4KM); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Global Ocean Colour: Bio-Geo-Chemical, L4, from Satellite Observations, Transparency, Multi-Sensor, 4KM

## What this dataset is

The Global Ocean Colour (Copernicus-GlobColour) dataset is a Bio-Geo-Chemical (BGC) product developed by ACRI-ST, derived from multiple satellite sources such as SeaWiFS, MODIS and OLCI. It provides a comprehensive range of oceanographic variables, including chlorophyll (CHL), phytoplankton functional types and sizes (PFT), primary production (PP), suspended matter (SPM), Secchi transparency depth (ZSD), diffuse attenuation (KD490), particulate backscattering (BBP), absorption coefficient (CDM), reflectance (RRS) and more.

This dataset is a global product from the Copernicus Marine Service that provides key information on ocean transparency. It is a gap-free multi-sensor dataset that includes two primary layers: KD490, which measures light absorption, and ZSD, a traditional measure of water clarity. This comprehensive, daily product is vital for monitoring marine ecosystems, water quality, and light availability.

Note: the provider may remove Copernicus Marine data (especially Near Real-Time, NRT, observations) from their repository after some time, possibly aggregating that data into different (e.g. monthly) products. However, the corresponding assets remain available in the Earth Engine collection.

## Coverage and time range

- Coverage: Global ocean
- Time range: 2025-02-10 to 2026-10-26

## Resolution and specifications

- Spatial resolution: about 4,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| KD490 | Diffuse attenuation coefficient at 490 nm | 4000 |  |
| KD490_uncertainty | Diffuse attenuation coefficient at 490 nm - The uncertainty as measured in hundredths of a percent (e.g., a value of 5000 means 50%). | 4000 |  |
| ZSD | Secchi disk depth Transparency | 4000 |  |
| ZSD_uncertainty | Secchi disk depth Transparency - The uncertainty as measured in hundredths of a percent (e.g., a value of 5000 means 50%). | 4000 |  |
| flags | Land water mask bit.    * 0: Water   * 1: Land | 4000 |  |

## What you can use it for

- Water clarity and transparency monitoring
- Light availability for marine ecosystems
- Water quality assessment at global scale

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('COPERNICUS/MARINE/OC_GLO_BGC/TRANSPARENCY_MULTI_4KM');
```

- Earth Engine ID: `COPERNICUS/MARINE/OC_GLO_BGC/TRANSPARENCY_MULTI_4KM`
- Providers: Copernicus, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_MARINE_OC_GLO_BGC_TRANSPARENCY_MULTI_4KM
* [User's Guide](https://documentation.marine.copernicus.eu/PUM/CMEMS-OC-PUM.pdf)
* [Quality Information Document](https://documentation.marine.copernicus.eu/QUID/CMEMS-OC-QUID-009-101to104-111-113-116-118.pdf)
* [Copernicus Marine Datastore](https://data.marine.copernicus.eu/products)

## License and citation

- License: CC-BY-4.0
- Keywords: copernicus, oceans
- Citation: Copernicus Global Ocean Colour:  Global Ocean Satellite Observations,
ACRI-ST company (Sophia Antipolis, France) is providing Bio-Geo-Chemical
(BGC) products based on the Copernicus-GlobColour processor.
[doi:10.48670/moi-00279](https://doi.org/10.48670/moi-00279)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Global Ocean Colour — Optics, Multi-Sensor 4 km Monthly](/en/pages/b4a5e847/)
- [Global Ocean Colour — Primary Production, Multi-Sensor 4 km](/en/pages/6396836c/)
- [Global Ocean Colour — Reflectance, OLCI 300 m](/en/pages/f4ffb7b4/)
- [Global Ocean Colour — Reflectance, Multi-Sensor 4 km](/en/pages/472dc170/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
