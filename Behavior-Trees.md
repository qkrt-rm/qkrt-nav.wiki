# Behavior Trees

As robotic software developers, our job is to make robots smarter — to enable them to perceive their surroundings, adapt to changes, and decide in every situation the best action to take to complete a given task. This is an extremely complex challenge that requires an equally powerful tool. Behavior trees were initially developed and adopted in video game development to program the behaviors of various game characters. Given their success, flexibility, and modularity, they were soon adopted in other fields such as robotics and certain areas of artificial intelligence. A behavior tree allows us to structure different actions and different tasks within a single system. One of the main advantages of this tool is its modularity, meaning you can create complex behaviors as a composition of simpler ones. You can also make a behavior tree of behavior trees, where each sub-behavior tree dictates a different action.

Below, Figure 15 shows a basic example of a behavior tree. The nodes will be explained in the next section.

![Figure 15: Example behavior tree](images/fig15-example-behavior-tree.png)

*Figure 15: Example behavior tree (borrowed — see [image credits](Home#image-credits))*

Please use the following resources for behavior trees:

- <https://www.behaviortree.dev/docs/intro> — online guide
- <https://arxiv.org/pdf/1709.00084> — research-paper-style description of BTs

## BT Node Types

There are four classifications of BT nodes: Action, Control, Condition, and Decorator.

- **Actions** are executable processes that can be called
- **Control** nodes typically have 1 or more child nodes and control the order of children activation. They also decide what to do when an action takes too much time to complete, or fails
- **Condition** nodes check for certain conditions, and their output depends on whether the condition was met. Typically, they are used in the logical flow of the tree, allowing complex behaviors to be added. An example could be "is the robot health low?"
- **Decorator** nodes have only one child, and the node manages its child's execution behavior

Below, Figure 16 is a diagram showing the different kinds of nodes, with some examples:

![Figure 16: BT node types](images/fig16-bt-node-types.png)

*Figure 16: Visual example of BT nodes (borrowed — see [image credits](Home#image-credits))*

## Ticks and Tick Propagation

The execution of a behavior tree is driven by a signal that is called a **tick**, which propagates through all the nodes in the behavior tree until it reaches the terminal nodes, namely the leaves of the tree. When a node receives the tick, it executes the action for which it is programmed. For example, when the "grab beer" node in Figure 15 receives the tick, it performs the necessary operation to execute this action on the robot. When it executes, its programmed functionality can only return three values: **SUCCESS** if it has completed the action correctly, **FAILURE** if the execution has failed, or **RUNNING** if the execution takes longer. The running state is particularly useful for actions that take time to complete. Instead of blocking the tick and so halting the behavior tree execution, the action is started and the node immediately returns, running until it's either completed successfully or it fails. Within a behavior tree, there is only one tick in the whole tree, and this is the one that propagates through all the nodes, triggering all the functionalities of the tree.

The most common control nodes that you will see are **sequence** and **fallback** nodes. Sequence will sequentially run all of its children from left to right, returning SUCCESS once all children return SUCCESS. If any child fails, the sequence returns FAILURE. Fallback will run all of its children from left to right, returning SUCCESS when **any** of the nodes return SUCCESS, and FAILURE if **no node** returns SUCCESS.

Below, Figure 17 shows an example of tick propagation. Note that one individual path is ticked each tick, not the whole tree.

![Figure 17: Tick propagation](images/fig17-tick-propagation.png)

*Figure 17: Example of a BT tick propagating through the tree. The next tick will pass through the "CloseFridge" node. (borrowed — see [image credits](Home#image-credits))*

There are also Nav2-specific nodes, like `PipelineSequence`, which is helpful for our use case. Read them all here: <https://docs.nav2.org/behavior_trees/overview/nav2_specific_nodes.html>

## Ports and Blackboards

To pass information along or within a BT, we have ports and blackboards. For each node, we can declare both input and output ports, and these include a variable of a type that is specified by the user. This is how nodes can take in arguments and output a result.

Suppose we have our planner and smoother servers. The planner needs an output port for the calculated path, while the smoother needs an input port for that same variable. This is where blackboards come in.

Blackboards are a space that is shared between all nodes of a BT. You can declare global variables here that can be accessed by any other node. Keep in mind that this is error prone, as one node may be updating a variable out of order from other nodes, and overwriting data. Variables in the blackboard are structured in a **key, type, value** format/tuple. Below, Figure 18 shows a diagram of a basic BT that incorporates ports and a blackboard.

![Figure 18: Ports and blackboard](images/fig18-ports-and-blackboard.png)

*Figure 18: Example of a BT with ports and blackboard (borrowed — see [image credits](Home#image-credits))*

## Nav2 BT Navigator

This is another Nav2 server which runs the behavior tree by taking in position TF data and the robot odometry, and uses plugins that can navigate to a pose or through poses (waypoints), which are behavior trees. To create a behavior tree for the robot visually, there is an application called Groot2, which can be downloaded here: <https://www.behaviortree.dev/groot/>

This application allows us to visually edit behavior trees, which are then converted into XML code. To use a behavior tree, the **path to the XML file** must be specified as a parameter inside the config YAML for the BT navigator server.

As this is one of the main areas of the team, the main resource we will use for understanding how we can improve the basic BT is the Nav2 documentation: <https://docs.nav2.org/behavior_trees/overview/detailed_behavior_tree_walkthrough.html>

> **In our codebase:** our behavior trees live in `src/sentry_navigation/behavior_tree/`. The one we actually run is `simple_navigation.xml`. Here is its core:
>
> ```xml
> <PipelineSequence name="NavigateWithReplanning">
>   <RateController hz="1.0">
>     <ComputePathToPose goal="{goal}" path="{path}"/>
>   </RateController>
>   <FollowPath path="{path}" controller_id="FollowPath"/>
> </PipelineSequence>
> ```
>
> You can read it with just this page: `PipelineSequence` (the Nav2-specific control node mentioned earlier) keeps both children ticking; `RateController` (a decorator) limits replanning to once per second; and `{goal}` and `{path}` are ports connected through the blackboard — `ComputePathToPose` writes `{path}`, `FollowPath` reads it. The whole thing is wrapped in a `RecoveryNode` that retries up to 6 times, clearing costmaps between attempts. See [sentry_navigation § Behavior Trees](sentry_navigation#behavior-trees) for how to modify it, and one catch about `plugin_lib_names`.

## Nav2 Behaviors and Behavior Server

There may come a time when a path is blocked, or recovery behavior is necessary due to a variety of issues. Nav2 has pre-implemented basic behaviors that the robot can use. Examples include waiting, spinning, reversing, or idling until space has opened up to move.

The Nav2 behavior server is a server that doesn't do anything other than allow us to develop new plugins for behaviors. This may become necessary for us. We can also preload certain behaviors like the ones mentioned above. The behavior server manages the execution of these plugins through a control loop and also has direct publishing access to the `/cmd_vel` topic.

> **In our codebase — honesty time:** we have a `behavior_server.yaml` config, but the behavior server is currently NOT launched, so our only "recovery" today is clearing costmaps from inside the behavior tree. The plumbing to enable it exists but nobody has wired it up — and the standard behaviors ("back up", "spin", "wait") aren't actually helpful for us anyway, because our base and turret spin independently, so we don't have well-defined directions for those. Custom recovery logic will have to be written this year. Details: [sentry_navigation § Behavior Server](sentry_navigation#behavior-server-not-wired-up).

---

Next up: [Full Stack Overview](Full-Stack-Overview)
