# STM32 six-servo robotic arm

> **Publication status: staged. Honest scope required.**
> This is a working six-channel hobby-servo driver demonstration on an STM32L053.
> It has **no inverse kinematics, no trajectory planner, no serial/RC input and no
> joint feedback**. It performs a fixed startup alignment and then sweeps one joint
> back and forth.

## What the code actually does

Read from `firmware/Core/Src/main.c`:

1. Initialises TIM2 (4 channels) and TIM21 (2 channels) for 50 Hz servo PWM.
2. Starts all six PWM channels.
3. Calls `alignment()`, which moves the six joints to fixed angles in sequence with
   50 ms between moves.
4. Ramps servo 2 from 60° to 90° in 1° steps at 40 ms per step, then moves servo 2 to
   90° and servo 6 to 180°.
5. Enters an infinite loop that sweeps servo 1 between 45° and 120° using a
   distance-dependent step (10°, 5° or 1°) with a 100 ms delay. Nothing else runs.

There is no command interface and no feedback path, so the arm cannot be controlled
externally and cannot know where it actually is.

## Hardware

| Item | Value |
|---|---|
| MCU | STM32L053R8T6TR, LQFP64 (Cortex-M0+) |
| Servo outputs | 6 channels, 50 Hz |
| TIM2 CH1–CH4 | `PA0`, `PA1`, `PB10`, `PB11` |
| TIM21 CH1–CH2 | `PB13`, `PB14` |
| Pulse mapping | `500 + 2000 × angle / 180` µs (0–180°) |
| Timer setting | prescaler 31, period 19999 (50 Hz at 32 MHz) |
| Toolchain | STM32CubeIDE, STM32Cube FW_L0 V1.12.3, GNU Arm, ST-LINK |

Details are in [docs/HARDWARE.md](docs/HARDWARE.md) and
[docs/SERVO-MAP.md](docs/SERVO-MAP.md).

## Repository layout

```
.
├─ firmware/
│  ├─ .project, .cproject, .mxproject
│  ├─ Core/{Inc,Src,Startup}/
│  ├─ Drivers/                 CMSIS + STM32L0xx HAL
│  ├─ Robotic_Arm_Testing.ioc
│  └─ STM32L053R8TX_FLASH.ld
├─ docs/
│  ├─ HARDWARE.md
│  ├─ SERVO-MAP.md
│  ├─ LIMITATIONS.md
│  └─ PROJECT-FILES.md
└─ media/
   ├─ photos/                  five build photographs
   └─ videos/                  empty
```

## Opening and building

`firmware/` contains the Eclipse/CubeIDE project descriptor and the CubeMX
configuration. Import `firmware/` as an existing project in STM32CubeIDE and build for
STM32L053R8Tx. See [docs/PROJECT-FILES.md](docs/PROJECT-FILES.md) for a note on how
the descriptor filenames were restored during staging.

## Safety

- `alignment()` runs **unconditionally at boot** and moves all six joints. Power the
  arm with the mechanism clear and the servos unloaded first.
- There are no software joint limits. The demo can command 0–180° on every channel;
  the mechanical linkage may not tolerate that range.
- Servos are driven directly from the MCU pins. Check the servo current budget and
  supply decoupling; do not power six servos from the MCU regulator.
- There is no emergency stop. Use a physical switch on the servo supply.

## Missing information

- No IK, trajectory generation, communication protocol, feedback or joint limits.
- No CAD/URDF/kinematic model or simulation.
- No schematic or wiring diagram; pin mapping exists only in code and the `.ioc`.
- No explanation of the intended arm geometry (link lengths, joint axes, gripper).

## Licence

No licence has been granted. This repository is published for viewing and reference
only; no permission is granted to reuse, modify or redistribute its contents. All
rights remain with the author.
