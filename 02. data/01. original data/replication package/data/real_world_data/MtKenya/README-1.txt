## Real-world dataset (Mt. Kenya)

This folder contains the real-world dataset used to evaluate regionalization
methods on phenological data (Section 2.2 of the manuscript).

### Study area
The dataset covers a rectangular subset of Mt. Kenya National Park
(approximately 765 km²).

### Data description
- Spatial resolution: 1 km
- Data source: MODIS MOD13A3 (Collection 6.1)
- Variables: NDVI and EVI
- Temporal aggregation: monthly means averaged over 2001–2010
- Total attributes per spatial unit: 24 (12 NDVI + 12 EVI)

The dataset is provided in three formats:
- ESRI Shapefile (polygon representation)
- GeoTIFF raster
- CSV table

Additionally, a separate CSV file containing the X and Y coordinates of each spatial unit is provided; this file is required to run the spatially constrained spectral clustering method (SCSC).

### Reference regionalization
The file "mtkenya_reference.shp" contains expert-defined vegetation zones
used as reference for supervised evaluation.

### Notes
- Raw MODIS imagery is not included due to data volume considerations.
- The provided data preserve the structure and dimensionality required
  to reproduce all analyses, metrics, and rankings reported in the manuscript.
