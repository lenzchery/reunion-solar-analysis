# Administrative boundaries: Reunion Island (GADM v2.8)

## Description

This folder is where the administrative boundaries used in this project are placed for spatial analysis over **Reunion Island (France)**.

The dataset corresponds to the commune-level administrative divisions (second-level administrative units) of the **Global Administrative Areas database (GADM), version 2.8**.

These boundaries are used in the solar resource assessment workflow to:

- define the study area;
- clip raster datasets (Global Horizontal Irradiance, GHI);
- perform spatial statistics;
- generate thematic maps.

## Data availability

The original shapefile is **not included in this repository**.

This is intentional and follows the redistribution conditions of the **GADM v2.8 dataset**: the data are available for academic and non-commercial use, but the original files cannot be redistributed through third-party repositories such as GitHub. Users must download the dataset directly from the official source.

## Download

Official dataset: **Stanford Digital Repository, GADM v2.8**

<https://purl.stanford.edu/pn417fx4462>

After downloading, place the files in `data/vectors/`:

```text
REU_adm2.shp
REU_adm2.dbf
REU_adm2.shx
REU_adm2.prj
```

The other files shipped with the dataset (`.cpg`, metadata `.xml` files such as `REU_adm2.shp.xml`) are optional and are ignored by git (see `.gitignore`).

## Citation

If this dataset is used, please cite:

Hijmans, R. J. (2015). *Second-level Administrative Divisions, Reunion, 2015.* Global Administrative Areas (GADM) version 2.8. University of California, Berkeley, Museum of Vertebrate Zoology; International Rice Research Institute. Stanford Digital Repository.
<https://purl.stanford.edu/pn417fx4462>

## Usage in this project

Main workflow:

```text
GADM boundaries
      |
      v
Reunion Island mask extraction
      |
      v
Raster clipping
      |
      v
Spatial analysis
      |
      v
Map production
```

## Processing environment

The vector data can be processed with QGIS or with Python geospatial libraries (GeoPandas, Shapely, Rasterio, rioxarray).

Example:

```python
import geopandas as gpd

gdf = gpd.read_file("data/vectors/REU_adm2.shp")
print(gdf.head())
```

## Reproducibility note

Datasets with redistribution restrictions are not included in this repository. Everything else needed to rerun the pipeline is versioned: the scripts, the documentation, and the GHI raster in `data/raster/` (Global Solar Atlas, CC BY 4.0).

This approach ensures:

- legal compliance;
- transparent data provenance;
- reproducibility of the workflow;
- long-term project maintenance.
