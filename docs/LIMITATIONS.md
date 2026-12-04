# Limitations

This project is a servo-driver demonstration, not an arm controller.

## Not implemented

| Feature | Status |
|---|---|
| Inverse kinematics | **Absent** |
| Forward kinematics | **Absent** |
| Trajectory planning / interpolation | **Absent** (single-joint slew only) |
| Serial / RC / Bluetooth command input | **Absent** |
| Joint position feedback | **Absent** |
| Joint limits / soft limits | **Absent** |
| Emergency stop | **Absent** |
| Gripper control | **Absent** |
| Multi-joint coordinated motion | **Absent** |
| Homing switch support | **Absent** |

## Structural gaps

- No schematic, wiring diagram or power design.
- No CAD, URDF, link lengths or axis definitions.
- No simulation model.
- No documentation of which channel is which physical joint.
- No tests.

## Behavioural risks

- `alignment()` moves all six channels at boot with no interlock.
- The demo commands 0–180° on channel 6 with no mechanical limit.
- Servo supply and grounding are undocumented; a shared 5 V rail from the MCU board
  would be inadequate for six servos under load.
- Blocking `HAL_Delay()` calls mean the loop cannot respond to inputs, because there
  are none.

## What can honestly be claimed

That the firmware generates six 50 Hz servo PWM channels and executes a scripted
alignment and sweep. That is the whole verified scope.
