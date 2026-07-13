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

> **In our codebase:** three different systems publish these three arrows — `map → odom` comes from SLAM Toolbox or AMCL, `odom → base_link` comes from the EKF, and `base_link → everything else` comes from `robot_state_publisher` reading our URDF plus `/joint_states`. See [System Architecture § TF Tree](System-Architecture#tf-tree).

## Theory of Transformation Between Frames

This is more theory, as Nav2 does this by itself. This part is also linear algebra heavy and would take a long time to explain fully, so this is only an introduction.

Recall how TF transformations store transformation data between different frames. For example, a robotic arm may be `[0, 0, 200]` millimeters above its base, and we can apply that transformation to our current position to reach there. This is a matrix.

For a 2D navigating robot, we have a standard transformation matrix. Please look at Figure 10 below:

![Figure 10: Robot transformation matrices](images/fig10-transformation-matrices.png)

*Figure 10: Diagram of robot transformations, including translation matrix, rotation matrix, and combined transformation matrix (borrowed — see [image credits](Home#image-credits))*

The convention here is p – person, w – world. Also, for the letters on the left-hand side of the equation, the variable is read as "position of [bottom letter] with respect to [top letter]".

The first equation is the translation matrix, representing the 2D coordinates of the person with respect to the world. We add the x and y position of the robot with respect to the world, and then x and y of the person with respect to the robot.

The second equation is the rotation matrix. Given the angle of the robot with respect to the original frame, and the position of the person in that rotated coordinate frame, we can find the position of the person relative to the world with that sine and cosine matrix. Look up the derivation if you're curious.

The third equation is what we get when we combine the two previous equations, and the third row is inserted to make the matrix square (i.e. equal number of rows and columns).

Using this transformation matrix, we can apply transformations between `map`, `odom`, `base_link`, and even a person to obtain the transformation of any of the other frames. Figure 11 below has all the math, equations and diagrams:

![Figure 11: Transformations between frames](images/fig11-frame-transforms.png)

*Figure 11: Diagram and equations of obtaining transformations between different frames. The matrix "I" is the identity matrix. (borrowed — see [image credits](Home#image-credits))*

## AMCL Algorithm

AMCL (Adaptive Monte-Carlo Localization) works by keeping many possible guesses of where the robot could be and gradually narrowing them down using sensor data and odometry. Each time the robot moves, odometry is used to shift all of these guesses forward, predicting where the robot might now be, even though this motion is imperfect and can drift over time. The robot's sensor readings, usually from a laser scanner, are then compared to what the robot should see at each guessed position in the map. Guesses that match the map well are kept, while poor matches are thrown away and replaced with better ones. As this repeats, the guesses cluster around the robot's true position. Instead of changing the odometry itself, AMCL publishes a correction between the `map` and `odom` frames, so the robot can move smoothly locally while still staying aligned with the fixed global map.

This is the default localization algorithm used in Nav2.

> **In our codebase:** our AMCL parameters live in `src/sentry_localization/config/amcl.yaml`. Two highlights: `robot_model_type` is `nav2_amcl::OmniMotionModel` (because mecanum wheels move sideways, the default differential model would be lying to it), and the particle count ranges from 1,000 up to 15,000 — many guesses while lost, few once confident, exactly like the description above. AMCL only runs when we launch with `slam:=false`; otherwise SLAM Toolbox handles localization while building the map. See [sentry_localization](sentry_localization).

---

Next up: [Costmaps and Obstacle Avoidance](Costmaps-and-Obstacle-Avoidance)
