
# MIRA Software Testing

## 1. Testing Overview

Software testing was conducted to verify the functionality and mathematical correctness of MIRA's core components.

The testing process included automated unit testing, manual functionality testing, experimental verification, and public application testing.

## 2. Automated Testing

Pytest was used to develop and execute automated tests for the core measurement and data-processing components.

A total of 25 automated tests were implemented.

### Test Summary

| Test File | Number of Tests | Status |
|---|---:|---|
| test_joint_angles.py | 6 | Passed |
| test_hip_torque.py | 12 | Passed |
| test_data_recorder.py | 3 | Passed |
| test_reference_sync.py | 4 | Passed |
| Total | 25 | Passed |

## 3. Joint-Angle Testing

File: `tests/test_joint_angles.py`

The joint-angle tests verify the geometric calculations used to determine angles between body landmarks.

Testing includes:

- Right-angle calculations.
- Straight-angle calculations.
- Zero-angle calculations.
- Acute-angle calculations.
- Invalid landmark configurations.
- Image dimension scaling.

These tests verify that the joint-angle calculation module produces the expected results under controlled mathematical conditions.

## 4. Biomechanical Testing

File: `tests/test_hip_torque.py`

The biomechanical tests verify torso inclination and simplified hip-torque calculations.

Testing includes:

- Upright torso positions.
- Left and right torso inclination.
- Invalid torso configurations.
- Missing angle measurements.
- Torque symmetry.
- Expected torque values at different inclination angles.

### Expected Hip-Torque Values

The following values use an assumed effective mass of 40 kg, a center-of-mass distance of 0.30 m, and gravitational acceleration of 9.81 m/s².

| Torso Inclination | Expected Torque |
|---|---:|
| 0° | 0.00 N·m |
| 15° | 30.47 N·m |
| 30° | 58.86 N·m |
| 45° | 83.24 N·m |
| 60° | 101.95 N·m |
| 90° | 117.72 N·m |

The tests verify the mathematical implementation of the simplified biomechanical model.

They do not establish the accuracy of the model for measuring actual human joint torque.

## 5. Data Collection Testing

File: `tests/test_data_recorder.py`

The data collection tests verify that experimental measurements are correctly recorded in CSV format.

Testing includes:

- CSV file creation.
- Recording movement measurements.
- Handling missing measurements.

Missing measurements are preserved as unavailable values rather than being replaced with zero.

## 6. Reference Synchronization Testing

File: `tests/test_reference_sync.py`

The synchronization tests verify the timestamp-matching logic used during reference-based experimental evaluation.

Testing includes:

- Exact timestamp matching.
- Timestamp offset handling.
- Nearest-frame matching.
- Handling unmatched timestamps.

These tests support the synchronization methodology used for the ExeCheck rehabilitation experiment.

## 7. Running the Automated Tests

From the root directory of the MIRA repository, execute:

```bash
conda activate mira
python -m pytest -q
```

### Test Results

All 25 automated tests passed successfully.

The automated testing implementation was committed on December 6, 2026.

GitHub commit:

`9d2733b` - Implement 25 automated tests for biomechanics, data recording, and reference synchronization.

The testing branch was merged into the main branch through pull request #10.

## 8. Manual Functionality Testing

Manual testing was conducted throughout the development process.

The following components were evaluated:

| Component | Result |
|---|---|
| Webcam input | Functional |
| MediaPipe pose detection | Functional |
| Skeleton visualization | Functional |
| Joint-angle display | Functional |
| Multi-person tracking | Functional with limitations |
| Torso inclination | Functional |
| Simplified hip-torque estimation | Functional |
| CSV data recording | Functional |
| OpenPose integration | Functional with limitations |
| Offline dataset processing | Functional |
| Experimental graph generation | Functional |
| Public image upload | Functional |
| Public pose estimation | Functional |

Manual testing identified limitations involving overlapping subjects, partially obscured landmarks, and inconsistent tracking under certain movement conditions.

## 9. Public Application Testing

The Streamlit application was tested locally and after deployment.

Testing included:

- Application loading.
- Image upload.
- MediaPipe inference.
- Skeleton visualization.
- Joint-angle measurements.
- Torso inclination.
- Simplified hip-torque estimation.
- Experimental results display.

A Linux graphics dependency issue was identified during deployment.

The missing dependencies were added to the deployment configuration, allowing the pose estimation functionality to operate successfully.

## 10. Testing Limitations

- Automated tests verify individual software components under controlled conditions.
- Passing unit tests does not establish pose estimation accuracy.
- Manual tracking tests were not conducted as a formal human-subject experiment.
- Multi-person tracking remains limited when subjects overlap.
- Sports reference synchronization could not be verified.
- Clinical and professional biomechanical validation remain outside the scope of the current implementation.

## 11. Conclusion

The automated testing suite and manual functionality testing provide evidence that MIRA's core software components operate as intended under the evaluated conditions.

Additional testing across participants, movements, camera configurations, and reference measurement systems is required to establish broader measurement reliability.
