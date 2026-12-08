
# MIRA Experimental Results

## 1. Experimental Overview

The experimental evaluation investigates how differences between MediaPipe and OpenPose influence joint-angle measurements, computational performance, and simplified hip-joint torque estimation.

Two movement environments were evaluated:

- Rehabilitation: Forward lunge.
- Sports: Countermovement jump.

Both pose estimation methods processed identical video frames within each experiment.

| Experimental Information | Rehabilitation | Sports |
|---|---:|---:|
| Video frames | 542 | 250 |
| Pose estimation models | 2 | 2 |
| Model inference records | 1,084 | 500 |

Total evaluated video frames: 792.

Total model inference records: 1,584.

## 2. Computational Performance

| Dataset | MediaPipe Mean Inference | OpenPose Mean Inference |
|---|---:|---:|
| Rehabilitation | 29.90 ms | 140.79 ms |
| Sports | 40.60 ms | 156.47 ms |

### Estimated Inference Frame Rate

| Dataset | MediaPipe | OpenPose |
|---|---:|---:|
| Rehabilitation | 33.44 FPS | 7.10 FPS |
| Sports | 24.63 FPS | 6.39 FPS |

MediaPipe demonstrated faster inference performance in both experimental environments under the selected hardware and software configurations.

MediaPipe was approximately 4.71 times faster during the rehabilitation experiment and 3.85 times faster during the sports experiment.

![Inference Performance](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/inference_performance.png)

## 3. Joint-Angle Measurement Availability

Measurement availability represents the percentage of evaluated frames in which a measurement could be calculated.

### Rehabilitation

| Joint | MediaPipe | OpenPose |
|---|---:|---:|
| Left elbow | 0.00% | 11.07% |
| Right elbow | 89.30% | 99.63% |
| Left shoulder | 0.00% | 46.68% |
| Right shoulder | 99.45% | 100.00% |
| Left hip | 62.73% | 100.00% |
| Right hip | 100.00% | 100.00% |
| Left knee | 62.18% | 100.00% |
| Right knee | 100.00% | 100.00% |

![Rehabilitation Availability](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/rehabilitation_availability.png)

### Sports

| Joint | MediaPipe | OpenPose |
|---|---:|---:|
| Left elbow | 4.80% | 36.80% |
| Right elbow | 99.60% | 63.20% |
| Left shoulder | 4.80% | 38.00% |
| Right shoulder | 100.00% | 77.60% |
| Left hip | 8.40% | 100.00% |
| Right hip | 98.40% | 100.00% |
| Left knee | 8.00% | 100.00% |
| Right knee | 98.40% | 100.00% |

![Sports Availability](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/sports_availability.png)

Measurement availability varied between models and movement environments.

Higher measurement availability does not necessarily indicate greater measurement accuracy. The models also use different landmark confidence and visibility filtering methods.

## 4. Joint-Angle Agreement Between Models

Mean absolute error (MAE) was used to quantify differences between paired measurements produced by MediaPipe and OpenPose.

| Measurement | Rehabilitation MAE | Sports MAE |
|---|---:|---:|
| Left elbow | N/A | 96.37° |
| Right elbow | 26.90° | 67.05° |
| Left shoulder | N/A | 22.72° |
| Right shoulder | 13.22° | 41.91° |
| Left hip | 13.58° | 36.46° |
| Right hip | 7.03° | 49.68° |
| Left knee | 13.80° | 20.66° |
| Right knee | 9.67° | 36.71° |
| Torso inclination | 2.79° | 39.59° |

N/A indicates that no valid paired measurements were available.

These values represent disagreement between the two pose estimation models rather than independently verified measurement accuracy.

## 5. Simplified Hip-Torque Estimation

The estimated hip torque was calculated using the same simplified static biomechanical model for both pose estimation methods.

| Dataset | MAE | RMSE |
|---|---:|---:|
| Rehabilitation | 5.32 N·m | 6.94 N·m |
| Sports | 51.53 N·m | 64.66 N·m |

### Rehabilitation

![Rehabilitation Hip Torque](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/rehabilitation_hip_torque.png)

### Sports

![Sports Hip Torque](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/sports_hip_torque.png)

The sports recording produced approximately 9.68 times greater mean absolute disagreement in estimated hip torque than the rehabilitation recording.

This demonstrates how differences in estimated body landmarks and torso inclination can propagate into subsequent biomechanical calculations.

However, differences in participants, recording conditions, movement characteristics, and model behavior prevent attributing this result to movement speed alone.

## 6. Rehabilitation Reference Evaluation

The ExeCheck rehabilitation recording was synchronized with its accompanying Azure Kinect skeletal reference.

A total of 542 video frames were matched with a maximum timestamp difference of 22 microseconds.

### Reference-Based Mean Absolute Error

| Measurement | MediaPipe | OpenPose |
|---|---:|---:|
| Left elbow | N/A | 32.36° |
| Right elbow | 23.33° | 32.62° |
| Left shoulder | N/A | 21.64° |
| Right shoulder | 6.30° | 13.53° |
| Left hip | 9.34° | 9.47° |
| Right hip | 3.94° | 6.60° |
| Left knee | 11.40° | 10.27° |
| Right knee | 6.24° | 10.20° |
| Torso inclination | 2.36° | 4.12° |
| Estimated hip torque | 4.00 N·m | 7.13 N·m |

![Reference MAE](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/kinect_reference_mae.png)

![Reference RMSE](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/kinect_reference_rmse.png)

![Reference Hip Torque](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/kinect_reference_torque.png)

MediaPipe produced approximately 43.9% lower hip-torque MAE relative to the Kinect-derived estimate.

Both models provided hip-torque measurements for all 542 synchronized frames.

For other joints, differences in measurement availability must be considered when comparing reference errors.

The Kinect-derived torque is calculated using the same simplified biomechanical equation and does not represent directly measured joint torque.

## 7. Sports Reference Investigation

The sports dataset includes C3D motion-capture information.

The reference recording was investigated to identify anatomical landmarks, movement events, and potential synchronization information.

However, reliable synchronization between the selected video and motion-capture recording could not be established.

![Sports Reference Investigation](https://raw.githubusercontent.com/DanyaLeyva/MIRA-0926-A1/main/assets/figures/sports_reference_verification.png)

Consequently, reference-based accuracy metrics were not calculated for the sports experiment.

The sports results are reported as comparisons between MediaPipe and OpenPose.

## 8. Main Findings

- MediaPipe demonstrated faster inference performance in both experiments.
- Measurement availability varied between models and body joints.
- Greater disagreement was observed during the selected sports recording.
- Differences in torso inclination influenced simplified hip-torque estimates.
- MediaPipe produced lower hip-torque error relative to the Kinect-derived rehabilitation reference.
- Reference synchronization is essential for meaningful accuracy evaluation.

## 9. Experimental Limitations

- Only one recording from each dataset was evaluated.
- Joint-angle measurements are based on two-dimensional body landmarks.
- Landmark occlusion and camera perspective may affect measurements.
- The pose estimation models use different confidence filtering methods.
- The OpenPose implementation uses simplified heatmap-based landmark extraction.
- Kinect skeletal measurements are not absolute ground truth.
- Sports reference synchronization could not be verified.
- Hip torque is estimated using a simplified static model.
- The findings cannot be generalized to all rehabilitation or sports movements.

## 10. Conclusion

The experimental results demonstrate that the selection of a pose estimation model can influence movement measurements and subsequent biomechanical calculations.

MIRA provides a modular framework for investigating these differences using consumer camera recordings and publicly available research datasets.

Further experiments are required before the system can be considered suitable for clinical or professional biomechanical assessment.
