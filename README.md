# Medical CT Segmentation

An exploratory workflow for generating and reviewing 3D medical-image segmentations with TotalSegmentator.

## Overview

The primary notebook runs TotalSegmentator on a CT scan, compares the predicted masks with the corresponding segmentation files available for the sample, calculates overlap metrics, and displays the results in an interactive 3D viewer.

The analysis covers lung lobes, vertebrae, and heart structures. It uses one CT case and is intended for learning and visualization; it is not a multi-patient benchmark, a trained model, or a clinical tool.

## Workflow

1. Download and extract the CT sample in the notebook environment.
2. Generate segmentation masks with TotalSegmentator.
3. Match predicted masks with the corresponding files in the sample's `segmentations` folder.
4. Calculate Dice, intersection over union (IoU), and volumetric similarity.
5. Extract 3D surfaces with marching cubes and inspect them in a Dash viewer with per-label opacity controls.

## Run the notebook

The workflow is provided as a Google Colab notebook rather than a standalone application.

1. Open [`medical_CT_Segmentation.ipynb`](https://colab.research.google.com/github/mennah29/medical-ct-segmentation/blob/main/medical_CT_Segmentation.ipynb).
2. Select a Colab runtime and run the notebook cells in order.
3. Allow the notebook to download and extract its sample data. The notebook expects the CT at `/content/s0011/ct.nii.gz` and reference masks under `/content/s0011/segmentations/`.
4. Wait for TotalSegmentator inference, metric calculation, and the inline Dash visualization to finish.

The notebook includes its package-installation and data-download cells. Runtime and hardware requirements depend on the selected Colab environment and TotalSegmentator.

## Saved results

The repository includes saved metrics for this sample case:

| Structure | Dice | IoU | Volumetric similarity |
| --- | ---: | ---: | ---: |
| Lung lobes (five labels; range) | 0.9859–0.9963 | 0.9722–0.9926 | 0.9936–0.9994 |
| Heart | 0.9724 | 0.9462 | 0.9981 |

Sources: [lung metrics](./lung_segmentation_metrics.csv) and [heart metrics](https://github.com/mennah29/medical-ct-segmentation/blob/main/Evaluation%20Metrics_heart__Dice%20Score_%200.9724_IoU_...%20-%20Evaluation%20Metrics_heart__Dice%20Score_%200.9724_IoU_....csv).

These values are the notebook's saved outputs for one case. They should not be interpreted as expected performance across patients or scanners.

## Repository contents

- [`medical_CT_Segmentation.ipynb`](./medical_CT_Segmentation.ipynb) — primary notebook covering heart, lung, and vertebra analysis.
- [`Medical_CT_Segmentation.ipynb`](./Medical_CT_Segmentation.ipynb) and [`Untitled7.ipynb`](./Untitled7.ipynb) — earlier lung and vertebra notebook variants.
- `Copy_of_Untitled17.ipynb` and `segmentation_monai.ipynb` — additional notebook exports.
- [`lung_segmentation_metrics.csv`](./lung_segmentation_metrics.csv) — saved per-lobe metrics.
- [Heart metrics CSV](https://github.com/mennah29/medical-ct-segmentation/blob/main/Evaluation%20Metrics_heart__Dice%20Score_%200.9724_IoU_...%20-%20Evaluation%20Metrics_heart__Dice%20Score_%200.9724_IoU_....csv) — saved heart metrics.
- `Calculated Metrics for Vertebrae Segmentations_....csv` — saved vertebra metrics; see the data-quality note below.

## Data quality and limitations

- The vertebra metrics CSV contains values such as `36526` in metric columns that should be between 0 and 1. Those results are invalid and are not reported above; recompute them before citing or using them.
- The notebook checks that prediction and reference arrays have matching shapes, but does not verify matching image orientation, voxel spacing, or affine transforms before calculating overlap.
- Results come from a single sample case and depend on the provided segmentation files.
- This project is for educational and research exploration only. It is not intended for diagnosis, treatment, or clinical decision-making.
