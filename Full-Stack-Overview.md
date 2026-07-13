# Full Stack Overview

Below is a visual representation of the entire autonomous navigation stack. Note that we start our process on the left side of the behavior tree in the BT navigator. You may need to zoom in.

![Figure 19: Full autonomous navigation stack](images/fig19-full-nav-stack.png)

*Figure 19: Diagram showing the autonomous navigation stack, starting at the left side of the BT navigator (borrowed — see [image credits](Home#image-credits))*

## The Whole Pipeline, End to End — In Our Codebase

Here is Figure 19 translated into our actual files and topics. Follow the data:

1. The MCB streams wheel/turret/IMU data over serial → `comm_hub.py` ([sentry_communication](sentry_communication)) parses it and publishes `/odom`, `/imu`, and `/joint_states`
2. The EKF ([sentry_localization](sentry_localization)) fuses `/odom` + the turret-compensated IMU → publishes the `odom → base_link` transform
3. The two lidars publish `/scan_left` and `/scan_right` → `laser_merger.py` ([sentry_bringup](sentry_bringup)) deskews and merges them into `/scan`
4. SLAM Toolbox or AMCL matches `/scan` against the map → publishes the `map → odom` transform
5. Nav2 (planner → smoother → controller, orchestrated by the BT navigator running `simple_navigation.xml` — see [sentry_navigation](sentry_navigation) and [omni_pursuit_controller](omni_pursuit_controller)) turns a goal pose into `/cmd_vel`
6. `cmd_vel_gimbal_rotator.py` rotates the command into the turret frame → `/cmd_vel_rotated` → `comm_hub.py` → serial → MCB → the wheels actually turn

And at the top of it all sits our mission logic: `battery_mission_controller.py` ([sentry_navigation](sentry_navigation#battery-mission-controller)) watches `/battery_health` and sends `NavigateToPose` goals — go to the arena centre when the battery is healthy, retreat home when it is low. It decides WHERE to go; Nav2 figures out HOW. That split (mission logic vs. navigation) is exactly where you would plug in smarter competition strategies.

To watch the whole thing run:

```bash
ros2 launch sentry_bringup simulated_robot.launch.py use_battery_mission:=true
```

The [System Architecture](System-Architecture) page is this same story with every topic name spelled out — the full pipeline diagram, the topic map, and the TF tree. Now that you have finished the concept pages, go read it — you will understand every line.

For running the physical robot, the startup procedure and launch commands are in [Setup and Operation](Setup-and-Operation); the current status, sign-verification checklist, and known bugs live in the [README](https://github.com/qkrt-rm/qkrt-nav#readme).
