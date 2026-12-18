Data Management Plan

Project: Benchmarking Phenological Regionalisation Methods: A Reproducibility and Replication Study

Authors: Jason Adei \& Dheerasri Belagodu Venkatesh

Institution: University of Twente – ITC Faculty

Last updated: 7 December 2026



&#x20;1. Research Data Description

The study investigates the computational reproducibility and independent replication of phenological regionalisation methods.



The research involves the following categories of data:



\- \*\*Original research data:\*\* Synthetic and real-world datasets obtained from the original study's replication package, including the synthetic landscape, Mount Kenya and the Argentine Chaco.

\- \*\*Supplementary data:\*\* Point-based synthetic data supplied directly by the original study's author to support regionalisation troubleshooting.

\- \*\*Independent replication data:\*\* Satellite-derived vegetation indices and reference vegetation classification data for Taibai Mountain, China.

\- \*\*Derived research data:\*\* Processed spatial datasets, temporal vegetation index features, spatial connectivity graphs, regionalisation outputs and evaluation metrics.

\- \*\*Comparative analysis data:\*\* Regionalisation performance indicators, TOPSIS rankings and Spearman rank correlation results.

\- \*\*Research documentation:\*\* Computational scripts, software environment specifications, preregistration, research logs, methodological deviations and AI-use records.



The research involves both raster and vector geospatial datasets, alongside tabular data and computational notebooks.


&#x20;2. Data Sources and Acquisition

The research data are acquired from publicly available scientific repositories, direct communication with the original study's author and satellite Earth observation data services.



| Data source | Dataset or material | Acquisition method |

|---|---|---|

| DANS Data Station | Original synthetic, Mount Kenya and Argentine Chaco datasets, computational notebooks and regionalisation outputs | Download from published replication package |

| Original scientific publication | Methodological descriptions, experimental configurations and published results | Published journal article |

| Original study author | Point-based synthetic dataset and supplementary TOPSIS code | Direct correspondence |

| NASA MODIS / AppEEARS | MOD13Q1.061 NDVI and EVI data for Taibai Mountain | Satellite data extraction and download |

| Yao et al. (2020) | Taibai Mountain vegetation reference map | Published scientific article |



\*\*Original study\*\*



De Oto et al. (2026). Benchmarking methods for identifying phenological regions. \*Geomatica\*, 78(1), 100113.



DOI: https://doi.org/10.1016/j.geomat.2026.100113



\*\*Original replication package\*\*



DANS Data Station.



DOI: https://doi.org/10.17026/PT/Y1ZQAZ



\*\*Independent replication reference\*\*



Yao et al. (2020). Compilation of 1:50,000 vegetation type map with remote sensing images based on mountain altitudinal belts of Taibai Mountain in the North-South transitional zone of China.



DOI: https://doi.org/10.1007/s11442-020-1727-6



Original source files are retained separately from processed datasets and derived research outputs to maintain data provenance. Supplementary materials received directly from the original author are documented separately from the published replication package.



Detailed acquisition parameters, dates, spatial coverage and preprocessing procedures for the independent replication will be incorporated following the integration of the replication materials.


&#x20;3. Data Organisation and File Formats
Research materials are organised within a structured GitHub repository, separating project documentation, source data, computational code, analysis, results and publication materials.



\*\*Repository structure\*\*



| Directory | Contents |

|---|---|

| 01. project documentation | Preregistration, research logs, data management and AI-use documentation |

| 02. data | Original, replication, intermediate and processed datasets |

| 03. code | Data acquisition, preprocessing, regionalisation and evaluation scripts |

| 04. analysis | Reproduction, replication and comparative analyses |

| 05. results | Regionalisation outputs, evaluation metrics, maps and figures |

| 06. publication | Research report and final submission materials |

| 07. references | Supporting literature and methodological references |



\*\*File formats\*\*



| Format | Application |

|---|---|

| Shapefile (.shp and associated files) | Vector spatial datasets |

| GeoPackage (.gpkg) | Spatial datasets and regionalisation outputs |

| GeoTIFF (.tif, .tiff) | Raster datasets and vegetation indices |

| CSV (.csv) | Tabular data, evaluation metrics and comparative results |

| Jupyter Notebook (.ipynb) | Computational workflows and execution records |

| Python (.py) | Computational scripts |

| Text (.txt) | Software dependency specifications |

| Markdown (.md) | Repository documentation and licensing information |

| Word (.docx) | Research documentation and analytical reports |

| PDF (.pdf) | Reference literature and publication materials |



\*\*Data organisation principles\*\*



\- Original source datasets are preserved separately from modified and derived datasets.

\- Reproduction and independent replication outputs are maintained separately to prevent ambiguity.

\- File names identify the relevant dataset, regionalisation method and experimental configuration where applicable.

\- Associated Shapefile components are retained together to maintain data integrity.

\- Unsuccessful computational attempts are retained where relevant to documenting reproducibility barriers.

\- Software dependency files and research documentation accompany the computational workflows.



The repository structure supports traceability between source data, computational procedures, analytical results and reported findings.



&#x20;4. Data Storage and Backup
The project uses ITC CRIB, a local Windows computer and a private GitHub repository.



\- ITC CRIB is used to run the Python code and store working datasets and outputs.

\- The local computer is used for documentation, QGIS, GeoDa and Python troubleshooting.

\- GitHub is used to organise the project, track changes, collaborate and maintain the research log.

\- Original datasets are kept separate from processed data and results to avoid accidental modification.

\- Python dependency files are saved alongside the project documentation.



Important research materials will also be backed up using University of Twente storage. Before submission, the repository and backup copies will be checked to ensure that all necessary files are available.



&#x20;5. Data Processing and Quality Control
We use Python, QGIS and GeoDa to work with the datasets. For the reproduction, we try to follow the original study's code and methods as closely as possible.



We check the datasets for missing values, geometry issues, coordinate systems and spatial connectivity before running the methods.



We keep the original data unchanged and save our results separately. Any errors, failed attempts or changes to the original methods are recorded in the research log.



After discussing the connectivity issues with Lucas, we decided to try using points instead of polygons.



For the replication, we will also check whether the satellite data and reference map are properly aligned before running the methods.


&#x20;6. Metadata and Documentation
We document where the datasets come from, how they were obtained and what changes were made to them.



We use the following documents to keep track of our work:



\- Preregistration — our initial research plan.

\- Research log — daily progress, errors, decisions and changes, recorded through GitHub Issues.

\- Software Environment — software versions and Python dependencies.

\- AI Use Log — how AI tools were used and how their outputs were checked.

\- Data Management Plan — how we organise, store and share our data.

\- README — an overview of the project and instructions for using the repository.



We also include comments in our code to explain the different processing steps.



Dataset-specific metadata will include the source, spatial resolution, coordinate system, temporal coverage and processing steps wherever applicable.



&#x20;7. Data Security and Access
We currently use a private GitHub repository to manage the project. Access is limited to the project members and authorised collaborators.



The study mainly uses synthetic data, satellite imagery and published spatial datasets. It does not involve personal or sensitive participant data.



We will make the repository publicly accessible once the study is completed, subject to the assignment requirements and permissions for sharing third-party data.



Personal information, login credentials and access tokens will not be included in the public repository.



&#x20;8. Data Licensing and Intellectual Property
We credit the original authors and data providers for the data and code we use.



We have included two licences in our GitHub repository:



\- MIT Licence for our own code.

\- CC BY 4.0 for our own research documentation.



These licences only apply to our work, not to the materials we obtained from other sources.



Before making the repository public, we will check which datasets and code we are allowed to share. If we cannot share something directly, we will provide a link to its original source instead.



&#x20;9. Data Sharing and Preservation

Once we complete the study, we plan to make our GitHub repository public so that others can access our work.



We will include our code, results, documentation, software requirements and instructions on how to reproduce our work.



For datasets that cannot be shared directly, we will provide links to their original sources.



We also plan to archive the final research package on Zenodo if required, so that it remains accessible and can be cited in the future.


&#x20;10. Responsibilities and Updates
Both project members are responsible for managing and documenting their work.



Dheerasri is responsible for reproducing the original study, while Jason is responsible for the independent replication using the Taibai Mountain dataset.



Both members will keep track of their code, datasets, results, errors and changes made during the study.



We will combine our work into a single research package and check that all the necessary files and documentation are included before submission.



This Data Management Plan will be updated as the project progresses and whenever there are changes to how we collect, process, store or share our data.

