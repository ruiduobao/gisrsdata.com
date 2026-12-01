---
title: "Common NPP and GPP Datasets — Introduction and Download Tutorials"
date: 2022-01-27 01:58:10
---

# Common NPP and GPP Datasets — Introduction and Download Tutorials

## What this dataset is

This page is a roundup tutorial introducing nine common **NPP and GPP datasets**, with a download method for each. First, the two concepts: GPP (Gross Primary Production) is the rate at which an ecosystem's producers obtain chemical energy in a given time and store it in biomass; the part of the energy fixed by plants that is used for their own growth is R, and the remaining production is NPP (Net Primary Production). Scientists regard NPP as an indicator of ecosystem energy flow and ecosystem function, and use it to measure ecosystem carbon sources and sinks and monitor their spatio-temporal dynamics.

The main text has two parts: global datasets (MODIS GPP/NPP, the EC-LUE global GPP, the microwave-remote-sensing GPP, the VPM GPP, the FAO climatological NPP, etc.) and regional datasets (daily GPP for the United States, Landsat NPP/GPP for the United States, 1 km NPP for China, etc.), each with download step screenshots.

## Coverage and time range

- Coverage: the global datasets cover the world; the regional datasets cover the contiguous United States and China
- Time range: varies by dataset, from the 1951–2000 climatological NPP to the 2000–2019 daily GPP for the United States, as stated in each section of the main text

## Resolution and specifications

- Global products: MODIS is 500 m (8-day/annual composites); others have resolutions of 0.05°, 0.25°, 0.5°, etc.
- Regional products: 30 m and 250 m products for the United States, and a 1 km product for China

## What you can use it for

- Measuring ecosystem carbon sources and sinks and monitoring their spatio-temporal dynamic distribution
- Research on ecosystem energy flow and ecosystem function
- Selecting a suitable NPP/GPP dataset by study area, time span and resolution, and downloading it

## Data introduction

China is to achieve peak carbon by 2030 and carbon neutrality by 2060. How can we measure ecosystem carbon sources and sinks and detect their spatio-temporal dynamic distribution? Scientists have chosen NPP, a key part of the terrestrial carbon cycle, and regard it as an indicator of ecosystem energy flow and ecosystem function.

Gross Primary Production (GPP) is the rate at which an ecosystem's producers obtain chemical energy in a given time and store it in biomass.

Part of the energy fixed by plants is used for their own growth R, and the remaining production is the Net Primary Production (NPP).

![](http://pics.landcover100.com/pics//image/202201251725644.png)

At present there are almost no blog posts on the Chinese internet summarising NPP datasets; here I briefly summarise nine common NPP and GPP datasets.

![](http://pics.landcover100.com/pics//image/202201251804488.png)

## Global datasets

This mainly introduces several NPP/GPP datasets covering the globe.

### MODIS GPP\NPP (500 m)

The MODIS GPP\NPP data is currently the most widely used dataset. This dataset has been validated against ground reference points for the completed products, and provides 14 data categories for users to download.

| Name            | Type | Resolution | Compositing | Source  |
| --------------- | ---- | ------ | -------- | ----- |
| MOD17A2H v006   | GPP  | 500m   | 8-day      | Terra |
| MOD17A2H v061   | GPP  | 500m   | 8-day      | Terra |
| MOD17A2HGF v006 | GPP  | 500m   | 8-day      | Terra |
| MOD17A2HGF v061 | GPP  | 500m   | 8-day      | Terra |
| MOD17A3H v006   | NPP  | 500m   | 1-year      | Terra |
| MOD17A3HGF v006 | NPP  | 500m   | 1-year      | Terra |
| MOD17A3HGF v061 | NPP  | 500m   | 1-year      | Terra |
| MYD17A2H v061   | GPP  | 500m   | 8-day      | Aqua  |
| MYD17A2H v006   | GPP  | 500m   | 8-day      | Aqua  |
| MYD17A2HGF v006 | GPP  | 500m   | 8-day      | Aqua  |
| MYD17A2HGF v061 | GPP  | 500m   | 8-day      | Aqua  |
| MYD17A3H v006   | NPP  | 500m   | 1-year      | Aqua  |
| MYD17A3HGF v061 | NPP  | 500m   | 1-year      | Aqua  |
| MYD17A3HGF v006 | NPP  | 500m   | 1-year      | Aqua  |

Among them, the Terra satellite's observation data is MOD data, and the Aqua satellite's observation data is MYD data. Terra passes at 10:30 local time in the morning, and Aqua passes at 1:30 local time in the afternoon. A2 is GPP data, composited every 8 days. A3 is NPP data, composited every year.

If you need to download this series of data, first enter the USGS resource search bar (https://lpdaac.usgs.gov/product_search/），搜索Primary Productivity:

![](http://pics.landcover100.com/pics//image/202201241509080.png)

Select the dataset you need to download and click to enter; the page will display the dataset's related information and download methods. Click Access Data to obtain the download links:

![](http://pics.landcover100.com/pics//image/202201251047754.png)

There are several download methods; you can choose NASA Earthdata Search, because it can jump directly to the data selection page:
![](http://pics.landcover100.com/pics//image/202201251049805.png)

If you are not logged in to NASA, log in first, then click the data to download.

![](http://pics.landcover100.com/pics//image/202201251053011.png)

Log in to the website, set the filter time (early January 2022), set the location (Chengdu and Ziyang City), select imagery and download:

![](http://pics.landcover100.com/pics//image/202201251112761.jpg)

After downloading, open the imagery with software and have a look:

![](http://pics.landcover100.com/pics//image/202201251711300.png)

### 1982–2018 GPP (0.05°)

This dataset was published in ESSD, and its first author is **Zheng Yi** of Sun Yat-sen University. The author generated a 1982–2018 global GPP dataset with 0.05° spatial resolution and 8-day temporal resolution through the EC-LUE model.

![](http://pics.landcover100.com/pics//image/20220125000124.png)

If you need to download this dataset, open the paper's official link (https://essd.copernicus.org/articles/12/2725/2020/），选择Assets中的数据链接 (the data link in Assets)

![](http://pics.landcover100.com/pics//image/202201261026121.png)

After opening the link, select the data of the corresponding year to download:

![](http://pics.landcover100.com/pics//image/202201241422318.png)

After the data has been downloaded, extract it to see that year's dataset at 8-day intervals; the last few digits represent the day number, for example 2018121 represents the 121st day of 2018:

![](http://pics.landcover100.com/pics//image/202201261051910.png)

Load it into GIS software and view the data effect:

![](http://pics.landcover100.com/pics//image/202201261053037.png)

*Related literature: Zheng Y, Shen R, Wang Y, et al. Improved estimate of global gross primary production for reproducing its long-term variation, 1982–2017[J]. Earth System Science Data Discussions, 2019:1-31.*

### 1988–2020 GPP (0.25°)

This dataset is the first global GPP dataset based on microwave remote sensing derivatives, covering 1988–2020, with a spatial resolution of 0.25°. The data was produced by combining a new merged-frequency vegetation optical depth climate archive with ERA5-Land air temperature data, using a new sink-driven GPP estimation method to produce global GPP data.

![](http://pics.landcover100.com/pics//image/202201241512445.png)

If you need to download this data, first enter the paper address: https://essd.copernicus.org/preprints/essd-2021-209/

![](http://pics.landcover100.com/pics//image/202201261048624.png)

Enter the data download interface and click download. This data is an nc data collection including all years.

![](http://pics.landcover100.com/pics//image/202201241515943.png)

*Related literature: Benjamin W, Irene T, Leander M, et al. VODCA2GPP – A new global, long-term (1988–2020) GPP dataset from microwave remote sensing[J]. Earth System Science Data, 2021*

### 2000–2016 GPP (0.05°)

This dataset contains GPP from the Vegetation Photosynthesis Model (VPM), with two spatial resolutions (0.05 and 0.5 degrees) and three temporal resolutions (8-day, monthly, annual)

![](http://pics.landcover100.com/pics//image/20220125001753.png)

If you need to download this data, enter the U.S. Department of Agriculture's database website, or click this link（https://data.nal.usda.gov/dataset/global-moderate-resolution-dataset-gross-primary-production-vegetation-2000%E2%80%932016）

![](http://pics.landcover100.com/pics//image/202201261203602.png)

Download the resource file; after extracting this file there will be two .tab files:

![](http://pics.landcover100.com/pics//image/202201261208797.png)

Open the .tab format file containing the links with Notepad and copy the link of the relevant year; for example, for 2016 it is: https://hs.pangaea.de/Maps/GPPVPM/gpp_2016.zip，读者可以将2016修改为2000-2016任意年份也可下载。 (readers can also change 2016 to any year from 2000–2016 to download.)

![](http://pics.landcover100.com/pics//image/202201261207556.png)

The data is very large, so I will not demonstrate the data download:

![](http://pics.landcover100.com/pics//image/202201261205075.png)

*Related literature: Zhang Y, Xiao X, Wu X, et al. A global moderate resolution dataset of gross primary production of vegetation for 2000–2016[J]. Scientific Data, 2017, 4:170165.*

### 1951–2000 NPP (0.5°)

Dataset name: World maps of climatological net primary production of biomass, NPP

This dataset is based on the latest temperature and precipitation grid datasets and generated NPP for the period 1951 to 2000.

![](http://pics.landcover100.com/pics//image/202201241635184.png)

To download the data, enter FAO's resource search web page and search for **World maps of climatological net primary production of biomass**:

![](http://pics.landcover100.com/pics//image/202201261124213.png)

After entering the page, select the corresponding time period to download. Note that this dataset only has time periods, not specific years:

![](http://pics.landcover100.com/pics//image/202201261125450.png)

Open the imagery after downloading the data:

![](http://pics.landcover100.com/pics//image/202201261127172.png)

*Related literature: J Grieser, R Gommes, S Cofield, & M Bernardi. World maps of climatological net primary production of biomass, NPP.*

## Regional datasets

This mainly introduces several relatively practical and interesting regional datasets. For example, the 30 m resolution NPP for the United States and the daily GPP for the United States.

### Daily GPP for the United States, 2000–2019 (250 m)

This dataset was published by Chongya Jiang in ESSD in 2021; it covers daily GPP data at 250 m resolution for the contiguous United States.

![](http://pics.landcover100.com/pics//image/微信截图_20220124225839.jpg)

If you need to download this dataset, open the paper URL: https://essd.copernicus.org/articles/13/281/2021/

![](http://pics.landcover100.com/pics//image/202201261223525.png)

Click the DOI to enter the download address: https://daac.ornl.gov/cgi-bin/dsviewer.pl?ds_id=1786，登陆NASA账号： and log in with a NASA account:

![](http://pics.landcover100.com/pics//image/202201261225663.png)

Then scroll the page to the bottom and select the corresponding data to download. This data totals 11.6 TB; just select the data you are interested in:

![](http://pics.landcover100.com/pics//image/202201261226675.png)

*Related literature: Jiang C, Guan K, Wu G, et al. A daily, 250 m and real-time gross primary productivity product (2000–present) covering the contiguous United States[J]. Earth System Science Data, 2021, 13(2):281-298.*

### NPP/GPP every 16 days for the United States, 1990–2019 (30 metres)

This data covers the contiguous United States, and the production methods are:

a) 30 m resolution 16-day GPP and annual NPP obtained from Landsat from 1986 to 2016;

b) 250 m resolution 8-day GPP and annual NPP obtained from MODIS from 2001 to 2016.

c) Based on GPP data derived from eddy covariance fluxes from the FLUXNET2015 database.

![](http://pics.landcover100.com/pics//image/202201261231895.png)

If you need to download this data, enter the website: http://files.ntsg.umt.edu/data/Landsat_Productivity/，该网站以文件夹的形式进行了展示，可以直接下载： this website displays the data in folder form, and it can be downloaded directly:

![](http://pics.landcover100.com/pics//image/20220124232512.png)

*Related literature: Robinson, N.P., B.W. Allred, W.K. Smith, M.O. Jones, A. Moreno, T.A. Erickson, D.E. Naugle, and S.W. Running. 2018. Terrestrial primary production for the conterminous United States derived from Landsat 30 m and MODIS 250 m. Remote Sensing in Ecology and Conservation*

### China NPP, 2000–2010 (1 km)

The Chinese Academy of Sciences NPP data covers 2000–2010, with a resolution of 1 km:

![](http://pics.landcover100.com/pics//image/202201241544716.png)

The download method is to enter: https://www.resdc.cn/data.aspx?DATAID=204，点击下载即可： and click download:

![](http://pics.landcover100.com/pics//image/202201261233927.png)

##

### China NPP, 1985–2015 (1 km)

Teacher Chen Pengfei of the Chinese Academy of Sciences produced a 1 km grid dataset of monthly net primary production (1985–2015),

![](http://pics.landcover100.com/pics//image/202201261236992.png)

The download method is to enter the Global Change Scientific Research Data website: http://www.geodoi.ac.cn/, and search for monthly net primary production:

![](http://pics.landcover100.com/pics//image/202201261237200.png)

Click to enter, then select the corresponding year for data download:

![](http://pics.landcover100.com/pics//image/202201241813168.png)

Click download

![](http://pics.landcover100.com/pics//image/202201241813595.png)

Download the data you are interested in, and select the corresponding month to display:

![](http://pics.landcover100.com/pics//image/202201261217044.png)

*Related literature:*

*Chen Pengfei. Monthly net primary production 1 km grid dataset of the terrestrial ecosystems of China north of 18°N (1985–2015) [J]. Journal of Global Change Data & Discovery (Chinese and English), 2019(1):16.*

Other references:

MajorDifferences. Difference between Gross Primary Productivity and Net Primary Productivity

Wang Zhaosheng. Spatio-temporal pattern evolution of NPP and GPP of terrestrial ecosystems in East Asia, 1949–2008 [D]. Hunan University of Science and Technology, 2012.

### Advertisement time:

Finally, an advertisement: the Geospatial Remote Sensing Data Hub (www.gisrsdata.com) website has now been online for 70 days, and the promised 100-day mark is approaching.

![](http://pics.landcover100.com/pics//image/202201261241334.png)

But the data download tutorials are still not comprehensive enough. If you have ideas for writing tutorials, you can contact me:

![](http://pics.landcover100.com/pics//image/202201261243639.jpg)

## Related datasets

- [Global 30 m Forest Cover and Change Dataset](/en/pages/00800e/)
- [China Historical High-Resolution Eco-Environmental Quality Dataset (2001–2019)](/en/pages/302f69/)
- [Annual Global Terrestrial Human Footprint Dataset, 2000–2018](/en/pages/77e29c/)
- [Global Solar Atlas (with Downloadable China Data in GeoTIFF and AAIGRID)](/en/pages/40d1bc/)
