---
title: "Global Salinity Dataset (Surface Water and Groundwater, 1980–2019)"
date: 2022-04-03 16:17:24
---

# Global Salinity Dataset (Surface Water and Groundwater, 1980–2019)

## What this dataset is

This page presents a **global salinity database**: it compiles and harmonises electrical conductivity (EC) monitoring data for surface water (rivers, lakes/reservoirs) and groundwater worldwide over 1980–2019. Salinity measures the concentration of dissolved salts in water, and freshwater salinisation is a growing water quality problem that can negatively affect domestic water use and food security, as well as biodiversity and ecosystem services.

The database brings together global, regional and basin-level sources (government organisations, river basin management commissions, water development boards, research projects, and more), and contains more than 16.3 million measurements from 45,103 surface-water locations and 208,550 groundwater locations. The companion paper was published in *Scientific Data* in 2020, and the data is released through PANGAEA.

## Coverage and time range

- Coverage: global (site density varies greatly in space — generally highest in North America and Australia, and lowest overall in Asia and Africa)
- Time range: 1980–2019

## Resolution and specifications

- The data is organised into three categories of CSV files: rivers (Rivers_database.csv, etc.), lakes/reservoirs, and groundwater, each with a summary file
- Inclusion criteria: a surface-water site must have at least 30 measurements within the selected time period; a groundwater site must have sampling depth information

## What you can use it for

- Meta-analysis of salinity levels in water resources
- Studying historical and future salinisation patterns and their impacts
- Providing first-order input data for salinity assessment, model calibration and/or hypothesis testing

## **1. Data overview**

Freshwater salinisation is a growing water quality challenge that may negatively affect domestic water use and food security, as well as biodiversity and ecosystem services. Although salinity monitoring is relatively common compared with many other water quality parameters, the available datasets for surface water and groundwater components have not yet been compiled and harmonised at a global scale. This database presents a new global salinity database, compiled from electrical conductivity (EC) monitoring data at surface water (rivers, lakes/reservoirs) and groundwater locations over the period 1980–2019.

The data was collected from all walks of life, including existing research foundations, global salinity databases, government organisations, river basin management commissions and water development boards, among others. The resulting database contains more than 16.3 million measurements from 45,103 surface-water locations and 208,550 groundwater locations worldwide.

This database can provide new opportunities for meta-analysis of salinity levels in water resources, and for addressing data- and model-driven questions related to historical and future salinisation patterns and impacts.

## **2. Research status**

Improving water quality is a core part of the United Nations Sustainable Development Goals (SDGs), and data collection and sharing have been regarded as an important step towards achieving the related water quality goals. Although the number of studies sharing salinity datasets is increasing, few assessments extend to a global scale, and even fewer target surface and groundwater systems simultaneously. In addition, salinity data is often fragmented and inconsistent in terms of reported parameters, units and spatio-temporal resolution. This complicates the comparison of information across scales.

To support scientists and others working on freshwater salinity, this study provides a globally harmonised salinity database, including salinity monitoring data for both surface water and groundwater components. Observational data was collected and merged, focusing mainly on electrical conductivity (EC), the most commonly monitored salinity parameter globally. For groundwater, some additional total dissolved solids (TDS) datasets were also included, converted to electrical conductivity so that comparisons can be made between locations. The data was collected from a range of sources, including local, regional and global water quality databases, government organisations, river basin management commissions, water development boards and individual research projects. All surface-water monitoring stations with at least 30 measurements within the selected time period of 1980–2019 were included, as were all groundwater stations with measurements and depth information.

The resulting database contains more than 16.3 million electrical conductivity measurements from about 250,000 locations around the world, divided into 34,494 river locations, 10,609 lake or reservoir locations and 208,550 groundwater locations (Figure 1). Although measurements were found on all continents, site density and sampling frequency vary greatly in space and time. For example, site density is generally highest in North America and Australia (green in Figure 1a,b), and lowest overall in Asia and Africa (white in Figure 1a,b), although South Africa has a relatively high site frequency (cyan-green in Figure 1a,b). Site density generally increased over time, particularly in parts of Europe and South America. The distribution of sampled water body types also differs across continents and periods (Figure 1c). For example, in Asia no measurements were found in the 1980s and 1990s (striped colour), and in the 21st century only groundwater data was reported (light grey bar colour). In Europe, on the other hand, more groundwater measurements were obtained in the 1980s than surface-water measurements later. However, for most sampled water types in this database, the distribution did not change much over time (Figure 1c). The number of measurements per water type (Figure 1d) was also fairly stable over the whole period, with groundwater sampled much less frequently overall than surface water. Groundwater was sampled on average 4 times, while rivers and lakes/reservoirs averaged 321 and 417 samples per station respectively.

![1648973957587.png](http://pics.landcover100.com/pics///6249588820a61.png)

(a) The global map shows, for the whole data period (1980–2019), the total number of stations per country included in the database with electrical conductivity (EC) observations. The insets highlight the high-density station areas of each continent, and the numbers given for each water type are the total number of stations for the relevant continent.

(b) Shows the number of stations per country in the database for the different decades (1980–1989, 1990–1999, 2000–2019).

(c) Shows the distribution of sampled water types (as a percentage of total samples) for each continent over the three decades. No data is represented as striped columns.

(d) Shows violin plots of the distribution of the number of measurements for each water type over the same periods.

## **3. Production method**

Salinity is a measure of the concentration of dissolved (soluble) salts in water from all sources; it can be measured by a range of parameters (including dissolved solids fraction, total dissolved solids, chloride, electrical conductivity, salinity) and units (including ppm, mg/L, μS/cm, dS/m).

Multiple selection criteria were applied to each monitoring point and sampled water type. Surface water was divided into the following categories: (a) rivers; (b) lakes/reservoirs. A sampling location was included if it had at least 30 measurements within the selected time period (1980–2019). For groundwater, all measurements at a location were included if sampling depth information was reported.

The reason for this less strict sampling-frequency criterion for each groundwater location is that, compared with surface-water monitoring, high-frequency groundwater monitoring is generally limited. In addition, low-temporal-resolution groundwater data can provide valuable input for first-order salinity assessment, model calibration and/or hypothesis testing. However, an important variable in interpreting groundwater electrical conductivity is sampling depth, because it greatly affects estimates for different water abstraction depths as well as freshwater/saltwater lenses. This therefore motivated a depth-availability criterion for groundwater that is stricter than the sampling-frequency criterion. In addition to these criteria, all samples must have date and coordinate (latitude/longitude) information to qualify for inclusion in the database (a schematic flow chart of the data selection and processing steps is shown in the figure).

![1648974022788.png](http://pics.landcover100.com/pics///624958c9b6eaa.png)

## **4. Data basis**

Data was collected from surface-water and groundwater monitoring locations using a combination of data sources, including: (i) global datasets, (ii) regional datasets, and (iii) individual river basin and groundwater aquifer datasets. Regional data includes datasets spanning multiple river basins and/or groundwater aquifers, both within the same region and across regions. Most of this data is provided by government organisations or environmental departments, or by cross-regional data portal platforms under national water quality monitoring programmes. Local/individual basin datasets consist of monitoring data from a single basin, usually provided through government agencies, river basin management commissions, research institutions and individual researchers.

(i) Global salinity datasets

The Global River Chemistry dataset (GLORICH) includes multiple water quality parameters for river locations around the world, collected by researchers at the University of Hamburg.

(ii) Regional salinity datasets:

European data comes from the European Environment Agency's water quality database; Waterbase contains multiple water quality parameters for rivers, lakes and groundwater bodies across Europe;

The U.S. Water Quality Portal (WQP) for surface water and groundwater contains a range of water quality data for U.S. surface water and groundwater. This data portal was established by the U.S. Geological Survey (USGS), the Environmental Protection Agency (EPA) and the National Water Quality Monitoring Council (NWQMC);

U.S. groundwater data was also collected from the dissolved solids dataset (Qi & Harris 2017), published by the USGS through the ScienceBase catalogue, which contains EC (and other geochemical) data collected to assess brackish groundwater across the United States;

Colorado groundwater data was collected from the Department of Agriculture and the Division of Agricultural Chemicals and Groundwater Protection (Co Gov). Data was downloaded directly from the site using a search query of the statewide inorganic quality monitoring data, and the specific conductance (Lab) parameter was selected for all available years;

California groundwater data was downloaded from the GeoTracker Groundwater Ambient Monitoring and Assessment Program (GAMA) provided by the California Open Data Portal;

Groundwater monitoring data from the Ohio Environmental Protection Agency (Ohio EPA) was downloaded from their environmental groundwater monitoring programme......

(iii) Salinity datasets for individual basins and groundwater aquifers:

Data for river locations within the Danube basin comes from the Danube basin water quality database. This database is provided by the Danubis information system (ICPDR) of the International Commission for the Protection of the Danube River;

Data for the lower Murray–Darling basin was accessed through the Water Connect data portal (Waterconnect);

Groundwater TDS data for the Nile Delta aquifer was provided by Joeri van Engelen.

## **5. Quality validation**

The salinity database contains the following 3 categories and their listed files:

Category 1: River data

This folder contains the complete river database, with a csv file containing all electrical conductivity and station-related data for each river location. The folder also contains a data summary file providing basic electrical conductivity statistics (median, mean, maximum, minimum, standard deviation), sampling summary information (start and end period of measurements, number of measurements) and other station and data information (coordinates, country, continent, data source for each sampling location (Station_ID)).

Rivers_database.csv

Rivers_summary.csv

Category 2: Lake/reservoir data.

This folder contains the complete database of lake and/or reservoir electrical conductivity data, together with a summary file as described above.

Lakes_Reservoirs_database.csv

Lakes_Reservoirs_summary.csv

Category 3: Groundwater data.

This folder contains all groundwater data and its related summary file. For the groundwater files, measured electrical conductivity, total dissolved solids and converted electrical conductivity are included as separate columns in the database file and the related summary file.

Groundwaters_database.csv

Groundwaters_summary.csv

For all files, the data source of each station is included, its related data links are given only in the affiliated files, and the definitions and units of each column's variable names are given in tables. Example R code, including instructions for reading the database files and reproducing the figures in this paper, is also available as part of this data record.

![1648974043502.png](http://pics.landcover100.com/pics///624958de3d129.png)

## **6. Paper and data access**

**Citation format:**

Thorslund, J., van Vliet, M.T.H. A global dataset of surface water and groundwater salinity measurements from 1980–2019. Sci Data 7, 231 (2020).

**Original article link:**

https://doi.org/10.1038/s41597-020-0562-z

**Access link:**

https://doi.pangaea.de/10.1594/PANGAEA.913939?format=html#download

**Publisher: Springer Nature**

**Publication date: 13.July.2020**

## License and citation

Cite as: Thorslund, J., van Vliet, M.T.H. A global dataset of surface water and groundwater salinity measurements from 1980–2019. Sci Data 7, 231 (2020). Data access: https://doi.pangaea.de/10.1594/PANGAEA.913939?format=html#download

## Related datasets

- [Global GLIMS Glacier Database](/en/pages/e52602/)
- [National 1:200,000 Regional Hydrogeological Map Spatial Database](/en/pages/0e8ad4/)
- [Flood Disaster Data](/en/pages/25f14f/)
- [World Mountain Ranges and Hierarchical Inventory Dataset](/en/pages/64acf2/)

## Author

![geo Geographic Data Research Institute](http://pics.landcover100.com/pics///624584e512ace.jpg)
