# Multi-omic Analysis of Therapeutic Response in Colorectal Cancer

Analysis code from my MSc research project, *Integrative Spatial Omics in Colorectal Cancer*, carried out in the lab of Prof. Jochen Prehn at the Royal College of Surgeons in Ireland, as part of the MSc Technologies and Analytics in Precision Medicine.

## Overview

This project integrated bulk transcriptomics and spatial proteomics (CellDIVE) to study relapse and chemotherapy response in colorectal cancer.

- Linked spatial proteomic metaclusters to disease-free survival using random survival forests
- Related prognostic metaclusters to PROGENy pathway activity
- Identified a high-risk phenotype: immune cold, metabolically dysregulated and apoptosis-deficient

## Methods

- **Spatial proteomics:** CellDIVE multiplexed immunofluorescence on tissue microarrays, summarised as cell-phenotype metacluster abundances and compartment-level marker expression
- **Survival modelling:** LASSO Cox and random survival forests (randomForestSRC) for prognostic risk stratification
- **Transcriptomics:** differential expression with limma, gene set enrichment (fgsea), pathway activity (PROGENy) and cell-type deconvolution (xCell2)
- **Integration:** correlation of metaclusters with pathway activity across cohorts, protein differential abundance by cell compartment, RNA and protein concordance, and STRING protein interaction networks

## Repository structure

```
.
├── proteomics/        # Survival modelling, risk groups and cell-type-specific protein abundance
├── Transcriptomics/   # limma, GSEA, PROGENy and xCell analyses by cohort; metacluster-pathway correlations
├── Integrated/        # Multi-omic integration: protein and RNA discordance, CMS-stratified analyses, STRING networks
└── spatial/           # Early exploratory survival analysis on CellDIVE features
```

Most folders follow a `*_helpers.R` (functions) and `run_*.R` (analysis entry point) pattern.

## Tools

R · Bioconductor · randomForestSRC · survival · survminer · glmnet · limma · fgsea · PROGENy · xCell2 · STRINGdb · tidyverse · ggplot2 · Bash

## Data availability

Patient data were used under research ethics approval and are not included in this repository. The code is shared to show the analysis approach and will not run without access to the original data.

## Contact

Alanna Doherty · [dohertya7551.github.io](https://dohertya7551.github.io)
