
# MIRA Public Deployment

## 1. Deployment Overview

MIRA was publicly deployed on December 7, 2026, using Streamlit Community Cloud.

The public application provides an accessible interface for demonstrating vision-based human movement analysis, pose estimation, simplified biomechanical calculations, and experimental research findings.

### Public Application

https://mira-0926-a1.streamlit.app

### GitHub Repository

https://github.com/DanyaLeyva/MIRA-0926-A1

## 2. Deployment Configuration

| Configuration | Details |
|---|---|
| Hosting platform | Streamlit Community Cloud |
| Programming language | Python |
| Python version | 3.12 |
| Application entry point | app.py |
| Deployment branch | 7-public-deployment |
| Pose estimation model | MediaPipe |
| Deployment date | December 7, 2026 |

## 3. Application Features

The public application provides two primary functionalities.

### Movement Analysis

- Image upload.
- Human pose estimation.
- Body landmark and skeleton visualization.
- Eight joint-angle measurements.
- Torso inclination measurement.
- Simplified hip-torque estimation.

### Research Results

- Computational performance comparisons.
- Joint-angle measurement availability.
- Rehabilitation experimental results.
- Sports experimental results.
- Reference-based measurement evaluation.
- Experimental graphs and research limitations.

## 4. Deployment Architecture

```mermaid
flowchart TD
    A[User Web Browser] --> B[Streamlit Application]
    B --> C[Image Upload]
    B --> D[Research Results]
    C --> E[MediaPipe Pose Estimation]
    E --> F[Body Landmarks]
    F --> G[Joint-Angle Calculations]
    F --> H[Torso Inclination]
    H --> I[Simplified Hip-Torque Estimation]
    G --> J[Measurement Display]
    I --> J
    D --> K[Experimental Graphs]
```

## 5. Software Dependencies

Python dependencies are documented in the requirements.txt file.

The primary dependencies include:

- OpenCV
- MediaPipe
- NumPy
- Streamlit
- Matplotlib
- Pytest

Linux system dependencies are documented in the packages.txt file.

Required system packages include:

- libgl1
- libglib2.0-0
- libgles2
- libegl1

## 6. Deployment Challenges

During the initial deployment, the application encountered a Linux graphics dependency error when attempting to execute MediaPipe pose estimation.

The application interface loaded successfully, but movement analysis could not be completed because a required shared graphics library was unavailable.

The error involved:

`libGLESv2.so.2`

The issue was resolved by adding the required Linux graphics dependencies to the packages.txt configuration file.

After updating the deployment configuration, the application was tested again and successfully performed image-based pose estimation and biomechanical calculations.

## 7. GitHub Development History

The public deployment was developed using a separate GitHub branch.

### December 6, 2026

- `4d5cf21` - Implement Streamlit web interface and image-based pose estimation.

### December 7, 2026

- `1624b65` - Integrate biomechanical measurements and experimental results into web interface.
- `19d823d` - Configure dependencies for public web deployment.
- `284a737` - Add Linux graphics dependencies for MediaPipe deployment.

The public deployment branch was merged into the main branch through pull request #11.

## 8. Local and Public Implementation

| Feature | Local Application | Public Application |
|---|---|---|
| Live webcam processing | Supported | Not implemented |
| Image-based analysis | Supported through Streamlit | Supported |
| MediaPipe inference | Supported | Supported |
| OpenPose inference | Supported | Not implemented |
| Multi-person tracking | Supported with limitations | Not implemented |
| Joint-angle measurements | Supported | Supported |
| Torso inclination | Supported | Supported |
| Simplified hip torque | Supported | Supported |
| Experimental data collection | Supported | Not implemented |
| Research results visualization | Supported | Supported |

The public application focuses on demonstrating the measurement pipeline and presenting experimental findings.

The local implementation supports the more extensive experimental evaluation and comparative pose estimation functionality.

## 9. Deployment Limitations

- The public application processes uploaded images rather than live webcam streams.
- OpenPose inference is not available through the public application.
- Processing performance may vary depending on cloud resources.
- Measurement reliability depends on landmark visibility and image conditions.
- Hip-torque measurements are simplified static estimates.
- The application is intended for research and educational demonstration rather than clinical assessment.

## 10. Future Improvements

Potential improvements include:

- Browser-based live camera processing.
- Video upload and analysis.
- Public OpenPose integration.
- Downloadable measurement reports.
- Expanded experimental datasets.
- Improved biomechanical modeling.
- Additional measurement validation.

## 11. Deployment Status

Status: Successfully deployed and functionality tested.

MIRA provides a publicly accessible demonstration of the developed computer-vision pipeline, biomechanical measurement components, and comparative research findings.
