# Taibai replication — results and limitations

## Scope

This is a geographic transfer of the De Oto et al. phenological regionalization workflow to Taibai. It uses 24 monthly NDVI/EVI climatology features for 2015–2024. The reference is a digitised vegetation-belt map with eight classes. Vegetation belts provide an imperfect comparison for phenological regions.

The prepared dataset contains 47,373 pixels. One pixel has no reference belt. ESLIC covers 47,038 pixels after mapping projected supercells back to the original grid. The common reference overlap contains 47,037 pixels.

## Results

The following values use common pixels for CHI and JCR and common labeled pixels for ARI. PCI uses each method's native raster and V-measure uses method/reference overlap. V-measure is rounded to two decimals.

| Method, 10 regions | CHI | JCR | ARI | Mean PCI | V-measure |
|---|---:|---:|---:|---:|---:|
| SKATER | 4931.35 | 0.973268 | 0.100737 | 98.373170 | 0.22 |
| REDCAP | 8017.45 | 0.924834 | 0.159468 | 98.453303 | 0.29 |
| ESLIC | 6299.76 | 0.959358 | 0.131560 | 98.358756 | 0.29 |
| SKM | 9450.63 | 0.940655 | 0.122687 | 98.609535 | 0.30 |
| SCSC, sparse exploratory | 1321.83 | 0.986304 | 0.044588 | 98.963365 | 0.16 |

CHI measures how well groups separate in feature space. JCR measures the share of neighboring links with matching labels. PCI describes how connected each class is across a raster. ARI and V-measure compare the regionalization with the vegetation reference. High spatial scores alone do not establish agreement with the reference.

SKM had the highest 10-region CHI among the available methods. REDCAP had the highest ARI. Sparse SCSC had the highest JCR and PCI in the table, with low CHI and ARI. These scores show the trade-off between spatial cohesion and feature separation. Inspect all region counts in the saved CSVs.

## Ranking

The benchmark TOPSIS weights are 0.125 each for CHI, JCR and PCI, 0.1875 each for ARI and V-measure, and 0.25 for runtime. Higher values are preferred for the five metrics and lower runtime is preferred. The available six-criterion ranking gives ESLIC 0.871532, REDCAP 0.248696 and SKATER 0.206588. ESLIC's 0.904 seconds combines a separate supercell timing and a SKATER timing. Runtime measurements are not fully comparable across executions.

GeoDa was rerun for SKM. Its observed interface wall times for 6–10 regions were 25.347, 28.604, 31.795, 46.858 and 46.535 seconds. These include map display and observation overhead. Sparse SCSC and ARISEL lack comparable complete timings and are excluded from the benchmark-timed ranking.

An additional UI-time sensitivity uses the 46.535-second SKM10 observation alongside earlier times. It ranks SKM 0.869591, ESLIC 0.856002, REDCAP 0.218332 and SKATER 0.207199. This mixed timing basis prevents a fair algorithm-only comparison. The table is saved separately in TOPSIS/Taibai_TOPSIS_UI_time_sensitivity.csv.

A separate sensitivity check drops runtime and renormalizes the five remaining benchmark weights. It ranks REDCAP 0.892122, SKM 0.791032, ESLIC 0.720110, SKATER 0.464182 and sparse SCSC 0.030196. The change in ranking shows how much the result depends on the criteria and alternatives. It is exploratory.

## Reproducibility and limitations

The benchmark settings were followed where feasible. SKM was run manually in GeoDa 1.22.0 using geometric centroid weight 0.5, Range Adjust, KMeans++ initialization, 150 reruns, 1,000 maximum iterations and seed 42. A reproducible timing comparison needs the same timing boundary and documented hardware.

Original full-scale SCSC failed at the dense eigensolver. A sparse adaptation was checked on 500 pixels and matched the original test labels up to relabeling, but full-scale equivalence remains unverified. Its k-means warnings must be retained. ARISEL was still running without a saved result at the last check. ESLIC's boundary coverage differs from the original grid. The main analysis preserves missing labels.

The available preregistration draft names Mount Kenya–Kilimanjaro and Chaco–Cerrado. Taibai is a separate transfer example. The planned H1 and H2 comparisons require the specified site pairs and all six methods, so these results cannot establish those hypotheses. The five-criterion ranking and sparse SCSC are exploratory. Confirm the applicable registered version before reporting deviations.

## Reflection notes

The work made the link between data preparation and evaluation clear. Matching pixel IDs, coordinate systems, raster grids and reference coverage was essential. Reusing notebook variables caused duplicate or overwritten outputs, so separate files and explicit coverage checks were useful. The software environment and runtime boundaries also affected reproducibility.

For open and reproducible research, the notebooks, input provenance, software versions, seeds, outputs and failed runs should be preserved together. Before sharing, verify the reference-map source and licences, record the exact software versions and keep the original and modified SCSC runs distinguishable. Researchers should review and personalize these notes for their own contributions.

ARISEL follow-up notebooks are prepared in Metrics. On 17 December the notebook was still busy, with only the first timing (36,035.21 seconds) displayed and no saved result in regionalization_methods. Its metrics and ranking remain unavailable. If it later finishes, verify the saved five label columns before running the metrics and refreshing TOPSIS. The current interpretation treats ARISEL as incomplete.
