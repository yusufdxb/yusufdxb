<div align="center">

<h1>Yusuf Guenena</h1>

<p>M.S. Robotics Engineering @ Wayne State University · Robotics · Embedded intelligence · Dependable autonomy · Runtime assurance</p>

<p>
<a href="mailto:yusuf.a.guenena@gmail.com"><img src="https://img.shields.io/badge/Email-yusuf.a.guenena%40gmail.com-EA4335?logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.linkedin.com/in/yusuf-guenena/"><img src="https://img.shields.io/badge/LinkedIn-yusuf--guenena-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://yusufdxb.github.io"><img src="https://img.shields.io/badge/Website-yusufdxb.github.io-475569?logo=githubpages&logoColor=white" alt="Website"></a>
</p>

</div>

---

I build dependable autonomy for quadruped robots working around people: physical autonomy first, then the reliability systems needed to trust it. I work across the stack, from C++ control loops, Python perception and RL, and ROS 2 architecture to embedded firmware, and most of it runs on a Unitree GO2. Each repo below states where its results were validated: on the GO2, on recorded GO2 data, on a workstation, or in simulation.

## Thesis

My M.S. thesis builds MOSAIC GROOT for the GO2 and asks: when a robot keeps the repairs a language model makes to its behavior tree, does it improve with deployment, or does it degrade what already worked? A behavior tree selects and sequences every skill. A language model repairs the tree from the failure trace when a mission fails.

In simulation, it solves 3x more unseen layouts than the LLM planner it replaces: 41 of 60 sealed layouts, against 13 for MOSAIC and 4 for the starting tree. 6 of 6 learning runs improved (3 to 16-40 of 100), MOSAIC 2 of 100. An early build of the tree executed sit, stand, walk forward and stop on the GO2. Later builds have been evaluated in simulation.

The thesis also covers guiding a low-vision handler to a destination under a safety envelope that alone commands motion; [GO2-seeing-eye-dog](https://github.com/yusufdxb/GO2-seeing-eye-dog) implements its voice-recall half, validated by unit tests on a workstation.

## Featured work

### standup-rl

<a href="https://youtube.com/shorts/btpTydog7Jg"><img src="assets/readme/standup-rl-demo.jpg" width="560" alt="Video of the physical robot: tipped over on a table, then standing up on its own"></a>

**A 101 g robot that rights itself with a reinforcement-learning policy running entirely on an ESP32-C3.** Tipped over by hand, the physical robot recovered 15 of 15 falls in one continuous 300 s session and 49 of 50 random-direction falls in a campaign (one robot, one operator, on-board logs). The 8-bit policy reads one IMU and takes 2 ms per step on a chip with no FPU. In simulation only, it recovers 92.3% of registered starts against 84.5% for a script I tuned; the simulator is not validated against the robot.

[![Repo](https://img.shields.io/badge/GitHub-standup--rl-181717?style=flat&logo=github)](https://github.com/yusufdxb/standup-rl)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtube.com/shorts/btpTydog7Jg)

### go2-phoenix

**Walking error cut from 32% to under 1% on the real robot.** Commanded 1.20 m, the original policy walked 0.81 m on average; after I measured the joint friction the simulator was missing and retrained with it, the robot walked 1.19 m. The plan was written two days before the walks and published after them: four walks per policy on one free floor, balanced order, tape-measured, exact permutation p = 0.029.

[![Repo](https://img.shields.io/badge/GitHub-go2--phoenix-181717?style=flat&logo=github)](https://github.com/yusufdxb/go2-phoenix)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/eCzeuW2WKgY)

### kestrel-rt

**10.4 million control periods on the physical board, zero missed deadlines.** Measured in one 2.9 h soak at nominal load. A bare-metal Cortex-M4F runtime written from the reset vector up: scheduler, memory protection and fault recovery, with the ESP32-S3 network chip treated as untrusted. 17 of 17 injected faults were handled as specified. Response-time analysis is conditional on measured execution times, not on proven worst cases.

[![Repo](https://img.shields.io/badge/GitHub-kestrel--rt-181717?style=flat&logo=github)](https://github.com/yusufdxb/kestrel-rt)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/AfcJQIyyuUY)

### policy-health-monitor

**A C++ watchdog that reads a learned policy's internals, run onboard the GO2 in advisory mode.** On a standing robot it flagged all 10 induced faults, five frozen policy states and five policies that stopped publishing, with no false alarm in 6,001 healthy messages. Subtler faults are harder: on faults injected into recordings, the new detectors beat simple limits, but their false alarms depend on which sessions calibrate them.

[![Repo](https://img.shields.io/badge/GitHub-policy--health--monitor-181717?style=flat&logo=github)](https://github.com/yusufdxb/policy-health-monitor)

## Behaviors on the Unitree GO2

### come-here <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yusufdxb/yusufdxb/main/assets/readme/icon-dark.webp"><img height="40" align="right" src="https://raw.githubusercontent.com/yusufdxb/yusufdxb/main/assets/readme/icon-light.webp" alt="Unitree GO2"></picture>

**From the wake phrase to seated at the caller in about 12.8 s, fully onboard.** Run repeatedly on the GO2 through development and testing; the time is from one logged blind trial, caller position undisclosed. Without a confident voice direction it does not walk, and person detection carries no identity, so the robot approaches the person it detects, who may not be the caller.

[![Repo](https://img.shields.io/badge/GitHub-come--here-181717?style=flat&logo=github)](https://github.com/yusufdxb/go2-come-here)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/Ky4fMO8ooio)

### FETCH (GuideDog-X)

**Ask the GO2 to describe the room and it answers aloud, with every model running on local hardware.** Voice-triggered three-view scans took 22.4 to 31.2 s in armed on-robot runs, none with a degraded subsystem. Inference runs on a workstation GPU with no API key, and a safety envelope, the only publisher on `/cmd_vel`, runs onboard.

![Repo](https://img.shields.io/badge/Repo-private-lightgrey?style=flat&logo=github)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/06XPfwwHZ3M)

## GO2 quadruped stack

| Project | What it does | Status |
|---|---|---|
| **[come-here](https://github.com/yusufdxb/go2-come-here)** | Hears "come here", turns to the voice, finds a person and walks over | Onboard the GO2 |
| **[go2-phoenix](https://github.com/yusufdxb/go2-phoenix)** | Sim-to-real walking policy behind an ONNX parity gate and fail-closed safety | Walking on the GO2 |
| **[riskgraph-go2](https://github.com/yusufdxb/riskgraph-go2)** | Route-risk memory that scores safer paths away from past failures | Offline, unit-tested |
| **[go2-semantic-nav](https://github.com/yusufdxb/go2-semantic-nav)** | Open-vocab 3D scene graph feeding a language-grounded Nav2 overlay | 68 ms, workstation GPU |
| **[go2-audio](https://github.com/yusufdxb/go2-audio)** | WebRTC mic audio off a GO2, as the DDS `/audiosender` topic is broken | |
| **[go2_omniverse](https://github.com/yusufdxb/go2_omniverse)** | Isaac Sim 5.0 and ROS 2 Jazzy port with a digital-twin mode for a real GO2 | Port merged upstream (#84) |
| **[ros2-go2-nav2-yolo](https://github.com/yusufdxb/ros2-go2-nav2-yolo)** | Gazebo autonomy stack (Nav2, SLAM Toolbox, CHAMP) with a YOLOv8 detector | |
| **[go2-jetson-setup-guide](https://github.com/yusufdxb/go2-jetson-setup-guide)** | Bringing up a Jetson on a GO2: first boot, SSH, networking, ROS 2 | |

## Reliability and observability

| Project | What it does | Status |
|---|---|---|
| **[helix](https://github.com/yusufdxb/helix)** · [demo](https://youtu.be/PbKXB91-NSY) | Detects faults in a ROS 2 graph, decides by fixed rules and requests a stop | Ran on the GO2; stop not connected |
| **[BlackBoxRS](https://github.com/yusufdxb/BlackBoxRS)** | One-command incident bundle from a recorded robot failure | Validated on GO2 recording |
| **[policy-health-monitor](https://github.com/yusufdxb/policy-health-monitor)** | C++ health monitor that reads a learned policy's internals | Onboard the GO2, advisory |
| **[LabLink](https://github.com/yusufdxb/lablink)** | Finds lab machines and robots by name, with pinned SSH host-key identity | Linux beta, daily use |

## Perception and evaluation

| Project | What it does | Status |
|---|---|---|
| **[supercombo-blindspot](https://github.com/yusufdxb/supercombo-blindspot)** · [demo](https://youtu.be/tnM18XGbNMY) | Whether a production L2 driving model knows when it is blind | [Writeup](https://yusufdxb.github.io/papers/silent-collapse-distribution-shift-teardown.pdf) posted |
| **[av2-city-shift](https://github.com/yusufdxb/av2-city-shift)** · [demo](https://youtu.be/X_JOo6AltDY) | Whether a trajectory predictor's new-city error reaches the car's driving | Pre-registered, closed loop |
| **[openvocab-tsdf](https://github.com/yusufdxb/openvocab-tsdf)** | GPU open-vocabulary 3D mapping: build a TSDF, query it in natural language | Replica, simulated GO2 bag |
| **[physx-newton-bench](https://github.com/yusufdxb/physx-newton-bench)** | PhysX vs Newton training on matched GO2 configurations, 10 seeds per engine | PhysX learned faster at 300 iterations, simulation |
| **[inspectnet-cx](https://github.com/yusufdxb/inspectnet-cx)** | Reproducible industrial anomaly-inspection scaffold on an MVTec AD baseline | Reproducible on CPU |

## Hardware and embedded

| Project | What it does | Status |
|---|---|---|
| **[standup-rl](https://github.com/yusufdxb/standup-rl)** · [demo](https://youtube.com/shorts/btpTydog7Jg) | Self-righting two-servo robot, quantized RL policy onboard an ESP32-C3 | On the physical robot |
| **[kestrel-rt](https://github.com/yusufdxb/kestrel-rt)** · [demo](https://youtu.be/AfcJQIyyuUY) | Bare-metal Cortex-M4F runtime, written from the reset vector up | On the physical board |
| **[RADAR-Telepresence-Robot](https://github.com/yusufdxb/RADAR-Telepresence-Robot)** | Medical telepresence robot with live video and SpO₂ and heart-rate monitoring | Hardware prototype |
| **[TicTacToe-3link-robot](https://github.com/yusufdxb/TicTacToe-3link-robot)** | 3-DOF arm drawing X's and O's with closed-form IK against a Minimax AI | |
| **[EcoSort-bin](https://github.com/yusufdxb/EcoSort-bin)** | Arduino sensor fusion (weight, color, IR, ultrasonic) that sorts waste | |

## Tech stack

<p align="center">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/ROS_2-22314E?style=for-the-badge&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/Isaac_Lab-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/MuJoCo-1F2937?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white" />
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
</p>

Longer project descriptions, status notes and the full technology list are in [docs/PROJECTS.md](docs/PROJECTS.md).

---

[Website](https://yusufdxb.github.io) · [LinkedIn](https://www.linkedin.com/in/yusuf-guenena/) · [yusuf.a.guenena@gmail.com](mailto:yusuf.a.guenena@gmail.com)
