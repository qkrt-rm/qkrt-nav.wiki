# Path Execution

## Background Info

This section talks about the execution of the newly planned path. Mobile robots such as ours that operate in dynamic environments need a way to safely follow a calculated path while avoiding any new obstacles. For example, a pedestrian, other robot, or other new obstacle could change the environment and block the planned path, meaning a system needs to be in place to handle this. We call these **motion planners**.

## Motion Planners

### Output

This is a complex topic, so let's start with the output. Once a motion planner has performed its calculations, it outputs a simple velocity command on the topic `/cmd_vel`. Note that this is also the **final output** of our Nav2 system. For our purposes, we only send the x and y velocity commands, and rotation `[x y r]`, as the robot cannot move in the z direction (unless someone wants to find a way to make it jump). We then send this command out from the Jetson and into the main circuit board (MCB) via serial communication. The MCB handles the firmware and physical execution of these commands.

**Note: this feature here is the whole goal of our team — to send the velocity command autonomously instead of using a joystick.**

> **In our codebase:** this handoff is real, findable code. On the Jetson side, `NavSubscriber` inside `comm_hub.py` listens for the velocity command and immediately packs it into a DJI serial frame for the MCB. One extra wrinkle on the real robot: Nav2's commands are relative to the chassis, but our MCB expects them relative to the TURRET. So a small node called `cmd_vel_gimbal_rotator.py` sits in the middle and rotates the velocity vector by the current turret angle. The full flow is:
>
> `Nav2 → /cmd_vel → cmd_vel_gimbal_rotator → /cmd_vel_rotated → comm_hub → MCB`
>
> See [sentry_communication](sentry_communication) and [sentry_bringup § cmd_vel_gimbal_rotator](sentry_bringup#cmd_vel_gimbal_rotatorpy). The comment block at the top of the rotator file explains why it exists and the 2D rotation matrix it uses — it is genuinely a good read.

### The Execution Loop

Let's start with the **motion planning loop:** once a new velocity command has been sent, the robot localizes itself again. This causes a change in the positional data of the robot (TF transformation). The new position is compared with its desired position, which is indicated by the path that was calculated by the planner. The result of this comparison provides a measure of how much the robot's position deviates from the one on the specified path. Therefore, the task of the motion planning algorithm is to calculate a velocity command that minimizes this error, which would effectively bring the robot closer and closer to its desired position on the map.

During this process, the motion planner may also use some sensor data, such as the lidar scanner data on the `/scan` topic. By incorporating this information, it can prevent collision while still following the desired path. Also, the motion planning logic is executed repeatedly, up to hundreds of times per second, to compute a new output velocity command.

Therefore, the process is: `vel_cmd → (tf * /path) → (motion planner logic * /scan) → vel_cmd` (where `*` represents the comparison between two things).

Note that the output velocity command may not be perfectly accurate as wheels can slip, and error can still be present, thus we still use global localization algorithms and odometry calculations to calculate the new position. This cycle repeats until the robot reaches its destination.

In addition to the motion planning loop, a larger, slower outer loop exists. Let's call this the **path replanning loop:** when a new position is detected, a comparison is made with the goal destination. The result of this comparison is fed **back into the Nav2 path planning server**. A new path is then recalculated and is fed into the motion planner loop. This whole process can be seen below in Figure 8:

![Figure 8: Full path planning and execution loop](images/fig08-planning-execution-loop.png)

*Figure 8: Diagram of the full path planning and execution loop (borrowed — see [image credits](Home#image-credits))*

## Path Following: PID Loop

This will explain how **path following** actually works, and **how** a motion planner can calculate its velocity command. The classic process is called a PID loop, standing for proportional, integral, and derivative. For those who participated in robotics competitions before, this may be familiar.

Whether it's a physical line, or a path calculated by the planner, the process for following this path remains the same. This process is executed tens of times, repeatedly and continuously. In essence, for each iteration, the goal is to calculate the velocity commands that will send you to your next point along the path. These points are often spaced at very small intervals.

Here are the basics. For this description, assume that these steps apply to each wheel motor on the robot. Let's say you are following a curve. In any iteration, your next point will have a difference or change in x and y coordinates, and its rotation. You will need new desired wheel speeds for each of the motors to reach that point. Let's define the error *e(t)* as the difference between the current motor speed and desired motor speed, noting the dependence on time. Let's call our current velocity *y(t)*, and our desired velocity *r(t)*:

```math
e(t) = r(t) - y(t)
```

When we send a velocity command, let's say *u(t)*, we want to minimize this error in velocity. To do it, we use the PID process:

```math
u(t) = K_p \, e(t) + K_i \int e(\tau)\,d\tau + K_d \frac{de(t)}{dt}
```

The first term is the **P (proportional)** term. This term looks at the present error and produces a velocity command that is proportional to the magnitude of the error. In other words: higher current error, higher velocity command, and vice versa.

The second term is the **I (integral)** term. This term looks at the sum of the past errors and produces a velocity command that's proportional to the magnitude of accumulated error. An example of this is the robot drifting off the line.

The third term is the **D (derivative)** term. This term looks into the future error by analyzing the rate of change of the error and produces a velocity command that's proportional to how fast the error is changing. For example, if the wheel speed is decreasing slowly, this term corrects the error in wheel speed slightly. If a wheel slips and the motor speed is changing very quickly, this term corrects the error greatly.

The three coefficients K<sub>p</sub>, K<sub>i</sub>, and K<sub>d</sub> control the weights of each of these terms, and can be customized for different systems in a process called PID tuning.

## PID Tuning

Although we probably won't do this, the goal is to minimize oscillations of your robot or system. This may also be helpful for MREN103 students in their line following robot projects. Always start with K<sub>p</sub>. Ideally, you want to tune K<sub>p</sub> so your robot initially slightly overshoots your path, and then stabilizes. Then, move to K<sub>i</sub>. Tune it so your robot still initially slightly overshoots your path, but then hugs the line. Finally, move to K<sub>d</sub>. Tune it so that you see no more oscillations and your robot should hug the line very quickly.

## Path Following: Execution

For the robot to actually execute and follow the path calculated by the planner, we need the following:

- Path given by the Nav2 path planner
- Motion controller
  - Velocity command given by a PID loop (correctly tuned), or another approach that is not PID
- Correctly matched coordinate frames (read the entire [Localization](Localization) page up to and including *Theory of Transformation Between Frames*)
  - The planner uses the `map` frame, but the robot's new position TF frame is given relative to `odom`
  - The robot's position must be mapped such that its position is relative to `map`, not `odom`

Once all these are running, the optimal path is continuously calculated and the controller iteratively follows the path.

> **In our codebase:** confession — we do not actually run a PID loop. Our custom controller computes the velocity command directly from geometry. The closest thing to a P-term is "approach velocity scaling": inside `approach_velocity_scaling_dist` of the goal, speed scales down linearly with the remaining distance, like a proportional controller for stopping smoothly. See [omni_pursuit_controller](omni_pursuit_controller).
>
> The "correctly matched coordinate frames" bullet above, however, is VERY real. Our controller had a bug where the robot's pose (in the `odom` frame) was compared directly against the path (in the `map` frame), and every time `map→odom` drifted, the commanded direction flipped and the robot jittered back and forth. The fix (transforming the pose into the plan's frame first) is documented in a big comment in `omni_pursuit_controller.cpp`. Read it and learn from our pain.

## DWB Motion Planner

Another motion planning strategy is to use the DWA (dynamic window approach), or DWB approach. DWB is a fancier version of DWA. The approach works as follows:

1. You need to know your robot's drive mode (differential, Ackermann, omni-drive, etc). For our robot, we use omni-drive as we can move in all 4 cardinal directions at any moment.
2. Hundreds of velocity commands are pseudo-randomly generated. A set of equations from the previous steps converts each command into the robot's predicted path or trajectory.
3. The DWA algorithm selects the best possible velocity command based on the best possible trajectory that was determined.
   1. A cost is assigned to each trajectory, and the trajectory with the best cost is selected. It is calculated via a **weighted sum** of different criteria, and either the highest or lowest cost trajectory is selected.
   2. For our purposes, assume the lowest cost is ideal. Examples of criteria include: distance to obstacles (higher cost when hitting an obstacle), distance from planned path (higher cost with further deviation), and velocity (commands that move the robot backwards may be penalized).

The DWA algorithm is flexible in the sense that you can create various criteria and weigh them differently. The equation for calculating cost typically follows the weighted sum structure:

```math
Cost = (weight_1 \cdot criteria_1) + (weight_2 \cdot criteria_2) + \ldots
```

Another advantage is its ability to be dynamic and adapt to changing environments. If a new obstacle (person, robot, etc) appears unexpectedly, the algorithm will select a path that sticks to the plan as best as possible, while avoiding the new obstacle. A diagram of this algorithm can be seen below in Figure 9:

![Figure 9: DWA algorithm](images/fig09-dwa-algorithm.png)

*Figure 9: Visual depiction of the DWA algorithm (borrowed — see [image credits](Home#image-credits))*

Nav2 has a DWB controller plugin, so nobody needs to write this by hand — you only need to tune the plugin. Plugin tuning can be found in the official Nav2 documentation.

> **In our codebase — plot twist, we don't use DWB:** history lesson — DWB was the plan when this guide was written, but we ended up writing our own controller instead: the **OmniPursuitController**, a holonomic "pure pursuit" controller. How it works, in one breath: find the closest point on the path, look 0.5 m further ahead along it, and drive straight toward that point at a fixed speed, slowing down near the goal. Because we are omni-drive, it never rotates the chassis — `angular.z` is always 0, and the turret aims independently. No sampling hundreds of trajectories like DWA; just chase a point that keeps sliding along the path. Full details and tuning knobs: [omni_pursuit_controller](omni_pursuit_controller). Please note that this controller is subject to change in the future.

---

Next up: [Localization](Localization)
