# MIRA System Design

## Initial Architecture

MIRA is currently planned as a modular vision-based movement analysis
system.

Camera Input
    ↓
Pose Estimation
    ↓
Movement Measurements
    ↓
Movement Recognition
    ↓
Movement Analysis
    ↓
User Feedback / Interface

## Design Decision: Consumer Camera

MIRA will initially use a standard webcam rather than specialized
motion-capture hardware.

Reason:
Using consumer camera hardware makes the system more accessible and
allows the research to investigate how reliably human movement can
be analyzed without specialized equipment.

## Design Decision: Modular Architecture

The system will separate camera input, pose estimation, movement
analysis, recognition, and the interface into different modules.

Reason:
A modular design makes individual components easier to test and
allows components to potentially be replaced or extended later.

## Rejected / Alternative Approaches

None documented yet.