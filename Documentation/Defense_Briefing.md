# HepaSense Defense Briefing

## Opening statement

HepaSense uses a 2D nnU-Net v2 model to segment liver and tumor regions in CT slices. We evaluated the retained best checkpoint on 13 held-out patient volumes. The project demonstrates reliable liver localization and mixed tumor performance, with visible failure modes in small and difficult lesions.

## Numbers to state exactly

| Question | Answer |
| --- | --- |
| How well did it segment liver? | Mean Dice 0.9388 ± 0.0547 over 13 held-out volumes. |
| How well did it segment tumors? | Mean per-case Dice 0.5766 ± 0.3076 over 11 tumor-bearing volumes. |
| Why does another tumor number say 0.7652? | It pools pixels over tumor-active slices. It is a different metric. |
| Why does 0.7044 appear? | It excludes two micro-lesion cases and is a sensitivity analysis. |
| Did it make false positives in healthy scans? | Yes, 57 tumor voxels across two healthy volumes. |
| Can it estimate tumor volume accurately? | No. R² was 0.1026 and agreement limits were wide. |
| Is it clinically deployable? | No. It is a research prototype without external validation. |

## Demonstration flow

1. Start with CT liver and tumor segmentation.
2. Show Figure 1: stable liver performance and variable tumor performance.
3. Show Figure 4: qualitative successes and the corrected healthy-case note.
4. Show Figure 6 as a qualitative explanation, not proof of reasoning.
5. Show Figure 2 as a tumor-volume limitation.
6. End with limitations and next steps from the final report.

## Prepared responses

**Why use patient-volume separation?** It prevents slices from a held-out patient entering the development data.

**Why were small lesions difficult?** They occupy few pixels, so class imbalance and boundary error have a large effect on overlap.

**What comes next?** Preserve physical CT geometry, lock the metric protocol, measure lesion-level sensitivity by size, and test a frozen model on external data.
