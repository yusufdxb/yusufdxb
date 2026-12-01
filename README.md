<div align="center">

<h1>Yusuf Guenena</h1>

<p><strong>I build dependable autonomy for quadruped robots working around people.</strong></p>

<p>M.S. Robotics Engineering @ Wayne State University · Assistive autonomy on the Unitree GO2 · Runtime safety and recovery</p>

<p>
<a href="mailto:yusuf.a.guenena@gmail.com"><img src="https://img.shields.io/badge/Email-yusuf.a.guenena%40gmail.com-EA4335?logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.linkedin.com/in/yusuf-guenena/"><img src="https://img.shields.io/badge/LinkedIn-yusuf--guenena-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://yusufdxb.github.io"><img src="https://img.shields.io/badge/Website-yusufdxb.github.io-475569?logo=githubpages&logoColor=white" alt="Website"></a>
</p>

</div>

---

I build physical autonomy first, then the reliability systems needed to trust it. Come Here is the clearest real-robot example: a spoken command becomes a localized caller, a turn, a visual acquisition, an approach, and a sit. My M.S. thesis builds MOSAIC GROOT for the GO2 and asks: when a robot keeps the repairs a language model makes to its behavior tree, does it improve with deployment, or does it degrade what already worked? A behavior tree selects and sequences every skill. A language model repairs the tree from the failure trace when a mission fails. In simulation, it solves 3x more unseen layouts than the LLM planner it replaces (41 of 60 against 13), and every one of six learning runs improved, from 3 to as many as 40 of 100 unseen layouts solved. An early build of the tree executed sit, stand, walk forward and stop on the GO2. Later builds have been evaluated in simulation. The thesis also covers guiding a low-vision handler to a destination under a safety envelope that alone commands motion. Underneath is the layer that notices when learned components fail quietly: fault detection and recovery on a live robot, deploy-time parity gates, out-of-distribution monitoring on policy internals, and acceptance evidence you can re-verify a year later.

I work across the stack: C++ control loops, Python perception and RL, ROS 2 architecture, embedded firmware, CAD, and the GUIs on top. Most of it runs on a Unitree GO2. Each repo below states where its results were validated: on the GO2, on recorded GO2 data, on a workstation, or in simulation.

---

## Featured Work

### come-here <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yusufdxb/yusufdxb/main/assets/readme/icon-dark.webp"><img height="40" align="right" src="https://raw.githubusercontent.com/yusufdxb/yusufdxb/main/assets/readme/icon-light.webp" alt="Unitree GO2"></picture>

[![Repo](https://img.shields.io/badge/GitHub-come--here-181717?style=flat&logo=github)](https://github.com/yusufdxb/go2-come-here)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/Ky4fMO8ooio)
![Status](https://img.shields.io/badge/Status-Live_loop_on_the_GO2-brightgreen?style=flat)

**From the wake phrase to seated at the caller in about 12.8 s, fully onboard.**

Run repeatedly on the GO2 through development, testing and a final robustness round, and it reaches the caller in nearly every run. When its turn toward the voice finds nobody in view, as when the direction estimate is wrong, it asks *"Where are you?"* once and turns toward the next call; without a confident voice direction it does not walk. In a logged blind trial, caller position undisclosed, it reached the seated state about 12.8 s after the wake phrase.

<sub>One blind on-robot trial, caller position undisclosed.</sub>

Real-robot assistive autonomy on the Unitree GO2. Someone says *"come here"* from outside the camera's field of view and the robot has to solve the whole problem, onboard the Jetson: **hear the caller, localize them, turn, visually acquire them, approach, stop, sit.** The ReSpeaker array's firmware DOA register gives the bearing (software SRP-PHAT failed on the mounted array, a documented finding), a bounded whole-token Whisper matcher gates the wake so ordinary lab talk does not trigger it, the turn closes on `/utlidar/robot_odom` yaw, then YOLO11n takes over for acquisition, alignment, approach, and a bounding-box stop at 75% of frame height.

The stack can be launched through a systemd unit on the Jetson, and it refuses to arm unless the robot is already standing. Person detection carries no identity. The robot approaches the person it detects, who may not be the caller.

`ROS 2 Humble` `ReSpeaker 4-Mic Array` `Whisper ASR` `YOLO11n` `systemd` `Jetson Orin NX` `Unitree GO2`

### go2-phoenix

[![Repo](https://img.shields.io/badge/GitHub-go2--phoenix-181717?style=flat&logo=github)](https://github.com/yusufdxb/go2-phoenix)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/eCzeuW2WKgY)
![Status](https://img.shields.io/badge/Status-Walking_on_the_GO2-yellowgreen?style=flat)

**Walking error cut from 32% to under 1% on the real robot.** Commanded 1.20 m. The original policy walked 0.81 m on average. After I measured the joint friction the simulator was missing and retrained with it, the robot walked 1.19 m.

<sub>Preregistered on-robot trial. Four walks per policy on one free floor, balanced order, tape-measured. Exact permutation p = 0.029. A second retrain with broad friction randomization averaged 1.24 m.</sub>

The learned-control layer under the GO2 autonomy work: closed-loop sim-to-real learning for locomotion. A policy trains on 8,192 simulated GO2s in Isaac Lab, exports to ONNX through a **torch/onnxruntime parity gate** that refuses to ship a checkpoint whose deploy-time numerics drift outside tolerance, then runs behind a **fail-closed** ROS 2 safety layer with a shared slew cap. On the real robot the policy holds the stand and takes its first untethered steps on a free floor, between a scripted get-up and a scripted sit. It passed every live stand gate at zero command (2 s, 5 s and three 10 s windows, body tilt under 0.09 rad, no safety-layer interventions).

In its first walks, before the retrain, it walked with a measured tracking gap: about 60% of the commanded forward distance and 20% of the commanded turn, against 89% and 76% for the same profile in MuJoCo. An active probe on the hung robot measured 0.17-0.96 N m of static joint friction that the training simulator never modelled, and replaying the walk in MuJoCo at 1.25-1.5x the measured values matches the robot.

`Isaac Lab` `PPO` `ONNX` `ROS 2` `Sim-to-Real` `Unitree GO2`

### FETCH (GuideDog-X)

![Repo](https://img.shields.io/badge/Repo-private-lightgrey?style=flat&logo=github)
[![Demo](https://img.shields.io/badge/%E2%96%B6_Demo-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/06XPfwwHZ3M)
![Status](https://img.shields.io/badge/Status-Voice_%2B_conversation_live_on_the_GO2-brightgreen?style=flat)

**False object reports cut from 10 to 0 with a per-view verification pass.**

<sub>Paired offline evaluation, 2 repeats, on 16 frames, most of them simulated: 7 empty-wall views from a Gazebo recording, 4 Gazebo renders, and the one real lab camera frame with crops of it. 10 false objects on the empty-wall views without verification, 0 with it; 14 of 14 objects on the real frame and its crops kept. On the GO2, voice-triggered three-view scans took 22.4 to 31.2 s in armed runs, none with a degraded subsystem.</sub>

A GO2 you talk to, with speech recognition, the language model and the vision-language model running on local hardware: no API key, no subscription. You say *"Fetch, describe the room."* and the robot turns through a yaw-only scan, sends each view to a local vision-language model, and speaks one grounded line per view through its own speaker, each turn waiting for the previous line to finish. The scene question is asked as closed yes/no prompts rather than open description, because an open "scene" field made the model return empty objects on live frames, and a per-view verification pass re-asks each view's top two objects on the same image and drops any that do not get a clean yes.

It also holds a conversation. Weather, the time, small talk and follow-up questions (no wake word needed for 8 s after a reply) are answered from the robot's speaker, most in under 2.5 s, across on-robot trials on the GO2. A chat reply can never call a tool, so small talk never moves the robot.

The key design choice is what commands motion. A **safety envelope is the only publisher on `/cmd_vel`**: the language layer proposes, the envelope disposes, and a wireless deadman on the remote's L1 gates motion by default. Spoken stop is off by default, because *"did you stop?"* once halted the robot mid-conversation; the handheld remote, a stick takeover and the envelope are the halt paths. Room scans run voice-triggered on the real GO2 with no degraded subsystems.

`ROS 2 Humble` `Local VLM + LLM (Ollama)` `Whisper ASR` `ReSpeaker 4-Mic Array` `Safety Envelope` `Jetson Orin NX` `Unitree GO2`

---

## Active M.S. Research

### GO2 Seeing-Eye Dog

[![Repo](https://img.shields.io/badge/GitHub-GO2--seeing--eye--dog-181717?style=flat&logo=github)](https://github.com/yusufdxb/GO2-seeing-eye-dog)
![Status](https://img.shields.io/badge/Status-Active_Research-orange?style=flat)

A guide dog has to be summonable. If the handler puts the harness down, sits on a bench, and then wants the robot back, the robot finds them by voice, not by an app or a joystick. This repository implements the **recall** half of that interaction as a ROS 2 stack for the GO2, validated by unit tests on the workstation: a four-channel mic array gives a GCC-PHAT bearing, Whisper parses the command, YOLOv8 plus depth back-projection gives 3D person poses, and a fused audio-visual score must hold across five consecutive frames before the target locks and publishes a Nav2 goal.

`ROS 2 Humble` `GCC-PHAT` `Whisper ASR` `YOLOv8` `RealSense D435i` `Nav2` `C++ Lifecycle Node`


---

## The GO2 Quadruped Stack

A connected body of work turning a stock quadruped into something that learns, navigates, and recovers on its own.

| Project | What it does | Status |
|---|---|---|
| **[come-here](https://github.com/yusufdxb/go2-come-here)** | Hears "come here," localizes the voice, turns, finds the person, and walks to them. Audio-visual approach in one loop. | wake phrase to seated at the caller in about 12.8 s, fully onboard |
| **[go2-phoenix](https://github.com/yusufdxb/go2-phoenix)** | Sim-to-real locomotion with an ONNX parity gate: an Isaac Lab policy deployed through the gate and a fail-closed ROS 2 safety layer. | walking error cut from 32% to under 1% on the real robot |
| **[riskgraph-go2](https://github.com/yusufdxb/riskgraph-go2)** | Persistent route-risk memory: the robot remembers where things went wrong and scores safer paths through an explainable Nav2 overlay. | offline route-risk scoring, unit-tested |
| **[go2-semantic-nav](https://github.com/yusufdxb/go2-semantic-nav)** | Open-vocab 3D semantic scene graph feeding a language-grounded Nav2 overlay, targeting a Jetson. | 68 ms end-to-end pipeline on a workstation GPU |
| **[go2-audio](https://github.com/yusufdxb/go2-audio)** | Real microphone audio off a GO2 over WebRTC, because the DDS `/audiosender` topic is broken. | |
| **[go2_omniverse](https://github.com/yusufdxb/go2_omniverse)** | Isaac Sim 5.0 / ROS 2 Jazzy port plus an IMU-driven digital-twin mode mirroring a real GO2. | port merged upstream (#84) |
| **[ros2-go2-nav2-yolo](https://github.com/yusufdxb/ros2-go2-nav2-yolo)** | Full Gazebo autonomy stack (Nav2 + SLAM Toolbox + CHAMP), a YOLOv8 detector for the real camera, and the non-obvious DDS/TF/SLAM integration bugs documented and fixed. | |
| **[go2-jetson-setup-guide](https://github.com/yusufdxb/go2-jetson-setup-guide)** | Bringing up a Jetson on a GO2: first boot, SSH, networking, internet sharing, ROS 2 bootstrap. | |

---

## Reliability & Observability for Robots

The infrastructure under the autonomy: it detects faults on a live robot, issues audited recovery commands, and turns failures into forensic bundles.

| Project | What it does | Status |
|---|---|---|
| **[helix](https://github.com/yusufdxb/helix)** · [demo](https://youtu.be/PbKXB91-NSY) | Sense, diagnose, recover, explain. Fault handling for a live ROS 2 graph. | injected fault detected end to end in about 1.8 s on the live GO2 stack |
| **[BlackBoxRS](https://github.com/yusufdxb/BlackBoxRS)** | Flight recorder and post-failure forensics: one command turns a recorded failure into an incident bundle with a timeline, evidence links, and an adoptable prevention rule. | turns a robot failure into a full incident report with one command; validated on a real GO2 recording |
| **[policy-health-monitor](https://github.com/yusufdxb/policy-health-monitor)** | Runtime health monitor for learned policies: reads a policy's internals and the robot's own health signals and arbitrates them into one status with a safe-fallback layer. All C++. | 10 of 10 induced faults detected on the GO2, with zero false alarms |
| **[LabLink](https://github.com/yusufdxb/lablink)** | Finds lab machines and robots by name instead of by IP: a Rust daemon, CLI and desktop app that pin SSH host-key identity, run health checks, and give every device a GREEN / YELLOW / RED / GRAY status. Robots reached through their onboard computer (the GO2 via its Jetson). | 0.4.4 public beta (Linux), in daily use in CARES lab |

---

## Perception, Evaluation & 3D Scene Understanding

| Project | What it does | Status |
|---|---|---|
| **[supercombo-blindspot](https://github.com/yusufdxb/supercombo-blindspot)** · [demo](https://youtu.be/tnM18XGbNMY) | Does a production L2 driving model know when it is blind? | [writeup](https://yusufdxb.github.io/papers/silent-collapse-distribution-shift-teardown.pdf) posted · catches a production driving model going blind, at a 2.41% false-alarm rate |
| **[av2-city-shift](https://github.com/yusufdxb/av2-city-shift)** · [demo](https://youtu.be/X_JOo6AltDY) | Does a trajectory predictor know when it is in a new city, and does its error reach the car's driving? Pre-registered, closed loop, TensorRT. | unnecessary hard brakes cut by 44.9% with a pre-registered fix |
| **[openvocab-tsdf](https://github.com/yusufdxb/openvocab-tsdf)** | GPU-accelerated open-vocabulary 3D mapping: build a TSDF and query it in natural language. | evaluated on Replica scenes and a Gazebo-simulated GO2 bag |
| **[physx-newton-bench](https://github.com/yusufdxb/physx-newton-bench)** | PhysX vs Newton/MJWarp in Isaac Lab: throughput scaling, per-process VRAM, 10-seed learning curves. | Newton steps 1.9x faster than PhysX |
| **[inspectnet-cx](https://github.com/yusufdxb/inspectnet-cx)** | Reproducible industrial anomaly-inspection scaffold on an MVTec AD baseline. | reproducible on CPU |

---

## Hardware & Embedded

Where I started, and still the most satisfying when it physically moves.

| Project | What it does |
|---|---|
| **[kestrel-rt](https://github.com/yusufdxb/kestrel-rt)** · [demo](https://youtu.be/AfcJQIyyuUY) | Bare-metal Cortex-M4F runtime written from the reset vector up, with an ESP32-S3 network chip isolated behind a budgeted link. **10.4 million control periods, zero missed deadlines**, on the physical board. |
| **[RADAR-Telepresence-Robot](https://github.com/yusufdxb/RADAR-Telepresence-Robot)** | Medical telepresence robot: remote teleop, live video with pan-tilt, and real-time SpO₂ / heart-rate monitoring on the hardware prototype, with a Qt 6 operator console. |
| **[TicTacToe-3link-robot](https://github.com/yusufdxb/TicTacToe-3link-robot)** | A 3-DOF arm that computes closed-form IK to physically draw X's and O's while a Minimax AI plays optimally. |
| **[EcoSort-bin](https://github.com/yusufdxb/EcoSort-bin)** | Multi-sensor fusion (weight + color + IR + ultrasonic) on an Arduino classifies and sorts waste. Finite-state control, no ML. |

---

## Tech Stack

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

| Area | Technologies |
|---|---|
| **Robotics** | ROS 2 Humble + Jazzy, Nav2, lifecycle nodes, tf2, ros2_control, SLAM Toolbox, CycloneDDS, Unitree SDK2, Gazebo, MuJoCo, Isaac Lab, Isaac Sim |
| **Learning** | PyTorch, PPO with rsl_rl, sim-to-real, ONNX Runtime + parity gating, TensorRT, CUDA, out-of-distribution detection |
| **Perception** | YOLOv8, YOLO-World, CLIP, MobileSAM, OpenCV, RealSense D435i, faster-whisper ASR, GCC-PHAT, open-vocab 3D mapping |
| **Autonomy** | LLM and VLM task planning (Ollama, Claude API), skill sequencing, behavior trees |
| **Reliability** | Fault detection, incident forensics, fail-closed safety envelopes, acceptance evidence, paired statistical evaluation |
| **Embedded** | Jetson Orin NX, Arduino, Raspberry Pi, sensor/actuator integration, firmware |
| **Languages** | C++17, Python 3, Rust, MATLAB, C |
| **Tools** | Git, Docker, CMake, colcon, pytest, GitHub Actions, Qt 6, Fusion 360 |

---

[Website](https://yusufdxb.github.io) · [LinkedIn](https://www.linkedin.com/in/yusuf-guenena/) · [yusuf.a.guenena@gmail.com](mailto:yusuf.a.guenena@gmail.com)
