# Oloolua Forest Interactive GIS Map & Spatial Analysis

An interactive web map and geospatial data pipeline for **Oloolua Forest**, spanning the Karen side in Nairobi County and the Oloolua/Ngong side in Kajiado North Sub-county.

## Project Overview
* **Spatial Extraction & Geoprocessing (ollolua forest.ipynb):** Extracts boundary polygons, internal trail networks, waterways, and rail corridors from OpenStreetMap via osmnx, reprojects layers to **WGS 84 / UTM Zone 37S (EPSG:32737)** for metric area calculation (~541.5 ha mapped across core OSM polygons), and splits the reserve along a 20 m Standard Gauge Railway (SGR) buffer into distinct management blocks.
* **Multi-Layer GeoPackage (oloolua_forest.gpkg):** Stores cleaned vector layers (orest_blocks, oads_and_trails, sgr_railway, waterways) ready for desktop GIS workflows in QGIS or ArcGIS Pro.
* **Interactive Web Map (index.html / oloolua_interactive_map.html):** Built with olium over Esri Satellite Imagery and Esri Street Map basemaps, featuring toggleable layers, click-to-inspect coordinate popups (LatLngPopup), and categorized markers with visitor guidance.

## Mapped Feature Categories
1. **Natural & Historical Landmarks:** Oloolua Waterfall, Mau Mau Caves, Giant Bamboo Grove & Rest Point, Papyrus Swamp & Old Quarry, and Suspension Bridge & Wooden Watchtower.
2. **Visitor Facilities & Access Gates:** Main Gate (KIPRE / Karen Road Entrance), Forest Line Road Gate (Kajiado North), Ushirika Road Access Gate, Designated Picnic Grounds, and Overnight Campsite.
3. **Conservation & Community Zones (KFS & CFA):** Oloolua Forest Station (KFS / Oloolua Youth Guardians CFA Base), Indigenous Tree Nursery, Beekeeping Apiaries, and Reforestation & Perimeter Fence Zones.
4. **Trail & SGR Infrastructure:** 5 km / 10 km Trail Loop Junction and SGR Railway Corridor & Underpass Crossing.

## Repository Contents
* ollolua forest.ipynb — Jupyter Notebook containing the end-to-end OSM extraction, CRS reprojection, block splitting, and Folium map generation code.
* oloolua_forest.gpkg — Projected GeoPackage (EPSG:32737) containing all extracted vector layers.
* index.html & oloolua_interactive_map.html — Standalone interactive Leaflet/Folium web map.
* oloolua_preview.png — Static overview map of the forest blocks, trails, SGR corridor, and waterways.

## Tech Stack
* **Python 3.11:** osmnx, geopandas, shapely, pandas, olium, matplotlib, contextily
* **Coordinate Reference Systems:** EPSG:32737 (WGS 84 / UTM Zone 37S) for spatial analysis; EPSG:4326 (WGS 84) for web rendering.
