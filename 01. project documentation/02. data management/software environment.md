\### Environment A — ITC CRIB: Reconstructed Reproduction Environment



\*\*Computing environment\*\*



\- Operating system: Linux

\- Kernel: 5.10.192-tegra

\- Architecture: ARM64 (aarch64)

\- GNU C Library: glibc 2.29

\- Working environment: ITC CRIB

\- Hardware specifications: Not yet recorded



\*\*Programming environment\*\*



\- Programming language: Python

\- Python version: 3.8.10

\- Compiler: GCC 9.4.0

\- Environment name: phenoregion\_reproduction

\- Python executable: `/home/jovyan/phenoregion\\\_reproduction/bin/python`

\- Notebook kernel: IPython kernel (ipykernel 6.16.0)



\*\*Software and dependencies\*\*



| Library | Version | Purpose |

|---|---|---|

| NumPy | 1.23.5 | Numerical computing |

| pandas | 1.4.4 | Data manipulation |

| GeoPandas | 0.11.1 | Vector geospatial processing |

| PyGeoDa | 0.0.8.post1 | Spatial weights and regionalisation |

| SciPy | 1.10.1 | Scientific computing |

| scikit-learn | 1.3.2 | Clustering and statistical evaluation |

| Shapely | 1.8.5.post1 | Geometry processing |

| Fiona | 1.9.6 | Geospatial file access |

| pyproj | 3.5.0 | Coordinate reference systems |

| ipykernel | 6.16.0 | Python notebook kernel |



\*\*Environment management\*\*



A dedicated Python environment was established to reconstruct the software dependencies specified in the original study.



Rasterio, Jupyter Notebook and JupyterLab were not installed within this dedicated environment. Notebook execution was supported through the registered Python kernel.



\*\*Reproducibility considerations\*\*



The environment was used for regionalisation reproduction attempts and spatial connectivity diagnostics. Matching the listed Python package versions did not resolve all execution failures. Equivalence with the original study's complete operating system and native dependency configuration has not been established.



\*\*Configuration verified:\*\* 16 December 2026.

The installed Python dependencies were exported on 16 December 2026 using pip freeze and preserved in requirements\_crib\_reproduction.txt


### Environment B — ITC CRIB: Global Python Environment

**Computing environment**

- Operating system: Linux
- Kernel: 5.10.192-tegra
- Architecture: ARM64 (aarch64)
- GNU C Library: glibc 2.29
- Working environment: ITC CRIB
- Hardware specifications: Not yet recorded

**Programming environment**

- Programming language: Python
- Python version: 3.8.10
- Compiler: GCC 9.4.0
- Environment: Global Python environment
- Python executable: `/usr/bin/python`
- Jupyter Notebook: 6.4.12
- JupyterLab: 3.4.8
- IPython kernel: 6.16.0

**Software and dependencies**

| Library | Version | Purpose |
|---|---|---|
| NumPy | 1.23.3 | Numerical computing |
| pandas | 1.4.4 | Data manipulation |
| GeoPandas | 0.11.1 | Vector geospatial processing |
| PyGeoDa | 0.1.3 | Spatial weights and regionalisation |
| SciPy | 1.8.1 | Scientific computing |
| scikit-learn | 1.1.1 | Clustering and statistical evaluation |
| Rasterio | 1.3.2 | Raster data processing |
| Shapely | 1.8.4 | Geometry processing |
| Fiona | 1.8.21 | Geospatial file access |
| pyproj | 3.4.0 | Coordinate reference systems |
| ipykernel | 6.16.0 | Python notebook kernel |

**Environment management**

The existing CRIB global Python environment was used as an alternative computational environment to investigate execution failures encountered in the reconstructed reproduction environment. PyGeoDa 0.1.3 was installed for these tests.

**Reproducibility considerations**

The global environment contained different versions of several geospatial and scientific computing libraries. REDCAP execution failures persisted in this environment, indicating that the problem was not exclusive to the reconstructed Python environment.

The exact cause of the execution failures remained unresolved.

**Configuration verified:** 16 December 2026.




### Environment C — Local Windows Reproduction Environment

**Computing environment**

- Operating system: Windows (build 10.0.26300)
- Architecture: AMD64 (x86-64)
- Processor: Intel64 Family 6 Model 186 Stepping 3
- Working environment: Local personal computer
- Execution interface: Windows Command Prompt

**Programming environment**

- Programming language: Python
- Python version: 3.8.10
- Environment type: Python virtual environment
- Environment name: phenoregion_reproduction
- Python executable: `phenoregion_reproduction\Scripts\python.exe`

**Software and dependencies**

| Library | Version | Purpose |
|---|---|---|
| NumPy | 1.23.5 | Numerical computing |
| pandas | 1.4.4 | Data manipulation |
| GeoPandas | 0.11.1 | Vector geospatial processing |
| PyGeoDa | 0.0.8.post1 | Spatial weights and regionalisation |
| SciPy | 1.10.1 | Scientific computing |
| scikit-learn | 1.3.2 | Clustering and statistical evaluation |
| Shapely | 1.8.5.post1 | Geometry processing |
| Fiona | 1.9.6 | Geospatial file access |
| pyproj | 3.5.0 | Coordinate reference systems |

**Environment management**

A dedicated Python virtual environment was established on a local Windows computer to reconstruct the principal software dependencies specified in the original study.

Execution and troubleshooting were conducted through the Windows Command Prompt rather than a Jupyter notebook.

**Reproducibility considerations**

The local Windows environment was used to investigate whether the ARiSeL execution failures were specific to the ITC CRIB computing environment.

The principal regionalisation dependencies were consistent with those installed in the reconstructed CRIB environment. However, the two environments differed in operating system, processor architecture and potentially native library configurations.

ARiSeL execution difficulties persisted across both computing environments.

**Configuration verified:** 16 December 2026.
### Additional Dependencies — GeoDa GUI Automation

**Date added:** 18 December 2026

| Package | Version | Purpose |
|---|---|---|
| pywinauto | 0.6.9 | GUI window and control identification |
| pywin32 | 311 | Windows messaging and result-window detection |
| comtypes | 1.4.12 | Windows automation dependency |

These packages were installed in the existing local Windows Python reproduction environment:

`C:\Users\Dell\phenoregion_reproduction`

The additional dependencies support automated wall-clock timing of Spatial K-Means execution in GeoDa. They do not modify the clustering algorithm itself.

Timing measurements include GUI overhead and result-window detection latency and are therefore not directly equivalent to algorithm-only execution times measured on CRIB.



### Environment D — Desktop Geospatial Software

**Computing environment**

- Operating system: Windows 11 Version 2009
- Architecture: AMD64 (x86-64)
- Working environment: Local personal computer

**Desktop software**

| Software | Version | Purpose |
|---|---|---|
| QGIS | 3.44.12-Solothurn | Spatial data inspection, geometry verification and visualisation |
| GeoDa | 1.22.1 | Spatial weights construction and regionalisation troubleshooting |

**QGIS software dependencies**

| Library | Version |
|---|---|
| Qt | 5.15.13 |
| Python | 3.12.13 |
| GDAL | 3.13.1 |
| PROJ | 9.8.1 |
| GEOS | 3.14.1-CAPI-1.20.5 |
| SQLite | 3.53.2 |
| PDAL | 2.10.0 |
| SpatiaLite | 5.1.0 |
| EPSG Registry | v12.029 (2025-10-02) |

QGIS code revision: `916a9ec9ae7`

**Software utilisation**

QGIS was used to inspect the spatial structure and geometry of the original datasets.

GeoDa Desktop was used as an alternative implementation to investigate regionalisation execution failures encountered in PyGeoDa. An ARiSeL execution attempt was discontinued following a warning regarding incomplete spatial connectivity.

**Reproducibility considerations**

The desktop applications were used primarily for spatial data inspection and methodological troubleshooting. Equivalence between the attempted GeoDa Desktop ARiSeL configuration and the original Python implementation was not established.

The Python installation bundled with QGIS is separate from the dedicated Python reproduction environment.

**Configuration recorded:** 16 December 2026.

**Environment update — 16 December 2026**

Matplotlib 3.7.5 was installed in the reconstructed CRIB Python environment to support the generation of regionalisation maps and execution time figures.

The following package versions were verified after installation:

- Matplotlib: 3.7.5
- NumPy: 1.23.5
- GeoPandas: 0.11.1
- Pandas: 1.4.4
- SciPy: 1.10.1

The existing versions of NumPy, GeoPandas, Pandas and SciPy remained unchanged. The Python dependency inventory was regenerated to include Matplotlib and its additional dependencies. Full dependency compatibility has not yet been confirmed through pip check.


Important:

The Python dependencies associated with each computational environment were exported on 16 December 2026 and archived alongside this document:

- `requirements_crib_reproduction.txt`
- `requirements_crib_global.txt`
- `requirements_windows_reproduction.txt`

These files record the installed Python packages and their versions. They do not constitute complete snapshots of the operating systems, hardware configurations or native software dependencies.

The computational environment used for the independent replication will be documented following integration of the replication materials.

### Environment Update — 16 December 2026 17:31 pm

During the reproduction of ARiSeL on the synthetic 8,100-unit dataset, additional packages were installed to reconstruct the missing temporal attributes from the supplied multiband GeoTIFF.

| Package | Version |
|---|---|
| Rasterio | 1.3.2 |
| Affine | 2.3.1 |
| Snuggs | 1.4.7 |

Rasterio was installed without automatically modifying the existing dependencies. Affine and Snuggs were subsequently installed to resolve missing dependencies. Following a kernel restart, Rasterio was successfully imported and used for raster-based attribute extraction.

A subsequent dependency check reported the following unresolved compatibility conflict:

`libpysal 4.8.1 has requirement shapely>=2, but you have shapely 1.8.5.post1.`

We retained the existing package versions to avoid disrupting the working reproduction environment. Despite this reported conflict, all five ARiSeL configurations for the synthetic 8,100-unit dataset were successfully executed and validated.

The `requirements_crib_reproduction.txt` file was regenerated to capture the updated Python environment.

Environment E

### SCSC Environment Extension — 18 December 2026

The existing R 4.2.1 reproduction environment was extended to support Spatially Constrained Spectral Clustering.

**Library location:** `/home/jovyan/phenoregion_reproduction/R_library`

| Package | Version | Status |
|---|---|---|
| speCluster | 0.0.1 | Installed from GitHub |
| geigen | 2.4 | Newly installed |
| rARPACK | 0.11.0 | Newly installed |
| RSpectra | 0.16.1 | Available |
| ggplot2 | 3.3.6 | Retained |
| spdep | 1.2.7 | Retained |
| maps | 3.4.0 | Retained |
| Matrix | 1.5.1 | Retained |
| remotes | 2.4.2 | Installation utility |

**speCluster source repository:** https://github.com/jsta/speCluster

**Source commit:** `a1c2dd206d4109f1b27e8fb5ea07c458741a7f54`

The package was installed using remotes::install_github() with dependency installation and package upgrades disabled.

The original study documented speCluster 0.0.1 and ggplot2 4.0.0. The speCluster version was matched, while ggplot2 3.3.6 was retained. The original speCluster commit was unspecified.

All required SCSC functions were successfully loaded and validated through execution of the Synthetic 900 configurations.

The produceU() function generated memory warnings during spectral embedding. All five configurations completed successfully, although peak memory consumption was not measured.

### Synthetic 900 evaluation environment — 19 December 2026

**Python — Global CRIB environment**

- Python 3.8.10
- NumPy 1.23.3
- pandas 1.4.4
- GeoPandas 0.11.1
- scikit-learn 1.1.1
- SciPy 1.8.1
- libpysal 4.6.2
- Rasterio 1.3.2

TOPSIS was implemented using NumPy and SciPy without installing scikit-criteria.

An OpenMP static TLS allocation error occurred during the comparative visualisation workflow when importing scikit-learn. The contingency matrix was implemented using NumPy as a compatibility workaround. No Python packages were modified.

**R — CRIB project-specific library**

- R 4.2.1
- landscapemetrics 2.2.1
- sabre 0.4.3
- raster 3.6.3
- terra 1.6.17
- sf 1.0.8
- remotes 2.4.2

Newly installed dependencies:

- S7 1.0.1
- nanonext 1.10.4
- lobstr 1.2.2
- mirai 2.7.4
- carrier 0.4.0
- entropy 1.3.2

Packages were installed in:

`/home/jovyan/phenoregion_reproduction/R_library`

The existing project-specific library was retained. No full environment isolation or dependency lockfile was established.

