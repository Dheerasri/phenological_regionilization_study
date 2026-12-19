# Repository structure

```text
.
├── README.md
├── FOLDER_STRUCTURE.md
├── LICENSE / LICENSE-DOCS.md
├── 01. project documentation/
│   ├── 02. data management/       # Software versions, data management
│   ├── 03. Replication/          # Taibai submission review
│   └── 04. repository audit/     # Checksums, validation and change inventories
├── 02. data/
│   ├── 01. original data/
│   │   ├── replication package/ # Original DANS inputs, code, references
│   │   └── Taibai/              # MODIS time series and study boundary
│   ├── 03. intermediate data/   # ESLIC, SCSC, SKM, Taibai transformations
│   ├── 04. processed data/      # Aligned input GeoPackages, Taibai features
│   └── 05. meta data/           # Derived metadata and provenance
├── 03. code/
│   ├── 03. regionalisation/     # Six method workflows, archived attempts
│   ├── 04. evaluation/
│   │   ├── reproduction/       # Six dataset evaluation workflows
│   │   └── replication/        # Taibai Metrics, Topsis and Maps
│   ├── 05. Environment setup/
│   ├── tools/                  # Staging, batch evaluation, verification
│   └── WORKFLOW.md
├── 04. analysis/                # Research interpretation
├── 05. results/
│   ├── 01. reproduction/
│   │   ├── regionalisation/    # Method-specific tables and spatial outputs
│   │   ├── figures and maps/   # Method-specific comparison figures
│   │   └── evaluation/        # Six datasets, each with tables, figures, rasters
│   │       ├── synthetic_900/
│   │       ├── synthetic_3600/
│   │       ├── synthetic_8100/
│   │       ├── synthetic_14400/
│   │       ├── mount_kenya/
│   │       └── chaco/
│   └── 02. replication/       # Taibai method outputs, metrics and maps
│       ├── comparative analysis - topsis and spearman/
│       └── ARI correction/    # Corrected ARI and affected TOPSIS tables
├── 06. publication/             # Report template
└── 07. references/              # References
```

The tree is intentionally summarised. Exact source-to-revised paths, byte sizes and SHA-256 hashes are in the [audit directory](01.%20project%20documentation/04.%20repository%20audit/). Read curated notebooks first; `development/` and `Archive/` preserve earlier attempts. Original inputs remain distinct from processed data and published results.
