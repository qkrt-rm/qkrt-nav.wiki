# Costmaps and Obstacle Avoidance

Until this section, we have no way to avoid obstacles. We used a static map of the environment, and our motion following algorithms are prone to error. We also have no way to track and update both new and moving obstacles. This section aims to tackle this issue, starting with the costmap.

## Costmap

A costmap is a 2D map of the environment that is used for planning and navigation. It is NOT the same as an occupancy grid (see [Occupancy Grids](Path-Planning#occupancy-grids)) — it is actually an extension of the occupancy grid. It is still a symbolic representation of the environment and can express a wide range of information that an occupancy grid cannot. For example, a costmap can use the data coming from a lidar or camera to **generate** an occupancy grid, where obstacles that are detected are marked as occupied in the **costmap**. It may also take a static map of the environment, and can also inflate the obstacles to ensure the robot maintains a safe distance from hazards (see [Path Planning Configuration](Path-Planning#path-planning-configuration)). It can also integrate semantic information, such as keep-out zones or restricted zones.

In summary, the task of a costmap is to integrate diverse information about the environment, taken from different sources, into a single 2D map. This map provides a unified and comprehensive representation of all the information that is collected about the environment. We can use this information to plan the path, and also to execute it with the autonomous navigation stack.

In a costmap, we use values from 0–255 to express a cell's occupancy. With this greater range, we can convey more information about the environment. For example, in one cell, we can express whether it's free, occupied, or how advisable it is to traverse that cell. We can use this to indicate areas that we want to either prefer or avoid.

Please see Figure 12 below, which shows a depiction of a costmap vs an occupancy grid. You may have to heavily zoom in to see it properly.

![Figure 12: Costmap vs occupancy grid](images/fig12-costmap-vs-occupancy-grid.png)

*Figure 12: Diagram of costmap vs. occupancy grid, including a pictorial and numerical representation (borrowed — see [image credits](Home#image-credits))*

Note the color scheme used for the costmap in Figure 12:

- **White** – free/unoccupied
- **Gray** – unknown/not yet determined via sensors
- **Light blue** – lethally occupied (traversing this cell will result in a collision)
- **Pink** – keepout zones (defined by user)
- **Gradient colours** – not recommended to traverse. These are in place as technically the robot can pass through here, but it gets very close to an obstacle.

## Nav2 Costmap 2D and Costmap Layers

In Nav2, we use two different costmaps: the local costmap and the global costmap. The local costmap uses immediate sensor data to update itself, allowing a very fast update rate, often tens of times per second. This is great for motion planning and dynamic obstacle avoidance. The global costmap updates much less frequently but allows the planner to recalculate its path in the presence of dynamic obstacles. Below, Figure 13 shows a visual example of this.

![Figure 13: Local vs global costmap](images/fig13-local-vs-global-costmap.png)

*Figure 13: Diagram of local vs. global costmap (borrowed — see [image credits](Home#image-credits))*

The local and global costmaps are each a result of the merging of multiple costmap layers. These include the static, obstacle, and inflation layers.

To load a costmap independently of our simulation, run the following command (your path may be different):

```bash
ros2 run nav2_costmap_2d nav2_costmap_2d --ros-args --params-file [/path-to-navigation-package/config/costmap.yaml]
```

### Static Layer

The static layer is simply a static representation of the environment. For example, this is our competition map without any other robots present. Note that there is a pipeline that exists between the `nav2_map_server` and the static layer (see [Nav2 Map Server](Nav2-Architecture#nav2-map-server-nav2_map_server)). The `nav2_map_server` loads our pre-saved competition map and publishes it to the `/map` topic, which the static layer subscribes to. There is another tool called `nav2_map_saver` which can dynamically save a costmap in real time. This is more applicable if we didn't have a pre-saved map, or we used SLAM algorithms (simultaneous localization and mapping).

### Obstacle Layer

The obstacle layer is a dynamic and continuously updated representation of what is scanned by lidar or camera sensors. Lidar sensors publish their info on the topic `/scan`, while cameras publish on the `/cloud` topic. Lidar sensors generate a 2D representation of the map, while cameras can generate 3D scans, also known as point clouds (hence the `/cloud` topic).

The method by which the obstacle layer is generated is called raytracing. Raytracing is a common technique in robotics, video game development, computer vision and more. Suppose our lidar detects a filled cell or hits an obstacle — the goal of raytracing is to calculate which cells the laser beam has passed through (those must be free). Read more about raytracing online.

This is the layer responsible for detecting new and moving objects.

### Inflation Layer

The inflation layer is where all the previous layers' obstacles or occupied cells are inflated by the size of the robot radius (see [Path Planning Configuration](Path-Planning#path-planning-configuration)). There are two important things here:

1. There is a parameter called the **cost scaling factor** which controls the cell occupancy values around each obstacle. See Figure 14 for a depiction of this.
2. **The order in which layers are loaded matters**, as the inflation layer applies its inflation algorithm to all previously loaded layers.

![Figure 14: Inflation layer and cost scaling factor](images/fig14-inflation-layer.png)

*Figure 14: Image of inflation layer and cost scaling factor (borrowed — see [image credits](Home#image-credits))*

> **In our codebase:** our two costmaps are configured at the bottom of two files in `src/sentry_navigation/config/`: the **local** costmap in `controller_server.yaml` (a rolling 5×5 m window around the robot, in the `odom` frame) and the **global** costmap in `planner_server.yaml` (the whole map, in the `map` frame). Compare their layer lists:
>
> ```yaml
> plugins: ["obstacle_layer", "inflation_layer"]                  # local
> plugins: ["static_layer", "obstacle_layer", "inflation_layer"]  # global
> ```
>
> The local costmap has no static layer — it only trusts live lidar. Both files contain the exact parameters from Figure 14: `inflation_radius: 0.45` and `cost_scaling_factor`. Tune those to change how scared the robot is of walls.
>
> We also use one layer type this page has not mentioned yet: a **keepout filter**. The pink "keepout zones" from the colour list above are painted into a mask image and loaded when you launch with `use_keepout:=true`. This is how we stop the robot from pathing into places it technically fits but really should not go. See [sentry_navigation § Costmaps](sentry_navigation#costmaps-footprint-and-keepout).

---

Next up: [Behavior Trees](Behavior-Trees)
