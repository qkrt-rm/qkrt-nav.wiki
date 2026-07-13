# TF, URDF and Gazebo

## TF Transformations

TF transformations are incredibly helpful and useful, and it is essential to have an understanding of this topic so that you can understand the information that builds on it.

At its core, TF transformations hold translational data between different moving frames of reference. A frame can be any object on or outside of the robot. For example, the robot's center of mass, its head, and the tip of its arm are all frames. Also, if present, other moving robots, and static or dynamic obstacles could be frames.

TF operates in a tree structure. For those that are unfamiliar with a tree data structure, quickly look up what this is online. For specifically a TF tree, you must declare a root, and all other positions are mapped in reference to the root.

Let's use an example robotic arm, with a moving base. I would declare my root to be the center of mass of my robot, `base_link`. Note, the base link is standard naming convention. For convenience, I could also define a `base_footprint` which represents the centre of mass of my robot, but the z coordinate is **set to the floor**, so we know how high up **off the ground** our other features are. This joint in the tree structure would look like `base_link → base_footprint`.

Let's define our new links `wheel1, wheel2, wheel3, wheel4, arm_link_1, arm_link_2, gripper`. If we look at our tree, we will see:

```
base_link → base_footprint
base_footprint → wheel1
base_footprint → wheel2
base_footprint → wheel3
base_footprint → wheel4
base_footprint → arm_joint_1 → arm_joint_2 → gripper
```

The TF tree now knows the positions of all of the robot elements relative to its base. The TF tree is structured like this such that it can move back and forth between each element. This way, we can figure out both where the arm is relative to the base, and where the base is relative to the arm.

Remember that these frames store positional data. For example, I could say that the `base_footprint` is half the robot's height lower than `base_link`, or `[0, 0, ${-1 * robot_height / 2}]`. This thing in square brackets is the transformational data itself, and TF uses this combined with linear algebra to know the position of everything relative to `base_link`. The same transformations can be constructed and applied for an obstacle or moving robot that is detected using lidar, depth cameras, etc. This still works if the obstacle is moving but requires some extra data and logic to implement.

If RViz is throwing a hissy fit and telling you that a TF transformation is broken, it means the translational data doesn't exist, is not being published, or is not being published correctly/recognized.

> **In our codebase:** our TF tree is a textbook example of this section. The chain is `map → odom → base_link → gimbal_link → (supports) → turret_link → lidars and IMU`. Note the plot twist: our lidars and IMU are mounted on the **turret** side of the tree, not the chassis, so every sensor reading depends on the current turret angle. Three different nodes publish the three main arrows of the tree, see [System Architecture § TF Tree](System-Architecture#tf-tree) for who publishes what, and [sentry_description](sentry_description) for the full frame hierarchy.
>
> To see the tree yourself, run `ros2 run tf2_tools view_frames` and open the generated PDF. When RViz throws its hissy fit about broken transforms, it is almost always one of the three publishers not running; Known Bugs #6 and #7 in the [README](https://github.com/qkrt-rm/qkrt-nav#known-bugs) walk you through figuring out which.

## URDF and Xacro

Brief introduction: a URDF file describes the physical shape, dimensions, and properties of a robot. It is written in XML (so it's basically a text document). **This document is used for building your robot BY describing your TF transformations (positional data) between links and joints.**

Links are the building blocks of the robot and can be customized to a certain shape, dimension, and mass, among other properties like collision boxes.

When defining a link, the centre of mass is by default at `xyz = "0 0 0"`. You can change this, but it's best to keep it like that. You can also define the `rpy = "R P Y"` (roll pitch yaw), which is the orientation of the link **relative to itself**.

Joints are defined by a parent link and a child link. For example: `base_link` (the parent) is a square, and `robo_arm_link` (the child) is a rectangular prism. A joint allows me to define the position and orientation of the child link **relative to the parent link**. It also allows me to assign kinematic properties (sliding and rotation), but this is optional. See the official docs for all information about URDF and Xacro: [URDF, ROS 2 Humble documentation](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/URDF-Main.html)

The docs do a better job, but Xacro stands for XML Macro, and it is a preprocessor for URDF. It allows you to define macros so you can build a part, such as a wheel, and reuse it multiple times. For example, if I were building a car, I would write a Xacro macro for a wheel, and then instantiate it four times. You can also use Xacro to add variable names and do math.

> **In our codebase:** our entire robot is described in `src/sentry_description/urdf/sentry_description.urdf.xacro`. All dimensions are declared once as Xacro properties and reused everywhere, so if the mechanical team changes a dimension, you change ONE line. The most important joint in the whole file is `gimbal_joint`, connecting the chassis to the turret. Its `axis="0 0 -1"` (negative z) is intentional and load-bearing. See [sentry_description](sentry_description) for the full breakdown, including the frame hierarchy and why that axis matters.

## Gazebo

Gazebo is another, "higher-tech" robotics simulator. Here, you can build your own world and visualize it, while the navigation still uses the flat map or occupancy grid (see [Path Planning § Occupancy Grids](Path-Planning#occupancy-grids)). You should not have to build your own Gazebo world as it has already been done, but in case you have to edit it, here is some basic info.

Gazebo worlds are built using `.sdf` files. It's quite similar to the URDF file, where the same structure is present, only this time, you can define different items, such as physical shapes. You can build or edit one in the Gazebo interface itself, but it's better to just do it in the file for higher positional accuracy.

To launch a world standalone, run:

```bash
gazebo /path_to_gazebo_world.sdf
```

> **In our codebase:** our Gazebo worlds live in `src/sentry_description/worlds/`, and simulation is a one-liner:
>
> ```bash
> ros2 launch sentry_bringup simulated_robot.launch.py
> ```
>
> In sim, Gazebo replaces a chunk of the real robot: a planar-move plugin moves the robot and publishes `/odom`, and a joint-state plugin publishes `/joint_states`. This is why `comm_hub` does not run in simulation, since there is no MCB to talk to. A small helper (`sim_comm_hub_bridge.py` in [sentry_localization](sentry_localization)) fills in the gaps so the rest of the stack cannot tell the difference. See [sentry_description § Gazebo](sentry_description#gazebo-integration).

---

Next up: [Path Planning](Path-Planning)
