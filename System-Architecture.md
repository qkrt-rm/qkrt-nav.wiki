# System Architecture

Autonomous navigation stack for a DJI RoboMaster-style omnidirectional sentry robot: a mecanum-wheeled platform with a decoupled turret/gimbal, two LiDAR sensors, an onboard IMU (mounted on the turret), and a custom serial link to the microcontroller board (MCB) running DJI firmware.

This page is the practical counterpart to the [Full Stack Overview](Full-Stack-Overview) concept page — every topic and node spelled out.

## Stack Overview

| Layer | Technology |
|---|---|
| OS / middleware | Ubuntu 22.04, ROS 2 Humble |
| Robot firmware | DJI RoboMaster MCB (C++, custom) |
| Jetson ↔ MCB link | UART (`/dev/ttyTHS1`, 115 200 baud) using DJI serial frame protocol |
| Sensing | 2× LDLiDAR LD19 (`/dev/ttyUSB0`, `/dev/ttyUSB1`) |
| State estimation | `robot_localization` EKF fusing wheel odometry + turret-compensated IMU |
| Global localization | SLAM Toolbox (mapping mode) or Nav2 AMCL (pre-built map mode) |
| Navigation | Nav2 — SmacPlanner2D, custom `OmniPursuitController`, SmootherServer |
| Robot model | URDF/Xacro with a revolute `gimbal_joint` representing the decoupled turret |
| Simulation | Gazebo Classic with planar-move and joint-state plugins |

## Package Structure

All of our code lives in one ROS2 workspace (called `qkrt-nav` on the robot's Jetson). Inside `src/`, we have 7 packages, and each one has one job:

| Package | Job |
|---|---|
| [sentry_bringup](sentry_bringup) | The launch files that start everything (`real_robot.launch.py` and `simulated_robot.launch.py`), plus helper scripts (`laser_merger.py`, `cmd_vel_gimbal_rotator.py`) |
| [sentry_description](sentry_description) | The URDF/Xacro robot model, meshes, RViz configs, and Gazebo worlds |
| [sentry_localization](sentry_localization) | The EKF, SLAM, and AMCL configs, plus maps ("where am I?") |
| [sentry_navigation](sentry_navigation) | All the Nav2 server configs, behavior trees, and mission logic ("where am I going?") |
| [sentry_communication](sentry_communication) | The serial bridge that talks to the MCB (the robot's main circuit board) |
| [omni_pursuit_controller](omni_pursuit_controller) | Our custom Nav2 controller plugin, written in C++ |
| `ldlidar_ros2` | Third-party driver for our two LD19 lidars — we didn't write this, don't touch it ([upstream repo](https://github.com/ldrobotSensorTeam/ldlidar_stl_ros2)) |

```
src/
├── ldlidar_ros2/               # Third-party LD19 LiDAR driver
├── omni_pursuit_controller/    # Custom Nav2 controller plugin (C++)
├── sentry_bringup/             # Launch files and per-sensor configs
│   ├── launch/                 #   real_robot / simulated_robot / lidar launch files
│   ├── config/                 #   laser_merger.yaml + legacy RPLiDAR configs
│   └── scripts/                #   laser_merger.py, cmd_vel_gimbal_rotator.py
├── sentry_communication/       # MCB serial bridge (Python ROS 2 node)
│   └── sentry_communication/   #   comm_hub.py + communication/ (DJI frame protocol)
├── sentry_description/         # Robot URDF, meshes, RViz configs, Gazebo worlds
├── sentry_localization/        # EKF, SLAM/AMCL configs, maps, turret compensation
└── sentry_navigation/          # Nav2 configs, behavior trees, mission logic
```

Each package page has the full file listing.

## System Pipeline

```
MCB firmware (DJI C++)
        │  UART /dev/ttyTHS1 @ 115200
        ▼
  comm_hub.py
  ├─ Parses DJI serial frames (0xA5 header, CRC-8/CRC-16)
  ├─ Publishes /odom         (mecanum forward kinematics from 4 wheel shaft rad/s)
  ├─ Publishes /imu          (linear accel + gyro + euler→quaternion orientation)
  ├─ Publishes /turret       (yawPos, yawVel, pitchPos, pitchVel — debug/reference)
  ├─ Publishes /wheel_speeds (raw wheel rad/s — debug)
  ├─ Publishes /joint_states (gimbal_joint angle + pitch + wheel joints)
  │    ↳ gimbal angle is integrated from (gyro_z - omega) each frame
  │    ↳ this used to be done by turret_joint_state_publisher.py (now merged here)
  └─ Subscribes /cmd_vel_rotated → NavMessage → serial write

        │  [real robot only]
        ▼
  cmd_vel_gimbal_rotator.py
  ├─ Subscribes /cmd_vel (nav2 output, in chassis/base_link frame)
  ├─ Reads current gimbal_joint angle from /joint_states
  ├─ Rotates [vx, vy] so "forward" means turret-forward, not chassis-forward
  └─ Publishes /cmd_vel_rotated → comm_hub

        │
        ▼
  robot_state_publisher
  └─ Reads URDF + /joint_states → full TF tree
     (base_link → gimbal_link → turret → laser frames → imu_link)

        │
        ▼
  imu_turret_compensator.py   [real robot only]
  ├─ Subscribes /imu (mounted on turret) + /joint_states
  ├─ Removes centripetal/tangential acceleration and turret angular velocity
  └─ Publishes /imu_base_compensated  (IMU re-expressed in base_link frame)

        │ /odom  /imu_base_compensated
        ▼
  robot_localization EKF  (ekf_node @ 40 Hz)
  ├─ Fuses odom (vx, vy, omega) + compensated IMU (gyro_z)
  └─ Publishes /odometry/filtered + odom→base_link TF

        │
        ▼
  LDLiDAR LD19 ×2  (/scan_left, /scan_right)
        │
        ▼
  laser_merger.py
  ├─ Per-ray deskewing using TF (bridges through odom for full motion correction)
  └─ Publishes /scan  (merged 360° scan in base_link frame)

        │ /scan  /odometry/filtered
        ▼
  Global Localization
  ├─ SLAM mode:  slam_toolbox  → publishes map→odom TF
  └─ AMCL mode:  map_server + amcl → publishes map→odom TF

        │ /scan  /odometry/filtered  map→odom TF
        ▼
  Nav2 Stack
  ├─ SmacPlanner2D    → global path
  ├─ OmniPursuitController → /cmd_vel  (holonomic pure pursuit, zero angular output)
  ├─ SmootherServer   → smoothed path
  └─ BT Navigator     → action server for goal commands

        │  [when use_battery_mission:=true]
        ▼
  battery_mission_controller.py
  ├─ Subscribes /battery_health  (Float32, 0–100)
  ├─ Captures home position from map→base_link TF at startup
  ├─ Battery >= 50% → sends NavigateToPose goal to arena centre
  └─ Battery <  50% → sends NavigateToPose goal back to home
```

## Topic Map

| Topic | Type | Producer | Consumer |
|---|---|---|---|
| `/cmd_vel` | `Twist` | Nav2 / teleop | `cmd_vel_gimbal_rotator` (real), Gazebo (sim) |
| `/cmd_vel_rotated` | `Twist` | `cmd_vel_gimbal_rotator` | `comm_hub` (real robot only) |
| `/odom` | `Odometry` | `comm_hub` / Gazebo | EKF |
| `/imu` | `Imu` | `comm_hub` | `imu_turret_compensator` |
| `/turret` | `Float32MultiArray` | `comm_hub` | (debug reference) |
| `/wheel_speeds` | `Float32MultiArray` | `comm_hub` | (debug) |
| `/mcb_odom` | `Float32MultiArray` | `comm_hub` | (debug — all 17 floats raw) |
| `/joint_states` | `JointState` | `comm_hub` (real) / Gazebo (sim) | `robot_state_publisher`, `imu_turret_compensator`, `cmd_vel_gimbal_rotator` |
| `/imu_base_compensated` | `Imu` | `imu_turret_compensator` | EKF |
| `/odometry/filtered` | `Odometry` | EKF | Nav2, SLAM/AMCL |
| `/scan_left` `/scan_right` | `LaserScan` | LDLiDAR nodes | `laser_merger` |
| `/scan` | `LaserScan` | `laser_merger` | SLAM/AMCL, Nav2 costmaps |
| `/battery_health` | `Float32` | `battery_health_publisher` (dummy) or your real sensor | `battery_mission_controller` |

## TF Tree

The chain is `map → odom → base_link → gimbal_link → (supports) → turret_link → lidars and IMU`. Note the plot twist: our lidars and IMU are mounted on the **turret** side of the tree, not the chassis. That means every sensor reading depends on the current turret angle, which is why we care so much about the `gimbal_joint` being correct.

Different nodes are responsible for different arrows of the tree:

- `map → odom` comes from SLAM Toolbox or AMCL (global localization — see [sentry_localization](sentry_localization))
- `odom → base_link` comes from the EKF (see `ekf.yaml`, `publish_tf: true`)
- `base_link → everything else` comes from `robot_state_publisher`, which reads our URDF (see [sentry_description](sentry_description)) plus the `/joint_states` topic (the turret angle is published there by `comm_hub.py`)

To see the tree yourself, run:

```bash
ros2 run tf2_tools view_frames
```

and open the generated PDF. When RViz complains about broken transforms, it is almost always one of the three publishers above not running — Known Bugs #6 and #7 in the [README](https://github.com/qkrt-rm/qkrt-nav#known-bugs) walk you through figuring out which.

Theory behind all of this: [TF, URDF and Gazebo](TF,-URDF-and-Gazebo) and [Localization](Localization).
