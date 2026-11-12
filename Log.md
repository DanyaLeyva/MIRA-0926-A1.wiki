# MIRA Research Log 

## Week 1 – Project Idea and Research Direction
##### Date: Aug. 24 - Aug. 30

### What I Worked On
- Explored possible ideas for my Csc/CTC 492 senior design project.
- Considered expanding ideas from my previous personal assistant projects into a more research-focused system.
- Began developing the concept for MIRA (Motion Intelligence & Recognition Assistant.
- Considered computer vision, human movement analysis, intelligent assents, and robotics as possible areas for the project.
- Reviewed how the project could be structured as a research project rather than only a software application.

### What Happened
The initial idea for MIRA changed from a general intelligent assistant into a project focused more specifically on recognizing and analyzing human movement.

The direction provided a clearer reseal problem while still allowing the system to be expanded with additional intelligent-assistant and robotics capabilities in the future. 

### Decisions
I decided that the project should focus on human movement recognition and analysis  using computer visoion.

I also decided that the first version should be software-based and use consumer camera hardware so that experiments can be reproduced without requiring specialized equipment.  

### Next Steps
- Finalize the MIRA project idea.
- Create the project repository, 
- Begin setting up the development environment. 

## Week 2 - Project set up
#### Date: Aug. 31 - Sept. 6 

### What I worked on
Finalized MIRA as my senior design project.
- Created the MIRA-0926-A1 GitHub repository.
- Created the initial project structure for source code, testing,
  documentation, and research work.
- Configured SSH authentication with GitHub.
- Configured GitHub CLI.
- Installed and configured the Codex coding agent in VS Code.
- Contacted Professor Hollister about using MIRA as my CSC/CTC 492 project.

### What happened
The intial repository structure was successfully created and pushed to GitHub.

The first project commit was created on Sept. 1:
`19db338 - Initialize MIRA research project structure`

The repository now provided a foundation for organizing development, experiments, and documentation and the final research paper.


### Decisions
I decided to use a modular project structure so that the computer vision, movement analysis, interface components, and future capabilities can be developed separately. 

MIRA will initially focus on software and computer vision rather than physical robotics hardware. 


### Next Steps
- Receive feedback on the project proposal.
- Refine the research question.
- Begin defining the scope of the project.
- Investigate possible pose-estimation approaches.

## Week 3 - Project Approval and Research Scope
#### Date: Sept. 7 - Sept. 13

### What I worked on
- Continued brainstorming and refining the general scope of MIRA.
- Explored human pose estimation and movement recognition as possible
  core components of the system.
- Considered basic ways movement could eventually be measured and
  analyzed, such as joint angles and movement characteristics.
- Brainstormed which features should be part of the main project and
  which could be left as future additions.

### What happened
Professor Hollister approved the MIRA project direction and reminded me to follow the required GitHub development process so that project progress could be followed through the repository.

This confirmed that I could continue developing MIRA as my senior design research project.

### Decisions
The core project will focus on:

- Camera-based human pose detection.
- Human movement measurements.
- Recognition of predefined movements.
- Analysis of movement characteristics.
- User feedback based on the detected movement.

Features such as voice interaction, persistent memory, and physical
robotics will be treated as future or optional extensions rather than
requirements for the initial research system.

### Next Steps
- Develop a specific research question.
- Begin reviewing related work.
- Define the initial system architecture.

## Week 4 - Research Question and System Design
#### Date: Sept. 14 - Sept. 20

### What I worked on
- Refined the research direction around real-time human movement analysis.
- Developed the initial modular architecture for MIRA.
- Considered how camera input, pose estimation, movement measurements,
  recognition, analysis, and feedback would connect.
- Considered the relationship between the project and biomechanics,
  human-computer interaction, and human-robot interaction.
- Identified possible quantitative measurements for later experiments.

### Literature Review

I began reviewing research papers related to human movement recognition,
pose estimation, and skeleton-based action recognition to determine which
methods and ideas could provide useful background for MIRA.

Initial papers reviewed included:

- [Artificial Intelligence-based Bayesian Optimization And Transformer Model For Tennis Motion Recognition](https://www.airitilibrary.com/Article/Detail/15606686-N202512050010-00017)
- [SUGAR: Learning Skeleton Representation with Visual-Motion Knowledge for Action Recognition](https://ojs.aaai.org/index.php/AAAI/article/view/38852)
- [Detection of Climbing Rod Motion Changes Based on 3D Pose Estimation](https://www.aemjournal.org/index.php/AEM/article/view/4201)

I reviewed how the approaches used in these papers could relate to MIRA's proposed camera → pose estimation → movement analysis pipeline and identified papers that could potentially be used as sources for the final research paper.

## Proposed Pipeline

Camera Input
→ Pose Estimation
→ Body Landmarks
→ Movement Measurements
→ Movement Recognition
→ Movement Analysis 
→ User Feedback

### What happened
Breaking MIRA into a pipeline helped define the boundaries between the
different parts of the system.

It also made it possible to identify which components would need to be
implemented first before more advanced assistant features could be
considered.

### Decisions
The project will use a modular architecture so that individual
components can be tested and modified without redesigning the entire
system.

Potential experimental measurements include:

- Movement recognition accuracy.
- Joint-angle measurements.
- Processing latency.
- Repeatability.
- Effects of camera position or distance.
- Effects of different movement conditions.

### Next Steps
- Continue reviewing related research.
- Select an initial pose-estimation approach.
- Define the first movements MIRA will recognize.
- Refine the experimental methodology.

## Week 5 - Experimental and Development Planning
#### Date: Sept. 21 - Sept. 27

### What I worked on
- Continued defining how MIRA could be evaluated experimentally.
- Organized the project around the required CSC/CTC 492 milestones.
- Planned the progression from a basic camera pipeline to movement
  recognition and quantitative experiments.
- Considered how the system could eventually support biomechanics and
  human-robot interaction research.
- Reviewed deployment requirements for projects that include web-based
  services.

### What happened
The project was organized around five major milestones:

1. Literature & Scope
2. Working Pipeline
3. First Measurement 
4. Experiments Complete
5. Write-up

### Decisions
MIRA's computer-vision processing can initially run locally because the
system requires direct access to camera input.

If a web-based interface or web service is added later, the web
component will need to be publicly deployed before the end of the
semester.

I also decided that the first experiments should remain relatively
controlled so that changes in recognition performance can be measured
more reliably.

### Next Steps
- Complete the initial project documentation.
- Establish the GitHub Wiki structure.
- Prepare the Python development environment.
- Begin implementation of the working vision pipeline.

## Week 6 - Documentation and Working Pipeline
#### Date: Sept. 28 - October. 4


### What I Worked On So Far
- Organized the GitHub project documentation.
- Enabled the GitHub Wiki for MIRA.
- Began creating the required Wiki structure.
- Created/refined the Home page.
- Refined the research question and project goal.
- Reviewed the project timeline against the CSC/CTC 492 milestones.
- Identified the minimum components needed for the first working pipeline.

### Current Research Question

How accurately and reliably can a modular vision-based assistant
recognize and analyze predefined human movements in real time using
consumer camera hardware?

### Current Project Goal

The goal of MIRA is to investigate how computer vision and human pose
estimation can be used to recognize and analyze human movement in real
time.

The project will explore movement measurements, joint-angle analysis,
movement recognition, and user feedback while evaluating the system
through controlled experiments.

The system is designed with a modular structure that can support future
applications in biomechanics, human-robot interaction, and robotic
systems.

### What Happened
Reviewing the project milestones showed that the next major priority is
moving from project planning and system design into the working
computer-vision pipeline.

The initial pipeline needs to produce a measurable output before more
advanced interface or assistant features are added.

### Decisions
The immediate implementation priority will be:

Camera
→ Pose Detection
→ Body Landmarks
→ Basic Movement Measurement

GUI development, voice interaction, advanced assistant behavior, and
robotics hardware will not be prioritized until the core movement
analysis pipeline is functioning.

### Remaining Work This Week
- Verify the Python development environment.
- Implement live camera input.
- Integrate the initial pose-estimation method.
- Display detected body landmarks.
- Begin calculating at least one movement measurement.
- Document implementation progress through GitHub issues, branches,
  commits, and the Wiki Log.

### Next Steps
The goal is to enter Week 7 with the first end-to-end version of the
MIRA vision pipeline functioning so that movement recognition and
controlled testing can begin.

## Week 7 - Initial Webcam Integration

#### Date: Oct. 5 - Oct. 11

### What I Worked On

- Continued developing the first working computer-vision pipeline for MIRA.
- Configured the Python development environment and installed the necessary libraries.
- Began implementing live webcam input using OpenCV.
- Created the initial camera module within the project's modular structure.
- Investigated how MediaPipe could be integrated into the camera pipeline.

### What Happened

The initial webcam implementation provided a starting point for processing live video frames. This was an important step because MIRA needs to capture and analyze movement in real time.

I also began organizing the computer-vision components so that camera input and pose detection could be developed separately.

### Decisions

I decided to continue using OpenCV for camera input and MediaPipe for human pose estimation.

Keeping these components separate would make it easier to troubleshoot problems and introduce additional movement-analysis features later.

### Next Steps

- Integrate MediaPipe pose detection.
- Display body landmarks on camera frames.
- Test the pipeline using the MacBook webcam.

---

## Week 8 - Pose Detection and Skeleton Visualization

#### Date: Oct. 12 - Oct. 18

### What I Worked On

- Continued developing the pose-detection module.
- Integrated MediaPipe Pose Landmarker into the camera pipeline.
- Worked on extracting body landmark coordinates.
- Implemented visualization of detected landmarks and skeleton connections.
- Investigated how landmark visibility affects tracking.

### What Happened

The pose-estimation pipeline was able to identify human body landmarks from webcam input.

Displaying the landmarks and their connections made it easier to observe how the system interpreted different body positions.

I also identified that the quality of landmark tracking could vary depending on body position and whether certain joints were visible.

### Decisions

I decided that the initial system should prioritize reliable landmark detection and visualization before implementing more advanced movement recognition.

### Next Steps

- Improve skeleton visualization.
- Investigate tracking stability.
- Begin developing basic joint-angle measurements.

---

## Week 9 - Joint-Angle Measurement Development

#### Date: Oct. 19 - Oct. 25

### What I Worked On

- Investigated how body landmarks could be used to calculate joint angles.
- Developed a separate module for joint-angle calculations.
- Focused on the elbow as the first joint to measure.
- Examined how shoulder, elbow, and wrist coordinates could be used to calculate an angle.
- Considered how the measurements could be displayed during live camera tracking.

### What Happened

The joint-angle calculation component established a way to turn pose landmarks into numerical measurements.

This was important because MIRA needs to do more than detect a person. It also needs to analyze movement using measurable information.

### Decisions

I decided to begin with elbow-angle measurements because they provide a relatively straightforward way to test the movement-analysis pipeline.

### Next Steps

- Integrate joint-angle calculations with the camera.
- Display measurements in real time.
- Test different arm positions.

---

## Week 10 - Tracking Stability and Visibility

#### Date: Oct. 26 - Nov. 1

### What I Worked On

- Continued refining the real-time pose-tracking pipeline.
- Investigated fluctuations in detected landmark positions.
- Explored landmark smoothing to reduce visual jitter.
- Added visibility checks to help determine whether joints could be measured.
- Considered how partially obscured joints might affect measurement reliability.

### What Happened

During development, I identified that landmark positions could fluctuate even when the person was not moving significantly.

This raised concerns about the reliability of joint-angle measurements because small changes in landmark positions could affect the calculated angles.

I worked on incorporating smoothing and visibility checks to improve the stability of the pipeline.

### Decisions

I decided to use exponential moving average smoothing for landmark positions.

I also decided that measurements should only be displayed when the required landmarks meet the visibility conditions.

### Next Steps

- Continue testing the smoothing implementation.
- Evaluate elbow-angle tracking.
- Improve skeleton visualization.

---

## Week 11 - Real-Time Movement Measurements

#### Date: Nov. 2 - Nov. 8

### What I Worked On

- Continued integrating joint-angle calculations into the live camera pipeline.
- Worked on displaying left and right elbow-angle measurements.
- Refined landmark visibility checks.
- Investigated tracking behavior when arms overlap or move outside the camera frame.
- Developed color-coded skeleton connections to distinguish different body regions.

### What Happened

The pipeline progressed from displaying pose landmarks to providing real-time numerical measurements.

Testing different arm positions also highlighted limitations when the arms crossed or when parts of the body became obscured.

Color-coding the skeleton made it easier to visually distinguish the tracked limbs and identify potential tracking problems.

### Decisions

I decided to retain the current pose-estimation approach and focus on improving its reliability before introducing additional movement-recognition features.

### Next Steps

- Finish testing the updated visualization.
- Verify left and right elbow-angle displays.
- Commit the updated pipeline to GitHub.

---

## Week 12 - Pipeline Integration and GitHub Updates

#### Date: Nov. 9 - Nov. 15

##### Status: In Progress

### What I Worked On

- Tested the updated real-time pose-tracking pipeline.
- Verified the color-coded skeleton connections.
- Tested left and right elbow-angle measurements using the MacBook webcam.
- Observed tracking behavior during different arm positions.
- Reviewed limitations involving joint visibility and overlapping limbs.
- Committed the updated source code to GitHub.
- Created and merged the pull request for the initial pose-tracking pipeline.
- Updated the GitHub milestones and created issues for the remaining development work.

### What Happened

MIRA now has a functioning initial pose-tracking pipeline that can detect human body landmarks, display skeleton connections, and calculate elbow angles in real time.

Landmark smoothing has helped reduce visual jitter, although tracking inaccuracies are still noticeable when joints overlap or become partially obscured.

The updated implementation was merged into the main GitHub branch, completing the Working Pipeline milestone.

### Decisions

I decided to move into the measurement evaluation and movement-recognition stages while continuing to improve tracking reliability.

I also added a Public Deployment & Final Demonstration milestone to track the final application requirements.

### Next Steps

- Evaluate the accuracy of elbow-angle measurements.
- Add knee and shoulder angle calculations.
- Begin implementing predefined movement recognition.
- Design controlled experiments.
- Investigate options for publicly deploying MIRA.