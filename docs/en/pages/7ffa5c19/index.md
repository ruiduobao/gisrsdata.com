---
title: "ArcticDEM Mosaic V4.1"
date: 2026-11-03 12:00:00
---

# ArcticDEM Mosaic V4.1

<!-- imgpipe:hero -->
![ArcticDEM Mosaic V4.1 sample image](/img/datasets/7ffa5c19.jpg)

*Sample image from the Google Earth Engine data catalog (UMN/PGC/ArcticDEM/V4/2m_mosaic); © the data provider.*
<!-- /imgpipe:hero -->

Original name: ArcticDEM Mosaic V4.1

## What this dataset is

ArcticDEM is a National Geospatial-Intelligence Agency (NGA) and National
Science Foundation (NSF) public-private initiative to automatically produce
a high-resolution, high-quality digital surface model (DSM) of the Arctic
using optical stereo imagery, high-performance computing, and open source
photogrammetry software. It includes vegetation, tree canopy, buildings, and
other man-made surface features. The 2m asset is a collection of strips rather
than a single mosaic due to projection differences between strips.

Mosaicked DEM files are compiled from the best quality strip DEM files
which have been blended and feathered to reduce void areas and edge-matching
artifacts. Filtered IceSAT altimetry data has been applied to the raster
files to improve absolute accuracy.

These version (V4.1) mosaics include additional raster bands:
'count', 'mad','mindate', and 'maxdate' to provide
information on data provenance and uncertainty.

## Coverage and time range

- Coverage: Spatial: Arctic; temporal: 2012 to 2020; resolution: 2 m.
- Time range: 2012-06-03 to 2020-09-03

## Resolution and specifications

- Spatial resolution: about 2 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| elevation | Elevation | 2 |  |
| count | Number of source DEMs used to calculate the elevation value at that pixel. | 2 |  |
| mad | Median absolute deviation of the stack of source datasets from the median elevation value. | 2 |  |
| mindate | Earliest date of the source DEMs used to build the mosaic, as the number of days since January 1, 2000. | 2 |  |
| maxdate | Latest date of the source DEMs used to build the mosaic, as the number of days since January 1, 2000. | 2 |  |
| datamask | Data mask indicates whether the elevation was 0 or 1. where 0 indicates , Filled/merged with another dataset or masked out as NoData in quality control steps. 1 indicates output by SETSM, the Ohio State University’s Surface Extraction with TIN-based Search-space Minimization software package. | 2 |  |

## What you can use it for

- Polar terrain analysis and glacier research.
- High-resolution elevation for polar expeditions and mapping.
- Monitor polar surface elevation change.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('UMN/PGC/ArcticDEM/V4/2m_mosaic');
```

- Earth Engine ID: `UMN/PGC/ArcticDEM/V4/2m_mosaic`
- Providers: University of Minnesota Polar Geospatial Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UMN_PGC_ArcticDEM_V4_2m_mosaic

## License and citation

- License: proprietary
- Keywords: arctic, dem, elevation-topography, geophysical, pgc, umn
- Citation: DEM(s) created by the Polar Geospatial Center from DigitalGlobe, Inc. imagery.
Porter, Claire; Morin, Paul; Howat, Ian; Noh, Myoung-Jon; Bates, Brian;
Peterman, Kenneth; Keesey, Scott; Schlenk, Matthew; Gardiner, Judith;
Tomko, Karen; Willis, Michael; Kelleher, Cole; Cloutier, Michael; Husby, Eric;
Foga, Steven; Nakamura, Hitomi; Platson, Melisa; Wethington, Michael, Jr.;
Williamson, Cathleen; Bauer, Gregory; Enos, Jeremy; Arnold, Galen; Kramer, William;
Becker, Peter; Doshi, Abhijit; D'Souza, Cristelle; Cummens, Pat; Laurier, Fabien;
Bojesen, Mikkel, 2018, ArcticDEM, Harvard Dataverse, V1, [Date Accessed].

- DOI: 10.7910/DVN/OHHUKH

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: elevation = m; mad = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude 50 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2012-06-03 to 2020-09-03. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 2 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Elevation (bands elevation; stretch -50 – 1000; palette 0d13d8, 60e1ff, ffffff); Data Count (bands count; stretch 0 – 10; palette black, blue, purple, cyan, green, yellow, red); MAD (bands mad; stretch 0 – 50; palette 006633, E69800, D4E157, FFF59D); Data Mask (bands datamask; stretch 0 – 1; palette black, white). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): National Science Foundation (PGC's primary funding source) policy requires researchers to acknowledge NSF support in all publications, web pages, and media interviews. By using PGC data in Earth Engine, users agree to cite PGC and its sponsorship by the NSF. The original source of any third-party data supplied by PGC must also be properly attributed. For more information see the PGC's [Acknowledgement Policy](https://www.pgc.umn.edu/guides/user-services/acknowledgement-policy/). (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 4.1; latest-version: UMN_PGC_ArcticDEM_V4_2m_mosaic; predecessor-version: UMN_PGC_ArcticDEM_V3_2m_mosaic. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: University of Minnesota Polar Geospatial Center (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UMN/UMN_PGC_ArcticDEM_V4_2m_mosaic.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [ArcticDEM Strips](/pages/c2e20357/)
- [REMA Mosaic](/pages/74767b42/)
- [REMA Strips 2m](/pages/21b57013/)
- [REMA Strips 8m](/pages/8f5528a7/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
