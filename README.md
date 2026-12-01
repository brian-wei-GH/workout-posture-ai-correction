# Workout Posture AI Correction System

An on-device AI system for workout posture assessment using computer vision, kinematic feature engineering, and lightweight deep learning.

**Master's Research Project | San José State University | Fall 2025**

## Overview

This research presents a mobile AI system designed to evaluate exercise posture using an iPhone's front-facing camera. The system combines 2D human pose estimation, motion analysis, repetition segmentation, and a lightweight bidirectional LSTM model to classify exercise movements as correct or incorrect.

All video processing and model inference are performed locally on the device without relying on external sensors or cloud computing.

## Key Features

- On-device human pose estimation using Apple Vision Framework.
- Joint angle and angular velocity extraction.
- Valley-Peak-Valley (VPV) repetition segmentation.
- Fixed-length temporal normalization and feature engineering.
- Lightweight BiLSTM-based motion quality classification.
- Local inference and privacy-preserving video processing.

## System Architecture

```text
iPhone Front-facing Camera
            |
            v
2D Human Pose Estimation
            |
            v
Kinematic Feature Extraction
            |
            v
VPV Repetition Segmentation
            |
            v
Temporal Normalization (100 x 5)
            |
            v
BiLSTM Classification
            |
            v
On-device Posture Feedback
```

## Technical Stack

| Category | Technologies |
|---|---|
| Programming Languages | Python, Swift |
| Deep Learning | PyTorch, BiLSTM |
| Computer Vision | Apple Vision Framework |
| Data Processing | NumPy, Pandas |
| Machine Learning | Feature Engineering, Data Augmentation, Binary Classification |
| Mobile Platform | iOS |
| Deployment | On-device AI Inference |

## Model Architecture

The classification model uses a lightweight bidirectional LSTM architecture optimized for mobile inference.

| Parameter | Configuration |
|---|---|
| Input Shape | 100 × 5 |
| LSTM Layers | 1 |
| Hidden Size | 64 per direction |
| Bidirectional | Yes |
| Dropout | 0.2 (Classification Head) |
| BiLSTM Parameters | 36,352 |
| Total Trainable Parameters | 44,673 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | BCEWithLogitsLoss |
| Classification Threshold | 0.5 |

The input sequence consists of five motion features:

- Normalized motion phase
- Shoulder joint angle
- Elbow joint angle
- Shoulder angular velocity
- Elbow angular velocity

## Experimental Results

The model was evaluated on an independent test set containing 103 files collected from an unseen participant.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 87.38% |
| Macro Precision | 90.32% |
| Macro Recall | 82.12% |
| Macro F1 Score | 84.56% |
| Weighted F1 Score | 86.67% |
| Correct Posture Recall | 98.53% |
| Incorrect Posture Precision | 95.83% |
| Incorrect Posture Recall | 65.71% |

### Confusion Matrix

| Actual / Predicted | Correct | Incorrect |
|---|---:|---:|
| Correct | 67 | 1 |
| Incorrect | 12 | 23 |

The results demonstrate the feasibility of lightweight, privacy-preserving exercise posture assessment on mobile devices.

## Research Contributions

- Developed an end-to-end on-device AI pipeline for exercise posture assessment.
- Designed a repetition segmentation algorithm based on joint angle trajectories.
- Constructed an interpretable temporal feature representation for motion quality classification.
- Implemented and trained a lightweight BiLSTM model for mobile deployment.
- Evaluated model performance using an independent participant-level test set.

## Limitations and Future Work

- Expand the dataset to include more participants and exercise categories.
- Improve recall for incorrect exercise movements.
- Reduce sensitivity to camera viewpoints and joint occlusion.
- Explore 3D human pose estimation.
- Investigate personalized on-device motion assessment.

## Research Report

The full research report includes the system architecture, mathematical formulations, data preprocessing methods, model implementation, experimental evaluation, and core Python code.

## Author

**Teng-Wei Huang**

M.S. in Electrical Engineering  
San José State University

Research Interests: Artificial Intelligence, Computer Vision, On-device Machine Learning, and Mobile Application Development.

## Copyright

Copyright © 2025 Teng-Wei Huang. All rights reserved.

This repository is provided for academic and portfolio demonstration purposes.
