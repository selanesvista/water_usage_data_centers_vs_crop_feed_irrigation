# Water Usage Comparison, 2023

![Unit chart of consumptive water usage by data centers & irrigation for animal agriculture feed crops, 2023](water_analysis.png)
![Stacked bar chart of consumptive water usage by data centers & irrigation for animal agriculture feed crops, 2023](water_analysis_stacked_bar.png)

A waffle (unit) and stacked bar chart comparing consumptive water usage for data centers and for feed crop irrigation, built with Python using data from the U.S. Department of Agriculture’s National Agricultural Statistics Service (NASS), Lawrence Berkeley National Laboratory, and USGS. 

Feed crop irrigation uses about 24 to 34 times as much water as data centers. 

This is project 5 in a series of farmed-animal data visualizations. 

## What the chart shows

Consumptive water usage for direct cooling of data centers and indirect water usage via electricity for data centers combined used about 229 billion gallons of water in 2023.  Irrigation for crops categorized as primarily used for livestock feed used about 5,400 billion gallons of water in 2023, and irrigation for crops categorized as partially used for livestock feed used about 2,400 billion gallons of water in 2023. The combined feed total is about 7,800 billion gallons.

## What it does not show

This visual and analysis does not include the water used for the animals’ drinking water.  It also does not include rainwater used to water crops.  

## Data

| Source | Use |
|---|---|
|2024 US Data Center Energy Usage Report| Data center water usage |
|2023 Irrigation and Water Management Survey | Water Irrigation usage by crop |
|Estimated use of water in the United States in 2015| % of applied water that is consumed |
|`water_usage_comparison_sources.pdf`|For citations, links, pages and authors|


## Data notes

- Units converted to billion gallons for consistency.  Conversions used: 1 acre foot = 325,851 gallons, 1 gallon = 3.78541 liters. 

## Caveats
Visual shows irrigation water only. 
The 62% consumptive ratio is a national 2015 figure for all irrigation, applied approximately. 
The feed categories assigned by me and based on description from https://www.agmrc.org/commodities-products/forages/hay and https://www.ers.usda.gov/topics/crops/corn-and-other-feed-grains/feed-grains-sector-at-a-glance. 
Data centers and irrigation are 2023; the 62% figure is from 2015.
The "partly feed" category is the high end and likely overstates feed use, because it counts all corn and sorghum grain water. The low end (24) comes from primarily feed crops only while the high end includes the partly feed crops.  
Consumptive use is the portion of applied water that evaporates, is transpired by plants or is incorporated into the crop, so it doesn't return to the local water supply. 


## Validation

Recomputed the low and high ratios from the table.
 Confirmed 2023 crop totals for corn for grain or seed, alfalfa and alfalfa mixtures, corn for silage or greenchop, sorghum for grain or seed, all other hay, irrigated pastureland (all types). 
Checked the LBNL values against the report pages.

## How it was built

1. Used pandas to create a dataframe of the combined crop and data center data. 
2. Applied water times 0.62 to show consumptive water only.
3. Converted units to billion gallons.
4. Chose a square to represent 50 billion gallons.
5. Determined plot to be 14 columns across and canvas to be 1080 x 1350. 
6. Used math library to floor the square counts in order to determine shading for full units and shading partial units.
7. Drew units using Matplotlib Rectangle.


## Run it yourself

1. Open `water_usage_comparison.ipynb` and choose Run all.

## Files

- `water_usage_comparison.ipynb`: the notebook
- `water_analysis.png`: unit chart
- `water_analysis_stacked_bar.png`: stacked bar chart
- `water_usage_comparison_sources.pdf`:  sources used for analysis 
