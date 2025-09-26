## Unitree Go2 Demo: Train and Run (Sim-to-Real)

This guide walks you through a pragmatic workflow to train a locomotion policy for the Unitree Go2 in simulation and run a simple demo on the real robot. It focuses on a safe, reproducible setup that works with common tools (ROS 2 + a simulation RL stack).

The workflow has three phases:
- Train in simulation (recommended: GPU-accelerated simulator with PPO)
- Validate policy in sim and export (TorchScript/ONNX)
- Deploy to robot and run a ROS 2 "demo" node that executes the policy

> Note
> - This document targets Go2 EDU. Ensure you have the proper licenses and access to Unitree SDK/ROS 2 packages for Go2.
> - Pick your preferred sim stack (Isaac Lab/Legged Gym, MuJoCo, RaiSim). The steps are similar regardless of the exact choice.

---

### 1) Prerequisites

- Hardware
  - Unitree Go2 EDU, fully charged battery, joystick remote, a flat open area for first runs.
  - A base station laptop (Ubuntu 20.04/22.04 recommended) with NVIDIA GPU for training.

- Software on the base station
  - Conda or venv for Python environments
  - PyTorch with CUDA (matching your GPU drivers)
  - ROS 2 (Humble or Foxy) on the machine that will talk to the robot
  - A simulation RL stack. Common choices:
    - Isaac Lab / Legged Gym
    - MuJoCo (with a Go2 model) + Gymnasium
    - RaiSim + bindings

- Software on the robot (Go2)
  - Official Unitree SDK/ROS 2 packages for Go2 (check your vendor portal)
  - Network access to your base station or copy of your exported policy on robot-side computer

- Safety
  - Use a safety tether for first real runs
  - Keep a hand on the joystick emergency stop
  - Start with low speed limits and a flat surface

---

### 2) Environment setup (base station)

Create a clean environment and install core dependencies.

```bash
# Create environment (example with conda)
conda create -n go2-demo python=3.10 -y
conda activate go2-demo

# Install PyTorch (choose the right CUDA version for your system)
# See: https://pytorch.org/get-started/locally/
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# ROS 2 (optional on the training machine; required on the deployment/control machine)
# Follow official instructions for your Ubuntu + ROS 2 distro

# Simulator + RL stack (choose one). Examples:
# 1) Isaac Lab / Legged Gym style stack
pip install hydra-core omegaconf numpy scipy gymnasium
# Install simulator packages per their docs (may require NVIDIA drivers and extra steps)

# 2) MuJoCo + Gymnasium
pip install mujoco gymnasium

# Logging/monitoring (optional)
pip install wandb tensorboard
```

---

### 3) Train in simulation

Below is a template flow using PPO. Replace commands with the ones from the sim stack you choose (task names, config files, etc.).

```bash
# Example: launch training with PPO
python scripts/train.py \
  task=go2_flat \
  algo.ppo.total_steps=10_000_000 \
  algo.ppo.num_envs=2048 \
  algo.ppo.lr=3e-4 \
  sim.headless=true \
  logging.wandb=true logging.project=go2_demo

# Periodically evaluate
python scripts/eval.py task=go2_flat checkpoint=checkpoints/ckpt_10M.pt
```

Training tips:
- Start on flat terrain with conservative domain randomization.
- Tune reward shaping and episode terminations for stability.
- Increase terrain difficulty only after flat-ground policy is robust.
- Track success metrics (falls per minute, energy, tracking error).

---

### 4) Export the policy

Export to a portable format that your runtime node can load without the training framework.

```bash
# Example: export to TorchScript
python tools/export_policy.py \
  --checkpoint checkpoints/ckpt_10M.pt \
  --output artifacts/go2_policy.ts

# Or export to ONNX
python tools/export_policy.py \
  --checkpoint checkpoints/ckpt_10M.pt \
  --onnx artifacts/go2_policy.onnx
```

Validate the exported artifact by running an evaluation that loads the exported file, not the training checkpoint.

---

### 5) Robot bringup (Go2)

Follow Unitree's official documentation for Go2 bringup and ROS 2. At a high level:

1. Power on the robot and joystick remote.
2. Ensure your control machine can communicate with the robot (same network; confirm ping/SSH).
3. Launch the vendor bringup to expose ROS 2 topics and services for Go2.
4. Confirm `/tf`, `/joint_states`, and motion command topics exist.

Common checks:

```bash
# On the control machine
ros2 topic list | grep -E "cmd_vel|joint|imu|odom"
ros2 echo /odom | head -n 5
```

If you do not use ROS 2, use the official Unitree SDK API to send joint-level targets. The deployment node below shows a ROS 2 velocity-command option first, then a torque-level outline.

---

### 6) Deployment options

Pick ONE depending on how your policy was trained.

#### Option A: High-level velocity policy (publish `geometry_msgs/Twist`)

If your policy outputs base velocity (vx, vy, yaw rate), you can wrap it in a ROS 2 node that publishes to the Go2 velocity topic (commonly `/cmd_vel` or a vendor-specific equivalent).

```bash
# Example runtime (Python): load TorchScript, subscribe to a goal topic, publish cmd_vel
ros2 run go2_demo policy_cmd_vel \
  --policy artifacts/go2_policy.ts \
  --rate 50 \
  --vx_limit 0.3 --vy_limit 0.2 --yaw_rate_limit 0.6
```

Key points:
- Use rate limiting and low-pass filtering on velocity commands.
- Start with small limits and gradually increase only after stable behavior.
- Add an estop and a deadman switch (no command -> stop).

#### Option B: Low-level torque/position policy (Unitree SDK)

If your policy outputs joint-level torques or positions, you will interface via Unitree's SDK. This typically runs a real-time loop that:

1. Reads robot state (joint positions, velocities, IMU).
2. Runs your policy forward pass.
3. Sends joint commands with safety clamps and watchdogs.

Checklist:
- Real-time friendly runtime (pin CPU core, avoid Python GC pauses, pre-load models)
- Saturation limits for torques/positions/velocities
- Foot contact detection and fall protection
- Immediate estop on watchdog timeout or NaNs

---

### 7) End-to-end smoke test (dry run)

Before putting the robot on the ground, run the full stack with the robot in a harness or on a stand:

1. Start bringup; confirm joint states and IMU are publishing.
2. Start your policy node in idle mode (publish zero commands for 5 seconds).
3. Command small forward velocity (e.g., 0.05 m/s) for 2 seconds, then stop.
4. Verify no watchdog triggers, no large spikes.

---

### 8) Logging and monitoring

- Record ROS 2 bags during first runs.
- Log policy inputs/outputs at low rate for post-mortem analysis.
- Use an IMU/foot-contact plotter dashboard if available.

---

### 9) Troubleshooting

- Robot does not move
  - Check topic names; vendor bringup may use robot-specific namespaces.
  - Verify estop state; some remotes default to stop until a specific button is held.

- Motion unstable
  - Cut speed limits in half; increase smoothing.
  - Verify frames: velocity commands should be in the correct frame (usually base frame).
  - Ensure IMU alignment and foot contact estimation are correct in your runtime.

- Policy looks good in sim but bad on hardware
  - Increase domain randomization during training.
  - Calibrate timing; ensure control frequency on robot matches training.
  - Add state estimation filters similar to sim sensors.

---

### 10) Minimal checklist for a safe first run

- Low speed limits set and verified (vx ≤ 0.15 m/s)
- Estop, watchdog, and deadman switch tested
- Flat, open area with safety tether
- Battery > 60%
- Policy validated offline with exported artifact loader

---

### Example file layout

```
go2-demo/
  artifacts/
    go2_policy.ts
    go2_policy.onnx
  scripts/
    train.py
    eval.py
  tools/
    export_policy.py
  ros2_ws/
    src/
      go2_demo/          # ROS 2 package with runtime node
```

---

### References

- Unitree Go2 official docs and SDK for ROS 2 and low-level APIs
- Your chosen simulator docs (Isaac Lab / Legged Gym, MuJoCo, RaiSim)
- PPO background: stable baselines style references and tutorials

