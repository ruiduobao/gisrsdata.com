---
title: "Dynamic World: Google's Near-Real-Time 10 m Land Cover"
date: 2022-07-02 15:09:55
---

# Dynamic World: Google's Near-Real-Time 10 m Land Cover

## What this dataset is

This page introduces Google's **Dynamic World NRT** — a "near-real-time" (NRT) global land use / land cover dataset. Traditional global land cover products have historically been produced once a year, with a large lag between image processing and dataset release; Dynamic World instead uses deep learning to automatically classify 10 m Sentinel-2 imagery, so a classification result is generated as soon as new imagery arrives. Depending on latitude, Sentinel-2 revisits every 2–5 days, so this dataset updates in near real time with the satellite imagery.

It contains nine land cover types: water, grass, trees, flooded vegetation, crops, shrub, built area, bare ground, and snow/ice. It also gives not only the class of each pixel but the probability of each class, so users can build custom aggregations and derivative products tailored to their needs and study areas. This page introduces its production workflow, an accuracy comparison with other products, the nine-class classification table, the data's features and preview methods, and finally the data entry point on GEE (Google Earth Engine) with a complete code example. The product is currently only available on GEE.

## Coverage and time range

- Coverage: global
- Time: 23 June 2015 to the present (the production workflow section of the original page states that the Dynamic World NRT product is available for the complete Sentinel-2 L1C series from 2015-06-27 to the present)

## Resolution and specifications

- Spatial resolution: 10 m
- Classes: nine land cover types, with per-pixel probabilities for each class
- Source data: Sentinel-2 L1C imagery (top-of-atmosphere reflectance)
- Updates: more than 5,000 Dynamic World images are generated every day, with global land cover updates every 2–5 days following the Sentinel-2 revisit
- Agreement with peer products: 73.8% (see the accuracy comparison table in the main text)

## What you can use it for

- Getting the current land cover status in near real time instead of waiting for annual products
- Building your own class aggregations and derivative products from the probability bands (such as the multi-temporal composite and Top-1 probability hillshade visualisation in this page's code)
- Before/after land cover change comparison between two points in time (this page uses the Yellow River estuary and the Sanjiang Plain in Northeast China as examples)
- Calling the `GOOGLE/DYNAMICWORLD/V1` image collection directly in GEE for regional analysis and export

## Google near-real-time land cover data

## Introduction

Data name: Dynamic World NRT

Data extent: global

Data period: 23 June 2015 – present

Data description: Global land cover products have historically been produced once a year, with a large lag between image processing and dataset release. Google has developed a new automated method that uses deep learning on 10 m Sentinel-2 imagery to achieve globally consistent, high-resolution near-real-time (NRT) land use / land cover (LULC) classification, containing nine land cover types: **water, grass, trees, flooded vegetation, crops, shrub, built area, bare ground, snow/ice**.

### Data production workflow

The model is trained using a combination of manually annotated imagery and unsupervised methods, and uses cloud computing on Earth Engine and the Google Cloud AI Platform to generate NRT predictions of LULC class probabilities for new and historical Sentinel-2 images. Dynamic World gives users a greater degree of flexibility **to generate custom aggregations and derivative products tailored to their needs and study areas**. The Dynamic World NRT product is **available for the complete Sentinel-2 L1C series from 2015-06-27 to the present**. Depending on latitude, the Sentinel-2 revisit frequency is between 2 and 5 days.

![](http://pics.landcover100.com/pics/20222202/62bff1d709a1b.png)



### Accuracy comparison

| Dataset                                                      | NRT     | Global  | Agreement | Scale (m) | Tiles |
| :----------------------------------------------------------- | :------ | :------ | :-------- | :-------- | :---- |
| Mapbiomas Amazonia 2018 (N.Brazil, Venezuela, Peru, Bolivia) | No      | No      | 54.8%     | 30        | 11    |
| ESA S2GLC Europe 2019                                        | No      | No      | 59.2%     | **10**    | 45    |
| ESA CCI 2018                                                 | No      | **Yes** | 61.6%     | 300       | 409   |
| ESA CGLS ProbaV 2019                                         | No      | **Yes** | 66.3%     | 100       | 409   |
| NLCD 2016 (30 m, CONUS + Alaska)                             | No      | No      | 66.7%     | 30        | 56    |
| Mapbiomas Brazil 2019                                        | No      | No      | 67.4%     | 30        | 20    |
| LCMAP 2017 (30 m, CONUS only)                                | No      | No      | **75.0%** | 30        | 48    |
| Dynamic World (NRT)                                          | **Yes** | **Yes** | 73.8%     | **10**    | 409   |

(Accuracy comparison with other similar data products)

### Land cover classification

Dynamic World land cover classification table

| Class ID | LULC Type          | Description                                                  | Examples                                                     |
| :------- | :----------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| 0        | Water              | • Water is present in the image. • Contains little-to-no sparse vegetation, no rock outcrop, and no built-up features like docks. • Does not include land that can or has previously been covered by water. | • Rivers • Ponds & Lakes • Ocean • Flooded Salt Pans         |
| 1        | Trees              | • Any significant clustering of dense vegetation, typically with a closed or dense canopy. • Taller and darker than surrounding vegetation (if surrounded by other vegetation). | • Wooded vegetation • Dense green shrubs • Cluster of dense, tall vegetation within savannas • Plantations such as apples, bananas, citrus, and rubber • Swamp (dense/tall vegetation with no obvious water) • Any mix of the above • Any burned areas of the above |
| 2        | Grass              | • Open areas covered in homogenous grasses with little to no taller vegetation. • Other homogenous areas of grass-like vegetation (blade-type leaves) that appear different from trees and shrubland. • Wild cereals and grasses with no obvious human plotting (i.e. not a structured field). | • Natural meadows and fields with sparse or no tree cover • Open savanna with little to no tree cover • Parks, golf courses, human manicured lawns, including large fields in urban settings like soccer and baseball. • Tree cut-throughs for power lines, gas etc. • Pastures • Reeds and marshes with no obvious flooding |
| 3        | Flooded vegetation | • Areas of any type of vegetation with obvious intermixing of water. • Do not assume an area is flooded if flooding is observed in another image. • Seasonally flooded areas that are a mix of grass/shrub/trees/bare ground. | • Flooded mangroves • Emergent vegetation                    |
| 4        | Crops              | • Human planted/plotted cereals, grasses, and crops.         | • Corn, wheat, soy, etc. • Hay and fallow plots of structured land |
| 5        | Shrub & Scrub      | • Mix of small clusters of plants or individual plants dispersed on a landscape that shows exposed soil and rock. • Scrub-filled clearings within dense forests that are clearly not taller than trees. Appear grayer/browner due to less dense leaf cover. | • Moderate to sparse cover of bushes, shrubs, and tufts of grass • Savannas with very sparse grasses, trees, or other plants |
| 6        | Built area         | • Clusters of human-made structures or individual very large human-made structures. • Contained industrial, commercial, and private building, and the associated parking lots. • A mixture of residential buildings, streets, lawns, trees, isolated residential structures or buildings surrounded by vegetative land covers. • Major road and rail networks outside of the predominant residential areas. • Large homogeneous impervious surfaces, including parking structures, large office buildings, and residential housing developments containing clusters of cul-de-sacs. | • Cluster of houses, can include smalls lawns or small patches of trees can be included • Dense villages, town, and cityscape (buildings and roads together) • Clusters of paved roads and large highways • Asphalt and other human-made surfaces |
| 7        | Bare ground        | • Areas of rock or soil containing very sparse to no vegetation. • Large areas of sand and deserts with no to little vegetation. • Large individual or dense networks of dirt roads. | • Exposed rock • Exposed soil • Desert and sand dunes • Dry salt flats and salt pans • Dried lake bottoms • Mines • Large empty lots in urban areas |
| 8        | Snow & Ice         | • Large homogenous areas of thick snow or ice, typically only in mountain areas or highest latitudes. • Large homogenous areas of snowfall. | • Glaciers • Permanent snowpack • Snowfall                   |



## Data features

**Near-real-time data**

More than 5,000 Dynamic World images are generated every day, while traditional methods of building land cover data can take months or years to produce. Using a novel deep learning approach based on Sentinel-2 Top of Atmosphere data, Dynamic World provides a global land cover update every 2–5 days depending on location.

![](http://pics.landcover100.com/pics/20222202/62bff301df559.gif)



**Per-pixel probabilities for the nine land cover classes**

A major benefit of the AI-driven approach is that the model looks at incoming Sentinel-2 satellite imagery and, for every pixel in the image, estimates the degree of tree cover, how built-up a particular area is, or the snow cover.



**10 m resolution**

Because the European Commission's Copernicus programme made ESA Sentinel data free and publicly available, products such as Dynamic World can provide land cover data at 10 m resolution, and higher-resolution quantitative data can produce more accurate results for the true state of the Earth's surface.

![](http://pics.landcover100.com/pics/20222202/62bff36eded99.gif)



## **Data preview**

Earth Engine Apps data visualisation (requires a connection that can access it):

https://sites.google.com/view/dynamic-world/home

https://www.dynamicworld.app/explore/

![](http://pics.landcover100.com/pics/20222202/62bff6ffe8beb.png)

(Visualisation interface)

![](http://pics.landcover100.com/pics/20222202/62bff72f1e800.png)

(Set the time and visualisation mode; by default the LUCC for the given time period is generated)



![](http://pics.landcover100.com/pics/20222202/62bff7776c4d3.png)

(Switch to the Before/After swipe mode)



![黄河入海口](http://pics.landcover100.com/pics/20222202/62bff04a40468.gif)

(The Yellow River estuary, comparing 2022-1-1 and 2022-6-1)



![东北三江平原](http://pics.landcover100.com/pics/20222202/62bff07d2c5e4.gif)

(The Sanjiang Plain in Northeast China, comparing 2022-1-1 and 2022-6-1)

## Data download



This data product is currently only supported on GEE.

URL:

[https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1#bands](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1#bands)

**GEE collection:**

![](http://pics.landcover100.com/pics/20222202/62bff79b178a9.png)

```
ee.ImageCollection("GOOGLE/DYNAMICWORLD/V1")
```

**GEE code:**

Link: https://code.earthengine.google.com/234b0b83917e66e0f77b896ad731a283

Code:

```javascript
//公众号  锐多宝的地理空间


// Creating Multi-Temporal Composites

// Extract the boundary for Dane County, Wisconsin
// from TIGER: US Countries 2018 dataset
var counties = ee.FeatureCollection('TIGER/2016/Counties');
var filtered = counties.filter(ee.Filter.eq('NAMELSAD', 'Dane County'));
var geometry = filtered.geometry();
Map.centerObject(geometry, 10)

// Filter the Dynamic World NRT collection
// for the year 2020 over the selected region.
var startDate = '2020-01-01';
var endDate = '2021-01-01';

var dw = ee.ImageCollection('GOOGLE/DYNAMICWORLD/V1')
  .filter(ee.Filter.date(startDate, endDate))
  .filter(ee.Filter.bounds(geometry))

// Create a Mode Composite
var classification = dw.select('label')
var dwComposite = classification.reduce(ee.Reducer.mode());

var dwVisParams = {
  min: 0,
  max: 8,
  palette: ['#419BDF', '#397D49', '#88B053', '#7A87C6',
    '#E49635', '#DFC35A', '#C4281B', '#A59B8F', '#B39FE1']
};

// Clip the composite and add it to the Map
Map.addLayer(dwComposite.clip(geometry), dwVisParams, 'Classified Composite') 

// Create a Top-1 Probability Hillshade Visualization
var probabilityBands = [
    'water', 'trees', 'grass', 'flooded_vegetation', 'crops',
    'shrub_and_scrub', 'built', 'bare', 'snow_and_ice'
    ];

// Select probability bands 
var probabilityCol = dw.select(probabilityBands)

// Create a multi-band image with the average pixel-wise probability 
// for each band across the time-period
var meanProbability = probabilityCol.reduce(ee.Reducer.mean())

// Composites have a default projection that is not suitable
// for hillshade computation.
// Set a EPSG:3857 projection with 10m scale
var projection = ee.Projection('EPSG:3857').atScale(10)
var meanProbability = meanProbability.setDefaultProjection(projection)

// Create the Top1 Probability Hillshade
var top1Probability = meanProbability.reduce(ee.Reducer.max())
var top1Confidence = top1Probability.multiply(100).int()
var hillshade = ee.Terrain.hillshade(top1Confidence).divide(255)
var rgbImage = dwComposite.visualize(dwVisParams).divide(255);
var probabilityHillshade = rgbImage.multiply(hillshade)

var hillshadeVisParams = {min:0, max:0.8}
Map.addLayer(probabilityHillshade.clip(geometry),
  hillshadeVisParams, 'Probability Hillshade')


// Export the Composite

// Raw Composite
Export.image.toDrive({
  image: dwComposite.clip(geometry),
  description: 'Raw_Composite_Export',
  fileNamePrefix: '2020_composite_raw',
  region: geometry,
  scale: 10,
  maxPixels: 1e10})

// Top1 Probability Hillshade Composite
var hillshadeComposite = probabilityHillshade.visualize(hillshadeVisParams)

Export.image.toDrive({
  image: hillshadeComposite.clip(geometry),
  description: 'Top1_Probability_Hillshade_Composite_Export',
  fileNamePrefix: '2020_composite_hillshade',
  region: geometry,
  scale: 10,
  maxPixels: 1e10})
  
```

![](http://pics.landcover100.com/pics/20222202/62bff7c14429c.png)

(GEE data catalogue and calling example)

Reference: Brown, C.F., Brumby, S.P., Guzder-Williams, B. et al. Dynamic World, Near real-time global 10 m land use land cover mapping. Sci Data 9, 251 (2022). https://doi.org/10.1038/s41597-022-01307-4.

## License and citation

Brown, C.F., Brumby, S.P., Guzder-Williams, B. et al. Dynamic World, Near real-time global 10 m land use land cover mapping. Sci Data 9, 251 (2022). https://doi.org/10.1038/s41597-022-01307-4.

## Related datasets

- [Dynamic World V1](/en/pages/a78539ca/)
- [ESA WorldCover 2020 10 m Land Cover](/en/pages/186d71/)
- [Esri Land Cover 2020 10 m](/en/pages/a8b180/)
- [ESA WorldCover 10m v200](/en/pages/08a038e5/)
