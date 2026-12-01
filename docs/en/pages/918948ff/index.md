---
title: "NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Americas"
date: 2026-11-03 12:00:00
---

# NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Americas

<!-- imgpipe:hero -->
![NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Americas sample image](/img/datasets/918948ff.jpg)

*Sample image from the Google Earth Engine data catalog (projects/planet-nicfi/assets/basemaps/americas); © the data provider.*
<!-- /imgpipe:hero -->

Original name: NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Americas

## What this dataset is

This image collection provides access to high-resolution satellite
monitoring of the tropics for the primary purpose of reducing and reversing the
loss of tropical forests, contributing to combating climate change, conserving
biodiversity, contributing to forest regrowth, restoration and enhancement, and
facilitating sustainable development, all of which must be Non-Commercial Use.

To learn how to access the Basemaps, follow the
[sign up instructions here](https://docs.planet.com/platform/integrations/google-earth-engine/nicfi-gee/).

The NICFI Satellite Data Program mosaics (also referred to as Planet-NICFI
mosaics) contain both monthly and biannual collections generated every
6 months.  The type of the mosaic is stored in the image metadata field
'cadence'. Use that field along with the start and end date for each mosaic
to find the desired imagery.

Full details about the Basemaps are available in
[NICFI Satellite Data Program Basemap spec](https://assets.planet.com/docs/NICFI_Basemap_Spec_Addendum.pdf).

For more information about the NICFI (Norway's International Climate
and Forest Initiative) Satellite Data Program and the data offered,
please visit
[the Program's website](https://assets.planet.com/docs/NICFI_General_FAQs.pdf).

In support of NICFI's mission, you can use this data for a number of projects
including, but not limited to:

* Advance scientific research about the world's tropical forests and the
  critical services they provide.
* Implement and improve policies for sustainable forest management and land
  use in developing tropical forest countries and jurisdictions.
* Increase transparency and accountability in the tropics.
* Protect and improve the rights of indigenous peoples and local communities
  in tropical forest countries.
* Innovate solutions towards reducing pressure on forests from global
  commodities and financial markets.

## Coverage and time range

- Coverage: Spatial: tropical Americas; temporal: Dec 2015 to Sep 2026; resolution: 4.77 m.
- Time range: 2015-12-01 to 2026-09-01

## Resolution and specifications

- Spatial resolution: about 4.77 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| B | Blue | 4.77 |  |
| G | Green | 4.77 |  |
| R | Red | 4.77 |  |
| N | Near-infrared | 4.77 |  |

## What you can use it for

- Tropical forest monitoring.
- High-resolution basemaps for deforestation reduction and forest restoration.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/planet-nicfi/assets/basemaps/americas');
```

- Earth Engine ID: `projects/planet-nicfi/assets/basemaps/americas`
- Providers: Planet, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_planet-nicfi_assets_basemaps_americas

## License and citation

- License: proprietary
- Keywords: basemaps, forest, nicfi, planet, satellite-imagery, sr, surface-reflectance, tropics
- Citation: Planet Team (2017). Planet Application Program Interface: In Space for Life
on Earth. San Francisco, CA. [https://api.planet.com](https://api.planet.com)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Africa](/pages/b0803602/)
- [NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Asia](/pages/c5b72586/)
- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
