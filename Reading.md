# MIRA Literature Review

This page documents research papers reviewed during the development
of MIRA and how each paper contributes to the research question.

## Paper 1- Artificial Intelligence-Based Bayesian Optimization and Transformer Model for Tennis Motion Recognition

### Citation
[Artificial Intelligence-Based Bayesian Optimization and Transformer Model for Tennis Motion Recognition](https://www.airitilibrary.com/Article/Detail/15606686-N202512050010-00017)

Shi, S., & Huang, K. (2026). Artificial intelligence-based Bayesian optimization and transformer model for tennis motion recognition. Journal of Applied Science and Engineering, 29(1), 171–178. https://doi.org/10.6180/jase.202601_29(1).0017

### Research Area
Human Motion Recognition / Human Keypoint Detection / Artificial Intelligence 

### Main Question
How can artificial intelligence  deep learning methods improve the recognition  of human motion while reducing problems such as recognition errors and overfitting?

### Method
The researchers developed a tennis motion recognition method that combines several artificial intelligence  techniques. 

An improved generative adversarial network is first used to improve heat-map localization of human keypoints. A Transformer-based algorithm is then used for human keypoint recognition. Bayesian optimization is also used to determine pruning rates within the network to improve the efficiency of the model.

The method was evaluated using the UCF101, HMDB51, and Something-Something V1 action-recognition datasets.

### Key Findings

Using only RGB video frames as input, the proposed method achieved recognition accuracies of 97.6% on UCF101, 73.8% on HMDB51, and 66.7% on Something-Something V1.

The results indicate that combining human keypoint information with spatial and temporal motion information can be effective for recognizing human actions.

### Relevance to MIRA
This paper is revenant to MIRA because it demonstrates how human key points and information from video sequences can be used for motion recognition. 

MIRA will also be begin with ordinary camera inout and extract information about human movement. The paper provides background for how detected body information can eventually be used to distinguish  between predefined movements. 

Although the proposed models is more complex than what is required for MIRA's first prototype it provides a possible directions for improving movement recognition later in the project. 

### My Notes

- Human keypoints are useful for representing movement.

- Both spatial and temporal information can help distinguish actions.

- The model is more advanced than what MIRA currently requires.

- MIRA should first establish reliable pose detection and movement measurements before attempting a more complex recognition model.

- It may be useful later to compare simpler recognition methods against more advanced methods.

## Paper 2 – SUGAR: Learning Skeleton Representation with Visual-Motion Knowledge for Action Recognition

### Citation

[SUGAR: Learning Skeleton Representation with Visual-Motion Knowledge for Action Recognition](https://ojs.aaai.org/index.php/AAAI/article/view/38852)

Ye, Q., Zhou, Y., He, L., Zhang, J., Guo, X., Zhang, J., et al. (2026). SUGAR: Learning Skeleton Representation with Visual-Motion Knowledge for Action Recognition. Proceedings of the AAAI Conference on Artificial Intelligence, 40(21), 17930–17938. https://doi.org/10.1609/aaai.v40i21.38852

### Research Area 

Skeleton-Based Action Recognition / Human Motion Recognition  / Large Language Models 

### Main Question

How can human skeleton data be represented in a way that allows a large language model to understand and distinguish different human actions?

### Method

The researchers developed a framework called SUGAR, which combines human skeleton information with visual and motion knowledge.

Large-scale video models are first used as a source of visual and motion information related to different actions. This information is then used to supervise the learning of discrete skeleton representations.

The resulting skeleton representations are provided to a large language model, which is used to produce action classifications and descriptions. The researchers also introduce a Temporal Query Projection module to model long sequences of skeleton signals.

### Key Findings
Experiments on multiple skeleton-based action-recognition benchmarks showed that SUGAR was effective at action classification.

The researchers also tested zero-shot situations and found that the approach could be more versatile than conventional linear-based recognition methods.

The results demonstrate that skeleton data can contain enough meaningful information about human motion to support both action classification and descriptions.

### Relevance to MIRA

This paper is relevant because MIRA will obtain body landmarks from pose estimation and use those landmarks to represent human movement.

SUGAR demonstrates that skeleton information can be transformed into representations that allow a system to distinguish different actions.

MIRA does not need to implement the complete SUGAR architecture, but the paper supports using skeleton/body-landmark information as an important part of the movement-recognition pipeline.

### My Notes

- Skeleton data can provide a compact representation of human movement.

- Temporal information is important because an action occurs across multiple frames rather than in one image.

- The paper combines skeleton information with visual and motion knowledge.

- MIRA could initially use simpler landmark measurements and later investigate more advanced skeleton representations.

- The action-description component is interesting for MIRA's future intelligent-assistant functionality. 

## Paper 3 – Detection of Climbing Rod Motion Changes Based on 3D Pose Estimation

### Citation
[Detection of Climbing Rod Motion Changes Based on 3D Pose Estimation](https://www.aemjournal.org/index.php/AEM/article/view/4201)

Zheng, H. P., Gan, Y. D., Zhang, C. Q. Y., Liang, S., Zhao, S. X., & Zhang, H. J. (2026). Detection of Climbing Rod Motion Changes Based on 3D Pose Estimation. Advanced Electromagnetics, 15(3), 10028–10038. https://doi.org/10.7716/aem.v15i3.4201

### Research Area
3D Human Pose Estimation / Skeleton-Based Action Recognition / Human Movement Analysis

### Main Question
How can 3D human pose estimation and skeleton-based action recognition be improved for identifying and analyzing human movements in industrial environments? 

### Method
The researchers developed a graph-based network that combines multi-scale temporal convolution, spatial attention, and an interactive spatio-temporal Transformer.

The approach is designed to improve the modeling of long-term motion, dynamic movement patterns, and 3D pose information.

The researchers also developed an end-to-end web-based recognition system and evaluated the proposed methods using public benchmark datasets.

### Key Findings
The experiments showed that the proposed approach can be used for skeleton-based human action recognition and 3D human pose analysis.

The study also demonstrates how pose-estimation and action-recognition methods can be combined into an end-to-end system for practical movement-monitoring applications.

### Relevance to MIRA
This paper is particularly relevant because it connects pose estimation, skeleton information, and action recognition within a complete system.

MIRA follows a similar general idea:

Camera → Pose Estimation → Body Landmarks → Movement Analysis → Movement Recognition

The paper also provides an example of applying movement recognition to a real-world task instead of treating pose estimation as an isolated computer-vision problem.

### My Notes
- 3D pose estimation could potentially become a future extension of MIRA.

- Temporal information is important when recognizing movements that occur over several frames.

- The system combines pose estimation and action recognition instead of treating them as separate final products.

- MIRA's initial system can remain simpler by using 2D pose landmarks before investigating more advanced 3D methods.

- This paper provides an example of deploying movement recognition as part of an end-to-end application.

## Paper 4 – Comparison of Computational Pose Estimation Models for Joint Angles with 3D Motion Capture

### Citation

[Comparison of Computational Pose Estimation Models for Joint Angles with 3D Motion Capture](https://pubmed.ncbi.nlm.nih.gov/39593603/)

Hamilton, R. I., Glavcheva-Laleva, Z., Milon, M. I. H., Anil, Y., Williams, J., Bishop, P., & Holt, C. (2024). Comparison of computational pose estimation models for joint angles with 3D motion capture. Journal of Bodywork and Movement Therapies, 40, 315–319. https://doi.org/10.1016/j.jbmt.2024.04.033

### Research Area

Human Pose Estimation / Biomechanics / Joint-Angle Measurement

### Main Question

How reliably can human pose-estimation models calculate joint angles and range of motion compared with laboratory marker-based 3D motion capture?

### Method

The researchers compared two pose-estimation models, MediaPipe and HRNet, with a laboratory marker-based motion-capture system.

Twenty-two participants completed movements involving the knee and elbow.

Joint angles were calculated using three points defining a joint. The researchers calculated the same measurements from predicted pose-estimation keypoints and compared the results with the laboratory system.

The study examined both joint angles and range of motion.

### Key Findings

The joint-angle comparisons produced coefficients of variation below 10% for all five tested activities, indicating that both pose-estimation models produced reliable joint-angle measurements in those tests.

Most range-of-motion measurements also showed good-to-excellent correlations with the laboratory reference system.

Flexion and extension exercises produced stronger consistency than the more complicated sit-to-stand movement.

### Relevance to MIRA

This paper directly supports one of the first measurements planned for MIRA.

MIRA can detect the shoulder, elbow, and wrist landmarks and use those three points to calculate an elbow angle. This paper demonstrates that a similar keypoint-based approach can be used to calculate joint angles.

It is also relevant to MIRA's biomechanics direction because it connects computer vision with quantitative measurements of human movement.

### My Notes

- MediaPipe may be a good option for MIRA's first pose-estimation pipeline.

- Three body points can be used to calculate a joint angle.

- Elbow flexion/extension would be a reasonable first movement to test.

- Reliability should eventually be considered rather than assuming that every detected angle is accurate.

- Camera conditions could potentially influence MIRA's measurements.

- I will not initially have a laboratory motion-capture system to use as ground truth, so MIRA's validation method will need to account for that limitation.

## Paper 5 – A Robust and Efficient Method for Skeleton-Based Human Action 
Recognition and Its Application for Cross-Dataset Evaluation

### Citation

[A Robust and Efficient Method for Skeleton-Based Human Action Recognition and Its Application for Cross-Dataset Evaluation](https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/cvi2.12119)

Nguyen, T.-T., Pham, D.-T., Vu, H., & Le, T.-L. (2022). A robust and efficient method for skeleton-based human action recognition and its application for cross-dataset evaluation. IET Computer Vision, 16(8), 709–726. https://doi.org/10.1049/cvi2.12119

### Research Area

Skeleton-Based Human Action Recognition / Human Pose Estimation / Real-Time Computer Vision

### Main Question

How can skeleton-based human action recognition be made efficient and robust enough for real-time applications while also performing well when tested under different datasets and conditions?

### Method

The researchers developed TD-Net as an improvement to an existing lightweight action-recognition model called DD-Net.

TD-Net adds normalized joint coordinates to provide additional spatial information about human actions.

The model was evaluated using five human-action datasets: MSR-Action3D, CMDFall, JHMDB, FPHAB, and NTU RGB+D. The researchers also performed cross-dataset testing to evaluate generalization.

For the real-time application, MediaPipe was used to extract human skeletons from RGB images captured by ordinary cameras. Skeleton sequences were then provided to TD-Net for action recognition.

### Key Findings

TD-Net consistently performed better than the baseline DD-Net model across the evaluated datasets.

Cross-dataset experiments also showed improved generalization.

The researchers demonstrated a real-time implementation on an edge device. MediaPipe pose estimation processed up to 40 frames per second, while action recognition from the skeleton sequence required approximately 0.04 milliseconds.

### Relevance to MIRA

This paper has one of the closest architectures to MIRA's planned system.

The researchers use:

- RGB Camera → MediaPipe Pose Estimation → Skeleton Sequence → Action Recognition

- MIRA's proposed pipeline follows a similar progression:

- Camera → Pose Estimation → Body Landmarks → Movement Measurements → Movement Recognition → Analysis → Feedback

- The study provides evidence that ordinary RGB cameras and MediaPipe can support a real-time skeleton-based recognition system.

- It also highlights generalization as an important issue. MIRA should eventually investigate whether movement recognition remains reliable when the user, camera position, or other conditions change.

### My Notes

- This paper provides strong support for testing MediaPipe in MIRA.

- Ordinary RGB cameras can be used instead of specialized motion-capture equipment.

- Skeleton data can reduce the amount of information required for action recognition.

- Real-time performance should be measured rather than assumed.

- Generalization between users and conditions could become part of MIRA's experimental design.

- TD-Net is more advanced than what is necessary for the first working pipeline.

- MIRA should first establish camera → pose → landmarks → measurements before adding action classification.


## Paper 6 – Assessment of Monocular Human Pose Estimation Models for Clinical Movement Analysis

### Citation

[Assessment of Monocular Human Pose Estimation Models for Clinical Movement Analysis](https://www.nature.com/articles/s41598-025-22626-7)

Rode, D., Dunkel, A., Willi, R., Wolf, P., Xiloyannis, M., & Riener, R. (2025). Assessment of monocular human pose estimation models for clinical movement analysis. Scientific Reports, 15, 38767. https://doi.org/10.1038/s41598-025-22626-7

### Research Area

Human Pose Estimation / Biomechanics / Clinical Movement Analysis / Computer Vision

### Main Question

How accurately and efficiently can monocular markerless human pose estimation models measure human movement compared with traditional optical motion capture systems?

### Method

The researchers evaluated 11 open-source pose estimation methods using the Physio2.2M dataset.

The dataset contains approximately 2.2 million RGB frames collected from 25 participants performing physical exercises alongside marker-based motion capture measurements.

The researchers compared joint-position errors, knee and elbow angles, measurement precision, and inference speed.

### Key Findings

The mean absolute error for two-dimensional knee-angle measurements ranged from 9.3 to 21.9 degrees.

For two-dimensional elbow-angle measurements, the error ranged from 21.5 to 28.9 degrees.

Direct pose estimation methods achieved inference speeds between 25 and 200 frames per second on the study's hardware.

The results demonstrate that measurement accuracy varies considerably between models.

### Relevance to MIRA

This paper directly supports MIRA's comparative evaluation of MediaPipe and OpenPose.

MIRA similarly investigates joint-angle measurements, processing performance, and measurement reliability using camera-based pose estimation.

The study also supports investigating how errors in body landmark measurements may influence subsequent biomechanical calculations.

### My Notes

- Pose estimation accuracy should be evaluated rather than assumed.
- Different models may produce different joint-angle measurements from the same movement.
- Processing speed and measurement accuracy should be evaluated separately.
- Camera perspective and occlusion are important limitations.
- MIRA should distinguish experimental measurement errors from differences between models.


## Paper 7 – Validation of OpenCap: A Low-Cost Markerless Motion Capture System for Lower-Extremity Kinematics During Return-to-Sport Tasks

### Citation

[Validation of OpenCap](https://pubmed.ncbi.nlm.nih.gov/38905926/)

Turner, J. A., Chaaban, C. R., & Padua, D. A. (2024). Validation of OpenCap: A low-cost markerless motion capture system for lower-extremity kinematics during return-to-sport tasks. Journal of Biomechanics, 171, 112200. https://doi.org/10.1016/j.jbiomech.2024.112200

### Research Area

Markerless Motion Capture / Sports Biomechanics / Lower-Extremity Kinematics

### Main Question

How accurately can an affordable smartphone-based motion capture system measure lower-extremity joint movements during return-to-sport activities?

### Method

The researchers evaluated OpenCap by comparing its estimated lower-extremity kinematics with measurements obtained from an established optical motion capture system.

The evaluation focused on movements associated with return-to-sport activities.

### Key Findings

The study provides an experimental evaluation of affordable camera-based motion capture for sports biomechanics.

It highlights the importance of validating estimated joint movements against an established reference system before using them for biomechanical assessment.

### Relevance to MIRA

This paper supports MIRA's investigation of camera-based biomechanical measurements in sports applications.

MIRA similarly evaluates joint-angle measurements during physical activity and investigates differences between pose estimation methods.

Unlike OpenCap, MIRA's current biomechanical implementation uses two-dimensional measurements and a simplified hip-torque model.

### My Notes

- Consumer cameras provide an accessible approach to movement analysis.
- Sports movements are an important application of markerless motion capture.
- Reference measurements are necessary when evaluating accuracy.
- MIRA should account for differences between rehabilitation and sports movements.
- Two-dimensional and three-dimensional measurements should not be treated as equivalent.


## Paper 8 – Reliability Assessment of Markerless Technologies in Biomechanical Motion Analysis: A Performance Comparison

### Citation

[Reliability Assessment of Markerless Technologies in Biomechanical Motion Analysis](https://doi.org/10.3389/fspor.2025.1712332)

Balci, I. C., Sayin, I., Salturk, S., Gursoy, R., Ozsoy, U., Dogru, H. C., Akca, G., Eraslan, A., Sahin, O., Demircali, A. A., & Uvet, H. (2026). Reliability assessment of markerless technologies in biomechanical motion analysis: A performance comparison. Frontiers in Sports and Active Living, 7, 1712332. https://doi.org/10.3389/fspor.2025.1712332

### Research Area

Markerless Motion Capture / Biomechanics / Human Pose Estimation / Measurement Reliability

### Main Question

How reliably can different markerless motion capture technologies measure human movement compared with traditional marker-based motion capture?

### Method

The researchers compared several markerless technologies, including StereoLabs ZED 2i, MediaPipe 2D and 3D, and YOLOv8 Pose.

An OptiTrack marker-based motion capture system was used as the reference.

One participant performed controlled upper- and lower-limb movements.

The researchers evaluated agreement using intraclass correlation coefficients and Bland-Altman analysis.

### Key Findings

The multi-camera StereoLabs ZED 2i configuration achieved an intraclass correlation coefficient of 0.92.

The single stereo-camera configuration achieved a coefficient of 0.88, while MediaPipe 2D achieved 0.85.

The findings indicate that measurement reliability depends on the selected technology and experimental configuration.

### Relevance to MIRA

This paper directly supports MIRA's investigation of markerless pose estimation reliability.

MIRA compares MediaPipe and OpenPose to determine how differences in estimated body landmarks influence joint-angle measurements and simplified biomechanical calculations.

The study also provides motivation for evaluating measurement reliability before using pose estimation outputs in downstream biomechanical models.

### My Notes

- Different markerless technologies can produce different movement measurements.
- MediaPipe 2D demonstrates potential for accessible biomechanical analysis.
- Reference measurements are important when evaluating reliability.
- Results obtained under controlled conditions may not generalize to more complex movements.
- MIRA should document the limitations of its experimental sample and biomechanical assumptions.


## Paper 9 – Validation of Single-Camera MediaPipe BlazePose for Knee Joint Angle Measurement Across Multiple Functional Tasks

### Citation

[Validation of Single-Camera MediaPipe BlazePose for Knee Joint Angle Measurement Across Multiple Functional Tasks](https://pubmed.ncbi.nlm.nih.gov/42976294/)

Yue, X., Gu, Y., & Yu, B. (2026). Validation of single-camera MediaPipe BlazePose for knee joint angle measurement across multiple functional tasks: Concurrent validity, interrater reliability, and exploratory test-retest reliability study. JMIR Rehabilitation and Assistive Technologies, 13, e102399. https://doi.org/10.2196/102399

### Research Area

Human Pose Estimation / Rehabilitation / Joint-Angle Measurement / Biomechanical Validation

### Main Question

How reliably can single-camera MediaPipe BlazePose estimate knee joint angles across different functional movements?

### Method

The researchers evaluated MediaPipe BlazePose Heavy using recordings of 15 healthy adults.

Participants performed squats, sit-to-stand movements, and single-leg stance exercises.

Static knee-angle estimates were compared with goniometer-set positions, while dynamic measurements were compared with Kinovea video annotations.

The evaluation included mean absolute error, root mean square error, measurement availability, and intraclass correlation coefficients.

### Key Findings

MediaPipe produced usable dynamic measurements for 84.3% of the evaluated observations.

Measurement agreement varied considerably between movement types, with squats demonstrating stronger agreement than single-leg stance.

Static measurements produced a root mean square error of 15.49 degrees.

The findings highlight the importance of landmark detection quality and movement-specific validation.

### Relevance to MIRA

This paper is directly relevant to MIRA's implementation of MediaPipe for joint-angle measurements.

MIRA similarly uses landmark visibility filtering to reduce the inclusion of unreliable measurements.

The study supports MIRA's decision to evaluate measurement availability alongside MAE, RMSE, and computational performance.

It also provides context for understanding why different movements may produce different levels of measurement reliability.

### My Notes

- Measurement availability and measurement accuracy are different evaluation criteria.
- Landmark confidence thresholds can influence experimental results.
- MediaPipe performance may vary depending on movement complexity.
- Missing measurements should be documented rather than treated as zero.
- Joint-angle conventions must be consistent when comparing different measurement systems.
- MIRA should not treat camera-based measurements as clinically validated without further investigation.
