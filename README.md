# HepaSense Release Package

## Purpose

This package contains final academic-results deliverables for HepaSense, a research prototype for 2D CT liver and tumor segmentation. It is not a clinical product and must not support diagnostic or treatment decisions.

## Start here

1. Read [the final report](HepaSense_Final_Results_Report.md).
2. Use [the defense summary](Documentation/Thesis_Defense_Executive_Summary.md) and [briefing](Documentation/Defense_Briefing.md).
3. Review [the per-patient table](Tables/Table_1_Per_Patient_Metrics.csv) before quoting metrics.

## Folder guide

| Folder or file | Contents |
| --- | --- |
| `HepaSense_Final_Results_Report.md` | Final verified academic report |
| `Documentation/` | Defense summary and speaking guide |
| `Figures/` | Release-ready figures |
| `Tables/` | Per-patient metric table |
| `Notebooks/` | Original pipeline and results-generation notebooks |
| `HepaSense_Results/` | Checkpoints, predictions, logs, and visualizations |

## Approved headline metrics

- Liver Dice: **0.9388 ± 0.0547** across 13 held-out volumes.
- Tumor Dice: **0.5766 ± 0.3076** across all 11 tumor-bearing held-out volumes.
- Slice-level tumor Dice: **0.7652**, a separate pooled active-slice metric.
- Healthy volumes: **57 false-positive tumor voxels** across two volumes.
- Tumor-volume R²: **0.1026**. Treat volumetry as exploratory.

## Reproducibility scope

The package includes exported model artifacts and outputs but omits original CT/PNG data, masks, preprocessing cache, and a pinned runtime environment. It cannot reproduce model training without those inputs.

## Release rule

Only send figures in `Figures/`. Do not describe the project as clinically validated.
