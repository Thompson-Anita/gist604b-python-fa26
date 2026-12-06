# GIST 604B – Python for GIS

# Python for GIS

**Student:** Anita Thompson

**Course:** GIST 604B – Open Source GIS

**Module:** M3 Python GIS & Containerization

**University of Arizona**

## Project Description
This repository worked with tabular, vector, and raster GIS data using Python. We used pandas, GeoPandas and explored using Jupyter notebooks.  

## Tools and Technologies
- Python
- pandas (tabular data analysis)
- GeoPandas (vector spatial data)
- Rasterio (raster processing)
- Jupyter notebooks
- GitHub Codespaces

## What I Did
In this module we learned about containerized Python environments, used pandas and GeoPandas to work with data, and used Rasterio in raster analysis.  

## How to View / Run
[Instructions for viewing the project. For example:
- Link to live GitHub Pages site (if applicable)
- How to run a Python script
- How to open the map]

## Repository Structure
    .
    ├── README.md
    ├── .devcontainer
    │   ├── devcontainer.json
    │   ├── Dockerfile
    ├── data/
    │   ├── neighborhood_samples.geojson
    │   ├── temperature_readings.csv
    │   └── weather_stations.csv
    ├── notebooks/
    │   ├── pandas/
    │   ├── geopandas/
    │   └── rasterio/
    ├── src/
    │   ├── pandas_basics.py
    │   ├── geopandas_basics.py
    │   └── download_real_data.py
    ├── tests/
    │   ├── test_pandas_basics.py
    │   └── test_geopandas_basics.py
    ├── pyproject.toml
    └── uv.lock

## Notes

- Notebooks are for exploration and learning.
- Final implementations are in `src/`.
- Tests validate pandas and GeoPandas functionality.
- Rasterio work is completed entirely in the notebook.
