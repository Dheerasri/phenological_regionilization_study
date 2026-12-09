## Argentina Chaco dataset

This folder contains the real-world dataset from Argentine Chaco used to evaluate regionalization
methods on phenological data (Section 2.2.2 of the manuscript).

### Study area
The dataset represents a trapezium covering approximately 140000 km² in the Argentine Chaco region.

### Data description
- Spatial resolution: 0.0833 degree (approx. 9.2km)
- Data source: Global Vegetation Greenness (NDVI) from AVHRR GIMMS-3G+
- Variables: NDVI
- Temporal aggregation: bi-weekly means averaged over a 20-year period from 1985 to 2005.
- Total attributes per spatial unit: 24 (2 NDVI values per month)

The dataset is provided in three formats:
- OGC Geopackage (polygon representation)
- GeoTIFF raster
- CSV table

Additionally, a separate CSV file containing the X and Y coordinates of each spatial unit (centroids) is provided; this file is required to run the spatially constrained spectral clustering method (SCSC).

### Reference regionalization
The file "chaco_reference.shp" contains expert-defined vegetation zones
used as reference for supervised evaluation.

### Notes
- Raw MODIS imagery is not included due to data volume considerations.
- The provided data preserve the structure and dimensionality required
  to reproduce all analyses, metrics, and rankings reported in the manuscript.
