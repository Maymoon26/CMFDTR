# CMFDTR

Copy-Move Forgery Detection Transformer for the RecodAI-LUC scientific image forgery detection competition.

This is my finalized Kaggle notebook package, presented here as a portfolio-style project rather than an official competition submission. The performance shown in the training curves is from my own run, and it was achieved after the competition had already concluded, so it should be viewed as a post-competition benchmark rather than an official leaderboard submission. The best validation score reached **0.5922 F1 at epoch 186**.

Competition link: [RecodAI-LUC Scientific Image Forgery Detection](https://www.kaggle.com/competitions/recodai-luc-scientific-image-forgery-detection)

## Results Snapshot

The two figures below summarize the training run and representative mask outputs.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="training_history.png" alt="Training and validation history" />
    </td>
    <td width="50%" align="center">
      <img src="predictions_visualization.png" alt="Prediction visualizations" />
    </td>
  </tr>
</table>

## What This Project Does

CMFDTR detects copy-move forgeries and localizes forged regions in scientific imagery. The model treats forgery detection as a dense prediction problem and uses a Transformer backbone to preserve global context instead of relying on a purely CNN-based encoder.

## Research Basis

This architecture is based on the paper *Image Copy-Move Forgery Detection and Localization Method Based on Sequence-to-Sequence Transformer Structure* by Gang Hao, Peng Liang, Ziyuan Li, Huimin Zhao, and Hong Zhang from Guangdong Polytechnic Normal University.

Paper details:

- Received: 29 April 2024
- Accepted: 23 December 2024
- Published: 06 March 2025

The paper argues that DCNN-based CMFD methods can lose critical spatial detail as feature maps become smaller, and proposes a Transformer encoder-decoder design to preserve long-range context while improving detection and localization accuracy.

## Why It Works

1. Global Transformer Encoder
   - Extracts multi-depth features from a ViT backbone.
   - Preserves long-range context that helps distinguish true structure from duplicated content.

2. Feature Matching Module
   - Applies channel attention through global average pooling and 1D convolution.
   - Suppresses background noise before feature fusion.

3. Top-Down Decoder
   - Projects all feature maps to a shared channel dimension.
   - Fuses deep semantic context with shallower detail features.

4. Multi-Scale Prediction Heads
   - Produces four masks at different decoder stages.
   - Trains all outputs with a weighted loss, emphasizing the deepest prediction.

## Key Result

- Best validation F1: **0.5922**
- Best epoch: **186**
- Learning curves and qualitative outputs are shown at the top of this page

## Notebook

- Finalized training notebook: `fork-of-cmfd-main-submission-for-training.ipynb`

## Technical Stack

- PyTorch
- timm
- Albumentations
- OpenCV
- NumPy / Pandas
- Matplotlib

## Requirements

Install the dependencies listed in this folder's `requirements.txt` file.

## Dataset Layout

The notebook expects a dataset structure similar to the following:

- `data/train_images/authentic/`
- `data/train_images/forged/`
- `data/train_masks/`
- `data/test_images/`
- `data/sample_submission.csv`

## Reproducibility Notes

- This folder is intended to be uploaded as a compact project showcase.
- It includes the finalized notebook, the two result images, and a local requirements file.
- Large training artifacts and raw datasets should remain out of the public repository.

## Contents

- `fork-of-cmfd-main-submission-for-training.ipynb` - finalized training notebook.
- `training_history.png` - training curves.
- `predictions_visualization.png` - example prediction outputs.
- `README.md` - project overview and usage notes.
- `.gitignore` - excludes local notebook and model artifacts.
- `requirements.txt` - Python dependencies for the notebook.
