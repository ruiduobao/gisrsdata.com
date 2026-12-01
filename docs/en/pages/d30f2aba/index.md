---
title: "Malaria Atlas Project Accessibility to Cities 2015"
date: 2026-11-03 12:00:00
---

# Malaria Atlas Project Accessibility to Cities 2015

<!-- imgpipe:hero -->
![Malaria Atlas Project Accessibility to Cities 2015 sample image](/img/datasets/d30f2aba.jpg)

*Sample image from the Google Earth Engine data catalog (projects/malariaatlasproject/assets/accessibility/accessibility_to_cities/2015_v1_0); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Malaria Atlas Project Accessibility to Cities 2015

## What this dataset is

This global accessibility map enumerates land-based
travel time to the nearest densely-populated area for all areas
between 85 degrees north and 60 degrees south for a nominal year 2015.

Densely-populated areas are defined as contiguous areas
with 1,500 or more inhabitants per square kilometer or a majority
of built-up land cover types coincident with a population center
of at least 50,000 inhabitants.

This map was produced through
a collaboration between the University of Oxford Malaria Atlas
Project (MAP), Google, the European Union Joint Research Centre
(JRC), and the University of Twente, Netherlands. The underlying
datasets used to produce the map include roads (comprising the
first ever global-scale use of Open Street Map and Google roads
datasets), railways, rivers, lakes, oceans, topographic conditions
(slope and elevation), landcover types, and national borders.

These datasets were each allocated a speed or speeds of travel in terms
of time to cross each pixel of that type. The datasets were then
combined to produce a "friction surface": a map where
every pixel is allocated a nominal overall speed of travel based
on the types occurring within that pixel. Least-cost-path algorithms
(running in Google Earth Engine and, for high-latitude areas, in
R) were used in conjunction with this friction surface to calculate
the time of travel from all locations to the nearest city (by travel
time). Cities were determined using the high-density-cover product
created by the Global Human Settlement Project.

Each pixel in the resultant accessibility map thus represents the modeled 
shortest time from that location to a city.

Source dataset credits are as described in the accompanying paper.

## Coverage and time range

- Coverage: Spatial: global (85°N to 60°S); temporal: 2015; resolution: 927.67 m.
- Time range: 2015-01-01 to 2016-01-01

## Resolution and specifications

- Spatial resolution: about 927.67 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| accessibility | Travel time to the nearest densely-populated area. | 927.67 |  |

## What you can use it for

- Global urban accessibility analysis.
- Travel-time data for health and development planning.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('projects/malariaatlasproject/assets/accessibility/accessibility_to_cities/2015_v1_0');
```

- Earth Engine ID: `projects/malariaatlasproject/assets/accessibility/accessibility_to_cities/2015_v1_0`
- Providers: Malaria Atlas Project, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_malariaatlasproject_assets_accessibility_accessibility_to_cities_2015_v1_0

## License and citation

- License: CC-BY-4.0
- Keywords: accessibility, map, population
- Citation: D.J. Weiss, A. Nelson, H.S. Gibson, W. Temperley, S. Peedell, A.
Lieber, M. Hancher, E. Poyart, S. Belchior, N. Fullman, B. Mappin,
U. Dalrymple, J. Rozier, T.C.D. Lucas, R.E. Howes, L.S. Tusting,
S.Y. Kang, E. Cameron, D. Bisanzio, K.E. Battle, S. Bhatt, and
P.W. Gething. A global map of travel time to cities to assess inequalities
in accessibility in 2015. Nature (2018).
[doi:10.1038/nature25181](https://doi.org/10.1038/nature25181)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Malaria Atlas Project Accessibility to Healthcare 2019](/pages/3d15e06b/)
- [Malaria Atlas Project Accessibility to Healthcare 2019 (Walking Only)](/pages/6bdd5894/)
- [Malaria Atlas Project Global Friction Surface 2015](/pages/71a698eb/)
- [Malaria Atlas Project Global Friction Surface 2019](/pages/5d6c0b1e/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
