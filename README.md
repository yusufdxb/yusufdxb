<div align="center">

<h1>Yusuf Guenena</h1>

<p>Robotics · Embedded intelligence · Dependable autonomy · Runtime assurance</p>

<p>
<a href="https://yusufdxb.github.io"><img src="https://img.shields.io/badge/Website-yusufdxb.github.io-475569?logo=githubpages&logoColor=white" alt="Website"></a>
</p>

</div>

---

I build robots that work around people, and the systems that make them trustworthy. I work across the stack, from C++ control loops, Python perception and RL, and ROS 2 architecture to embedded firmware and hardware I design myself.

## Thesis

My M.S. thesis, MOSAIC GROOT, builds a robotic guide dog that keeps learning. Everything it can do lives in one behavior tree. It combines the skills it has to handle new requests, and asks a language model only when one is truly missing. What passes its tests, it keeps.

[See how it works](https://yusufdxb.github.io/research/), in animations drawn from recorded runs.

## Featured work

### come-here <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yusufdxb/yusufdxb/main/assets/readme/icon-dark.webp"><img height="40" align="right" src="https://raw.githubusercontent.com/yusufdxb/yusufdxb/main/assets/readme/icon-light.webp" alt="Unitree GO2"></picture>

**From the wake phrase to seated at the caller in about 12.8 s, fully onboard.** Say “come here” and the GO2 works out where the voice came from, turns, finds the person with its camera, walks over and sits.

[![Repo](https://img.shields.io/badge/GitHub-come--here-181717?style=flat&logo=github)](https://github.com/yusufdxb/go2-come-here)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/Ky4fMO8ooio)

### go2-phoenix

**From 68% to 99% of the commanded distance on the real robot.** Told to walk 1.20 m, the original policy covered 0.81 m on average. I measured the joint friction the simulator was missing and fine-tuned with friction in training; the robot then covered 1.19 m.

[![Repo](https://img.shields.io/badge/GitHub-go2--phoenix-181717?style=flat&logo=github)](https://github.com/yusufdxb/go2-phoenix)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/eCzeuW2WKgY)

### FETCH (GuideDog-X)

**Ask the GO2 to describe the room and it answers aloud.** It turns to look in three directions and says what it sees, in 22 to 31 s on the robot. A safety layer onboard has the last word on every movement.

![Repo](https://img.shields.io/badge/Repo-private-lightgrey?style=flat&logo=github)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/06XPfwwHZ3M)

### standup-rl

**A 101 g robot that gets back up on its own.** I built, printed and soldered it, after an idea by pathofseb: two servos, one motion sensor and a small microcontroller. It learned to stand in simulation, and the whole policy runs on the chip. Knocked over by hand in random directions, it got back up 49 out of 50 times.

[![Repo](https://img.shields.io/badge/GitHub-standup--rl-181717?style=flat&logo=github)](https://github.com/yusufdxb/standup-rl)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtube.com/shorts/btpTydog7Jg)

## GO2 quadruped stack

| Project | What it does | Status |
|---|---|---|
| **[come-here](https://github.com/yusufdxb/go2-come-here)** | Hears "come here", turns to the voice, finds a person and walks over | Onboard the GO2 |
| **[go2-phoenix](https://github.com/yusufdxb/go2-phoenix)** | Sim-to-real walking policy with checked ONNX export and a safety layer | Walking on the GO2 |
| **[riskgraph-go2](https://github.com/yusufdxb/riskgraph-go2)** | Route-risk memory that scores safer paths away from past failures | Nav2 overlay |
| **[go2-semantic-nav](https://github.com/yusufdxb/go2-semantic-nav)** | Open-vocab 3D scene graph feeding a language-grounded Nav2 overlay | Open vocabulary, ROS 2 |
| **[go2-audio](https://github.com/yusufdxb/go2-audio)** | WebRTC mic audio off a GO2, as the DDS `/audiosender` topic is broken | |
| **[go2_omniverse](https://github.com/yusufdxb/go2_omniverse)** | Isaac Sim 5.0 and ROS 2 Jazzy port with a digital-twin mode for a real GO2 | Port merged upstream (#84) |
| **[ros2-go2-nav2-yolo](https://github.com/yusufdxb/ros2-go2-nav2-yolo)** | Gazebo autonomy stack (Nav2, SLAM Toolbox, CHAMP) with a YOLOv8 detector | |
| **[go2-jetson-setup-guide](https://github.com/yusufdxb/go2-jetson-setup-guide)** | Bringing up a Jetson on a GO2: first boot, SSH, networking, ROS 2 | |

## Reliability and observability

| Project | What it does | Status |
|---|---|---|
| **[helix](https://github.com/yusufdxb/helix)** | Detects faults in a ROS 2 graph, decides by fixed rules and requests a stop | Ran on the GO2 |
| **[BlackBoxRS](https://github.com/yusufdxb/BlackBoxRS)** | One-command incident bundle from a recorded robot failure | Validated on GO2 recording |
| **[policy-health-monitor](https://github.com/yusufdxb/policy-health-monitor)** | C++ health monitor that reads a learned policy's internals | Onboard the GO2 |
| **[LabLink](https://github.com/yusufdxb/lablink)** | Finds lab machines and robots by name, with pinned SSH host-key identity | In daily use |

## Perception and evaluation

| Project | What it does | Status |
|---|---|---|
| **[supercombo-blindspot](https://github.com/yusufdxb/supercombo-blindspot)** · [demo](https://youtu.be/tnM18XGbNMY) | What a production driving model does when the road is not real | [Writeup](https://yusufdxb.github.io/papers/silent-collapse-distribution-shift-teardown.pdf) posted |
| **[av2-city-shift](https://github.com/yusufdxb/av2-city-shift)** · [demo](https://youtu.be/X_JOo6AltDY) | Why a planner braked hard for parked cars, and the fix | Pre-registered, closed loop |
| **[openvocab-tsdf](https://github.com/yusufdxb/openvocab-tsdf)** | GPU open-vocabulary 3D mapping: build a TSDF, query it in natural language | CUDA, ROS 2 |
| **[physx-newton-bench](https://github.com/yusufdxb/physx-newton-bench)** | PhysX vs Newton training on matched GO2 configurations, 10 seeds per engine | 20 matched runs |
| **[inspectnet-cx](https://github.com/yusufdxb/inspectnet-cx)** | Reproducible industrial anomaly-inspection scaffold on an MVTec AD baseline | Reproducible baseline |

## Hardware and embedded

| Project | What it does | Status |
|---|---|---|
| **[kestrel-rt](https://github.com/yusufdxb/kestrel-rt)** · [demo](https://youtu.be/AfcJQIyyuUY) | Bare-metal Cortex-M4F runtime, written from the reset vector up | On the physical board |
| **[standup-rl](https://github.com/yusufdxb/standup-rl)** · [demo](https://youtube.com/shorts/btpTydog7Jg) | Two-servo robot that learned to stand back up, policy onboard an ESP32-C3 | On the physical robot |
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

---

[Website](https://yusufdxb.github.io)
