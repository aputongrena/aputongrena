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

PhysX differential-drive simulation + `sudo`-free cross-process ROS 2 real-time 2D occupancy grid mapping + hand-written A\* multi-goal autonomous navigation loop + **pure-Python DWA / inflation / path smoother** + **v3 dynamic pedestrians &amp; GPU-batched MPPI** + **v4 GPU-parallel PPO-RL policy** (**271 offline unit tests + CI**).

- **Stack:** NVIDIA Isaac Sim 6.2 · bundled ROS 2 Humble (`rmw_fastrtps_cpp`) · Log-Odds 2D Grid · BFS/Exponential Costmap · 8-neighbour A\* · Pure Pursuit · **DWA &amp; `path_smoother.py`** · **PyTorch CUDA-Graph MPPI** · **PPO-RL (`src/rl_ppo_policy.py`, 93.2 KB NumPy)**
- **Recorded run (v3.2):** `30.00 s` sim time · `13.92 m` real physical travel · `73.1%` map coverage · `4/4` goals reached (`G1 → G2 → G3 → DOCK`) · zero ground-truth shortcuts
- **DWA + Inflation Smoother (6 scenarios):** collision-free arrival doubled **`33.3% → 66.7%`**, max curvature **`−47.8% / −45.2%`** (mean/worst), mean safety margin **`+0.027 → +0.053 m`**
- **v3 GPU-MPPI + v4 PPO-RL (RTX 5090 GPU 1, 8 dynamic scenes):** `GPU-MPPI (1024)` cut collisions **`75.0% → 25.0%`** (CUDA Graph `3.598–3.713 ms`, `13.9×` vs CPU at `K=4096`, peak **`675.3M traj-steps/s`**); **`PPO-RL (v4)`** (`B=1024` / `8.0M` steps / `86.72%` held-out) achieved **`100% (8/8)` safe arrival, `0.0%` collisions, `8.81 s`, `93.2 KB` / `0.315 ms` CPU** (smoothness trade-off: `1.144` vs MPPI `0.527 rad/s²`) · **[DWA/MPPI Replay Viewer](https://aputongrena.github.io/demos/dwa-viewer/)**
- **Engineering discipline:** simulation-time header stamping, `RTLD_GLOBAL` `.so` preload bypassing system ROS 2 installs, bounded callback draining & velocity safety clamping

<div align="center">
  <a href="https://github.com/aputongrena/isaac-sweeper-ros2">
    <img src="https://raw.githubusercontent.com/aputongrena/isaac-sweeper-ros2/main/assets/demo_nav_a_star.gif" alt="Isaac Sweeper ROS2 — autonomous mapping and A* navigation demo" width="680" />
  </a>
</div>

<br />

#### [`aputongrena/ros2_ws`](https://github.com/aputongrena/ros2_ws) &nbsp;·&nbsp; [`docs/wsl2_cyclonedds_troubleshooting.md`](https://github.com/aputongrena/ros2_ws/blob/master/docs/wsl2_cyclonedds_troubleshooting.md) &nbsp;[![Live Demo](https://img.shields.io/badge/Live_Demo-Nav_Lab-0EA5E9?style=flat-square)](https://aputongrena.github.io/demos/nav-lab/)

ROS 2 Jazzy + Nav2 + Slam Toolbox **C++17 full-stack core (Day 23–40, 534 real-library &amp; ASan/UBSan unit tests: `77+123+155+179`)**: covers `LifecycleNode`, preemptive `rclcpp_action` Server, `MultiThreadedExecutor` callback groups, zero-copy `RingBuffer<T>`, layered costmap, RPP, BT recovery, **zero-alloc MPPI** (`std::array`), **Hybrid A\*** (36 heading bins, exact arc + 4 fwd/4 rev CSC, `|κ|≤1/R_min=1.43`), **2D pose graph** (Gauss-Newton + Cholesky `LLᵀ`), and `shared_mutex` immutable-snapshot hot-reload plugin factory. WSL GCC 13.3 `-O2` 3-scene benchmark: **`A*+RPP` P99 `0.42–0.60 μs`** (`P50 0.30 μs`) vs **`Hybrid A*+MPPI` P99 `157.08–201.97 μs`** (`P50 64.01–72.64 μs`, zero collisions). Includes the **WSL2 CycloneDDS `>1472B` UDP fragmentation postmortem** (`1400B/1344B` fix) and the companion **[Interactive 6-Algorithm Path Planning Lab](https://aputongrena.github.io/demos/nav-lab/)**.

<br />

#### Research &amp; Edge Hardware Highlights

- **HomeLite-YOLO** — Lightweight real-time visual obstacle detection and zero-inference-overhead knowledge distillation research for indoor service robots (**2.57M** Params `-14.55%` · **7.20** GFLOPs `-11.01%` · **7.05 MB** TRT FP16 engine `-36.8%` · **316.7 FPS** E2E, `P90 3.171 ms` · **mAP@0.5 `+2.87 pt`**, `p=0.0012`; manuscript under submission).
- **Jetson Nano Real-Robot Deployment ([`aputongrena/roslander-jetson-nav`](https://github.com/aputongrena/roslander-jetson-nav))** &nbsp;[![CI](https://github.com/aputongrena/roslander-jetson-nav/actions/workflows/ci.yml/badge.svg)](https://github.com/aputongrena/roslander-jetson-nav/actions/workflows/ci.yml) — Hiwonder ROSLander (`ROS Melodic`) production-safe upgrade suite with static Ethernet direct link, IMU heading hold, `±π` LiDAR fail-safe stop, read-only self-check, offline FPV web cockpit v2.1 (`:8889`, safe remote AI control API, 5 Hz depth colormap, raised arm greet pose `ID2=600/ID3=240`, whitelisted `eco(5W)/perf(10W)` power mode toggle), and **57 offline unit tests**.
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
