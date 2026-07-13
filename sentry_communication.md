# sentry_communication

The serial bridge that talks to the MCB (the robot's main circuit board, running DJI firmware).

```
sentry_communication/
└── sentry_communication/
    ├── comm_hub.py             # MCB↔ROS bridge — also computes and publishes /joint_states
    ├── mcb_message.py          # (legacy helper, unused)
    └── communication/
        ├── Message.py          # DJI frame builder (NavMessage, RobotPositionMessage)
        ├── Receive.py          # DJI frame parser / CRC checker
        ├── Serial.py           # pyserial wrapper
        └── CRC.py              # CRC-8 / CRC-16 implementations
```

## comm_hub.py

The hardware bridge between the Jetson and the MCB. It opens a single UART connection at `/dev/ttyTHS1` at startup.

**Two ROS 2 nodes run inside a `MultiThreadedExecutor`:**

- **`NavSubscriber`** — listens on `/cmd_vel_rotated` and immediately serializes a `NavMessage` and writes it to the MCB. (This is the last ROS hop of the whole Nav2 pipeline — see [Path Execution § Output](Path-Execution#output).)

- **`OdomPublisher`** — runs a background thread that reads incoming DJI serial frames. On a valid 68-byte odom frame it unpacks 17 floats (`ODOM_LABELS`):
  - Indices 0–3: wheel shaft speeds → mecanum kinematics → publishes `/odom`
  - Indices 4–7: turret yaw/pitch position and velocity
  - Indices 8–16: IMU linear acceleration, gyro, and euler angles → publishes `/imu`

### Joint states (merged from turret_joint_state_publisher)

`comm_hub` now also computes and publishes `/joint_states` directly, instead of shipping that data to a separate node. This was done so that all the MCB data (odom, IMU, turret encoder) is available in the same place when computing joint angles — no more passing data between nodes via topics just to combine it.

The gimbal joint angle is integrated each frame:

```
turret_pos += dt * (gyro_z - omega)
```

`gyro_z` is the turret's absolute angular velocity from the IMU. `omega` is the chassis angular velocity computed from wheel odometry. Their difference is how fast the turret is rotating relative to the chassis. **See the [README's VERIFY THESE SIGNS section](https://github.com/qkrt-rm/qkrt-nav#verify-these-signs-on-real-hardware) before running on hardware** — several sign conventions in this file are marked `# VERIFY SIGNS IRL` and haven't been confirmed on the physical robot.

### Key constants

- `WHEEL_RADIUS = 0.038 m`
- `GEAR_RATIO = 9.75` (empirically calibrated — nominal is 19:1 but measured as ~9.75)
- `WHEEL_BASE_X = WHEEL_BASE_Y = 0.2475 m`
- `IMU_BIAS = 0` — if the turret drifts, average `/imu` angular_velocity.z while stationary and set this (README Known Bug #9)

## The DJI frame protocol (communication/)

Frames start with a `0xA5` header and are validated with CRC-8 (header) and CRC-16 (full frame). `Message.py` builds outgoing frames, `Receive.py` parses and CRC-checks incoming ones, `Serial.py` wraps pyserial, and `CRC.py` holds the checksum implementations. The MCB firmware branch this pairs with is `feat/auto_nav_comms_working`.

## As a boilerplate example

This package is also the reference example for ROS2 Python boilerplate (see [ROS2 Basics § Boilerplate](ROS2-Basics#ros2-boilerplate-dependencies-entry-points-cmake-python-config)). Its `setup.py` declares the entry point exactly in the standard format:

```python
'comm_hub = sentry_communication.comm_hub:main'
```

which is why `ros2 run sentry_communication comm_hub` works. Inside `comm_hub.py` you can also see real publishers and subscribers:

```python
self.odom_publisher_ = self.create_publisher(Odometry, 'odom', 10)
self.create_subscription(Twist, 'cmd_vel', self.listener_callback, 10)
```

## Known warts

- `mcb_message.py` is legacy and not imported anywhere — it should be deleted or consolidated with `communication/Message.py` (tracked in the README TODO list)
- If the MCB reboots or UART disconnects, `comm_hub` crashes — it should catch `SerialException` and attempt reconnection (also in the TODO list)
