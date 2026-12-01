---
title: "Downloading Sentinel-1 SLC Data with ASF Vertex"
date: 2022-01-11 20:46:12
---

# Downloading Sentinel-1 SLC Data with ASF Vertex

## What this dataset is

This page is a hands-on tutorial: downloading **Sentinel-1 SLC data** with the **Vertex search interface** of the Alaska Satellite Facility (ASF). SLC (single look complex) products keep the phase information and are the data format commonly used for radar interferometry (InSAR). Starting from opening the ASF website, the page walks through setting the search type, dataset, area of interest and the Filters parameters (product type SLC, beam mode IW, polarisation, pass direction, Path/Frame), and finishes with adding the data to the download queue and downloading in bulk.

## What you can use it for

- Downloading Sentinel-1 SLC data for interferometric processing (usually in IW mode)
- Precisely searching radar imagery over a study area by Path and Frame
- Bulk downloading with Copy URLs plus a multi-threaded download manager, or automatic downloading and integrity checking with a Python script

Last time I recommended downloading SLC data from the ASF data centre and praised it to the skies;

Today, the download tutorial is finally here~ (an IDM 6.39 cracked version download is provided in the text; you are welcome to try it — if it infringes anything, please delete it~)

## ☆Tools needed☆

1. A normally working browser (all common browsers are fine; Chrome, Firefox, Edge and others have been tried without problems)
2. A NASA EARTHDATA account — please [register](https://urs.earthdata.nasa.gov/home) yourself (**note: the whole data search process does not require logging in; the account is only needed when downloading!**)

## ☆Steps☆

Open the browser, enter https://asf.alaska.edu/ in the address bar, and enter the ASF data centre home page,

Click the VERTEX icon (in the red box in the figure below):

![](http://pics.landcover100.com/pics//image/微信截图_20220123123545.jpg)

Enter the ASF VERTEX data search interface:

![](http://pics.landcover100.com/pics//image/微信截图_20220123123633.jpg)

The search tool is above the map ↑

Set the search type "Search Type" to the default Geographic:

![](http://pics.landcover100.com/pics//image/20220123123710.png)

For the dataset "Dataset", select Sentinel-1 (or another satellite data product you want to download; see the list for details):

![](http://pics.landcover100.com/pics//image/20220123123736.png)

Setting the start date "Start Date" (the end date "End Date" is set the same way):

☆ Note: personally I do not recommend setting the date parameters here; you can set them later in the "Filter" parameter panel

![](http://pics.landcover100.com/pics//image/20220123124122.png)

Draw the area of interest (or a point, or enter coordinates); by default you draw a rectangle, as in the figure below covering the Beijing area:

![](http://pics.landcover100.com/pics//image/微信截图_20220123124157.jpg)

When the drawing is finished, the search results refresh synchronously; you can also click the SEARCH button, which returns a list of all data covering the extent, and the map shows the footprint of each image (blue boxes)

![](http://pics.landcover100.com/pics//image/微信截图_20220123124252.jpg)

At this point we find that the returned data list contains much data that is not of the type we need, such as GRD format data, and we need to filter further with the result filter function.

☆ Note that **you can skip the step of drawing the box and set the detailed search parameters directly in the Filters panel**, which saves some time.

Click the Filters... button to enter the Filters parameter settings panel:

![](http://pics.landcover100.com/pics//image/20220123124337.png)

Select SLC as the data product:

![](http://pics.landcover100.com/pics//image/20220123124400.png)

Select "IW" as the beam mode (choose according to your situation; interferometric processing generally uses IW mode):

![](http://pics.landcover100.com/pics//image/20220123124424.png)

In addition, you can set the polarisation (no need to set it by default), ascending/descending pass, and satellite platform (S1A or S1B):

![](http://pics.landcover100.com/pics//image/20220123124455.png)

Finally, set the Path and Frame — for example, covering Beijing is Path 142, Frame 126

☆ **Note:** it is recommended to first search by the study-area extent to determine the Path and Frame parameters of the data that perfectly covers it, and then set and search precisely

![](http://pics.landcover100.com/pics//image/20220123124522.png)

The "Clear" button on the right can clear the path and frame parameters in one click — very convenient

![](http://pics.landcover100.com/pics//image/20220123124606.png)

While you set the parameters, the search results update automatically at the lower right, as in the figure above ↑

After setting the parameters, click the SEARCH button to return the data list:

![](http://pics.landcover100.com/pics//image/微信截图_20220123124626.jpg)

The filtered data list is shown at the lower left, and a parameter preview is on the right; you can see that the lower-right panel provides the download button for the current data ↑

Click the "Queue" button to add the found data to the shopping cart:

![](http://pics.landcover100.com/pics//image/20220123124701.png)

Added successfully:

![](http://pics.landcover100.com/pics//image/20220123124817.png)

Click the shopping cart to view the data list:

![](http://pics.landcover100.com/pics//image/20220123124840.png)

## ☆Download methods☆

1. You can click the download button on the right and download the corresponding data one by one in the list;

2. **☆Recommended☆** Click Copy URLs at the bottom to copy the URLs of all data in bulk, and use a multi-threaded downloader such as IDM (what? You have never heard of Internet Download Manager? [Download it and try it now — it downloads things super fast](https://skgr.lanzoup.com/i8Zibs7q5bc)) for bulk downloading, **with no limit on the number of links; the measured speed reached 20 Mbps!**

3. Bulk download through a Python script (.py), an unattended mode that needs a Python environment; you may run into network problems and it cannot resume, but it can automatically verify file integrity and re-download data that failed to download.

**Note:** the whole data search process does not require logging in; the account is only needed when downloading!

That is all,

It may be a bit messy; if anything is unclear, you are welcome to leave a message.

----------------------

![](http://pics.landcover100.com/pics//image/20220123124857.png)

## Related datasets

- [Sentinel Satellite Series](/en/pages/235345/)
- [Sentinel-5P and TROPOMI Data](/en/pages/b6b03f/)
- [ALOS Satellite Series](/en/pages/1e387f/)
- [Gaofen (GF) Satellite Series](/en/pages/cd60ab/)

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): https://asf.alaska.edu/，进入ASF数据中心主页， -->
