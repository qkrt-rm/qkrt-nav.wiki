# omni_pursuit_controller

Our custom Nav2 controller plugin, written in C++. A holonomic "pure pursuit" controller — the thing that actually turns a planned path into velocity commands.

Theory background: [Path Execution](Path-Execution) and [Nav2 Plugins](Nav2-Architecture#nav2-plugins).

## Why it exists

DWB was the original plan, but we wrote our own controller instead. Our robot is omni-drive with a decoupled turret: the chassis never needs to rotate to change direction, and the turret aims independently. A pure-pursuit approach that just chases a point along the path fits that much better than sampling hundreds of trajectories like DWA/DWB does.

## How it works, in one breath

Find the closest point on the path, look 0.5 m further ahead along it (`lookahead_dist`), and drive straight toward that point at `desired_linear_vel` (0.30 m/s), slowing down near the goal. Because we are omni-drive, it never rotates the chassis — `angular.z` is always 0. No sampling hundreds of trajectories; just chase a point that keeps sliding along the path.

The closest thing to a PID P-term is "approach velocity scaling": inside `approach_velocity_scaling_dist` of the goal, speed scales down linearly with the remaining distance, like a proportional controller for stopping smoothly.

## Tuning

All the tuning lives in `controller_server.yaml` (in [sentry_navigation](sentry_navigation#controller-server)):

| Parameter | Effect |
|---|---|
| `desired_linear_vel` | raise to go faster (0.30 m/s currently) |
| `lookahead_dist` | raise if the robot wiggles around the path — bigger lookahead = smoother, but it cuts corners |
| `max_linear_accel` | caps how violently the velocity can change per cycle (this killed a nasty jitter) |
| `approach_velocity_scaling_dist` | how far from the goal the robot starts slowing down |

To change the actual behavior, edit `computeVelocityCommands()` in `omni_pursuit_controller.cpp` — C++ changes always need a `colcon build`.

## War story: the frame mismatch bug

The "correctly matched coordinate frames" requirement from [Path Execution](Path-Execution#path-following-execution) is very real. This controller had a bug where the robot's pose (in the `odom` frame) was compared directly against the path (in the `map` frame), and every time `map→odom` drifted, the commanded direction flipped and the robot jittered back and forth. The fix (transforming the pose into the plan's frame first) is documented in a big comment in `omni_pursuit_controller.cpp`. Read it and learn from our pain.

## Anatomy of a Nav2 plugin

This package is the reference example for writing your own Nav2 plugin. It shows all three pieces a plugin needs:

1. **The C++ class** (`src/omni_pursuit_controller.cpp`) inherits from `nav2_core::Controller` and ends with the magic macro that registers it: `PLUGINLIB_EXPORT_CLASS(…)`. It implements the lifecycle transitions `configure()`, `activate()`, `deactivate()` and `cleanup()` — the exact FSM states from [Lifecycle Nodes](Nav2-Architecture#lifecycle-nodes-and-lifecycle-node-manager).
2. **A plugin description XML** (`nav2_pure_pursuit_controller.xml`) that tells Nav2 the class exists, exported by a line in `CMakeLists.txt`.
3. **A YAML line** pointing the server at it — the `plugin:` line under `FollowPath` in `controller_server.yaml`:

```yaml
plugin: "nav2_omni_pursuit_controller::OmniPursuitController"
```

The `CMakeLists.txt` is also the reference example for C++ boilerplate ([ROS2 Basics § Boilerplate](ROS2-Basics#ros2-boilerplate-dependencies-entry-points-cmake-python-config)) — you'll find the `find_package(… REQUIRED)` lines and `ament_target_dependencies()` exactly as described there (it builds a shared library instead of an executable because it is a plugin, but the idea is the same).

**To write your own plugin**, the honest fastest path is: copy this package, rename the class, and rewrite `computeVelocityCommands()` (for a controller) with your own logic. The boilerplate around it stays basically identical.

## Status

This controller is subject to change in the future. Known limitation: zero angular output means pure rotation ("beyblading") is not commanded through this controller at all — see the README's Known Bugs for the current state of rotation support.
