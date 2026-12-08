
# MIRA Experimental Datasets

This page documents the external research datasets selected for evaluating pose estimation reliability, joint-angle measurements, and simplified biomechanical calculations.

Two datasets were selected to investigate human movement in rehabilitation and sports environments.

## Dataset 1 – ExeCheck

### Citation

Gu, Y., Patel, M., & Betke, M. (2025). ExeChecker: Where Did I Go Wrong? European Conference on Computer Vision Workshops, 340–355.

https://doi.org/10.1007/978-3-031-92591-7_21

### Dataset Source

[ExeCheck – Boston University](https://www.cs.bu.edu/faculty/betke/ExeChecker/)

[ExeChecker GitHub Repository](https://github.com/EvenGu/ExeChecker)

### Research Area

Rehabilitation / Human Movement Analysis / Skeletal Tracking / Computer Vision

### Dataset Description

ExeCheck contains recordings of ten rehabilitation exercises performed by seven healthy participants.

The dataset includes correct and incorrect exercise performances recorded using Microsoft Azure Kinect.

It provides RGB-D recordings and skeletal joint information, including joint positions and orientations.

### Selected Movement

Forward lunge – correct performance.

### Selected Files

- forward_lunge_correct.mkv
- forward_lunge_correct_sdk.json
- calibration.json (extracted from the recording)

### Recording Specifications

- Resolution: 1280 × 720
- Frame rate: 30 FPS
- Duration: approximately 18.10 seconds
- Evaluated video frames: 542
- Reference system: Azure Kinect
- Reference skeletal joints: 32

### Purpose in MIRA

The dataset was selected to evaluate MediaPipe and OpenPose using the same rehabilitation movement recording.

The accompanying skeletal data provides reference measurements for evaluating joint-angle accuracy and simplified biomechanical calculations.

### Reference Synchronization

The Kinect skeletal coordinates were transformed and projected into the RGB camera coordinate system.

Video timestamps were synchronized with the skeletal reference timestamps.

A total of 542 video frames were successfully matched, with a maximum timestamp difference of 22 microseconds.

### My Notes

- The dataset provides an opportunity to evaluate pose estimation against reference measurements.
- Forward lunges involve several lower-body joints and changes in torso inclination.
- Kinect skeletal measurements should not be treated as absolute ground truth.
- Additional rehabilitation exercises could be evaluated in future experiments.

## Dataset 2 – Pipelines Open Dataset

### Dataset Reference

Pipelines Open Dataset (2026).

https://doi.org/10.26181/33383809.v2

### Dataset Source

[Pipelines Open Dataset – La Trobe University](https://opal.latrobe.edu.au/articles/dataset/Pipelines_Open_Dataset/33383809)

### Research Area

Sports Biomechanics / Human Movement Analysis / Motion Capture / Athletic Performance

### Dataset Description

The dataset provides sports movement recordings and motion-capture data that can be used to investigate human movement and biomechanical measurements.

### Selected Movement

Countermovement jump (CMJ).

### Selected Files

- subject_10_jump_3_origin.mp4
- P10_CMJ_03.c3d

### Recording Specifications

- Resolution: 3840 × 2160
- Video frame rate: 50 FPS
- Video duration: 5 seconds
- Evaluated video frames: 250
- Motion-capture sampling rate: 200 Hz
- Reference data format: C3D

### Purpose in MIRA

This dataset was selected to investigate pose estimation during a dynamic sports movement.

MediaPipe and OpenPose were evaluated using the same video recording to compare joint-angle measurements, processing performance, measurement availability, and simplified hip-torque estimates.

### Reference Synchronization

The C3D motion-capture file was investigated to identify anatomical landmarks and movement events.

However, reliable synchronization between the selected video and motion-capture recording could not be established.

Therefore, the sports experiment was limited to comparisons between MediaPipe and OpenPose rather than quantitative reference-based accuracy evaluation.

### My Notes

- Sports movements provide a different experimental environment from rehabilitation exercises.
- Rapid movements and background subjects may influence pose estimation.
- Motion-capture synchronization must be verified before calculating reference-based errors.
- Differences between pose estimation models do not independently establish which model is more accurate.
- Additional sports recordings should be investigated in future work.

## Experimental Summary

| Measurement | Rehabilitation | Sports |
|---|---|---|
| Dataset | ExeCheck | Pipelines Open Dataset |
| Movement | Forward lunge | Countermovement jump |
| Evaluated frames | 542 | 250 |
| Pose estimation models | MediaPipe and OpenPose | MediaPipe and OpenPose |
| Reference system | Azure Kinect | C3D motion capture |
| Reference synchronization | Established | Not verified |

Total evaluated video frames: 792

Total model inference records: 1,584

## Dataset Availability

The original datasets are maintained by their respective research institutions.

The raw dataset files are not included in the MIRA GitHub repository and must be obtained separately from their original sources.
