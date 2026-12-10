# CLAUDE.md

## What this is

drl_grasping (Orsula, Bøgh, Olivares-Mendez, Martinez, "Learning to Grasp on the Moon from 3D Octree Observations
with Deep Reinforcement Learning", IROS 2022): a ROS 2 Galactic (ament_cmake + Python) package with Gym
environments for robotic grasping (Reach, Grasp, GraspPlanetary) simulated in Ignition Gazebo Fortress through
gym-ignition, arm control through MoveIt 2, image / octree observations, and Stable-Baselines3 agents (TD3, SAC,
TQC; plus DreamerV2) with an O-CNN octree feature extractor. The paper's contribution is DRL training; only
simulation and inference are in scope for the replication.

## Layout

- `drl_grasping/envs/` - `tasks/` (reach, grasp, grasp_planetary, curriculums), `models/` (robots: panda,
  lunalab_summit_xl_gen, objects, terrains), `randomizers/` (domain randomization), `perception/` (camera,
  octree), `control/` (MoveIt 2), `runtimes/`, `worlds/`. Env IDs such as `Grasp-Octree-Gazebo-v0`,
  `GraspPlanetary-OctreeWithColor-Gazebo-v0`, `Reach-Gazebo-v0`.
- `drl_grasping/drl_octree/` - octree observations and the `OctreeCnnFeaturesExtractor` / `OctreeCnnPolicy`.
- `scripts/` - `random_agent.py`, `train.py`, `evaluate.py`, `preload_replay_buffer.py`, `train_dreamerv2.py`.
- `launch/` - `random_agent.launch.py`, `train.launch.py`, `evaluate.launch.py`, `optimize.launch.py`,
  `sim/sim.launch.py` (move_group, ros_ign_bridge for `/clock`, static TF), `real/`.
- `examples/ex_*.bash` - wrappers for random agent, train, evaluate (pretrained / real), optimize.
- `hyperparams/` - per-algorithm hyperparameters (`tqc.yml`, ...). `pretrained_agents` is a commented-out
  submodule in `.gitmodules`; the released agents do not fit v2.0.0.
- `Dockerfile` + `.docker/` (upstream: `build.bash`, `run.bash`, `devel.bash`, `host/install_docker_with_nvidia.bash`):
  Ubuntu 20.04, CUDA 11.4 cudagl, ROS 2 Galactic, Ignition Fortress, MoveIt 2, gym-ignition, O-CNN, model datasets.
  Prebuilt as `andrejorsula/drl_grasping:<tag>` on Docker Hub (~25 GB on disk). Kept untouched.

## Build / run (upstream)

```bash
docker pull andrejorsula/drl_grasping:${TAG:-latest}     # or .docker/build.bash
.docker/run.bash ${TAG:-latest} ${CMD}                   # NVIDIA GPU + GUI, sets ROS_DOMAIN_ID
ros2 launch drl_grasping random_agent.launch.py robot_model:=panda env:=Reach-Gazebo-v0 \
    check_env:=false render:=false enable_rviz:=false
```

## Docker (replication)

Both images build on the upstream prebuilt `andrejorsula/drl_grasping:2.0.0` (building the upstream Dockerfile needs
a private GitLab token for some assets). The upstream ENTRYPOINT (sources the workspace,
configures CycloneDDS and `IGN_PARTITION`) is kept.

- `docker/Dockerfile.demo` (CPU, headless): apt with `-o Dir::Etc::sourceparts=-` because the ROS apt key in the
  base image expired (`EXPKEYSIG F42ED6FBAB17C654`); adds Mesa (llvmpipe) + Xvfb; overlays the local checkout and
  rebuilds only `drl_grasping`; clears the baked-in `DISPLAY`/`XAUTHORITY`, sets `LIBGL_ALWAYS_SOFTWARE=1`,
  `CUDA_VISIBLE_DEVICES=""`.
- `docker/demo/run_demo.bash` (CMD of the demo image): starts `launch/sim/sim.launch.py` in the background, runs
  the agent (`DEMO_AGENT`, default `demo_random_agent.py`) which creates the Gazebo env in-process and steps it,
  samples `/clock` and `/joint_states` rates; Xvfb is used automatically for Image/Octree envs without
  `DISPLAY`. Env: `DEMO_ENV` [Grasp-Octree-Gazebo-v0], `DEMO_ROBOT` [panda | lunalab_summit_xl_gen],
  `DEMO_EPISODES` [2], `DEMO_SEED` [42], `DEMO_TIMEOUT` [900], `DEMO_GUI` [0], `DEMO_XVFB` [auto],
  `DEMO_LOG_LEVEL` [warn], `DEMO_LOG_DIR` [/tmp/drl_grasping_demo].
- `docker/demo/demo_random_agent.py` - random actions, per-step logging; `[demo] RESULT: PASS|FAIL` (all episodes
  finished, finite rewards, observations inside the observation space, step rate > 0).
- `docker/Dockerfile.gpu` (`FROM drl_grasping:demo`): VirtualGL 3.1.1, undoes the CPU-only env,
  `NVIDIA_DRIVER_CAPABILITIES=all`. `docker/demo/run_demo_gpu.bash` starts Xvfb `:99` and runs `run_demo.bash`
  under `vglrun -d egl`, so ogre2's GLX calls render on the NVIDIA GPU through EGL without a host X server
  (Fortress' `--headless-rendering` cannot be used because gym-ignition creates the server itself).
- `docker/demo/demo_policy_agent.py` (GPU default agent): TQC with `OctreeCnnPolicy` and the `hyperparams/tqc.yml`
  policy_kwargs on `cuda`, acting with `policy.predict` - inference only, random weights, no training; prints
  inference latency and `[gpu-demo] RESULT: PASS|FAIL` (also requires a CUDA device and valid actions).

```bash
# CPU (Mesa llvmpipe; 2 episodes x 100 steps, ~4 min)
docker build -f docker/Dockerfile.demo -t drl_grasping:demo .
docker run --rm --name dg_demo -e ROS_DOMAIN_ID=23 --shm-size=1g drl_grasping:demo
# GPU (ogre2 via VirtualGL/EGL, TQC OctreeCnnPolicy on CUDA)
docker build -f docker/Dockerfile.gpu -t drl_grasping:gpu .
docker run --rm --name dg_gpu --gpus all -e ROS_DOMAIN_ID=24 --shm-size=1g drl_grasping:gpu
docker run --rm --name dg_gpu --gpus all -e ROS_DOMAIN_ID=24 --shm-size=1g \
    -e DEMO_ENV=GraspPlanetary-OctreeWithColor-Gazebo-v0 -e DEMO_ROBOT=lunalab_summit_xl_gen drl_grasping:gpu
# optional GUI (RViz 2 + Gazebo client) on the host X server
xhost +local:root
docker run --rm --name dg_gui -e ROS_DOMAIN_ID=23 --shm-size=1g -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix \
    -e DEMO_GUI=1 drl_grasping:demo
```
Data (model datasets) is bundled in the base image. The base image is ~25 GB; the demo and GPU layers add
< 0.1 GB (~2 min build on top of the pulled image).

Replication result: the CPU demo passes (random agent episodes complete in `Grasp-Octree-Gazebo-v0` with octree
observations rendered on CPU). GPU re-run 2026-12-04 on an RTX 3090: OpenGL renderer NVIDIA via VirtualGL, policy
on cuda:0 (3.98M parameters), 200 steps at ~2 steps/s, inference median 28 ms, `[gpu-demo] RESULT: PASS`.

Known issues: the untrained policy gives nearly constant actions, so no grasp succeeds (return -0.5 = 100 steps x
-0.005); this checks the pipeline, not the paper's success rates. Training (the paper's main contribution) and the
pretrained agents (incompatible with 2.0.0) were not replicated. A host X server owned by the login screen cannot
be used, hence Xvfb + VirtualGL.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/andrejorsula__drl_grasping:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/andrejorsula__drl_grasping:demo osrr/andrejorsula__drl_grasping:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
