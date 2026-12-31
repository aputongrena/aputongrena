<div align="center">

<a href="https://github.com/aputongrena">
  <img src="./assets/header.svg" alt="Ruiqi Li (@aputongrena) — Robotics Navigation · ROS 2 · Isaac Sim · Edge Vision" width="100%" />
</a>

<br />

<sub><b>M.S. Student</b> focusing on Autonomous Mobile Robot Navigation, SLAM, Path Planning, ROS 2 Systems &amp; Real-Time Edge Perception.</sub>

<br /><br />

<a href="https://aputongrena.github.io/"><img src="https://img.shields.io/badge/Portfolio-aputongrena.github.io-10B981?style=flat-square" alt="Portfolio Website" /></a>
<a href="https://aputongrena.github.io/demos/nav-lab/"><img src="https://img.shields.io/badge/Live_Demo-6--Algo_Nav_Lab-0EA5E9?style=flat-square" alt="Interactive 6-Algorithm Path Planning Lab" /></a>
<a href="https://aputongrena.github.io/demos/dwa-viewer/"><img src="https://img.shields.io/badge/Live_Demo-DWA_Replay_Viewer-38BDF8?style=flat-square" alt="Pure Pursuit vs DWA Replay Viewer" /></a>
<a href="https://aputongrena.github.io/demos/slam-lab/"><img src="https://img.shields.io/badge/Live_Demo-2D_SLAM_Lab-14B8A6?style=flat-square" alt="Interactive 2D LiDAR SLAM Localization & Mapping Lab" /></a>

</div>

---

### Core Stack

<table>
  <tr>
    <td><b>Robotics &amp; Simulation</b></td>
    <td>
      <img src="https://img.shields.io/badge/ROS_2-Jazzy_%2F_Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2 (Jazzy / Humble)" />
      <img src="https://img.shields.io/badge/Nav2-Navigation_Stack-1F6FEB?style=flat-square" alt="Nav2" />
      <img src="https://img.shields.io/badge/Slam_Toolbox-2D_SLAM-0E7490?style=flat-square" alt="Slam Toolbox" />
      <img src="https://img.shields.io/badge/Isaac_Sim_%2F_Isaac_Lab-PhysX-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac Sim / Isaac Lab" />
      <img src="https://img.shields.io/badge/Gazebo-Harmonic-F58220?style=flat-square" alt="Gazebo" />
      <img src="https://img.shields.io/badge/DDS-CycloneDDS_%2F_FastDDS-334155?style=flat-square" alt="CycloneDDS / FastDDS" />
    </td>
  </tr>
  <tr>
    <td><b>Languages &amp; Edge AI</b></td>
    <td>
      <img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
      <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX" />
      <img src="https://img.shields.io/badge/TensorRT-FP16-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT" />
      <img src="https://img.shields.io/badge/Linux_%2F_WSL2-1E293B?style=flat-square&logo=linux&logoColor=white" alt="Linux / WSL2" />
      <img src="https://img.shields.io/badge/Jetson-Edge_Deployment-166534?style=flat-square&logo=nvidia&logoColor=white" alt="Jetson" />
    </td>
  </tr>
</table>

---

### Featured Projects

#### [`aputongrena/isaac-sweeper-ros2`](https://github.com/aputongrena/isaac-sweeper-ros2) &nbsp;[![CI](https://github.com/aputongrena/isaac-sweeper-ros2/actions/workflows/ci.yml/badge.svg)](https://github.com/aputongrena/isaac-sweeper-ros2/actions/workflows/ci.yml) &nbsp;[![Live Demo](https://img.shields.io/badge/Live_Demo-DWA_Viewer-38BDF8?style=flat-square)](https://aputongrena.github.io/demos/dwa-viewer/)

PhysX differential-drive simulation + `sudo`-free cross-process ROS 2 real-time 2D occupancy grid mapping + hand-written A\* multi-goal autonomous navigation loop + **pure-Python DWA local planner &amp; 6-scenario benchmark** (**182 offline unit tests + CI**).

- **Stack:** NVIDIA Isaac Sim 6.2 · bundled ROS 2 Humble (`rmw_fastrtps_cpp`) · Log-Odds 2D Grid · BFS Costmap · 8-neighbour A\* · Pure Pursuit · **DWA (`src/dwa_local_planner.py`)**
- **Recorded run (v3.2):** `30.00 s` sim time · `13.92 m` real physical travel · `73.1%` map coverage · `4/4` goals reached (`G1 → G2 → G3 → DOCK`) · zero ground-truth shortcuts
- **DWA vs Pure Pursuit (6 scenarios):** collision-free arrival doubled **`33.3% → 66.7%`** (`4/6` zero-collision runs) · offline interactive replay: **[DWA Replay Viewer](https://aputongrena.github.io/demos/dwa-viewer/)**
- **Nav2-style Inflation Layer + Path Smoother:** exponential decay costmap + gradient/cubic-spline smoother with collision-safe fallback (max curvature **`-47.8%`**, mean safety margin nearly doubled **`+0.027 → +0.053 m`**)
- **Engineering discipline:** simulation-time header stamping, `RTLD_GLOBAL` `.so` preload bypassing system ROS 2 installs, bounded callback draining & velocity safety clamping

<div align="center">
  <a href="https://github.com/aputongrena/isaac-sweeper-ros2">
    <img src="https://raw.githubusercontent.com/aputongrena/isaac-sweeper-ros2/main/assets/demo_nav_a_star.gif" alt="Isaac Sweeper ROS2 — autonomous mapping and A* navigation demo" width="680" />
  </a>
</div>

<br />

#### [`aputongrena/ros2_ws`](https://github.com/aputongrena/ros2_ws) &nbsp;·&nbsp; [`docs/wsl2_cyclonedds_troubleshooting.md`](https://github.com/aputongrena/ros2_ws/blob/master/docs/wsl2_cyclonedds_troubleshooting.md) &nbsp;[![Live Demo](https://img.shields.io/badge/Live_Demo-Nav_Lab-0EA5E9?style=flat-square)](https://aputongrena.github.io/demos/nav-lab/)

ROS 2 Jazzy + Nav2 + Slam Toolbox **C++17 autonomous navigation practice (Day 23–25, 77 real-library unit tests)** (`AMCL` + `NavfnPlanner` + `MPPIController` + `collision_monitor`), including an `rclcpp_action` multi-waypoint patrol node, a full root-cause postmortem on **WSL2 CycloneDDS `>1472B` UDP fragmentation packet loss** (fixed via unicast peer config + `1400B` fragment cap), and a companion **[Interactive 6-Algorithm Path Planning Lab](https://aputongrena.github.io/demos/nav-lab/)**.

<br />

#### Research &amp; Edge Hardware Highlights

- **HomeLite-YOLO** — Lightweight real-time visual obstacle detection and zero-inference-overhead knowledge distillation research for indoor service robots (**2.57M** Params `-14.55%` · **7.20** GFLOPs `-11.01%` · **7.05 MB** TRT FP16 engine `-36.8%` · **316.7 FPS** E2E, `P90 3.171 ms` · **mAP@0.5 `+2.87 pt`**, `p=0.0012`; manuscript under submission).
- **Jetson Nano Real-Robot Deployment ([`aputongrena/roslander-jetson-nav`](https://github.com/aputongrena/roslander-jetson-nav))** &nbsp;[![CI](https://github.com/aputongrena/roslander-jetson-nav/actions/workflows/ci.yml/badge.svg)](https://github.com/aputongrena/roslander-jetson-nav/actions/workflows/ci.yml) — Hiwonder ROSLander (`ROS Melodic`) production-safe upgrade suite with static Ethernet direct link, IMU heading hold, `±π` LiDAR fail-safe stop, read-only self-check, offline FPV web cockpit v2.1 (`:8889`, safe remote AI control API & 5 Hz depth colormap), and **49 offline unit tests**.
- **2D LiDAR SLAM Localization &amp; Mapping Lab ([`aputongrena/slam-localization-lab`](https://github.com/aputongrena/slam-localization-lab))** &nbsp;[![CI](https://github.com/aputongrena/slam-localization-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/aputongrena/slam-localization-lab/actions/workflows/ci.yml) &nbsp;[![Live Demo](https://img.shields.io/badge/Live_Demo-2D_SLAM_Lab-14B8A6?style=flat-square)](https://aputongrena.github.io/demos/slam-lab/) — Pure-Python (NumPy) + bilingual zero-dependency Canvas interactive lab covering **AMCL** (likelihood field, low-variance resampling, kidnapped-robot recovery), **EKF sensor fusion** (live 95% confidence ellipse), **2D Point-to-Point ICP scan matching** (robust kernels, closed-form SVD, convergence curve & live overlay), and **Log-Odds** online occupancy mapping across 3 maps (**1.0–1.7 cm** ICP-Map RMSE, **1.6–2.8 cm** AMCL RMSE, **95.0–97.8%** mapping accuracy, **100 pytest tests**).

---

### Engineering Focus / Currently Exploring

- **Nav2 Behavior Tree & Action async control** — structured `rclcpp_action` feedback monitoring, per-goal timeout cancellation, and recovery behaviors for multi-round patrols.
- **Sim2Real dynamics alignment** — closing the gap between PhysX / Gazebo Harmonic differential-drive articulation models and physical wheel-ground behavior.
- **Edge TensorRT low-latency perception fusion** — integrating FP16 visual obstacle cues into local costmaps under strict onboard compute budgets.

---

<div align="center">
<sub>Open to robotics navigation engineering discussions, research exchanges &amp; open-source collaboration — reach out via <a href="https://github.com/aputongrena">github.com/aputongrena</a>.</sub>
</div>
