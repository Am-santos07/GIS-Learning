# GIS-Learning

A collection of hands-on Jupyter notebooks covering core vector GIS workflows in Python using **Shapely**, **GeoPandas**, and **Pandas**. The exercises progress from constructing primitive geometries and GeoDataFrames to geocoding, input validation, and spatial querying using Kenyan administrative and landmark datasets[cite: 1, 2, 3, 4, 5].

## Repository Structure

| Notebook | Topic | Key Concepts & Functions |
| :--- | :--- | :--- |
| **`01_geodataframe_creation.ipynb`** | Creating GeoDataFrames | Converting tabular lat/lon coordinates with `gpd.points_from_xy()`, building `Polygon` layers row-by-row vs. from dictionaries, and setting CRS (`EPSG:4326`)[cite: 1]. |
| **`02_geocoding_and_joins.ipynb`** | Geocoding & Table Joins | Batch geocoding Kenyan addresses (`addresses.txt`) via the Photon geocoder, joining attributes with `.join()`, exporting to GeoPackage (`.gpkg`), and plotting[cite: 2]. |
| **`03_shapely_geometries.ipynb`** | Shapely Geometry Basics | Creating 2D/3D `Point`, `LineString`, `LinearRing`, and `Polygon` objects (including interior holes), checking `.is_valid`, and computing `.length`, `.area`, `.centroid`, `.buffer()`, `.convex_hull`, and `.envelope`[cite: 3]. |
| **`04_geometry_helper_functions.ipynb`** | Defensive GIS Functions | Writing reusable wrapper functions (`create_point_geometry`, `create_line_geometry`, `create_polygon_geometry`, `get_centroid`, `get_area`, `get_length`) with `isinstance()` and `assert` input validation[cite: 4]. |
| **`05_spatial_queries_and_boundaries.ipynb`** | Spatial Predicates & Boundaries | Testing point-in-polygon relationships using `.within()` and `.contains()`, loading GeoJSON boundary data (`ken_admin1.geojson`), filtering for Vihiga County, and overlaying vector layers[cite: 5]. |

## Prerequisites & Setup

### Dependencies
* Python 3.9+
* `geopandas`
* `shapely`
* `pandas`
* `matplotlib`
* `geopy` (required by `geopandas.tools.geocode`)

### Installation
Clone the repository and install the required packages in a virtual environment:

```bash
git clone [https://github.com/Am-santos07/GIS-Learning.git](https://github.com/Am-santos07/GIS-Learning.git)
cd GIS-Learning

python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

pip install geopandas shapely pandas matplotlib geopy jupyter
