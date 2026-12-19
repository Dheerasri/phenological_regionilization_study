# Taibai submission review

Review date 17 December 2026

## What is ready

- Taibai data, 24 monthly features, reference, method outputs and metrics are organised in the replication package.
- SKATER, REDCAP, ESLIC and SKM have saved results. Sparse SCSC has separate labels and metrics. The original full-scale SCSC calculation failed.
- Seven map images and their export notebook are in Maps. TOPSIS outputs and the executed combined notebook are in TOPSIS.
- The daily report, data management plan, software record and AI-use log are available. Review them for accuracy and personal contributions.

## Limitations

- ARISEL was still running at the last check. One timing of 36,035.21 seconds was displayed, but no complete result GeoPackage or ARISEL metrics were saved. It is excluded from current rankings. Preserve the running notebook and incomplete-run record.
- Sparse SCSC is an adaptation. It matched the original on a 500-pixel test, but full-scale equivalence is unverified and k-means warnings occurred.
- SKM times include GeoDa display and observation overhead. ESLIC time combines separate runs. The UI-time ranking is exploratory and does not establish a fair algorithm-only comparison.
- ESLIC covers 47,038 of 47,373 pixels. The common labeled overlap is 47,037. CHI and JCR use common pixels in the combined comparison, ARI uses reference overlap, and PCI and V-measure use their recorded raster coverage. V-measure is rounded.


