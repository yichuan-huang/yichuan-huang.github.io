---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download CV (PDF)](https://raw.githubusercontent.com/yichuan-huang/Yichuan-Huang-CV/main/Yichuan-Huang-CV.pdf)

Education
======
* **BEng in Electrical and Electronic Engineering**, University of Nottingham, Nottingham, United Kingdom, 2025--2027
* **BEng in Electrical and Electronic Engineering**, University of Nottingham Ningbo China, Ningbo, China, 2023--2027

Experience
======
* **Research Assistant**, Tsinghua University, Department of Automation, Beijing, China, Jul. 2026--Oct. 2026
  * *Supervisor: Prof. [Keyou You](https://www.au.tsinghua.edu.cn/en/info/1075/3331.htm).*
  * Developed procedures for an AI-driven control agent to diagnose and classify control problems from system responses. The agent designs controllers from system descriptions written by non-experts.
  * Designed small-amplitude, reversible experiments with safety limits on inputs and states.
  * Extracted controller-relevant features from experimental responses and used them to select and tune controllers without full system identification.
  * Implemented conservative controller synthesis, interactive closed-loop simulation, and performance evaluation. Integrated these modules into a prototype for controller design and validation.

* **Research Assistant (Remote)**, Tsinghua University, Department of Automation, Beijing, China, Sep. 2025--Feb. 2026
  * *Supervisor: Prof. [Keyou You](https://www.au.tsinghua.edu.cn/en/info/1075/3331.htm).*
  * Built and debugged MuJoCo environments for autonomous harvesting and flower picking in unstructured settings, using a Franka Panda arm to simulate pick-and-place tasks.
  * Trained Soft Actor-Critic (SAC) and Truncated Quantile Critics (TQC) policies and compared training stability, robustness, and generalisation across simulated manipulation scenarios.
  * Observed catastrophic forgetting in SAC under some training configurations and analysed how the policies differed in stability and knowledge retention.
  * Built a custom 2-DOF robotic arm environment to study sim-to-sim transfer. Analysed how limited motion-capture support constrained tracking accuracy and transfer evaluation.
  * In the tested simulation setup, the training pipeline achieved a 100% task success rate and a cumulative reward of 25+ within about 1 million training steps.

* **Visiting Undergraduate Student**, Shenzhen Research Institute of Big Data, Shenzhen, China, Jun. 2025--Aug. 2025
  * *Supervisor: Assoc. Prof. [Ruoyu Sun](https://www.sribd.cn/en/teacher/934).*
  * Reviewed large language model (LLM) post-training research on synthetic continued pre-training, catastrophic forgetting during fine-tuning, and knowledge retention.
  * Studied synthetic data generation methods including EntiGraph and examined the use of the MoFo optimiser to improve knowledge retention during fine-tuning.
  * Set up local environments for open-source LLMs, including GPT-OSS, and tested deployment and inference workflows.

* **Research Assistant (Onsite & Remote)**, Xi'an Jiaotong University, Bioinspired Engineering & Biomechanics Center, Xi'an, China, Jul. 2024--Jan. 2026
  * *Supervisors: Prof. [Feng Xu](https://faculty.xjtu.edu.cn/fengxu/zh_CN/zhym/978019/list/index.htm) and Asst. Prof. [Bin Li](https://bebc.xjtu.edu.cn/info/1020/3791.htm).*
  * Collaborated on OsteoSight, a system for label-free virtual fluorescence staining and biophysics-anchored osteogenic fate inference from conventional microscopy images.
  * Contributed to training and debugging models for a contrastive learning pipeline that reconstructs YAP, F-actin, and nuclear signals from label-free microscopy images.
  * Tested image translation and generative models for virtual staining. Compared their outputs against baselines including CycleGAN, assessing morphology preservation, geometric consistency, subcellular structure reconstruction, and visual fidelity.
  * Co-authored the manuscript “OsteoSight: Label-Free Cell Osteogenic Fate Inference from Conventional Microscopy”. The framework achieved a 90.69% F1-score for osteogenic fate inference across the tested microscopy modalities, donor age groups, and cell types. WSCON was warm-started using 156 pixel-aligned DIC–fluorescence pairs, then adapted using 2,106 unpaired wide-field phase-contrast images.
  * Explored biomedical image preprocessing and enhancement with generative models including Stable Diffusion and FLUX. Deployed an interactive demo on Hugging Face Spaces for image enhancement and domain adaptation experiments.

* **Intern (Remote)**, University of Science and Technology of China, Hefei, China, May 2024--Jul. 2024
  * *Supervisor: Prof. [Wei Sun](https://www.linkedin.com/in/wei-s-6058b323/).*
  * Trained and tuned a ResNet-50 image classifier that achieved over 80% accuracy.
  * Discretised CarRacing's continuous action space, then implemented and trained a Deep Q-Network (DQN) agent that reached a peak mean reward of nearly 900.
  * Built a multimodal workflow that retrieves and filters images by matching text queries against descriptions generated by Claude Sonnet 3.

Selected Projects
======
* **AirWrite (Programming Robots through Gesture Recognition)**, Individual Final-Year Project, University of Nottingham, 2026--Present
  * *Supervisor: Prof. [Steve Greedy](https://www.nottingham.ac.uk/engineering/departments/eee/people/steve.greedy).*
  * Implemented RGB video capture and used FAH-S hand pose estimates to recognise gestures.
  * Compared smoothing filters and selected the One Euro filter with an exponential moving average.

Research Output
======
* **OsteoSight: Label-Free Cell Osteogenic Fate Inference from Conventional Microscopy**
  * *Co-author of a manuscript in the submission and review process.*

Awards
======
* **Scholarships**, University of Nottingham Ningbo China
  * University Academic Excellence Scholarship (Provost's Scholarship), 2023–2024 and 2024–2025.
  * Zhejiang Provincial Scholarship, 2024.

Technical Skills
======
* **Robotics & Control**: ROS, MuJoCo, STM32, Robotic Manipulation, Controller Design
* **AI & Agents**: PyTorch, Reinforcement Learning, Computer Vision, LLM Integration
* **Programming & Tools**: Python, C/C++, MATLAB/Simulink, Linux, Git, Docker
