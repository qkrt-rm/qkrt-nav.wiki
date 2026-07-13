# Future Ideas for 26/27 Team

After going to competition, here are some notes and ideas that were gathered to be discussed and implemented over the next year.

## General Notes
* Majority of teams didn't have working sentries
* The good sentries use lidar-based localization. Camera-based april tag localization performs significantly more poorly
* We need an imu on our chassis to properly track our base rotation
* The URDF needs a rework with turret_link as the base_link - should hopefully fix lag issue between cmd_gimbal_vel_rotator.py and the actual current orientation of the turret
  * Assuming the old infantry is the new sentry, a new urdf will have to be build from the ground-up
  * odom parameters in comm_hub will have to be re-tuned and gazebo simulation will have to be re-verified
* Integration with aim and cv needs to happen earlier
* AMCL needs to be further tested and tuned
* Code base cleanup is necessary. This means cleaning up comm_hub.py by publishing parameters to their own topics (except odom maybe), eliminating dead code and dead parameters around the code base, and cleaning up structure and organization. Likely will be done by team lead or Noah
* Deep dive into lidar deskewing code, see if it can be improved or if there are alternatives available
* It's probably best to split up people into two teams, Nav and Localization

## Ideas for Localization
* Buy an expensive and fancy 3D lidar, mount it upside down. See Virginia Tech's 2026 Sentry
  * ask mech team really nicely to build us a mechanism to raise and lower our upside-down mounted 3D lidar in order to pass height limits
  * figure out how to convert 3D lidar scans to 2d for NAV2
* Better lidar deskewing, although not sure how it would work with a 3D lidar
* Seriously tune slam and amcl
* **Important**: for those with more experience, integrate the sentry_vision package into our localization stack
  * Sentry_vision was created by Hamza (team member last year)
  * It detects april tags and determines our position based on bounding box size and orientation (not great, depth camera would be better)
  * the EKF needs to be edited to fuse in camera data

## Ideas for Nav
* Make our controller better and follow our path properly
* Better tune planner and controller server parameters to navigate through and around walls in real life, not just in sim
* Implement recovery behavior in our behavior tree
* **New and Most Important**: new custom logic script for goal-setting.
  * Our previous version looks at our current robot health and navigates to the center if high, else back to home base
  * Implement a new custom goal setter for custom movement behavior, more on that below

# The Autonav Vision
Based on watching other teams, here is the list of goals for this team (arbitrary right now). In my mind, each level up requires a significant amount of work and testing, and this is for the next few years, not just this year. Note, these can be done out of order

1. Get Autonav working in general (Done) ✅ 
2. Get Autonav working reliably (almost done) ✅?
    * Navigates to center with high robot health, retreats back to base on low battery health
3. Implement strafing (moving side to side)
    * Navigates to center, moves left and right to avoid bullets, or moves in a custom pattern around the center (X shape, circle, etc)
4. Implement complex movement decisions. Fuse more data than just robot health, such as enemy robot health, bullets remaining? overheat status, etc.
    * Sentry navigates to center and back based on more complex data, and performs better than just waiting for health to decrease. Sentry can easily switch between guarding the center, retreating, and attacking other robots
5. Get Autonav working on ramps (should be easier with a 3D lidar)
    * Sentry can navigate over ramps easily and doesn't get stuck or fall over
6. Implement **Shadow Mode**: Sentry identifies a robot on the field and maintains a fixed distance from it (e.g. 1 metre)
    * Navigates to center, identifies robot, follows it while Aim team shoots at it
7. Implement **Smart Shadow Mode/Chase mode**: Sentry intelligently strafes while shadowing another robot
    * Sentry can dynamically avoid shots from other robots while chasing them
8. Implement strategic positioning. Given the position and health of our own robots, the other robots, it can decide the best mode to be in and the best position to be on the map for maximum offense or defense
    * Sentry can analyze the positions of our robots, other robots, their battery health, the walls and ramps of the arena, run calculations, and choose the most favorable outcome. Examples include, retreating, guarding the center, guarding our own robot that is low on health, shadowing the robot with the highest health, chasing the robot with the lowest health, etc. 
    * ML/RL is probably the right approach 
9. **Full autonomous navigation on all 3 robots**: The ultimate goal of Autonav. A decentralized navigation system that's so heavily optimized that it beats having 2 human drivers. If we ever get here, good luck.





