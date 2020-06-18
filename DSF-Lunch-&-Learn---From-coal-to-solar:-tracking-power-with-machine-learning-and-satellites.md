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

