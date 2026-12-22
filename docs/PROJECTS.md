# Project notes

The longer descriptions behind the profile README, kept in full, with the status each one carried. Each project's own repository holds its evidence.

## About

I build physical autonomy first, then the reliability systems needed to trust it. Come Here is the clearest real-robot example: a spoken command becomes a localized caller, a turn, a visual acquisition, an approach, and a sit. My M.S. thesis builds MOSAIC GROOT for the GO2 and asks: when a robot keeps the repairs a language model makes to its behavior tree, does it improve with deployment, or does it degrade what already worked? A behavior tree selects and sequences every skill. A language model repairs the tree from the failure trace when a mission fails. In a 2-D simulation it solved 41 of 60 unseen layouts without calling a language model at run time, against 13 for the planner it replaces, which ran on a small local model while a large model wrote the repairs, and every one of six learning runs improved, from 3 to as many as 40 of 100 unseen layouts solved. An early build of the tree executed sit, stand, walk forward and stop on the GO2. Later builds have been evaluated in simulation. The thesis also covers guiding a low-vision handler to a destination under a safety envelope that alone commands motion. Underneath is the layer that notices when learned components fail quietly: fault detection and recovery on a live robot, deploy-time parity gates, out-of-distribution monitoring on policy internals, and acceptance evidence you can re-verify a year later.

I work across the stack: C++ control loops, Python perception and RL, ROS 2 architecture, embedded firmware, CAD, and the GUIs on top. Most of it runs on a Unitree GO2. Each repo below states where its results were validated: on the GO2, on recorded GO2 data, on a workstation, or in simulation.

## Featured Work

### come-here

Links: [repo](https://github.com/yusufdxb/go2-come-here), [demo](https://youtu.be/Ky4fMO8ooio). Status: Live loop on the GO2.

**From the wake phrase to seated at the caller in about 12.8 s, fully onboard.**

Run repeatedly on the GO2 through development and testing. When its turn toward the voice finds nobody in view, as when the direction estimate is wrong, it asks *"Where are you?"* once and turns toward the next call; without a confident voice direction it does not walk. In a logged blind trial, caller position undisclosed, it reached the seated state about 12.8 s after the wake phrase.

<sub>One blind on-robot trial, caller position undisclosed.</sub>

Real-robot assistive autonomy on the Unitree GO2. Someone says *"come here"* from outside the camera's field of view and the robot has to solve the whole problem, onboard the Jetson: **hear the caller, localize them, turn, visually acquire them, approach, stop, sit.** The ReSpeaker array's firmware DOA register gives the bearing (software SRP-PHAT failed on the mounted array, a documented finding), a bounded whole-token Whisper matcher gates the wake so ordinary lab talk does not trigger it, the turn closes on `/utlidar/robot_odom` yaw, then YOLO11n takes over for acquisition, alignment, approach, and a bounding-box stop at 75% of frame height.

The stack can be launched through a systemd unit on the Jetson, and it refuses to arm unless the robot is already standing. Person detection carries no identity. The robot approaches the person it detects, who may not be the caller.

`ROS 2 Humble` `ReSpeaker 4-Mic Array` `Whisper ASR` `YOLO11n` `systemd` `Jetson Orin NX` `Unitree GO2`

### go2-phoenix

Links: [repo](https://github.com/yusufdxb/go2-phoenix), [demo](https://youtu.be/eCzeuW2WKgY) (original policy). Status: Walking on the GO2.

**From 68% to 99% of the commanded distance on the real robot.** Commanded 1.20 m. The original policy walked 0.81 m on average. I measured joint friction on the robot that the simulator lacked, and fine-tuned with friction in training: that policy walked 1.19 m. No arm was fine-tuned without friction, so the trial does not isolate its effect.

<sub>On-robot trial; the plan was written two days before the walks and published after them. Four walks per policy on one free floor, balanced order, tape-measured. Exact permutation p = 0.029. A second retrain with broad friction randomization averaged 1.24 m.</sub>

The learned-control layer under the GO2 autonomy work: closed-loop sim-to-real learning for locomotion. A policy trains on 8,192 simulated GO2s in Isaac Lab, exports to ONNX through a **torch/onnxruntime parity gate** that refuses to ship a checkpoint whose deploy-time numerics drift outside tolerance, then runs behind a ROS 2 safety layer that holds the robot when a stop signal or sensor data is lost. The current version of that layer has been tested in software only. On the real robot the policy holds the stand and takes its first untethered steps on a free floor, between a scripted get-up and a scripted sit. It passed every live stand gate at zero command (2 s, 5 s and three 10 s windows, body tilt under 0.09 rad, no safety-layer interventions).

In its first walks, before the retrain, it walked with a measured tracking gap: about 60% of the commanded forward distance and 20% of the commanded turn, against 89% and 76% for the same profile in MuJoCo. An active probe on the hung robot measured 0.17-0.96 N m of static joint friction that the training simulator never modelled, and replaying the walk in MuJoCo at 1.25x the measured values gives about the robot's distance (0.72 m against 0.71 m) but still turns more than the robot did (25 against 18 degrees).

`Isaac Lab` `PPO` `ONNX` `ROS 2` `Sim-to-Real` `Unitree GO2`

### FETCH (GuideDog-X)

Links: repo private, [demo](https://youtu.be/06XPfwwHZ3M). Status: Voice + conversation live on the GO2.

**Ask the GO2 to describe the room and it answers aloud: motion and safety run onboard, the vision-language model on a workstation, and the voice in the cloud.**

<sub>Voice-triggered three-view scans that ran to the end took 22.4 to 31.2 s on the robot. Onboard: microphone, wake word, command rules, motion and safety. Workstation: the vision-language model, the conversation and, in later runs, speech recognition. Cloud: the default voice (Edge TTS) and the weather.</sub>

A GO2 you talk to. Speech recognition, the language model and the vision-language model run on the robot or on a workstation, without a cloud model. You say *"Fetch, describe the room."* and the robot turns through a yaw-only scan, sends each view to a local vision-language model, and speaks one grounded line per view through its own speaker, each turn waiting for the previous line to finish. The scene question is asked as closed yes/no prompts rather than open description, because an open "scene" field made the model return empty objects on live frames, and a per-view verification pass re-asks each view's top two objects on the same image and drops any that do not get a clean yes.

It also holds a conversation. Weather, the time, small talk and follow-up questions (no wake word needed for 8 s after a reply) are answered from the robot's speaker, most in under 2.5 s, across on-robot trials on the GO2. A chat reply can never call a tool, so small talk never moves the robot.

The key design choice is what commands motion. A **safety envelope is the only publisher on `/cmd_vel`**: the language layer proposes, the envelope disposes, and a wireless deadman on the remote's L1 gates motion by default. Spoken stop is off by default, because *"did you stop?"* once halted the robot mid-conversation; the handheld remote, a stick takeover and the envelope are the halt paths. Room scans run voice-triggered on the real GO2.

`ROS 2 Humble` `Local VLM + LLM (Ollama)` `Whisper ASR` `ReSpeaker 4-Mic Array` `Safety Envelope` `Jetson Orin NX` `Unitree GO2`

## Active M.S. Research

### GO2 Seeing-Eye Dog

Links: [repo](https://github.com/yusufdxb/GO2-seeing-eye-dog). Status: Active Research.

A guide dog has to be summonable. If the handler puts the harness down, sits on a bench, and then wants the robot back, the robot finds them by voice, not by an app or a joystick. This repository implements the **recall** half of that interaction as a ROS 2 stack for the GO2, validated by unit tests on the workstation: a four-channel mic array gives a GCC-PHAT bearing, Whisper parses the command, YOLOv8 plus depth back-projection gives 3D person poses, and a fused audio-visual score must hold across five consecutive frames before the target locks and publishes a Nav2 goal.

`ROS 2 Humble` `GCC-PHAT` `Whisper ASR` `YOLOv8` `RealSense D435i` `Nav2` `C++ Lifecycle Node`

## The GO2 Quadruped Stack

A connected body of work turning a stock quadruped into something that learns, navigates, and recovers on its own.

- **[come-here](https://github.com/yusufdxb/go2-come-here)**: Hears "come here," localizes the voice, turns, finds the person, and walks to them. Audio-visual approach in one loop. Status: wake phrase to seated at the caller in about 12.8 s, fully onboard.
- **[go2-phoenix](https://github.com/yusufdxb/go2-phoenix)**: Sim-to-real locomotion with an ONNX parity gate: an Isaac Lab policy deployed through the gate and a ROS 2 safety layer. Status: distance walked rose from 68% to 99% of the command, four walks per policy.
- **[riskgraph-go2](https://github.com/yusufdxb/riskgraph-go2)**: Persistent route-risk memory: the robot remembers where things went wrong and scores safer paths through an explainable Nav2 overlay. Status: offline route-risk scoring, unit-tested.
- **[go2-semantic-nav](https://github.com/yusufdxb/go2-semantic-nav)**: Open-vocab 3D semantic scene graph feeding a language-grounded Nav2 overlay, targeting a Jetson. Status: 68 ms end-to-end pipeline on a workstation GPU.
- **[go2-audio](https://github.com/yusufdxb/go2-audio)**: Real microphone audio off a GO2 over WebRTC, because the DDS `/audiosender` topic is broken.
- **[go2_omniverse](https://github.com/yusufdxb/go2_omniverse)**: Isaac Sim 5.0 / ROS 2 Jazzy port plus an IMU-driven digital-twin mode mirroring a real GO2. Status: port merged upstream (#84).
- **[ros2-go2-nav2-yolo](https://github.com/yusufdxb/ros2-go2-nav2-yolo)**: Full Gazebo autonomy stack (Nav2 + SLAM Toolbox + CHAMP), a YOLOv8 detector for the real camera, and the non-obvious DDS/TF/SLAM integration bugs documented and fixed.
- **[go2-jetson-setup-guide](https://github.com/yusufdxb/go2-jetson-setup-guide)**: Bringing up a Jetson on a GO2: first boot, SSH, networking, internet sharing, ROS 2 bootstrap.

## Reliability & Observability for Robots

The infrastructure under the autonomy: it detects faults on a live robot, issues audited recovery commands, and turns failures into forensic bundles.

- **[helix](https://github.com/yusufdxb/helix)**: Runtime fault monitoring for ROS 2: detects a fault, decides by fixed rules, and publishes a stop command. Status: ran on the GO2's Jetson; one of three injected faults was detected there, in about 1.8 s. Nothing subscribed to its stop command, so it has not been shown to stop a robot.
- **[BlackBoxRS](https://github.com/yusufdxb/BlackBoxRS)**: Flight recorder and post-failure forensics: one command turns a recorded failure into an incident bundle with a timeline, evidence links, and an adoptable prevention rule. Status: turns a robot failure into a full incident report with one command; validated on a real GO2 recording.
- **[policy-health-monitor](https://github.com/yusufdxb/policy-health-monitor)**: Runtime health monitor for learned policies: reads a policy's internals and the robot's own health signals and arbitrates them into one status with a safe-fallback layer. All C++. Status: 10 of 10 induced faults flagged on a standing GO2 (five frozen policy states, five policies that stopped publishing), no false alarm in 6,001 messages; advisory only.
- **[LabLink](https://github.com/yusufdxb/lablink)**: Finds lab machines and robots by name instead of by IP: a Rust daemon, CLI and desktop app that pin SSH host-key identity, run health checks, and give every device a GREEN / YELLOW / RED / GRAY status. Robots reached through their onboard computer (the GO2 via its Jetson). Status: 0.4.4 public beta (Linux), in daily use in CARES lab.

## Perception, Evaluation & 3D Scene Understanding

- **[supercombo-blindspot](https://github.com/yusufdxb/supercombo-blindspot)** · [demo](https://youtu.be/tnM18XGbNMY): Does a production L2 driving model know when it is blind? Status: [writeup](https://yusufdxb.github.io/papers/silent-collapse-distribution-shift-teardown.pdf) posted · catches a production driving model's silent collapse on CARLA-rendered input, at a 2.41% false-alarm rate on real driving.
- **[av2-city-shift](https://github.com/yusufdxb/av2-city-shift)** · [demo](https://youtu.be/X_JOo6AltDY): Does a trajectory predictor know when it is in a new city, and does its error reach the car's driving? Pre-registered, closed loop, TensorRT. Status: unnecessary hard brakes cut by 44.9% with a pre-registered fix.
- **[openvocab-tsdf](https://github.com/yusufdxb/openvocab-tsdf)**: GPU-accelerated open-vocabulary 3D mapping: build a TSDF and query it in natural language. Status: evaluated on Replica scenes and a Gazebo-simulated GO2 bag.
- **[physx-newton-bench](https://github.com/yusufdxb/physx-newton-bench)**: PhysX vs Newton/MJWarp training in Isaac Lab on matched GO2 configurations, 10 seeds per engine. Status: PhysX reached higher training reward at 300 iterations (8.5, 95% interval 3.8 to 11.2), in simulation, before either had converged. Earlier throughput figures used each engine's stock configuration and are not matched.
- **[inspectnet-cx](https://github.com/yusufdxb/inspectnet-cx)**: Reproducible industrial anomaly-inspection scaffold on an MVTec AD baseline. Status: reproducible on CPU.

## Hardware & Embedded

Where I started, and still the most satisfying when it physically moves.

- **[standup-rl](https://github.com/yusufdxb/standup-rl)** · [demo](https://youtube.com/shorts/btpTydog7Jg): A 101 g two-servo robot that rights itself with an 8-bit RL policy running entirely on an ESP32-C3. The physical robot recovered 15 of 15 falls in one continuous session and 49 of 50 random-direction falls in a campaign.
- **[kestrel-rt](https://github.com/yusufdxb/kestrel-rt)** · [demo](https://youtu.be/AfcJQIyyuUY): Bare-metal Cortex-M4F runtime written from the reset vector up, with an ESP32-S3 network chip isolated behind a budgeted link. **10.4 million control periods, zero missed deadlines**, on the physical board.
- **[RADAR-Telepresence-Robot](https://github.com/yusufdxb/RADAR-Telepresence-Robot)**: Medical telepresence robot: remote teleop, live video with pan-tilt, and real-time SpO₂ / heart-rate monitoring on the hardware prototype, with a Qt 6 operator console.
- **[TicTacToe-3link-robot](https://github.com/yusufdxb/TicTacToe-3link-robot)**: A 3-DOF arm that computes closed-form IK to physically draw X's and O's while a Minimax AI plays optimally.
- **[EcoSort-bin](https://github.com/yusufdxb/EcoSort-bin)**: Multi-sensor fusion (weight + color + IR + ultrasonic) on an Arduino classifies and sorts waste. Finite-state control, no ML.

## Tech Stack

- **Robotics**: ROS 2 Humble + Jazzy, Nav2, lifecycle nodes, tf2, ros2_control, SLAM Toolbox, CycloneDDS, Unitree SDK2, Gazebo, MuJoCo, Isaac Lab, Isaac Sim
- **Learning**: PyTorch, PPO with rsl_rl, sim-to-real, ONNX Runtime + parity gating, TensorRT, CUDA, out-of-distribution detection
- **Perception**: YOLOv8, YOLO-World, CLIP, MobileSAM, OpenCV, RealSense D435i, faster-whisper ASR, GCC-PHAT, open-vocab 3D mapping
- **Autonomy**: LLM and VLM task planning (Ollama, Claude API), skill sequencing, behavior trees
- **Reliability**: Fault detection, incident forensics, fail-closed safety envelopes, acceptance evidence, paired statistical evaluation
- **Embedded**: Jetson Orin NX, Arduino, Raspberry Pi, sensor/actuator integration, firmware
- **Languages**: C++17, Python 3, Rust, MATLAB, C
- **Tools**: Git, Docker, CMake, colcon, pytest, GitHub Actions, Qt 6, Fusion 360
