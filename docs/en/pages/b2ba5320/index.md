---
title: "MethaneAIR L4 Area Sources v1"
date: 2026-11-03 12:00:00
---

# MethaneAIR L4 Area Sources v1

<!-- imgpipe:hero -->
![MethaneAIR L4 Area Sources v1 sample image](/img/datasets/b2ba5320.jpg)

*Sample image from the Google Earth Engine data catalog (EDF/MethaneSAT/MethaneAIR/L4area); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MethaneAIR L4 Area Sources v1

## What this dataset is

**The area emissions model is still in development and not representative of
a final product.**

This dataset provides spatially disaggregated methane emission fluxes
(kg/hr) using measurements from MethaneAIR flights focused on oil and gas
producing regions throughout the United States. Total emissions for the
survey area are obtained by summing the pixel values.

Methane is a potent greenhouse gas that has more than 80 times the warming power
of carbon dioxide over the first 20 years after it reaches the atmosphere. At
least 30% of today's global warming is driven by methane from human actions.
Cutting methane emissions associated with human activities - including avoidable
emissions from oil and gas operations, agriculture, and waste management - is
the single fastest way to slow the rate of global warming.

Area emissions are estimated from observed XCH4 using a geostatistical inverse
model framework (see ["MethaneAIR L4 Area Sources"](EDF_MethaneSAT_MethaneAIR_L4area) dataset). An atmospheric transport model - 
the Stochastic Time-Inverted Lagrangian Transport model, "STILT";
[Lin et al. (2003)](https://doi.org/10.1029/2002JD003161),
[Fasoli et al. (2018)](https://doi.org/10.5194/gmd-11-2813-2018); driven by
meteorological data from the NOAA High-Resolution Rapid Refresh Model "HRRR" -
is used to link variations in observed XCH4 to potential upwind sources. A
hierarchical approach is used to separate XCH4 variations due to area emissions
from those due to point source emissions or inflow across the domain boundary
(the "background" concentration). Point source emissions are determined
individually (see ["MethaneAIR L4 Point Sources"](EDF_MethaneSAT_MethaneAIR_L4point) dataset) and pre-subtracted from the observed XCH4. An inverse model is then
used to estimate XCH4 inflow across the boundary domain. Finally, area emissions
are estimated using a geostatistical inverse model with an enforced non-negative solution. Total emissions are the sum of area and point source emissions.

This dataset was generated using MethaneAIR measurements taken on flights
between 30 July 2021 and 13 October 2023. MethaneAIR is an airborne precursor of
the MethaneSAT satellite mission, managed by [MethaneSAT LLC](https://www.methanesat.org/),
a wholly owned subsidiary of Environmental Defense Fund. The methane emission fluxes were produced using a geostatistical inverse
modeling framework specialized to exploit the high spatial resolution, wide
spatial coverage, and high precision of MethaneAIR data. Not all data
products are available for all flights.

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

- Coverage: US oil and gas producing regions
- Time range: 2021-07-30 to 2023-10-13

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| flux | Methane emissions traceable to a 1km^2 area. | 1000 |  |

## What you can use it for

- Area-source methane emission estimation for oil and gas regions
- Building regional methane emission inventories
- Evaluating mitigation measures

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('EDF/MethaneSAT/MethaneAIR/L4area');
```

- Earth Engine ID: `EDF/MethaneSAT/MethaneAIR/L4area`
- Providers: Environmental Defense Fund - MethaneSAT, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/EDF_MethaneSAT_MethaneAIR_L4area

## License and citation

- License: proprietary
- Keywords: atmosphere, climate, edf, emissions, ghg, methane, methaneair, methanesat
- Citation: Chulakadabba, A., Sargent, M., Lauvaux, T., Benmergui, J. S., Franklin, J.
E., Chan Miller, C., Wilzewski, J. S., Roche, S., Conway, E., Souri, A. H.,
Sun, K., Luo, B., Hawthrone, J., Samra, J., Daube, B. C., Liu, X., Chance,
K., Li, Y., Gautam, R., Omara, M., Rutherford, J. S., Sherwin, E. D.,
Brandt, A., and Wofsy, S. C. 2023. Methane point source quantification using
MethaneAIR: a new airborne imaging spectrometer, Atmos. Meas. Tech., 16,
5771-5785.
[doi:10.5194/amt-16-5771-2023](https://doi.org/10.5194/amt-16-5771-2023),


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [MethaneAIR L3 Concentration v1](/pages/7172790c/)
- [MethaneAIR L4 Point Sources v1](/pages/32e81487/)
- [MethaneAIR L4 Area Sources 2021 [deprecated]](/pages/9a672fd8/)
- [MethaneAIR L4 Point Sources 2021 [deprecated]](/pages/aafea29a/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
