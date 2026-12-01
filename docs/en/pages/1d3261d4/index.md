---
title: "NASA SRTM Digital Elevation 30m"
date: 2026-11-03 12:00:00
---

# NASA SRTM Digital Elevation 30m

<!-- imgpipe:hero -->
![NASA SRTM Digital Elevation 30m sample image](/img/datasets/1d3261d4.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/SRTMGL1_003); © the data provider.*
<!-- /imgpipe:hero -->

Original name: NASA SRTM Digital Elevation 30m

## What this dataset is

The Shuttle Radar Topography Mission (SRTM, see [Farr
et al. 2007](https://onlinelibrary.wiley.com/doi/10.1029/2005RG000183/full))
digital elevation data is an international research effort that
obtained digital elevation models on a near-global scale. This
SRTM V3 product (SRTM Plus) is provided by NASA JPL
at a resolution of 1 arc-second (approximately 30m).

This dataset has undergone a void-filling process using open-source data
(ASTER GDEM2, GMTED2010, and NED), as opposed to other versions that
contain voids or have been void-filled with commercial sources.
For more information on the different versions see the
[SRTM Quick Guide](https://lpdaac.usgs.gov/documents/13/SRTM_Quick_Guide.pdf).

## Coverage and time range

- Coverage: Spatial: near-global; temporal: February 2000; resolution: 30 m (1 arc-second).
- Time range: 2000-02-11 to 2000-02-22

## Resolution and specifications

- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| elevation | Elevation | 30 |  |

## What you can use it for

- Terrain analysis and geomorphology research.
- Elevation data for hydrological models.
- Terrain visualization and slope/aspect analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/SRTMGL1_003');
```

- Earth Engine ID: `USGS/SRTMGL1_003`
- Providers: NASA / USGS / JPL-Caltech, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003
* [User's Guide](https://lpdaac.usgs.gov/documents/179/SRTM_User_Guide_V3.pdf)
* [General Documentation](https://lpdaac.usgs.gov/documents/13/SRTM_Quick_Guide.pdf)
* [Algorithm Theoretical Basis Document (ATBD)](https://doi.org/10.1029/2005RG000183)

## License and citation

- License: proprietary
- Keywords: dem, elevation, elevation-topography, geophysical, nasa, srtm, topography, usgs
- Citation: Farr, T.G., Rosen, P.A., Caro, E., Crippen, R., Duren, R., Hensley,
S., Kobrick, M., Paller, M., Rodriguez, E., Roth, L., Seal, D.,
Shaffer, S., Shimada, J., Umland, J., Werner, M., Oskin, M., Burbank,
D., and Alsdorf, D.E., 2007, The shuttle radar topography mission:
Reviews of Geophysics, v. 45, no. 2, RG2004, at
[https://doi.org/10.1029/2005RG000183](https://doi.org/10.1029/2005RG000183).


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: elevation = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -56 to 60. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2000-02-11 to 2000-02-22. [Source: STAC extent.temporal.interval]
- Official visualization parameters: Elevation (bands elevation; stretch 0 – 6000; gamma [1.6]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Unless otherwise noted, images and video on JPL public web sites (public sites ending with a jpl.nasa.gov address) may be used for any purpose without prior permission. For more information and exceptions visit the [JPL Image Use Policy site](https://www.jpl.nasa.gov/imagepolicy/). (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 3. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: NASA / USGS / JPL-Caltech (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_SRTMGL1_003.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)
- [How to Download the ASTER Global DEM](/en/pages/da7fa1/)
- [CryoSat-2 Antarctica 1 km DEM](/en/pages/a0390601/)
- [GHSL: Global building volume 1975-2030 (P2023A)](/en/pages/a37f30e2/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
