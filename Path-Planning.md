# Path Planning

## Background info

If you're new to path planning, it's self-explanatory. Given a map of your environment, your position, and a target position, you can write software algorithms to plan and execute a path. Fortunately, we have all these elements or can obtain/calculate them.

To plan and execute a path, we need a path planner and an executor. In our system, this is the path planning server and the controller server, respectively. The path planner is responsible for the high-level planning of the path, including what turns to make, what route to take, etc. The controller is responsible for following that path while reacting to unexpected events, such as another robot suddenly blocking the path, and stopping or moving around it.

The planner and controller operate in somewhat of a loop. The executor continuously collects new data in the environment, and this new data is fed to the planner, allowing the planner to adapt and recalculate if necessary. (The execution side is covered in [Path Execution](Path-Execution).)

## Pose: Definition

Use this for the rest of this wiki. A pose is a fancy way of saying position + rotation. For our cases, a pose contains the robot's **x, y, and z position, and rotation (r)**, in the format `[x y z r]`.

## Path Planning Configuration

To properly plan, we need a simplified, black and white map. Obstacles would be marked in black, while the white areas are places that the robot can move. Below in Figure 2, you can see a basic example of what this grid is supposed to look like.

![Figure 2: Example of simplified map](images/fig02-simplified-map.jpeg)

*Figure 2: Example of a simplified map*

To know if the robot can fit in or through a specific area, we can create a **robot footprint**. This footprint can be a polygon of any shape/size so long as it somewhat accurately represents the robot geometry. A circular robot can be simplified with a single **robot radius** parameter — handy for us, since the robot beyblades (spins around while moving, to make our target plates harder to hit) and sweeps out a circle.

Alternatively, we can increase the size of the robot by doing the reverse: we can inflate all obstacles by the same robot radius we declare, thus creating an inflated version of our black and white map. This is called the **configuration space**. With our inflated map, any white point on the map now **guarantees** that the robot can move through there. Below, Figure 3 shows the transformation of a workspace into a configuration space.

![Figure 3: Physical-to-configuration space conversion](images/fig03-configuration-space.png)

*Figure 3: Example of physical-to-configuration space conversion (borrowed — see [image credits](Home#image-credits))*

> **In our codebase:** we do BOTH of the tricks described above. Our robot footprint is a real polygon (an octagon, because our chassis is roughly a square with clipped corners), declared in the costmap configs, and on top of that we inflate all obstacles by an `inflation_radius` of 0.45 m. If the robot keeps clipping walls, increase the inflation radius; if it refuses to drive through gaps it should fit through, decrease it. The values live in TWO files and must be changed in both — see [sentry_navigation § Costmaps](sentry_navigation#costmaps-footprint-and-keepout).

## Theory: Function Sampling, Graphs

We need a way for a computer to calculate and store paths. This is not trivial and requires some background theory.

Function sampling (or discretization) is taking a finite number of points of a function to create a function approximation. We need to do this because we want to store a function in a computer's memory. For a continuous function, we have an infinite number of values within a given time period. If we tried to store this in computer memory, we'd need infinite memory. Therefore, we sample the function to approximate that function and then store the approximation in memory.

The rate of sampling can be large or small. Large sampling rates produce a better approximation but consume more memory, and a smaller sampling rate produces a poorer approximation and can introduce rounding and math errors, but it uses less memory.

Given that our map is a continuous function of places the robot can move, we cannot store every micrometer that the robot can move, therefore we must sample different points on the map. For example, we can create valid movement points every meter, millimeter, etc. If you do this, you end up creating a graph! Below, Figure 4 is an example of what this may look like in the real world (with a clearly TERRIBLE sampling rate):

![Figure 4: Graph used in real life](images/fig04-real-world-graph.jpeg)

*Figure 4: Diagram of a graph used in real life*

Graphs require their own in-depth course to fully understand. They are very difficult to learn at first, but here is a short explanation. Graphs are considered a data structure in the world of computer science. They are comprised of edges and vertices (nodes). The vertices can represent cities, destinations, or anything else you want them to represent. They store a value which can be an int, string, etc. The things that connect the nodes are called edges. These could represent roads to different cities, among other things. Interestingly, they can also have weights (weighted edges), which could represent time, cost, fuel, etc. This is how we fundamentally store our maps, including our competition map. Below, Figure 5 is a basic example of a graph.

![Figure 5: Basic graph](images/fig05-basic-graph.png)

*Figure 5: Diagram of a basic graph*

## Graph Construction

To plan paths from our current position to our destination, we need a way to construct a graph from our map, and then later, we calculate the optimal path. This is helpful to understand as background info. Look into **visibility graph algorithm, Voronoi graph algorithm, and cell decomposition algorithm**. Each has its own advantages and disadvantages. There are also more algorithms out there, but these are some basic ones.

It is highly likely that we use cell decomposition for our Nav2 applications. The process begins with a conversion of our continuous map into a grid of cells (see *Occupancy Grids* below). Note, we can specify the cell size, for example, each cell could represent 10cm by 10cm. We then convert each cell into a node, and then connect that cell to its neighbors using weighted edges. These weights represent how hard it is to traverse that cell. For example, a connection to a cell that represents a regular floor tile may have a cost of 1, but a connection to a cell inside a slow zone or friction zone might have a higher cost, let's say 5.

Once we have converted our grid of cells into a graph with weighted edges, we can search this graph. See *Path Planning Algorithms* below to learn how this works.

## Occupancy Grids

Similar to the black and white map, an occupancy grid is another model of the environment that is a simplified representation of the features of the environment. The occupancy grid is comprised of cells, which represent a fixed dimension in the real world. For example, each screen pixel could represent 5cm, 10cm, etc. Each cell contains a value, representing the probability that it is occupied (percentage). For example, cells that have a value of 100 are **definitely occupied**, 0 are **definitely free**, and -1 means that the information of that cell is unknown.

In Nav2, this is stored as a **single vector**, where each `[row, column]` is stored in one "array". For example, positions could be stored like `[00, 01, 02, 03, 10, 11, 12, 13…]`, and values could be `[100, 0, 0, 100, 100, 0, …]`. This is stored in the `nav_msgs/OccupancyGrid.msg` message. Below, Figure 6 shows a somewhat lackluster example of an occupancy grid.

![Figure 6: Occupancy grid example](images/fig06-occupancy-grid.png)

*Figure 6: Occupancy grid example (borrowed — see [image credits](Home#image-credits))*

Note that editing or creating an occupancy grid is typically done in photo editing software.

> **In our codebase:** our occupancy grids live in `src/sentry_localization/maps/`. Each map is a pair of files: a `.pgm` (literally just a grayscale image of the arena) and a `.yaml` describing it (resolution in meters-per-pixel, origin, occupancy thresholds). Open one of the `.pgm` files in GIMP and you will recognize Figure 2 immediately. The "editing in photo editing software" line above is accurate — our keepout masks were made by painting zones onto a copy of the map. See [sentry_localization § Maps](sentry_localization#maps) for the map-saving workflow.

## Path Planning Algorithms

Once the occupancy grid has been set up and we have the robot's position, location, and goal destination, we can search our graph of cells to find the best path to our destination. We use two main algorithms: A\*, and Dijkstra's algorithm. There are many resources online to learn about these algorithms, and it would take a long time to explain here.

CS students or those that have taken data structures may be familiar with these algorithms, as they use priority queues and heuristics (branch and bound algorithms) to determine the optimal path.

Note that we won't have to hard code this — Nav2's planner uses a mix of algorithms to determine the best path for us. This section is only for theory.

If you would like to see an actual implementation of these algorithms in ROS2, please contact the team lead and he will share his Udemy course examples.

## The Nav2 Path Planning Server

One of the servers used in the Nav2 navigation stack is the path planner server. This is the server that actually takes in the map data, current position, and desired goal position, and calculates a path. It then publishes a path on the `/path` topic. (For how servers work in general, see [Nav2 Architecture](Nav2-Architecture).)

> **In our codebase:** our planner is **SmacPlanner2D**, an A\*-based planner, declared in `src/sentry_navigation/config/planner_server.yaml`. So the "mix of algorithms" mentioned above is, for us, specifically A\* on a 2D grid. If you ever want to try a different planner (NavFn uses Dijkstra, for example), you swap one plugin line and its parameters — zero code required. That is the beauty of Nav2 plugins. Interesting tuning knobs and the global costmap live in the same file — see [sentry_navigation § Planner](sentry_navigation#planner-server).

---

Next up: [Nav2 Architecture](Nav2-Architecture)
