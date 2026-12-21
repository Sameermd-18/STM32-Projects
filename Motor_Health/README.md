# CAN-Based Motor Health Monitoring

**STM32 + FreeRTOS · CAN bus · ESP32 · OLED**

A working bench prototype that monitors a geared DC motor and reports possible overload, near-stall, low supply voltage, high casing temperature and invalid sensor readings. The STM32 measures and evaluates motor behavior; an ESP32 receives measurements and warning flags over CAN and displays them on an OLED and serial monitor.

**Core idea:** a motor that slows while drawing more current may be encountering abnormal mechanical resistance. The warning requires both conditions to persist; one high-current sample alone does not mean overload.

## System at a glance

| Component | Purpose |
|---|---|
| STM32F103RB | Sensor acquisition, PWM motor control, fault evaluation and CAN transmission |
| Motor + encoder | Geared test motor and RPM feedback |
| INA219 | High-side current and voltage at the L298N supply input |
| NTC thermistor | Approximate motor-casing temperature |
| L298N and two 18650 cells in series | Motor drive and battery supply |
| ESP32 + 128 × 64 I²C OLED | CAN reception, live values and warning display |

```mermaid
flowchart LR
    B["2-cell battery"] --> I["INA219"] --> D["L298N"] --> M["Motor + encoder"]
    I -- "Voltage / current" --> S["STM32 + FreeRTOS"]
    M -- "RPM" --> S
    T["Casing NTC"] --> S
    S -- "PWM" --> D
    S -- "CAN 500 kbit/s" --> E["ESP32"] --> O["OLED + serial monitor"]
```

The INA219 reports **driver-input bus voltage**, not voltage directly across the PWM-driven motor. The NTC is taped to the casing, not placed in the winding.

## Firmware and CAN

FreeRTOS separates sensor acquisition (`SensorTask`), warning evaluation (`FaultTask`), CAN transmission (`CANTask`) and motor control (`MotorTask`). Every 100 ms or so, `SensorTask` writes the latest sample to two single-element queues. `FaultTask` and `CANTask` each read from their own queue.

Two standard CAN frames were used in the demonstration at **500 kbit/s**:

| ID | Payload |
|---|---|
| `0x100`, 8 bytes | Signed big-endian 16-bit values: RPM × 10, current (A) × 1000, bus voltage (V) × 100, temperature (°C) × 10 |
| `0x101`, 3 bytes | Fault bits, commanded duty percentage, overload-rule availability |

The STM32 sends valid measurements in `0x100` and schedules `0x101` every 500 ms, even when a measurement fails validation. In the first status byte, bits 0 through 4 indicate overload, near-stall, low supply voltage, high casing temperature and sensor error, respectively.

The ESP32 prints status changes, updates the OLED and marks missing sensor or status frames as stale after roughly 1.5 seconds.

## Warning logic

After startup or a duty change, `FaultTask` waits 2 s before evaluating overload and near-stall. A near-stall warning takes priority and clears the overload flag.

| Warning | Trigger | Clears when | Validation |
|---|---|---|---|
| Overload at 50% duty | RPM < 85 **and** current > 0.34 A for 1 s | RPM > 90 and current < 0.32 A for 1 s | Real load and release |
| Overload at 75% duty | RPM < 112 **and** current > 0.33 A for 1 s | RPM > 116 and current < 0.32 A for 1 s | Real load and release |
| Near-stall at 50% duty | RPM < 20 and filtered current > 0.45 A for 0.5 s | RPM > 40 | Severe load and release; shaft still turned |
| Low supply voltage | Bus voltage < 6.4 V for 2 s | Voltage > 6.6 V | Warning path exercised with temporary values |
| High casing temperature | NTC > 60 °C for 2 s | NTC < 55 °C | Warning path exercised with temporary values |
| Sensor error | Invalid reading or no sample for 1 s | Valid samples for 1 continuous second | Implemented in source. Bench recovery test unconfirmed |

There is **no calibrated overload rule at 100% duty**. Battery and temperature warning limits are provisional. The 60 °C casing value is not a manufacturer-qualified motor limit.

## Results from the bench motor

Selected readings from one **50% duty** load-and-release run:

| Condition | RPM | Current | INA219 bus voltage |
|---|---:|---:|---:|
| Freely rotating | 99.3 | 0.275 A | 7.58 V |
| Loaded | 42.4 | 0.426 A | 7.09 V |
| Severe restriction | 12.7 | 0.710 A | 7.18 V |
| Released | 99.9 | 0.195 A | 7.54 V |

The overload warning appeared with sustained load and cleared after release. A stronger restriction produced the near-stall warning. Load and recovery were also demonstrated at 75% duty. These are **observations from hand-applied bench tests**, not repeatable torque measurements or a quantified accuracy study.

At one running point, INA219 measured about **7.50 V** and a multimeter about **7.53 V** at the driver input. Earlier implausible readings revealed a firmware defect: I²C read results had not been checked before interpreting the returned bytes. The driver was revised to reject failed reads. That one comparison is not full calibration, and the physical source of every disturbance was not conclusively identified.

## Proposed use case

A **power-window motor** can encounter extra resistance in its guide rail or regulator. A drop in RPM accompanied by increased current could be sent over CAN as a diagnostic warning. This prototype demonstrates that sensing-and-warning concept using a bench motor.

It was **not tested in a car window**. It does not stop or reverse the mechanism, measure pinch force, or provide automotive anti-pinch protection. Any vehicle application would need new thresholds, mechanism testing and independent safety validation.

## Firmware guide

- [STM32 application](Core/Src/main.c) — FreeRTOS tasks, fault detection, PWM control and both CAN frames. The project uses STM32CubeIDE and STM32 HAL.
- [INA219 driver](Core/Src/ina219.c) — sensor configuration and I²C error handling. Failed reads return `NAN` so invalid values can be detected before CAN encoding.
- **ESP32 receiver** — the bench demo used ESP-IDF, TWAI for CAN reception and I²C for the OLED. The STM32 application above covers the transmitting node.

## Next steps

- Record timestamped sensor readings and fault transitions during load and release tests.
- Repeat tests with a controlled mechanical load at several supply voltages.
- Verify sensor fault recovery on the bench by interrupting and restoring sensor communication.
