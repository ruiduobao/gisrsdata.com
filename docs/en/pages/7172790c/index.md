---
title: "MethaneAIR L3 Concentration v1"
date: 2026-11-03 12:00:00
---

# MethaneAIR L3 Concentration v1

<!-- imgpipe:hero -->
![MethaneAIR L3 Concentration v1 sample image](/img/datasets/7172790c.jpg)

*Sample image from the Google Earth Engine data catalog (EDF/MethaneSAT/MethaneAIR/L3concentration); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MethaneAIR L3 Concentration v1

## What this dataset is

This dataset provides geospatial data for the total column dry air mole
fraction of methane in the atmosphere, "XCH4", as observed by the MethaneAIR
imaging spectrometer. XCH4 is defined as the total column amount (number of
molecules) of methane ("CH4") divided by the total amount of air (number of
molecules, water vapor amount removed) along the line of sight from the
airborne spectrometer to the earth's surface and back up to the sun.
Additional data layers are provided for reference: observed albedo at 1622
nm, surface pressure, and terrain height.

Methane is a potent greenhouse gas that has more than 80 times the warming power
of carbon dioxide over the first 20 years after it reaches the atmosphere. At
least 30% of today's global warming is driven by methane from human actions.
Cutting methane emissions associated with human activities - including avoidable
emissions from oil and gas operations, agriculture, and waste management - is
the single fastest way to slow the rate of global warming.

The aircraft was flown at 11.5 - 13 km altitude (37,000 - 43,000 feet),
acquiring 10 frames per second with a swath of 4.5 - 4.8 km with a 25 degree
field of view and 896 pixels across track, giving a native pixel size at
nadir of approximately 25m along track and 5 m across track. The
spectroscopic data are aggregated by 5 across track, giving a mean pixel
size of 25m x 25m. Concentrations (XCH4) are retrieved from these high
resolution (0.1 nm sampling, 0.3nm resolution), spatially distributed
spectra ([Chan Miller et al. (2024)](https://doi.org/10.5194/egusphere-2023-1962)),
then gridded on a 0.0001 x 0.0001 degree grid (approximately 10m x 8m over
the US). The precision of the gridded data is approximately 25 parts per
billion (1s, about 1.3%), and a spatial correlation length (1/e) of about
70m. There are some variations from flight-to-flight according to operating
conditions, look angle and surface albedo.

The flight pattern was typically a series of oval swaths in a Zamboni
pattern to cover a region, typically about 70 km x 100 km, over a 2 - 3 hour
interval. The data presented here are averaged where flight tracks overlap,
typically at the edges of each swath and in the urns at the top and bottom
of the Zamboni pattern.

This dataset was generated using MethaneAIR measurements taken on flights
between 30 July 2021 and 13 October 2023. MethaneAIR is an airborne precursor of
the MethaneSAT satellite mission, managed by [MethaneSAT LLC](https://www.methanesat.org/),
a wholly owned subsidiary of Environmental Defense Fund. Methane emission fluxes were produced using a geostatistical inverse
modeling framework on each of these Zamboni swaths.

For additional information about the MethaneAIR instrument, instrument
calibration and emission detections, please refer to recent publications by
[Loughner et al. (2021)](https://doi.org/10.1175/JAMC-D-20-0158.1),
[Staebell et al. (2021)](https://doi.org/10.5194/amt-14-3737-2021),
[Conway et al. (2023)](https://doi.org/10.5194/amt-2023-111),
[Chulakadabba et al. (2023)](https://doi.org/10.5194/egusphere-2023-822),
[Abbadi et al. (2023)](https://doi.org/10.31223/X51D4C),
[Omara et al. (2023)](https://doi.org/10.5194/essd-15-3761-2023),
and [Miller et al. (2023)](https://doi.org/10.5194/egusphere-2023-1962).

Contact the data provider for more information about the project at this
link: [https://www.methanesat.org/contact/](https://www.methanesat.org/contact/)

## Coverage and time range

- Coverage: Flight regions (mainly US oil and gas areas)
- Time range: 2021-08-06 to 2023-10-14

## Resolution and specifications

- Spatial resolution: about 10.2 m (native pixels ~25 m, gridded to ~10 m)
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| XCH4 | Retrieved column-averaged dry-air CH4 mole fraction. | 10.2 |  |
| albedo | Ratio of solar radiance at the ground to observed radiance at the sensor. | 10.2 |  |
| surface_pressure | Air pressure at the surface. | 10.2 |  |
| terrain_height | Elevation with respect to WGS84 reference ellipsoid. | 10.2 |  |

## What you can use it for

- High-resolution mapping of methane column concentrations
- Identifying methane emission hotspots in oil and gas regions
- Airborne precursor validation for the MethaneSAT mission

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('EDF/MethaneSAT/MethaneAIR/L3concentration');
```

- Earth Engine ID: `EDF/MethaneSAT/MethaneAIR/L3concentration`
- Providers: Environmental Defense Fund - MethaneSAT, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/EDF_MethaneSAT_MethaneAIR_L3concentration

## License and citation

- License: proprietary
- Keywords: atmosphere, climate, edf, emissions, ghg, methane, methaneair, methanesat
- Citation: Chan Miller, C., Roche, S., Wilzewski, J. S., Liu, X., Chance, K., Souri,
A. H., Conway, E., Luo, B., Samra, J., Hawthorne, J., Sun, K., Staebell, C.,
Chulakadabba, A., Sargent, M., Benmergui, J. S., Franklin, J. E., Daube, B.
C., Li, Y., Laughner, J. L., Baier, B. C., Gautam, R., Omara, M., and Wofsy,
S. C. 2023. Methane retrieval from MethaneAIR using the CO2 Proxy Approach:
A demonstration for the upcoming MethaneSAT mission, EGUsphere [preprint].
[doi:10.5194/egusphere-2023-19623](https://doi.org/10.5194/egusphere-2023-1962),


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [MethaneAIR L4 Area Sources v1](/pages/b2ba5320/)
- [MethaneAIR L4 Point Sources v1](/pages/32e81487/)
- [MethaneAIR L4 Area Sources 2021 [deprecated]](/pages/9a672fd8/)
- [MethaneAIR L4 Point Sources 2021 [deprecated]](/pages/aafea29a/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
