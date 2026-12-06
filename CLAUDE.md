# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`drl_grasping` (v2.0.0) is an `ament_cmake` ROS 2 package with a Python module providing Gym
environments for deep-RL robotic manipulation (Reach, Grasp, GraspPlanetary) simulated in
Ignition Gazebo Fortress through a fork of gym-ignition, controlled via MoveIt 2 (pymoveit2),
with several observation variants (state, RGB/depth images, octrees). Agents are trained with
Stable-Baselines3 / sb3-contrib (TD3, SAC, TQC), optionally with an O-CNN octree feature extractor;
an experimental DreamerV2 setup exists for image observations. Target stack: Ubuntu 20.04,
Python 3.8, ROS 2 Galactic, Ignition Fortress.

## Build

Local (inside a ROS 2 Galactic workspace, see README "Option B"):

```bash
pip3 install -r drl_grasping/python_requirements.txt   # torch cu113, SB3 1.4.0, open3d, ...
vcs import < drl_grasping/drl_grasping.repos
IGNITION_VERSION=fortress rosdep install -y -r -i --rosdistro ${ROS_DISTRO} --from-paths .
colcon build --merge-install --symlink-install --cmake-args "-DCMAKE_BUILD_TYPE=Release"
source install/local_setup.bash
```

gym-ignition (fork `AndrejOrsula/gym-ignition`, branch `drl_grasping`), O-CNN (fork
`AndrejOrsula/O-CNN`) and iDynTree are NOT in `drl_grasping.repos`; they are built outside
colcon (see the `Dockerfile` for the exact steps).

`CMakeLists.txt` only installs the Python module, `scripts/*.py`, `examples/*.bash` (into
`lib/drl_grasping`, so they run with `ros2 run drl_grasping <name>`) and the `launch/`, `rviz/`
and `drl_grasping/envs/worlds/` directories (into `share/drl_grasping`).

## Run

Every entry point is a launch file that includes `launch/sim/sim.launch.py` (MoveIt 2
`move_group` of `<robot_model>_moveit_config`, `ros_ign_bridge` for `/clock`, static TF,
optional RViz 2) and starts one script from `scripts/` as a node. The `examples/ex_*.bash`
scripts just print and `exec` the corresponding `ros2 launch` command with common arguments
(edit the variables at their top). Use `ros2 launch drl_grasping <file> --show-args`.

| Example | Launch file | Script |
| --- | --- | --- |
| `ex_random_agent.bash` | `random_agent.launch.py` | `random_agent.py` (random actions, optional `check_env`) |
| `ex_train.bash` | `train.launch.py` | `train.py` (SB3 via `utils/exp_manager.py`) |
| `ex_evaluate.bash`, `ex_evaluate_pretrained_agent.bash` | `evaluate.launch.py` | `evaluate.py` |
| `ex_evaluate_real.bash` | `real/real_lunalab_summit_xl_gen.launch.py` (real robot, MoveIt 2 via ROS 1 controllers) | `evaluate.py` run separately with `DRL_GRASPING_REAL_EVALUATION=True` |
| `ex_optimize.bash` | `optimize.launch.py` | `train.py` (Optuna hyperparameter search) |
| `ex_train_dreamerv2.bash` | `train_dreamerv2.launch.py` | `train_dreamerv2.py` (needs `INSTALL_DREAMERV2` build) |

```bash
ros2 launch drl_grasping random_agent.launch.py seed:=42 robot_model:=panda env:=Grasp-Gazebo-v0 check_env:=false render:=false enable_rviz:=false log_level:=warn
ros2 launch drl_grasping train.launch.py robot_model:=panda env:=Grasp-OctreeWithColor-Gazebo-v0 algo:=tqc log_folder:=... tensorboard_log:=...
ros2 launch drl_grasping evaluate.launch.py robot_model:=panda env:=Grasp-Octree-Gazebo-v0 algo:=tqc log_folder:=... reward_log:=... n_episodes:=200
rviz2 -d $(ros2 pkg prefix --share drl_grasping)/rviz/drl_grasping.rviz   # remote visualization
ign gazebo -g                                                             # Gazebo GUI client
```

`robot_model` is `panda` or `lunalab_summit_xl_gen` (mobile; default of the launch files).
The `pretrained_agents` submodule is commented out in `.gitmodules` and incompatible with 2.0.0.

## Tests and lint

There are no unit tests (`BUILD_TESTING` only enables `ament_lint_auto` from `package.xml`).
Formatting/lint is pre-commit (`.git_hooks/setup.bash` installs it): isort (`--profile black`),
black, beautysh, mdformat, hadolint, codespell and the standard pre-commit hooks.
`scripts/random_agent.py --check-env true` runs SB3's `check_env` on an environment.

## Architecture (`drl_grasping/`)

- `envs/__init__.py` — **the single place where environments are configured and registered**
  with `gym.envs.registration.register`. Importing `drl_grasping.envs` registers everything
  (it must also import `open3d` and `stable_baselines3` before `gym_ignition`). For each task
  it defines `*_KWARGS` (task), `*_KWARGS_OCTREE`/`*_DEPTH_IMAGE`, `*_KWARGS_SIM` (physics rate,
  world SDF), `*_KWARGS_RANDOMIZER(_CAMERA)` and `*_KWARGS_CURRICULUM` dicts. Two IDs per variant:
  - `<Task>[-<Obs>]-v0`: the task itself, entry point
    `gym_ignition.runtimes.gazebo_runtime:GazeboRuntime` (or `envs.runtimes:RealEvaluationRuntime`
    when env var `DRL_GRASPING_REAL_EVALUATION` is true), `task_cls` from `envs/tasks`.
  - `<Task>[-<Obs>]-Gazebo-v0`: wrapped by `envs.randomizers:ManipulationGazeboEnvRandomizer`
    (`env: "<Task>-v0"` plus randomizer kwargs). **These are the IDs used by scripts, launch files
    and hyperparams.** Plain `-Gazebo-v0` variants set `camera_enable: False` (state observations).
  - Tasks/obs: Reach {state, ColorImage, DepthImage, Octree, OctreeWithIntensity, OctreeWithColor};
    Grasp {state, Octree, OctreeWithIntensity, OctreeWithColor}; GraspPlanetary {state, MonoImage,
    ColorImage, DepthImage, DepthImageWithIntensity, DepthImageWithColor, Octree,
    OctreeWithIntensity, OctreeWithColor}. Any kwarg can be overridden with
    `--env-kwargs key:value` / `env_kwargs:=...` (e.g. `robot_model:"panda"`).
- `envs/tasks/` — gym-ignition `Task`s. `manipulation.py` (`Manipulation`, also an rclpy `Node`
  spinning in a thread) owns MoveIt 2 / servo / gripper control via pymoveit2, TF and the action
  helpers; `reach/`, `grasp/`, `grasp_planetary/` add action/observation spaces, rewards and the
  image/octree variants; `curriculums/` holds the staged reward curriculum used by Grasp tasks
  (provides `info["is_success"]`).
- `envs/randomizers/manipulation.py` — builds/randomizes the world on every reset (robot, terrain,
  lights, objects, camera, gravity, world plugins incl. the Sensors system with `ogre2`).
- `envs/models/` — scenario model wrappers: `robots/` (panda, lunalab_summit_xl_gen via xacro→SDF),
  `objects/` (primitives, random meshes from SDF model datasets/Fuel, random lunar rocks), `terrains/`,
  `lights/`, `sensors/camera.py`; `utils/model_collection_randomizer.py` processes SDF datasets.
- `envs/perception/` — `CameraSubscriber` (ROS 2 subscription to camera topics bridged from
  Gazebo) and `octree.py` (point cloud → O-CNN octree).
- `envs/control/` — re-exports pymoveit2 (`MoveIt2`, `MoveIt2Servo`, `MoveIt2Gripper`, `GripperCommand`).
- `envs/runtimes/real_evaluation.py` — runtime for evaluating on the real robot.
- `envs/worlds/` — base SDF worlds (`default.sdf`, `lunar.sdf`).
- `drl_octree/` — `OctreeCnnPolicy`/image policies for TD3/SAC/TQC, O-CNN feature extractor and an
  octree-aware replay buffer.
- `utils/` — adapted from rl-baselines3-zoo: `exp_manager.py`, `hyperparams_opt.py`, callbacks,
  wrappers, `utils.py` (`ALGOS`, `StoreDict`, `str2bool`).

## Hyperparameters

`hyperparams/{sac,td3,tqc}.yml` hold one section per `*-Gazebo-v0` env ID (16 each).
`ExperimentManager.read_hyperparameters` loads `hyperparams/<algo>.yml` resolved relative to the
real path of `exp_manager.py` (works with `--symlink-install`), so env IDs must match exactly.

## External dependencies (`drl_grasping.repos`)

pymoveit2, panda_ign_moveit2 (Panda description + MoveIt config), lunalab_summit_xl_gen (`ros2`
branch), ros_ign (`galactic`), ign_ros2_control (fork, `devel`), ros2_controllers (fork,
`jtc_effort`) and a moveit2 fork (`ign_sim_time`). Python deps in `python_requirements.txt`
(torch 1.10.1+cu113, stable-baselines3/sb3-contrib 1.4.0, open3d 0.13, optuna, pcg-gazebo, trimesh).
The `Grasp` task's random meshes come from model datasets (`scripts/utils/dataset/*.bash`,
Google Scanned Objects via Fuel); the prebuilt Docker image ships them.

## Docker

Upstream: `Dockerfile` (base `nvidia/cudagl:11.4.2-devel-ubuntu20.04`; build args
`INSTALL_DREAMERV2`, `DOWNLOAD_DATASETS`, `UNILU_GITLAB_ACCESS_TOKEN` for private textures/SDF models),
`.docker/build.bash`, `.docker/run.bash` (requires the NVIDIA runtime, `--network host`, X11) and
the prebuilt `andrejorsula/drl_grasping:2.0.0` (= `latest`, ~12 GB download, 25 GB on disk, includes
datasets). Its entrypoint `.docker/internal/entrypoint.bash` sources the workspace, selects
CycloneDDS (`.docker/internal/cyclonedds.xml`) and derives `IGN_PARTITION`/localhost-only
networking from `ROS_DOMAIN_ID`. The ROS apt key inside that image has expired, so `apt-get`
must skip `sources.list.d` (see `docker/Dockerfile.demo`).

CPU-only headless demo (no NVIDIA GPU needed) — `docker/Dockerfile.demo` layers Mesa + Xvfb and
the local checkout on top of the prebuilt image; `docker/demo/run_demo.bash` starts
`sim.launch.py` and `docker/demo/demo_random_agent.py` (random agent, per-step logging,
`[demo] RESULT: PASS|FAIL`). Camera/octree observations render with ogre2 inside Xvfb on Mesa llvmpipe.

```bash
docker build -f docker/Dockerfile.demo -t drl_grasping:demo .
docker run --rm --name dg_demo -e ROS_DOMAIN_ID=23 --shm-size=1g drl_grasping:demo   # Grasp-Octree-Gazebo-v0
docker run --rm --name dg_demo -e ROS_DOMAIN_ID=23 -e DEMO_ENV=Grasp-Gazebo-v0 drl_grasping:demo
```

Options (`DEMO_ENV`, `DEMO_ROBOT`, `DEMO_EPISODES`, `DEMO_GUI=1` with `-e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix`, ...)
are documented in the header of `docker/Dockerfile.demo`.

GPU headless demo (NVIDIA, no host X server needed) — `docker/Dockerfile.gpu` layers VirtualGL 3.1.1
on `drl_grasping:demo`; `docker/demo/run_demo_gpu.bash` starts Xvfb and runs everything under
`vglrun -d egl`, so ogre2 renders the camera on the GPU through EGL (Fortress' `--headless-rendering`
is not reachable because gym-ignition creates the server). The default agent is
`docker/demo/demo_policy_agent.py`: TQC `OctreeCnnPolicy` with the `hyperparams/tqc.yml` policy_kwargs
on CUDA, random weights, inference only (no training). Verified on an RTX 3090 (2 x 100 steps, PASS).

```bash
docker build -f docker/Dockerfile.gpu -t drl_grasping:gpu .
docker run --rm --name dg_gpu --gpus all -e ROS_DOMAIN_ID=24 --shm-size=1g drl_grasping:gpu
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/andrejorsula__drl_grasping:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/andrejorsula__drl_grasping:demo osrr/andrejorsula__drl_grasping:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
