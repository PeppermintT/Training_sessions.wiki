Talk by Laurence Watson from Treebeard Technologies.

Loved this talk!

# Tracking power infrastructure with ML and satellite data

## 1) Big Picture
Some stuff about climate change. Won't list all the IPCC detail. Basically coal needs to go; we need more solar (and other renewables).

Key sources:
https://www.wri.org/publication/global-power-plant-database
https://electricinsights.co.uk/#/homepage?_k=9k3zv8
https://carbontracker.org/

## 2) Geospatial

Raster - refers to an image file on a grid (eg tifs, jpgs)
Vector  - a spatial file (examples are geojson, shp files)

Basically geospatial means something is attachted to a coordinate system.

There are good python tools: geopandas, shapely, folium, rasterio.

Arial data - from planes and drones. Very high resolution (0.25m per pixel). Low revisit rate.
Satellite data - high growth area. Resolution getting better (10m from sentenial, 3m available but paid for).

Good sensors on satellite - make it possible to capture data on Sox, Nox, methane, CO2 etc.
Satellites have senor bands and this matters depending on what imagery you want to capture - eg plant matter, PV cells, urban cover etc.

## 3) Monitoring Coal plants
EU, UK, US data is good. China - data not always there. That's why the attempt to use satellite data to work out where the coal plans are and how they are operating. Aim to use image to estiamte load factors, which can then be fed into financial models.
* https://carbontracker.org/reports/nowhere-to-hide/

For EU/USA load data is available. That can be used alongside sattelite image data to explore relationship between images and load.  That model could then be used for other parts of the world - although there are questions about how generalisable this is.
* some clever stuff about unpicking sattelite image layers that went over my head.
Very challenging project. Lots of noise i.e weak signal.

## 4) UK solar panels - locating them.
Why do they need locating? - They are in the BEIS feed in tariff database. However not finely specified. Better forecasting enabled by better data - could save 1-10 million per year. 

* Org - OpenClimateFix

## 5) Project to better locate solar PV

 - Image data was from digimap data for whole of UK (they have academic license). Huge - 2TB!
 - Training set - open streetmap with labels for solar panels. 240k labels. (Way in: overpass-tu??.eu)
 - use neural network model for semantic segmentation (which is the labelling of parts of an image)
 - Use Rastervision for the ML workflow (slides were useful here)
 - Problem this did not train well.

Take 2
 - used existing data from Duke uni. Sounds like they had loads of students doing labelling.

----

Recommendation for tutorial for staring out
Daveluo - zanzibar/tz - geofastai tutorial
https://github.com/daveluo/zanzibar-aerial-mapping

## More links and refs

https://laurence-watson.com/talks

https://treebeard.io - automatic testing for data science projects

https://www.linkedin.com/in/laurence-watson/
https://www.linkedin.com/in/davidloughlan/
https://www.linkedin.com/company/data-science-festival

Videos will be posted on the DSF YouTube Channel
http://www.youtube.com/c/DataScienceFestival

https://openclimatefix.org/get-involved/
https://climateaction.tech/
Reports and code mentioned:https://github.com/Rabscuttler/esda-dissertation - some of my solar PV detection data analysis code
https://qz.com/1419899/satellite-images-reveal-coal-power-is-bad-business-for-china/ - easily digestible write-uphttps://figshare.com/collections/Full_Collection_Distributed_Solar_Photovoltaic_Array_Location_and_Extent_Data_Set_for_Remote_Sensing_Object_Identification/3255643 - labelled PV dataset




