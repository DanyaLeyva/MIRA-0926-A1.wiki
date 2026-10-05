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