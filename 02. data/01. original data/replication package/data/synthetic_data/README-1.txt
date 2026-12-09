## Synthetic dataset

This folder contains the synthetic datasets used to benchmark regionalization methods
(Section 2.1 of the manuscript).

### Dataset sizes
Four datasets are provided with increasing numbers of spatial units:
- 900 units (30 × 30 grid)
- 3,600 units (60 x 60 grid)
- 8,100 units (90 x 90 grid)
- 14,400 units (120 x 120 grid)

### Data formats
For each dataset size, the data are provided in three formats:
- ESRI Shapefile: polygon representation of spatial units 
- GeoTIFF: rasterized version of the same synthetic landscape
- CSV: tabular representation of the same synthetic landscape

Additionally, a separate CSV file containing the X and Y coordinates of each spatial unit is provided; this file is required to run the spatially constrained spectral clustering method (SCSC).

### Attributes
- 'dek1'–'dek72': synthetic NDVI time series values

### Reference regionalizations
The file "synthetic_data_reference.shp" contains three plausible reference solutions
with 6, 8, and 10 regions, stored respectively in the attributes 'REG6', 'REG8', and 'REG10'.

### Notes
- The ordering of rows in the CSV files corresponds exactly to the ordering of spatial
  units in the shapefiles.
- All synthetic data are fully shareable and were generated for the purposes of this study.
