# Localization

## Background

"Robot localization denotes the robot's ability to establish its own position and orientation within a frame of reference" — Wikipedia. A reference frame is a point against which we express our position, namely the origin, the point at which we express the position of the other objects in space. In the world, this is the intersection of the Greenwich meridian and the equator, which is given a latitude and longitude of (0, 0). The pose is then calculated with respect to the origin using various techniques. For our robot, our pose is `[x, y, r]`.

It is important that everyone in the world uses the same reference frame. For example, if someone took the intersection of the Greenwich meridian and the equator as the world's origin, and I took my house as the world's origin, asking these two people to move to the coordinates (1000, 500) would NOT be the same position. I would move 1000 units right and 500 units up from my house, while the other person would move the same distance from the equator, causing a problem. You would not be able to localize or establish your own position within the world.

For this reason, we have developed a standard frame of reference for mobile robots.

## Standard Robotics Reference Frame

Quickly reference the [TF Transformations](TF,-URDF-and-Gazebo#tf-transformations) section to understand the next paragraph. Just like the previously mentioned world coordinate system, we have a universally accepted coordinate system for robotics. This involves 3 reference frames: **map, odom, and base_link**.

- **map:** can be set to any point in your world. This is your (0,0). For our competition map, it is the center of the field.
- **odom:** the position that your robot first started in before any movement (our starting zone).
- **base_link:** the moving reference frame of the mobile robot, usually at its center of rotation. Its movement has to be continuous.

These three frames are connected. The order of transformation of reference frames is **map → odom → base_link**. In other words, your `base_link` is in reference to `odom`, and `odom` is in reference to `map`, your (0,0) point in the world. In fact, the TF tree for Nav2 expects this exact transformation order **with these exact names**, and Nav2 will not work if a transformation is broken here.

Why the middle `odom` frame exists at all: wheel odometry is **smooth but drifts** (errors accumulate forever), while map-based localization is **globally correct but jumpy** (it corrects in discrete jumps whenever it gets new evidence). Splitting the chain lets each transform have one job:

- `odom → base_link` is published by the **EKF** from wheel odometry + IMU. It is continuous and never jumps — perfect for the controller, which would freak out if the robot's pose teleported mid-motion.
- `map → odom` is published by **SLAM or AMCL** (both covered below). It is a slowly-updating *correction* that says "your odometry has drifted this much since you started". When the localizer gets new evidence, only this transform jumps — `base_link` stays smooth relative to `odom`.

> **In our codebase:** `odom → base_link` comes from the EKF (`ekf.yaml`, `publish_tf: true`), `map → odom` comes from SLAM Toolbox or AMCL depending on the `slam` launch argument, and `base_link → everything else` comes from `robot_state_publisher` reading our URDF plus `/joint_states`. See [System Architecture § TF Tree](System-Architecture#tf-tree).

## Theory of Transformation Between Frames

Nav2 does all of this for you, but you will debug frames constantly, so it's worth actually understanding. The question a transformation answers is always: **"I know where something is in frame B — where is it in frame A?"**

### Notation

We write "the position of the person (p) with respect to the world (w)" as $x_p^w, y_p^w$ — read the superscript as "expressed in this frame". Figures 10 and 11 below use this convention (p – person, w – world, r – robot).

### Step 1: Translation only

Suppose the robot sits at position $(x_r^w, y_r^w)$ in the world, **facing the same direction as the world axes** (no rotation). A person stands at $(x_p^r, y_p^r)$ relative to the robot. Then the person's world position is just a vector addition:

```math
\begin{bmatrix} x_p^w \\ y_p^w \end{bmatrix} = \begin{bmatrix} x_r^w \\ y_r^w \end{bmatrix} + \begin{bmatrix} x_p^r \\ y_p^r \end{bmatrix}
```

### Step 2: Rotation only

Now suppose the robot is at the world origin but **rotated by angle θ**. "1 meter in front of the robot" is no longer "1 meter along the world x-axis". To convert a point from the robot's rotated frame into the world frame, we multiply by the 2D rotation matrix:

```math
\begin{bmatrix} x^w \\ y^w \end{bmatrix} = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} \begin{bmatrix} x^r \\ y^r \end{bmatrix}
```

Sanity check it with θ = 90° (robot facing world +y): cos θ = 0, sin θ = 1, so a point at (1, 0) in the robot frame ("1 m ahead") becomes (0, 1) in the world frame — directly "up" in world coordinates. Correct.

### Step 3: Both at once — the homogeneous transformation matrix

A real robot is both translated AND rotated. We could always rotate first, then add the translation — but chaining many frames that way gets messy. The trick is to pack both operations into a single 3×3 matrix by adding a third row, and tack a 1 onto our position vectors:

```math
\begin{bmatrix} x^w \\ y^w \\ 1 \end{bmatrix} = \underbrace{\begin{bmatrix} \cos\theta & -\sin\theta & x_t \\ \sin\theta & \cos\theta & y_t \\ 0 & 0 & 1 \end{bmatrix}}_{T^w_r} \begin{bmatrix} x^r \\ y^r \\ 1 \end{bmatrix}
```

The top-left 2×2 block is the rotation, the right column is the translation $(x_t, y_t)$, and the bottom row `[0 0 1]` is padding that makes the matrix square. Multiply it out and you get exactly "rotate, then translate": the 1 we appended to the vector is what pulls the translation column in. That padding row is not just cosmetic — a square matrix is what makes the next two properties work.

**Worked example.** Robot at (2, 1) in the world, rotated 90° CCW. A person stands 1 m directly in front of the robot, i.e. at (1, 0) in the robot frame:

```math
\begin{bmatrix} 0 & -1 & 2 \\ 1 & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} = \begin{bmatrix} 2 \\ 2 \\ 1 \end{bmatrix}
```

So the person is at (2, 2) in the world: start at the robot (2, 1), and "1 m ahead of the robot" points in world +y because of the 90° rotation. Draw it on paper — it checks out.

### Step 4: Chaining and inverting — why this representation wins

Because each transform is a square matrix, converting through multiple frames is just **matrix multiplication**:

```math
T^{map}_{base\_link} = T^{map}_{odom} \; \cdot \; T^{odom}_{base\_link}
```

That equation IS our TF tree: SLAM/AMCL publishes the first matrix, the EKF publishes the second, and TF multiplies them whenever anyone asks "where is the robot in the map?". Going the other direction is a **matrix inverse**: $T^{base\_link}_{map} = (T^{map}_{base\_link})^{-1}$ — which is how the robot answers "where is that map goal relative to me?". This chain-and-invert machinery is exactly what `tf2` does under the hood every time you call `lookup_transform`, and it's what [laser_merger.py](sentry_bringup#laser_mergerpy) uses to deskew scans through the `odom` bridge frame.

Figures 10 and 11 below show the same derivation and the frame-to-frame algebra in full:

![Figure 10: Robot transformation matrices](images/fig10-transformation-matrices.png)

*Figure 10: Diagram of robot transformations, including translation matrix, rotation matrix, and combined transformation matrix (borrowed — see [image credits](Home#image-credits))*

![Figure 11: Transformations between frames](images/fig11-frame-transforms.png)

*Figure 11: Diagram and equations of obtaining transformations between different frames. The matrix "I" is the identity matrix. (borrowed — see [image credits](Home#image-credits))*

## SLAM (Simultaneous Localization and Mapping)

AMCL (next section) needs a map to localize against. But how do you get the map in the first place? You'd need to know where the robot is to draw the map… and you'd need a map to know where the robot is. SLAM solves this chicken-and-egg problem by doing both at once: **build the map and track your position inside it simultaneously.**

The core mechanism (as used by SLAM Toolbox, our SLAM implementation) is:

1. **Scan matching.** Each new lidar scan is compared against the map built so far (or against recent scans). The algorithm slides and rotates the new scan until it lines up best with the existing walls — that best-fit offset is a correction to the odometry estimate. This is why SLAM works even though wheel odometry drifts: the walls themselves are the reference.
2. **Pose graph.** Every so often, SLAM stores a "node": the robot's pose plus the scan taken there. Nodes are connected by edges recording the measured motion between them. The map is effectively re-drawn from this graph.
3. **Loop closure.** When the robot returns to a place it has seen before, the scan matcher recognizes it ("this scan matches a node from 5 minutes ago"). That adds a constraint to the pose graph, and an optimizer (Ceres, in our config) re-solves the whole graph — snapping all accumulated drift out of the map at once. This is the moment a smeared, doubled-wall map suddenly straightens itself.

While running, SLAM also publishes the `map → odom` transform — so it *is* the global localizer while mapping. The output map is an occupancy grid (see [Path Planning § Occupancy Grids](Path-Planning#occupancy-grids)).

**SLAM vs AMCL at a glance:**

| | SLAM Toolbox | AMCL |
|---|---|---|
| Needs a pre-built map? | No — builds it | Yes |
| Publishes `map → odom`? | Yes | Yes |
| CPU cost | High (pose graph + optimizer) | Lower |
| Map origin | Wherever the robot started | Fixed by the map file |
| When we use it | Scouting a new room / building the competition map | Competition runs on a known map |

> **In our codebase:** SLAM is the **default** (`slam:=true`). `global_localization.launch.py` runs `async_slam_toolbox_node` with `src/sentry_localization/config/slam_toolbox.yaml`. Highlights of that config:
>
> - `mode: mapping` — actively building the map
> - `resolution: 0.05` — 5 cm per map pixel
> - `max_laser_range: 10.0` — matches the LD19's realistic usable range
> - `minimum_travel_distance: 0.2` / `minimum_travel_heading: 0.2` — the map only updates after the robot moves 20 cm or turns ~11°; sitting still adds nothing
> - `do_loop_closing: true` with `loop_closure_search_radius: 8.0` — drive loops around the arena to trigger it
> - `solver_plugin: CeresSolver` — the pose-graph optimizer
>
> One non-obvious quirk: the launch file starts slam_toolbox with `cwd='/tmp'`. This is deliberate — slam_toolbox will happily find and reload a stale `.posegraph` file left in its working directory by a previous run with bad odometry, poisoning your new map. Launching from `/tmp` prevents that. See [sentry_localization](sentry_localization#global_localizationlaunchpy).

## AMCL Algorithm

AMCL (Adaptive Monte-Carlo Localization) is how the robot localizes on a map that already exists. The core idea: instead of tracking one guess of where the robot is, track **thousands of guesses at once** (called *particles* — hence "particle filter") and let the sensor data kill off the bad ones.

Each particle is a full pose hypothesis: "maybe the robot is at (3.2, 1.1) facing 40°". The filter loops through three steps forever:

1. **Predict (motion update).** When odometry reports the robot moved, every particle is moved by the same amount — *plus random noise*, because odometry is imperfect. The noise model is controlled by the `alpha` parameters: how much translation error, rotation error, and cross-coupling you expect from your drivetrain. The cloud of particles spreads out slightly every time the robot moves.
2. **Weight (measurement update).** Take the current lidar scan and, for each particle, ask: "if the robot were really at this particle's pose, how well would this scan line up with the map's walls?" Particles whose predicted view matches the real scan get high weight; particles staring at a wall that isn't there get low weight. Our config uses the `likelihood_field` laser model, which scores each lidar endpoint by its distance to the nearest wall in the map — fast and smooth.
3. **Resample.** Draw a new generation of particles proportionally to weight: high-weight particles get duplicated, low-weight particles die. Over a few iterations of moving and scanning, the cloud collapses onto poses that consistently explain the sensor data — i.e. the robot's true position.

The **"Adaptive"** part: the particle count isn't fixed. Using KLD sampling (`pf_err`, `pf_z`), AMCL uses many particles while uncertain (the cloud is spread out, so it needs coverage) and few once converged (a tight cloud needs less redundancy). Ours ranges from 15,000 down to 1,000.

Crucially, AMCL never edits the odometry itself. It publishes the difference between where odometry *thinks* the robot is and where the scan evidence *says* it is, as the `map → odom` transform — the drift-correction matrix from the theory section above.

**Recovery:** if the scan stops matching everywhere (robot kidnapped, wrong map, catastrophic drift), average particle weights crash. AMCL detects this via short-term vs long-term weight averages (`recovery_alpha_fast` / `recovery_alpha_slow`) and injects random particles across the map to re-find itself.

> **In our codebase:** `src/sentry_localization/config/amcl.yaml`, run when `slam:=false`. The parameters worth knowing, with why they're set the way they are:
>
> | Parameter | Ours | Why |
> |---|---|---|
> | `robot_model_type` | `nav2_amcl::OmniMotionModel` | Mecanum wheels strafe; the default differential model can't represent sideways motion and would be lying to the filter |
> | `alpha1–alpha5` | `0.2` | Odometry noise model. Reduced from 0.5 to stop the particle cloud expanding chaotically during rotation |
> | `min_particles` / `max_particles` | `1000` / `15000` | Max raised significantly so the global scatter (below) can cover the entire arena's free space; min lowered for a tight, cheap cluster once converged |
> | `update_min_d` / `update_min_a` | `0.02` / `0.02` | Aggressive: re-weight particles every 2 cm of travel or ~1.1° of rotation, so the filter converges fast while the robot moves |
> | `resample_interval` | `1` | Resample on every single filter update |
> | `laser_model_type` | `likelihood_field` | Scores scan endpoints by distance-to-nearest-wall |
> | `laser_likelihood_max_dist` | `1.5` | Strict scoring distance — penalizes particles not closely aligned with real walls, preventing false locks |
> | `max_beams` | `150` | Only 150 rays of the merged scan are scored per update (plenty, and cheap) |
> | `do_beamskip` | `true` | Ignores scan rays that disagree with the map for *all* good particles — i.e. dynamic obstacles like people or other robots walking past don't drag the estimate around |
> | `z_hit` / `z_rand` | `0.6` / `0.3` | Mixture weights: how much of the scan we expect to match the map vs be random garbage |
> | `recovery_alpha_fast` / `slow` | `0.1` / `0.001` | Enables the lost-robot random-particle injection described above |
> | `set_initial_pose` | `false` | The real robot starts at an *unknown* pose — see seeding below |

## The Pipeline: SLAM a Map, Then Race on AMCL

This is the workflow we actually use: **map the arena once with SLAM, save it, then run competition launches on AMCL against that saved map** (cheaper, and the map origin stays fixed between runs).

**Step 1 — Drive and map.** Launch with SLAM (the default) and drive the robot around the arena with teleop:

```bash
ros2 launch sentry_bringup real_robot.launch.py
```

Drive slowly, cover the whole space, and close loops (return to where you started) so loop closure can straighten the map. Watch the map build in RViz.

**Step 2 — Save the map** while SLAM is still running:

```bash
ros2 service call /slam_toolbox/save_map slam_toolbox/srv/SaveMap "name: {data: 'tron_room'}"
```

This writes `tron_room.pgm` + `tron_room.yaml` into slam_toolbox's working directory (`/tmp`, per our launch file — see the quirk above).

**Step 3 — Install the map** into the package and rebuild so it gets installed:

```bash
mv /tmp/tron_room.* ~/qkrt-nav/src/sentry_localization/maps/
cd ~/qkrt-nav && colcon build --symlink-install
```

(Optional: open the `.pgm` in GIMP to clean up noise pixels, and paint a keepout mask copy — see [sentry_localization § Maps](sentry_localization#maps).)

**Step 4 — Relaunch on AMCL** with the saved map:

```bash
ros2 launch sentry_bringup real_robot.launch.py slam:=false map:=tron_room.yaml
```

**Step 5 — Let AMCL find itself** (next section), and only then start sending nav goals.

## Seeding and Converging AMCL

When AMCL starts, it has no idea where on the map the robot is. There are two ways to fix that:

### Case 1: Start pose is known (simulation)

Pass the pose at launch:

```bash
ros2 launch sentry_bringup simulated_robot.launch.py slam:=false \
    seed_initial_pose:=true initial_pose_x:=1.0 initial_pose_y:=2.0 initial_pose_yaw:=0.0
```

AMCL starts already converged at that pose and skips the global scatter entirely. **This must stay `false` on the real robot** — at competition the robot starts wherever it's placed, and a wrong seed is worse than no seed: AMCL would confidently track the wrong pose instead of searching for the right one.

### Case 2: Start pose is unknown (the real robot)

Our launch file handles the first half automatically: ~4 seconds after boot, `global_localization.launch.py` calls

```bash
ros2 service call /reinitialize_global_localization std_srvs/srv/Empty
```

which **scatters all 15,000 particles uniformly across the map's free space**. At this point AMCL knows the robot is "somewhere in the arena" and nothing more.

The second half is on you: **the filter only converges when it gets fresh evidence, and it only updates when the robot moves** (remember `update_min_d`/`update_min_a` — no motion, no particle re-weighting). So after launch:

1. **Rotate the turret.** Our lidars are mounted on the turret ([System Architecture § TF Tree](System-Architecture#tf-tree)), so sweeping the turret pans the sensors across the room and feeds AMCL fresh scan geometry from a stationary chassis — walls and corners come into view that were occluded before.
2. **Drive the robot around slowly** (teleop). Chassis motion is what actually triggers filter updates, and translating even half a meter changes the scan enough to kill huge swaths of wrong particles. A slow wiggle-forward-turn pattern works well; avoid fast spins (deskew quality drops, see README Known Bug #3).
3. **Watch the particle cloud in RViz** (add the `/particle_cloud` display). It starts as confetti covering the whole map, forms a few candidate clusters (symmetric arenas produce mirror-image hypotheses — keep moving until geometry breaks the tie), and finally collapses into one tight arrow-cluster on the robot. That's convergence.

**Do not send navigation goals until the cloud has converged** — Nav2 will happily plan from a wrong pose, and the first thing the robot does will be confidently wrong.

If AMCL gets lost mid-run (cloud re-expands, robot pose in RViz stops matching reality), you can re-trigger the scatter manually with the same `ros2 service call` above and repeat the turret-sweep + drive procedure.

---

Next up: [Costmaps and Obstacle Avoidance](Costmaps-and-Obstacle-Avoidance)
