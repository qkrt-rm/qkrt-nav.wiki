# Setup and Operation

Everything needed to set up a dev machine, bring up the physical robot, and run the stack. Before touching hardware, also read the [README](https://github.com/qkrt-rm/qkrt-nav#readme). It holds the current status, the sign-verification checklist, and known bugs, which change with the code.

## Disclaimer
This section is correct technically but is largely out of date. Updated instructions will be posted here at some point.

## Starting Up the Physical Robot

1. Unplug the chassis power cable from the referee serial module
2. Insert a battery. Double-click the power button, hold on the second click to activate
3. Flick the switch from 'O' to 'I' to activate power distribution
4. While the robot powers on, hold the turret level so the turret-mounted IMU calibrates properly
5. Once you hear startup sounds and see 3 green lights on the serial module (chassis, gimbal, ammo booster), replug the chassis power cable
6. Turn the remote on. If not paired, push the button under the back-left of the turret with a pen until it flashes, then pair
7. Flick the left switch down on the remote to accept autonav commands. Neutral = controller only (safety)

**Troubleshooting:**

- If the chassis light turns off after reinserting the cable: remove the Jetson power cable, turn power distribution off and on, try again. Replug the Jetson once it works. If that doesn't work: keep setup the same, turn on power distribution with chassis cable already in. Pray.
- If the turret spins erratically or too fast: IMU lost calibration. Restart from step 1
- If SSH drops: unplug and replug the room router

## Connecting

The Jetson connects to **QKRT-5G** (or **QKRT** if 5G fails). Password: `goodlife`

SSH in with:

```bash
ssh -X qkrt@192.168.8.102   # password: qkrt123
cd qkrt-nav
```

## Hardware Requirements

- Mini PC: Nvidia Jetson, flashed with Ubuntu 22.04.5 LTS
- MCB firmware branch: `feat/auto_nav_comms_working`
- LiDAR serial assignments: `/dev/ttyUSB0` (left?) and `/dev/ttyUSB1` (right?). Verify with `ls /dev/ttyUSB*`

## Dependency Installation

```bash
# Clone the LDLiDAR driver into src/ if not already present
git clone https://github.com/ldrobotSensorTeam/ldlidar_stl_ros2.git src/ldlidar_ros2

# Install all ROS and system dependencies
sudo rosdep init   # skip if already done
rosdep update
rosdep install --from-paths src --ignore-src -r -y

# pyserial is not in rosdep, install manually
pip3 install pyserial
```

## Build

```bash
cd qkrt-nav
colcon build --symlink-install
source install/setup.bash
```

(Why `--symlink-install` matters: [ROS2 Basics § Colcon](ROS2-Basics#workspace-colcon-and-package-creation).)

## Udev / Permissions

All three serial devices need to be accessible without sudo:

```bash
sudo usermod -aG dialout $USER
# log out and back in, or run: newgrp dialout
```

To lock in which LiDAR is left vs right (so USB assignment doesn't flip on reboot):

```bash
# Plug in one LiDAR at a time, find its port path
udevadm info -a /dev/ttyUSB0 | grep 'KERNELS==' | head -3
```

Create `/etc/udev/rules.d/99-sentry-lidar.rules`:

```
SUBSYSTEM=="tty", KERNELS=="<usb-path-of-left-lidar>",  SYMLINK+="lidar_left"
SUBSYSTEM=="tty", KERNELS=="<usb-path-of-right-lidar>", SYMLINK+="lidar_right"
```

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Then update `real_robot.launch.py` to use `/dev/lidar_left` and `/dev/lidar_right`.

## Running

### On your local machine

Set your ROS domain ID to match the Jetson (add to `~/.bashrc` to make it permanent):

```bash
export ROS_DOMAIN_ID=67
```

Open RViz locally for much better performance than running it on the Jetson:

```bash
rviz2 -d /local-path-to/src/sentry_description/rviz/sentry_config.rviz
# debug layout:
rviz2 -d /local-path-to/src/sentry_description/rviz/slam_debug.rviz
```

*(TODO: the exact local paths above need fixing/confirming.)*

### On the Jetson

```bash
# Full bringup with SLAM (default)
ros2 launch sentry_bringup real_robot.launch.py

# With pre-built map (AMCL)
ros2 launch sentry_bringup real_robot.launch.py slam:=false map:=sentry_map.yaml

# Without Nav2 (odometry + sensor testing only)
ros2 launch sentry_bringup real_robot.launch.py use_nav:=false use_localization:=false

# With battery mission controller enabled
ros2 launch sentry_bringup real_robot.launch.py use_battery_mission:=true center_x:=6.0 center_y:=4.0

# Known-good back-and-forth test (tron room map, testing outside the arena)
ros2 launch sentry_bringup real_robot.launch.py slam:=false map:=tron_room.yaml \
    use_keepout:=false use_battery_mission:=true center_x:=3.0 center_y:=0.0

# Simulation
ros2 launch sentry_bringup simulated_robot.launch.py

# Simulation with battery mission
ros2 launch sentry_bringup simulated_robot.launch.py use_battery_mission:=true
```

Tip: `use_keepout:=false` when testing in any room that isn't the arena, otherwise the keepout mask forbids most of the floor.

All launch arguments are documented on [sentry_bringup § real_robot.launch.py](sentry_bringup#real_robotlaunchpy).

### Mapping and localization workflow

To SLAM a new room, save the map, switch to AMCL, and converge the particle filter (turret sweep + slow drive), follow [Localization § The Pipeline](Localization#the-pipeline-slam-a-map-then-race-on-amcl) and [§ Seeding and Converging AMCL](Localization#seeding-and-converging-amcl).

### Before trusting autonomy on hardware

Work through the [README's VERIFY THESE SIGNS checklist](https://github.com/qkrt-rm/qkrt-nav#verify-these-signs-on-real-hardware) item by item. Several sign conventions have not been confirmed on the physical robot since the last refactor.
