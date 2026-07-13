# sentry_navigation

Answers "where am I going?" with all the Nav2 server configs, behavior trees, and mission logic.

```
sentry_navigation/
├── config/
│   ├── controller_server.yaml  # OmniPursuitController params + local costmap
│   ├── planner_server.yaml     # SmacPlanner2D global planner + global costmap
│   ├── bt_navigator.yaml
│   ├── smoother_server.yaml
│   └── behavior_server.yaml    # (config exists, server not launched, see below)
├── behavior_tree/
│   ├── simple_navigation.xml       # Nav2 BT used by the mission controller
│   └── replanning_navigation.xml
├── scripts/
│   ├── battery_mission_controller.py   # Sends nav goals based on battery level
│   └── battery_health_publisher.py     # Dummy battery data for testing
└── launch/
    └── navigation.launch.py
```

One YAML per Nav2 server. `navigation.launch.py` starts every server with its config attached, so the workflow for tuning navigation is: **edit the YAML, relaunch, observe, repeat.** No compiling (if you built with `--symlink-install`; otherwise run a quick `colcon build` so the edited file gets copied into `/install`).

Theory background: [Nav2 Architecture](Nav2-Architecture), [Path Planning](Path-Planning), [Costmaps](Costmaps-and-Obstacle-Avoidance), [Behavior Trees](Behavior-Trees).

## Launch and the lifecycle manager

Our lifecycle manager lives in `navigation.launch.py`:

```python
lifecycle_nodes_base = ["controller_server", "planner_server", "smoother_server", "bt_navigator"]
{"node_names": lifecycle_nodes}, {"autostart": True}
```

`autostart: True` means the manager walks every node through unconfigured → inactive → active for us at launch (see [Lifecycle Nodes](Nav2-Architecture#lifecycle-nodes-and-lifecycle-node-manager)). **Important gotcha:** if you ever add a new Nav2 server, you MUST add its name to this list, or it will sit in the unconfigured state forever and silently do nothing. This is a classic "why is my robot not moving" bug.

## Planner server

Configured in `planner_server.yaml`. Our planner is **SmacPlanner2D**, an A\*-based planner:

```yaml
plugin: "nav2_smac_planner/SmacPlanner2D"
```

The interesting knobs: `expected_planner_frequency: 2.0` (how often we replan), `tolerance: 0.10` (how close to the goal the path must end), and `cost_penalty` (how strongly the planner avoids high-cost cells near obstacles). If you ever want to try a different planner (NavFn uses Dijkstra, for example), you swap this one plugin line and its parameters. Zero code required.

## Controller server

Configured in `controller_server.yaml`. The controller plugin is our own **OmniPursuitController**: full details and tuning knobs on the [omni_pursuit_controller](omni_pursuit_controller) page.

## Costmaps, footprint, and keepout

The **local costmap** lives at the bottom of `controller_server.yaml` (a rolling 5×5 m window around the robot, in the `odom` frame). The **global costmap** lives at the bottom of `planner_server.yaml` (the whole map, in the `map` frame). Compare their layer lists:

```yaml
plugins: ["obstacle_layer", "inflation_layer"]                  # local
plugins: ["static_layer", "obstacle_layer", "inflation_layer"]  # global
```

The local costmap has no static layer. It only trusts live lidar.

Our robot footprint is a real polygon (an octagon, because our chassis is roughly a square with clipped corners), declared in **both** files:

```yaml
footprint: "[[0.30, 0.24], [0.24, 0.30], [-0.24, 0.30], …]"
```

On top of the footprint, obstacles are inflated by `inflation_radius: 0.45` with a `cost_scaling_factor` controlling the falloff ([theory](Costmaps-and-Obstacle-Avoidance#inflation-layer)). If the robot keeps clipping walls, increase the inflation radius; if it refuses to drive through gaps it should fit through, decrease it. **Remember to change footprint/inflation values in BOTH files.**

**Keepout filter:** launching with `use_keepout:=true` makes `navigation.launch.py` start two extra lifecycle nodes, a `keepout_mask_server` serving the painted mask (`.pgm` in [sentry_localization § Maps](sentry_localization#maps)) on `/keepout_mask` and a `keepout_filter_info_server` publishing `/costmap_filter_info`, which the `KeepoutFilter` in both costmaps consumes. This is how we stop the robot from pathing into places it technically fits but really should not go. Keepout zones are stamped at cost 200 rather than lethal, and a `filter_inflation` pass with a steep falloff keeps paths off the zone edges. Full explanation: [Costmaps § Keepout Filter](Costmaps-and-Obstacle-Avoidance#keepout-filter). Set `use_keepout:=false` when testing outside the arena.

## Behavior trees

Live in `behavior_tree/`. The one we actually run is `simple_navigation.xml` (`navigation.launch.py` passes its path to the BT navigator). Its core:

```xml
<PipelineSequence name="NavigateWithReplanning">
  <RateController hz="1.0">
    <ComputePathToPose goal="{goal}" path="{path}"/>
  </RateController>
  <FollowPath path="{path}" controller_id="FollowPath"/>
</PipelineSequence>
```

Reading it with the [Behavior Trees](Behavior-Trees) page: `PipelineSequence` keeps both children ticking; `RateController` limits replanning to once per second; `{goal}` and `{path}` are ports connected through the blackboard: `ComputePathToPose` writes `{path}`, `FollowPath` reads it. The whole thing is wrapped in a `RecoveryNode` that retries up to 6 times, clearing costmaps between attempts.

To change how the robot behaves: edit the XML (or build it visually in Groot2 and export). **One catch:** every node type you use must be listed in `plugin_lib_names` in `bt_navigator.yaml`, or the tree will fail to load. Compare `replanning_navigation.xml` against `simple_navigation.xml` for a slightly fancier example.

## Behavior server (not wired up)

We have a `behavior_server.yaml` config, but the behavior server is currently NOT in the lifecycle node list in `navigation.launch.py`, so our only "recovery" today is clearing costmaps from inside the behavior tree. If you want real recoveries (spin, back up, wait), you would need to: launch the behavior server with its YAML, add `"behavior_server"` to the `lifecycle_nodes` list, and add the recovery nodes (`Spin`, `BackUp`, `Wait`) to the behavior tree XML. All the plumbing exists; nobody has wired it up yet.

The deeper problem: standard Nav2 behaviors like "back up", "spin", and "wait" aren't actually helpful for us, because our base and turret spin independently and so we don't really have well-defined directions for those. Custom recovery logic will have to be written this year.

## Battery mission controller

`scripts/battery_mission_controller.py` watches battery level and autonomously decides where the robot should go. Launched as part of the navigation sub-launch when `use_battery_mission:=true`.

**How to turn it on:**

```bash
ros2 launch sentry_bringup real_robot.launch.py use_battery_mission:=true center_x:=6.0 center_y:=4.0
```

**What it does:**

- Waits for the `map → base_link` TF to be available (i.e. SLAM/AMCL has a fix), then locks in the robot's starting position as "home"
- Listens to `/battery_health` (a `std_msgs/Float32` between 0 and 100)
- Battery ≥ 50% → sends a Nav2 goal to `(center_x, center_y)`
- Battery < 50% → sends a Nav2 goal back to the captured home position
- If the battery crosses the threshold while the robot is already moving, it cancels the current goal and sends a new one

It decides WHERE to go; Nav2 figures out HOW. That split (mission logic vs. navigation) is exactly where you would plug in smarter competition strategies.

**Plugging in real battery data:** replace `battery_health_publisher.py` with a node that reads your actual battery sensor and publishes a `Float32` to `/battery_health`. The mission controller doesn't care where the number comes from, just that it arrives on that topic in the 0–100 range.

**The dummy publisher (`battery_health_publisher.py`):** for testing only. Publishes a triangle wave that goes 100 → 0 → 100 over 40 seconds, crossing the 50% threshold every 10 seconds. This lets you watch the robot switch targets back and forth in simulation without needing real hardware.

**Arena centre coordinates:** these depend on your map. With SLAM, the map origin is wherever the robot started, so `center_x`/`center_y` should be the offset from the robot's starting corner to the physical arena centre. With AMCL and a pre-built map, they're absolute map coordinates measured once and hardcoded.
