# CLAUDE.md

Guidance for Claude Code when working with this repository.

## What it is

`multipanda_ros2`: a ROS 2 Humble / `ros2_control` framework for one or more Franka Emika Panda arms, with the same
controllers on the real robot (libfranka 0.9.2) and in MuJoCo 3.2.0. Paper: "Bridging the Sim-to-Real Gap with
multipanda_ros2", ICRA 2026 (arXiv 2602.02269).

## Build

Authors' way: `./tools/setup_env` builds the image of `tools/Dockerfile`, `./run` starts it (privileged, host network,
display), then `colcon build` in `~/multipanda_ws`. The submodule `mujoco_ros_pkgs` (the authors' fork) is needed.

## Run

- `ros2 launch franka_bringup franka_sim.launch.py` (single arm; also starts `cartesian_impedance_controller` and rosbridge)
- `ros2 launch franka_bringup dual_franka_sim.launch.py` (arms `mj_left`, `mj_right`)
- `ros2 launch garmi_bringup sim_garmi.launch.py`
- Options of the simulator pass through: `headless:=true no_render:=true unpause:=true`. Headless needs the fix of
  issue #10 (`docker/patches/headless.patch`).

## Architecture

- `franka_hardware`: `real/` (libfranka, one thread per robot) and `sim/` (`FrankaMjHardwareSystem`, a MuJoCo plugin system).
- `mujoco_ros_pkgs/mujoco_ros2_control`: runs `read` + `update` in MuJoCo's passive callback and `write` in the control
  callback, so the control rate is one update per simulation step.
- `franka_multi_mode_controller`: `multi_mode_controller_impl` is the `ros2_control` controller; `multi_mode_controller`
  holds the controllets, the switch engine and `redundancy_resolution.cpp` (collision avoidance, manipulability).
- `franka_example_controllers`: the manufacturer's examples (`comless`) and two with subscribers (`subscriber`).
- `franka_bringup/config/sim/*.yaml`: which controllers and controllets each simulation offers.

## Docker section (replication)

- `docker/Dockerfile.demo`: layered on the authors' image; fetches the submodule, applies the two patches, builds in Release.
- `docker/demo/mpanda_demo.py`: stages `rate`, `loop` (Fig. 3b), `switch` (Sec. VI-A), `controllers`; writes to `/out`.
- `docker/patches/measure.patch`: timers only, plus feature flags from `MPANDA_CA` and `MPANDA_MA`.
