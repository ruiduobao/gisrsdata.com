---
title: "Global Power Plant Database"
date: 2026-11-03 12:00:00
---

# Global Power Plant Database

<!-- imgpipe:hero -->
![Global Power Plant Database sample image](/img/datasets/701c4f84.jpg)

*Sample image from the Google Earth Engine data catalog (WRI/GPPD/power_plants); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Global Power Plant Database

## What this dataset is

The Global Power Plant Database is a comprehensive, open source
database of power plants around the world. It centralizes
power plant data to make it easier to navigate, compare and draw
insights. Each power plant is geolocated and entries contain
information on plant capacity, generation, ownership, and fuel type.
As of June 2018, the database includes around 28,500 power plants
from 164 countries.
It will be continuously updated as data becomes available.

The methodology for the dataset creation is given in the World Resources
Institute publication
["A Global Database of Power Plants"](https://www.wri.org/publication/global-power-plant-database).

Associated code for the creation of the dataset can be found on
[GitHub](https://github.com/wri/global-power-plant-database).
The bleeding-edge version of the database (which may contain substantial
differences from the release in Earth Engine) is available on GitHub as well.

If you use this dataset, the provider (WRI) has requested that you
[register your use](https://goo.gl/ivTvkd) and (optionally)
sign up to receive update notifications.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2018; type: vector/table.
- Time range: 2018-06-11 to 2018-06-11

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| country | STRING | 3-character country code corresponding to the ISO 3166-1 alpha-3 specs |
| country_lg | STRING | Longer form of the country designation |
| name | STRING | Name or title of the power plant, generally in Romanized form |
| gppd_idnr | STRING | 10- or 12-character identifier for the power plant |
| capacitymw | DOUBLE | Electrical generating capacity in megawatts |
| latitude | DOUBLE | Geolocation in decimal degrees |
| longitude | DOUBLE | Geolocation in decimal degrees |
| fuel1 | STRING | Energy source used in electricity generation or export |
| fuel2 | STRING | Energy source used in electricity generation or export |
| fuel3 | STRING | Energy source used in electricity generation or export |
| fuel4 | STRING | Energy source used in electricity generation or export |
| comm_year | STRING | Year of plant operation, weighted by unit-capacity when data is available |
| owner | STRING | Majority shareholder of the power plant, generally in Romanized form |
| source | STRING | Entity reporting the data; could be an organization, report, or document, generally in Romanized form |
| url | STRING | Web document corresponding to the "source" field |
| src_latlon | STRING | Attribution for geolocation information |
| cap_year | DOUBLE | Year the capacity information was reported |
| gwh_2013 | DOUBLE | Electricity generation in gigawatt-hours reported for the year 2013 |
| gwh_2014 | DOUBLE | Electricity generation in gigawatt-hours reported for the year 2014 |
| gwh_2015 | DOUBLE | Electricity generation in gigawatt-hours reported for the year 2015 |
| gwh_2016 | DOUBLE | Electricity generation in gigawatt-hours reported for the year 2016 |
| gwh_estimt | DOUBLE | Estimated annual electricity generation in gigawatt-hours for the year 2015 |

## What you can use it for

- Global power infrastructure analysis.
- Compare generation capacity and fuel mix by country.
- Plant inventory for energy-transition research.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('WRI/GPPD/power_plants');
```

- Earth Engine ID: `WRI/GPPD/power_plants`
- Providers: World Resources Institute, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WRI_GPPD_power_plants

## License and citation

- License: CC-BY-4.0
- Keywords: energy, infrastructure, infrastructure-boundaries, power, power-plants, table, wri
- Citation: Global Energy Observatory, Google, KTH Royal Institute of Technology in
Stockholm, University of Groningen, World Resources Institute. 2018. Global
Power Plant Database. Published on Resource Watch and Google Earth Engine;
[https://resourcewatch.org/](https://resourcewatch.org/)
[https://earthengine.google.com/](https://earthengine.google.com/)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2018-06-11 to 2018-06-11. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 1.1.0. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: World Resources Institute (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_GPPD_power_plants.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [GHSL: Global settlement characteristics (10 m) 2018 (P2023A)](/en/pages/465f5706/)
- [GHSL: Global built-up surface 10m (P2023A)](/en/pages/a10e4a06/)
- [GHSL: Global built-up surface 1975-2030 (P2023A)](/en/pages/9724c860/)
- [GHSL: Degree of Urbanization 1975-2030 V2-0 (P2023A)](/en/pages/5396cca7/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
