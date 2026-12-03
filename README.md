# Pixels to Measurements – PCB Defect Segmentation

A computer vision project focused on detecting, segmenting, and measuring defects in Printed Circuit Boards (PCBs).

## Overview
Explored different approaches to PCB defect segmentation:
- U-Net from Scratch
- U-Net with Pretrained ResNet34 Encoder
- Classical Computer Vision using OpenCV
- Zero-shot Segmentation using SAM

Also explored connected component analysis for defect measurement.

## Dataset
[MeiweiPCB Dataset](https://github.com/youtang1993/MeiweiPCB)

- 926 matched image-mask pairs
- Image resolution: 220 × 220
- Train: 740 | Validation: 93 | Test: 93


*OpenCV and SAM were evaluated on validation data; U-Net models on test data.*

## Tech Stack
Python · PyTorch · OpenCV · NumPy · Pandas · Matplotlib

## Acknowledgements
- [MeiweiPCB Dataset](https://github.com/youtang1993/MeiweiPCB)
- [U-Net](https://arxiv.org/abs/1505.04597)
- [Segment Anything Model](https://github.com/facebookresearch/segment-anything)
- 
## Result
- [Detailed Report](https://drive.google.com/file/d/1MHKeZzQzb7rznoMtSxC2MkOwOCI_eyH-/view?usp=drive_link)

**Epoch Zero 2026 – Computer Vision Track**
