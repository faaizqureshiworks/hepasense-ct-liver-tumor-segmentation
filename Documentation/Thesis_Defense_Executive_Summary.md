# HepaSense Thesis Defense Executive Summary

## Verified results for presentation

**Project:** HepaSense: Explainable and Edge-Efficient Liver Tumor Segmentation Application  
**Model:** nnU-Net v2 2D, fold 0  
**Evaluation cohort:** 13 held-out volumes, including 11 tumor-bearing and 2 healthy volumes  
**Status:** Research prototype only. Do not use for clinical diagnosis or treatment decisions.

| Metric | Verified result | Defense wording |
| --- | ---: | --- |
| Liver Dice | **0.9388 ± 0.0547** | The model localized the liver reliably in this held-out cohort. |
| Liver IoU | **0.8892 ± 0.0866** | Liver overlap remained high across cases. |
| Tumor Dice, all tumor-bearing volumes | **0.5766 ± 0.3076** | Tumor performance varied substantially, especially for tiny lesions. |
| Tumor Dice median | **0.7118** | Several moderate-to-large lesions had useful overlap. |
| Tumor IoU | **0.4622 ± 0.2671** | Tumor-boundary agreement remained variable. |
| Slice-level tumor Dice | **0.7652** | This pooled active-slice metric is separate from per-volume Dice. |
| Healthy-case finding | **57 false-positive tumor voxels across two volumes** | Specificity is near-perfect at voxel level, but false positives were not zero. |
| Tumor-volume R² | **0.1026** | Tumor-volume estimates showed weak association with ground truth. |
| Bland-Altman bias | **+9.38 mL** | Wide agreement limits require caution for individual volume estimates. |
| Forward-pass benchmark | **9.22 ms per slice; 108.5 FPS** | This is a GPU model-forward benchmark, not end-to-end clinical latency. |

## Required explanation of tumor metrics

- **0.5766 ± 0.3076** is the primary per-case tumor Dice across all 11 tumor-bearing volumes.
- **0.7044** is a secondary sensitivity result after excluding micro-lesion cases volume-0043 and volume-0054.
- **0.7652** is a pooled slice-level result on tumor-active slices. Do not compare it directly with per-case Dice.

## Recommended spoken conclusion

“HepaSense achieved strong liver segmentation and useful tumor overlap for several moderate-to-large lesions. The model remains less reliable for tiny, low-contrast, or diffuse lesions. We present it as an explainable research prototype, not as a clinical decision system.”

## Claims to avoid

- Do not call 0.7044 the all-case tumor Dice.
- Do not say healthy volumes had zero false positives.
- Do not call R² = 0.1026 near-perfect correlation.
- Do not call the tumor-volume bias clinically negligible without discussing wide agreement limits.
- Do not describe latency as end-to-end clinical performance.

## Release figures

Use the current Figure 2 and Figure 4 in `Figures/`. These are the corrected release versions.
