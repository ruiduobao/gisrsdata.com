---
title: "MAPL-EMIT: Modeled Methane Enhancement and Plume Probability"
date: 2026-11-03 12:00:00
---

# MAPL-EMIT: Modeled Methane Enhancement and Plume Probability

<!-- imgpipe:hero -->
![MAPL-EMIT: Modeled Methane Enhancement and Plume Probability sample image](/img/datasets/f2e17038.jpg)

*Sample image from the Google Earth Engine data catalog (projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_enhancements_v1_0); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MAPL-EMIT: Modeled Methane Enhancement and Plume Probability

## What this dataset is

The Methane Analysis and Plume Localization with EMIT (MAPL-EMIT) enhancements dataset provides high-resolution (60m) methane (CH₄) enhancement maps and plume probabilities derived from radiance data captured by the Earth Surface Mineral Dust Source Investigation (EMIT) instrument which were generated and released as part of the research paper: "Publication to be updated, preprint: [https://arxiv.org/abs/2604.10094](https://arxiv.org/abs/2604.10094)"

Methane point-source emissions are a major driver of near-term climate forcing. Traditional space-based identification methods often rely on manual analyst review or matched-filter techniques that can miss smaller plumes. MAPL-EMIT addresses this using a deep learning vision transformer framework that simultaneously analyzes the full radiance spectrum and the spatial context of neighboring pixels. Validated on millions of synthetic plumes and real-world benchmarks, the model achieves significantly lower detection limits, capturing weaker plumes and more plausible emissions than human analysts.

This dataset provides model-generated granule-level methane enhancements (in ppm-m) along with plume probability scores for each pixel. You can also explore and visualize the enhancement data interactively through the [MAPL-EMIT EE App](https://nature-trace.projects.earthengine.app/view/mapl-emit). If you are interested in plume level data, please see [MAPL-EMIT Plumes](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_ghg_emit_mapl_emit_plumes_v1_0).

The data is provided on a per-pixel basis:

* **Enhancements:** The estimated column-integrated methane enhancement (ppm-m).
* **Plume Probability:** A score (0 to 1) representing the model's confidence that the pixel contains a methane plume.

**Example Uses:**

* **Enhancement based flux inversion:** Using the granule level enhancements paired with winds and other relevant sources to produce flux inversion estimates. 
* **Algorithm Development & Cross-Validation:** Utilizing the raw pixel-level enhancements and probabilities to develop custom plume identification algorithms, or comparing against other retrieval techniques.
* **Detailed Morphological Studies:** Analyzing the continuous spread and diffusion of a plume without relying on pre-computed discrete bounding polygons.

**Limitations:**

* **Enhancement noise:** The enhancements can be noisy, especially when we are looking at very low enhancements which can either be missed out by the model entirely or incorrectly estimated. We observe that the SNR (signal-to-noise ratio) for MAPL-EMIT enhancements is much higher than Matched Filter or other approaches, however, noise still exists and should be handled accordingly.
* **Instrument coverage:** Data coverage is constrained by EMIT's orbital sampling and field-of-view; observations are only available for locations and times when the instrument collected measurements from the International Space Station.
* **Environmental Factors:** Model performance degrades in scenarios with heavy cloud cover, shadows, or low-albedo (dark) surfaces, which reduce the quality of the hyperspectral radiance signal.

## Coverage and time range

- Coverage: Spatial: EMIT coverage; temporal: 2022 to 2026; resolution: 60 m.
- Time range: 2022-08-10 to 2026-06-09

## Resolution and specifications

- Spatial resolution: about 60 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| methane_enhancement | Methane enhancement (ppm-m) | 60 |  |
| plume_probability | Plume probability | 60 |  |

## What you can use it for

- Methane plume detection and flux inversion.
- Develop plume identification algorithms and cross-validation.
- Analyse plume morphology and diffusion.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_enhancements_v1_0');
```

- Earth Engine ID: `projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_enhancements_v1_0`
- Providers: Google Research, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_ghg_emit_mapl_emit_enhancements_v1_0

## License and citation

- License: CC-BY-4.0
- Keywords: atmosphere, emit, ghg, methane
- Citation: Batchu, V. V., Conserva, M., Wilson, A., Michalak, A. M., Gulshan, V., Brodrick, P. G., Thorpe, A. K., & Arsdale, C. V. (2026). Global monitoring of methane point sources using deep learning on hyperspectral radiance measurements from EMIT. arXiv preprint arXiv:2604.10094.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [MAPL-EMIT: Modeled Methane Plumes](/pages/d9121f09/)
- [AERDB_D3_VIIRS_NOAA20.002: VIIRS/NOAA-20 Deep Blue Aerosol Optical Depth Daily L3 Global 1.0 Deg Grid](/en/pages/fa53b9c1/)
- [AERDB_D3_VIIRS_SNPP.002: VIIRS/SNPP Deep Blue Aerosol Optical Depth Daily L3 Global 1.0 Deg Grid](/en/pages/64c851e2/)
- [ERA5 Hourly — ECMWF Climate Reanalysis](/en/pages/2de85afd/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
