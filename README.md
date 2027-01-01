# PRC-Net

**Phenology-enhanced, reliability-constrained and residual-calibrated crop yield prediction**

This repository documents PRC-Net, a research framework for multi-source crop yield prediction. It is intended to provide a clear record of the data sources and reproducibility resources as those materials are prepared.

## Overview

PRC-Net combines domain-informed phenological representation, adaptive source fusion and residual calibration. The framework uses vegetation-index trajectories, meteorological observations, soil-moisture measurements and static covariates.

- **PFE (Phenological Feature Enhancement):** derives explicit descriptors from NDVI and FPAR trajectories.
- **PCSTA (Phenology-Consistent Selective Temporal Attention):** learns stage-level representations from phenology-compatible sequences.
- **RESCAF (Reliability-Constrained Source Cross-Attention Fusion):** aggregates heterogeneous inputs using sample-wise reliability proxies.
- **PRN (Progressive Residual Calibration Network):** uses validation-guided auxiliary predictions to calibrate residual errors.

## Dataset

The study uses the publicly available **CY-Bench (Crop Yield Benchmark)**, focused on subnational maize and wheat yield prediction.

| Resource | Link |
| --- | --- |
| Official dataset archive | [Zenodo](https://doi.org/10.5281/zenodo.11502142) |
| Benchmark documentation | [CY-Bench website](https://cybench.agml.org/) |
| Upstream code and data preparation | [WUR-AI/AgML-CY-Bench](https://github.com/WUR-AI/AgML-CY-Bench) |
| Dataset description | [Earth System Science Data](https://doi.org/10.5194/essd-18-3997-2026) |

See [data/README.md](data/README.md) for data provenance and reproducibility notes.

## Reproducibility status

The dataset is publicly accessible through its official archive. This repository currently provides documentation and references. The research implementation, final experimental configurations, processed data and result files have not yet been deposited here.

The intended release will document the exact dataset version, preprocessing, observation cutoff, chronological train/validation/test splits, random seeds, dependencies and executable training/evaluation instructions. No experimental results or implementation files are included in this initial documentation release.

## Data rights and citation

CY-Bench is a third-party dataset. Follow the upstream dataset license and attribution requirements. Please cite its original dataset record and description when using it.
