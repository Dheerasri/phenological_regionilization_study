# Benchmarking Phenological Regionalisation Methods: A Reproducibility and Replication Study

Reproduction of De Oto et al. (2026) using four synthetic datasets, Mount Kenya and Argentine Chaco; replication at Taibai Mountain, China. Six methods are compared at 6–10 regions: ARiSeL, REDCAP, SKATER, ESLIC, SKM and SCSC.

## Contents

- [Folder structure](FOLDER_STRUCTURE.md)
- [Reproduction instructions](03.%20code/WORKFLOW.md)
- [Repository audit and limitations](01.%20project%20documentation/04.%20repository%20audit/AUDIT_REPORT.md)
- [Research and AI-use log (GitHub Issues)](https://github.com/Dheerasri/phenological_regionilization_study/issues)

## Quick reproduction

1. Extract the complete archive. Use the recorded Python/R environments in [data management](01.%20project%20documentation/02.%20data%20management/).
2. From the repository root, independently verify the saved results:

   ```bash
   python "03. code/tools/validate_saved_evaluation.py"
   python "03. code/tools/verify_spatial_outputs.py"
   python "03. code/tools/verify_raster_metrics.py"
   ```

   The spatial checks require GDAL's Python bindings, NumPy and SciPy; the TOPSIS check requires NumPy and pandas.

3. To recalculate evaluation tables and figures in a **new** working directory, see [WORKFLOW.md](03.%20code/WORKFLOW.md). To rerun regionalisation, start from the original/processed data and method notebooks described there.
4. For Taibai, use the [corrected ARI tables](05.%20results/02.%20replication/ARI%20correction/README.md); the historical values are preserved.

## Status

All 180 benchmark configurations and 25 available Taibai configurations are archived. All 139 previously listed workflow prerequisite entries are present, including the 86 previously excluded by Git. Saved assignments, CHI, JCR, available ARI/V-measure and TOPSIS were independently checked; PCI agreed within 0.0002 points. The full fresh-kernel regionalisation/evaluation pipelines have **not** been executed in the audit environment.

Only synthetic 900 has verified synthetic reference partitions (k=6, 8, 10); Mount Kenya and Chaco have expert classifications. Taibai ARiSeL is unavailable, sparse SCSC is an adaptation, and recorded runtimes have different scopes. The original 8,100 and 14,400 shapefiles lack DBF attributes; the validated reconstructed GeoPackages are supplied. Do not invent missing references or rerun timings as though they were controlled benchmarks.

Source snapshot: GitHub main, commit `8350f579ee79bcf75fe9cd0f95ffce5ac64955ac` (19 December 2026), with documented corrections. Git history and issues are not part of this ZIP. Confirm the software copyright holder and third-party redistribution rights before publication; the licence template is not a blanket licence for source datasets.

## Sources

- De Oto, L., Khodadadzadeh, M., Izquierdo-Verdiguier, E., & Zurita-Milla, R. (2026). [Benchmarking methods for identifying phenological regions](https://doi.org/10.1016/j.geomat.2026.100113).
- [Original DANS replication package](https://doi.org/10.17026/PT/Y1ZQAZ).
- [NASA MODIS MOD13Q1.061](https://doi.org/10.5067/MODIS/MOD13Q1.061).
- [Yao et al. (2020), Taibai vegetation map](https://doi.org/10.1007/s11442-020-1727-6).
