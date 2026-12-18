---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 🧑‍🎓 About me

I am Shangke Lyu （吕尚可）, an Assistant Professor in Nanjing University. I obtained my Ph.D. degree from Nanyang Technological University under the supervision of Prof. Chien Chern Cheah (IEEE Fellow). After that, I joined the Hangzhou Innovation Institute of Beihang University as a Postdoctoral Fellow, working with Prof. Lei Guo (Academician of the Chinese Academy of Sciences). From September 2022 to August 2025, I was a Research Assistant/Associate Professor at Westlake University. Since September 2025, I have been with the School of Robotics and Automation, Nanjing University.

# 🪧Research interests

My research sits at the intersection of robotics, control theory, and machine learning, with a focus on ensuring **trustworthy, transparent, and explainable robot motion behavior generation** through a combination of data-driven learning and model-based optimal control. My research interests span the fields of robot motion control, reinforcement learning, and autonomous behavior generation in open world  (e.g., Diffusion Policy, VLA, World Model), with applications to legged robot locomotion, human-robot interaction and embodied AI. We are actively looking for
- Phd Student
- Master Student
- Interns
- Collaboration
  
If you are interested in my reseach, feel free to drop me an email at shangke_lyu@nju.edu.cn.


# 🔥 News
- *2026.09*: &nbsp; 🎉 One paper has been accepted by NeurIPS 2026! Congratulations to my collaborator Runze Li, Hongyin Zhang and all the co-authors.
- *2026.08*: &nbsp; I will serve as an Associate Editor for ICRA2027@ Seoul, South Korea.
- *2026.07*: &nbsp; I will serve as an Associate Editor for IEEE Robotics and Automation Letters (RA-L).
- *2026.06*: &nbsp; 🎉 One paper has been accepted by IROS 2026! Congratulations to my collaborator Ning Liu and all the co-authors.
- *2026.05*: &nbsp; 🎉 One paper has been accepted by CASE 2026! Congratulations to my collaborator Wei Xiao and all the co-authors.
- *2026.05*: &nbsp; 🎉 One paper has been accepted by ICML 2026! Congratulations to my collaborator Zirui Ge, Pengxiang Ding and all the co-authors.
- *2026.02*: &nbsp; 🎉 One paper has been accepted by CVPR 2026! Congratulations to my collaborator Minghui Lin and all the co-authors.
- *2026.01*: &nbsp; 🎉 One paper has been accepted by ICRA 2026! Congratulations to my collaborator Zhefei Gong and all the co-authors.
- *2025.11*: &nbsp; 🎉 One paper has been accepted by AAAI 2026! Congratulations to my collaborator Jian Song and all the co-authors.
- *2025.09*: &nbsp; I will serve as an Associate Editor for ICRA2026@ Vienna, Austria.

# 📖 Educations
- *2014.08 - 2019.03*, PhD, Nanyang Technological University, Singapore.
- *2010.09 - 2014.06*, Bachelor, Sichuan University, China. 

# 🏫 Work experiences
- *2025.09 - now*, Assistant Professor, Nanjing University, China.
- *2022.09 - 2025.08*, Research Assistant/Associate Professor, Westlake University, China.
- *2019.09 - 2022.09*, Postdoctoral Fellow, Hangzhou Innovation Institute of Beihang University, China.
- *2018.09 - 2019.06*, Research Fellow, Nanyang Technological University, Singapore.

# 🏅 Honors and Awards
- *07/2018* **Best Paper Award Finalists**, by The 2018 IEEE/ASME International Conference on Advanced Intelligent Mechatronics (AIM).
- *06/2016* **Best Conference Paper Award**, by The 2016 IEEE International Conference on Real-time Computing and Robotics (RCAR).

# 📝 Selected Publications 

"†" equal contribution

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS2026</div><img src='images/Neurips.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[World-value-action model: Implicit planning for vision-language-action systems] 

Runze Li, Hongyin Zhang, Junxi Jin, Qixin Zeng, Zifeng Zhuang, Yiqi Tang, **Shangke Lyu**, Donglin Wang

Conference on Neural Information Processing Systems (NeurIPS), 2026

- The proposed World-Value-Action (WAV) model enables implicit planning in VLA systems via latent-space inference, significantly improving long-horizon task success, generalization, and robustness.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CASE2026</div><img src='images/case2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Learning Robotic Policy with Imagined Transition: Mitigating the Trade-off between Robustness and Optimality] 

Wei Xiao, **Shangke Lyu**, Zhefei Gong, Renjie Wang, Donglin Wang

IEEE International Conference on Automation Science and Engineering (CASE), 2026.

- To resolve the optimality-robustness trade-off in quadrupedal RL, we propose a two-stage framework incorporating disturbance-free "imagined transitions" as reference inputs, which aligns policy actions, accelerates training, and reduces tracking errors under disturbances.  
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR2026</div><img src='images/CVPR2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[HiF-VLA: Hindsight, Insight and Foresight through Motion Representation for Vision-Language-Action Models] 

Minghui Lin, Pengxiang Ding, Shu Wang, Zifeng Zhuang, Yang Liu, Xinyang Tong, Wenxuan Song, **Shangke Lyu**, Siteng Huang, Donglin Wang

IEEE/CVF Conference on Computer Vision and Pattern Recognition(CVPR), 2026.

- We propose HiF-VLA (Hindsight, Insight,and Foresight for VLAs), a unified framework that leverages motion for bidirectional temporal reasoning.  
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICRA2026</div><img src='images/ICRA2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Robust Online Residual Refinement via Koopman-Guided Dynamics Modeling] 

Zhefei Gong, **Shangke Lyu**, Pengxiang Ding, Wei Xiao, Donglin Wang

The IEEE International Conference on Robotics and Automation (ICRA), 2026.

- We introduce KORR (Koopman-guided Online Residual Refinement), a simple yet effective framework that conditions residual corrections on Koopman-predicted latent states, enabling globally informed and stable action refinement.  
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IROS2025</div><img src='images/iros2025_cover.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Integrating Trajectory Optimization and Reinforcement Learning for Quadrupeda Jumping with Terrain-Adaptive Landing] 

Renjie Wang, **Shangke Lyu**, Xin Lang, Wei Xiao, Donglin Wang, 

IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2025.

- This work proposes a safe landing framework that achieves adaptive landing on rough terrains by combining Trajectory Optimization (TO) and Reinforcement
Learning (RL) together.  
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV2025</div><img src='images/ICCV2025.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CARP: Visuomotor Policy Learning via Coarse-to-Fine Autoregressive Prediction] 

Zhefei Gong, Pengxiang Ding, **Shangke Lyu**, Siteng Huang, Mingyang Sun, Wei Zhao, Zhaoxin Fan, Donglin Wang, 

IEEE/CVF International Conference on Computer Vision (ICCV), 2025.

- In this paper, we introduce Coarseto-Fine AutoRegressive Policy (CARP), a novel paradigm for visuomotor policy learning that redefines the autoregressive action generation process as a coarse-to-fine. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR2025</div><img src='images/ICLR2025.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Gevrm: Goal-expressive Video Generation Model for Robust Visual Manipulation] 

Hongyin Zhang, Pengxiang Ding, **Shangke Lyu**, Ying Peng, Donglin Wang,

International Conference on Learning Representations (ICLR), 2025.

-  We propose a novel closed-loop VLA method GEVRM that integrates the classic internal model control (IMC) principle to enhance the robustness of robot visual manipulation.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NREE2025</div><img src='images/NRE2025.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[The robotic guide dog for individuals with visual impairments] 

**Shangke Lyu**, Zhengyu Wei, Donglin Wang,

Nature Review Electrical Engineering, vol.2, no.1, pp.9-10, 2025.

-  The development of robotic guide dogs is crucial to improve the independence and mobility of people with limited vision, offering a safer and more efficient alternative to traditional aids. Here we highlight our Robotic Guide Dog system, focusing on its technological framework and discussing 
challenges encountered during commercialization.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICRA2025</div><img src='images/ICRA2025.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[QUART-Online: Latency-Free Multimodal Large Language Model for Quadruped Robot Learning] 

Xinyang Tong, Pengxiang Ding, Yiguo Fan, Donglin Wang, Wenjie Zhang, Can Cui, Mingyang Sun, Han Zhao, Hongyin Zhang, Yonghao Dang, Siteng Huang, **Shangke Lyu**, 

The IEEE International Conference on Robotics and Automation (ICRA), 2025.
-  We introduce a novel latency-free quadruped MLLM model, dubbed QUARTOnline, designed to enhance inference efficiency without degrading the performance of the language foundation model.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RAL2025</div><img src='images/algorithm_frame.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Koopman-based Robust Learning Control with Extended State Observer] 

**Shangke Lyu†**, Xin Lang†, Donglin Wang,

IEEE Robotics and Automation Letters, vol. 10, no. 3, pp. 2303-2310, 2025.

- In this paper, we propose a robust active learning (RAL) control method designed to optimize data efficiency during model learning while ensuring robust and precise control during task execution.  
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TASE2025-1</div><img src='images/TASE2025_1.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Toward Air Operation Aerial Manipulator Control with a Refined AntiDisturbance Architecture] 

**Shangke Lyu**, Yu Zhang, Jianliang Wang, Chien Chern Cheah, Xiang Yu, 

IEEE Transactions on Automation Science and Engineering,vol. 22, pp. 4076-4091, 2025.

- In this paper, a refined anti-disturbance control architecture is proposed for the decentralized aerial manipulator model, where various disturbances with different mathematical properties are well explored and tackled according to their positions and effects acting on the system.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TASE2025-2</div><img src='images/TASE2025_2.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Precise end-effector control for an aerial manipulator under composite disturbances: Theory and experiments] 

Meng Wang†, **Shangke Lyu†**, Qianyuan Liu, Ziqi Yang, Kexin Guo, Xiang Yu, 

IEEE Transactions on Automation Science and Engineering, vol. 22, pp. 4006-4021, 2025.

- In this paper,a joint velocity planner is proposed to handle the base-floating disturbance in kinematics loop, while NN assisted DOB is adopted to handel the uncertainties in dynamics level.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RSS2024</div><img src='images/RSS2024_c.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RL2AC: Reinforcement Learning-based Rapid Online Adaptive Control for Legged Robot Robust Locomotion] 

**Shangke Lyu**, Xin Lang, Han Zhao, Hongyin Zhang, Pengxiang Ding, Donglin Wang,

Robotics: Science and Systems(RSS), 2024.

- In this paper, we seek to ascertain the control mechanism behind the locomotion RL policy, from which we propose a new RL based Rapid onLine Adaptive Control (RL2AC) algorithm to complementarily combine the RL policy and the adaptive control together.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TSMCS2024</div><img src='images/TSMCS2024.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A New Observer for Perspective Vision Systems with Partially Uncertain Linear Motion Parameters] 

**Shangke Lyu**, Xiaoyu Ma, Jianliang Wang, Zhitao Wang, Jianzhong Qiao, Yukai Zhu

IEEE Transactions on Systems, Man, and Cybernetics: Systems, vol. 54, no. 10, pp. 5936-5948, 2024.

- In this article, we consider the depth estimation problem for the perspective vision system in the case that the camera angular velocities are accurate, while partial camera linear velocities are contaminated by some disturbances.
</div>
</div>


<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">CEP2024</div><img src='images/CEP2024_c.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Coordinated Framework of Aerial Manipulator for Safe and Compliant Physical Interaction] 

Qianyuan Liu, **Shangke Lyu**, Kexin Guo, Jianliang Wang, Xiang Yu, Lei Guo,

Control Engineering Practice, vol.146, 2024.

- This paper proposes a coordinated interactive framework for aerial manipulators to achieve safe and compliant interaction when physically contacting the surroundings.
</div>
</div> -->

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TASE2024</div><img src='images/TASE2024.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Contact Force Estimation of Robot Manipulators With Imperfect Dynamic Model: On Gaussian Process Adaptive Disturbance Kalman Filter] 

Yanran Wei, **Shangke Lyu**, Wenshuo Li, Xiang Yu, Zidong Wang, Lei Guo,

IEEE Transactions on Automation Science and Engineering, vol. 21, no. 3, pp. 3524-3537, 2024.

- In this article, we consider the depth estimation problem for the perspective vision system in the case that the camera angular velocities are accurate, while partial camera linear velocities are contaminated by some disturbances.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IROS2024</div><img src='images/IROS2024.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[GeRM: A Generalist Robotic Model with Mixture-of-experts for Quadruped Robot] 

Wenxuan Song, Han Zhao, Pengxiang Ding, Can Cui, **Shangke Lyu**, Yaning Fan, Donglin Wang,

IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2024.

- In this article,  we develop the Generalist Robotic Model (GeRM) to utilizes a Mixture-of-Experts architecture to enhance multi-task learning in quadruped robots, optimizing data utilization through offline reinforcement learning.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IROS2023</div><img src='images/IROS2023.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Composite Control Strategy for Quadruped Robot by Integrating Reinforcement Learning and Model-Based Control] 

**Shangke Lyu**, Han Zhao, Donglin Wang,

IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2023.

- In this paper, the proposed model-based controller is able to rectify the gait commands generated by DRL based on the system dynamic model so as to enhance the robustness of the quadruped robot and alleviate the sim-to-real problem.
</div>
</div>

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">TAES2023</div><img src='images/TAES2023.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Quadrotor UAV: Collision Resilience Behaviors] 

Dadong Fan, Kexin Guo, **Shangke Lyu**, Xiang Yu, Lihua Xie, Lei Guo,

IEEE Transactions on Aerospace and Electronic Systems, vol. 59, no. 3, pp. 2092-2104, 2023.

- In this article, a safety control scheme for quadrotor is proposed to guarantee collision resilience like flying insects.
</div>
</div> -->

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">THM2022</div><img src='images/THM2022.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Interaction Task Motion Learning for Human-Robot Interaction Control] 

**Shangke Lyu**, Muthuchamy Selvaraj Nithish, Chien Chern Cheah,

IEEE Transactions on Human-Machine Systems, vol. 52, no. 5, pp.894-906, 2022.

- In this article, a task learning approach is proposed for human–robot interaction systems, where the motion behaviors demonstrated by humans can thus be acquired by the robot by seeking the appropriate task parameters of the dynamic potential energy function.
</div>
</div>

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIM2022</div><img src='images/TIM2022.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Compensation Filtering for Spacecraft Attitude Estimation Using Error-Covariance Reconstruction] 

Zhenbin Qiu, Jianchun Zhang, **Shangke Lyu**,

IEEE Transactions on Instrumentation and Measurement, vol. 71, pp.1-10, 2022.

- This article proposes a new scheme to reconstruct the error covariance matrix to minimize this truncation error. 
</div>
</div> -->

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICUAS2021</div><img src='images/ICUAS2021.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Design of an Aerial Manipulator System Applied to Capture Missions] 

Wenyu Zhang, Qianyuan Liu, Meng Wang, Jindou Jia, **Shangke Lyu**, Kexin Guo, Xiang Yu, Lei Guo,

International Conference on Unmanned Aircraft Systems (ICUAS), 2021.

- This paper proposes the design of an aerial manipulator system for capture missions. 
</div>
</div> -->


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE-TCST2020</div><img src='images/TCST2020.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Human-Robot Interaction Control Based on a General Energy Shaping Method] 

**Shangke Lyu**, Chien Chern Cheah,

IEEE Transactions on Control Systems Technology, vol. 28, no. 6, pp. 2445-2460, 2020.

- In this article, a general HRI control framework is proposed for the scenario of the human and robot coexisting in the same workspace.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Automatica2020</div><img src='images/Auto2020.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Data-driven Learning for Robot Control With Unknown Jacobian]

**Shangke Lyu**, Chien Chern Cheah,

Automatica, vol. 120, pp.109-120, 2020.

- In this paper, a NN based data driven offline learning algorithm and an online learning controller are proposed, which are combined in a complementary way.
</div>
</div>

# ✍️ Professional activities

- Associate Editor, the 5th International Symposium on Autonomous System, 2021.
- Session Chair of robot motion control and decision-making, the 5th International Symposium on Autonomous System, 2021.
- Manuscript Reviewer: Automatica, IEEE TMech, IEEE TCST, IEEE TSMC-Systems, IEEE TCyber, IEEE TASE, IEEE RAL, JFR, ICRA, IROS, CASE, ROBIO, CDC, ACC, ICUAS, MED, ICCA, ICARCV, ICML, NeurIPS.
