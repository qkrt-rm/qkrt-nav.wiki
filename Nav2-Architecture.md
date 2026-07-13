# Nav2 Architecture

Nav2 is ROS2's navigation stack. It is essentially a bunch of packages that can provide autonomous navigation, mapping, localization, and obstacle avoidance capabilities to any robot.

## Lifecycle Nodes and Lifecycle Node Manager

Things start to get tricky here. Under the hood, Nav2 is built using lifecycle nodes (LCN) and a lifecycle node manager (LCNM). This new type of node exhibits a special behavior that you must specifically opt into, which allows you to write logic that depends on the current life state of the node, whereas you cannot do this with a regular node.

Lifecycle nodes are glorified finite state machines. For those unaware of what a finite state machine (FSM) is, it is an object that can exist in different states which you can define. For example, if I were making an FSM to represent human activity, I could represent the states as "eating", "walking", "sleeping", etc. FSMs can only exist in one unique state at a time, i.e. humans cannot be walking and sleeping at the same time. These states are stored in a variable, for example, `human_state`. In basic coding examples, the states are represented as constants and the `human_state` variable is of type int or string. Then, each of my states could be assigned a value of 0, 1, 2, where 0 = eating, 1 = walking, and 2 = sleeping.

Lifecycle nodes use this concept for the following "node life" states: **unconfigured, inactive, active, and finalized.**

- **Unconfigured:** default state when starting up the LCN. When the "configure" command is called, it moves to **inactive**
- **Inactive:** the node initializes its components, including user-given parameters. It does not respond to any message or service requests at this time. Can move back to **unconfigured** via the "cleanup" command, and forward to the **active** state via the "activate" command
- **Active:** this is the active state of the node — all message and service requests are processed and logic is written here. The "deactivate" command moves the node back into the **inactive** state
- **Finalized:** when the "shutdown" command is called in any of the states, the FSM moves here. This is where the node is safely cleaned up and destroyed

![Figure 7: Lifecycle node diagram](images/fig07-lifecycle-node.png)

*Figure 7: Diagram of a lifecycle node (borrowed — see [image credits](Home#image-credits))*

The reason we use lifecycle nodes is because navigation is safety-critical and highly interdependent, and lifecycle nodes are the only ROS2 mechanism that lets Nav2 guarantee that "nothing moves until everything is ready" every time.

- If anything is broken in the ROS2 pipeline, lifecycle nodes can block motion by default, making the system safe
- The different components in Nav2 need to start in the correct order, be recoverable independently, and depend on each other. Lifecycle nodes provide a way to coordinate this process
- Ensures strict timing of startup and validates all parameters

Lifecycle nodes can be controlled via the command line interface (CLI):

| Command | What it does |
|---|---|
| `ros2 lifecycle nodes` | shows all active LCNs |
| `ros2 lifecycle get /lcn_name` | gets the current state of the LCN |
| `ros2 lifecycle list /lcn_name` | gets the current state and next possible transitions |
| `ros2 lifecycle set /lcn_name <transition>` | transitions the node (by transition number or full transition name) |

> **In our codebase:** every Nav2 server we run (planner, controller, smoother, BT navigator) is a lifecycle node, and OUR lifecycle manager lives in `src/sentry_navigation/launch/navigation.launch.py` with `autostart: True`, meaning the manager walks every node through unconfigured → inactive → active for us at launch. **Important gotcha:** if you ever add a new Nav2 server, you MUST add its name to the `lifecycle_nodes` list in that launch file, or it will sit in the unconfigured state forever and silently do nothing. This is a classic "why is my robot not moving" bug. See [sentry_navigation § Lifecycle Manager](sentry_navigation#launch-and-the-lifecycle-manager).
>
> You can also see the lifecycle states from the inside: our C++ controller plugin implements `configure()`, `activate()`, `deactivate()` and `cleanup()` — those are the exact FSM transitions from Figure 7. See [omni_pursuit_controller](omni_pursuit_controller).

## Nav2 Map Server (nav2_map_server)

The map server provides tools to read an occupancy grid, and allows us to convert it into a ROS2 message (see [Occupancy Grids](Path-Planning#occupancy-grids)). This service is called the `nav2_map_server`, and it publishes the map over the topic `/map`. It also provides a `/load_map` service, which allows dynamic editing of the environment, but this is not a focus for us.

You can start the map server with the following command (not sure, haven't tested this):

```bash
ros2 run nav2_map_server map_server --ros-args -p yaml_filename:=[path_to_yaml_file.yaml]
```

Note, this command requires an occupancy grid to be present, and Nav2 to be set up properly with default map server parameters. You should now have an active lifecycle node managing the map server, and you can use the lifecycle commands listed above to activate the node and see it working.

You should also be able to run `ros2 topic list` and `ros2 service list` and see that the correct things are running. If you do `ros2 topic echo /map`, you should see a bunch of numbers (occupancy grid) being posted.

> **In our codebase:** we never run the map server by hand. `global_localization.launch.py` (in [sentry_localization](sentry_localization)) starts it automatically whenever we launch with `slam:=false`, and hands it the map `.yaml` from our maps folder. To create a new map, drive the robot around with SLAM running, then save it — the workflow is in [sentry_localization § Maps](sentry_localization#maps).

## Quality of Service (QoS) Policies

In ROS2, everything has a QoS policy, which defines certain features of the communication (DDS protocol) between different nodes. Examples include message depth, history, reliability, lifespan, etc. To illustrate this, a QoS parameter that I can set in a simple publisher is message history. I can choose to allow the node to only store the latest message, or I can allow the node to store a queue of *n* previously received messages.

This gets kind of complicated, but the reason we talk about this is because it can be a source of communication **failure** between nodes. For example, if you confirm that `/map` is publishing an occupancy grid, but then try to visualize it in RViz and cannot see anything, this is likely the issue.

There are certain QoS protocols that are "better" than others. For example, sensors may use a "best effort" policy, while receivers use a "reliable" policy, where the "reliable" policy is superior to the "best effort" policy. This is due to the fact that sensors can drop readings sometimes, but the "reliable" policy requires every reading to be sent accurately. This causes an **incompatibility**, resulting in **no communication between the nodes**.

The ROS2 documentation has summarized all of this info here: [Quality of Service settings — ROS 2 Humble documentation](https://docs.ros.org/en/humble/Concepts/Intermediate/About-Quality-of-Service-Settings.html)

Inside a publisher or subscriber, you can change the policies. For Python:

```python
from rclpy.qos import QoSProfile, QoSReliabilityPolicy
```

At a high level, you store a policy in a variable of that type, and when you instantiate your publisher or subscriber, you add that policy as an additional argument.

To check a topic's QoS policy, add the `--verbose` flag to `ros2 topic info /topic_name --verbose`.

If you use RViz, you can also change these parameters if you expand the menu for your `/map` subscriber.

> **In our codebase:** we deal with this exact issue in `laser_merger.py` — the lidar drivers publish with "best effort" sensor QoS, so our subscriptions match it, but the merged `/scan` output is published as RELIABLE, because SLAM and the costmaps want dependable data. See [sentry_bringup § laser_merger](sentry_bringup#laser_mergerpy). If you ever write a node that subscribes to a sensor topic and mysteriously receives nothing, a QoS mismatch is suspect number one. Check with `ros2 topic info /scan --verbose` before tearing your hair out.

## Nav2 Servers

In Nav2, we have different servers that control the path planning, execution, localization, and obstacle avoidance. All servers implement a standardized interface and provide common functionalities for their specific goal (planning, motion control, etc). This ensures that developers, like us, do not have to worry about interfacing with hardware. We simply have to worry about writing the algorithms, and Nav2 handles the rest.

The servers include:

- **Planner** (see [Path Planning](Path-Planning#the-nav2-path-planning-server))
- **Smoother** (smooths the planned path)
- **Controller** (or motion planner — see [Path Execution](Path-Execution))
- **Behavior server** (see [Behavior Trees](Behavior-Trees#nav2-behaviors-and-behavior-server))
- **BT navigator** (see [Behavior Trees](Behavior-Trees#nav2-bt-navigator))

For each server, we have a YAML configuration file, allowing us to declare the parameters of these servers before use. To run an individual server by hand:

```bash
ros2 run [servers_package_name] [server_name] --ros-args --params-file [/path-to-config/server_name.yaml]
```

> **In our codebase:** one YAML per server, all in `src/sentry_navigation/config/`. You never have to type that `ros2 run` command by hand — `navigation.launch.py` starts every server with its config attached. So the workflow for tuning navigation is: edit the YAML, relaunch, observe, repeat. See [sentry_navigation](sentry_navigation).

## Nav2 Plugins

Nav2 plugins allow you to extend the functionalities of the base servers. For example, you can write and override Nav2's path planning logic or extend it with your own logic. This is where you would write custom logic and load it. Note, unfortunately any coding here must be done in C++, as the Nav2 servers are written and natively supported in only C++.

In terms of process, you would go to the Nav2 documentation website and read up on how to create a new plugin for the server you want. Inside the navigation package, you'd make a new cpp and hpp file and write the plugin there. You'd then load it as a plugin via a special loading command in XML.

> **In our codebase:** we actually did this! Our [omni_pursuit_controller](omni_pursuit_controller) package IS a Nav2 controller plugin, and its page walks through all three pieces a plugin needs (the C++ class, the plugin description XML, and the YAML line pointing the server at it). To write your own plugin, the honest fastest path is: copy that package, rename the class, and rewrite `computeVelocityCommands()` with your own logic.

## Nav2 Lifecycle Manager

The Nav2 servers are implemented as lifecycle nodes. This is why they can be started up independently. In order to launch and configure all lifecycle nodes correctly and in order, Nav2 has a lifecycle manager node which orchestrates this process. You typically activate this node in the launch file of your package — in our code, this is the `lifecycle_manager` node in `src/sentry_navigation/launch/navigation.launch.py`. See the gotcha in the lifecycle nodes section above.

---

Next up: [Path Execution](Path-Execution)
