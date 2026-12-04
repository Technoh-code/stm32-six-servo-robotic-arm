# Hardware

Source of truth: `firmware/Core/Src/main.c`, `firmware/Core/Inc/main.h` and
`firmware/Robotic_Arm_Testing.ioc`. This describes the configuration in code, not a
schematic.

## MCU and toolchain

| Item | Value |
|---|---|
| Part | STM32L053R8T6TR |
| Package | LQFP64 |
| Core | Arm Cortex-M0+ |
| Firmware package | STM32Cube FW_L0 V1.12.3 |
| IDE | STM32CubeIDE |
| Linker script | `STM32L053R8TX_FLASH.ld` |

## Pin map

| Joint channel | Timer | Pin |
|---|---|---|
| 1 | TIM2_CH1 | `PA0` |
| 2 | TIM2_CH2 | `PA1` |
| 3 | TIM2_CH3 | `PB10` |
| 4 | TIM2_CH4 | `PB11` |
| 5 | TIM21_CH1 | `PB13` |
| 6 | TIM21_CH2 | `PB14` |

## PWM

| Setting | Value |
|---|---|
| Frequency | 50 Hz |
| Prescaler | `32 - 1` |
| Period | `19999` |
| Pulse for angle `a` | `2000 * a / 180 + 500` (µs/counts) |

Both timers use the same prescaler and period. The compare value is written directly
to `TIM2->CCR1..4` and `TIM21->CCR1..2`.

## Power and wiring

Not documented in the archive. The code assumes six standard hobby servos with a
0–180° command range and a shared signal reference. Servo power, regulator sizing,
ground topology and any level shifting are unknown and must be confirmed by the
author before this is presented as a complete design.
