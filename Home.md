# QKRT AutoNav Wiki

Welcome to the AutoNav sub-team! Our goal is to implement a failsafe autonomous navigation system for the sentry robot. This wiki teaches you how we do that, first at a conceptual level and then file-by-file in our actual code.

This wiki started as the 25/26 team leader (Noah's) notes from the Udemy course he took to properly understand how everything works. Please contact him with any questions and concerns about this guide.

**Quick Disclaimer**: 90% of this was handwritten and the other 10% was written by Fable 5 because I was too lazy to comb through our repo and add all the things that changed for competition since originally writing this. If some wording seems off, now you know why.

See **[Future Ideas](Future-Ideas)** to see our goals for this year and the coming years.

## How this wiki is organized

**Environment Setup** gets you a Linux machine to work on. Start here if you're new:

1. [Ubuntu Virtual Machine Installation](Ubuntu-VM-Installation): getting Ubuntu 22.04 running in VirtualBox if you don't have a Linux machine
2. [ROS2 & Git Installation](ROS2-&-Git-Installation): installing ROS2 and Git on Ubuntu
3. [Setting Up the Autonav Repository](Setting-Up-the-AutoNav-Repository): setting up our codebase and installing necessary dependencies

**Tutorials** get you writing code. Each one walks you through creating a workspace, a package, and a working publisher/subscriber pair. Pick your language:

1. [ROS2 Tutorial (Python)](ROS2-Tutorial-(Python))
2. [ROS2 Tutorial (C++)](ROS2-Tutorial-(C++))

**Concepts pages** teach the theory. Read them in order if you're new:

1. [ROS2 Basics](ROS2-Basics): what ROS2 is, workspaces, colcon, sourcing, nodes/topics, debugging commands
2. [TF, URDF and Gazebo](TF,-URDF-and-Gazebo): frames, transforms, the robot model, simulation
3. [Path Planning](Path-Planning): maps, graphs, occupancy grids, A*/Dijkstra
4. [Path Execution](Path-Execution): the execution loop, PID, DWA/DWB motion planners
5. [Costmaps and Obstacle Avoidance](Costmaps-and-Obstacle-Avoidance): costmaps and their layers
6. [Sensing (Interoceptive and Exteroceptive)](Interoceptive-and-Exteroceptive-Sensing): odometry, mecanum kinematics, the IMU, lidar and cameras
7. [Localization](Localization): reference frames, transformation theory, AMCL
8. [Behavior Trees](Behavior-Trees): BT nodes, ticks, ports, blackboards, the BT navigator
9. [Nav2 Architecture](Nav2-Architecture): lifecycle nodes, the map server, QoS, servers and plugins
10. [Full Stack Overview](Full-Stack-Overview): the whole pipeline, end to end

**Our Code pages** document what we actually built. Start with [System Architecture](System-Architecture) (the pipeline, topic map, and TF tree), then dive into whichever package you're working on:

- [sentry_bringup](sentry_bringup): launch files, laser merger, cmd_vel gimbal rotator
- [sentry_communication](sentry_communication): the serial bridge to the MCB (`comm_hub.py`)
- [sentry_description](sentry_description): URDF/Xacro model, meshes, RViz configs, Gazebo worlds
- [sentry_localization](sentry_localization): EKF, SLAM, AMCL, maps
- [sentry_navigation](sentry_navigation): Nav2 configs, behavior trees, mission logic
- [omni_pursuit_controller](omni_pursuit_controller): our custom Nav2 controller plugin (C++)

Each concept page links to the code that implements it, and each code page links back to the theory.

**Hardware & Status** pages cover the practical side:

- [Ubuntu VM Installation](Ubuntu-VM-Installation): see Environment Setup above
- [Setup and Operation](Setup-and-Operation): physical robot startup, SSH/wifi, dependency install, build, udev rules, and all the launch commands
- [README (status & bugs)](https://github.com/qkrt-rm/qkrt-nav#readme): see below

## What lives in the README instead

The [README](https://github.com/qkrt-rm/qkrt-nav#readme) at the root of the repo holds only what changes with the code and must be versioned with it: **current status, the hardware sign-verification checklist, known bugs, and the TODO list.** If you're about to touch the physical robot, read the README first. Seriously.

## More resources

There are not many coding examples here for each of the topics. All the coding examples this guide is based on live here, organized similarly to this wiki:

<https://github.com/AntoBrandi/Self-Driving-and-ROS-2-Learn-by-Doing-Plan-Navigation>

You may have to dig to find more information.

## Image credits

Figures marked *(borrowed)* were taken from the Udemy course materials and are copyrighted by their original authors; they are reproduced here for internal educational use. The originals can be found in this Google Drive folder:

<https://drive.google.com/drive/folders/1Ac334C9GRzpmB9dQyl0CDKbpv_og1yDF>
