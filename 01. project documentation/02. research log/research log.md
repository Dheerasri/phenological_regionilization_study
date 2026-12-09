Project: Benchmarking Phenological Regionalization Methods: A Reproducibility and Replication Study



Authors: Jason Adei \& Dheerasri Belagodu Venkatesh



Repository: https://github.com/Dheerasri/phenological\_regionilization\_study



Research period: 07 Dec 2026 to 20 Dec 2026



**How to use this logbook.**



Create a new entry whenever a significant research activity is undertaken. Record the date, objective, procedures, outcomes, decisions and any problems encountered.



Entries should be chronological and sufficiently detailed to allow another researcher to understand what was done and why.



**Research entries**



**Entry 01 — Project workspace setup**



Date: 7 Dec 2026.



Activity: Establishment of the research workspace and documentation structure.



Objective: To create an organised and version-controlled workspace before beginning data acquisition and analysis.



Procedures:



Created a GitHub repository for the research project.

Established the main project folder structure.

Organised folders for project documentation, data, code, analysis, results, publication and references.

Created separate spaces for the reproduction and replication components.



Outcome: Initial project workspace and folder structure established.



Issues encountered: None recorded.



Decisions made: GitHub will be used for version control and lightweight documentation. SSD for data storage, while Zenodo will be considered for archiving the final research package.



Next steps: Complete the research documentation, data management arrangements and computational environment records before beginning data acquisition.

**Entry \[Number] — \[Activity title]**



**Date:**



**Objective:**



**Data and materials used:**



**Procedures undertaken:**



**Results and observations:**



**Issues encountered:**



**Decisions and justifications:**



**Deviations from the preregistration:**



**Next steps:**



\### **Entry 02 — Python Environment Setup for Reproduction**



\*\*Date:\*\* 8 December 2026



\*\*Objective:\*\*



Establish an isolated Python environment in the ITC CRIB Jupyter environment to reproduce the software environment documented in the original study's DANS replication package.



\*\*Data and materials used:\*\*



\- DANS replication package and its `Python\_packages.txt` environment specification.

\- ITC CRIB Jupyter Notebook.

\- Python 3.8.10.

\- Original package requirements:

&#x20; - geopandas 0.11.1

&#x20; - libpysal 4.8.1

&#x20; - numpy 1.23.5

&#x20; - pandas 1.4.4

&#x20; - pygeoda 0.0.8-1

&#x20; - scikit-learn 1.3.2

&#x20; - skcriteria 0.8.6



\*\*Procedures undertaken:\*\*



1\. Inspected the existing CRIB Python environment and confirmed that Conda, Mamba and Virtualenv were unavailable, while Python's built-in `venv` module was available.

2\. Created an isolated virtual environment at `/home/jovyan/phenoregion\_reproduction`.

3\. Installed `ipykernel==6.16.0` and registered the environment as a separate Jupyter kernel named \*\*Python 3.8 - Phenoregion Reproduction\*\*.

4\. Verified that the active kernel uses the virtual environment's Python executable rather than the system Python.

5\. Began installing the pinned Python dependencies individually.

6\. Successfully installed:

&#x20;  - NumPy 1.23.5

&#x20;  - Pandas 1.4.4

&#x20;  - Scikit-learn 1.3.2

&#x20;  - Libpysal 4.8.1

&#x20;  - GeoPandas 0.11.1

7\. Identified a dependency conflict between Libpysal 4.8.1, which requires Shapely 2 or later, and GeoPandas 0.11.1, which requires Shapely below version 2. The installed Shapely version is 1.8.5.post1.



\*\*Results and observations:\*\*



\- A separate Python 3.8 virtual environment and Jupyter kernel were successfully established.

\- The environment is running on Linux ARM64 (`aarch64`).

\- The five packages listed above are installed at their specified versions.

\- The package installation process exposed a dependency conflict involving Shapely.

\- The remaining packages, PyGeoDa and scikit-criteria, have not yet been installed.

\- The environment has not yet been validated by executing the original research notebooks.



\*\*Issues encountered:\*\*



\- The original pinned package versions have incompatible Shapely requirements.

\- Installing Libpysal initially pulled in newer GeoPandas and Shapely versions. GeoPandas was subsequently downgraded to the specified version, exposing the conflict.

\- The ARM64 environment may affect the availability and compatibility of certain packages.



\*\*Decisions and justifications:\*\*



\- The original CRIB system environment was kept separate and unchanged.

\- A dedicated virtual environment was created to avoid interfering with existing packages and Earthdata-related work.

\- Packages were installed individually to make dependency issues easier to identify.

\- Further package changes were paused pending inspection of the original notebooks and their actual dependencies.



\*\*Deviations from the preregistration:\*\*



\- No changes to the research methodology or experimental design.

\- Software environment setup is still in progress; no experiments have been executed.



\*\*Next steps:\*\*



1\. Inspect the original ARiSeL notebook and its imports.

2\. Investigate the GeoPandas–Libpysal–Shapely dependency conflict.

3\. Complete installation of the remaining required Python packages.

4\. Validate the environment through imports and notebook execution before beginning reproduction experiments.


### Supplementary note — ARiSeL environment troubleshooting

**Date:** 8 December 2026

**Activity:** Resolving Fiona compatibility issues and verifying core ARiSeL dependencies.

**Procedures undertaken:**

1. Tested the ARiSeL imports in the dedicated reproduction kernel.
2. Encountered a shapefile-reading compatibility error involving Fiona and GeoPandas 0.11.1.
3. Identified that the existing Fiona installation was incompatible with the expected GeoPandas interface.
4. Removed the incomplete Fiona installation and reinstalled `fiona==1.9.6`.
5. Restarted the reproduction kernel and tested the core imports.

**Results:**

The following imports and versions were successfully verified:

- Fiona 1.9.6
- GeoPandas 0.11.1
- PyGeoDa 0.0.8-1

The dedicated reproduction kernel is now operational, and the core dependencies required by the ARiSeL notebook can be imported successfully.

**Outstanding work:**

- Loading and validating the synthetic input and results shapefiles.
- Executing the ARiSeL algorithm.
- Verifying the remaining method-specific dependencies.

**Next step:** Begin the 900-unit synthetic ARiSeL experiment.


The rest of this file has been moved into the issues heading under the GitHub repository of this study.

