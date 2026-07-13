# sentry_localization

Answers "where am I?" — the EKF, SLAM/AMCL configs, maps, and turret compensation.

```
sentry_localization/
├── config/
│   ├── ekf.yaml                # robot_localization EKF parameters
│   ├── amcl.yaml               # Nav2 AMCL parameters
│   └── slam_toolbox.yaml       # SLAM Toolbox parameters
├── launch/
│   ├── local_localization.launch.py    # EKF + IMU compensator
│   └── global_localization.launch.py   # SLAM or AMCL
├── maps/                       # Pre-built map + keepout/ramp masks
└── scripts/
    ├── turret_joint_state_publisher.py # DEPRECATED — logic moved into comm_hub.py
    ├── imu_turret_compensator.py       # Removes turret motion from IMU before EKF
    └── sim_comm_hub_bridge.py          # Sim equivalent of comm_hub for Gazebo
```

Theory background: [Localization](Localization).

## ekf.yaml

Configures `robot_localization`'s `ekf_node` running at 40 Hz in 2D mode. It publishes `/odometry/filtered` and owns the `odom → base_link` transform on the real robot.

**Inputs fused:**

- **`odom0: /odom`** — from `comm_hub`. Fuses `vx`, `vy`, and `omega` (chassis angular velocity).
- **`imu0: /imu_base_compensated`** — from `imu_turret_compensator`. Fuses only gyro Z (yaw rate). The compensated IMU reinforces the wheel odometry yaw estimate without introducing the turret's own rotation into the chassis pose.

The IMU orientation and linear acceleration are disabled. Only the compensated gyroscope yaw rate is used.

**Sim vs real:** in sim, the EKF uses `/imu_comm_hub` (from `sim_comm_hub_bridge`) and disables `publish_tf` since Gazebo's planar_move plugin already publishes `odom → base_link`. On real hardware, `publish_tf: true` so the EKF owns that transform.

The covariance values here and in `comm_hub.py` are placeholder 0.01s and should eventually be tuned with actual sensor noise measurements (README TODO).

## slam_toolbox.yaml

SLAM Toolbox in `mode: mapping` — builds the map and publishes `map → odom` while doing it (see [Localization § SLAM](Localization#slam-simultaneous-localization-and-mapping) for how it works). Config highlights: `resolution: 0.05` (5 cm/pixel), `max_laser_range: 10.0`, `minimum_travel_distance/heading: 0.2` (no update until the robot moves 20 cm or turns ~11°), loop closure enabled with an 8 m search radius, Ceres pose-graph solver.

## amcl.yaml

Our AMCL parameters, run when `slam:=false` (see [Localization § AMCL](Localization#amcl-algorithm) for how the algorithm works and a full annotated table of these values). Two highlights:

- `robot_model_type: nav2_amcl::OmniMotionModel` — because mecanum wheels move sideways, the default differential model would be lying to it
- Particle count ranges from `min_particles: 1000` up to `max_particles: 15000` — the max is raised so the global scatter can cover the whole arena, the min lowered for a cheap tight cluster once converged

`set_initial_pose` is `false` by default. If the starting pose is known (**simulation only**), pass `seed_initial_pose:=true` with `initial_pose_x/y/yaw` to start converged and skip the global scatter. **Keep it `false` on the real robot** — it starts at an unknown pose and a wrong seed makes AMCL confidently track the wrong position. The convergence procedure (turret sweep + slow drive) is in [Localization § Seeding and Converging AMCL](Localization#seeding-and-converging-amcl).

## global_localization.launch.py

Starts either SLAM Toolbox (mapping mode, when `slam:=true`) or `map_server` + AMCL (`slam:=false`), and hands the map server the map `.yaml` from `maps/`. Either way, the output is the `map → odom` transform. We never run the map server by hand.

Two non-obvious behaviors baked into this launch file:

- **Automatic global scatter:** ~4 seconds after boot (AMCL mode, no seed), it calls `/reinitialize_global_localization`, scattering all particles across the map's free space so AMCL can auto-localize from an unknown start pose. The robot then needs to move (or sweep the turret) to converge — see [Localization § Seeding](Localization#seeding-and-converging-amcl).
- **`cwd='/tmp'` for slam_toolbox:** deliberate. slam_toolbox will happily find and reload a stale `.posegraph` file left in its working directory by a previous run with bad odometry, poisoning the new map. Launching from `/tmp` prevents that. Side effect: saved maps land in `/tmp` too.

## Maps

Each map is a pair of files: a `.pgm` (literally just a grayscale image of the arena — an occupancy grid, see [Path Planning § Occupancy Grids](Path-Planning#occupancy-grids)) and a `.yaml` describing it (resolution in meters-per-pixel, origin, occupancy thresholds).

**To create a new map**, drive the robot around with SLAM running (the default), then save it:

```bash
ros2 service call /slam_toolbox/save_map slam_toolbox/srv/SaveMap "name: {data: 'my_room'}"
```

The files land in `/tmp` (slam_toolbox's working directory — see the launch quirk above). Move them into `src/sentry_localization/maps/`, rebuild, and launch with `map:=my_room.yaml slam:=false`. The full step-by-step workflow, including converging AMCL afterwards, is in [Localization § The Pipeline](Localization#the-pipeline-slam-a-map-then-race-on-amcl).

**Keepout masks** (e.g. `ARCC20263v3Field_keepout.pgm`) were made by painting zones onto a copy of the map in photo editing software. They're loaded into the costmaps when launching with `use_keepout:=true` — see [sentry_navigation § Costmaps](sentry_navigation#costmaps-footprint-and-keepout).

## imu_turret_compensator.py

The IMU is physically mounted on the turret ([sentry_description § IMU](sentry_description#imu)), so raw IMU data contains the turret's motion, not the chassis's. This node subscribes to `/imu` and `/joint_states`, removes centripetal/tangential acceleration and the turret's angular velocity, and publishes `/imu_base_compensated` — the IMU re-expressed in the `base_link` frame, safe for the EKF to fuse. Real robot only.

## sim_comm_hub_bridge.py

The sim equivalent of `comm_hub` for Gazebo — fills in the gaps (like `/imu_comm_hub`) so the rest of the stack cannot tell the difference between sim and real.

## turret_joint_state_publisher.py (DEPRECATED)

The gimbal joint angle computation used to live here as a separate node. It has been merged into `comm_hub.py` ([sentry_communication](sentry_communication#joint-states-merged-from-turret_joint_state_publisher)) so all the MCB data is available in one place. This file remains only for reference.
