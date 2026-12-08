
# MIRA-0926-A1

## Motion Intelligence & Recognition Assistant

### Vision-Based Biomechanical Analysis and Pose Estimation Reliability

A Comparative Study of MediaPipe and OpenPose

**Researcher:** Danya Leyva

**Institution:** California State University, Dominguez Hills

**Course:** CSC/CTC 492 – Senior Design

**Instructor:** Professor Brad Hollister

**Semester:** Fall 2026

---

## Project Overview

MIRA is a modular computer-vision research system designed to investigate human movement using consumer camera hardware and markerless pose estimation.

The project evaluates how differences between MediaPipe and OpenPose influence joint-angle measurements, computational performance, measurement availability, and simplified biomechanical calculations.

MIRA explores potential applications in rehabilitation, sports biomechanics, human-robot interaction, and wearable robotics.

## Research Question

How do differences between markerless human pose estimation models influence the reliability of joint-angle measurements and simplified hip-joint torque estimation during rehabilitation and sports movements?

## Research Objectives

- Develop a modular vision-based human movement analysis system.
- Implement MediaPipe and OpenPose pose estimation.
- Calculate eight upper- and lower-body joint angles.
- Estimate torso inclination and simplified hip-joint torque.
- Evaluate pose estimation performance using external research datasets.
- Investigate measurement availability and agreement between models.
- Evaluate measurements against synchronized reference data where available.
- Develop a publicly accessible research demonstration.

## Wiki Navigation

| Page | Description |
|---|---|
| [[Literature Review]] | Nine research papers supporting the development and research direction of MIRA. |
| [[Research Log]] | Weekly development progress, research decisions, and GitHub activity. |
| [[System Architecture]] | System components, measurement pipeline, and software architecture. |
| [[Experimental Datasets]] | Rehabilitation and sports datasets used for experimental evaluation. |
| [[Experimental Results]] | Quantitative findings, comparative analysis, and experimental graphs. |
| [[Software Testing]] | Automated tests, manual functionality testing, and testing limitations. |
| [[Public Deployment]] | Streamlit application, deployment configuration, and public accessibility. |

## System Pipeline

Camera, Video, or Image Input

→ Human Pose Estimation

→ Body Landmark Extraction

→ Joint-Angle Measurements

→ Torso Inclination

→ Simplified Hip-Torque Estimation

→ Visualization and Experimental Analysis

## Experimental Summary

| Metric | Result |
|---|---|
| Pose estimation models | MediaPipe and OpenPose |
| Experimental datasets | 2 |
| Evaluated video frames | 792 |
| Model inference records | 1,584 |
| Joint-angle measurements | 8 |
| Synchronized rehabilitation reference frames | 542 |
| Automated tests | 25 passed |
| Experimental graphs | 9 |

## Key Research Findings

- MediaPipe demonstrated faster inference performance in both experimental environments.
- Measurement availability varied between models and body joints.
- Greater model disagreement was observed in the selected sports recording.
- Differences in pose estimation influenced simplified biomechanical calculations.
- MediaPipe produced lower estimated hip-torque error relative to the synchronized Kinect rehabilitation reference.
- Reliable reference synchronization is necessary for quantitative accuracy evaluation.

## Public Application

[MIRA Web Application](https://mira-0926-a1.streamlit.app)

The public application supports image-based pose estimation, joint-angle measurements, simplified biomechanical calculations, and visualization of experimental research findings.

## GitHub Repository

[MIRA-0926-A1](https://github.com/DanyaLeyva/MIRA-0926-A1)

## Project Milestones

| Milestone | Status |
|---|---|
| Literature & Scope | Completed |
| Working Pipeline | Completed |
| First Measurement | Completed |
| Experiments Complete | Completed within revised research scope |
| Public Deployment | Completed |
| Final Demonstration | Pending submission |
| Research Paper | In Progress |
| Final Project Submission | Pending |

## Research Limitations

MIRA is an experimental research system rather than a clinically validated biomechanical measurement tool.

The current implementation uses two-dimensional body landmarks and a simplified static hip-torque model.

The experimental findings are limited to the selected recordings and evaluation conditions.

## Future Research

- Expanded rehabilitation and sports experiments.
- Three-dimensional pose estimation.
- Improved reference-based validation.
- Dynamic biomechanical modeling.
- Wearable robotics applications.
- Human-robot interaction.
- Real-time browser-based movement analysis.
- Advanced movement recognition.

---

MIRA-0926-A1 | Senior Design Research Project | Fall 2026