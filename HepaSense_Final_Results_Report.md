# HepaSense: Final Experimental Results Report

## Explainable 2D nnU-Net Segmentation of Liver and Liver Tumors in CT

**Project:** HepaSense: Explainable and Edge-Efficient Liver Tumor Segmentation Application  
**Team:** Ramsha Basheer, Faaiz Ali Qureshi, Bisma Ansari  
**Evaluated model:** nnU-Net v2, 2D configuration, fold 0  
**Use:** Academic research and defense only. This prototype must not guide clinical diagnosis or treatment.

## Executive summary

HepaSense segments background, liver, and tumor in axial CT data. The available checkpoints, training log, predictions, notebooks, figures, and per-case table support the artifact-based results below.

On 13 held-out patient volumes, the model achieved strong liver localization: mean liver Dice **0.9388 ± 0.0547** and liver IoU **0.8892 ± 0.0866**. Tumor segmentation varied sharply by lesion size and appearance. Across all 11 tumor-bearing volumes, mean per-case tumor Dice was **0.5766 ± 0.3076**, with median **0.7118**. Two difficult micro-lesion cases drove the mean down: volume-0043 scored 0.0030 and volume-0054 scored 0.0000.

The package also reports slice-level tumor Dice **0.7652** on tumor-active slices. This pooled pixel-level value is not interchangeable with the unweighted per-volume Dice. The prior 0.7044 tumor-Dice value arises only after excluding the two micro-lesion cases and must be labelled as a secondary subset analysis.

The two healthy volumes contained 57 predicted tumor voxels in total. Their voxel-level specificity rounds to 100%, but they were not literally zero-false-positive predictions. Volumetric tumor-burden estimation was weak: **R² = 0.1026**, mean bias **+9.38 mL**, and limits of agreement of about **−84.62 to +103.38 mL**. The evidence supports a research prototype with good liver localization and mixed tumor performance, not a clinically validated diagnostic or tumor-volume system.

## 1. Evidence reviewed

| Location | Contents | Role |
| --- | --- | --- |
| `Notebooks/HepaSense_Unified_Pipeline.ipynb` | Conversion, training, inference, evaluation, XAI | Intended experiment workflow |
| `Notebooks/HepaSense_Results_Generator.ipynb` | Metrics, figures, volumetry, timing | Exported-results workflow |
| `HepaSense_Results/checkpoints/` | Checkpoints, plans, debug metadata | Model and training configuration |
| `HepaSense_Results/logs/training_log_169epochs.txt` | Epoch log | Training evidence |
| `HepaSense_Results/predictions/` | 13 NIfTI predictions | Held-out test outputs |
| `Tables/Table_1_Per_Patient_Metrics.csv` | Case-level metrics | Primary source for reported scores |
| `Figures/` | Seven publication figures | Qualitative review |

This directory does not include source CT/PNG files, source masks, preprocessing cache, or a locked Kaggle environment. A reviewer can inspect exported artifacts but cannot fully reproduce training from this package alone.

## 2. Dataset preparation and split

The pipeline groups PNG CT slices and their liver/tumor masks by patient-volume identifier. It creates a three-class map: background = 0, liver = 1, tumor = 2. Tumor overwrites liver where masks overlap. Images are converted to NIfTI after grayscale normalization to [0, 1].

The notebook records this volume-level outer split with random seed 32:

| Partition | Volumes | Slices |
| --- | ---: | ---: |
| Training | 105 | 47,088 |
| Outer validation | 13 | 5,768 |
| Held-out test | 13 | 5,832 |
| Total | 131 | 58,688 |

The 105 training and 13 outer-validation volumes were both written to nnU-Net's `imagesTr` folder. Checkpoint metadata records `numTraining = 118` and fold 0. nnU-Net therefore used its own internal fold split within 118 volumes. Future documentation should call this an **outer 118/13 development-test split with fold-0 internal validation**, rather than treating 105/13 as the actual training-validation split.

The conversion assigns an identity affine with 1 mm isotropic spacing. Physical-volume statements require confirmation that this spacing matches the source dataset's real geometry.

## 3. Model and optimization

| Component | Verified setting |
| --- | --- |
| Network | nnU-Net v2 `PlainConvUNet`, 2D |
| Classes | Background, liver, tumor |
| Patch and batch size | 256 × 224; 57 |
| Network depth | Six stages, 32/64/128/256/512/512 features |
| Normalization and activation | InstanceNorm2d; LeakyReLU |
| Loss | Deep-supervised Soft Dice plus robust cross-entropy |
| Optimizer | SGD with Nesterov momentum 0.99 |
| Schedule | Polynomial learning-rate decay |
| Augmentation | Rotation, scaling, noise, blur, brightness/contrast, low-resolution simulation, gamma, mirroring |

The training notebook planned 250 epochs. The retained log supports 169 completed epochs. At epoch 168, the internal validation pseudo-Dice was 0.9485 for liver and 0.6881 for tumor; these values are not held-out test scores. The final retained training loss was −0.9421.

`checkpoint_best.pth` and `checkpoint_final.pth` have identical hashes and file sizes. The restoration notebook copies the best checkpoint to the final-checkpoint filename. This report therefore evaluates the best-checkpoint artifact, not a separately retained final-epoch model.

## 4. Test protocol and metric definitions

The folder contains predictions for 13 held-out volumes: 0003, 0009, 0019, 0043, 0054, 0062, 0071, 0088, 0089, 0101, 0106, 0124, and 0128. Tumor Dice and IoU exclude the two tumor-free volumes because an empty-ground-truth tumor Dice is undefined.

| Metric | Definition |
| --- | --- |
| Dice / DSC | `2TP / (2TP + FP + FN)` |
| IoU | `TP / (TP + FP + FN)` |
| Precision | `TP / (TP + FP)` |
| Recall | `TP / (TP + FN)` |
| Specificity | `TN / (TN + FP)` |
| Per-case score | Score for each volume, then an unweighted average |
| Slice-level Dice | Pooled counts across tumor-active slices |

## 5. Quantitative results

| Target and metric | Result | Meaning |
| --- | ---: | --- |
| Liver Dice, 13 volumes | **0.9388 ± 0.0547** | Strong whole-liver overlap |
| Liver IoU, 13 volumes | **0.8892 ± 0.0866** | Strong liver-mask overlap |
| Tumor Dice, 11 tumor-bearing volumes | **0.5766 ± 0.3076** | High variation by case |
| Tumor Dice median [IQR] | **0.7118 [0.3286, 0.7585]** | Two near-zero cases lower the mean |
| Tumor IoU, 11 tumor-bearing volumes | **0.4622 ± 0.2671** | Moderate, variable overlap |
| Tumor precision | **0.6425 ± 0.3488** | False-positive burden varies |
| Tumor recall | **0.5593 ± 0.2849** | Small/diffuse lesions often missed in part |
| Slice-level tumor Dice | **0.7652** | Separate active-slice metric |

The all-case 0.5766 tumor Dice is the primary tumor result. The 0.7044 value excludes volume-0043 and volume-0054, so it belongs only in a clearly labelled sensitivity analysis.

### Per-case results

| Case | Status | Liver DSC | Tumor DSC | Tumor IoU | Precision | Recall | Interpretation |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 0003 | Tumor | 0.9706 | 0.7118 | 0.5526 | 0.9111 | 0.5840 | High precision, incomplete extent |
| 0009 | Tumor | 0.9669 | 0.8336 | 0.7147 | 0.7644 | 0.9166 | Strong multi-focal coverage |
| 0019 | Tumor | 0.9604 | 0.5467 | 0.3762 | 0.4318 | 0.7450 | Over-segmentation risk |
| 0043 | Tumor | 0.7638 | 0.0030 | 0.0015 | 0.0015 | 0.1398 | 1,831 GT vs 167,798 predicted tumor voxels |
| 0054 | Tumor | 0.9637 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | Tiny lesion missed |
| 0062 | Tumor | 0.9575 | 0.3286 | 0.1966 | 0.4495 | 0.2590 | Low-contrast/diffuse case |
| 0071 | Tumor | 0.9351 | 0.7119 | 0.5527 | 0.9811 | 0.5586 | High precision, lower recall |
| 0088 | Tumor | 0.9513 | 0.7585 | 0.6109 | 0.8871 | 0.6624 | Good overlap |
| 0089 | Healthy | 0.8904 | N/A | N/A | N/A | N/A | 55 false-positive tumor voxels |
| 0101 | Tumor | 0.9677 | 0.8117 | 0.6831 | 0.8749 | 0.7571 | Strong tumor overlap |
| 0106 | Healthy | 0.9653 | N/A | N/A | N/A | N/A | 2 false-positive tumor voxels |
| 0124 | Tumor | 0.9703 | 0.8856 | 0.7947 | 0.9167 | 0.8565 | Best tumor case |
| 0128 | Tumor | 0.9419 | 0.7510 | 0.6013 | 0.8488 | 0.6734 | Good large-lesion overlap |

The correct healthy-case conclusion is: **very high voxel-level specificity with 57 false-positive tumor voxels across two healthy volumes.** Do not claim zero false positives without a defined prospective case-level threshold.

## 6. Tumor-volume analysis

The results notebook converts tumor voxel counts to mL using a fixed 0.00096 mL voxel-volume assumption.

| Quantity | Result |
| --- | ---: |
| R² | 0.1026 |
| Mean predicted-minus-ground-truth bias | +9.38 mL |
| Lower agreement limit | −84.62 mL |
| Upper agreement limit | +103.38 mL |

R² = 0.1026 indicates weak linear association. The limits of agreement show large case-level errors. The `p < 0.001` annotation in Figure 2 is unsupported by the stated R² under a standard 11-case Pearson regression and should be removed unless recalculated and documented. Do not describe tumor-volume prediction as clinically accurate.

## 7. Figures and XAI

Figure 1 correctly shows tight liver scores alongside a broad tumor distribution with two near-zero cases. Figure 2 should frame volumetry as a limitation. Figures 3 to 5 provide useful axial-depth, case-grid, and lesion-progression views but do not replace the full metric table.

The XAI workflow produces softmax tumor probabilities, Grad-CAM from the deepest encoder stage, and Integrated Gradients with a zero baseline. These are qualitative review aids. They do not validate clinical reasoning. The XAI code directly normalizes a displayed single slice, while nnU-Net normally applies configured preprocessing; future work should generate explanations through the same inference preprocessing path and test attribution stability.

## 8. Edge-efficiency measurement

| Measure | Reported value |
| --- | ---: |
| Mean model-forward latency | 9.22 ms per 256 × 256 slice |
| Throughput | 108.5 frames/s |
| Parameters | 20.62 million |
| Checkpoint size | 157.5 MB |

These figures measure GPU forward passes after warm-up. They exclude loading, preprocessing, transfer, volume assembly, quality control, and visualization. Present them as GPU model-forward benchmarks, not clinical end-to-end latency.

## 9. Strengths and limitations

**Strengths:** patient-volume separation for the outer test set; strong liver segmentation; retained predictions, metrics, logs, metadata, and visual outputs; explicit research-only XAI disclaimer.

**Limitations:** small 13-volume test cohort; no external validation; source data and environment absent; physical spacing assumed; outer-validation description differs from nnU-Net fold validation; 169 epochs rather than the planned 250; duplicate best/final checkpoint; no lesion-level detection analysis; qualitative XAI only.

## 10. Recommended next steps

1. Preserve verified source CT geometry and recompute volume results.
2. Lock the evaluation protocol: empty-mask handling, aggregation, confidence intervals, lesion-level endpoints, and thresholds.
3. Report 0.5766 as the primary all-case tumor Dice; retain 0.7044 only as a labelled subset analysis.
4. Save separate best and final checkpoints, with selected epoch and validation criterion.
5. Add a reproducibility manifest: package versions, GPU, commands, seeds, source dataset, and hashes.
6. Evaluate lesion-level sensitivity by size and false-positive lesions per scan.
7. Validate a locked model on an independent cohort or benchmark server before literature or clinical comparisons.

## Conclusion

HepaSense provides strong liver localization and useful tumor segmentation in several moderate-to-large lesion cases. It struggles with tiny lesions, low-contrast regions, and occasional severe false-positive segmentation. The project is suitable as a transparent academic research prototype. The evidence does not establish clinical readiness, accurate tumor-volume estimation, or uniformly reliable tumor segmentation.

## Appendix: project artifacts

- [Per-patient metrics](Tables/Table_1_Per_Patient_Metrics.csv)
- [Defense summary](Documentation/Thesis_Defense_Executive_Summary.md)
- [Unified pipeline](Notebooks/HepaSense_Unified_Pipeline.ipynb)
- [Results generator](Notebooks/HepaSense_Results_Generator.ipynb)
- [Training log](HepaSense_Results/logs/training_log_169epochs.txt)
- [Checkpoint metadata](HepaSense_Results/checkpoints/debug.json)
- [Publication figures](Figures/)
