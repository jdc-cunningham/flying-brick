# flying-brick

A handheld "brick" (Pico W, VL53L5CX 8x8 ToF sensor, IMU and battery) that streams its data over a websocket to a Three.js viewer.

## Goal

Get better with IMUs (orientation) and the ToF sensor by seeing them work in real time. Accuracy isn't the point.

Out of scope: position or trajectory tracking (IMU double integration drifts within seconds), VIO and optical flow.

## Plan

1. **Brick rotation:** MPU6050 fused on the Pico (Madgwick or Mahony) into a quaternion. In Three.js, the brick model rotates to match the real brick.
2. **Live mesh:** the 8x8 ToF grid as a mesh that is a child of the brick, so it rotates with it and deforms in real time as the brick moves over things on a table.
3. **Floor plane:** use the IMU's gravity direction to rotate the points so that "down" is known, then treat the lowest roughly flat cluster as the floor and draw it.
4. **Extra:** raw accelerometer and gyro readouts or a gravity arrow next to the 3D view, to build intuition about what the filter is doing.

## Hardware notes

- ToF on I2C0 at 1 MHz, IMU on I2C1 at 400 kHz (the MPU6050 is only rated to 400 kHz)
- asyncio on one core instead of `_thread` (`_thread` together with Wi-Fi is flaky on the Pico W)
- Binary websocket packets: 64 × uint16 distances, a quaternion and a timestamp
- 8x8 ranging up to 15 Hz; field of view 45° × 45°, so each zone is 5.625°

## Related

- roomie-bot: earlier Pico W robot with working ToF, websocket and Three.js code to reuse
