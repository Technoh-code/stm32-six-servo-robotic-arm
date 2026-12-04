# Servo map and motion profile

## Channel mapping

| API `motornum` | Physical channel | Pulse register |
|---|---|---|
| 1 | TIM2_CH1 / `PA0` | `TIM2->CCR1` |
| 2 | TIM2_CH2 / `PA1` | `TIM2->CCR2` |
| 3 | TIM2_CH3 / `PB10` | `TIM2->CCR3` |
| 4 | TIM2_CH4 / `PB11` | `TIM2->CCR4` |
| 5 | TIM21_CH1 / `PB13` | `TIM21->CCR1` |
| 6 | TIM21_CH2 / `PB14` | `TIM21->CCR2` |

The comment `Motor <n>` in this repository means the channel number above. It is not
known which physical joint of the arm each channel drives; the archive does not say.
That mapping must come from the author or from a photograph with the wiring visible.

## Startup alignment

`alignment()` sends, in order, with 50 ms between moves:

| Channel | Angle |
|---|---|
| 1 | 45° |
| 2 | 60° |
| 3 | 80° |
| 4 | 30° |
| 5 | 60° |
| 6 | 0° |

Immediately afterwards the demo ramps channel 2 from 60° to 90° in 1° steps
(40 ms per step), then commands channel 2 = 90° and channel 6 = 180°.

## Continuous sweep

The infinite loop moves channel 1:

- 45° → 120°,
- then 120° → 45°,
- repeating forever.

Step size is chosen from the remaining distance:

| Remaining distance | Step | Delay |
|---|---|---|
| ≥ 90° | 10° | 100 ms |
| ≥ 45° | 5° | 100 ms |
| otherwise | 1° | 100 ms |

This is a simple slew limiter, not a trajectory generator.

## Joint limits

None are enforced. The API accepts any angle and computes a pulse with
`2000*angle/180 + 500`; values outside 0–180° produce pulses outside the nominal
500–2500 µs range. Whether the mechanical arm can survive that is unknown.
