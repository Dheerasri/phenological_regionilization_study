# Regionalization methods (replication)

This folder contains replication materials for the regionalization methods
benchmarked in the manuscript “Benchmarking methods for identifying
phenological regions”.
---

## Contents

### Notebooks
- ARISEL_replication_code.ipynb  
- REDCAP_replication_code.ipynb  
- SKATER_replication_code.ipynb  
- SCSC_replication_code.ipynb  
- ESLIC_supercells_replication_code.ipynb  

### Results file (example)
- results_900_units.shp (+ .dbf, .shx, .prj, .cpg)

---

## Default example configuration

All notebooks are configured with a default example to facilitate peer review:

- Input: synthetic dataset with 900 spatial units ("synthetic_data_900_units.shp")
- Solutions: 6, 7, 8, 9, and 10 clusters

---

## Results storage

All notebooks write their outputs to a results shapefile that is a full copy of the
input dataset. This file contains:

- The original spatial geometry
- All phenological input features ('dek1'–'dek72')
- Additional attribute columns appended by each method, storing cluster labels
  for different numbers of regions (6–10)

In other words, the results shapefile corresponds to the input dataset augmented
with method-specific regionalization outputs. This folder includes a complete worked example, "results_900_units.shp", which already contains our regionalization outputs for the
900-unit synthetic dataset as reported in the manuscript. Users may overwrite
these columns or create a copy to generate new outputs.

---

## Extended SLIC (ESLIC)

ESLIC is implemented as a two-stage workflow:

1. Supercells generation  
   The notebook "ESLIC_supercells_replication_code.ipynb" generates spatially
   contiguous supercells from the input dataset using the Extended SLIC approach.

2. Regionalization of supercells  
   The supercells produced in Stage 1 are regionalized using the Skater algorithm.
   This is done by running "SKATER_replication_code.ipynb" with the supercells
   dataset as input instead of the original grid.

---

## Spatial K-Means (SKM)

Spatial K-Means (SKM) was implemented using the GeoDa desktop application
(version 1.22.0.14). Because GeoDa is a GUI-based tool, SKM is not replicated
via a notebook.

To reproduce SKM:
1. Load the input dataset into GeoDa.
2. Select phenological variables ('dek1'– 'dek72' for synthetic data, or monthly
   NDVI/EVI for real-world data).
3. Include spatial coordinates (X, Y). Weighting: 0.5 
4. Run SKM for 6–10 clusters.
5. Parameters: Transformation: Range adjust / Initialization method: KMeans++ / Initialization re-runs: 150 /
   Maximum iterations: 1000
6. Export the cluster labels and store them as new columns in the results
   shapefile.

---

## Running on other dataset sizes

Synthetic datasets with 3,600 / 8,100 / 14,400 spatial units are also provided in the folder 'data/synthetic_data/'.
To run any method on another size, update the input dataset path and use a
matching results shapefile with the same spatial units and ordering.
