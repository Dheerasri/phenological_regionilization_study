# Replication package

This repository contains the data and code required to reproduce the analyses
reported in the manuscript:

“Benchmarking methods for identifying phenological regions”

---

## Repository structure

- `data/`  
  Synthetic and real-world datasets used in the experiments.

- `regionalization_methods/`  
  Code to generate regionalization solutions for all methods evaluated in the
  study.

- `regionalization_results_raster/`  
  Rasterized regionalization outputs required to compute raster-based metrics
  (Patch Cohesion Index and V-Measure). The repository provides rasters for the
  900-unit synthetic dataset corresponding to solutions with 6, 8, and 10 regions.

- `metrics/`  
  Code to compute supervised and unsupervised evaluation metrics.

- `topsis/`  
  Code to reproduce the TOPSIS multi-criteria ranking.

- `environment/`  
  Lists of Python and R packages (names and versions) used in the experiments.

Each folder contains a README with folder-specific details.

---

## Default replication example

For peer review, the repository is configured around a default example based on:
- the 900-unit synthetic dataset
- unsupervised metrics based on regionalization solutions with 6 to 10 regions
- supervised metrics based on regionalization solutions with 6, 8 and 10 regions
- TOPSIS ranking combining weighted supervised and unsupervised metrics and execution time
