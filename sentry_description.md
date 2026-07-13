# sentry_description

The URDF/Xacro robot model, meshes, RViz configs, and Gazebo worlds. Purely a physical and material description of the robot — no logic lives here.

```
sentry_description/
├── urdf/
│   └── sentry_description.urdf.xacro   # Primary robot model
├── meshes/                             # 3v3 ARC STL files
├── rviz/                               # Saved RViz layouts
└── worlds/                             # Gazebo SDF world files
```

Theory background: [TF, URDF and Gazebo](TF,-URDF-and-Gazebo).

## sentry_description.urdf.xacro

Defines the full kinematic and visual model of the robot.

### Xacro properties

All dimensions are declared once as properties at the top:

```xml
<xacro:property name="wheel_radius" value="0.075"/>
```

and reused everywhere with `${wheel_radius}`. So if the mechanical team changes a dimension, you change ONE line. To edit the model: change a property, `colcon build`, relaunch, and stare at RViz to check your work.

### Frame hierarchy

```
base_link
├── front_left_wheel_joint   (continuous)
├── front_right_wheel_joint  (continuous)
├── back_left_wheel_joint    (continuous)
├── back_right_wheel_joint   (continuous)
└── gimbal_joint             (continuous, axis = [0,0,-1])
    └── gimbal_link
        └── bottom_support_joint (fixed)
            └── bottom_support_link
                ├── right_support_joint (fixed) → right_support_link
                │   └── laser_joint_right (fixed) → laser_frame_right
                ├── left_support_joint (fixed) → left_support_link
                │   └── laser_joint_left (fixed) → laser_frame_left
                └── turret_shaft_joint (revolute, near-locked)
                    └── turret_shaft_link
                        └── turret_joint (fixed) → turret_link
                            ├── imu_joint (fixed) → imu_link
                            ├── gun_shaft_joint (fixed) → gun_shaft_link
                            └── depth_camera_joint (fixed) → depth_camera_link
```

### Critical gimbal design

`gimbal_joint` has `axis = [0,0,-1]` (**negative** Z). A CCW chassis spin should leave the turret stationary in the world — the negative axis combined with the sign convention in `comm_hub.py` ([sentry_communication](sentry_communication)) is what makes that happen. If the turret spins in the wrong direction in RViz during a chassis rotation, check this axis and those signs **together**.

A fixed yaw misalignment between chassis and turret at launch is README Known Bug #5 — the fix involves tweaking the `rpy` yaw in `gimbal_joint`'s `<origin>`.

### LiDAR placement

Both LiDARs are children of the turret, so they rotate with the turret, not the chassis. `laser_merger.py` ([sentry_bringup](sentry_bringup#laser_mergerpy)) deskews for this.

### IMU

Attached to `turret_link` via a fixed joint. The `imu_turret_compensator` ([sentry_localization](sentry_localization#imu_turret_compensatorpy)) corrects for turret motion before passing IMU data to the EKF.

## Gazebo integration

The model uses `libgazebo_ros_planar_move.so` for omnidirectional motion and `libgazebo_ros_joint_state_publisher.so` for joint states. In sim, Gazebo publishes `/joint_states` directly, so `comm_hub` (and the old `turret_joint_state_publisher`) don't run.

Gazebo worlds (`.sdf` files) live in `worlds/`. Simulation entry point:

```bash
ros2 launch sentry_bringup simulated_robot.launch.py
```

## RViz configs

Saved layouts live in `rviz/`. The easiest way to get a fully set up RViz is `display:=true` on the launch file, or directly:

```bash
rviz2 -d src/sentry_description/rviz/sentry_config.rviz
```

If you add displays and want to keep them, use File → Save Config so it lands back in that file.
