# sentry_bringup

The launch files that start everything, plus two load-bearing helper scripts.

```
sentry_bringup/
├── launch/
│   ├── real_robot.launch.py        # Main entry point for hardware
│   ├── simulated_robot.launch.py   # Main entry point for simulation
│   └── lidar.launch.py
├── config/
│   ├── laser_merger.yaml           # Merged scan output parameters
│   ├── rplidar_a1_1.yaml           # (legacy — RPLiDAR configs, now unused)
│   └── rplidar_a1_2.yaml
└── scripts/
    ├── laser_merger.py             # Merges two LiDAR scans into /scan
    └── cmd_vel_gimbal_rotator.py   # Rotates nav2 cmd_vel into turret frame (real robot only)
```

## real_robot.launch.py

The single entry point for bringing up the full robot on hardware. All subsystems are controlled by launch arguments:

| Argument | Default | Description |
|---|---|---|
| `slam` | `true` | Use SLAM Toolbox for mapping. Set `false` to use AMCL with a pre-built map. |
| `map` | `sentry_map.yaml` | Map file when `slam:=false`. Must be in `sentry_localization/maps/`. |
| `robot_model` | `sentry_description.urdf.xacro` | URDF file name in `sentry_description/urdf/`. |
| `use_localization` | `true` | Launch SLAM or AMCL. Set `false` to skip map entirely. |
| `use_keepout` | `true` | Load the arena keepout filter into Nav2 costmaps. Set `false` outside the arena. |
| `use_nav` | `true` | Launch the Nav2 navigation stack. |
| `use_battery_mission` | `false` | Launch the battery mission controller (see [sentry_navigation](sentry_navigation#battery-mission-controller)). |
| `center_x` | `6.0` | X coordinate of arena centre in the map frame (used by battery mission). |
| `center_y` | `4.0` | Y coordinate of arena centre in the map frame (used by battery mission). |
| `display` | `false` | Launch RViz. |

**Node launch order:**

1. `robot_state_publisher` — URDF → TF
2. `comm_hub` — MCB serial bridge, subscribed to `/cmd_vel_rotated` (see [sentry_communication](sentry_communication))
3. `cmd_vel_gimbal_rotator` — rotates `/cmd_vel` into turret frame, publishes `/cmd_vel_rotated`
4. `ldlidar_ros2_node` ×2 (comment out `laser_driver_2` if the left cable is physically broken — see the README's current status section)
5. `laser_merger` — merges scans into `/scan`
6. `teleop_twist_keyboard` — opens in a new `xterm` window
7. `global_localization` (sub-launch) — SLAM or AMCL
8. `local_localization` (sub-launch) — EKF + IMU compensator
9. `navigation` (sub-launch) — Nav2 stack + battery mission (if enabled)
10. `rviz2` (if `display:=true`)

Common invocations live in the [README's setup section](https://github.com/qkrt-rm/qkrt-nav#setup-instructions), which is the source of truth for running on hardware.

## simulated_robot.launch.py

The equivalent entry point for Gazebo. In sim, Gazebo's planar-move plugin publishes `/odom` and its joint-state plugin publishes `/joint_states`, so `comm_hub`, `cmd_vel_gimbal_rotator`, and the lidar drivers don't run. See [sentry_description § Gazebo](sentry_description#gazebo-integration).

```bash
ros2 launch sentry_bringup simulated_robot.launch.py
ros2 launch sentry_bringup simulated_robot.launch.py use_battery_mission:=true
```

## laser_merger.py

Subscribes to `/scan_left` and `/scan_right` from the two LD19s and publishes a single merged `/scan` at 20 Hz. The non-trivial part is **deskewing** — a LiDAR spinning at 10 Hz takes ~100 ms per revolution, during which the robot and turret have moved. Without correction, each ray was captured from a different physical position, smearing obstacles and corrupting SLAM.

**Deskewing method:** for each ray, the node looks up the TF from the laser frame at the exact time that ray was captured, transforming it into the `base_link` frame at the latest available time. It uses `odom` as a bridge frame so it accounts for both turret rotation (via the `gimbal_joint` TF) and robot body translation.

**Three fallback modes** (tried in order):

| Mode | How | Corrects |
|---|---|---|
| `full` | TF lookup bridged through odom at exact ray time | Turret rotation + body motion |
| `turret` | TF lookup at exact ray time (no bridge) | Turret rotation only |
| `latest` | TF lookup at time=0 (newest available) | Nothing — one static transform per scan |

**LD19 scan direction note:** with `laser_scan_dir: True` in the driver, index 0 is the last-captured ray and index N-1 is the first. Interpolation alpha accounts for this.

**QoS:** the lidar drivers publish with "best effort" sensor QoS, so our subscriptions match it:

```python
self.create_subscription(LaserScan, '/scan_left', self.scan_left_callback, qos_profile_sensor_data)
```

but the merged `/scan` output is published as RELIABLE, because SLAM and the costmaps want dependable data:

```python
reliable_qos = QoSProfile(reliability=ReliabilityPolicy.RELIABLE, history=HistoryPolicy.KEEP_LAST, depth=10)
```

Theory: [Quality of Service policies](Nav2-Architecture#quality-of-service-qos-policies).

Known issues with deskewing (phantom walls at high rotation speed, fallback to `latest` mode) are tracked in the [README's Known Bugs](https://github.com/qkrt-rm/qkrt-nav#known-bugs) (#3 and #4).

## cmd_vel_gimbal_rotator.py

Sits between Nav2 and the MCB on the real robot only (not used in sim). Nav2 plans paths relative to the chassis (`base_link`), but the MCB expects velocity commands relative to the turret direction. This node does the coordinate conversion.

If the turret is pointing 90° left of the chassis and Nav2 says "go forward at 0.5 m/s", the MCB needs to hear "strafe left at 0.5 m/s" so the robot actually moves in the direction the turret is pointing. That's what this does — it reads the current `gimbal_joint` angle from `/joint_states` and rotates the velocity vector accordingly. The comment block at the top of the file explains the 2D rotation matrix it uses — it is genuinely a good read.

**Topic flow:** `/cmd_vel` (Nav2) → this node → `/cmd_vel_rotated` → `comm_hub` → MCB

**Signs need to be verified on hardware** — see the [README's VERIFY THESE SIGNS section](https://github.com/qkrt-rm/qkrt-nav#verify-these-signs-on-real-hardware) before trusting this on the real robot.

Theory: [Path Execution § Output](Path-Execution#output).
