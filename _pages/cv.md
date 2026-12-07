---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **BEng in Electrical and Electronic Engineering**, University of Nottingham, Nottingham, United Kingdom, 2025--2027
* **BEng in Electrical and Electronic Engineering**, University of Nottingham Ningbo China, Ningbo, China, 2023--2027

Experience
======
* **Research Assistant**, Tsinghua University, Department of Automation, Beijing, China, Jul. 2026--Oct. 2026
  * Supervisor: [Prof. Keyou You](https://www.au.tsinghua.edu.cn/en/info/1075/3331.htm)
  * Helped develop an AI-driven control agent that automates controller design from system descriptions written by non-experts.
  * Developed procedures to diagnose and classify control problems from system responses. Designed small-amplitude, reversible experiments with safety limits on inputs and states.
  * Extracted controller-relevant features from experimental responses and used them to select and tune controllers, bypassing full system identification.
  * Implemented conservative controller synthesis, interactive closed-loop simulation, and performance evaluation. Integrated the modules into a prototype that takes a problem description through controller design and validation.

* **Research Assistant (Remote)**, Tsinghua University, Department of Automation, Beijing, China, Sep. 2025--Feb. 2026
  * Supervisor: [Prof. Keyou You](https://www.au.tsinghua.edu.cn/en/info/1075/3331.htm)
  * Built and debugged MuJoCo environments for autonomous harvesting and flower picking in unstructured settings, using a Franka Panda arm to simulate pick-and-place tasks.
  * Trained Soft Actor-Critic (SAC) and Truncated Quantile Critics (TQC) policies and compared training stability, robustness, and generalisation across simulated manipulation scenarios.
  * Observed catastrophic forgetting in SAC under some training configurations and analysed policy stability and knowledge retention to understand differences between the strategies.
  * Built a custom 2-DOF robotic arm environment to study sim-to-sim transfer. Analysed how limited motion-capture support constrained tracking accuracy and transfer evaluation.
  * Reached 100% task success and a cumulative reward of 25+ within about 1 million training steps in the tested setup.

* **Visiting Undergraduate Student**, Shenzhen Research Institute of Big Data, Shenzhen, China, Jun. 2025--Aug. 2025
  * Supervisor: [Assoc. Prof. Ruoyu Sun](https://sds.cuhk.edu.cn/en/teacher/628)
  * Reviewed large language model (LLM) post-training research on synthetic continued pre-training, catastrophic forgetting during fine-tuning, and knowledge retention.
  * Studied synthetic data generation methods including EntiGraph and examined the MoFo optimiser as a way to reduce catastrophic forgetting and improve knowledge retention during fine-tuning.
  * Set up local environments for open-source LLMs, including GPT-OSS, and tested deployment and inference workflows.

* **Research Assistant (Onsite & Remote)**, Xi'an Jiaotong University, Bioinspired Engineering & Biomechanics Center, Xi'an, China, Jul. 2024--Jan. 2026
  * Supervisors: [Prof. Feng Xu](https://bebc.xjtu.edu.cn/info/1053/2248.htm); [Asst. Prof. Bin Li](https://bebc.xjtu.edu.cn/info/1020/3791.htm)
  * Contributed to OsteoSight, a label-free virtual fluorescence staining and biophysics-anchored osteogenic fate inference system for conventional microscopy images.
  * Helped develop a contrastive learning pipeline for virtual fluorescence staining to reconstruct YAP, F-actin, and nuclei signals from label-free microscopy images. Contributed to model training, debugging, and evaluation.
  * Tested image translation and generative models for virtual staining. Compared outputs with baselines including CycleGAN on morphology preservation, geometric consistency, subcellular structure reconstruction, and visual fidelity.
  * Co-authored the manuscript "OsteoSight: Label-Free Cell Osteogenic Fate Inference from Conventional Microscopy". The framework achieved a 90.69% F1-score for osteogenic fate inference across the tested microscopy modalities, donor age groups, and cell types. WSCON was warm-started using 156 pixel-aligned DIC–fluorescence pairs, then adapted using 2,106 unpaired wide-field phase-contrast images.
  * Explored biomedical image preprocessing and enhancement with generative models including Stable Diffusion and FLUX. Deployed an interactive demo on Hugging Face Spaces for image enhancement and domain adaptation experiments.

* **Intern (Remote)**, University of Science and Technology of China, Hefei, China, May 2024--Jul. 2024
  * Supervisor: Prof. Wei Sun
  * Trained and tuned a ResNet-50 image classifier that achieved over 80% accuracy.
  * Discretised CarRacing's continuous action space, then implemented and trained a Deep Q-Network (DQN) agent that reached a peak mean reward of nearly 900.
  * Built a multimodal image retrieval workflow with Claude Sonnet 3. It matches user queries against model-generated image descriptions to retrieve and filter images.

Selected Projects
======
* **AirWrite (Programming Robots through Gesture Recognition)**, Individual Final-Year Project, University of Nottingham, 2026--Present
  * Built a Python backend with FastAPI and a React workbench for capturing ordered drawing strokes from an RGB camera. A calibrated thumb–index pinch controls pen state, and the fingertip midpoint traces each stroke.
  * Implemented timestamped capture, offline replay, and scoring for pen-state events. Compared hand trackers and stroke smoothing on recorded clips. A 23.5 s development run at 720p reached a median tracking rate of 30.1 fps.
  * The next milestones are evaluation on held-out recordings and reproducing captured drawings in robot simulation.

* **Two-Switch Forward Converter**, Energy Conditioning Group Design Project, 2026
  * Built PLECS models of a two-switch forward converter with ideal components and with semiconductor losses, winding resistance, and capacitor equivalent series resistance.
  * In non-ideal open-loop simulations, the mean output was 7.46 V at a 2 Ω load and 8.95 V at a 20 Ω load. The corresponding peak-to-peak ripple was 68 mV and 70 mV.
  * Modelled Type I and Type III voltage control for DC and rectified AC inputs.

* **Pulse Oximeter Prototype**, Electronic Systems Group Design Project, 2025--2026
  * Designed and breadboarded the analogue signal-conditioning stage in Week 1. Used an oscilloscope to check waveforms from the red and infrared optical channels.
  * In Week 2, implemented the CPLD clock divider and UART receive control in Quartus. Resolved a receiver timing fault during integration by replacing a counter after the shift register with a flip-flop.
  * In Week 3, built timer-triggered dual ADC acquisition with DMA and wrote STM32 firmware. Separated the alternating red and infrared photoplethysmography samples, processed them for pulse rate and estimated SpO₂, and helped integrate the prototype.

* **Autonomous Line-Following Vehicle**, Applied Electrical and Electronic Engineering Construction Project, University of Nottingham Ningbo China, 2024--2025
  * Co-developed weighted sensor processing and PID firmware for line following with an eight-channel optical sensor. Configured speed and target settings in the Arduino interface and contributed to software for the MPU-6050 motion sensor and Bluetooth control.
  * The team integrated Raspberry Pi and OpenCV for track and template detection and logged two successive track runs.

Research Output
======
* **OsteoSight: Label-Free Cell Osteogenic Fate Inference from Conventional Microscopy**
  * Co-author; manuscript under submission/review

Awards
======
* **Scholarships**, University of Nottingham Ningbo China
  * University Academic Excellence Scholarship Winner (Provost's Scholarship), 2023--2024 and 2024--2025
  * Zhejiang Provincial Scholarship, 2024

Skills
======
* **Languages & Tools**: Python, C/C++, MATLAB/Simulink, CMake, Git, Linux/Shell, Docker
* **AI Engineering**: PyTorch, Computer Vision, LLM Integration (APIs/Prompting), Applied Reinforcement Learning, NumPy, Pandas, Matplotlib, Scikit-learn, XGBoost
* **Embedded & Robotics**: STM32, ROS, Raspberry Pi, Arduino, LTspice, FPGA (Verilog), PID Control, MuJoCo
