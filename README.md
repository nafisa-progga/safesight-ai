
# Construction Site PPE Detection & Alert Evaluation

## Overview
A computer vision project for detecting personal protective
equipment (PPE) and evaluating potential safety violations
in construction-site images and videos.

## Technologies
- Python
- YOLO26
- OpenCV
- PyTorch
- Pandas
- Scikit-learn
- Label Studio (optional)

## Detection Classes
- Person
- Helmet
- Safety Vest
- No Helmet
- No Vest
- Forklift
- Other PPE classes supported by the dataset

## Workflow
1. Dataset preparation
2. YOLO model training
3. Image and video inference
4. Potential violation identification
5. Human alert validation
6. Error analysis
7. Model evaluation

## Evaluation
- Precision
- Recall
- F1-score
- False Positive Rate
- mAP50
- mAP50-95

## Limitations
The model is trained on a public construction-PPE dataset.
Results may differ on real CCTV footage due to differences
in camera angle, lighting, image resolution, and occlusion.

Human verification is required before treating predictions
as confirmed safety violations.
