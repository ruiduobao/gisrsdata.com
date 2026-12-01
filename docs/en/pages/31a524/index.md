---
title: "HydroSHEDS Global Rivers, Lakes, Basins and Wastewater Data"
date: 2022-05-25 09:23:09
---

# HydroSHEDS Global Rivers, Lakes, Basins and Wastewater Data

## What this dataset is

This page recommends a global hydrological geographic database from **HydroSHEDS**, containing both vector and raster data: the HydroSHEDS core hydrological raster data, the HydroATLAS hydrological atlas, HydroBASINS basin vectors, HydroRIVERS river vectors, HydroLAKES lake vectors, HydroWASTE wastewater treatment plants (CSV data), and GloRic, the global river classification; HydroFALLS waterfall data have not yet been released. The current data version is V1, mainly produced from the SRTM DEM. According to the original page, the next version, HydroSHEDS v2, was planned for release in 2022, produced from TanDEM-X data, and was still under development and testing at the time.

## Coverage and time range

- Coverage: seamless global coverage
- Version: V1 (based on the SRTM DEM); see above for the v2 plans

## Resolution and specifications

- The HydroSHEDS core hydrological rasters mainly come from the 3″ (3 arc-second) SRTM DEM data; north of 60°N the SRTM DEM data are missing and were supplemented with the lower-quality HYDRO1K DEM
- HydroWASTE contains information on 58,502 wastewater treatment plants worldwide (population served, outflow velocity, wastewater treatment level, etc.)
- GloRic provides river types and sub-classifications for all rivers in HydroRIVERS, with 127 river reach types in total

## What you can use it for

- Delineating basins and sub-basins, and extracting river and lake vectors for hydrological analysis
- Global basin, river and lake environmental analysis using the rich attribute information of HydroATLAS
- Examining the distribution and treatment levels of wastewater treatment plants worldwide
- Studying global river types by hydrological, physio-climatic and geomorphic classification

## Seamless global hydrography: basin, river, lake, wastewater treatment and river type vector data

I would like to recommend to everyone a set of global seamless river, lake, basin, wastewater treatment plant and river classification vector data from HydroSHEDS. The current data version is V1, mainly produced from the SRTM DEM. The next version, HydroSHEDS v2 data, is planned for release in 2022, produced from TanDEM-X data, and is currently still under development and testing.

This hydrography and basin dataset is a complete hydrological geographic database containing vector and raster data, with a large amount of hydrography and basin data. It mainly consists of the following parts:

- HydroSHEDS core hydrological raster data
- HydroATLAS hydrological atlas, containing vectors and rich attribute information
- HydroBASINS basin vectors
- HydroRIVERS river vectors
- HydroLAKES lake vectors
- HydroWASTE wastewater treatment plants (CSV data)
- GloRic global river classification
- HydroFALLS waterfall data (not yet released)

## HydroSHEDS core hydrological raster data

### Data introduction

The HydroSHEDS core hydrological raster data are a series of raster datasets at different resolutions. They mainly come from the 3″ SRTM DEM data; because SRTM DEM data are missing north of 60°N, the lower-quality HYDRO1K DEM was used to fill the gap. The main contents are:

- Void-filled DEM
- Conditioned DEM
- Flow Direction
- Flow Accumulation
- Flow Length
- Land Mask

![](http://pics.landcover100.com/pics/20222225/628d85c648583.png)HydroSHEDS

### References

When using this data, please cite the following reference:

1. Lehner, B., Verdin, K., Jarvis, A. (2008). New global hydrography derived from spaceborne elevation data. Eos, Transactions, American Geophysical Union, 89(10): 93–94. https://doi.org/10.1029/2008eo100001

### Download address

- https://www.hydrosheds.org/hydrosheds-core-downloads

![](http://pics.landcover100.com/pics/20222225/628d862449796.png)Multiple datasets available for download

## HydroATLAS hydrological atlas

### Data introduction

The HydroATLAS hydrological atlas provides data on all basins, rivers and lakes worldwide, and contains rich attribute information.

![](http://pics.landcover100.com/pics/20222225/628d864285409.png)

### References

When using this data, please cite the following references:

1. Linke, S., Lehner, B., Ouellet Dallaire, C., Ariwi, J., Grill, G., Anand, M., Beames, P., Burchard-Levine, V., Maxwell, S., Moidu, H., Tan, F., Thieme, M. (2019). Global hydro-environmental sub-basin and river reach characteristics at high spatial resolution. Scientific Data 6: 283. doi: https://doi.org/10.1038/s41597-019-0300-6
2. Lehner, B., Messager, M.L., Korver, M.C., Linke, S. (in revision). Global hydro-environmental lake characteristics at high spatial resolution. Scientific Data.

### Data download address

- https://www.hydrosheds.org/hydroatlas

## HydroBASINS basin vectors, HydroRIVERS river vectors, HydroLAKES lake vectors

### Data introduction

Similar to the atlas content above, but with less attribute information — mainly the global basin, river and lake vectors.

![](http://pics.landcover100.com/pics/20222225/628d868186803.png)Global basins and sub-basins

![图片](data:image/gif;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVQImWNgYGBgAAAABQABh6FO1AAAAABJRU5ErkJggg==)Global rivers

![](http://pics.landcover100.com/pics/20222225/628d86bdd6cbb.png)Global lakes

### References

When using this data, please cite the following references:

1. Lehner, B., Grill G. (2013). Global river hydrography and network routing: baseline data and new approaches to study the world's large river systems. Hydrological Processes, 27(15): 2171–2186. https://doi.org/10.1002/hyp.9740
2. Messager, M.L., Lehner, B., Grill, G., Nedeva, I., Schmitt, O. (2016). Estimating the volume and age of water stored in global lakes using a geo-statistical approach. Nature Communications, 7: 13603. https://doi.org/10.1038/ncomms13603

### Data download addresses

- Basins https://www.hydrosheds.org/products/hydrobasins
- Rivers https://www.hydrosheds.org/products/hydrorivers
- Lakes https://www.hydrosheds.org/products/hydrolakes

## HydroWASTE wastewater treatment plants

### Data introduction

HydroWASTE is a global wastewater treatment plant information database, containing information on 58,502 wastewater treatment plants worldwide. The main contents include:

- Population served
- Outflow velocity
- Wastewater treatment level

![](http://pics.landcover100.com/pics/20222225/628d86e22a3f2.png)Wastewater treatment plant data

### References

When using this data, please cite the following reference:

1. Ehalt Macedo, H., Lehner, B., Nicell, J., Grill, G., Li, J., Limtong, A., Shakya, R. (2022). Distribution and characteristics of wastewater treatment plants within the global river network. Earth System Science Data, 14(2): 559–577. https://doi.org/10.5194/essd-14-559-2022

### Data download address

- Website: https://www.hydrosheds.org/products/hydrowaste

## GloRic global river classification

### Data introduction

The GloRic global river classification data provide river types and sub-classifications for all rivers included in HydroRIVERS, with 127 river reach types in total, providing hydrological, physio-climatic and geomorphic classifications.

![](http://pics.landcover100.com/pics/20222225/628d8730dd2d8.png)Global river classification data

### References

When using this data, please cite the following references:

1. Ouellet Dallaire, C., Lehner, B., Sayre, R., Thieme, M. (2019). A multidisciplinary framework to derive global river reach classifications at high spatial resolution. Environmental Research Letters, 14(2): 024003. https://doi.org/10.1088/1748-9326/aad8e9
2. Ouellet Dallaire, C., Lehner, B., Creed, I. (2020): Multidisciplinary classification of Canadian river reaches to support the sustainable management of freshwater systems. Canadian Journal of Fisheries and Aquatic Sciences, 77(2): 326–341. https://doi.org/10.1139/cjfas-2018-0284

### Download address

- https://www.hydrosheds.org/products/gloric

## Download method

Because this data are hosted abroad, downloading may be relatively slow. I recommend using MOTRIX to download. If you don't know MOTRIX yet, see the article below:

- [Tool sharing: how to quickly download online resources](https://mp.weixin.qq.com/s?__biz=MzI4OTU3NTY1OA==&mid=2247488208&idx=1&sn=5808715dcb6ecd8b72cd1848163b66e3&scene=21#wechat_redirect)

## License and citation

Each HydroSHEDS product on this page lists its own references in the corresponding section above; when using the data, cite the reference given for that product (for example, Lehner, Verdin & Jarvis 2008 for the core rasters, and Linke et al. 2019 for HydroATLAS).

## Author

![](http://pics.landcover100.com/pics//image/202201281759734.png)

## Related datasets

- [WWF HydroSHEDS Basins Level 1](/en/pages/013cb671/)
- [WWF HydroATLAS Basins Level 09](/en/pages/090adaef/)
- [WWF HydroSHEDS Void-Filled DEM, 3 Arc-Seconds](/en/pages/3df06780/)
- [Hydrogeology](/en/pages/0e8ad4/)
