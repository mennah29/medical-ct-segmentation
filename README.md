# Medical CT Segmentation

An exploratory notebook project for comparing TotalSegmentator masks with the reference segmentation files provided for one CT case, then inspecting the results in an interactive 3D viewer.

## What it does

The main notebook, [medical_CT_Segmentation.ipynb](https://github.com/mennah29/medical-ct-segmentation/blob/main/medical_CT_Segmentation.ipynb), runs TotalSegmentator on a CT scan, compares available heart, lung-lobe, and vertebra masks against files under the case's `segmentations` directory, calculates Dice, intersection over union (IoU), and volumetric similarity, and builds a Dash viewer with colored 3D meshes and opacity controls.

This repository contains notebook-based analysis and visualization. It does not train a segmentation model, and its reported metrics are from a single case rather than a clinical or multi-patient evaluation.

## Workflow

1. Download and extract the CT sample expected by the notebook under `/content/s0011/`.
2. Run TotalSegmentator on `/content/s0011/ct.nii.gz` to create predicted masks under `/content/s0011_seg/`.
3. Compare matching prediction and reference mask files.
4. Calculate overlap and volume metrics for each label.
5. Build 3D surfaces with marching cubes and display them in a Dash interface.

The notebook contains the current Colab setup cells, including dataset download and package installation. Open it in Google Colab and run the cells in order. The code expects both prediction and reference NIfTI files to be available and checks their array shapes before calculating metrics.

## Reported results

The committed lung metrics CSV reports five lung-lobe labels, with Dice scores from 0.9859 to 0.9963. The heart metrics CSV reports Dice 0.9724, IoU 0.9462, and volumetric similarity 0.9981. These are the notebook's saved results for this case; they should not be interpreted as general model performance.

The committed vertebrae metrics CSV contains values such as 36526 in the Dice and IoU columns, which are outside the valid 0–1 range. Those vertebrae results are not reported here as valid metrics and should be recomputed before use.

## Repository contents

- `medical_CT_Segmentation.ipynb` — notebook covering heart, lung, and vertebra analysis and visualization.
- `Medical_CT_Segmentation.ipynb` and `Untitled7.ipynb` — earlier notebook variants focused on lung and vertebra workflows.
- `lung_segmentation_metrics.csv` — saved per-lobe metrics.
- `Evaluation Metrics_heart__Dice Score_ 0.9724_IoU_... - Evaluation Metrics_heart__Dice Score_ 0.9724_IoU_....csv` — saved heart metrics.
- `Calculated Metrics for Vertebrae Segmentations_....csv` — saved vertebra metrics; currently contains invalid out-of-range entries.

## Limitations

- The analysis uses one CT case and depends on the reference masks packaged with the external sample.
- The notebook checks array shape but does not establish that prediction and reference images have matching physical orientation, spacing, or affine metadata before calculating overlap.
- The saved vertebrae metrics need correction before they can support conclusions.
- This is an educational/research prototype, not a medical device or clinical decision tool.