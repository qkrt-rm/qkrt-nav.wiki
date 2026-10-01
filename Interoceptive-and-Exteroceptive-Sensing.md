# Interoceptive and Exteroceptive Sensing

## Background

Before a robot can figure out where it is (see [Localization](Localization)), it needs to sense things. Every sensor on a mobile robot falls into one of two buckets:

- **Interoceptive sensors** measure the robot's **own** state. How fast are my wheels spinning? How fast am I turning? Am I speeding up? These sensors don't care what the world around the robot looks like. Wheel encoders and the IMU are interoceptive.
- **Exteroceptive sensors** measure the **outside world**. How far away is that wall? What does the scene in front of me look like? Lidar and cameras are exteroceptive.

(You will also see "proprioceptive" used instead of "interoceptive" in a lot of textbooks. They mean the same thing.)

A good way to think about it: close your eyes and walk across a room. You still have a rough idea of where you are, because you can feel your legs moving and you can feel yourself turning. That is interoceptive sensing. But after 20 steps you will probably be off by a foot or two, and you'll walk into a chair. Open your eyes, and you instantly know exactly where you are, because you can see the walls. That is exteroceptive sensing.

Robots work the exact same way, and both kinds of sensing have strengths and weaknesses. Most of this page is about the interoceptive side (odometry and the IMU), since that is what `comm_hub.py` produces. The whole point of this page is to set you up for Kalman filters, which is how we combine all of these sensors into one good estimate.

## Interoceptive Sensing: Odometry

### What is odometry?

Odometry comes from the Greek words for "route" and "measure". You already know one: the odometer in a car. It counts how many times the wheels have turned and converts that into miles driven. Robot odometry is the same idea, except we also want to know **which direction** we went, not just how far.

The technique of figuring out where you are by adding up all your movements from a known starting point is called **dead reckoning**. Sailors used it for centuries before GPS: "we started at port, we've been sailing north at 5 knots for 3 hours, so we're 15 nautical miles north of port." No looking at landmarks, just math on your own motion.

### Step 1: From wheel rotation to distance

Each wheel has an **encoder** attached to its motor. An encoder is a sensor that measures how much a shaft has rotated (or how fast it is rotating). On our robot, the motors and their encoders are read by the MCB, which sends the wheel speeds to the Jetson in **radians per second** (rad/s).

If you remember one thing from geometry, make it this: when a circle rolls without slipping, the distance it travels equals the angle it turned (in radians) times its radius.

```math
\text{distance} = \text{angle} \times r
```

So a wheel with a 4 cm radius that turns one full revolution (2π radians) rolls forward 2π × 0.04 ≈ 0.25 m. Same idea for speeds: a wheel spinning at ω rad/s moves the ground under it at a speed of

```math
v = \omega \times r
```

This is why the wheel radius shows up in every odometry formula. If your wheel radius is wrong by 5%, every single distance your odometry reports is wrong by 5%.

One gotcha: depending on the motor, the encoder might measure the **motor** shaft, not the **wheel** shaft. If there is a gearbox in between, you have to divide by the gear ratio to get the wheel's speed. Getting this wrong is one of the most common odometry bugs. The classic symptom is "I pushed the robot 1 m and odometry says it went 0.5 m" (or 2 m). If you ever see that, check the gear ratio and wheel radius first.

### Step 2: From speed to position (integration)

The MCB gives us **speed**, but we want **position**. If you're driving at 2 m/s for 3 seconds, you went 6 m. That's just speed × time.

The problem is that the speed changes constantly. The fix is to chop time into tiny slices (we call the size of one slice `dt`, short for "delta time", or "change in time"), and assume the speed is constant during each tiny slice. Then just add up all the little distances:

```python
position = 0.0
dt = 0.01  # 10 ms between readings

for speed in wheel_speeds:     # speeds coming in from the MCB
    position += speed * dt     # distance moved during this tiny slice
```

That's it. That `+=` line is the whole idea. Adding up lots of tiny pieces like this is called **integration**, and you will hear that word constantly in robotics. Whenever someone says "we integrate the velocity", they mean this loop.

In real code, `dt` is not a fixed number. Messages don't arrive perfectly on time, so we measure the actual time since the last message:

```python
current_time = time.time()
dt = current_time - last_time
last_time = current_time
```

### Step 3: Going 2D, and why heading matters

A robot doesn't drive on a straight line, it drives on a floor. So instead of one number for position, we track three:

- **x**: position along the world's x axis (meters)
- **y**: position along the world's y axis (meters)
- **θ** (theta): heading, which direction the robot is facing (radians)

Together `(x, y, θ)` is called the robot's **pose**. Same pose from the [Localization](Localization) page.

Here's the tricky part. When the robot says "I moved forward 1 m", that's forward from the **robot's** point of view. Where that ends up in the **world** depends on which way the robot is facing:

- facing θ = 0 (along world +x): forward 1 m means x increases by 1
- facing θ = 90° (along world +y): forward 1 m means y increases by 1
- facing θ = 45°: forward 1 m means x and y both increase by about 0.707

That last one is where cos and sin come in. For a robot that can only drive forward and turn (like a car), the update loop becomes:

```python
x += v * math.cos(theta) * dt
y += v * math.sin(theta) * dt
theta += omega * dt
```

Here `v` is the forward speed and `omega` (ω) is how fast the robot is turning, in rad/s. Notice that θ is integrated the exact same way position was in Step 2.

Plug in the examples above and check it yourself. θ = 0 gives cos = 1, sin = 0, so only x changes. θ = 90° gives cos = 0, sin = 1, so only y changes. Good.

### Robot frame vs world frame

It helps a lot to name these two points of view:

- **Robot frame** (`base_link` in ROS): x points out the front of the robot, y points out the left side, z points up. This frame moves and rotates with the robot.
- **World frame** (`odom` in ROS): fixed to the spot where the robot started. It never moves.

Wheel speeds tell us velocity in the **robot frame**. We want position in the **world frame**. The cos/sin math above is just converting between the two. If this sounds familiar, it's because it's literally the rotation matrix from [Localization § Rotation only](Localization#step-2-rotation-only). Same math, used for a different job.

The velocities in the robot frame have their own name in ROS: a **twist**. A twist for our robot is `(vx, vy, ω)`: forward speed, sideways speed, and turning speed.

### Why odometry drifts

Odometry is great because it's fast, smooth, and always available. But it has one huge problem: **every error adds up, forever**. Each loop adds `speed * dt` to the position. If `speed` is a little bit wrong, the position gets a little bit more wrong every loop, and nothing ever pulls it back.

Where do the errors come from?

- **Wheel slip.** The formula assumes the wheel rolls without slipping. Hard acceleration, carpet, ramps, bumps, getting pushed by another robot... all of these make the wheel spin without the robot actually moving the same amount.
- **Wrong wheel radius or gear ratio.** As mentioned above, a 5% error here is a 5% error on every distance.
- **Timing jitter.** If `dt` is measured badly, the distance per slice is wrong.

Heading errors are the worst kind, because they poison everything after them. Say your heading is off by just 1°. After driving 10 m, how far sideways are you from where you think you are?

```math
10 \times \sin(1°) \approx 0.17 \text{ m}
```

17 cm, from a 1° error. And heading errors keep growing too. This is exactly why the `odom` frame exists separately from the `map` frame (see [Localization § Standard Robotics Reference Frame](Localization#standard-robotics-reference-frame)): odometry is smooth but drifts, so something else has to correct it.

## Omnidirectional Odometry: Mecanum Drive

### Holonomic vs non-holonomic

A car can't drive sideways. To get into a parallel parking spot, it has to do the back-and-forth dance. Robots like that (cars, and most two-wheeled robots called "differential drive" robots) are **non-holonomic**: they can't move in every direction directly.

Our sentry uses **mecanum wheels**, which can drive forward, sideways, diagonally, and rotate, all at the same time. Robots that can move in any direction from a standstill are called **holonomic** or **omnidirectional**. This is a huge deal in ARC Robotics, since you can dodge sideways while the turret keeps aiming at an enemy.

See what it looks like on the robot below:
![Figure 20: Mecanum wheel](images/mecanum_wheel.jpeg)


### How a mecanum wheel works

A mecanum wheel is a wheel with a bunch of small rollers around its edge, each one mounted at a 45° angle. Because the rollers can spin freely, the wheel can't push along its own direction like a normal wheel. Instead, each wheel pushes the robot **diagonally**.

The wheels are arranged so the diagonals mirror each other. If you look at the robot from above, the rollers on the four wheels form an X (or an O, depending on how they're mounted). **On our robot, they all point in the same direction which allows us to switch between holonomic and non-holonimic movement, primarily due to mechanical constraints and legacy code**. By choosing which wheels spin forward and which spin backward, the diagonal pushes either add up or cancel out:

| Motion | Front Left | Front Right | Back Left | Back Right |
|---|---|---|---|---|
| Forward | + | + | + | + |
| Strafe left | - | + | + | - |
| Rotate CCW (left) | - | + | - | + |

Look at the strafe row. The front left and back right wheels spin backward, the front right and back left spin forward. Their forward/backward pushes cancel out, and their sideways pushes add up, so the robot slides left. Pretty neat.

### Forward kinematics

**Kinematics** is the math of motion without worrying about forces. **Forward kinematics** answers: "given the speeds of all four wheels, how is the robot moving?" That's exactly what odometry needs.

For a mecanum robot, with wheel radius $r$, and $l_x$, $l_y$ being the distances from the robot's center to the wheels along x and y:

```math
v_x = \frac{r}{4}\left(\omega_{FL} + \omega_{FR} + \omega_{BL} + \omega_{BR}\right)
```

```math
v_y = \frac{r}{4}\left(-\omega_{FL} + \omega_{FR} + \omega_{BL} - \omega_{BR}\right)
```

```math
\omega = \frac{r}{4(l_x + l_y)}\left(-\omega_{FL} + \omega_{FR} - \omega_{BL} + \omega_{BR}\right)
```

Don't panic at the equations, compare the signs to the table above. The $v_x$ formula has all plus signs, just like the "forward" row. The $v_y$ formula has the exact sign pattern of the "strafe left" row. The $\omega$ formula has the exact sign pattern of the "rotate" row. Each formula is basically asking "how much of this wheel pattern is in the current wheel speeds?" The divide by 4 is an average over the four wheels.

**Worked example.** Wheel radius 0.04 m, all four wheels spinning at +10 rad/s:

- $v_x$ = 0.04/4 × (10 + 10 + 10 + 10) = 0.4 m/s
- $v_y$ = 0.04/4 × (-10 + 10 + 10 - 10) = 0
- $\omega$ = 0 (same idea, everything cancels)

The robot drives straight forward at 0.4 m/s. Now set FL = -10, FR = +10, BL = +10, BR = -10 (the strafe pattern). Run the math and you get $v_x$ = 0 and $v_y$ = 0.4 m/s. Straight left. Do the rotate pattern yourself as practice.

One warning: the exact signs depend on how the rollers are mounted (X vs O) and which direction each motor counts as "positive". The right side motors are usually mirrored, so the firmware might already flip their signs for you, or might not. If your odometry goes backward when you strafe, a sign is flipped somewhere. Test each motion one at a time.

### Updating the pose with sideways motion

Since our robot can also move sideways, the pose update from Step 3 needs one more term. We now have both $v_x$ and $v_y$ in the robot frame, and we rotate both into the world frame:

```python
x += (vx * math.cos(theta) - vy * math.sin(theta)) * dt
y += (vx * math.sin(theta) + vy * math.cos(theta)) * dt
theta += omega * dt
```

Again, this is the full 2D rotation matrix from [Localization § Rotation only](Localization#step-2-rotation-only), multiplied by `dt`. If `vy` is 0, it collapses back into the car version from Step 3.

Sanity check: robot facing θ = 90° (world +y), strafing left at 1 m/s. "Left" for a robot facing +y is world -x. Plug in: x += (0 × 0 - 1 × 1) × dt = -dt. y += (0 × 1 + 1 × 0) × dt = 0. Moving in -x. Correct.

### Mecanum's weakness: rotation

Mecanum wheels slip **a lot**, way more than normal wheels, because the rollers are always sliding a bit. This is especially bad when spinning in place. In practice, the $\omega$ you get from the wheel formula can be way off from how fast the robot is actually turning. And as we saw above, heading errors are the worst kind.

The common fix is to not trust the wheels for rotation at all, and get heading from a sensor that actually measures rotation directly: the gyroscope in the IMU. Which brings us to the next section.

> WILL BE OUTDATED: **In our codebase:** all of this lives in `comm_hub.py` in [sentry_communication](sentry_communication), inside the `OdomPublisher` node.
>
> - The MCB sends one frame containing a list of floats. The order is defined by `ODOM_LABELS` near the top of the file. The first four are the wheel speeds. **Note that the wheel order in `ODOM_LABELS` is not the same order as in the formulas above**, so always check the labels before touching the math.
> - `_publish_odometry()` is the function that does everything on this page. It measures `dt`, scales the wheel speeds by the gear ratio, computes `vx` and `vy` with the mecanum formulas, and integrates the pose with the cos/sin update above.
> - The wheel based `omega` formula is still in the file, but our robot gets its heading from the IMU gyro instead, for the reason in the previous section. Read the function to see exactly how. Because our IMU sits on the turret (not the chassis), the heading math also has to account for the turret's angle relative to the chassis.
> - `WHEEL_RADIUS`, `GEAR_RATIO`, and `WHEEL_BASE_X/Y` are constants at the top of the file. The gear ratio was calibrated by pushing the robot a known distance and comparing to what odometry reported. If odometry distances look wrong, re-do that test.
>
> To watch it live:
>
> ```bash
> ros2 topic echo /odom --field pose.pose.position
> ```
>
> Push the robot 1 m forward along a tape measure. x should go up by about 1. Then strafe it left 1 m and y should go up by about 1. If not, see the sign warning above.

### The Odometry message

ROS has a standard message for all of this: `nav_msgs/msg/Odometry`. Run `ros2 interface show nav_msgs/msg/Odometry` to see the full thing. The important parts:

| Field | What goes in it |
|---|---|
| `header.frame_id` | the world frame the pose is in, `odom` |
| `child_frame_id` | the frame that's moving, `base_link` |
| `pose.pose.position` | x, y (and z = 0 for us) |
| `pose.pose.orientation` | heading θ, stored as a quaternion |
| `twist.twist.linear` | $v_x$, $v_y$ in the robot frame |
| `twist.twist.angular.z` | $\omega$ |
| `pose.covariance` / `twist.covariance` | how much to trust each number (see below) |

**Quaternions:** ROS stores orientation as a quaternion, which is 4 numbers (x, y, z, w) instead of an angle. They avoid some nasty problems with angles in 3D. You don't need to understand the math. For a robot that only rotates around z (yaw), the conversion is just:

```python
orientation.z = math.sin(theta / 2.0)
orientation.w = math.cos(theta / 2.0)
# orientation.x and orientation.y stay 0
```

**Covariance:** this is a 6×6 grid of numbers flattened into a list of 36. It describes how uncertain each value is. The diagonal entries are the ones we care about right now: index 0 is x, index 7 is y, and index 35 is yaw (the pattern is `row * 6 + col`, so the diagonal for row 5 is 5 × 6 + 5 = 35). A small number means "I'm confident in this", a big number means "don't trust me much". On its own, odometry doesn't use these at all. They exist so that a filter downstream (the Kalman filter, next page) knows how much weight to give each sensor. Keep this in the back of your mind.

### Note on our Driving Frame of Reference
We use what we call **turret drive**. This means that the robot's "forward" direction is the direction that the turret points towards. In other words, you could hold the controller stick forward and turn the turret to have the robot change directions. 

We do this for a number of reasons:
1. When operating the robot in competition from the RoboMaster client, you're able to move the robot with WASD and the turret with your mouse. Turret drive mimics exactly how first-person shooter games are played, where moving forward is always relative to where you're looking.
2. The base is spinning REALLY fast, and using that as our frame of reference with slippery mechanum wheels is not the greatest idea.
3. There isn't a better way

The obvious question is how do we track the base rotation? We use the **encoder in our gimbal's yaw motor** to determine the angle between the base and the turret. We use a cracked DJI GM6020 motor with crazy good encoders to get a super accurate angle between chassis and turret. Now, we can translate velocity commands between our turret and chassis by doing some trigonometry.

## Interoceptive Sensing: The IMU

### What is an IMU?

IMU stands for **Inertial Measurement Unit**. "Inertial" because it measures motion using inertia (the tendency of mass to keep doing what it's doing), with no outside reference at all. An IMU is two sensors in one package:

- a **gyroscope**, which measures **angular velocity**: how fast you're rotating, in rad/s
- an **accelerometer**, which measures **linear acceleration**: how fast your speed is changing, in m/s²

Each one measures along 3 axes (x, y, z), so together that's 6 measurements. That's why you'll hear an IMU called a **6-axis IMU** or "6 DOF" (degrees of freedom):

| | x | y | z |
|---|---|---|---|
| Gyroscope | roll rate | pitch rate | yaw rate |
| Accelerometer | forward/back | left/right | up/down |

Some IMUs also add a 3-axis **magnetometer** (a compass), making it a **9-axis IMU**. Magnetometers are mostly useless on our robot since motors and metal frames mess up the magnetic field, so we won't talk about them much.

**Axis conventions:** ROS uses x forward, y left, z up (this is a ROS standard called REP 103). Rotation directions follow the **right hand rule**: point your right thumb along an axis, and your fingers curl in the positive rotation direction. Thumb pointing up (+z), your fingers curl counterclockwise when viewed from above. So turning left is positive yaw.

For a ground robot, the number we care about most is the **gyro z**: the yaw rate. That's the one that tells us how fast the robot is turning.

### Gyroscopes

There are a few ways to build something that senses rotation. They all exist in the real world, and they get smaller and cheaper as you go down the list.

**Spinning mass (mechanical gyroscope).** This is the original gyroscope, and probably what you picture when you hear the word. A heavy wheel spinning really fast resists having its axis tilted. That's conservation of angular momentum, the same reason a spinning top doesn't fall over and a moving bicycle is easier to balance. Mount the spinning wheel in a set of rings (called **gimbals**) that let it pivot freely, and the wheel keeps pointing the same direction no matter how the outer frame turns. Measure the angle between the frame and the wheel's axis, and you know how the frame has rotated. Old airplanes, ships, and rockets used these for navigation. They work great, but they're big, heavy, power hungry, and have moving parts that wear out.

**Optical (ring laser and fiber optic gyroscopes).** Send two beams of light in opposite directions around a loop. If the loop is still, both beams take exactly the same time to get around. If the loop is rotating, one beam is "chasing" the end of the loop and the other is running toward it, so one takes slightly longer. This is called the **Sagnac effect**. Measuring that tiny difference tells you the rotation rate. These are extremely accurate and have no moving parts, which is why they're in commercial airplanes and submarines. They're also very expensive, so you won't find one on a student robot.

**MEMS (vibrating structure gyroscope).** MEMS stands for Micro-Electro-Mechanical Systems: tiny mechanical parts etched directly into a silicon chip, using the same process used to make computer chips. This is what's in your phone, your game controller, and our robot.

A MEMS gyro doesn't spin anything. Instead, it has a tiny mass that **vibrates** back and forth very fast. The trick is the **Coriolis effect**. Picture yourself on a spinning merry-go-round, throwing a ball straight out toward the edge. From your point of view, the ball curves sideways, even though you threw it straight. Anything moving inside a rotating frame gets pushed sideways like this.

Same thing inside the chip: when the chip rotates, the vibrating mass gets pushed sideways, perpendicular to its vibration. The faster the rotation, the bigger the sideways push. Tiny electrodes next to the mass measure how much it moved sideways (by measuring changes in capacitance), and that becomes the rotation rate.

MEMS gyros are cheap, tiny, and use almost no power. The downside: they're noisy, and they have **bias**, which we'll get to in a bit.

### Accelerometers

**Spring-mass.** The simplest accelerometer you could build: a weight (called the **proof mass**) hanging on a spring inside a box. Speed the box up and the mass lags behind, stretching the spring. Two equations you might remember from physics:

```math
F = ma \quad \text{(Newton's 2nd law)} \qquad F = kx \quad \text{(Hooke's law, spring with stiffness } k\text{)}
```

Set them equal and solve for acceleration:

```math
a = \frac{kx}{m}
```

So if you know the mass and the spring stiffness, measuring how far the spring stretched ($x$) gives you the acceleration. For example, a 10 gram mass on a spring with k = 10 N/m that stretches 1 cm: a = (10 × 0.01) / 0.01 = 10 m/s². You can feel this one yourself. When an elevator starts going up, you feel heavier, because your legs are the spring and your body is the proof mass.

**Piezoelectric.** Some crystals produce a small voltage when you squeeze them (that's the piezoelectric effect). Put a mass on top of a crystal, and acceleration squeezes the crystal, producing a voltage. These are great at measuring fast vibrations (engines, machinery, impact testing), but they can't measure steady acceleration, because the voltage fades away if the squeeze stays constant. Not useful for us.

**MEMS.** The same spring-mass idea, but shrunk down onto a silicon chip. The proof mass is a tiny piece of silicon held by thin silicon "springs", with comb shaped fingers sticking out of it. The fingers sit between fixed fingers on the chip. When the mass moves, the gap between fingers changes, which changes the capacitance, which the chip measures. One of these per axis gives you a 3-axis accelerometer. Again, this is what's in your phone and our robot.

### The gravity gotcha

Here's something that confuses everyone the first time. Put an accelerometer flat on a table, not moving at all. What does the z axis read?

Not 0. It reads about **+9.81 m/s²**.

Think back to the spring-mass. Sitting on the table, gravity pulls the proof mass down and stretches the spring, exactly the same as if the box were accelerating upward at 9.81 m/s². The accelerometer has no way of telling the difference between gravity and acceleration. (Fun fact: this is the same idea Einstein used for general relativity. In a closed elevator, you can't tell gravity from acceleration.) If you dropped the accelerometer, it would read 0 while falling.

This is both annoying and useful:

- **Annoying**, because if you want the robot's actual acceleration, you have to subtract gravity. And if the robot is tilted even slightly, part of gravity leaks into the x and y axes, and it looks like the robot is accelerating sideways.
- **Useful**, because when the robot is still, the accelerometer tells you exactly which way is down. That gives you roll and pitch (tilt) without any drift. This is how your phone knows to rotate the screen.

Gravity tells you nothing about yaw, though. Spinning around in a circle doesn't change which way is down. So yaw has to come from the gyro.

### Why you can't just integrate an IMU into a position

If odometry integrates speed into position, can't we integrate the accelerometer twice (acceleration → speed → position) and skip the wheels entirely? In theory yes. In practice, absolutely not.

Every MEMS sensor has a **bias**: a small, constant offset in its readings. A gyro sitting perfectly still might read 0.01 rad/s instead of 0. Seems tiny. Now integrate it once to get heading:

```math
0.01 \text{ rad/s} \times 60 \text{ s} = 0.6 \text{ rad} \approx 34°
```

After one minute of sitting still, the gyro thinks the robot has turned 34°. That's integrating **once**, and the error grows in a straight line with time.

Now the accelerometer. Say it has a bias of 0.01 m/s². Integrating twice gives the classic physics formula for distance under constant acceleration:

```math
\text{error} = \frac{1}{2} a t^2 = \frac{1}{2} \times 0.01 \times 60^2 = 18 \text{ m}
```

18 meters of error after one minute, from a robot that never moved. Because of the $t^2$, double integration explodes. This is why nobody uses a cheap accelerometer alone for position.

So what is the IMU actually good for? The gyro's **rate** (how fast am I turning right now) is very accurate over short time periods, and it doesn't care about wheel slip at all. That makes it great for heading, as long as something corrects the slow drift over time. Correcting slow drift with other sensors is, once again, the Kalman filter's job.

**Removing bias:** the simplest fix is to measure the bias and subtract it. Keep the robot completely still, record a bunch of gyro readings, and average them. Since the true rotation is 0, whatever average you get IS the bias. Subtract it from every reading after that. Bias changes with temperature and over time, so this isn't perfect, but it helps a lot.

### Orientation from an IMU

Many IMU boards (including the one on our MCB) don't just send raw gyro and accelerometer readings. They also run their own small filter onboard that combines the two into an **orientation**: roll, pitch, and yaw. Roll and pitch stay accurate because the accelerometer can see gravity. Yaw is just the integrated gyro, so it still drifts.

Roll, pitch, and yaw are called **Euler angles**. ROS wants quaternions, so they get converted (the full 3D version of the yaw-only conversion from the Odometry message section above).

**Reminder: Our IMU is mounted on the turret, not the chassis.** That means raw `/imu` contains the turret's motion. When the turret spins, the IMU spins, even if the chassis is still. [sentry_localization](sentry_localization) and [sentry_description § IMU](sentry_description#imu).

## Exteroceptive Sensing

Exteroceptive sensors look outward and measure the world: lidar, cameras, depth cameras, ultrasonic sensors, GPS, and so on. Our robot's main exteroceptive sensor is the **lidar**, which spins a laser around and measures the distance to everything around the robot.

The big advantage: **exteroceptive sensors don't drift**. Walls don't move. If the lidar sees a wall 2 m away, it's 2 m away (with some error), no matter how much the wheels slipped in the last 5 minutes. This is how SLAM and AMCL pull the robot's position back to the truth (see [Localization](Localization)).

The disadvantages:

- **Slower.** A lidar scan comes in at around 10 Hz, while wheel odometry and the IMU come in much faster.
- **Jumpy.** Each correction can move the estimate in a sudden jump.
- **Needs something to see.** A long featureless hallway looks the same at every point, and a lidar can't tell you where you are along it. That is why navigating through corridors with identical walls and geometry can be quite tough for us.
- **Needs a map** (or has to build one), and can get confused by things that aren't on the map.

## Cameras

A camera is the other big exteroceptive sensor. To a computer, an image is just a grid of numbers. Each square in the grid is a **pixel**, and each pixel stores how bright it is. A color image stores 3 numbers per pixel (red, green, and blue, usually 0 to 255 each). If you've used a list of lists in Python, you already know the shape:

```python
image[row][col]        # one pixel, e.g. [255, 0, 0] is pure red
len(image)             # height in pixels
len(image[0])          # width in pixels
```

A camera spits out a new image many times a second. That rate is called the **frame rate**, measured in frames per second (FPS).

The big limitation: **a single camera has no depth**. A small object close up and a big object far away can look exactly the same in an image. There are a few ways around this:

- **Stereo cameras:** two cameras side by side, just like your eyes. An object close to the cameras shows up in noticeably different spots in the two images, and an object far away shows up in nearly the same spot. That difference gives you distance.
- **Depth cameras:** cameras that also measure distance per pixel directly, usually by projecting an infrared pattern or timing light pulses.
- **Known size:** if you know how big something really is (like a marker you printed), how big it looks in the image tells you how far away it is.

For localization, cameras are usually used by finding **features**: distinct points in the image like corners and edges that are easy to find again in the next frame. Track how features move between frames and you get **visual odometry** (odometry from a camera instead of wheels). Recognize features or markers whose position on the map you already know and you get an absolute position, the same idea as the lidar matching against walls. Cameras are also what computer vision uses to recognize objects, which is how the vision side of the team handles auto aim.

> **Note:** we plan to implement vision based localization later this year. Once that happens, this section needs to be updated with how we actually use the cameras for localization and where that lives in our code.

## Putting It Together

No single sensor is good enough on its own:

| Sensor | Type | Good at | Bad at |
|---|---|---|---|
| Wheel odometry | Interoceptive | smooth, fast velocity ($v_x$, $v_y$) | slip, drifts forever, rotation on mecanum |
| Gyroscope | Interoceptive | fast, accurate turning rate | bias, heading drifts over time |
| Accelerometer | Interoceptive | which way is down (tilt) | position (double integration explodes) |
| Lidar | Exteroceptive | absolute position, no drift | slow, jumpy, needs features and a map |
| Camera | Exteroceptive | feature and shape detection, recognizing objects with computer vision | lighting changes, motion blur, no depth from a single camera, computationally expensive |

Notice how the strengths of one cover the weaknesses of another. The wheels are great at measuring how fast we're moving but bad at measuring rotation. The gyro is great at measuring rotation but drifts. The lidar doesn't drift but is slow and jumpy.

So the obvious question is: how do you combine all of these, in a way that trusts each sensor exactly as much as it deserves? That is what a **Kalman filter** does, and remember those covariance numbers we kept glossing over? They're how you tell the Kalman filter how much to trust each sensor.

---

Next up: Kalman Filters (coming soon)
