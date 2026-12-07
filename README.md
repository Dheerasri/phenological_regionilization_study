**# Benchmarking Phenological Regionalisation Methods: A Reproducibility and Replication Study**



\## About the Project



This project investigates the reproducibility and transferability of methods used for identifying phenological regions (phenoregions).



It builds upon the study by De Oto et al. (2026), \*Benchmarking methods for identifying phenological regions\*, by reconstructing its documented workflow and extending the benchmarking framework to an additional real-world study area: Taibai Mountain, China.



The research consists of two components:



\- \*\*Reproduction:\*\* Reconstructing the original study using its synthetic landscape, Mount Kenya and Argentine Chaco datasets.

\- \*\*Replication:\*\* Extending the benchmarking framework to Taibai Mountain using remotely sensed vegetation-index time series and an independent vegetation-type classification.



\## Research Objectives



1\. Assess whether the results of the original study can be reproduced by following its documented workflow.

2\. Investigate how the relative performance of phenological regionalisation methods changes when applied to an additional geographical and ecological context.

3\. Examine the agreement between generated phenological regionalisations and an independent vegetation-type classification.

4\. Document the data, methods, computational environment and methodological deviations to support transparency and reproducibility.



\## Original Study



The study builds upon:



De Oto, L., Khodadadzadeh, M., Izquierdo-Verdiguier, E., \& Zurita-Milla, R. (2026). \*Benchmarking methods for identifying phenological regions\*. Geomatica, 78(1), Article 100113.



https://doi.org/10.1016/j.geomat.2026.100113



The original research benchmarks six phenological regionalisation methods using one synthetic and two real-world datasets.



\### Regionalisation Methods



\- ARiSeL

\- REDCAP

\- SKATER

\- ESLIC

\- Spatial K-Means

\- Spatially Constrained Spectral Clustering



The evaluation framework includes internal and external evaluation metrics, execution time and a TOPSIS-based ranking procedure. The original implementation will be examined and followed as closely as possible.



\### Original Replication Package



De Oto et al.'s research data and supporting materials are available through the DANS Data Station for Physical and Technical Sciences:



https://doi.org/10.17026/PT/Y1ZQAZ



\## Study Areas and Datasets



\### Part I — Reproduction



The original study's three datasets will be used:



\- Synthetic landscape with a predefined regional structure.

\- Mount Kenya National Park, with an expert reference classification.

\- Argentine Chaco, with an expert reference classification.



The original datasets and accompanying documentation will be obtained from the published replication package.



\### Part II — Replication: Taibai Mountain, China



The benchmarking framework will be extended to Taibai Mountain in the Qinling Mountains of China.



The replication will use:



\*\*Vegetation-index data\*\*



\- NASA MODIS/Terra MOD13Q1.061 product.

\- Normalized Difference Vegetation Index (NDVI).

\- Enhanced Vegetation Index (EVI).

\- 250 m spatial resolution.

\- 16-day temporal resolution.

\- Observation period: 2015–2024.



\*\*Independent vegetation reference classification\*\*



Yao, Y., Suonan, D., \& Zhang, J. (2020). \*Compilation of 1:50,000 vegetation type map with remote sensing images based on mountain altitudinal belts of Taibai Mountain in the North-South transitional zone of China\*. Journal of Geographical Sciences, 30(2), 267–280.



https://doi.org/10.1007/s11442-020-1727-6



This vegetation-type map will be investigated as an independent reference classification for evaluating agreement with the generated phenological regions. It will not be treated as phenological ground truth.



The availability and suitability of the georeferenced reference data will be verified before its use in the analysis.



\## Evaluation Framework



The study will follow the original evaluation framework, including:



\- Calinski–Harabasz Index (CHI)

\- JCR

\- PCI

\- Adjusted Rand Index (ARI)

\- V-measure

\- Execution time

\- TOPSIS-based comparative ranking



Individual evaluation metrics and overall rankings will be examined across datasets to assess reproducibility and transferability.



\## Repository Structure



| Directory | Contents |

|---|---|

| `01\_project\_documentation/` | Preregistration, research log, data management and AI-use documentation |

| `02\_data/` | Original, replication, intermediate and processed datasets |

| `03\_code/` | Data acquisition, preprocessing, regionalisation and evaluation scripts |

| `04\_analysis/` | Reproduction and replication notebooks |

| `05\_results/` | Outputs, comparisons, figures and maps |

| `06\_publication/` | Reports, GeoPackage and final submission |

| `07\_references/` | Research literature and references |



\## Data Management and Reproducibility



The project aims to maintain transparent documentation of:



\- Data provenance, sources, versions and acquisition procedures.

\- Spatial and temporal characteristics of datasets.

\- Data transformations and quality-control procedures.

\- Source code and analysis workflows.

\- Computational environment and software dependencies.

\- Research decisions, limitations and deviations from the preregistered procedures.



GitHub will be used for version control and project documentation. Large datasets will be maintained separately, with appropriate backup and storage arrangements. Shareable research outputs will be prepared for preservation through an appropriate research data repository, subject to licensing and institutional requirements.



\## Key Data Sources



\- \[DANS — Original replication package](https://doi.org/10.17026/PT/Y1ZQAZ)

\- \[NASA MODIS MOD13Q1.061](https://doi.org/10.5067/MODIS/MOD13Q1.061)

\- \[Yao et al. (2020) — Taibai Mountain vegetation map](https://doi.org/10.1007/s11442-020-1727-6)



\## Project Status



\*\*Current stage:\*\* Research workspace and documentation setup.



\*\*Planned outputs:\*\* Reproduction results, replication results for Taibai Mountain, comparative evaluation, research documentation and final geospatial deliverables.



\---

