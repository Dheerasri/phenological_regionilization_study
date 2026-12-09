# Evaluation metrics (replication)

This folder contains notebooks used to compute the evaluation metrics reported
in the manuscript “Benchmarking methods for identifying phenological regions”.
---

## Metrics implemented

### Unsupervised metrics
- Calinski–Harabasz Index (CHI)
- Join Count Ratio (JCR)
- Patch Cohesion Index (PCI)

### Supervised metrics
- Adjusted Rand Index (ARI)
- V-Measure 

---

## Inputs

All notebooks in this folder assume the following inputs are available:

1. Results shapefile  
   A results dataset that is a full copy of the input data and includes:
   - Spatial geometry
   - Phenological features ('dek1'–'dek72')
   - Regionalization outputs as attribute columns  
   (e.g. "results_900_units.shp" for the synthetic 900-unit example)

2. Reference regionalization  
   A reference solution against which supervised metrics are computed
   (e.g. "synthetic_data_reference.shp" for the synthetic dataset).

3. Raster versions of the regionalization outputs (required for PCI and V-Measure)  
   Rasterized results for the 900-unit synthetic dataset corresponding to 6, 8, and 10 regions are 
   provided in the folder 'regionalization_results_raster/'.

   
