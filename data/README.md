# Data provenance and access

PRC-Net uses CY-Bench, a public research dataset for crop yield forecasting. This directory currently contains documentation only; it does not redistribute the dataset or claim to contain PRC-Net's processed experimental records.

## Access

1. Open the [official CY-Bench dataset archive](https://doi.org/10.5281/zenodo.11502142).
2. Consult the [official benchmark documentation](https://cybench.agml.org/) and [upstream repository](https://github.com/WUR-AI/AgML-CY-Bench) for download, data cards, and format instructions.
3. Retain the exact release identifier and applicable license with the local dataset.

## Reproducibility record

The project-specific release should include:

- Exact CY-Bench dataset version, crop/country subsets and administrative-unit identifiers.
- Chronological harvest-year split manifests.
- Observation availability cutoff within each season, including the actual forecast lead time if applicable.
- Feature extraction and source completeness definitions, including how time-series aggregation and missing-value treatment are applied.
- Dataset checksums, preprocessing commands, and configuration files corresponding to the actual reported experiments.

The original dataset is licensed by its creators; see the [official dataset description](https://doi.org/10.5194/essd-18-3997-2026) for terms and source documentation.
