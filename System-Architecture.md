
# MIRA System Architecture

## Overview

MIRA (Motion Intelligence & Recognition Assistant) uses a modular architecture for vision-based human movement analysis, pose estimation, and simplified biomechanical calculations.

The system supports live camera processing, offline experimental evaluation, and a publicly accessible web application.

## System Architecture Diagram

```mermaid
flowchart TD
    A[Input Source] --> B[Webcam]
    A --> C[Recorded Video]
    A --> D[Uploaded Image]

    B --> E[Pose Estimation]
    C --> E
    D --> F[MediaPipe]

    E --> F
    E --> G[OpenPose]

    F --> H[Body Landmarks]
    G --> H

    H --> I[Joint-Angle Measurements]
    H --> J[Torso Inclination]

    J --> K[Simplified Hip-Torque Estimation]

    I --> L[Measurement Output]
    K --> L

    L --> M[Visualization]
    L --> N[CSV Data Collection]
    N --> O[Experimental Evaluation]
    O --> P[Research Results]
```

## 1. Input Layer

The input layer provides visual information through three sources:

- Live webcam input.
- Recorded experimental videos.
- Images uploaded through the web application.

OpenCV is used for camera access and video processing.

## 2. Pose Estimation Layer

MIRA incorporates two pose estimation methods.

### MediaPipe

- Detects 33 human body landmarks.
- Supports real-time pose estimation.
- Supports multi-person tracking in the local implementation.
- Provides landmark visibility information.
- Used for image-based analysis in the public application.

### OpenPose

- Uses the BODY_25 landmark configuration.
- Detects up to 25 body keypoints.
- Implemented through OpenCV's deep neural network module.
- Used for local movement analysis and comparative experiments.

The current OpenPose implementation uses heatmap-based landmark extraction rather than the complete multi-person association pipeline.

## 3. Movement Measurement Layer

The movement measurement layer converts detected body landmarks into numerical joint-angle measurements.

The system calculates eight joint angles:

- Left elbow
- Right elbow
- Left shoulder
- Right shoulder
- Left hip
- Right hip
- Left knee
- Right knee

Joint angles are calculated using three body landmarks and vector-based geometric calculations.

Visibility and confidence filtering are used to exclude unavailable or unreliable landmarks.

## 4. Biomechanical Analysis Layer

The biomechanical analysis layer calculates:

- Torso inclination.
- Simplified static hip-joint torque.

The torque estimation model uses the following equation:

$$\tau = mgL|\sin(\theta)|$$

Where:

- $\tau$ = estimated hip torque (N·m)
- $m$ = assumed effective body mass (40 kg)
- $g$ = gravitational acceleration (9.81 m/s²)
- $L$ = assumed center-of-mass distance (0.30 m)
- $\theta$ = torso inclination relative to vertical

This model provides a simplified estimate for investigating how differences in pose estimation influence biomechanical calculations.

It does not calculate actual dynamic hip-joint torque.

## 5. Data Collection Layer

Experimental measurements are recorded in CSV files.

Recorded information includes:

- Frame index or timestamp.
- Person identifier for live tracking.
- Joint-angle measurements.
- Torso inclination.
- Estimated hip torque.
- Inference time for offline experiments.
- Pose detection status for offline experiments.

These measurements support subsequent experimental analysis.

## 6. Experimental Evaluation Layer

The evaluation layer compares MediaPipe and OpenPose using identical recorded video frames.

Evaluation metrics include:

- Mean inference time.
- Estimated inference frame rate.
- Measurement availability.
- Mean absolute error (MAE).
- Root mean square error (RMSE).

The rehabilitation experiment also includes synchronized Kinect reference measurements.

The sports experiment is limited to model comparisons because reference synchronization could not be verified.

## 7. Presentation Layer

### Local Application

The local application provides:

- Live webcam visualization.
- Color-coded skeleton connections.
- Joint-angle display panels.
- Multi-person MediaPipe tracking.
- Biomechanical measurements.
- CSV data recording.

### Public Web Application

The Streamlit application provides:

- Image upload.
- MediaPipe pose estimation.
- Skeleton visualization.
- Joint-angle measurements.
- Torso inclination.
- Simplified hip-torque estimation.
- Experimental graphs and research findings.

Public application:

https://mira-0926-a1.streamlit.app

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| OpenCV | Camera input and image processing |
| MediaPipe | Human pose estimation |
| OpenPose | Comparative pose estimation |
| NumPy | Numerical calculations |
| Matplotlib | Experimental visualization |
| Streamlit | Public web interface |
| Pytest | Automated software testing |
| Git and GitHub | Version control and documentation |

## Design Decisions

- Modular architecture allows components to be developed and tested independently.
- Shared measurement functions support consistent comparisons between pose estimation methods.
- Missing measurements are documented rather than replaced with zero.
- Experimental evaluation is separated from the public application.
- Biomechanical assumptions and experimental limitations are explicitly documented.
```

GitHub Wiki supports Mermaid diagrams, so the architecture diagram should render automatically in Preview.

I've separated the local implementation from the public application because the deployed version does not perform live OpenPose inference. The architecture reflects the implemented system rather than the original proposed movement-classification pipeline.

### Wiki progress

<box gap={2}>
  <row align="center"><icon name="check-circle-filled" color="success"/> Literature Review</row>
  <row align="center"><icon name="check-circle-filled" color="success"/> Experimental Datasets</row>
  <row align="center"><icon name="check-circle-filled" color="success"/> Research Log</row>
  <row align="center"><icon name="circle-dot" color="info"/> **System Architecture — Current**</row>
  <row align="center"><icon name="circle" color="secondary"/> Experimental Results</row>
  <row align="center"><icon name="circle" color="secondary"/> Software Testing</row>
  <row align="center"><icon name="circle" color="secondary"/> Public Deployment</row>
  <caption>3 of 7 documentation tasks completed</caption>
  <box height={2} radius="full" background="surface-tertiary"><box height={2} width="42.86%" radius="full" background="#26965c"/></box>
</box>

Next: **Experimental Results.**