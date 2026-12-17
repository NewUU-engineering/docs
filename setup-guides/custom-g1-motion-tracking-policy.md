# Train and Deploy a Custom G1 Motion-Tracking Policy

This guide follows the G1 uppercut tracking workflow used in this project. It uses Unitree RL Mjlab, MuJoCo Warp, and RSL-RL, and assumes you have a local NVIDIA GPU. Training does not require Modal.

Follow the five stages in order: set up the tools, retarget a motion, train or resume training, validate in sim2sim, then deploy to the physical robot. Sim2real requires a deployment configuration and runtime that match the trained policy's observations, actions, joints, and reference motion; an ONNX file by itself is not a complete deployment package.

## 1. Set up the tools

### Requirements

- Ubuntu 22.04 is recommended, with an NVIDIA GPU and NVIDIA driver 550 or newer.
- Git and Python 3.11 with the built-in `venv` module.
- A source motion video or a compatible motion CSV/NPZ file.
- Enough free disk space for the repository, Python/CUDA dependencies, logs, and checkpoints.

These instructions clone the repository's default branch, so dependency versions and command-line options come from that checkout. Python 3.11 is recommended. Follow the current [Unitree RL Mjlab setup guide](https://github.com/unitreerobotics/unitree_rl_mjlab/blob/main/doc/setup_en.md) for installation requirements.

Install the Ubuntu system libraries:

```bash
sudo apt update
sudo apt install -y libyaml-cpp-dev libboost-all-dev libeigen3-dev libspdlog-dev libfmt-dev
```

Clone the repository:

```bash
git clone https://github.com/unitreerobotics/unitree_rl_mjlab.git
cd unitree_rl_mjlab
```

Create and activate a virtual environment, then install dependencies:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
python -m pip check
```

Confirm PyTorch can see the GPU before launching a long training job:

```bash
python -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No CUDA GPU detected')"
```

If this reports `False`, fix the NVIDIA driver and PyTorch/CUDA environment first. MuJoCo Warp uses the GPU for simulation.

## 2. Retarget a motion

### Record or choose the source video

For video-based pose estimation, use a continuous clip with one person fully visible from head to feet throughout the action. A fixed camera, clear lighting, an uncluttered background, and clothing that makes limb positions easy to see help pose estimation. Avoid cuts, fast camera movement, occlusion, other people crossing in front, and limbs leaving the frame. Use the highest practical frame rate and resolution, and capture the complete action with some space around the subject. Online services may impose their own file type, duration, and size limits.

### Convert the motion to G1 data

An online video-to-motion or retargeting tool can estimate body motion and retarget it for the Unitree G1. Ensure the result contains the body/joint data, coordinate conventions, timing, and robot variant expected by this repository. A `.npz` extension by itself does not make a file compatible. Keep the original video and record the tool and settings used.

The repository includes `scripts/csv_to_npz.py` for supported G1 motion CSVs. It converts CSV data; it does not estimate poses from video. If your retargeter produces a compatible CSV, place it in `src/assets/motions/g1/` and convert it as follows, substituting the actual input frame rate:

```bash
python scripts/csv_to_npz.py \
  --input-file src/assets/motions/g1/my-motion.csv \
  --output-name my-motion.npz \
  --input-fps 30 \
  --output-fps 50 \
  --robot g1
```

The output is written under `src/assets/motions/g1/`. If your online tool already exports a compatible G1 NPZ, put it in that directory and skip conversion. Use `g1` for the standard 29-DoF model used in this guide; use `g1_23dof` only when the source motion and selected task target that variant.

Before training, verify that the motion loads in the G1 playback workflow, that the subject faces the expected direction, and that there are no large jumps or missing frames.

## 3. Train or resume training

From the `unitree_rl_mjlab` repository root, list the installed task IDs if needed:

```bash
python scripts/list_envs.py
```

### Smoke run

Start with a small number of environments and iterations to catch motion, dependency, or GPU issues:

```bash
python scripts/train.py Unitree-G1-Tracking-No-State-Estimation \
  --motion_file=src/assets/motions/g1/my-motion.npz \
  --env.scene.num-envs=64 \
  --agent.max-iterations=20
```

### Fresh training run

The project uppercut experiment used 512 parallel environments and completed iteration 5999. A comparable fresh run is:

```bash
python scripts/train.py Unitree-G1-Tracking-No-State-Estimation \
  --motion_file=src/assets/motions/g1/my-motion.npz \
  --env.scene.num-envs=512 \
  --agent.max-iterations=6000 \
  --agent.seed=42
```

Reduce `--env.scene.num-envs` if your GPU runs out of memory. The saved project run used 24 rollout steps per environment, a 512/256/128 actor and critic MLP, and PPO. These are reference settings, not a guarantee that a different motion will converge in the same number of iterations.

Logs are written under `logs/rsl_rl/g1_tracking/<timestamp>/`. Keep the full run directory, especially its checkpoints and `params/` configuration files. View learning curves with:

```bash
tensorboard --logdir logs/rsl_rl
```

### Resume training

Use a full training checkpoint (`model_*.pt`), not an inference-only ONNX file. Inspect the installed version's resume flags:

```bash
python scripts/train.py Unitree-G1-Tracking-No-State-Estimation --help
```

The Mjlab CLI accepts configuration overrides, including the motion file and resume options. Resume the specific run/checkpoint using the options shown by `--help`, and pass `--motion_file` plus any custom overrides again. Keep the task, motion format, observation/action dimensions, network configuration, simulator/software versions, and robot variant compatible with the checkpoint.

For this task, a typical explicit resume command is:

```bash
python scripts/train.py Unitree-G1-Tracking-No-State-Estimation \
  --motion_file=src/assets/motions/g1/my-motion.npz \
  --env.scene.num-envs=512 \
  --agent.resume=True \
  --agent.load-run=RUN_NAME \
  --agent.load-checkpoint=model_5500.pt \
  --agent.experiment-name=g1_tracking \
  --agent.max-iterations=1000
```

Replace the run and checkpoint names with files under `logs/rsl_rl/g1_tracking/`. The iteration count's meaning after resume follows the trainer; check its output and options rather than assuming it means a particular final iteration number.

## 4. Deploy in sim2sim

First validate the policy in the training simulator using the same task and motion:

```bash
python scripts/play.py Unitree-G1-Tracking-No-State-Estimation \
  --motion_file=src/assets/motions/g1/my-motion.npz \
  --checkpoint_file=logs/rsl_rl/g1_tracking/RUN_NAME/model_6000.pt
```

Replace `RUN_NAME` and the checkpoint filename with actual values. Check the full motion for balance, tracking quality, joint limits, and collisions. Compare multiple checkpoints; the final checkpoint is not always the best.

For the second simulator, build the simulator and controller from the same repository checkout used for training:

```bash
cd simulate
mkdir -p build && cd build
cmake ..
make -j8
cd ../../deploy/robots/g1
mkdir -p build && cd build
cmake ..
make -j8
```

In `simulate/config.yaml`, select `robot: "g1"`, set `domain_id: 0` and `interface: "lo"`, and set `use_joystick: 0` for keyboard operation. The simulator and controller communicate locally through DDS on loopback; the domain IDs and `lo` interface must match. The MuJoCo window renders the robot, while the keyboard-enabled controller process handles control input.

Build/run this in two terminals from the repository root. In **Terminal 1**, start MuJoCo:

```bash
./simulate/build/unitree_mujoco
```

In **Terminal 2**, start the keyboard-enabled controller with loopback:

```bash
./deploy/robots/g1/build/g1_ctrl --network=lo --keyboard
```

The `--keyboard` option is provided by keyboard-enabled G1 controller builds and may not be present in the default training checkout. Send these keys to the controller process:

| Key | Action |
| --- | --- |
| `2` | Enter FixStand and stand the simulated G1 |
| `4` | Enter Mimic and start the configured tracking motion |
| `1` | Enter Passive (damping/soft stop) |
| `3` | Enter Velocity mode (unneeded for motion playback) |

For a tracking check, press `2`, wait for the robot to stand, then press `4`. Press `1` to exit active control. The `w/a/s/d/q/e` keys and `space` are velocity-mode commands; they do not steer or pause the reference motion while Mimic is active. The deployment controller's FSM has a `Mimic` state for motion tracking. Set its `motion_file` to your G1-compatible NPZ and its `policy_dir` to the directory containing the matching policy package (`exported/policy.onnx` and `params/deploy.yaml`). Add or adapt the motion-specific `Mimic` entry in `deploy/robots/g1/config/config.yaml`.

`scripts/play.py` is a training-simulator playback check; it is not the separate `unitree_mujoco` sim2sim test. Do not proceed to hardware until the same policy and reference motion run correctly in both.

## 5. Deploy sim2real

### Prepare the deployment package

The G1 controller's `Mimic` state loads three matching inputs: the ONNX policy, a deployment configuration, and the reference NPZ motion. The controller reads them from `deploy/robots/g1/config/` and uses the motion's time range from its FSM entry.

1. Copy the trained policy to a motion-specific policy directory, for example `deploy/robots/g1/config/policy/mimic/my_motion/exported/policy.onnx`.
2. Put the matching G1 reference motion at `deploy/robots/g1/config/policy/mimic/my_motion/params/my_motion.npz` (or set the FSM `motion_file` to its actual path).
3. Provide `params/deploy.yaml` for this exact trained policy. It must match the training observation terms and order, observation scaling/history, action mapping, joint ordering, PD gains, and control timestep. Do not use the generic velocity policy's deploy YAML for motion tracking. Compare it against the saved `params/env.yaml` and the G1 `Mimic` runtime implementation. This guide skips setting up a separate deployment exporter; if your run did not produce a matching deployment YAML, generate or validate one with your existing deployment workflow before proceeding. An ONNX file alone is insufficient.
4. Add a motion-specific `Mimic` entry in `deploy/robots/g1/config/config.yaml` with `policy_dir`, `motion_file`, `time_start`, `time_end`, and the desired transition back to `Passive` or another supported state. Keep a short safe section for initial tests.
5. Rebuild the G1 controller after changing code or deployment configuration, and repeat the full sim2sim validation.

The repository documents `cyclonedds` and `unitree_sdk2` as deployment dependencies. Build and configure them using the upstream instructions. Confirm the robot's exact G1 model/DoF variant and its policy joint map match the training model.

### Run on the physical robot

Only test after successful sim2sim validation, with a qualified operator, a clear area, and an accessible stop method. Start with the robot supported and damping enabled, use low-risk motion segments, and keep the operator at the emergency stop. Stop immediately if the robot falls, oscillates, or behaves differently from simulation.

Follow Unitree's startup procedure: keep the robot supported, power it on, and wait for zero-torque mode. The upstream instructions use `L2 + R2` to enter debug mode with joint damping. Connect the control PC to the robot over Ethernet and configure the PC interface for the robot's network (the upstream example uses `192.168.123.222` with netmask `255.255.255.0`). Check your actual network interface name before launching. Use the physical robot's interface for hardware; `lo` is for sim2sim only.

Run the controller from the repository root with that Ethernet interface. The upstream example uses `enp5s0`; replace it with the interface name on your machine:

```bash
./deploy/robots/g1/build/g1_ctrl --network=YOUR_ROBOT_INTERFACE
```

If your local controller build supports `--keyboard`, you may add it and use the keyboard FSM mappings instead of a gamepad. Follow the repository's controller procedure to enter the `Mimic` FSM state and start the selected clip. Do not use the `lo` loopback interface for the physical robot. Review the [upstream deployment instructions](https://github.com/unitreerobotics/unitree_rl_mjlab) for the current hardware sequence and controls.

## Troubleshooting

- **CUDA is unavailable:** Check the NVIDIA driver and the GPU-enabled PyTorch installation.
- **Motion file will not load:** Confirm the format is supported by your installed version and that the retargeted file matches G1 joints, coordinate frame, units, and frame rate.
- **Out of GPU memory:** Lower `--env.scene.num-envs`.
- **Policy tracks poorly:** Check the source video and retarget first, then inspect playback and TensorBoard before changing rewards or network settings.
- **Controller rejects the policy or behaves differently:** Check ONNX/deploy YAML consistency, observation order and scaling, joint mapping, timing, and motion path. Do not troubleshoot mismatched deployment configuration on the physical robot.

## References

- [Unitree RL Mjlab README](https://github.com/unitreerobotics/unitree_rl_mjlab/blob/main/README.md)
- [Unitree RL Mjlab setup guide](https://github.com/unitreerobotics/unitree_rl_mjlab/blob/main/doc/setup_en.md)
- [G1 motion tracking controller implementation](https://github.com/unitreerobotics/unitree_rl_mjlab/blob/main/deploy/robots/g1/src/State_Mimic.cpp)
