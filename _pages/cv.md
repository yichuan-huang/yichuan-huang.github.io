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
  * Developed a Python backend using FastAPI and a React interface to record ordered drawing strokes from RGB video. A calibrated thumb–index pinch determines pen state, and the midpoint between the fingertips defines the drawing position.
  * Implemented timestamped recording, offline replay, and pen-state scoring. Compared hand trackers and smoothing methods on recorded clips. The median tracking rate was 30.1 fps in a 23.5 s development run at 720p.
  * Planned work includes evaluation on held-out recordings and reproduction of the captured drawings in robot simulation.

* **Two-Switch Forward Converter**, Energy Conditioning Group Design Project, 2026
  * Developed ideal and non-ideal PLECS models of a two-switch forward converter. The non-ideal model included semiconductor conduction losses, winding resistance, and capacitor equivalent series resistance.
  * Non-ideal open-loop simulations yielded mean output voltages of 7.46 V at 2 Ω and 8.95 V at 20 Ω. The corresponding peak-to-peak ripple was 68 mV and 70 mV, respectively.
  * Modelled Type I and Type III voltage-loop compensation for DC and rectified AC inputs.

* **Pulse Oximeter Prototype**, Electronic Systems Group Design Project, 2025--2026
  * Designed and prototyped the analogue signal-conditioning circuit on a breadboard. Examined the red and infrared channel waveforms using an oscilloscope.
  * Implemented the CPLD clock divider and UART receiver control in Quartus. Resolved a receiver timing fault during integration by replacing the counter following the shift register with a flip-flop.
  * Implemented timer-triggered dual-ADC acquisition with DMA and developed STM32 firmware to separate alternating red and infrared photoplethysmography samples and estimate pulse rate and SpO₂. Contributed to prototype integration.

* **Autonomous Line-Following Vehicle**, Applied Electrical and Electronic Engineering Construction Project, University of Nottingham Ningbo China, 2024--2025
  * Co-developed weighted processing of eight-channel optical sensor data and PID line-following firmware. Configured Arduino speed and target settings and contributed to software for the MPU-6050 motion sensor and Bluetooth control.
  * The team integrated a Raspberry Pi and OpenCV for track and template detection and documented two successive track runs.

Research Output
======
* **OsteoSight: Label-Free Cell Osteogenic Fate Inference from Conventional Microscopy**
  * Co-author of a manuscript in the submission and review process.

Awards
======
* **Scholarships**, University of Nottingham Ningbo China
  * University Academic Excellence Scholarship (Provost's Scholarship), 2023--2024 and 2024--2025
  * Zhejiang Provincial Scholarship, 2024

Skills
======
* **Languages & Tools**: Python, C/C++, MATLAB/Simulink, CMake, Git, Linux/Shell, Docker
* **AI Engineering**: PyTorch, Computer Vision, LLM Integration (APIs/Prompting), Applied Reinforcement Learning, NumPy, pandas, Matplotlib, scikit-learn, XGBoost
* **Embedded & Robotics**: STM32, ROS, Raspberry Pi, Arduino, LTspice, FPGA (Verilog), PID Control, MuJoCo
