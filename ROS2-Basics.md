# ROS2 Basics
Note: before beginning, the link to the official ROS2 Humble documentation page is here: https://docs.ros.org/en/humble/About-ROS.html. You can find everything relating to ROS, including tutorials. 

## What is ROS2?

ROS stands for Robot Operating System. It is the framework we are using for AutoNav. ROS (the original ROS) was developed to unify different robotic functions. These include localization, path planning, obstacle avoidance, mapping, and more (note, these are some of the main functions of mobile robots).

Before ROS, each function was developed independently and was hard to integrate. As ROS was developed in the early 2000's, it had many limitations. As the community kept developing and contributing to new ROS features, the architecture couldn't keep up. These included real-time robotic operations (RTOS systems), swarm/fleet robotics, embedded platforms (Raspberry Pi, NVIDIA Jetson), and more. ROS2, the newer version, was created more recently to overcome these limitations.

## Why use ROS2?

ROS2 provides a standard framework for creating robotics packages and features. The main advantage is that ROS2 handles hardware integration. Without ROS, you'd have to adjust or rewrite all your robotics scripts every time you swap a hardware component, such as cameras, wheels, sensors, or even new machines.

ROS2 allows modular package creation, and seamless integration across systems. It also has many SUPER HELPFUL community-built packages and features that you can simply import and use, without having to write everything from scratch.

Also, ROS2 is used frequently in industry. Most robotics companies start working in ROS2, and when they become big enough, they create and switch to their own frameworks. Nonetheless, it's a great way to learn more advanced programming, as well as tools like Linux, Git, and VSCode.

## ROS2 Architecture

Below is a very nice diagram of the levels of abstraction of ROS2.

![Figure 1: ROS2 Architecture from high-to-low level](images/fig01-ros2-architecture.png)

*Figure 1: ROS2 architecture from high-to-low level (borrowed, see [image credits](Home#image-credits))*

The highest level is ROS2 user applications (RViz, etc), while the lowest level includes DDS communication protocols. In practice, this looks something like:

Program a script → use ROS client library to activate certain features → ROS2 middleware → communication between nodes/topics/services via DDS.

ROS2 middleware is the layer that moves data between parts of your robot. DDS communication can be researched in your own time.

## ROS2 Basics and General Workflow

ROS2 is organized as follows: you have a **workspace folder**. Inside, once your workspace is compiled, you will have 4 folders: `build`, `install`, `log`, and `src` (source). The packages you build belong in `/src`. The package executable files lie in `/install`. We don't touch the other two folders.

A package is a modular structure that encapsulates your code, its dependencies, and other useful information (see *Workspace, Colcon, and Package creation* below). Each package serves a singular specific function. Using an example from our code, [sentry_description](sentry_description) is purely a physical and material description of the robot. [sentry_bringup](sentry_bringup) is responsible for launching the real and simulated robot. On a more general level, a package could be responsible for reading camera information, reading a sensor, communicating that information between nodes, etc.

Packages contain a directory for your scripts (`/src`), as well as an XML file. An XML file is basically a text file with fields for information such as package description, package maintainer (name and email), etc. It also has a section to add dependencies. See *Basic Coding Examples* below for more info on each file within the package.

For a tour of all seven of our packages, see [System Architecture](System-Architecture).

### ROS2 Communication

ROS2 uses nodes to launch the scripts we program. These nodes then communicate over topics, services, and sometimes actions. Read more about these communication protocols in the official docs: [Understanding nodes, ROS 2 Humble documentation](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)

Go through understanding nodes, topics, services, actions, and launching nodes. Every script that you write inherits from the node class which is written and maintained by ROS. When your script gets wrapped in a ROS node, it can access the functionalities of topics, services, and actions. Within each node, you can publish and subscribe to any topic/service.

### Workspace, Colcon, and Package creation

Quick summary: Each ROS project uses a workspace to manage all files/folders/packages. Packages go in `/src`. To compile packages, we need colcon. Colcon is the ROS "compiler" that builds your workspace and compiles your code. Once you have a working workspace, you can run `colcon build` to compile the workspace and all packages and code.

See: [Using colcon to build packages, ROS 2 Humble documentation](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html)

Go through the colcon, creating-a-workspace, and creating-a-package tutorials for more detail. You will learn here how to instantiate your own workspace and package, and to then compile it.

> **In our codebase:** our workspace follows this exact structure: packages go in `/src`, and we build with:
>
> ```bash
> colcon build --symlink-install
> ```
>
> The `--symlink-install` flag is a quality of life upgrade: instead of copying your Python scripts and config files into `/install`, it links to them. This means you can edit **only** a **Python script** or a **YAML config file** and just relaunch, without rebuilding. You still need to rebuild when you add a NEW file, change script entry points, or touch any C++ (C++ always needs compiling, sorry).
>
> To add a brand new package, `cd` into `/src` and use the `ros2 pkg create` command. Then look at any of our existing packages to copy the structure.

### Sourcing Your Terminal and Workspace

This is going to be the cause of **many issues and MUCH frustration**.

In ROS2, you have an overlay and underlay. The underlay is the standard copy of ROS2 that runs when you launch any node. This includes the client libraries rclcpp or rclpy, dependencies, etc. The overlay includes all the packages that you've built. If you use a package in the overlay which is also used in the underlay, the overlay overrides the underlay. This way, you can customize ROS2's standard packages (but we don't have to worry about this).

When you run `colcon build`, the executable files for your nodes or project are created in the `install` folder of your workspace. You need to inform your terminal that your executables exist, which is why we source the terminal.

The **first step** is to source the underlay by running:

```bash
source /opt/ros/humble/setup.bash
```

Alternatively, you can edit what's known as your **bashrc** script. This runs automatically every time you open a new terminal. Instead of sourcing the underlay every time, you can run:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

This command directly adds the sourcing line to your bashrc without having to manually open that file. Alternatively, if you want to manually add this line, you could run `nano ~/.bashrc`, navigate to the bottom, add the `source /opt/ros/humble/setup.bash` line, ctrl+O, ctrl+X (to save and exit), and then source your bashrc.

Now, the **second step** is to run colcon build:

```bash
colcon build
```

Finally, you can source the overlay. **The following is good practice:** after you build your workspace with colcon build, this terminal doesn't yet know that your new packages exist. In a **NEW SEPARATE TERMINAL**, navigate to your workspace and run:

```bash
source install/setup.bash    # or:  . install/setup.bash
```

Your overlay should be sourced now and you can run your ROS project inside the newly sourced terminal.

**PRO TIP:** run

```bash
sudo apt install terminator
```

and install terminator. Terminator is a terminal that holds multiple terminals. Once installed, type `terminator` into a blank terminal to open it up. In terminator, **ctrl+shift+E and ctrl+shift+O** create new terminals horizontally and vertically, so you don't have to open up 5 different terminals and have them all over the place.

> **In our codebase:** on the robot, the workspace lives in `~/qkrt-nav`. So the ritual is:
>
> ```bash
> cd qkrt-nav && colcon build --symlink-install && source install/setup.bash
> ```
>
> If `ros2 launch` tells you "package 'sentry_bringup' not found", you did not source your terminal.

## Basic Coding Examples: Using Topics and Services

See the official tutorials for basic coding examples: [Writing a simple publisher and subscriber (Python), ROS 2 Humble documentation](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)

Go through publisher/subscriber and service/client in your language of choice. The code itself is explained much better there. However, here is all the boilerplate.

### ROS2 Boilerplate: Dependencies, Entry Points, CMake, Python Config

A dependency is a library that you import which your code relies on. These can be found in the `#include` section of your code. All included libraries need to be added as dependencies. For example, the ROS2 client library (rclcpp or rclpy) is a **runtime dependency** that you must add to the XML file when it is used in your script. An example of adding a dependency in XML would be:

```xml
<exec_depend>rclpy</exec_depend>
```

If you have a Python package, you will have a config file (`setup.py`). In here, you will fill out some similar fields to the XML. You will also have a section at the bottom to add your entry points to your package. An entry point allows colcon to map your terminal command to the function you want to run.

If your package name is `example_pkg`, your script is `example_publisher`, and you are running your main function, the entry allows the command

```bash
ros2 run example_pkg example_publisher
```

to be understood. The format for entry points is:

```
script_name = package_name.script_name:main
```

For each script, write an entry point so that you can run it with `ros2 run package_name script_name`.

If you have a C++ package, you will have a `CMakeLists.txt` file. Think of this file as an instruction sheet that tells the compiler how to translate your C++ script into executable files. You also need to declare dependencies here, using:

```cmake
find_package(dependency_name REQUIRED)
```

Dependency names should include at least `rclcpp` and `ament_cmake`. Each dependency gets its own line here.

You also need to add an entry point via the command:

```cmake
add_executable(executable_name src/executable_name.cpp)
```

Note, you can add multiple entry points. After, you need to write the command to add the dependencies to each node (they have only been declared thus far). You do this with:

```cmake
ament_target_dependencies(node_name dependency_1 dependency_2)
```

Lastly, we need to install the script and dependencies for each script, with the following command:

```cmake
install(TARGETS
  node_name
  DESTINATION lib/${PROJECT_NAME}
)
```

Ensure to add the same dependencies to the XML file as well. Remember to source your terminal in a new window, and then you can use `ros2 run …`

> **In our codebase:** for a real Python example of all this boilerplate, look at [sentry_communication](sentry_communication). Its `setup.py` declares `'comm_hub = sentry_communication.comm_hub:main'`, which is why `ros2 run sentry_communication comm_hub` works. For a real C++ example, look at [omni_pursuit_controller](omni_pursuit_controller)'s `CMakeLists.txt` (it builds a shared library instead of an executable because it is a plugin, but the boilerplate is the same idea).
>
> To add your own node: write the script inside an existing package, add an entry point to `setup.py`, add any new dependencies to `package.xml`, then `colcon build` and source. That is the whole loop.

## Debugging and Helpful Tips

| Command | What it does |
|---|---|
| `ros2 topic list` | shows all active ROS2 topics |
| `ros2 node list` | shows all active ROS2 nodes |
| `ros2 topic echo /topic_name` | outputs the data published to that topic. Add `--once` to get only the most recent message instead of a continuous stream. Add `--field` to return only the requested field (such as `--field angular_velocity.z`) |
| `ros2 topic info /topic_name` | shows the number of publishers and subscribers currently active. Add `--verbose` to see QoS policies (see [Nav2 Architecture § QoS](Nav2-Architecture#quality-of-service-qos-policies)) |
| `ros2 topic hz /topic_name` | shows the publishing frequency of a topic, in Hz |
| `ros2 interface show interface_name` | shows the structure of data within a message. `interface_name` follows a structure of `collection/type/name`, for example the standard String message is `std_msgs/msg/String` |
| `ros2 topic pub /topic_name interface_name "data"` | manually publishes data via terminal, where data matches the message type. Good for testing |
| `ros2 service call …` | same as the above but with a service |

Use **ctrl+C** to cancel all active processes in your terminal.

> **In our codebase (topics worth echoing):** while debugging the robot, the topics you'll echo most often are `/cmd_vel` (the velocity command Nav2 wants), `/odom` (wheel odometry from the MCB), `/scan` (the merged lidar scan), `/joint_states` (wheel + turret joint angles; the turret angle lives here!), and `/battery_health` (battery level, used by the mission controller). The full producer/consumer table for every topic is in [System Architecture § Topic Map](System-Architecture#topic-map).

## RVIZ2

RViz is ROS2's visualizer. Run the command `rviz2` in a new terminal to open it.

In RViz, you can visualize your URDF, plan and execute service requests, subscribe to and visualize data that you have published on a topic, and more. You can also configure QoS policies and other parameters for each topic or service (see [Quality of Service policies](Nav2-Architecture#quality-of-service-qos-policies)).

To start, hit "add" in the bottom left corner, click on "by topic", and add the topic you want. You can then mess around with stuff from there.

> **In our codebase:** our saved RViz layouts live in `src/sentry_description/rviz/`. The easiest way to get a fully set up RViz is to let the launch file do it: `ros2 launch sentry_bringup real_robot.launch.py display:=true`, or open a config directly with `rviz2 -d src/sentry_description/rviz/sentry_config.rviz`. See [sentry_description](sentry_description#rviz-configs).

---

Next up: [TF, URDF and Gazebo](TF,-URDF-and-Gazebo)
